# 2.27. `panic::`：panic 与断言

`core::panic` 存放因 bug 而结束程序的函数：三个编译器钩子，以及建立在它们之上的断言。panic 向 stderr 打印一条消息，并以退出码 `101` 结束进程；它不是错误值，`catch` 无法阻止它（[refs-lang 3.14.8](../../refs-lang/003-expressions/314-error-control-flow.md#3148-panic-与致命错误)）。除 `oom` 之外，六个函数都在 prelude 中。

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

它们背后的模型（编译器在哪里调用这些钩子、OOM、自动插入的 `unreachable`）在 [2.14.5](214-error.md) 中；本页规定每个函数。想在进程结束前看到 panic 的程序可以用 `std::panic::set_hook` 设置钩子（[3.12](../300-std/312-panic.md)）。

## 2.27.1. `panic`

`panic(msg)` 打印报告，并以退出码 `101` 结束进程。它从不返回：其类型 `!` 适合任何期望类型，所以它可以出现在需要值的地方。

```text
thread 'main' panicked at src/main.nabi:13:43:
bad state
```

第一行给出线程和位置；第二行是 `msg`。`panic` 是 `#[track_caller]`：位置是 `#[track_caller]` 函数链之外的第一个调用方的位置，所以来自 `assert` 或 `unwrap` 的 panic 指向调用它们的那一行，而不是库的内部。`panic` 是 `panic_fn` lang item：编译器插入的 panic（溢出、除以零、边界检查、`try!`）都经过它，标准库的 panic 也一样。

## 2.27.2. `oom`

`oom()` 报告内存耗尽，并以退出码 `101` 结束进程。它是致命（Fatal）错误，而不是 panic：其消息是 `fatal error: out of memory`，它不给出位置，也不是 `#[track_caller]`。运行时自身的分配失败也终止于同一个 `nabi_oom` 符号，所以两者的输出相同。`oom` 不在 prelude 中；自行检测到分配失败的程序调用 `core::panic::oom()`。

## 2.27.3. `unreachable`

`unreachable()` 就是 `panic("internal error: entered unreachable code")`：它标记程序认为永远不会到达的代码，如果最终还是到达了，就以调用方的位置触发 panic。它是 `unreachable_fn` lang item，编译器把它放在自己证明为不可达的死分支中。

```nabi
fn digit(c: char) -> u32 {
    if !c.is_ascii_digit() { unreachable() }     // the callers pass only digits
    (c as u32) - ('0' as u32)
}
```

## 2.27.4. `assert` / `assert_eq` / `assert_ne`

`assert(cond, msg)` 在 `cond` 为 `false` 时触发 panic。`assert_eq(left, right, msg)` 在 `left == right` 为 `false` 时触发 panic，`assert_ne(left, right, msg)` 则在其为 `true` 时触发。两个操作数具有相同的类型 `T`，它必须是 `PartialEq` 和 `Debug`。断言是 `#[track_caller]`，所以报告给出断言所在的行。`msg` 是可选的；给出时，第一行后面跟着 `: msg`。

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

| 函数        | 消息                                                                                         |
| ----------- | -------------------------------------------------------------------------------------------- |
| `assert`    | `assertion failed`，或 `assertion failed: <msg>`                                             |
| `assert_eq` | ``assertion `left == right` failed[: <msg>]``，然后是 `  left: <Debug>` 和 ` right: <Debug>` |
| `assert_ne` | ``assertion `left != right` failed[: <msg>]``，然后是同样的两行                              |

操作数只在断言失败时才用 `{:?}` 格式化。断言总是会检查：没有任何构建配置或优化级别会移除它们。

## 2.27.5. 在常量求值中

六个函数都是 `const fn`，所以可以在 `const fn` 或常量初始化表达式中调用。编译器求值常量时遇到的 panic 是一个带有该消息的编译错误：

```nabi
const fn half(n: i64) -> i64 {
    assert(n % 2 == 0, "odd");
    n / 2
}

const H: i64 = half(3);   // error[E0079]: const `H` cannot be evaluated at compile time: panicked: assertion failed: odd
```
