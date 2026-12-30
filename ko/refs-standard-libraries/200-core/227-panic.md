# 2.27. `panic::`: panic과 단언

`core::panic`에는 버그가 났을 때 프로그램을 끝내는 함수가 있습니다. 컴파일러 훅 세 개와, 그 위에 세운 단언입니다. panic은 메시지를 stderr에 출력하고 프로세스를 종료 코드 `101`로 끝냅니다. panic은 에러 값이 아니며 `catch`로 막을 수 없습니다([refs-lang 3.14.8](../../refs-lang/003-expressions/314-error-control-flow.md#3148-panic과-fatal-에러)). 여섯 함수 가운데 `oom`을 뺀 모두가 prelude에 있습니다.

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

이 함수들 뒤의 모델(컴파일러가 훅을 부르는 자리, OOM, 자동 `unreachable`)은 [2.14.5](214-error.md)에 있습니다. 이 페이지는 각 함수를 명세합니다. 프로세스가 끝나기 전에 panic을 보고 싶은 프로그램은 `std::panic::set_hook`으로 훅을 설정합니다([3.12](../300-std/312-panic.md)).

## 2.27.1. `panic`

`panic(msg)`는 보고를 출력하고 프로세스를 종료 코드 `101`로 끝냅니다. 반환하는 일이 없습니다. 타입 `!`는 어떤 기대 타입에도 맞으므로, 값이 필요한 자리에 둘 수 있습니다.

```text
thread 'main' panicked at src/main.nabi:13:43:
bad state
```

첫 줄은 스레드와 위치를 밝히고, 둘째 줄은 `msg`입니다. `panic`은 `#[track_caller]`입니다. 위치는 `#[track_caller]` 함수 사슬 밖의 첫 호출자의 위치이므로, `assert`나 `unwrap`에서 난 panic은 라이브러리 안이 아니라 그것을 부른 줄을 가리킵니다. `panic`은 `panic_fn` lang item입니다. 컴파일러가 넣는 panic(오버플로, 0으로 나누기, 경계 검사, `try!`)도, 표준 라이브러리의 panic도 이 함수를 거칩니다.

## 2.27.2. `oom`

`oom()`은 메모리가 바닥났다고 보고하고 프로세스를 종료 코드 `101`로 끝냅니다. 이것은 panic이 아니라 fatal 에러입니다. 메시지는 `fatal error: out of memory`이고, 위치를 밝히지 않으며, `#[track_caller]`가 아닙니다. 런타임 자체의 할당 실패도 같은 `nabi_oom` 심볼로 끝나므로 두 경우의 출력이 같습니다. `oom`은 prelude에 없습니다. 할당 실패를 스스로 감지한 프로그램은 `core::panic::oom()`을 부릅니다.

## 2.27.3. `unreachable`

`unreachable()`은 `panic("internal error: entered unreachable code")`입니다. 프로그램이 절대 닿지 않는다고 믿는 코드를 표시하고, 그래도 닿으면 호출자의 위치와 함께 panic합니다. 이 함수는 `unreachable_fn` lang item이며, 컴파일러는 닿을 수 없다고 증명한 죽은 갈래에 이 함수를 둡니다.

```nabi
fn digit(c: char) -> u32 {
    if !c.is_ascii_digit() { unreachable() }     // 호출자는 숫자만 넘김
    (c as u32) - ('0' as u32)
}
```

## 2.27.4. `assert` / `assert_eq` / `assert_ne`

`assert(cond, msg)`는 `cond`가 `false`이면 panic합니다. `assert_eq(left, right, msg)`는 `left == right`가 `false`이면, `assert_ne(left, right, msg)`는 그것이 `true`이면 panic합니다. 두 피연산자는 같은 타입 `T`이며, `T`는 `PartialEq`이고 `Debug`여야 합니다. 단언은 `#[track_caller]`이므로 보고는 단언이 있는 줄을 밝힙니다. `msg`는 선택입니다. 주어지면 첫 줄 뒤에 `: msg`가 붙습니다.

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

| 함수        | 메시지                                                                                       |
| ----------- | -------------------------------------------------------------------------------------------- |
| `assert`    | `assertion failed` 또는 `assertion failed: <msg>`                                            |
| `assert_eq` | ``assertion `left == right` failed[: <msg>]``, 그 뒤에 `  left: <Debug>`와 ` right: <Debug>` |
| `assert_ne` | ``assertion `left != right` failed[: <msg>]``, 그 뒤에 같은 두 줄                            |

피연산자는 단언이 실패할 때만 `{:?}`로 포맷합니다. 단언은 언제나 검사합니다. 어떤 빌드 프로필이나 최적화 수준도 단언을 없애지 않습니다.

## 2.27.5. 상수 평가에서

여섯 함수 모두 `const fn`이므로 `const fn`이나 상수 초기화식에서 부를 수 있습니다. 컴파일러가 상수를 평가하다가 panic에 닿으면, 그 메시지를 담은 컴파일 에러가 됩니다.

```nabi
const fn half(n: i64) -> i64 {
    assert(n % 2 == 0, "odd");
    n / 2
}

const H: i64 = half(3);   // error[E0079]: const `H` cannot be evaluated at compile time: panicked: assertion failed: odd
```
