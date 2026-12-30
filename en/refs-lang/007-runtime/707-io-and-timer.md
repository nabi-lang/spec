# 7.7. I/O driver and timers

Workers of the [scheduler](706-scheduler.md) use two mechanisms to handle tasks waiting on I/O and on timers efficiently.

## 7.7.1. I/O multiplexing

Each process has **one reactor thread** that waits on the OS readiness multiplexer and wakes the tasks waiting on ready fds.

| OS / environment               | Mechanism                             |
| ------------------------------ | ------------------------------------- |
| Linux                          | epoll (`EPOLLET`, edge-triggered)     |
| BSD (FreeBSD / macOS)          | kqueue (`EV_CLEAR`, edge-triggered)   |
| Windows                        | IOCP + AFD poll (readiness emulation) |
| WASI (`wasm32-wasip2`)         | `wasi:io/poll`                        |
| WASI (`wasm32-wasip1-threads`) | `poll_oneoff`                         |

The driver for the target is compiled at build time, through the `target_os` branches of [Conditional compilation](../006-meta-system/603-cfg.md).

The reactor thread starts on the first async I/O wait.

On `wasm32-wasip2` (a preview 2 component) the driver is `wasi:io/poll`, and `std::net` works through `wasi:sockets` when the host grants network access. On `wasm32-wasip1-threads` (preview 1) `poll_oneoff` watches the sockets the host passes in.

Besides readiness, the driver delivers **completions**: the runtime starts an operation, and its end wakes the task parked on that operation's own key.

| OS / environment      | Completions                                                                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Linux                 | `io_uring` (file reads and writes); a pidfd on epoll (a child's end)                                                                           |
| BSD (FreeBSD / macOS) | kqueue `EVFILT_PROC` / `NOTE_EXIT` (a child's end)                                                                                             |
| Windows               | IOCP (file reads and writes on a handle opened overlapped); a thread-pool wait on a child's process handle, posted to the port (a child's end) |
| WASI                  | none                                                                                                                                           |

The `io_uring` is set up on the first file operation, by raw system calls. When the kernel refuses it (older than 5.6, a seccomp filter's `EPERM` / `ENOSYS`, `kernel.io_uring_disabled`), or the OS has no completion for an operation, the operation runs on the blocking lane as below. `NABIR_IO_LANE=1` turns completions off, and so does a REPL session host. A program sees no difference between the two paths but their speed.

## 7.7.2. I/O wait pattern

An I/O wait proceeds as follows:

```
1. The task tries read on a non-blocking socket → WouldBlock.
2. The task awaits fd's readiness: (re)registers fd with the reactor and parks.
3. The worker runs another task.
4. When the reactor receives a readiness edge for fd, it unparks the task parked on that fd.
5. Some worker takes that task and retries the read.
```

This flow combines with `await` in `async` `fn` (see [Async](../004-functions/412-async.md)). Registration is edge-triggered, so it is re-armed for every wait. The standard library's readiness futures check the fd once more after parking so as not to miss an edge that passed in the meantime. A woken task may find the fd not yet ready, so the caller retries the operation. Those futures (`task::readable` / `task::writable`) are `#[internal]` ([stdlib 2.18](../../refs-standard-libraries/200-core/218-task.md)): a hand-written future waits on an fd through `nabi_io_register` ([8.5.5](../008-abi/805-extern-symbols.md#855-io--timer-area)).

Blocking calls (`TcpStream::read` etc.) do not use this path; they block the calling OS thread. I/O that suspends the task is provided by the standard library's `*_async` methods ([stdlib 3.2.0](../../refs-standard-libraries/300-std/302-net.md#320-common-rules)).

Regular files cannot be waited on with the readiness model (they are always ready under epoll / kqueue). So async I/O on regular files (`fs::*_async`, [stdlib 3.1.4a](../../refs-standard-libraries/300-std/301-fs.md#314a-asynchronous-file-io-_async)) is a completion where the OS has one (7.7.1): a `File`'s `read_async` / `write_async` / `write_all_async` on `io_uring` or IOCP. The rest runs the blocking syscall on another OS thread (`task::spawn_blocking`) and suspends the task meanwhile. `Child::wait_async` ([stdlib 3.6](../../refs-standard-libraries/300-std/306-process.md)) waits for the child's end as a completion too, and reaps on the lane where there is none.

A completion owns the bytes it reads or writes: a buffer of the runtime's, which lives until the kernel reports the operation's end, even when the waiting task is cancelled or its future dropped. The kernel never reads or writes a GC object, and the caller's buffer is filled only after that end.

## 7.7.3. I/O driver abstraction

Each driver implements a common interface.

```
trait IODriver {
    fn register(ref self, fd: Fd, interest: IoInterest) throws (IoError);   // edge-triggered
    fn poll(ref self, timeout: Duration) -> List<Event>;
}
```

This interface is conceptual; the exact signatures are decided by the runtime implementation. The driver holds no wakers. The task to wake is found in the parking table of `core::task` by a parking key: one determined by the fd and direction (read / write) for readiness, the operation's own key for a completion. For runtime symbols, see [8.5.5](../008-abi/805-extern-symbols.md#855-io--timer-area).

## 7.7.4. Timer structure

Waits of `task::sleep(d)` / `task::timeout(d, ..)` are kept in a binary heap ordered by deadline. When the deadline passes, the task is woken. Timers of cancelled tasks remain in the heap and are discarded on expiry or cleanup. Sleeps whose deadlines have passed by the time timers are processed wake in deadline order, even when several threads process timers at once; a sleep whose deadline has passed at its first poll completes then. The earliest deadline is also kept in an atomic word, so a worker with no timer due does not lock the heap, and only a timer that becomes the earliest wakes a sleeping worker (the others sleep until an earlier deadline anyway).

Insertion and expiry are `O(log n)`.

## 7.7.5. Timer precision

There is no fixed tick. Deadlines are kept in nanoseconds, and a worker with nothing to run sleeps until the next deadline in the OS's timed wait, so a timer fires as precisely as that wait wakes.

## 7.7.6. Integrating timers and I/O

The worker's main `loop` is as follows. For I/O readiness, the reactor thread returns tasks to the queue via the parking table, so workers do not poll the driver directly.

```nabi
loop {
    // 1. Process ready tasks from the queue (including tasks woken by the reactor)
    while let task: Task = queue.next_ready() {        // stops on none
        execute(task);
    }

    // 2. Return tasks of expired timers to the queue
    timers.fire_due();

    // 3. If there is nothing to do, park until the next timer (woken by unpark)
    park_until(timers.next_deadline());
}
```

The reactor thread's `loop` is:

```nabi
loop {
    let events = io_driver.poll();                     // blocks; a native section for the GC
    for event in events {
        task::unpark(parking_key(event.fd, event.direction));
    }
}
```

## 7.7.7. Park / unpark

When a worker's queue is completely empty and I/O is idle, the worker is parked in an OS sleep.

- Park uses `pthread_cond_wait` or an OS-specific sleep mechanism.
- Unpark is triggered by another worker or an I/O event.

CPU usage is zero while parked, so many idle workers cost nothing extra.

## 7.7.8. Dynamic adjustment of worker count

By default, N is fixed to the number of CPU cores.

When enabled (`NABIR_DYNAMIC_WORKERS=1`), an excessively idle worker parks and pushes wake the others first; it is taken back when every active worker is busy. A worker blocked in a call is replaced in every mode ([7.6.7](706-scheduler.md#767-automatic-detection-of-blocking-syscalls)).

## 7.7.9. Cancellation

`Task::cancel` **requests** cancellation ([stdlib 2.18.4](../../refs-standard-libraries/200-core/218-task.md#2184-cooperative-cancellation---taskcancel)). The runtime sets a flag and wakes the task.

- Every `await` is a cancellation point. `await` checks the flag on entry and just before suspending. A cancel that lands while the task is being polled is acted on at its next poll, which the cancel's wake brings: the awaited future sees it first, so a nested coroutine, and each started child of a `task::select`, runs its cleanups.
- The check after the awaited future returns `Ready` is not "is the flag set" but "**did the awaited coroutine leave because of cancellation**". So a value the future handed over (a received message, an acquired lock guard) is preserved, and the task leaves at the next `await`.
- A cancelled task leaves its body at the next `await` as if by `return`. `finally` blocks passed through and `drop`s of `using` run from the innermost outward. Nested `async fn` calls are cleaned up starting from the innermost coroutine.
- While a coroutine runs the cleanups of its cancel, no `await` checks the flag, in it or in what it awaits: the cleanups complete. The runtime keeps polling the task until they end; an outer coroutine leaves when the inner one has finished its cleanups.
- This is not an error that can be `catch`ed inside the task. A non-throwing async body ends by the same path. The result is discarded.
- A task cancelled after its last cancellation point finishes normally and has a result (`await` / `join` return that result). `CancellationError` applies only to tasks that ended without a result.
- Blocking syscalls (`TcpStream::read` etc.) are not cancellation points. The task leaves at the next `await` after the call finishes.
- A task waiting in socket I/O, `sleep` / `timeout`, `lock_async`, or `recv_async` / `send_async` is woken when cancelled and leaves at the next `await`.
- When a task finishes, all its wake registrations (I/O readiness waits, timers, wakers in the parking table) are released. The number of registrations in the running pool can be inspected with the diagnostic `task::registrations()`; the exact meaning of that value is implementation-defined.

After `task::timeout` expires or `task::race` decides a winner, the losing tasks keep running. To stop them, call `cancel`. `task::select` does not spawn, so it cancels the losing futures itself ([stdlib 2.18.1](../../refs-standard-libraries/200-core/218-task.md#select---the-first-future-to-finish)); a loser whose cleanups `await` finishes them as a task of its own.

## 7.7.10. Comparison with the reactor pattern

Nabi uses a traditional reactor structure: a single separate reactor thread waits on I/O and meets the worker threads only through the parking table. The price is that an I/O wakeup crosses threads (one unpark).
