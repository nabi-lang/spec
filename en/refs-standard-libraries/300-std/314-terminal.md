# 3.14. `terminal::` - terminal size and raw mode

`std::terminal` is what a full-screen or key-driven program (an editor, a pager, a game, a prompt with its own line editing) asks of the terminal it runs in: how large it is, and raw mode, in which keys reach standard input one at a time. Whether a stream is a terminal at all is `is_terminal()` of the standard streams, and reading keys without blocking a thread is their async twins ([2.23.8](../200-core/223-io.md#2238-standard-streams)).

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

`size()` is the size in character cells of the terminal standard output is on, else standard error's, else standard input's; `none` when none of the three is a terminal (all redirected to files or pipes, as under a test harness or in CI) and when the terminal reports a zero size. On Unix it is `ioctl(TIOCGWINSZ)`; on Windows the visible window of the console screen buffer (`GetConsoleScreenBufferInfo`, `srWindow`), not its scrollback.

The size changes when the window does. Ask again before each redraw, or on Unix wait for `process::Signal::WindowChange` (`SIGWINCH`) with `process::on_signal` ([3.6](306-process.md)).

## 3.14.2. `raw_mode`

`raw_mode()` switches the terminal on standard input to raw mode and returns a guard; dropping the guard puts the terminal back as it was.

- Unix: the termios of fd 0 loses `ECHO`, `ICANON`, `ISIG`, `IEXTEN`, `ICRNL`, `IXON` and the other input flags `cfmakeraw` clears, with 8-bit characters, `VMIN = 1` and `VTIME = 0`. It is set with `TCSANOW`, so input typed ahead is kept. Output processing (`OPOST`) stays on: `\n` still moves to the start of the next line.
- Windows: the console input mode loses `ENABLE_LINE_INPUT`, `ENABLE_ECHO_INPUT` and `ENABLE_PROCESSED_INPUT` and gains `ENABLE_VIRTUAL_TERMINAL_INPUT`, so keys arrive as the same VT sequences as on Unix (an arrow is `ESC [ A`). Standard output, if a console, gains `ENABLE_VIRTUAL_TERMINAL_PROCESSING`.

In raw mode a read returns as soon as a key is pressed. Ctrl-C arrives as byte 3 and Ctrl-D (Windows: Ctrl-Z) as a byte, not as an interrupt or the end of input. Standard output is still flushed only at a newline on a terminal ([2.23.8](../200-core/223-io.md#2238-standard-streams)): call `flush()` after drawing without one.

Guards nest: raw mode lasts until the last guard is dropped, and only the first saves the settings. The settings also go back when the process ends while a guard is alive: at exit, after a panic (which ends the process without dropping the guard), and when `SIGTERM`, `SIGINT` or `SIGHUP` (Windows: a console close) ends it and the program does not handle that signal. `SIGKILL` and a crash leave the terminal raw.

Errors: `InvalidInput` when standard input is not a terminal, the OS error when the switch fails, `Unsupported` on WASI and in the browser.

## 3.14.3. Platform availability

| Function   | linux/macos/windows | wasm32-wasip2 | wasm32-wasip1-threads | wasm32 (browser) |
|------------|---------------------|---------------|-----------------------|------------------|
| `size`     | ✓                   | `none`        | `none`                | `none`           |
| `raw_mode` | ✓                   | `Unsupported` | `Unsupported`         | `Unsupported`    |

## 3.14.4. Examples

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
