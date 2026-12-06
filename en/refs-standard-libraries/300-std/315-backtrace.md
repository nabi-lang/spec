# 3.15. `backtrace::` - capturing the call stack

`std::backtrace` takes the calls in progress on the current thread, where the program asks: each frame's function and the source path and line of its call. It reads the same frame-pointer walk and function table as a panic's backtrace ([refs-lang 9.9.6](../../refs-lang/009-tools/909-debug-tools.md#panic-backtraces)), and needs no `-g`.

```nabi
// std::backtrace
pub struct Frame {
    pub address: usize;         // the return address into the function
    pub name: str;              // the function's Nabi path
    pub file: str | none;       // the call's source path, when known
    pub line: u32 | none;       // and its line
}

pub enum BacktraceStatus { Captured, Disabled, Unsupported }

pub struct Backtrace { .. }
impl Backtrace {
    pub fn capture() -> Backtrace;
    pub fn force_capture() -> Backtrace;
    pub fn disabled() -> Backtrace;
    pub fn status(self) -> BacktraceStatus;
    pub fn frames(self) -> List<Frame>;
}
```

## 3.15.1. `capture` / `force_capture`

`Backtrace::capture()` follows `NABI_BACKTRACE`, the switch of panic backtraces ([refs-lang 4.14.13](../../refs-lang/004-functions/414-throws.md#41413-panics-and-fatal-errors)): with `1` or `full` it captures the stack, and unset, empty or `0` it returns an empty backtrace whose status is `Disabled` without walking anything. A program can leave `capture()` in its error paths and pay for it only when the user asks for backtraces. `Backtrace::force_capture()` captures whatever the variable says. `Backtrace::disabled()` is an empty `Disabled` backtrace.

The frames are the Nabi functions on the stack, innermost first, starting at the caller of `capture` (the frames of `std::backtrace` itself are left out), at most 256. The walk stops at the first frame that is not Nabi code, as a panic's does. The C entry around the program's `main` is not a frame of its own.

- `status()` is `Captured` when the frames were taken, `Disabled` as above, and `Unsupported` when there is no frame to take: on wasm32 and on targets without an OS (which have no frame walk), and in a program linked by another linker (`NABI_CC`), which has no function table.
- A function inlined into its caller has no frame of its own; the caller's frame gives the line of the call to it. A frame's `file` and `line` are the call's in the function the frame names, also where the call was inlined into it.
- `file` and `line` are `none` for a function without a row in the line table there (a function the compiler generates).

## 3.15.2. Printing

A `Frame` displays as `name at path:line` (the name alone without a position). A `Backtrace` displays as a panic's backtrace without its header: a line per frame with its index, and below it the position.

```nabi
use std::backtrace::Backtrace;

fn check(n: i64) {
    if n < 0 {
        eprint(f"{Backtrace::force_capture()}");
    }
}

fn main() {
    check(-1);
}
```

```text
   0: check
             at main.nabi:5
   1: main
             at main.nabi:10
```

A `Disabled` backtrace displays as `disabled backtrace (set NABI_BACKTRACE=1 to capture one)` and an `Unsupported` one as `unsupported backtrace`, each on a line of its own. `Frame`, `Backtrace` and `BacktraceStatus` implement `Debug`; `Frame` and `Backtrace` implement `Clone`.

The runtime side is `nabi_backtrace_capture` and the functions that name a frame ([refs-lang 8.5.12](../../refs-lang/008-abi/805-extern-symbols.md#8512-auxiliary-symbols-appendix-non-normative)).
