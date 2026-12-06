# 3.15. `backtrace::`：捕获调用栈

`std::backtrace` 在程序请求的地方取得当前线程上正在进行的调用：每个帧的函数，以及该调用的源路径和行号。它读取与 panic 栈回溯相同的帧指针遍历和函数表（[refs-lang 9.9.6](../../refs-lang/009-tools/909-debug-tools.md#panic-栈回溯)），不需要 `-g`。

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

`Backtrace::capture()` 遵循 panic 栈回溯的开关 `NABI_BACKTRACE`（[refs-lang 4.14.13](../../refs-lang/004-functions/414-throws.md#41413-panic-与致命错误)）：为 `1` 或 `full` 时捕获调用栈；未设置、为空或为 `0` 时不做任何遍历，返回一个状态为 `Disabled` 的空栈回溯。因此程序可以把 `capture()` 留在错误路径中，只在用户请求栈回溯时才付出代价。`Backtrace::force_capture()` 不管该变量如何都会捕获。`Backtrace::disabled()` 是一个 `Disabled` 的空栈回溯。

帧是栈上的 Nabi 函数，从最内层开始，从 `capture` 的调用方开始（`std::backtrace` 自己的帧被省略），最多 256 个。与 panic 的遍历一样，遍历在第一个不是 Nabi 代码的帧处停止。包裹程序 `main` 的 C 入口不单独成为一个帧。

- `status()` 在取得了帧时为 `Captured`，在上述情况下为 `Disabled`，在没有可取的帧时为 `Unsupported`：wasm32 和没有操作系统的目标（没有帧遍历），以及由其他链接器（`NABI_CC`）链接、因而没有函数表的程序。
- 被内联到调用方中的函数没有自己的帧；调用方的帧给出调用它的那一行。帧的 `file` 和 `line` 是该帧所命名的函数中那次调用的位置，调用被内联进该函数时也是如此。
- 在行表中该处没有行的函数（编译器生成的函数），其 `file` 和 `line` 为 `none`。

## 3.15.2. 打印

`Frame` 显示为 `name at path:line`（没有位置时只有名称）。`Backtrace` 的显示与不带标题的 panic 栈回溯相同：每个帧一行，带有其序号，位置在其下一行。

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

`Disabled` 的栈回溯显示为 `disabled backtrace (set NABI_BACKTRACE=1 to capture one)`，`Unsupported` 的栈回溯显示为 `unsupported backtrace`，各占一行。`Frame`、`Backtrace` 和 `BacktraceStatus` 实现 `Debug`；`Frame` 和 `Backtrace` 实现 `Clone`。

运行时一侧是 `nabi_backtrace_capture` 以及为帧命名的那些函数（[refs-lang 8.5.12](../../refs-lang/008-abi/805-extern-symbols.md#8512-辅助符号附录资料性)）。
