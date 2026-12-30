# 3.6. `process::`：子进程

`std::process` 模块启动子进程并处理信号。它的基本骨架沿用 Rust 的 `Command` 构建器模式，并在此之上加入现代的防护措施：`pidfd`、`kill_on_drop` 和 `posix_spawn` 快速路径。

## 3.6.1. `Command` 构建器

首先遇到的是 `Command` 结构体，它是子进程的蓝图。所有设置（要运行的程序、参数、环境变量、标准 I/O 的连接方式）都在启动之前逐步构建。

路径参数遵循整个层级共用的[参数约定](README.md#参数约定)（`Path` 即 `P: AsPath`）。

```nabi
#[must_use]
struct Command { /* opaque: program, args, environment, streams, cwd, options */ }

impl Command {
    fn new(program: Path) -> Command;

    fn arg(self, arg: str) -> Command;
    fn args<I: IntoIterator<Item = str>>(self, args: I) -> Command;
    fn env(self, key: str, value: str) -> Command;     // NABIR_HEAP_PROFILE is not inherited: set it here
    fn envs<I: IntoIterator<Item = (str, str)>>(self, envs: I) -> Command;
    fn env_clear(self) -> Command;
    fn current_dir(self, dir: Path) -> Command;

    fn stdin(self, cfg: Stdio) -> Command;
    fn stdout(self, cfg: Stdio) -> Command;
    fn stderr(self, cfg: Stdio) -> Command;

    fn kill_on_drop(self, on: bool) -> Command;         // kill when the spawned Child is released (Drop)
    fn process_group(self, pgid: i32) -> Command;      // 0: a new group the child leads (3.6.6)
    fn pty(self, size: terminal::Size) -> Command;      // run on a new pseudo-terminal (3.6.6)
    // unix: CommandExt (3.10.5)

    // execution
    fn spawn(self) throws (IoError) -> Child;
    fn output(self) throws (IoError) -> Output;          // wait + collect: stdout / stderr left at Inherit are piped; an Inherit stdin is null, a Piped one is closed at once (the child sees end of input)
    fn status(self) throws (IoError) -> ExitStatus;      // wait, no output
    async fn output_async(self) throws (IoError) -> Output;
    async fn status_async(self) throws (IoError) -> ExitStatus;
}

#[non_exhaustive]
enum Stdio {
    Inherit,                   // parent's fd as is (default)
    Null,                      // /dev/null
    Piped,                     // pipe, readable/writable from Child
    File(File),                // this file; the command owns it from here
}

struct Output {
    status: ExitStatus;
    stdout: List<u8>;
    stderr: List<u8>;
}                                        // + Clone, PartialEq, Eq, Debug
```

构建器方法返回修改后的命令，调用它的那个命令保持不变，所以 `Command` 的各个副本相互独立：执行 `let a = base.arg("x")` 之后，`base` 中没有 `x`。`Command` 不是仿射的，尽管其中的 `Stdio::File` 是仿射的（[2.13.4](../200-core/213-marker.md)）：这一个文件是例外，由所有副本共享（见下文）。结果被丢弃的构建器调用（`base.arg("x");`）不会改变任何东西，并会产生警告（`#[must_use]`）。

`Stdio` 有四个分支：`Inherit` 传递父进程的 fd；`Null` 完全丢弃输出；`Piped` 用于双向通信；`File` 接入一个已打开的文件。

移入 `Stdio::File` 的 `File` 属于命令，而不属于程序：与 `File` 的任何移动一样，这次移动会消耗它（[2.13.4](../200-core/213-marker.md)），程序不再关闭它。运行命令（`spawn`、`output`、`status` 及其 `_async` 孪生版本）会在子进程启动后立即关闭父进程的副本，启动失败时也会关闭；子进程保留它自己的副本。此处关闭失败即为这次运行的 `IoError`：已经启动的子进程会先被杀死并回收，所以不会丢失任何 `Child`。如果某个命令的文件已被之前的一次运行关闭，该命令的副本会以 `InvalidInput` 失败，而不会运行；请为每次运行提供单独的文件（`File::try_clone`）。从未运行的命令会让它的文件一直打开到程序退出：垃圾回收器释放内存，但不关闭任何东西。

持有文件的 `Stdio` 也是仿射的：接收它的构建器调用会把它移入命令。把同一个 `Stdio::File` 值交给两个命令，或交给同一个命令的两个流（`.stdout(s).stderr(s)`），是编译错误 `E0133`；请为每个流提供单独的文件（`Stdio::File(try f.try_clone())`）。`Stdio::Inherit`、`Null` 和 `Piped` 不持有任何东西，可以交出任意多次。`Stdio` 实现了 `Close`：从未交给命令的 `Stdio::File` 由程序关闭（`try s.close()`），与它的 `File` 一样。

### `run`

```nabi
pub fn run<P: AsPath>(program: P, args: List<str> = []) throws (IoError | ExitStatusError | Utf8Error) -> str;
```

基于 `Command` 的便捷形式：像 `Command::output` 一样以 `args` 运行 `program`，并以文本形式返回它的 stdout。非成功状态抛出 `ExitStatusError`（`status()`、以文本形式返回并替换了无效 UTF-8 的 `stderr()`、`message()`）；不是 UTF-8 的 stdout 抛出 `Utf8Error`。`let out = try process::run("git", ["log", "-1"]);`（相当于 Python 的 `subprocess.run(.., check=True, capture_output=True, text=True).stdout`）。

## 3.6.2. `Child`

`spawn` 成功时返回 `Child`，即正在运行的进程的句柄。通过它可以访问标准 I/O 流、等待退出或发送信号。

```nabi
struct Child { /* opaque: pid, the piped streams not yet taken */ }

impl Child {
    fn id(self) -> u32;                                  // pid
    fn take_stdin(ref self) -> ChildStdin | none;        // none: not Piped, or taken already
    fn take_stdout(ref self) -> ChildStdout | none;
    fn take_stderr(ref self) -> ChildStderr | none;
    fn take_pty(ref self) -> Pty | none;                 // none: no Command::pty, or taken already
    fn kill(self) throws (IoError);
    fn wait(ref self) throws (IoError) -> ExitStatus;
    async fn wait_async(ref self) throws (IoError) -> ExitStatus;
    fn try_wait(self) throws (IoError) -> ExitStatus | none;

    // Linux: pidfd, ChildExt (3.10.5)
    // Windows: send_ctrl_break, ChildExt (3.10.7)

    fn send_signal(self, sig: Signal) throws (IoError);  // Windows: Kill and Terminate only
    fn signal_group(self, sig: Signal) throws (IoError); // the child's process group (3.6.6)
    fn handle(self) -> ChildHandle;                      // signals the child from another thread or task
}

struct ChildHandle { /* opaque: pid */ }                 // Send + Sync; copies are free

impl ChildHandle {
    fn id(self) -> u32;                                  // pid
    fn kill(self) throws (IoError);
    fn send_signal(self, sig: Signal) throws (IoError);  // Windows: Kill and Terminate only
    fn signal_group(self, sig: Signal) throws (IoError); // the child's process group (3.6.6)
}

impl ChildStdin {                        // write end of the child's stdin pipe; impl io::Write + io::Close, io::AsyncWrite + io::AsyncClose
    fn close(self) throws (IoError);     // the child reads end of input
}
impl ChildStdout {                       // read end of the child's stdout pipe; impl io::Read + io::Close, io::AsyncRead + io::AsyncClose
    fn close(self) throws (IoError);
}
impl ChildStderr {                       // read end of the child's stderr pipe; impl io::Read + io::Close, io::AsyncRead + io::AsyncClose
    fn close(self) throws (IoError);
}
// + AsRawFd, IntoRawFd (unix), AsRawHandle, IntoRawHandle (Windows) for the three pipes: 3.10

struct ExitStatus { /* opaque */ }

impl ExitStatus {
    fn success(self) -> bool;
    fn code(self) -> i32 | none;        // none = signal terminated (unix)
    // unix: signal, ExitStatusExt (3.10.5)
}
impl Display for ExitStatus { ... }      // "exit status: 1" / "signal: 9"
impl Debug for ExitStatus { ... }        // "ExitStatus { code: 1 }" / "ExitStatus { signal: 9 }"
// ExitStatus: + Clone, Copy, PartialEq, Eq, Hash
```

退出结果保存在不透明类型 `ExitStatus` 中。如果 `code()` 为 `none`，说明进程在 unix 上被信号终止，`signal()`（`ExitStatusExt`，在 unix 上位于 prelude 中）会以 `Signal` 指出是哪个信号。

## 3.6.3. 示例

```nabi
use std::process::{Command, Stdio};

// simple execution
let status = try Command::new("ls").arg("-la").status();
if !status.success() { panic("ls failed") };

// collecting output
let output = try Command::new("git")
    .args(["log", "--oneline", "-10"])
    .output();
let log = try str::from_utf8(output.stdout);

// I/O through pipes
let child = try Command::new("grep")
    .arg("error")
    .stdin(Stdio::Piped)
    .stdout(Stdio::Piped)
    .spawn();

let stdin = child.take_stdin() ?? panic("stdin not piped");
try stdin.write_all(input_bytes);
try stdin.close();                                       // end of input: grep can finish
let stdout = child.take_stdout() ?? panic("stdout not piped");
let result = try stdout.read_to_end();
try stdout.close();
try child.wait();

// output into a file: the command takes the file and closes our copy
let log = try File::create("ls.txt");
try Command::new("ls").stdout(Stdio::File(log)).status();

// kill_on_drop prevents process leaks
using child = try Command::new("long_running")
        .kill_on_drop(true)
        .spawn() {
    // child is guaranteed to be killed even on error propagation / early return
}    // ← on using release, Drop → kill
```

如最后一个示例所示，把启用了 `kill_on_drop` 的 `Child` 绑定在 `using` 中，即使在错误传播或提前返回这样的流程中也能清理子进程。`Drop` 在所有者释放 `Child` 的地方发出 kill：在 `using` 块结束处，或在其所有者离开作用域的地方（[2.13.4](../200-core/213-marker.md)）。`ChildStdin` / `ChildStdout` / `ChildStderr` 是管道的文件句柄，读写方式与 `File` 相同。`Child` 持有它的 `Piped` 流，直到 `take_stdin` / `take_stdout` / `take_stderr` 交出其中一个并留下 `none`；此后取走者拥有该管道，并且必须像 `File` 一样关闭它。从未被取走的管道在 `Child` 被释放的地方关闭。`wait` 会先关闭仍由 `Child` 持有的 stdin，使读取到输入结束的子进程能够结束；已被取走的 stdin 由取走者在 `wait` 之前关闭。

`Child` 是仿射的（[2.13.4](../200-core/213-marker.md)）：由一个所有者持有它的管道并等待它。要在所有者等待期间从别处停止子进程（超时、关闭信号），用 `handle()` 取得 `ChildHandle`，把它发送给另一个线程或任务。句柄不拥有任何东西：没有管道，不能等待，也没有需要关闭的东西；它只能发送信号。`wait` / `try_wait` 只有在经由句柄发出、正在进行中的 `send_signal` / `kill` 调用返回之后才回收子进程，所以信号绝不会到达已被重用的 pid 或 pidfd；子进程已经结束并正在被回收时，`send_signal` 或 `kill` 不做任何事。

```nabi
let child = try Command::new("server").spawn();
let h = child.handle();
let timer = task::spawn(async {
    await task::sleep(Duration::secs(30));
    try h.kill() catch _ {};
    0
});
let status = try await child.wait_async();
```

`wait_async` 挂起的是任务而不是线程：子进程结束时，I/O 驱动（[refs-lang 7.7.1](../../refs-lang/007-runtime/707-io-and-timer.md#771-io-多路复用)）唤醒它，在 Linux 上通过 pidfd，在 macOS 和 FreeBSD 上通过 kqueue 的 `EVFILT_PROC`，在 Windows 上通过对进程句柄的线程池等待，然后由任务回收子进程。在这些机制都不存在的地方（没有 pidfd、`NABIR_IO_LANE=1`），由阻塞通道的一个线程等待并回收。两种方式得到的状态相同，被取消的 `wait_async` 会把状态留给下一次等待。

## 3.6.4. 现代化补强：pidfd / posix_spawn / CLOEXEC

在构建器模式之上，标准库还加入了几项现代化补强。各项的含义和效果如下：

| 特性                   | 含义                           | 效果                     |
| ---------------------- | ------------------------------ | ------------------------ |
| `posix_spawn` 快速路径 | 用一个系统调用代替 fork+exec   | 从巨大的进程中更快地启动 |
| `pidfd`（Linux 5.3+）  | 用 fd 而不是 pid 来跟踪        | 无竞争的信号             |
| 默认 `CLOEXEC`         | 每个 fd 自动设置 close-on-exec | 防止 fd 泄漏             |
| `kill_on_drop`         | 在所有者释放它的地方杀死进程   | 防止进程泄漏             |

这些决定始终着眼于减少 fd 泄漏、进程泄漏和信号竞争。

使用 `Command::env` 时，程序仍然在父进程的 `PATH` 上查找，而不是在子进程的 `PATH` 上。

## 3.6.5. 信号处理（进阶）

再深入一层，是信号处理函数。

```nabi
#[non_exhaustive]
enum Signal {
    Hangup, Interrupt, Quit, IllegalInstruction, Trap, Abort, Bus, FloatingPoint, Kill,
    Segmentation, Pipe, Alarm, Terminate, User1, User2, Child, Continue, Stop,
    TerminalStop, TerminalInput, TerminalOutput, Urgent, CpuLimit, FileSizeLimit,
    VirtualAlarm, Profile, WindowChange, Io, BadSyscall,
}                                        // SIGHUP .. SIGSYS

impl Signal {
    fn number(self) -> i32;              // the OS's number (SIGHUP = 1, ..; Linux's, else the BSD one)
}                                        // + Clone, Copy, PartialEq, Eq, Hash, Debug

fn on_signal(sig: Signal, handler: fn() + Send + Sync) throws (SignalError);
fn send_signal(pid: u32, sig: Signal) throws (IoError);
fn raise(sig: Signal) throws (IoError);  // Windows: Interrupt and Hangup only
fn id() -> u32;                          // this process's id; panics on wasm32, which has none
fn exit(code: i32) -> !;                 // exit now via the runtime's nabi_exit; finally and Drop do not run (refs-lang 4.16)
fn abort() -> !;                         // abnormal termination (SIGABRT); nothing is cleaned up

struct SignalError { .. }                // private fields (0.5.10)
impl SignalError {
    fn signal(self) -> Signal;           // the signal being installed
    fn os_code(self) -> i32 | none;      // errno (Windows: the error code); none if the dispatcher thread could not start
    fn message(self) -> str;
}
// + Display, Debug, Error, PartialEq, Eq, Clone
```

`on_signal` 处理函数不在信号上下文（信号处理函数内部）中运行。运行时接收信号，并把它交给专用的分发线程 `nabi-signal`，处理函数在那里像普通函数一样运行。因此处理函数必须是 `Send`；它会被保存下来，每个信号调用一次，所以它也是 `Sync`。处理函数可以分配内存或获取锁。对同一个信号再次调用 `on_signal` 会替换处理函数。没有处理函数的 `SIGTERM`、`SIGINT` 或 `SIGHUP` 在进程因其终止之前仍会写出 stdout 缓冲区（[2.23.8](../200-core/223-io.md#2238-标准流)）；有处理函数时，是否结束进程由处理函数决定，`exit` 会刷新缓冲区。`Signal` 在每个操作系统上为信号命名。`Command::process_group` 和 `Child::signal_group` 向子进程及其启动的进程一并发送信号（3.6.6）。

在 Windows 上，控制台事件映射为信号：Ctrl-C → `Interrupt`（2），关闭控制台 / 注销 / 关机 → `Hangup`（1）。Ctrl-Break 没有对应的 `Signal`；由 `os::windows::process::on_ctrl_break` 转发它（[3.10.7](310-os.md#3107-oswindowsprocessctrl-break)）。`send_signal` 只发送 `Signal::Kill` 和 `Signal::Terminate`，两者都作为 `TerminateProcess`（退出码 1）；`raise` 只引发 `Interrupt` 和 `Hangup`；其他任何 `Signal` 都是 `IoError`（`Unsupported`），对 `Interrupt` 或 `Hangup` 以外的信号调用 `on_signal` 是 `SignalError`。

大多数用户永远不需要接触这些。只有在守护进程、服务器和交互式 CLI 这类必须正面处理信号的场合，才需要这些工具。

## 3.6.6. 进程组与伪终端

```nabi
impl Command {
    fn process_group(self, pgid: i32) -> Command;
    fn pty(self, size: terminal::Size) -> Command;
}
impl Child {
    fn take_pty(ref self) -> Pty | none;
    fn signal_group(self, sig: Signal) throws (IoError);
}
impl ChildHandle {
    fn signal_group(self, sig: Signal) throws (IoError);
}

struct Pty { /* opaque: the terminal's ends */ }

impl Pty {
    fn resize(self, size: terminal::Size) throws (IoError);
    fn close(self) throws (IoError);
}
impl io::Read for Pty { ... }            // and io::Write, io::AsyncRead, io::AsyncWrite
impl io::Close for Pty { ... }
impl Drop for Pty { ... }                // releases on an error path
```

`process_group(pgid)` 把子进程放入进程组 `pgid`；`0` 表示新建一个由子进程领导的组。之后 `signal_group` 向整个组发送信号：子进程，以及它启动的、仍留在组中的每个进程，这些是 `send_signal` 达不到的。没有领导自己的组的子进程（没有 `process_group`、`setsid` 或 `pty`）得到 `InvalidInput`。与 `send_signal` 一样，子进程正在被回收时它不做任何事。

在 Windows 上，`process_group` 只接受 `0`（其他值使 spawn 抛出 `Unsupported`）：子进程在新的控制台进程组（`CREATE_NEW_PROCESS_GROUP`）中启动，并位于一个容纳它及其启动的一切进程的作业对象中。`signal_group(Kill)` 和 `signal_group(Terminate)` 结束作业中的每个进程（`TerminateJobObject`，退出码 1）；`signal_group(Interrupt)` 向该组发送 Ctrl-C（`GenerateConsoleCtrlEvent`），新组会忽略它，除非其程序重新启用 Ctrl-C（Nabi 程序安装 `on_signal(Signal::Interrupt, ..)` 即会重新启用）。其他任何 `Signal` 都是 `Unsupported`。

`pty(size)` 在大小为 `size`（[3.14](314-terminal.md)）的新伪终端上运行子进程。子进程的标准输入、输出和错误都是该终端，因此 `stdin` / `stdout` / `stderr` 设置被忽略，`take_pty` 给出另一端。写入 `Pty` 的内容是子进程收到的键入输入，从中读出的是终端的输出，包括转义序列；当子进程和终端上的其他所有使用者都放开终端后，读取结束（0）。`resize` 把新大小告诉子进程。`close` 挂断终端。`Pty` 与 `File` 一样是 affine 的，由取走它的一方关闭。请配合 `spawn` 使用：`output` 和 `status` 会立即关闭终端。一个 `Pty` 值同时负责读和写；目前还没有 `split`。

- Unix：`posix_openpt`。子进程领导一个以该终端为控制终端的新会话，因此也领导一个进程组，`signal_group` 可以到达它。`resize` 是 `TIOCSWINSZ`，终端的前台组会收到 `SIGWINCH`；`close` 向仍在运行的会话发送 `SIGHUP`。
- Windows（10 1809 及以后）：伪控制台（`CreatePseudoConsole`）；更早的 Windows 抛出 `Unsupported`。读到的是控制台对子进程输出的渲染结果（光标移动和重绘，而不是子进程写出的原始字节）。子进程退出时控制台关闭，读完其最后的输出后读取结束。`resize` 是 `ResizePseudoConsole`，子进程退出后不做任何事。

## 3.6.7. 平台可用性

各平台的支持情况：

| 项               | linux                     | macos | windows              | wasi            |
| ---------------- | ------------------------- | ----- | -------------------- | --------------- |
| `Command::spawn` | ✓                         | ✓     | ✓                    | ✗               |
| `posix_spawn`    | ✓                         | ✓     | （CreateProcess）    | ✗               |
| `pidfd`          | linux 5.3+（`os::linux`） | ✗     | ✗                    | ✗               |
| `kill_on_drop`   | ✓                         | ✓     | ✓                    | ✗               |
| `process_group`  | ✓                         | ✓     | 仅 `0`（作业对象）   | ✗               |
| `pty`            | ✓                         | ✓     | 10 1809+（伪控制台） | ✗               |
| 信号处理函数     | ✓                         | ✓     | （有限）             | ✗               |
| `process::id()`  | ✓                         | ✓     | ✓                    | panic（wasm32） |

在 wasm32 目标上，标记为 ✗ 的项在运行时以 `IoErrorKind::Unsupported` 失败。
