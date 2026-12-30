# 1.6. `Pinned<T>` - GC pinning

The `bare::gc` module defines a mechanism for temporarily fixing an object on the GC heap so that it cannot move. When a raw `Ptr<T>` points to a GC object and the object moves, the pointer becomes invalid; this chapter covers how that conflict is resolved.

This is the most important chapter of Nabi's unsafe tier: it explains head-on how the conflict between pointers and the GC is reconciled.

## 1.6.1. Motivation - why pinning is needed

The Immix mark-region GC of [refs-lang 7.3 GC algorithm](../../refs-lang/007-runtime/703-gc-algorithm.md) performs **evacuation** (moving objects by copying). An object's address can therefore change freely between GC cycles.

```
  GC cycle start:    obj at 0x1000
  GC evacuation:     obj at 0x2000  (copied, then forwarded)
  GC cycle end:      obj at 0x2000
```

For managed code (`GcPtr<T>`), the GC traces roots and updates every ptr automatically. A raw `Ptr<T>`, however, is invisible to the GC, so it is not updated and becomes a **stale ptr**.

```nabi
use bare::gc;
use bare::ptr::Ptr;

let xs: List<i32> = [1, 2, 3];                 // GcPtr (updated automatically)
let raw: Ptr<i32> = Ptr::dangling();
using pin = gc::pin(xs) {
    raw = pin.as_data_ptr();                    // raw ptr, valid inside the pin
}                                               // unpinned here
gc::collect();                                  // xs may move
unsafe { raw.read() };                          // UB: raw is stale
```

The solution is **pinning**: explicitly telling the GC "do not move this object".

## 1.6.2. `Pinned<T>` guard

```nabi
struct Pinned<T> {
    obj: T;
    // internal: registered in the GC's pin set
}

#[sealed]
trait Pinnable {
    // the GC object holding the value's data; none when nothing can move
    #[internal("write `pin(x)` to keep a value in place")]
    fn gc_object(self) -> GcBuf<u8> | none;
}
impl<T> Pinnable for List<T> { /* the list's buffer; none when empty */ }
impl<T> Pinnable for Slice<T> { /* the buffer it views; none when empty */ }
impl<T, const N: usize> Pinnable for Array<T, N> { /* the element buffer; none when empty (2.9.14) */ }
impl Pinnable for str { /* none (2.15.2) */ }
impl Pinnable for StrBuf { /* the byte buffer; none while it has no room (2.15.2) */ }
impl<T> Pinnable for GcPtr<T> { /* the cell */ }

fn pin<T: Pinnable>(obj: T) -> Pinned<T>;
fn collect();                           // a full collection now; may move every unpinned object
fn stats() -> GcStats;                  // the collector's counters (1.6.10)
fn collect_young();                     // a minor collection now (1.6.11)
fn collect_young_within(ms: f64) -> bool;
fn set_pause_goal(ms: f64);             // 1.6.12
fn no_collect<R>(f: fn() -> R) -> R;    // 1.6.13
fn set_heap_limit(bytes: u64);          // 1.6.14
struct Arena<T>;                        // 1.6.15
fn counters() -> GcCounters;            // without the lock (1.6.16)
fn allocated() -> u64;
fn thread_allocated() -> u64;
fn last_pauses() -> List<Pause>;        // 1.6.17
struct Frame;                           // 1.6.18
fn heap_profile() -> List<u8>;          // 1.6.19

impl<T> Pinned<T> {
    fn obj(self) -> T;
}

impl<T> Drop for Pinned<T> {
    fn drop(ref self) {
        // removed from the GC pin set
    }
}
```

It is a guard. While the `Pinned<T>` returned by `pin()` lives, the GC does not move the object. `Pinned<T>` is a `Drop` value, released once ([2.13.4](../200-core/213-marker.md#2134-drop---cleanup-on-release)): `Pinned::drop` runs and unpins the object where the guard's owner leaves scope, or at the end of the `using` block that binds it. Pins count: an object moves again only after as many unpins. `pin` pins the object `gc_object` names, and pins nothing when it returns `none`. `GcBuf<u8>` is the type-erased GC buffer of [1.3.9](103-mem.md#139-gcbuft-and-the-buf_-primitives). `Pinnable` is sealed and `gc_object` is internal to the toolchain ([6.2.15](../../refs-lang/006-meta-system/602-built-in-attributes.md#6215-internal-shared-by-the-toolchains-packages)): a program pins with `pin(x)` and does not call `gc_object`.

### Example - FFI call

```nabi
let buf: List<u8> = read_input();

using pin = bare::gc::pin(buf) {
    let raw: Ptr<u8> = pin.as_data_ptr();
    unsafe {
        ffi::process(raw, buf.len());          // FFI uses buf's data
    }
}     // ← automatic unpin at end of scope
```

The `using` block here follows the RAII form defined by [refs-lang 3.17 using expression](../../refs-lang/003-expressions/317-using-expression.md).

## 1.6.3. `GcPtr<T>` vs `Ptr<T>` - separation at the type level

```nabi
struct GcPtr<T> { /* compiler-managed; roots traced automatically */ }
struct Ptr<T>   { /* raw; no root tracking */ }
```

| Aspect     | `GcPtr<T>`                         | `Ptr<T>`                                            |
| ---------- | ---------------------------------- | --------------------------------------------------- |
| GC root    | **Traced automatically**           | **Not traced**                                      |
| On move    | **Updated automatically**          | **Stale**                                           |
| Used in    | Ordinary code (`List`/`Dict`/...)  | unsafe + FFI only                                   |
| Created by | GC alloc (`List::new()` etc.)      | `gc::pin().as_data_ptr()` or `alloc::alloc(layout)` |
| Valid for  | As long as the object is reachable | Only within the pin guard's scope                   |

Because the type system separates the two kinds, user code normally deals only with `GcPtr` (invisibly wrapped in `List<T>` etc.). `Ptr<T>` appears explicitly only after entering unsafe.

### Operations

```nabi
impl<T> GcPtr<T> {
    fn new(value: T) -> GcPtr<T>;           // a new GC cell holding value
    fn get(self) -> T;
    fn set(self, value: T);                 // every copy of the GcPtr sees it
    fn same(self, other: GcPtr<T>) -> bool; // identity: the same cell
}
impl<T> !Sync for GcPtr<T> {}
impl<T> Pinnable for GcPtr<T> {}
```

### Internal implementation - the form of GcPtr

```nabi
struct GcPtr<T> {
    // internal: usually a plain `*T`; the GC traces it externally via the root set
    // for a local variable, kept in a shadow stack frame slot emitted by the compiler
}
```

Nabi's GC traces the root set through a **per-thread shadow stack** emitted directly by the compiler ([refs-lang 7.4.1](../../refs-lang/007-runtime/704-barriers-and-roots.md#741-root-tracking-a-shadow-stack-emitted-directly-by-the-compiler)).

## 1.6.4. GC-side mechanism of pin / unpin

```
GC pin set structure.
  - hash table: Ptr<Object> → pin count
  - during evacuation the GC _skips_ objects with pin count > 0

pin(obj):
  1. check the pin bit in obj's header (or register in the pin set)
  2. count++
  3. return Pinned<T>

drop(Pinned):
  1. count--
  2. if count == 0, clear the pin bit
```

This structure is effectively isomorphic to Go 1.21's `runtime.Pinner`. See [pkg.go.dev/runtime#Pinner](https://pkg.go.dev/runtime#Pinner) for details.

### overhead

The costs are:

- One pin is just an O(1) hash insert
- One unpin is likewise an O(1) hash remove
- A pin set check is added within a GC cycle, but its cost is small

In most cases this is not on a hot path, because FFI calls themselves are not that frequent.

## 1.6.5. When a pin is needed

Every `extern "C"` call parks the calling thread ([1.7.1](107-ffi.md#171-extern-c-block)): while C runs, the collector does not wait for the thread, so a collection may run, and move objects, during any C call, however short. A pointer into a GC object that C uses during the call is valid only when:

- the object is pinned for the whole call (`gc::pin`, 1.6.2), and for as long after it as C keeps the pointer; or
- the pointer is to the object a root names itself: a `str` argument, which the caller's frame roots until the call returns ([refs-lang 7.4.1](../../refs-lang/007-runtime/704-barriers-and-roots.md#objects-pointed-to-by-roots-are-not-moved)), and `str::as_ptr` / `CStr::as_ptr` under the rule of [2.15.2](../200-core/215-string.md#2152-str---immutable-utf-8-string).

Every other pointer into a GC object, a list's buffer (`as_data_ptr`), a slice's elements, a `StrBuf`'s bytes, a `GcPtr`'s value, needs a pin. The compiler never leaves a pin out on its own, whatever the call: the program writes it. `#[leaf]` ([1.7.1](107-ffi.md#171-extern-c-block)) makes a call cheaper and does not change this rule. A value C keeps between calls goes in a `Handle` ([1.7.10](107-ffi.md#1710-handlet---nabi-values-c-holds)), which pins it until it is released.

Code that holds no raw pointer needs no pin:

| Place                                      | Reason                                                     |
| ------------------------------------------ | ---------------------------------------------------------- |
| Ordinary method calls                      | GcPtr is updated automatically; no raw ptr is created      |
| Operations between GcPtrs                  | All traced by the GC                                       |
| A `str` passed to an `extern "C"` function | The argument's root keeps the string in place for the call |

### A pinned `List` or `StrBuf` cannot grow

Growing a list or a `StrBuf` past its capacity replaces its buffer, and C may hold the address of the old one. While the buffer is pinned, growth (`reserve`, and through it `push`, `push_str`, `extend` and the like) panics instead:

```text
cannot grow a list while it is pinned (C may hold its address): call `xs.reserve(n)` before `gc::pin(xs)`
cannot grow a `StrBuf` while it is pinned (C may hold its address): call `b.reserve(n)` before `gc::pin(b)`
```

Room reserved before the pin can be filled while the pin lasts.

```nabi
use bare::gc::pin;

let ys: List<i64> = [1];
ys.reserve(7);                     // room for 8
let py = pin(ys);
for i in 0..7 { ys.push(i); }      // fits: the buffer stays
ys.push(9);                        // panics: the buffer would have to grow
```

## 1.6.6. Extraction methods

```nabi
impl<T> Pinned<List<T>> {
    fn as_data_ptr(self) -> Ptr<T>;          // start of the List's buffer
    fn as_data_many_ptr(self) -> ManyPtr<T>; // many ptr
}

impl<T> Pinned<Slice<T>> {
    fn as_data_ptr(self) -> Ptr<T>;          // the slice's first element; dangling when empty
    fn as_data_many_ptr(self) -> ManyPtr<T>; // many ptr
}

impl<T, const N: usize> Pinned<Array<T, N>> {
    fn as_data_ptr(self) -> Ptr<T>;          // the first element; steps are strides(), in elements
    fn as_data_many_ptr(self) -> ManyPtr<T>; // many ptr
}

impl<T> Pinned<GcPtr<T>> {
    fn as_value_ptr(self) -> Ptr<T>;         // the cell's value
}

impl Pinned<str> {
    fn as_bytes_ptr(self) -> ConstPtr<u8>;   // UTF-8 bytes
    fn as_c_ptr(self) -> ConstPtr<c_char>;   // null termination not guaranteed; convert separately
}

impl Pinned<StrBuf> {
    fn as_bytes_ptr(self) -> Ptr<u8>;        // the first byte (no NUL promised); dangling while there is no room
}
```

These container methods are the extraction API, valid for as long as the `Pinned` is held. (`str::as_ptr` and `CStr::as_ptr` give an address without a pin, under the narrower rule of [2.15.2](../200-core/215-string.md#2152-str---immutable-utf-8-string).) There is no generic `as_ptr`; `as_value_ptr` is named apart from `List`'s `as_data_ptr`. Each container gets dedicated extraction methods, so data can be taken out in a form matching each container's layout, such as the buffer start or a null-terminated form.

## 1.6.7. GC runtime linkage

Each item maps to GC runtime calls as follows.

| Item                                                | Runtime call                                                                                             |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `Pinned<T>`                                         | `nabi_gc_pin` / `nabi_gc_unpin`                                                                          |
| `pin<T>()`                                          | (same as above)                                                                                          |
| `collect()`                                         | `nabi_gc_collect`                                                                                        |
| `stats()`                                           | `nabi_gc_stats` (1.6.10)                                                                                 |
| `collect_young()` / `collect_young_within(ms)`      | `nabi_gc_collect_young` / `nabi_gc_collect_young_within` (1.6.11)                                        |
| `set_pause_goal(ms)`                                | `nabi_gc_set_pause_goal` (1.6.12)                                                                        |
| `no_collect(f)`                                     | `nabi_gc_no_collect` (1.6.13)                                                                            |
| `set_heap_limit(bytes)`                             | `nabi_gc_set_heap_limit` (1.6.14)                                                                        |
| `Arena<T>`                                          | `nabi_gc_arena_epoch` (1.6.15)                                                                           |
| `counters()` / `allocated()` / `thread_allocated()` | `nabi_gc_counter` / `nabi_gc_allocated` / `nabi_gc_thread_allocated` (1.6.16)                            |
| `last_pauses()`                                     | `nabi_gc_last_pauses` (1.6.17)                                                                           |
| `Frame`                                             | `nabi_gc_lower_pause_goal` / `nabi_gc_frame_mark` / `nabi_gc_frame_close` / `nabi_gc_frame_end` (1.6.18) |
| `heap_profile()`                                    | `nabi_gc_heap_profile` / `nabi_gc_heap_profile_free` (1.6.19)                                            |
| `GcPtr<T>`                                          | shadow stack frame slot (compiler-emitted)                                                               |
| `as_data_ptr` etc.                                  | depends on each container's layout                                                                       |
| `Weak<T>`                                           | `nabi_gc_weak_new` / `nabi_gc_weak_get` (1.6.9)                                                          |
| growth check of a pinned buffer (1.6.5)             | `nabi_gc_pinned`                                                                                         |

## 1.6.8. Comparison with other languages

| Aspect                 | Java JNI                 | .NET fixed             | Go 1.21 Pinner            | Nabi                           |
| ---------------------- | ------------------------ | ---------------------- | ------------------------- | ------------------------------ |
| pin API                | `Get*Critical`           | `fixed (T* p = ...)`   | `runtime.Pinner`          | `bare::gc::pin(obj)`           |
| RAII guard             | explicit `Release`       | block scope            | `defer pin.Unpin()`       | `using` block (automatic drop) |
| Type separation        | **none** (all `jobject`) | **none**               | **none** (all ptrs alike) | `GcPtr<T>` vs `Ptr<T>`         |
| Expiry check after pin | **none**                 | compiler (block scope) | **none** (manual)         | type system + scope            |
| Multiple pins          | overlapping OK           | **restricted**         | overlapping OK            | overlapping OK (count)         |

Nabi diverges from other languages at two main points.

1. The type system enforces it. `GcPtr<T>` and `Ptr<T>` are distinct types and automatic conversion is rejected; the only way across is through a pin guard.
2. Release is based on the `using` block. `Pinned<T>` is dropped on leaving the `using` block, so an unpin is never missed. This is safer than Go's manual `defer` approach.

> This policy is the backbone of Nabi's pointer model: the point where the two domains, unsafe and the GC, meet safely.

## 1.6.9. `Weak<T>` - weak references

```nabi
// bare::gc
struct Weak<T> { /* opaque */ }

impl<T> Weak<T> {
    fn new(target: GcPtr<T>) -> Weak<T>;
    fn get(self) -> GcPtr<T> | none;        // none once the target is freed
}
impl<T> !Sync for Weak<T> {}
impl<T> !Send for Weak<T> {}    // a hand-off cannot copy what it names (2.13.9)
```

A weak reference does not keep its object alive. Once a collection frees the object, every `Weak` to it reads `none`; a collection that moves the object updates the `Weak`. This is the library interface of the `WEAK_REF` scan kind ([refs-lang 8.2.8](../../refs-lang/008-abi/802-scan-table.md#828-weak_ref)).

At run time a `Weak` is a GC cell of type id `3` ([refs-lang 8.2.12](../../refs-lang/008-abi/802-scan-table.md#8212-runtime-reserved-type-ids)) holding one `WEAK_REF` word, made by `nabi_gc_weak_new` and read by `nabi_gc_weak_get` ([refs-lang 8.5.12](../../refs-lang/008-abi/805-extern-symbols.md#8512-auxiliary-symbols-appendix-non-normative)).

## 1.6.10. `stats` - collector counters

```nabi
// bare::gc
struct GcStats {
    pub collections: u64;      // every kind
    pub minor: u64;            // minor collections
    pub full: u64;             // full collections that stopped the world throughout
    pub concurrent: u64;       // full collections marked concurrently (7.5)
    pub pause_total_ns: u64;   // time the program stood stopped, all pauses together
    pub pause_max_ns: u64;     // the longest pause
    pub live_bytes: u64;       // alive at the last collection, plus allocated since
    pub heap_bytes: u64;       // held from the operating system (blocks and large objects)
    pub moved_bytes: u64;      // moved by evacuation
    pub assists: u64;          // times an allocating thread marked for a concurrent mark (7.5.4)
    pub grown_bytes: u64;      // bytes no_collect regions grew the heap by (1.6.13)
    pub limit_collections: u64; // collections the heap limit brought forward (1.6.14)
    pub young_budget: u64;     // bytes allocated between two minor collections now
}

fn stats() -> GcStats;
```

`stats()` reads the counters since the program started, for metrics or a frame budget. It takes the collector's lock for a moment, so it is meant to be read now and then (an export, once per frame), not in a hot loop. A pause counts from the stop request, so it includes the time to safepoint ([refs-lang 9.9.8](../../refs-lang/009-tools/909-debug-tools.md#998-memory--gc-tools)).

`collect()` stops every thread for a whole full collection, longer than the collections the runtime starts by itself (a minor one, or a full one marked concurrently). To keep pauses short, leave collecting to the runtime, or call `collect_young` between frames (1.6.11).

## 1.6.11. `collect_young` - a minor collection on demand

```nabi
// bare::gc
fn collect_young();
fn collect_young_within(ms: f64) -> bool;
```

`collect_young()` runs a minor collection now: it looks at the objects allocated since the last collection, so it costs about what survived of them, not the size of the heap. Between two frames or two requests is the cheap moment to collect. While a concurrent mark runs ([refs-lang 7.5](../../refs-lang/007-runtime/705-concurrent-collection.md)) it does nothing: the mark finishes on its own, without a long pause.

`collect_young_within(ms)` runs it only when the last minor collections say it takes at most `ms` milliseconds (the time left of the frame), and says whether it ran. The estimate is the cost per young byte of recent minor collections times the young bytes now, plus a fixed part; with no minor collection seen yet, it runs. While a `no_collect` region (1.6.13) is open on any thread, it does not run.

## 1.6.12. `set_pause_goal` - a pause goal

```nabi
// bare::gc
fn set_pause_goal(ms: f64);   // 0: no goal (the default)
```

With a goal the collector slices its work to keep each pause near `ms` milliseconds:

- The young budget follows the goal: what the recent minor collections say fits in three quarters of it, from 1 MiB up to the default budget ([refs-lang 7.2.8](../../refs-lang/007-runtime/702-allocation.md#728-gc-trigger)). The estimate times each minor collection's fixed part (roots, remembered set, dirty cards) and its cost per young byte, and follows the slower recent ones; it never asks for more than twice the young bytes recently collected, and starts from 1 MiB. `GcStats::young_budget` shows the current value.
- Every full collection marks concurrently, whatever the heap size, and the heap is never evacuated on its own: only `collect()` compacts it.
- Sweeping after a concurrent mark and its mark assists already run outside pauses ([refs-lang 7.5.2](../../refs-lang/007-runtime/705-concurrent-collection.md#752-phases)).

It is a goal, not a promise: a pause can still be longer, for example while the live heap grows fast or right after a concurrent mark whose allocation was large.

## 1.6.13. `no_collect` - a region without collections

```nabi
// bare::gc
fn no_collect<R>(f: fn() -> R) -> R;
```

`no_collect(f)` calls `f`, and while it runs no allocation on any thread starts a collection: no minor, no full, no stress collection (`NABIR_GC_STRESS`). The region closes where `f` returns, however it leaves. Regions nest and may be open on several threads at once; collections resume when the last one closes.

- When the young budget runs out inside a region, the heap grows instead, at least 1 MiB at a time; `GcStats::grown_bytes` counts it. The collection comes after the region, on the next allocation that needs one.
- A concurrent mark that is running keeps marking during the region and finishes (its final pause) after it.
- The heap limit (1.6.14) still holds: an allocation that would pass it collects, inside a region too.
- `collect()` and `collect_young()` called inside the region still collect.
- `collect_young_within` (1.6.11) and `Frame::end` (1.6.18) only offer a collection: while a region is open on any thread they do not collect (`end` only sweeps, even when the young generation is full).

## 1.6.14. `set_heap_limit` - a heap limit

```nabi
// bare::gc
fn set_heap_limit(bytes: u64);   // 0: no limit (the default)
```

The budget of each cycle is capped at `bytes`: collections come sooner as the heap nears the limit, and a collection the limit brings forward is a full one (counted in `GcStats::limit_collections`). The limit counts the bytes of GC objects, the young bytes handed out included, not the process's whole memory. Live data beyond the limit is not an error: the cap is then the live bytes plus an eighth (at least 4 MiB), so the heap grows past the limit a little at a time and each step collects fully. A concurrent mark that would pass the limit finishes in a pause.

## 1.6.15. `Arena<T>` - values for one frame

```nabi
// bare::gc
struct Arena<T> { /* shared by copies */ }
struct ArenaRef<T> { /* plain data: an index and a generation */ }
impl<T> Copy for ArenaRef<T> {}

impl<T> Arena<T> {
    fn new() -> Arena<T>;
    fn with_capacity(n: usize) -> Arena<T>;
    fn alloc(self, value: T) -> ArenaRef<T>;   // append in place
    fn get(self, r: ArenaRef<T>) -> T;         // panics for a stale reference
    fn try_get(self, r: ArenaRef<T>) -> T | none;
    fn set(self, r: ArenaRef<T>, value: T);    // panics for a stale reference
    fn holds(self, r: ArenaRef<T>) -> bool;
    fn len(self) -> usize;
    fn is_empty(self) -> bool;
    fn capacity(self) -> usize;
    fn reset(self);                            // empty at once; every ArenaRef so far is stale
    fn values(self) -> List<T>;                // a new list, in allocation order
}
impl<T> !Sync for Arena<T> {}
```

An `Arena<T>` holds the values of one frame (or one request) in one buffer: `alloc` appends a value in place, so the collector neither allocates nor traces an object per value, and `reset` empties the arena at once while keeping its buffer for the next frame. Copies of an `Arena` share it.

Memory safety rests on two rules:

- The buffer is an ordinary GC object. What the values reference stays alive while they are in the arena, and nothing in the arena can dangle. (After `reset`, a value of a type that holds GC references is cleared; one of a type that holds none is overwritten by the next `alloc`s.)
- An `ArenaRef` is plain data, an index and a generation. Each `reset` takes a generation no arena of the program used before ([refs-lang 8.5.12](../../refs-lang/008-abi/805-extern-symbols.md#8512-auxiliary-symbols-appendix-non-normative)), so a reference from before a reset, or from another arena, fails the check in `get` and `set` and panics (`try_get` gives `none`, `holds` says `false`). It can be kept anywhere, in a GC object too: using it late is a defined panic, never a read of the next frame's value.

So the arena needs no lifetimes, no branded scope and no rule on what `T` may hold; the price is one integer compare per access.

```nabi
use bare::gc;
use bare::gc::Arena;

struct Particle { x: f64; y: f64; }

let particles: Arena<Particle> = Arena::with_capacity(4096);
loop {
    let p = particles.alloc(Particle { x: 0.0, y: 0.0 });
    update(particles, p);
    draw(particles);
    particles.reset();                         // the frame's particles are gone
    gc::collect_young_within(frame_left_ms());
}
```

## 1.6.16. `counters` - counters without the lock

```nabi
// bare::gc
struct GcCounters {
    pub pauses: u64;           // pauses of every kind so far; the next pause's number (1.6.17)
    pub pause_total_ns: u64;   // their total
    pub pause_max_ns: u64;     // the longest
    pub allocated: u64;        // as allocated()
    pub young_used: u64;       // young bytes handed out since the last pause
    pub young_room: u64;       // how many may be before the next collection
}

fn counters() -> GcCounters;
fn allocated() -> u64;         // every thread's GC bytes so far
fn thread_allocated() -> u64;  // the calling thread's GC bytes so far
```

`counters()` reads the collector's running counters with a few atomic loads: it takes no lock, allocates nothing and never waits for a collection, so it may be called every frame (`stats()`, 1.6.10, takes the lock and walks the heap). Each field is read on its own: a pause that happens meanwhile may make them disagree a little, for example `pauses` counting a pause whose time `pause_total_ns` does not hold yet.

- `pauses` counts every stop of the world, not every collection: a concurrent full collection has two pauses (`MarkStart`, `MarkFinish`), plus one or two for its evacuation (1.6.17). A pause's time counts from the stop request, as in 1.6.10.
- `young_used / young_room` is how full the young generation is. `young_used` may pass `young_room` while open frames (1.6.18) or `no_collect` regions (1.6.13) hold a collection back. `FrameGc::young_used` (1.6.18) caps the ratio at 1.

`allocated()` is the bytes of GC objects, headers included, that every thread allocated since the program started. It takes no lock: what another thread is allocating counts early, by up to one 32 KiB block per thread, until that thread's next pause, which may then step the count back by what the thread left unused. The count is therefore not monotonic across a pause.

`thread_allocated()` is the bytes of GC objects, headers included, that the calling thread allocated since it started. It is exact, monotonic, and as cheap as reading a field.

## 1.6.17. `last_pauses` - the last pauses

```nabi
// bare::gc
enum PauseKind {
    Minor,        // a minor collection
    Full,         // a full collection that stopped the world throughout
    MarkStart,    // a concurrent full collection's first pause (a minor collection)
    MarkFinish,   // its last pause
    EvacStart,    // a concurrent evacuation's first pause (a minor collection)
    EvacFinish,   // its last pause
}
impl Debug for PauseKind {}
impl PartialEq for PauseKind {}

struct Pause {
    pub number: u64;       // pauses before it since the program started
    pub kind: PauseKind;
    pub start_ns: u64;     // when it started, on the clock time::Instant reads
    pub ns: u64;           // how long every thread stood still
    pub ttsp_ns: u64;      // the part of ns until the last thread stopped (time to safepoint)
}
impl Debug for Pause {}

const PAUSES_KEPT: usize = 64;

fn last_pauses() -> List<Pause>;
```

The collector remembers its last `PAUSES_KEPT` pauses in a ring. `last_pauses()` returns them, at most `PAUSES_KEPT`, oldest first.

- Pauses are numbered from 0 in the order they happen, with no gaps: consecutive pauses have consecutive numbers, and `GcCounters::pauses` is the number the next pause will take. With no pause in between, the newest entry's `number` is `counters().pauses - 1`.
- `start_ns` is on the monotonic clock of `time::Instant`, in nanoseconds. `ns` is the whole pause; `ttsp_ns` is the part of it until the last thread stopped.
- It takes no lock. The pausing thread writes the ring, so a pause recorded while `last_pauses` reads may push out the oldest entry; that entry is then left out of the list, and no entry is ever half written. The only allocation is the returned list.

## 1.6.18. `Frame` - pacing a frame loop

```nabi
// bare::gc
struct Frame { /* shared by copies */ }

struct FrameGc {
    pub pauses: u64;         // pauses from the frame's start to the end of end, end's own included
    pub pause_ns: u64;       // their total
    pub max_pause_ns: u64;   // the longest
    pub allocated: u64;      // GC bytes this thread allocated in the frame
    pub young_used: f64;     // how full the young generation is after end, 0 to 1
    pub collected: bool;     // end ran a minor collection
    pub forced: bool;        // it did though it was not expected to fit: the young generation was full
    pub over_budget: bool;   // a pause in the frame took longer than the budget
}

impl Frame {
    fn new(budget_ms: f64) -> Frame;
    fn begin(self);
    fn cancel(self);
    fn end(self, idle_ms: f64) -> FrameGc;
}
impl Debug for Frame {}
impl Debug for FrameGc {}
```

A `Frame` paces the collector to a loop of frames. Copies of a `Frame` share it; it is not `Sync`, so each thread that runs frames makes its own. It may move to another thread between frames.

- `new(budget_ms)` lowers the pause goal (`set_pause_goal`, 1.6.12) to `budget_ms`, and never raises it: with several frames the smallest budget is the goal, which holds for all of them. The goal is the program's: a later `set_pause_goal` sets any goal, higher too. With a budget of 0 the goal is left alone and `over_budget` is never set.
- `begin()` starts a frame's work and opens the frame. It never collects or allocates and takes one short lock. A second `begin` before `end` restarts the frame's report and does not open it twice.
- `cancel()` closes an open frame without collecting and without a report, as if it was never begun: the collection it held back runs where allocation starts it. A later `end` without `begin` reports since the cancelled `begin`. On a frame that is not open it does nothing. It takes one short lock and allocates nothing.
- While a frame is open on any thread, a minor collection that allocation would start waits until half the young budget more has been handed out. Past that it runs where it falls, so the young generation stays bounded. Frames open on several threads all hold the collection back; it resumes when the last one closes. An open frame holds it back until `end` or `cancel` closes it, or until the thread that opened it ends: a thread that ends releases the frames it opened, and their later `end` or `cancel` closes nothing more. A concurrent mark (refs-lang 7.5) keeps running on the collector's thread meanwhile and finishes when it is done, which may be inside a frame.
- `end(idle_ms)` closes the frame, with `idle_ms` milliseconds left before the next one is due. It first sweeps what a concurrent mark left, keeping time for a collection. Then, when no concurrent mark is running, it runs a minor collection if the young bytes plus what every thread allocated during the frame would pass the young budget (the next such frame would start one) and the estimate of 1.6.11 says it fits in what is left of `idle_ms` (`collected`). When the young generation is already full, it collects whatever the cost (`collected` and `forced`). When the old generation is due a full collection, that minor collection starts a concurrent mark instead; a full collection that would stop the world throughout runs only once the young generation is full. The sweep and the collection go by estimates, not a deadline: a sweep step or the collection may run past `idle_ms`, and a forced collection takes what it takes. It allocates nothing.
- `end` without `begin` reports what happened since `new` or the last `end` (or the cancelled `begin`).

The report:

- `pauses` and `pause_ns` count every pause between the frame's start (`begin`, else `new` or the previous `end`) and the return of `end`, on any thread, `end`'s own collection included.
- `max_pause_ns` is the longest of those pauses, however many there were. The thread that starts a frame watches the longest pause since; it watches for up to four frames at a time, so up to four frames nested on one thread are exact, and so is a frame that moved to another thread while the one that started it runs. Past that, the oldest frame of the thread, or a frame whose starting thread ended, gets the longest of its pauses the ring (1.6.17) still holds and of those since the thread's newer frames started.
- `over_budget` is `max_pause_ns` greater than the budget given to `new`.
- `allocated` counts the calling thread only (`thread_allocated`); the decision in `end` uses every thread's (`allocated`).
- `young_used` is `young_used / young_room` of 1.6.16 after `end`, capped at 1: 1 when there is no room, or when the next allocation may start a collection.

```nabi
use bare::gc;

let frame = gc::Frame::new(1.0);                // pauses of about 1 ms
loop {
    frame.begin();
    update();
    draw();
    let done = frame.end(frame_left_ms());      // the idle time before the next frame
    if done.over_budget { log_pause(done.max_pause_ns); }
}
```

## 1.6.19. `heap_profile` - what uses the heap

```nabi
// bare::gc
fn heap_profile() -> List<u8>;
```

It returns the heap as it is now: every live object's type and size, and what refers to it. `nabi inspect` prints the bytes, written to a file ([refs-lang 9.9.14](../../refs-lang/009-tools/909-debug-tools.md#9914-package-inspection)).

- It stops every thread for a full collection and a walk over the heap, so it is for moments when a pause does not matter.
- The types have names in a program built with `nabi build --heap-profile`.
- Where the objects were allocated is recorded only in a program started with `NABIR_HEAP_PROFILE=<file>` or by `nabi run --heap-profile`, which also write the profile themselves.
