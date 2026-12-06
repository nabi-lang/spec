# 3.14. `terminal::`: 터미널 크기와 raw 모드

`std::terminal`은 전체 화면을 쓰거나 키로 움직이는 프로그램(편집기, pager, 게임, 줄 편집을 직접 하는 프롬프트)이 자기가 도는 터미널에 묻는 것을 다룹니다. 터미널의 크기와, 키가 하나씩 표준 입력에 닿는 raw 모드입니다. 스트림이 애초에 터미널인지는 표준 스트림의 `is_terminal()`이 알려 주고, 스레드를 막지 않고 키를 읽는 것은 표준 스트림의 async 짝이 맡습니다([2.23.8](../200-core/223-io.md#2238-표준-스트림)).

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

`size()`는 표준 출력이 붙은 터미널, 없으면 표준 오류, 그것도 없으면 표준 입력의 터미널 크기를 문자 칸 단위로 돌려줍니다. 셋 중 어느 것도 터미널이 아니면(테스트 하네스나 CI처럼 모두 파일이나 파이프로 돌려진 경우) `none`이고, 터미널이 크기를 0으로 알릴 때도 `none`입니다. Unix에서는 `ioctl(TIOCGWINSZ)`이고, Windows에서는 콘솔 화면 버퍼의 보이는 창(`GetConsoleScreenBufferInfo`의 `srWindow`)이며 스크롤백은 들어가지 않습니다.

크기는 창이 바뀌면 같이 바뀝니다. 다시 그릴 때마다 새로 묻거나, Unix에서는 `process::on_signal`로 `process::Signal::WindowChange`(`SIGWINCH`)를 기다립니다([3.6](306-process.md)).

## 3.14.2. `raw_mode`

`raw_mode()`는 표준 입력의 터미널을 raw 모드로 바꾸고 가드를 돌려줍니다. 가드가 drop되면 터미널은 원래대로 돌아갑니다.

- Unix: fd 0의 termios에서 `ECHO`, `ICANON`, `ISIG`, `IEXTEN`, `ICRNL`, `IXON`과 `cfmakeraw`가 끄는 나머지 입력 플래그를 끄고, 8비트 문자, `VMIN = 1`, `VTIME = 0`으로 둡니다. `TCSANOW`로 설정하므로 미리 입력해 둔 내용은 남습니다. 출력 처리(`OPOST`)는 켜 둡니다. `\n`은 여전히 다음 줄의 처음으로 갑니다.
- Windows: 콘솔 입력 모드에서 `ENABLE_LINE_INPUT`, `ENABLE_ECHO_INPUT`, `ENABLE_PROCESSED_INPUT`을 끄고 `ENABLE_VIRTUAL_TERMINAL_INPUT`을 켜므로, 키가 Unix와 같은 VT 시퀀스로 들어옵니다(화살표는 `ESC [ A`). 표준 출력이 콘솔이면 `ENABLE_VIRTUAL_TERMINAL_PROCESSING`을 켭니다.

raw 모드에서는 키를 누르는 즉시 읽기가 돌아옵니다. Ctrl-C는 바이트 3으로, Ctrl-D(Windows: Ctrl-Z)는 바이트로 들어오며, 인터럽트나 입력의 끝이 되지 않습니다. 표준 출력은 여전히 터미널에서 줄바꿈 때만 비워지므로([2.23.8](../200-core/223-io.md#2238-표준-스트림)), 줄바꿈 없이 그린 뒤에는 `flush()`를 호출합니다.

가드는 겹쳐 쓸 수 있습니다. raw 모드는 마지막 가드가 drop될 때까지 이어지고, 설정을 저장하는 것은 첫 가드뿐입니다. 가드가 살아 있는 동안 프로세스가 끝나도 설정은 돌아갑니다. 종료할 때, panic 뒤(panic은 가드를 drop하지 않고 프로세스를 끝냅니다), 그리고 프로그램이 처리하지 않는 `SIGTERM`, `SIGINT`, `SIGHUP`(Windows: 콘솔 닫기)이 프로세스를 끝낼 때입니다. `SIGKILL`과 크래시는 터미널을 raw 모드로 남깁니다.

오류: 표준 입력이 터미널이 아니면 `InvalidInput`, 전환이 실패하면 OS 오류, WASI와 브라우저에서는 `Unsupported`입니다.

## 3.14.3. 플랫폼 가용성

| 함수       | linux/macos/windows | wasm32-wasip2 | wasm32-wasip1-threads | wasm32 (browser) |
|------------|---------------------|---------------|-----------------------|------------------|
| `size`     | ✓                   | `none`        | `none`                | `none`           |
| `raw_mode` | ✓                   | `Unsupported` | `Unsupported`         | `Unsupported`    |

## 3.14.4. 사용 예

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
