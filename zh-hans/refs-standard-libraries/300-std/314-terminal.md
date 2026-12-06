# 3.14. `terminal::`：终端尺寸与 raw 模式

`std::terminal` 处理全屏或按键驱动的程序（编辑器、分页器、游戏、自带行编辑的提示符）向其所在终端询问的内容：终端有多大，以及 raw 模式，即按键逐个到达标准输入的模式。一个流究竟是不是终端，由标准流的 `is_terminal()` 回答；不阻塞线程地读取按键，由标准流的异步版本负责（[2.23.8](../200-core/223-io.md#2238-标准流)）。

```nabi
// std::terminal
pub struct Size {
    pub cols: u16;      // characters per line
    pub rows: u16;      // lines on the screen
}                       // Clone, Copy, PartialEq, Eq, Hash, Debug

pub fn size() -> Size | none;

#[must_use]
pub struct RawMode { .. }   // Drop, Debug
pub fn raw_mode() throws (IoError) -> RawMode;
```

## 3.14.1. `size`

`size()` 以字符单元为单位，返回标准输出所在终端的尺寸；若标准输出不是终端则取标准错误的，再不是则取标准输入的。三者都不是终端时（都被重定向到文件或管道，如在测试工具或 CI 中），以及终端报告尺寸为零时，返回 `none`。在 Unix 上它是 `ioctl(TIOCGWINSZ)`；在 Windows 上是控制台屏幕缓冲区的可见窗口（`GetConsoleScreenBufferInfo` 的 `srWindow`），不含回滚区域。

窗口改变时尺寸也随之改变。每次重绘前重新查询，或在 Unix 上用 `process::on_signal` 等待 `process::Signal::WindowChange`（`SIGWINCH`）（[3.6](306-process.md)）。

## 3.14.2. `raw_mode`

`raw_mode()` 把标准输入所在的终端切换到 raw 模式，并返回一个守卫；守卫被 drop 时，终端恢复原状。

- Unix：fd 0 的 termios 去掉 `ECHO`、`ICANON`、`ISIG`、`IEXTEN`、`ICRNL`、`IXON` 以及 `cfmakeraw` 清除的其他输入标志，使用 8 位字符、`VMIN = 1`、`VTIME = 0`。它以 `TCSANOW` 设置，因此预先键入的输入会保留。输出处理（`OPOST`）保持开启：`\n` 仍然移到下一行行首。
- Windows：控制台输入模式去掉 `ENABLE_LINE_INPUT`、`ENABLE_ECHO_INPUT` 和 `ENABLE_PROCESSED_INPUT`，加上 `ENABLE_VIRTUAL_TERMINAL_INPUT`，因此按键以与 Unix 相同的 VT 序列到达（方向键为 `ESC [ A`）。标准输出若是控制台，则加上 `ENABLE_VIRTUAL_TERMINAL_PROCESSING`。

在 raw 模式下，按下一个键读取就立即返回。Ctrl-C 以字节 3 到达，Ctrl-D（Windows：Ctrl-Z）也以字节到达，而不是中断或输入结束。标准输出在终端上仍只在换行时刷新（[2.23.8](../200-core/223-io.md#2238-标准流)）：绘制内容不含换行时，之后调用 `flush()`。

守卫可以嵌套：raw 模式持续到最后一个守卫被 drop，只有第一个守卫保存设置。守卫存活期间进程结束时，设置同样会恢复：退出时、panic 之后（panic 结束进程而不 drop 守卫），以及程序未处理的 `SIGTERM`、`SIGINT` 或 `SIGHUP`（Windows：关闭控制台）结束进程时。`SIGKILL` 和崩溃会让终端停留在 raw 模式。

错误：标准输入不是终端时为 `InvalidInput`，切换失败时为操作系统错误，在 WASI 和浏览器中为 `Unsupported`。

## 3.14.3. 平台可用性

| 函数       | linux/macos/windows | wasm32-wasip2 | wasm32-wasip1-threads | wasm32（浏览器） |
|------------|---------------------|---------------|-----------------------|------------------|
| `size`     | ✓                   | `none`        | `none`                | `none`           |
| `raw_mode` | ✓                   | `Unsupported` | `Unsupported`         | `Unsupported`    |

## 3.14.4. 示例

```nabi
use core::io::IoError;
use std::terminal;

// One key, read without echo; the task waits, its thread does not.
async fn key() throws (IoError) -> u8 {
    if let s: terminal::Size = terminal::size() {
        println(f"{s.cols}x{s.rows}");
    }
    let _raw = try terminal::raw_mode();
    print("press a key: ");
    try io::stdout().flush();
    let b = List::filled(1, 0u8);
    _ = try await io::stdin().read_async(b);
    println("");
    b[0]
}   // `_raw` is dropped: line mode and echo are back
```
