# 3.14. `terminal::`：終端機尺寸與 raw 模式

`std::terminal` 處理全螢幕或按鍵驅動的程式（編輯器、分頁器、遊戲、自帶行編輯的提示字元）向其所在終端機詢問的內容：終端機有多大，以及 raw 模式，也就是按鍵逐一到達標準輸入的模式。一個串流究竟是不是終端機，由標準串流的 `is_terminal()` 回答；不阻塞執行緒地讀取按鍵，由標準串流的非同步版本負責（[2.23.8](../200-core/223-io.md#2238-標準串流)）。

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

`size()` 以字元格為單位，傳回標準輸出所在終端機的尺寸；若標準輸出不是終端機則取標準錯誤的，再不是則取標準輸入的。三者都不是終端機時（都被重新導向到檔案或管線，如在測試工具或 CI 中），以及終端機回報尺寸為零時，傳回 `none`。在 Unix 上它是 `ioctl(TIOCGWINSZ)`；在 Windows 上是主控台螢幕緩衝區的可見視窗（`GetConsoleScreenBufferInfo` 的 `srWindow`），不含捲動區域。

視窗改變時尺寸也隨之改變。每次重繪前重新查詢，或在 Unix 上用 `process::on_signal` 等待 `process::Signal::WindowChange`（`SIGWINCH`）（[3.6](306-process.md)）。

## 3.14.2. `raw_mode`

`raw_mode()` 把標準輸入所在的終端機切換到 raw 模式，並傳回一個守衛；守衛被 drop 時，終端機恢復原狀。

- Unix：fd 0 的 termios 去掉 `ECHO`、`ICANON`、`ISIG`、`IEXTEN`、`ICRNL`、`IXON` 以及 `cfmakeraw` 清除的其他輸入旗標，使用 8 位元字元、`VMIN = 1`、`VTIME = 0`。它以 `TCSANOW` 設定，因此預先鍵入的輸入會保留。輸出處理（`OPOST`）保持開啟：`\n` 仍會移到下一行行首。
- Windows：主控台輸入模式去掉 `ENABLE_LINE_INPUT`、`ENABLE_ECHO_INPUT` 與 `ENABLE_PROCESSED_INPUT`，加上 `ENABLE_VIRTUAL_TERMINAL_INPUT`，因此按鍵以與 Unix 相同的 VT 序列到達（方向鍵為 `ESC [ A`）。標準輸出若是主控台，則加上 `ENABLE_VIRTUAL_TERMINAL_PROCESSING`。

在 raw 模式下，按下一個鍵讀取就立即傳回。Ctrl-C 以位元組 3 到達，Ctrl-D（Windows：Ctrl-Z）也以位元組到達，而不是中斷或輸入結束。標準輸出在終端機上仍只在換行時排清（[2.23.8](../200-core/223-io.md#2238-標準串流)）：繪製內容不含換行時，之後呼叫 `flush()`。

守衛可以巢狀：raw 模式持續到最後一個守衛被 drop，只有第一個守衛保存設定。守衛存活期間行程結束時，設定同樣會恢復：結束時、panic 之後（panic 結束行程而不 drop 守衛），以及程式未處理的 `SIGTERM`、`SIGINT` 或 `SIGHUP`（Windows：關閉主控台）結束行程時。`SIGKILL` 與當機會讓終端機停留在 raw 模式。

錯誤：標準輸入不是終端機時為 `InvalidInput`，切換失敗時為作業系統錯誤，在 WASI 與瀏覽器中為 `Unsupported`。

## 3.14.3. 平台可用性

| 函式       | linux/macos/windows | wasm32-wasip2 | wasm32-wasip1-threads | wasm32（瀏覽器） |
|------------|---------------------|---------------|-----------------------|------------------|
| `size`     | ✓                   | `none`        | `none`                | `none`           |
| `raw_mode` | ✓                   | `Unsupported` | `Unsupported`         | `Unsupported`    |

## 3.14.4. 範例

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
