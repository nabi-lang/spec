# 3.14. `backtrace::` - 호출 스택 캡처

`std::backtrace`는 프로그램이 요청한 자리에서 현재 스레드에서 진행 중인 호출을 가져옵니다. 프레임마다 함수와, 그 호출의 소스 경로와 줄이 들어 있습니다. panic 백트레이스와 같은 프레임 포인터 걷기와 함수 표를 읽으며([refs-lang 9.9.6](../../refs-lang/009-tools/909-debug-tools.md#panic-백트레이스)), `-g`는 필요 없습니다.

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

## 3.14.1. `capture` / `force_capture`

`Backtrace::capture()`는 panic 백트레이스의 스위치인 `NABI_BACKTRACE`를 따릅니다([refs-lang 4.14.13](../../refs-lang/004-functions/414-throws.md#41413-panic과-fatal-에러)). `1`이나 `full`이면 스택을 캡처하고, 설정하지 않거나 비어 있거나 `0`이면 아무것도 걷지 않고 상태가 `Disabled`인 빈 백트레이스를 돌려줍니다. 그래서 프로그램은 에러 경로에 `capture()`를 남겨 두고, 사용자가 백트레이스를 요청할 때만 그 비용을 냅니다. `Backtrace::force_capture()`는 변수와 상관없이 캡처합니다. `Backtrace::disabled()`는 `Disabled`인 빈 백트레이스입니다.

프레임은 스택에 있는 Nabi 함수이며 가장 안쪽부터 나옵니다. `capture`를 부른 쪽에서 시작하고(`std::backtrace` 자신의 프레임은 빠집니다), 최대 256개입니다. panic의 걷기처럼 Nabi 코드가 아닌 첫 프레임에서 멈춥니다. 프로그램의 `main`을 감싸는 C 진입점은 따로 프레임이 되지 않습니다.

- `status()`는 프레임을 가져왔으면 `Captured`, 위와 같은 경우 `Disabled`, 가져올 프레임이 없으면 `Unsupported`입니다. wasm32와 OS가 없는 타깃(프레임 걷기가 없습니다), 그리고 다른 링커(`NABI_CC`)로 링크해 함수 표가 없는 프로그램이 그렇습니다.
- 호출한 쪽에 인라인된 함수는 자기 프레임이 없습니다. 호출한 쪽의 프레임이 그 함수를 부른 줄을 줍니다. 프레임의 `file`과 `line`은 호출이 그 함수에 인라인된 경우에도, 프레임이 가리키는 함수 안에 있는 호출의 위치입니다.
- 줄 표에서 그 자리에 행이 없는 함수(컴파일러가 만든 함수)는 `file`과 `line`이 `none`입니다.

## 3.14.2. 출력

`Frame`은 `name at path:line`으로 출력됩니다(위치가 없으면 이름만). `Backtrace`는 머리말 없는 panic 백트레이스처럼 출력됩니다. 프레임마다 번호와 함께 한 줄, 그 아래에 위치가 옵니다.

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

`Disabled`인 백트레이스는 `disabled backtrace (set NABI_BACKTRACE=1 to capture one)`로, `Unsupported`인 백트레이스는 `unsupported backtrace`로 각각 한 줄에 출력됩니다. `Frame`, `Backtrace`, `BacktraceStatus`는 `Debug`를 구현하고, `Frame`과 `Backtrace`는 `Clone`을 구현합니다.

런타임 쪽은 `nabi_backtrace_capture`와 프레임의 이름을 찾는 함수들입니다([refs-lang 8.5.12](../../refs-lang/008-abi/805-extern-symbols.md#8512-보조-심볼부록-비규범)).
