# 2.27. `panic::` - panics and assertions

`core::panic` holds the functions that end the program on a bug: the three compiler hooks and the assertions built on them. A panic prints a message to stderr and ends the process with exit code `101`; it is not an error value and `catch` cannot stop it ([refs-lang 3.14.8](../../refs-lang/003-expressions/314-error-control-flow.md#3148-panics-and-fatal-errors)). All six functions except `oom` are in the prelude.

```nabi
// core::panic
#[lang("panic_fn")] #[track_caller]
pub const fn panic(msg: str) -> !;
#[lang("oom_fn")]
pub const fn oom() -> !;
#[lang("unreachable_fn")] #[track_caller]
pub const fn unreachable() -> !;

#[track_caller]
pub const fn assert(cond: bool, msg: str = "");
#[track_caller]
pub const fn assert_eq<T: PartialEq + Debug>(left: T, right: T, msg: str = "");
#[track_caller]
pub const fn assert_ne<T: PartialEq + Debug>(left: T, right: T, msg: str = "");
```

The model behind them (where the compiler calls the hooks, OOM, the automatic `unreachable`) is in [2.14.5](214-error.md); this page specifies each function. A program that wants to see a panic before the process ends sets a hook with `std::panic::set_hook` ([3.12](../300-std/312-panic.md)).

## 2.27.1. `panic`

`panic(msg)` prints the report and ends the process with exit code `101`. It never returns: its type `!` fits any expected type, so it can stand where a value is needed.

```text
thread 'main' panicked at src/main.nabi:13:43:
bad state
```

The first line names the thread and the location; the second is `msg`. `panic` is `#[track_caller]`: the location is that of the first caller outside a chain of `#[track_caller]` functions, so a panic from `assert` or `unwrap` points at the line that called them, not into the library. `panic` is the `panic_fn` lang item: the panics the compiler inserts (overflow, division by zero, a bounds check, `try!`) go through it, and so do the panics of the standard library.

## 2.27.2. `oom`

`oom()` reports that memory ran out and ends the process with exit code `101`. It is a Fatal error, not a panic: its message is `fatal error: out of memory`, it names no location, and it is not `#[track_caller]`. The runtime's own allocation failures end in the same `nabi_oom` symbol, so both give the same output. `oom` is not in the prelude; a program that detects an allocation failure itself calls `core::panic::oom()`.

## 2.27.3. `unreachable`

`unreachable()` is `panic("internal error: entered unreachable code")`: it marks code the program believes it can never reach, and panics with the caller's location if it is reached after all. It is the `unreachable_fn` lang item, which the compiler places in the dead arms it proves unreachable.

```nabi
fn digit(c: char) -> u32 {
    if !c.is_ascii_digit() { unreachable() }     // the callers pass only digits
    (c as u32) - ('0' as u32)
}
```

## 2.27.4. `assert` / `assert_eq` / `assert_ne`

`assert(cond, msg)` panics when `cond` is `false`. `assert_eq(left, right, msg)` panics when `left == right` is `false`, and `assert_ne(left, right, msg)` when it is `true`. Both operands have the same type `T`, which must be `PartialEq` and `Debug`. The assertions are `#[track_caller]`, so the report names the line of the assertion. `msg` is optional; when it is given, `: msg` follows the first line.

```nabi
fn checked_div(a: i64, b: i64) -> i64 {
    assert(b != 0, "divisor is zero");
    a / b
}

assert_eq(checked_div(7, 2), 3);
assert_eq([1, 2], [1, 3], "lists differ");
```

```text
thread 'main' panicked at src/main.nabi:7:5:
assertion `left == right` failed: lists differ
  left: [1, 2]
 right: [1, 3]
```

| Function    | Message                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------- |
| `assert`    | `assertion failed`, or `assertion failed: <msg>`                                            |
| `assert_eq` | ``assertion `left == right` failed[: <msg>]``, then `  left: <Debug>` and ` right: <Debug>` |
| `assert_ne` | ``assertion `left != right` failed[: <msg>]``, then the same two lines                      |

The operands are formatted with `{:?}` only when the assertion fails. Assertions are always checked: no build profile or optimization level removes them.

## 2.27.5. In constant evaluation

All six are `const fn`, so they may be called from a `const fn` or a constant initializer. A panic reached while the compiler evaluates a constant is a compile error that carries the message:

```nabi
const fn half(n: i64) -> i64 {
    assert(n % 2 == 0, "odd");
    n / 2
}

const H: i64 = half(3);   // error[E0079]: const `H` cannot be evaluated at compile time: panicked: assertion failed: odd
```
