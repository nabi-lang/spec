# 3.6. `process::`: 자식 프로세스

`std::process` 모듈은 자식 프로세스를 띄우고 신호를 다룹니다. 기본 골격은 Rust의 `Command` builder 패턴을 따릅니다. 그 위에 현대적인 안전장치인 `pidfd`, `kill_on_drop`, `posix_spawn` 빠른 경로를 더해 더 견고하게 만들었습니다.

## 3.6.1. `Command` 빌더

먼저 자식 프로세스의 청사진인 `Command` struct입니다. 실행할 프로그램, 인자, 환경 변수, 표준 입출력 연결 방식 같은 설정을 차례로 쌓은 뒤 프로세스를 띄웁니다.

경로 매개변수는 tier 공통 [인자 규약](README.md#인자-규약)을 따릅니다(`Path`는 `P: AsPath`).

```nabi
#[must_use]
struct Command { /* opaque: 프로그램, 인자, 환경, stream, cwd, 옵션 */ }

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

    fn kill_on_drop(self, on: bool) -> Command;         // 띄운 Child 가 해제될 때 kill (Drop)
    fn process_group(self, pgid: i32) -> Command;      // 0: 자식이 이끄는 새 그룹 (3.6.6)
    fn pty(self, size: terminal::Size) -> Command;      // 새 의사 터미널에서 실행 (3.6.6)
    // unix: CommandExt (3.10.5)

    // 실행
    fn spawn(self) throws (IoError) -> Child;
    fn output(self) throws (IoError) -> Output;          // 대기 + 수집: Inherit 인 stdout / stderr 는 pipe, Inherit 인 stdin 은 null, Piped 인 stdin 은 바로 닫힘(자식은 입력 끝을 봄)
    fn status(self) throws (IoError) -> ExitStatus;      // wait, no output
    async fn output_async(self) throws (IoError) -> Output;
    async fn status_async(self) throws (IoError) -> ExitStatus;
}

#[non_exhaustive]
enum Stdio {
    Inherit,                   // 부모 fd 그대로 (default)
    Null,                      // /dev/null
    Piped,                     // pipe, Child 에서 읽기/쓰기 가능
    File(File),                // 이 파일, 이제부터 명령이 소유
}

struct Output {
    status: ExitStatus;
    stdout: List<u8>;
    stderr: List<u8>;
}                                        // + Clone, PartialEq, Eq, Debug
```

빌더 메서드는 바뀐 명령을 돌려주고, 호출한 쪽 명령은 그대로 둡니다. 그래서 `Command`의 복사본들은 서로 독립입니다. `let a = base.arg("x")` 뒤에도 `base`에는 `x`가 없습니다. 안에 든 `Stdio::File`은 affine이지만 `Command`는 affine이 아닙니다([2.13.4](../200-core/213-marker.md)). 그 파일만은 예외로 모든 복사본이 함께 씁니다(아래). 결과를 버린 빌더 호출(`base.arg("x");`)은 아무것도 바꾸지 않고 경고를 냅니다(`#[must_use]`).

`Stdio`는 네 가지입니다. 부모의 fd를 그대로 물려주는 `Inherit`, 출력을 모두 버리는 `Null`, 양방향 통신용 `Piped`, 열린 파일을 연결하는 `File`입니다.

`Stdio::File`로 옮긴 `File`은 프로그램이 아니라 명령의 것입니다. 다른 `File` 이동과 같이 이 이동은 값을 소비하고([2.13.4](../200-core/213-marker.md)), 프로그램은 그 파일을 닫지 않습니다. 명령을 실행하면(`spawn`, `output`, `status`와 그 `_async` 쌍둥이) 자식을 띄운 직후 부모 쪽 사본을 닫고, 띄우기에 실패해도 닫습니다. 자식은 자기 사본을 따로 가집니다. 이때 닫기가 실패하면 그 실행의 `IoError`가 됩니다. 이미 띄운 자식은 먼저 죽이고 회수하므로 잃어버리는 `Child`는 없습니다. 앞선 실행이 파일을 닫은 명령의 복사본은 실행하지 않고 `InvalidInput`으로 실패합니다. 실행마다 따로 파일을 주세요(`File::try_clone`). 한 번도 실행하지 않은 명령의 파일은 프로그램이 끝날 때까지 열려 있습니다. 수집기는 메모리를 해제할 뿐 아무것도 닫지 않습니다.

파일을 담은 `Stdio`도 affine입니다. 받는 builder 호출이 그 값을 명령으로 옮깁니다. `Stdio::File` 값 하나를 두 명령에, 또는 한 명령의 두 스트림에(`.stdout(s).stderr(s)`) 주면 컴파일 에러(`E0133`)입니다. 각자 자기 파일을 주세요(`Stdio::File(try f.try_clone())`). `Stdio::Inherit`, `Null`, `Piped`는 아무것도 담지 않으므로 몇 번이든 줄 수 있습니다. `Stdio`는 `Close`를 구현합니다. 명령에 주지 않은 `Stdio::File`은 그 `File`처럼 프로그램이 닫습니다(`try s.close()`).

### `run`

```nabi
pub fn run<P: AsPath>(program: P, args: List<str> = []) throws (IoError | ExitStatusError | Utf8Error) -> str;
```

`Command` 위의 편한 형태입니다. `program`을 `args`로 `Command::output`처럼 실행하고 stdout을 텍스트로 돌려줍니다. 성공이 아닌 상태는 `ExitStatusError`(`status()`, 잘못된 UTF-8을 바꾼 텍스트 `stderr()`, `message()`)를 던지고, UTF-8이 아닌 stdout은 `Utf8Error`를 던집니다. `let out = try process::run("git", ["log", "-1"]);`(Python의 `subprocess.run(.., check=True, capture_output=True, text=True).stdout`).

## 3.6.2. `Child`

`spawn`이 성공하면 실행 중인 프로세스의 핸들인 `Child`를 돌려줍니다. 이 핸들로 표준 입출력 스트림에 접근하거나, 종료를 기다리거나, 신호를 보낼 수 있습니다.

```nabi
struct Child { /* opaque: pid, 아직 꺼내지 않은 pipe 스트림 */ }

impl Child {
    fn id(self) -> u32;                                  // pid
    fn take_stdin(ref self) -> ChildStdin | none;        // none: Piped 가 아니거나 이미 꺼냄
    fn take_stdout(ref self) -> ChildStdout | none;
    fn take_stderr(ref self) -> ChildStderr | none;
    fn take_pty(ref self) -> Pty | none;                 // none: Command::pty 가 없거나 이미 가져감
    fn kill(self) throws (IoError);
    fn wait(ref self) throws (IoError) -> ExitStatus;
    async fn wait_async(ref self) throws (IoError) -> ExitStatus;
    fn try_wait(self) throws (IoError) -> ExitStatus | none;

    // Linux: pidfd, ChildExt (3.10.5)
    // Windows: send_ctrl_break, ChildExt (3.10.7)

    fn send_signal(self, sig: Signal) throws (IoError);  // Windows: Kill, Terminate 만
    fn signal_group(self, sig: Signal) throws (IoError); // 자식의 프로세스 그룹 (3.6.6)
    fn handle(self) -> ChildHandle;                      // 다른 스레드나 task 에서 자식에게 시그널을 보냄
}

struct ChildHandle { /* opaque: pid */ }                 // Send + Sync; 복사는 공짜

impl ChildHandle {
    fn id(self) -> u32;                                  // pid
    fn kill(self) throws (IoError);
    fn send_signal(self, sig: Signal) throws (IoError);  // Windows: Kill, Terminate 만
    fn signal_group(self, sig: Signal) throws (IoError); // 자식의 프로세스 그룹 (3.6.6)
}

impl ChildStdin {                        // 자식 stdin pipe 의 쓰기 끝, impl io::Write + io::Close, io::AsyncWrite + io::AsyncClose
    fn close(self) throws (IoError);     // 자식은 입력 끝을 읽음
}
impl ChildStdout {                       // 자식 stdout pipe 의 읽기 끝, impl io::Read + io::Close, io::AsyncRead + io::AsyncClose
    fn close(self) throws (IoError);
}
impl ChildStderr {                       // 자식 stderr pipe 의 읽기 끝, impl io::Read + io::Close, io::AsyncRead + io::AsyncClose
    fn close(self) throws (IoError);
}
// + 세 pipe 모두 AsRawFd, IntoRawFd (unix), AsRawHandle, IntoRawHandle (Windows): 3.10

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

종료 결과는 불투명 타입 `ExitStatus`에 담깁니다. `code()`가 `none`이면 Unix에서 신호로 종료되었다는 뜻입니다. 그 신호는 `signal()`(`ExitStatusExt`, Unix에서 prelude에 있음)이 `Signal`로 알려 줍니다.

## 3.6.3. 사용 예

```nabi
use std::process::{Command, Stdio};

// 단순 실행
let status = try Command::new("ls").arg("-la").status();
if !status.success() { panic("ls failed") };

// 출력 수집
let output = try Command::new("git")
    .args(["log", "--oneline", "-10"])
    .output();
let log = try str::from_utf8(output.stdout);

// pipe 통한 입출력
let child = try Command::new("grep")
    .arg("error")
    .stdin(Stdio::Piped)
    .stdout(Stdio::Piped)
    .spawn();

let stdin = child.take_stdin() ?? panic("stdin not piped");
try stdin.write_all(input_bytes);
try stdin.close();                                       // 입력 끝: grep 이 끝날 수 있음
let stdout = child.take_stdout() ?? panic("stdout not piped");
let result = try stdout.read_to_end();
try stdout.close();
try child.wait();

// 파일로 출력: 명령이 파일을 가져가고 우리 쪽 사본을 닫음
let log = try File::create("ls.txt");
try Command::new("ls").stdout(Stdio::File(log)).status();

// kill_on_drop 으로 process leak 방지
using child = try Command::new("long_running")
        .kill_on_drop(true)
        .spawn() {
    // 에러 전파 / early return 시에도 child kill 보장
}    // ← using 해제 시 Drop → kill
```

마지막 예처럼 `kill_on_drop`을 켠 `Child`를 `using`으로 묶으면 에러 전파나 조기 반환 같은 흐름에서도 자식이 함께 정리됩니다. 소유자가 `Child`를 해제하는 곳, 곧 `using` 블록의 끝이나 소유자가 스코프를 떠나는 곳에서 `Drop`이 자식을 죽입니다([2.13.4](../200-core/213-marker.md)). `ChildStdin` / `ChildStdout` / `ChildStderr`는 파이프의 파일 핸들입니다. `File`과 같은 방식으로 읽고 씁니다. `Child`는 `Piped` 스트림을 들고 있다가 `take_stdin` / `take_stdout` / `take_stderr`가 하나를 넘겨주면 그 자리에 `none`을 남깁니다. 그때부터 파이프는 꺼낸 쪽의 것이고, `File`처럼 직접 닫아야 합니다. 꺼내지 않은 파이프는 `Child`가 해제되는 곳에서 닫힙니다. `wait`는 `Child`가 아직 들고 있는 stdin을 먼저 닫으므로 입력 끝까지 읽는 자식도 끝날 수 있습니다. 꺼낸 stdin은 꺼낸 쪽이 `wait` 전에 닫습니다.

`Child`는 affine입니다([2.13.4](../200-core/213-marker.md)). 소유자 하나가 pipe를 들고 자식을 기다립니다. 소유자가 기다리는 동안 다른 곳에서 자식을 멈추려면(타임아웃, 종료 시그널) `handle()`로 `ChildHandle`을 받아 다른 스레드나 task로 보냅니다. 핸들은 아무것도 소유하지 않습니다. pipe도, 기다리기도, 닫을 것도 없고 시그널만 보냅니다. `wait` / `try_wait`는 핸들로 진행 중인 `send_signal` / `kill` 호출이 돌아온 뒤에야 자식을 회수하므로, 시그널이 재사용된 pid나 pidfd에 닿는 일은 없습니다. 자식이 끝나 회수되는 중에 보낸 `send_signal`이나 `kill`은 아무 일도 하지 않습니다.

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

`wait_async`는 스레드가 아니라 task를 중단합니다. 자식이 끝나면 I/O 드라이버([refs-lang 7.7.1](../../refs-lang/007-runtime/707-io-and-timer.md#771-io-멀티플렉싱))가 task를 깨웁니다. Linux에서는 pidfd로, macOS와 FreeBSD에서는 kqueue의 `EVFILT_PROC`로, Windows에서는 프로세스 핸들에 건 스레드 풀 대기로 깨우며, 깨어난 task가 자식을 회수합니다. 이 중 아무것도 없는 곳(pidfd 없음, `NABIR_IO_LANE=1`)에서는 블로킹 레인의 스레드가 기다리고 회수합니다. 어느 쪽이든 상태는 같고, 취소된 `wait_async`는 상태를 다음 대기에 남깁니다.

## 3.6.4. 최신 추가 기능: pidfd / posix_spawn / CLOEXEC

표준 라이브러리는 builder 패턴 위에 몇 가지 현대적인 보강을 더합니다. 각 기능의 의미와 효과는 다음과 같습니다.

| 기능                    | 의미                         | 효과                        |
| ----------------------- | ---------------------------- | --------------------------- |
| `posix_spawn` 빠른 경로 | fork+exec 대신 syscall       | 큰 프로세스에서도 빨리 띄움 |
| `pidfd` (Linux 5.3+)    | pid 대신 fd로 추적           | 경쟁 없는 신호              |
| `CLOEXEC` 기본값        | 모든 fd가 자동 close-on-exec | fd 누수 방지                |
| `kill_on_drop`          | 소유자가 해제할 때 kill      | 프로세스 누수 방지          |

이 결정은 모두 fd 누수, 프로세스 누수, 신호 경쟁을 줄이는 쪽을 향합니다.

`Command::env`를 써도 프로그램은 자식이 아니라 부모의 `PATH`에서 찾습니다.

## 3.6.5. 신호 처리(고급)

한 단계 더 내려가면 신호 처리 함수가 있습니다.

```nabi
#[non_exhaustive]
enum Signal {
    Hangup, Interrupt, Quit, IllegalInstruction, Trap, Abort, Bus, FloatingPoint, Kill,
    Segmentation, Pipe, Alarm, Terminate, User1, User2, Child, Continue, Stop,
    TerminalStop, TerminalInput, TerminalOutput, Urgent, CpuLimit, FileSizeLimit,
    VirtualAlarm, Profile, WindowChange, Io, BadSyscall,
}                                        // SIGHUP .. SIGSYS

impl Signal {
    fn number(self) -> i32;              // OS 의 번호 (SIGHUP = 1, ..; Linux 의 것, 아니면 BSD 의 것)
}                                        // + Clone, Copy, PartialEq, Eq, Hash, Debug

fn on_signal(sig: Signal, handler: fn() + Send + Sync) throws (SignalError);
fn send_signal(pid: u32, sig: Signal) throws (IoError);
fn raise(sig: Signal) throws (IoError);  // Windows: Interrupt, Hangup 만
fn id() -> u32;                          // 이 프로세스의 id. wasm32 에는 없으므로 panic
fn exit(code: i32) -> !;                 // 런타임 nabi_exit 로 즉시 종료; finally 와 Drop 은 돌지 않음 (refs-lang 4.16)
fn abort() -> !;                         // 비정상 종료 (SIGABRT); 아무것도 정리하지 않음

struct SignalError { .. }                // 비공개 필드 (0.5.10)
impl SignalError {
    fn signal(self) -> Signal;           // 설치하려던 신호
    fn os_code(self) -> i32 | none;      // errno (Windows: 에러 코드); 디스패처 스레드를 띄우지 못했으면 none
    fn message(self) -> str;
}
// + Display, Debug, Error, PartialEq, Eq, Clone
```

`on_signal`의 핸들러는 신호 문맥(signal handler) 안에서 돌지 않습니다. 런타임이 신호를 받아 전용 디스패처 스레드 `nabi-signal`로 넘깁니다. 핸들러는 그 스레드에서 일반 함수처럼 실행됩니다. 그래서 핸들러는 `Send`여야 하고, 보관해 두었다가 신호마다 부르므로 `Sync`이기도 해야 합니다. 할당하거나 락을 잡아도 됩니다. 같은 신호에 `on_signal`을 다시 호출하면 핸들러가 바뀝니다. 핸들러가 없는 `SIGTERM`, `SIGINT`, `SIGHUP`도 프로세스가 그 신호로 종료되기 전에 stdout 버퍼를 써 내보냅니다([2.23.8](../200-core/223-io.md#2238-표준-스트림)). 핸들러가 있으면 프로세스를 끝낼지는 핸들러가 정하고, `exit`이 버퍼를 비웁니다. `Signal`은 어느 OS에서나 신호를 이름으로 가리킵니다. `Command::process_group`과 `Child::signal_group`은 자식과 자식이 시작한 프로세스에 함께 신호를 보냅니다(3.6.6).

Windows에서는 콘솔 이벤트를 신호에 대응합니다. Ctrl-C → `Interrupt`(2), 콘솔 닫기 / 로그오프 / 종료 → `Hangup`(1)입니다. Ctrl-Break에는 `Signal`이 없고, `os::windows::process::on_ctrl_break`가 받습니다([3.10.7](310-os.md#3107-oswindowsprocess-ctrl-break)). `send_signal`은 `Signal::Kill`과 `Signal::Terminate`만 보내며 둘 다 `TerminateProcess`(종료 코드 1)입니다. `raise`는 `Interrupt`와 `Hangup`만 올립니다. 다른 `Signal`은 `IoError`(`Unsupported`)이고, `Interrupt`나 `Hangup`이 아닌 신호에 대한 `on_signal`은 `SignalError`입니다.

대부분의 사용자는 이 부분을 직접 다룰 일이 없습니다. 데몬, 서버, 대화형 CLI처럼 신호를 직접 처리해야 하는 곳에서만 필요합니다.

## 3.6.6. 프로세스 그룹과 의사 터미널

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

struct Pty { /* opaque: 터미널의 두 끝 */ }

impl Pty {
    fn resize(self, size: terminal::Size) throws (IoError);
    fn close(self) throws (IoError);
}
impl io::Read for Pty { ... }            // io::Write, io::AsyncRead, io::AsyncWrite 도
impl io::Close for Pty { ... }
impl Drop for Pty { ... }                // 에러 경로에서 해제
```

`process_group(pgid)`는 자식을 프로세스 그룹 `pgid`에 넣습니다. `0`이면 자식이 이끄는 새 그룹을 만듭니다. 그러면 `signal_group`이 그룹 전체에 신호를 보냅니다. 자식과, 자식이 시작해 그룹에 남은 모든 프로세스입니다. `send_signal`로는 이들에 닿지 않습니다. 자기 그룹을 이끌지 않는 자식(`process_group`, `setsid`, `pty`가 없음)은 `InvalidInput`입니다. `send_signal`처럼 자식을 회수하는 중에는 아무 일도 하지 않습니다.

Windows의 `process_group`은 `0`만 받습니다(다른 값이면 spawn이 `Unsupported`를 던집니다). 자식은 새 콘솔 프로세스 그룹(`CREATE_NEW_PROCESS_GROUP`)과, 자식과 자식이 시작하는 모든 것을 담는 job 객체 안에서 시작합니다. `signal_group(Kill)`과 `signal_group(Terminate)`는 job의 모든 프로세스를 끝냅니다(`TerminateJobObject`, 종료 코드 1). `signal_group(Interrupt)`는 그룹에 Ctrl-C를 보냅니다(`GenerateConsoleCtrlEvent`). 새 그룹은 그 프로그램이 Ctrl-C를 다시 켜기 전까지 이를 무시합니다(Nabi 프로그램은 `on_signal(Signal::Interrupt, ..)`을 설치하면 다시 켭니다). 다른 `Signal`은 `Unsupported`입니다.

`pty(size)`는 자식을 크기 `size`([3.14](314-terminal.md))의 새 의사 터미널에서 실행합니다. 자식의 표준 입력, 출력, 에러가 그 터미널이므로 `stdin` / `stdout` / `stderr` 설정은 무시되고, `take_pty`가 다른 쪽 끝을 줍니다. `Pty`에 쓴 것은 자식이 받는 타이핑 입력이고, `Pty`에서 읽는 것은 이스케이프 시퀀스까지 포함한 터미널의 출력입니다. 자식과 터미널의 다른 모든 사용자가 터미널을 놓으면 읽기가 끝납니다(0). `resize`는 자식에게 새 크기를 알립니다. `close`는 터미널을 끊습니다. `Pty`는 `File`처럼 affine이고, 가져간 쪽이 닫습니다. `spawn`과 함께 씁니다. `output`과 `status`는 터미널을 곧바로 닫게 됩니다. `Pty` 값 하나로 읽고 씁니다. 아직 `split`은 없습니다.

- Unix: `posix_openpt`입니다. 자식은 이 터미널을 제어 터미널로 하는 새 세션을 이끌므로 프로세스 그룹도 이끌고, `signal_group`이 닿습니다. `resize`는 `TIOCSWINSZ`이고, 터미널의 foreground 그룹에 `SIGWINCH`가 갑니다. `close`는 아직 도는 세션에 `SIGHUP`을 보냅니다.
- Windows(10 1809 이상): 의사 콘솔(`CreatePseudoConsole`)입니다. 이전 Windows는 `Unsupported`를 던집니다. 읽히는 것은 자식 출력을 콘솔이 그린 결과입니다(자식이 쓴 바이트 그대로가 아니라 커서 이동과 다시 그리기). 자식이 끝나면 콘솔이 닫히고, 마지막 출력을 읽고 나면 읽기가 끝납니다. `resize`는 `ResizePseudoConsole`이고, 자식이 끝난 뒤에는 아무 일도 하지 않습니다.

## 3.6.7. 플랫폼 가용성

플랫폼별 지원 범위는 다음과 같습니다.

| 항목             | linux                    | macos | windows              | wasi           |
| ---------------- | ------------------------ | ----- | -------------------- | -------------- |
| `Command::spawn` | ✓                        | ✓     | ✓                    | ✗              |
| `posix_spawn`    | ✓                        | ✓     | (CreateProcess)      | ✗              |
| `pidfd`          | linux 5.3+ (`os::linux`) | ✗     | ✗                    | ✗              |
| `kill_on_drop`   | ✓                        | ✓     | ✓                    | ✗              |
| `process_group`  | ✓                        | ✓     | `0`만 (job 객체)     | ✗              |
| `pty`            | ✓                        | ✓     | 10 1809+ (의사 콘솔) | ✗              |
| 신호 핸들러      | ✓                        | ✓     | (제한적)             | ✗              |
| `process::id()`  | ✓                        | ✓     | ✓                    | panic (wasm32) |

wasm32 타깃에서 ✗로 표시한 항목은 실행 중에 `IoErrorKind::Unsupported`로 실패합니다.
