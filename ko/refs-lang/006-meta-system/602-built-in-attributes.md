# 6.2. 내장 속성

이 절은 컴파일러가 직접 처리하는 내장 속성을 정의합니다. `#[cfg]`는 [조건부 컴파일](603-cfg.md)에서 따로 다룹니다. 매직 속성과 메타 블록은 [`#[lang(...)]` 매직](604-lang-magic.md)부터 이어지는 절에서 설명합니다.

```
derive_attr     ::= "#" "[" "derive" "(" trait_name ("," trait_name)* ","? ")" "]"
trait_name      ::= identifier
repr_attr       ::= "#" "[" "repr" "(" repr_arg ("," repr_arg)* ")" "]"
repr_arg        ::= "C" | "transparent" | "packed" | "align" "(" int_lit ")"
                  | identifier                          // primitive int repr
bits_attr       ::= "#" "[" "bits" "(" (int_lit | int_lit (".." | "..=") int_lit) ")" "]"
inline_attr     ::= "#" "[" "inline" ("(" ("always" | "never") ")")? "]"
deprecated_attr ::= "#" "[" "deprecated" ("(" deprecated_args ")" | "=" string_lit)? "]"
deprecated_args ::= string_lit | deprecated_kv ("," deprecated_kv)*
deprecated_kv   ::= ("since" | "note") "=" string_lit
deprecated_safe ::= "#" "[" "deprecated_safe" ("(" string_lit ")" | "=" string_lit)? "]"
sealed_attr     ::= "#" "[" "sealed" "]"
internal_attr   ::= "#" "[" "internal" "]"
discardable_attr ::= "#" "[" "discardable" "]"
```

## 6.2.1. `#[derive(...)]` 자동 트레잇 구현

```nabi
#[derive(Clone, PartialEq, Eq, Hash, Debug)]
struct Point { x: i64; y: i64; }
```

`#[derive(...)]`의 인자로 트레잇 이름을 쉼표로 구분해 나열합니다. 그러면 컴파일러가 나열한 트레잇마다 그 타입에 맞는 구현을 자동으로 생성합니다.

### 내장 derive 가능 트레잇

derive할 수 있는 트레잇은 `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Error`, `Generate`([std 3.18](../../refs-standard-libraries/300-std/318-test.md))뿐입니다. 각 트레잇의 생성 규칙과 요구 조건은 [stdlib 2.13.11](../../refs-standard-libraries/200-core/213-marker.md#21311-derive-가능한-트레잇)에서 정의합니다.

- `Display`는 derive로 구현할 수 없습니다. 표시 형식은 타입 작성자가 `impl Display`나 `#[display("..")]`로 정합니다([stdlib 2.10.14](../../refs-standard-libraries/200-core/210-fmt.md#21014-derive-정책-요약)).
- `Error`는 기본 `source()`로 `Error`를 구현합니다. `Display`와 `Debug`는 각자의 derive, 속성, impl에서 옵니다([stdlib 2.14](../../refs-standard-libraries/200-core/214-error.md#deriveerror)).
- `Eq` / `Ord`를 상위 트레잇(`PartialEq` / `PartialOrd`, `Eq`) 없이 derive로 구현하면 컴파일 에러입니다. `Copy`는 `Clone`이 필요하고, `Drop`과 함께 쓸 수 없습니다.
- `union`에 `#[derive]`를 붙이면 컴파일 에러입니다.

### 사용자 정의 derive와 결합

`#[derive(MyTrait)]`처럼 사용자 정의 트레잇도 derive로 구현할 수 있습니다. 단, `MyTrait`를 정의하는 `#[impl_derive(MyTrait)]` 메타 블록([6.8](608-meta-blocks.md))이 있어야 합니다. 위의 내장 derive 이름은 메타 블록으로 다시 정의할 수 없습니다.

내장 derive와 사용자 정의 derive는 한 `#[derive(...)]` 안에 섞어 쓸 수 있습니다.

```nabi
#[derive(PartialEq, Eq, Clone, MyCustomTrait)]
struct Foo { ... }
```

## 6.2.2. `#[repr(...)]` 메모리 표현 명시

```nabi
#[repr(C)]
struct CCompatible { x: i32; y: i32; }

#[repr(transparent)]
struct Wrapped(InnerType);

#[repr(packed)]
struct Tight { a: u8; b: u32; }

#[repr(align(16))]
struct Aligned { ... }

#[repr(u32)]
enum Status { ... }
```

| 인자                        | 의미                                                                                                                                                      |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `C`                         | C [ABI](../000-meta/007-glossary.md#abi-application-binary-interface) 레이아웃: 선언 순서, 자연 정렬. 기본 `struct` 레이아웃과 같음                       |
| `transparent`               | 필드 정확히 하나, 다른 `repr` 인자 없음. 그 필드와 같은 표현이고 C ABI에서도 그 필드처럼 건넘                                                             |
| `packed`                    | 정렬을 무시하고 빽빽이 묶음 ([FFI](../000-meta/007-glossary.md#ffi-foreign-function-interface) 한정). GC 참조를 담을 수 없고 `align(N)`과 함께 쓸 수 없음 |
| `align(N)`                  | 최소 정렬을 N바이트로 강제                                                                                                                                |
| `u8` ~ `u64` / `i8` ~ `i64` | `enum`의 태그 타입. 32비트가 아닌 폭은 필드 없는 enum에만 씀. 데이터가 있는 enum은 `i32` / `u32`. struct의 `u8` ~ `u64`: 필드가 비트가 됨(아래)           |

`#[repr]`가 없으면 [`struct`](../002-types/203-struct.md)는 선언 순서와 자연 정렬을 따릅니다. `repr(C)`와 같습니다. [`enum`](../002-types/204-enum.md)과 합 타입의 레이아웃은 컴파일러가 정합니다([2.7](../002-types/207-niche-optimization.md)).

### `#[bits(...)]` 비트 필드

```nabi
#[derive(Clone, Copy, PartialEq, Debug)]
#[repr(u8)]
struct Lcd {
    #[bits(7)] pub on: bool;
    #[bits(3..6)] pub lines: u8;
    #[bits(0..2)] pub mode: Mode;
}

#[derive(Clone, Copy, PartialEq, Debug)]
enum Mode { HBlank, VBlank, Oam, Draw }

let s = Lcd { on: true, lines: 5, mode: Mode::Oam };
s.to_bits();                        // 0b1010_1010
s.mode = Mode::Draw;
match Lcd::from_bits(byte) {
    Lcd { on: true, mode: Mode::VBlank, .. } => frame(),
    _ => {},
}
```

이름 있는 필드가 있고 타입 매개변수가 없는 struct에 부호 없는 `#[repr]`(`u8` ~ `u64`)를 붙이면 그 struct는 정수 하나가 됩니다. 크기와 정렬이 그 정수와 같고, C ABI에서는 그 정수 하나만 담은 C 구조체로 건넙니다. 이때 모든 필드는 자기가 어느 비트인지 적습니다. 가장 낮은 비트가 0번입니다. `#[bits(7)]`은 한 비트, `#[bits(3..6)]`이나 `#[bits(3..=5)]`는 여러 비트입니다. 필드 순서는 자유롭고 이름 없는 비트를 남겨도 되지만, 두 필드가 같은 비트를 쓸 수는 없습니다. 이 `repr`에는 다른 인자를 함께 쓸 수 없습니다(E0094).

필드의 타입은 다음 중 하나입니다.

- `bool`: 한 비트.
- `i8`부터 `u64`까지의 정수: 폭이 필드의 비트 수 이상이어야 합니다. 부호 있는 정수는 부호를 유지합니다.
- 데이터 없는 `enum`: 그 비트로 나올 수 있는 모든 값에 변형이 있어야 합니다. 그래서 어떤 비트든 반드시 어떤 변형입니다.

나머지는 다른 필드와 똑같습니다. 리터럴, 기본값, `ref` 인자, 패턴, derive를 모두 쓸 수 있습니다. 주소만 얻을 수 없습니다. 비트에 들어가지 않는 큰 값을 넣으면 패닉이 나고, 컴파일러가 그 값을 알면 오류입니다(E0004).

struct에는 메서드 두 개가 생깁니다. `to_bits(self)`는 정수를, `from_bits(bits)`는 struct를 돌려줍니다. 상수에서도 쓸 수 있고, 공개 범위는 가장 덜 공개된 필드와 같습니다. 이름 없는 비트는 리터럴과 이 두 메서드에서 0입니다. 필드에 쓸 때는 그대로 두는데, 이 차이는 포인터나 union으로 읽은 값에서만 드러납니다.

## 6.2.3. `#[link(...)]` 외부 라이브러리 명시

```nabi
#[link("m")]
extern "C" {
    fn sin(x: f64) -> f64;
    fn cos(x: f64) -> f64;
}

#[link(name = "openssl", kind = "static")]
extern "C" { ... }
```

`#[link(...)]`는 [`extern` 블록](../005-modules/509-extern-block.md)이 링크할 외부 라이브러리를 지정합니다. `extern` 블록에 붙여 씁니다.

| 인자 형식                                 | 의미                                                               |
| ----------------------------------------- | ------------------------------------------------------------------ |
| `"libname"`                               | 단순 라이브러리 이름                                               |
| `name = "..."`                            | 라이브러리 이름 (key-value)                                        |
| `kind = "static" / "dylib" / "framework"` | 링크 종류(`framework`: Apple 프레임워크)                           |
| `wasm_import_module = "m"`                | wasm32: 블록의 함수를 core module `m`에서 가져옴. 그 밖에서는 무시 |

### `#[link_name = "sym"]`

extern 함수에 붙인 `#[link_name = "sym"]`은 그 함수가 링크할 심볼을 지정합니다. `wasm_import_module` 블록 안에서는 가져올 이름을 지정합니다.

```nabi
#[link(wasm_import_module = "env")]
extern "C" {
    #[link_name = "log_line"]
    fn host_log(ptr: ConstPtr<u8>, len: usize);
}
```

## 6.2.4. `#[inline]` 인라이닝 힌트

```nabi
#[inline]
fn small_helper(x: i32) -> i32 { x + 1 }

#[inline(always)]
fn very_hot() { ... }

#[inline(never)]
fn never_inline() { ... }
```

| 인자     | 의미                            |
| -------- | ------------------------------- |
| (없음)   | 인라이닝 권장 (컴파일러가 결정) |
| `always` | 인라이닝 강제                   |
| `never`  | 인라이닝 금지                   |

`#[inline]`은 최적화 힌트일 뿐입니다. 프로그램의 의미에는 영향을 주지 않습니다.

## 6.2.5. `#[test]` 테스트 함수 마커

```nabi
#[test]
fn test_addition() {
    assert_eq(1i32 + 1i32, 2i32);
}
```

`assert_eq`는 [stdlib 2.14.5](../../refs-standard-libraries/200-core/214-error.md#assert--assert_eq--assert_ne)에 있습니다. 함수에 `#[test]`를 붙이면 테스트 함수가 됩니다. `nabic test`가 이런 함수를 모아 하네스를 만들고, 테스트 러너(`nabi test` 등)가 자동으로 실행합니다. 일반 빌드에서는 `#[cfg(test)]`가 함께 붙은 것처럼 빠집니다. 테스트 함수는 자신과 바깥 모듈의 가시성과 상관없이 실행됩니다. `#[test]`가 다른 코드에서 보이는 가시성을 바꾸지는 않습니다.

`#[test]`와 함께 쓰는 속성 두 개가 통과의 뜻을 정합니다.

```nabi
#[test]
#[should_panic(expected = "empty input")]
fn rejects_empty() {
    parse_config("");
}

#[test]
#[ignore = "needs the network"]
fn downloads() { }
```

- `#[should_panic]`은 테스트가 panic할 때만 통과합니다. `#[should_panic(expected = "text")]`는 panic 출력에 `text`가 들어 있어야 합니다. 반환하거나 잡히지 않은 에러로 끝난 테스트는 실패합니다.
- `#[ignore]`(또는 `#[ignore = "reason"]`)는 테스트를 일반 실행에서 뺍니다. 이유와 함께 ignored로 보고됩니다. `nabi test --ignored`는 이런 테스트만, `--include-ignored`는 이런 테스트까지 실행합니다([9.10.1](../009-tools/910-nabi-frontend.md#9101-서브명령과-전역-옵션)).

`#[test]` 없는 함수에 둘 중 하나를 붙이면 `#[test]`를 붙이라고 알려 주는 에러입니다. 다른 인자 형태는 두 형태를 보여 주는 에러입니다.

테스트는 매개변수를 값으로 받을 수 있습니다. 그러면 `nabi test`는 매개변수 타입에 맞춰 만든 여러 입력으로 테스트를 실행합니다. 그 타입은 `std::test::Generate`([std 3.18](../../refs-standard-libraries/300-std/318-test.md))와 `Debug`를 구현해야 합니다. 실패한 입력이 있으면 같은 방식으로 실패하는 더 작은 입력을 찾아, 그 입력을 다시 만드는 시드와 함께 출력합니다. 이런 테스트에 `#[should_panic]`을 붙이면 에러입니다.

```nabi
#[test]
fn reversing_twice_changes_nothing(xs: List<i64>) {
    let ys = xs.clone();
    ys.reverse();
    ys.reverse();
    assert_eq(ys, xs);
}
```

`#[bench]`는 벤치마크 함수를 표시합니다. `#[test]`처럼 `#[cfg(test)]`를 함의합니다. `nabic bench`가 이런 함수를 모아 하네스를 빌드하고, `nabi bench`가 실행합니다([9.1.2](../009-tools/901-nabic-cli.md#nabic-bench-벤치마크)). 벤치마크 함수는 자신과 바깥 모듈의 가시성과 상관없이 실행됩니다. `#[bench]`가 다른 코드에서 보이는 가시성을 바꾸지는 않습니다.

## 6.2.6. `#[cold]` 드물게 호출되는 함수

```nabi
#[cold]
fn handle_error() { ... }
```

`#[cold]`는 그 함수가 드물게 호출된다고 컴파일러에 알립니다. 코드 생성기는 이 정보를 보고 함수를 자주 실행되는 코드 경로 밖에 배치해 캐시 효율을 높입니다.

## 6.2.7. `#[deprecated]` 사용 자제 표시

```nabi
#[deprecated]
fn old_api() { ... }

#[deprecated = "use new_api instead"]
fn old_api2() { ... }

impl Config {
    #[deprecated(since = "1.2.0", note = "use `Config::load`")]
    pub fn new() -> Config { ... }
}
```

`#[deprecated]`가 붙은 항목을 쓰면 경고(린트 `deprecated`)가 납니다. 에러는 아닙니다. `= "..."`, `("...")`, `note = "..."` 형태로 메시지를 적으면 경고에 그 메시지도 나옵니다. 메시지에는 대신 쓸 것을 적습니다. `since = "x.y.z"`는 그 항목을 사용 자제로 바꾼 릴리스입니다.

경고는 다음 항목에 납니다. 항목이 선언된 곳(그 패키지, 의존 패키지, 표준 라이브러리)은 가리지 않습니다.

- 함수와 메서드: 호출하거나 값으로 쓸 때. 트레잇 메서드에 붙은 표시는 그 메서드의 모든 impl에 적용됩니다.
- 필드: 읽거나, 대입하거나, struct 리터럴에서 값을 주거나, 패턴에서 이름을 쓸 때.
- struct, enum, union, 타입 별칭, 트레잇: 타입이나 경로의 앞부분(`Old::new`)에서 이름을 쓸 때.
- 상수와 static.

빌드하는 패키지 안의 사용에만 경고가 납니다([6.2.9](#629-allow--deny--warn-린트-제어)). 타입 자신의 `impl`은 그 타입에 대해 경고하지 않고, struct 자신의 메서드는 그 필드에 대해 경고하지 않습니다. 타입은 전체 경로로, 또는 다른 타입과 겹치지 않는 마지막 이름으로 알아봅니다. 이 속성은 어느 항목에나 붙일 수 있습니다. 위에 없는 항목(변형, impl, 모듈)에서는 아무 효과가 없습니다.

`since`는 참고용입니다. 어느 릴리스의 사용 자제든 `deprecated`와 `warnings`에 들어갑니다. 언어 서버는 그 사용에 사용 자제 태그를 달아서 편집기가 취소선으로 보여 줍니다.

## 6.2.8. `#[doc = "..."]` 문서 주석 형태

```nabi
#[doc = "이 함수는 두 정수의 합을 반환한다."]
fn add(x: i32, y: i32) -> i32 { x + y }
```

[어휘 구조](../001-lexical/102-lexical-structure.md#문서-주석)의 `///` 문서 주석은 이 속성과 같습니다.

```nabi
/// 이 함수는 ...
fn f() { ... }

// 같은 의미
#[doc = "이 함수는 ..."]
fn f() { ... }
```

내부 형태인 `#![doc]`도 `//!`와 효과가 같습니다.

### `#[doc(hidden)]`

```nabi
/// dict spread 가 검사하는 것 (lowering 된 코드가 호출).
#[doc(hidden)]
pub const fn spread_misfit<V>(d: Dict<str, V>, key: str, why: str) { .. }
```

`#[doc(hidden)]`은 공개 항목을 API 문서(`nabi doc`)와 언어 서버의 자동 완성에서 뺍니다. 컴파일러가 생성한 코드에서 부를 수 있도록 `pub`으로 둔 항목에 씁니다. 항목은 여전히 공개입니다. 컴파일과 이름 해석도 달라지지 않습니다. 모듈에 붙이면 그 안의 모든 것을 숨깁니다. 항목의 문서 주석과 함께 둘 수 있고, 문서 주석은 호버 정보에 계속 나옵니다. 그 밖의 `#[doc(..)]` 형태는 에러입니다. `#[doc = ".."]`나 `#[doc(hidden)]`으로 쓰세요. toolchain 패키지끼리 공유하지만 사용자가 부르면 안 되는 항목에는 `#[doc(hidden)]`이 아니라 `#[internal]`([6.2.15](#6215-internal-toolchain-패키지끼리-공유))을 붙입니다.

## 6.2.9. `#[allow(...)]` / `#[deny(...)]` / `#[warn(...)]` 린트 제어

```nabi
#[allow(unused)]
fn _placeholder() { }

#[deny(deprecated)]
fn strict_zone() { ... }
```

이 속성은 붙은 항목의 범위 안에서 린트 진단의 수준을 바꿉니다. 린트는 패키지를 컴파일하는 모든 명령에서 실행됩니다. `nabic build`, `test`, `bench`, `emit`, `check`([9.1.2](../009-tools/901-nabic-cli.md#912-핵심-서브명령)), `nabi run`, `nabi lint`([9.10.8](../009-tools/910-nabi-frontend.md#nabi-lint-린터)), REPL, 언어 서버가 해당합니다. `doc`은 해당하지 않습니다. 빌드하는 패키지만 검사하고 의존 패키지는 검사하지 않습니다. `warn` 린트는 출력만 하고 빌드를 실패로 만들지 않습니다. `deny` 린트는 에러이고, 빌드가 종료 코드 1로 실패합니다. `allow`는 진단을 무시하고, `warn`은 진단을 경고로, `deny`는 진단을 에러로 냅니다. `#![allow(..)]` 같은 내부 형태는 둘러싼 모듈에 적용됩니다. 파일 머리에서는 파일 전체에 적용됩니다. 인자는 린트 이름이나 그룹 이름입니다. 항목에 붙인 `#[allow]`는 그 항목의 변형, 필드, 메서드에도 적용됩니다.

수준은 다음 순서로 정해지고, 뒤에 오는 것이 앞의 것보다 우선합니다. 각 린트의 기본 수준 < `nabi.nabion`의 `lints` 필드(`lints_from` 사슬을 적용한 뒤)([9.10.3](../009-tools/910-nabi-frontend.md#9103-nabinabion--nabilock)) < CLI의 `-A` / `-W` / `-D` < 소스의 속성(가장 안쪽 것이 우선). `lints`는 CLI 플래그 앞에 붙은 것처럼 처리되므로 뒤에 쓴 CLI 플래그가 이 설정을 덮어씁니다. 린트 진단의 코드는 `E0131`입니다.

모든 린트는 찾아내는 코드의 종류에 따라 여섯 그룹 중 하나에 속하고, 그 그룹이 기본 수준을 정합니다. `correctness`(deny: 틀린 코드), `suspicious`(warn: 실수일 가능성이 높은 코드), `complexity`(warn: 아무 일도 하지 않거나 간단한 일을 돌아서 하는 코드), `perf`(warn: 실행 중에 필요 없는 일을 하는 코드), `style`(warn: 흔히 쓰는 방식대로 쓰지 않은 코드), `pedantic`(allow: 대부분의 코드에는 필요 없는 더 엄격한 검사)입니다. 그룹 이름은 린트 이름을 쓸 수 있는 모든 곳에서 그 그룹의 모든 린트 수준을 정합니다. `-W pedantic`, `#![deny(complexity)]`, `lints`의 `"perf": "deny"`, 언어 서버의 `lints` 설정이 그렇습니다. 린트는 `unused`와 `nonstandard_style`에도 속할 수 있습니다. 도입 열은 그 린트를 추가한 릴리스입니다.

| 린트                      | 도입   | 검사                                                                                                                                                                                                                                                                                                                               |
| ------------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `unused_variables`        | 0.1.0  | 읽지 않는 지역 변수나 매개변수. 대입하거나 `ref`로 캡처한 (`[ref n]`) `ref` 매개변수는 사용한 것으로 봄. 그 쓰기가 호출한 쪽에 닿기 때문                                                                                                                                                                                           |
| `unused_imports`          | 0.1.0  | 모듈이 이름을 쓰지 않는 `use`                                                                                                                                                                                                                                                                                                      |
| `dead_code`               | 0.1.0  | 아무도 부르지 않는 비 `pub` 함수                                                                                                                                                                                                                                                                                                   |
| `unused_fields`           | 0.1.9  | 아무 코드도 읽지 않는 이름 있는 구조체의 비공개 필드(필드 접근이나 구조체 패턴이 읽기이고, 쓰기와 구조체 리터럴은 읽기가 아님). `pub` 필드, `_`로 시작하는 필드, derive나 `repr` 같이 필드를 읽을 수 있는 속성이 붙은 구조체, 리플렉션이 기술하는 구조체는 보지 않음                                                               |
| `unreachable_code`        | 0.1.0  | `return` / `break` / `continue` / `throw` / `panic` 뒤의 문장                                                                                                                                                                                                                                                                      |
| `unused_must_use`         | 0.1.0  | `#[must_use]` 함수의 결과, 또는 `#[must_use]` 타입의 값을 버림 ([6.2.11](#6211-쓰지-않은-결과-unused_result-discardable-must_use))                                                                                                                                                                                                 |
| `unused_result`           | 0.1.0  | 값이 `()`, `none`, `Never`가 아닌 식 문장. `#[discardable]` 함수를 부르는 문장은 제외. 값을 일부러 버리려면 `_ = expr;`로 씀 ([6.2.11](#6211-쓰지-않은-결과-unused_result-discardable-must_use))                                                                                                                                   |
| `unused_doc_comments`     | 0.1.0  | 문서화 대상이 아닌 것(문, match 가지, struct 리터럴이나 튜플 필드, 식)에 붙은 문서 주석. 일반 주석은 `//`를 씀                                                                                                                                                                                                                     |
| `ignored_error`           | 0.1.0  | `try? f();` 문장이 에러를 조용히 버림. `let _ = try? f();`는 실패해도 괜찮은 호출이라는 표시이므로 보고하지 않음                                                                                                                                                                                                                   |
| `nan_comparison`          | 0.1.0  | NaN과 비교 (늘 거짓, `!=`는 늘 참). `.is_nan()`을 씁니다 (deny)                                                                                                                                                                                                                                                                    |
| `bool_comparison`         | 0.1.0  | `bool`을 `true` / `false`와 비교                                                                                                                                                                                                                                                                                                   |
| `self_assignment`         | 0.1.0  | `x = x;` (deny)                                                                                                                                                                                                                                                                                                                    |
| `while_true`              | 0.1.0  | `loop` 대신 `while true`                                                                                                                                                                                                                                                                                                           |
| `closed_type_switch`      | 0.1.0  | 대체 경로가 panic하는 `if T is ..` 사슬: 닫힌 타입 집합에는 트레잇이 맞음                                                                                                                                                                                                                                                          |
| `deprecated`              | 0.1.0  | `#[deprecated]` 함수, 메서드, 필드, 타입, 상수, static 사용 ([6.2.7](#627-deprecated-사용-자제-표시))                                                                                                                                                                                                                              |
| `deprecated_safe`         | 0.1.0  | `unsafe` 밖에서 `#[deprecated_safe]` 함수를 호출하거나 그런 static을 씀 ([6.2.13](#6213-deprecated_safe-지금은-안전-나중에-unsafe))                                                                                                                                                                                                |
| `redundant_cast`          | 0.1.0  | `x`가 이미 `T`인 `x as T`                                                                                                                                                                                                                                                                                                          |
| `redundant_clone`         | 0.1.0  | 원시 타입 값의 `.clone()`                                                                                                                                                                                                                                                                                                          |
| `non_snake_case`          | 0.1.0  | 함수, 지역 변수, 매개변수, 모듈 이름이 snake_case가 아님                                                                                                                                                                                                                                                                           |
| `non_camel_case_types`    | 0.1.0  | 타입, 트레잇, 변형 이름이 UpperCamelCase가 아님. 첫 글자가 소문자가 아니고, `__`가 없으며, `_`는 대소문자가 없는 문자 사이에만 (`V1_0`)                                                                                                                                                                                            |
| `non_upper_case_globals`  | 0.1.0  | `const` / `static` 이름이 UPPER_SNAKE_CASE가 아님                                                                                                                                                                                                                                                                                  |
| `sup_path`                | 0.1.0  | 인라인 `mod name { }` 밖의 `sup::` 경로나 `pub(sub)`. 패키지 루트부터 쓴 경로(`pkg::a::b`, note가 알려 줌)나 `pub(pkg)`로 씀 ([5.7](../005-modules/507-paths.md))                                                                                                                                                                  |
| `local_use`               | 0.1.0  | 함수 본문 안의 `use`. 파일 맨 위의 다른 `use` 항목 곁으로 옮김 ([5.5.8](../005-modules/505-use.md))                                                                                                                                                                                                                                |
| `confusable_idents`       | 0.1.0  | 서로 닮은 식별자 ([1.4](../001-lexical/104-identifiers.md))                                                                                                                                                                                                                                                                        |
| `hidden_chars`            | 0.1.0  | 문자열, 문자 리터럴, 주석에 그대로 쓴 보이지 않는 문자나 할당되지 않은 문자. `\u{..}` 이스케이프로 쓰기 ([1.1.2](../001-lexical/101-source-files.md#112-문자-인코딩))                                                                                                                                                              |
| `missing_f_prefix`        | 0.1.0  | 범위 안의 지역 변수 `name`을 가리키는 `{name}`을 담은 보통 문자열 리터럴: `f` 접두어가 빠짐                                                                                                                                                                                                                                        |
| `literal_spread_mismatch` | 0.1.0  | 고정 매개변수에 펼친 `List`나 Dict 리터럴이 자리를 채울 수 없음: 길이가 다르거나 남은 매개변수 어느 것의 이름도 아닌 키가 있음([4.2](../004-functions/402-parameters.md)). 그 호출은 런타임에 panic이 일어남                                                                                                                       |
| `assoc_type_shadowing`    | 0.1.0  | 연관 타입이 바깥 타입과 이름이 같아 트레잇이나 `impl` 안에서 그 타입을 가림 (2.8.3)                                                                                                                                                                                                                                                |
| `plain_module_doc`        | 0.1.0  | 라이브러리의 루트 파일이나 공개 모듈(경로 위 모듈이 모두 `pub`)의 파일이 `//!` 문서 없이 `//` 줄로 시작함. 모듈의 문서처럼 보이지만 문서가 아님([9.10.8](../009-tools/910-nabi-frontend.md#nabi-doc-문서-생성)). 도움말이 써야 할 `//!` 줄을 보여 줌                                                                               |
| `missing_docs`            | 0.1.0  | `///` 문서 주석이 없는 `pub` 항목, 고유 impl의 `pub` 메서드, `pub` 트레잇의 메서드, 인라인 `pub mod`. `#[doc(hidden)]`은 문서가 있는 것으로 보고, 트레잇 impl의 메서드는 검사하지 않음 (allow)                                                                                                                                     |
| `borrowed_ref_call`       | 0.1.9  | 함수가 빌리기만 하는 `Drop` 매개변수(일반 데이터, 간직하지 않고 본문의 다른 곳에서 읽지 않음)에 `ref self` 메서드를 부름. 바뀐 내용은 호출된 쪽의 복사본과 함께 사라짐. `ref x`로 받기 ([stdlib 2.13.4](../../refs-standard-libraries/200-core/213-marker.md#2134-drop-해제-시-정리))                                              |
| `spawn_borrows`           | 0.2.19 | `f`가 `Drop` 값 `x`를 빌리기만 하는 `task::spawn(f(x))`에서 태스크가 `x`의 스코프보다 오래 삶(핸들을 버리거나, 반환하거나, 바깥 리스트에 넣음). 태스크가 돌기 전에 `x`가 해제될 수 있음. `task::spawn(async { await f(x) })`로 쓰기 ([stdlib 2.13.4](../../refs-standard-libraries/200-core/213-marker.md#2134-drop-해제-시-정리)) |
| `resize_while_iterating`  | 0.1.0  | `List`를 도는 `for x in xs`의 본문이 `xs`의 길이를 바꾸고(`push`, `remove` 등), 같은 블록에서 그 뒤에 `break`, `return`, `throw`가 없음. 루프가 바뀐 길이를 봄 ([3.13.3](../003-expressions/313-loop-expressions.md#3133-for-반복자-기반-반복))                                                                                    |
| `needless_bool`           | 0.1.14 | `if c { true } else { false }` 또는 그 반대: 이 `if`는 `c`(또는 `!c`)이므로 그렇게 씀. 다른 `if`의 `else`인 `if`는 검사하지 않음                                                                                                                                                                                                   |
| `identity_op`             | 0.1.14 | 정수의 `x + 0`, `0 + x`, `x - 0`, `x * 1`, `1 * x`, `x / 1`: 값은 `x`이므로 `x`라고 씀. 부동소수점(`-0.0 + 0`은 `0.0`)과 복합 대입은 검사하지 않음                                                                                                                                                                                 |
| `needless_format`         | 0.1.14 | 구멍 하나뿐이고 형식 지정도, 앞뒤 글자도 없는 `f"{s}"`에서 구멍이 `str`: `s`를 복사할 뿐이므로 `s`라고 씀                                                                                                                                                                                                                          |
| `needless_return`         | 0.1.14 | 함수나 메서드 본문(제너레이터 제외)의 마지막 문장인 `return x;`. 본문을 `x`로 끝냄. 끝에 `return`을 쓰는 것도 흔한 방식이므로 기본은 allow                                                                                                                                                                                         |
| `too_many_params`         | 0.1.14 | 기본값 없는 매개변수가 7개보다 많은 함수나 고유 impl의 메서드(`self`는 세지 않음). 구조체로 묶거나, 잘 바꾸지 않는 것에 기본값을 줌. 트레잇의 메서드는 검사하지 않음 (allow)                                                                                                                                                       |
| `unknown_cfg`             | 0.2.18 | 성립할 수 없는 `cfg` 검사: 어떤 타깃에도 없는 `target_*` 키나 값, 알려진 이름을 잘못 적은 듯한 플래그나 키 ([6.3.2](603-cfg.md#성립할-수-없는-검사))                                                                                                                                                                               |

| 그룹                | 포함                                                                                                                                                                                                                                                                                                                            |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `correctness`       | deny: `nan_comparison`, `self_assignment`                                                                                                                                                                                                                                                                                       |
| `suspicious`        | warn: `unreachable_code`, `unused_must_use`, `unused_result`, `ignored_error`, `closed_type_switch`, `deprecated`, `deprecated_safe`, `confusable_idents`, `hidden_chars`, `missing_f_prefix`, `literal_spread_mismatch`, `assoc_type_shadowing`, `borrowed_ref_call`, `spawn_borrows`, `resize_while_iterating`, `unknown_cfg` |
| `complexity`        | warn: `unused_variables`, `unused_imports`, `dead_code`, `unused_fields`, `bool_comparison`, `redundant_cast`, `needless_bool`, `identity_op`                                                                                                                                                                                   |
| `perf`              | warn: `redundant_clone`, `needless_format`                                                                                                                                                                                                                                                                                      |
| `style`             | warn: `while_true`, `non_snake_case`, `non_camel_case_types`, `non_upper_case_globals`, `sup_path`, `local_use`, `unused_doc_comments`, `plain_module_doc`                                                                                                                                                                      |
| `pedantic`          | allow: `needless_return`, `missing_docs`, `too_many_params`                                                                                                                                                                                                                                                                     |
| `unused`            | `unused_variables`, `unused_imports`, `dead_code`, `unused_fields`, `unreachable_code`, `unused_must_use`, `unused_result`, `unused_doc_comments`                                                                                                                                                                               |
| `nonstandard_style` | `non_snake_case`, `non_camel_case_types`, `non_upper_case_globals`, `sup_path`, `local_use`                                                                                                                                                                                                                                     |
| `warnings`          | 수준이 warn인 모든 린트. 이후 릴리스가 추가하는 린트도 포함                                                                                                                                                                                                                                                                     |
| `all`               | 이후 릴리스가 추가하는 린트까지 포함한 모든 린트                                                                                                                                                                                                                                                                                |

`warnings`는 rustc와 같은 뜻입니다. 이 그룹을 deny하면(`lints`의 `"warnings": "deny"`, `-D warnings`, `#![deny(warnings)]`) 모든 경고가 에러가 되고, 이후 릴리스가 추가하는 린트와 사용 자제도 마찬가지입니다. 릴리스가 바뀌어도 계속 빌드되어야 하는 프로젝트는 toolchain을 고정합니다(`nabi.nabion`의 `toolchain`, [9.10.6](../009-tools/910-nabi-frontend.md)). 린트마다 적힌 릴리스 열은 참고용입니다.

어떤 경고는 린트 단계가 아니라 컴파일러가 직접 내지만, 그래도 린트에 속합니다. 닮은 식별자는 `confusable_idents`, 문자열이나 주석 안의 보이지 않는 문자는 `hidden_chars`, 성립할 수 없는 `cfg` 검사는 `unknown_cfg`, 잘못 놓인 문서 주석은 `unused_doc_comments`입니다. 이 경고의 수준도 다른 린트처럼 린트 이름으로 정합니다.

린트 진단은 수준이 어디서 왔는지 알려 줍니다. `` `#[warn(unused_variables)]` on by default ``, `` `-D unused` on the command line ``, 매니페스트에서 온 수준이면 `` `"unused_variables": "deny"` in `lints` of nabi.nabion ``, 속성이 정했으면 그 속성에 붙은 레이블입니다. 모르는 린트나 그룹 이름은 경고이며, 가장 가까운 이름을 알려 주고 `nabi lint --list`를 가리킵니다. 제거된 린트(대부분 에러가 됨)의 이름은 속성, `-A` / `-W` / `-D`, `lints` 어디에 써도 받아들여지고 아무 일도 하지 않습니다. `-D warnings`에서도 보고하지 않습니다.

`nabi lint --list`는 린트를 그룹별로 기본 수준, 추가된 릴리스와 함께 출력하고, 이어서 나머지 그룹을 출력합니다.

어떤 결과에는 그것을 푸는 편집이 딸려 있습니다(`while true` -> `loop`, 쓰지 않는 `use` 삭제). 에디터는 이를 빠른 수정으로 보여 주고, `nabi fix`([9.10.8](../009-tools/910-nabi-frontend.md#nabi-fix-수정-적용))는 패키지 전체에 적용합니다.

`nabic check --check-library`([9.1.2](../009-tools/901-nabic-cli.md#nabic-check-진단))와 `nabi lint --check-library`([9.10.8](../009-tools/910-nabi-frontend.md#nabi-lint-린터))는 표준 라이브러리 자체의 코드도 그 수준으로 검사합니다. 모든 린트는 기본 수준이고, `missing_docs`만 `deny`입니다. 표준 라이브러리의 모든 공개 항목에는 문서 주석이 있습니다([stdlib 0.5.14](../../refs-standard-libraries/000-meta/005-notation.md#0514-문서와-속성)).

## 6.2.10. `#[non_exhaustive]` 외부 완전성 검사 회피

```nabi
#[non_exhaustive]
pub enum ApiError {
    NotFound,
    Unauthorized,
}
```

`#[non_exhaustive]`는 `enum`이나 `struct`에 붙일 수 있습니다. `enum`에 붙이면 외부 패키지에서 그 타입을 `match`할 때 모든 변형을 처리하더라도 나머지 가지(`_ => ...`)를 더 써야 합니다. 덕분에 라이브러리 작성자는 SemVer 호환성을 깨지 않고 나중에 새 변형을 추가할 수 있습니다.

```nabi
#[non_exhaustive]
pub struct ClientOptions {
    pub retries: i32 = 3;
    pub verbose: bool = false;
}

let o = ClientOptions { retries: 5 };           // 다른 패키지에서도 OK
let p = ClientOptions { verbose: true, ..o };   // OK
let ClientOptions { retries, .. } = p;          // 다른 패키지에서는 `..` 필요
```

`struct`에 붙이면 그 패키지가 나중에 필드를 더할 수 있는 레코드라는 뜻입니다.

- 외부 패키지에서 쓰는 struct 패턴(`let`, `match`, `if let`)은 `..`로 끝나야 합니다. `..`가 없으면 에러이고, 에러 메시지는 `..`를 붙인 패턴을 보여 줍니다. 정의한 패키지 안에서는 모든 필드를 나열해도 됩니다.
- struct를 처음 릴리스한 뒤에 더하는 필드는 모두 기본값([2.3.3](../002-types/203-struct.md#233-필드-기본값))을 가집니다. 그래서 그 필드를 생략한 리터럴은 계속 컴파일됩니다. 컴파일러는 struct의 이력을 볼 수 없으므로 이 규칙은 작성자가 지킵니다. 나중에 semver 검사가 이를 확인합니다.
- Rust와 달리 다른 패키지에서도 struct 리터럴과 `..base` spread([2.3.4](../002-types/203-struct.md#234-필드-spread))를 쓸 수 있습니다. 리터럴은 기본값이 있는 필드를 생략하고 나머지를 적습니다. 마땅한 기본값이 없는 필드는 모든 리터럴에 적어야 합니다.

## 6.2.11. 쓰지 않은 결과: `unused_result`, `#[discardable]`, `#[must_use]`

```nabi
fn calculate() -> i32 { ... }

#[discardable]
fn insert(self, k: K, v: V) -> V | none { ... }

#[must_use("thread is never joined")]
pub struct JoinHandle<T> { ... }
```

값이 `()`, `none`, `Never`가 아닌 식 문장은 `unused_result` 린트로 경고합니다. `calculate();`는 `i32`를 버립니다. `try`, `try!`, `await`를 거친 값은 그 호출의 값으로 봅니다. `try? f();` 문장은 대신 `ignored_error`가 보고합니다. 블록 같은 문장(`if`, `match`, 블록, 루프)은 검사하지 않습니다. 그 값은 각 가지의 값이기 때문입니다. 값을 일부러 버리려면 `_ = expr;`([4.2](../004-functions/402-parameters.md))나 `let _ = expr;`로 씁니다.

함수나 메서드에 붙인 `#[discardable]`은 그 결과를 버려도 된다는 뜻입니다. 이 함수를 부르는 문장은 경고하지 않습니다. 인자는 받지 않습니다. 트레잇 메서드에 붙이면 모든 impl에 적용됩니다. 표준 라이브러리는 밀어낸 값이나 부수 정보를 돌려주는 메서드에 이 속성을 붙입니다. `Dict::insert` / `remove`, `Set::insert` / `remove`, `List::pop` / `remove` / `drain`, `Deque::pop_front` / `pop_back`, `BinaryHeap::pop`, `Atomic::swap` / `fetch_*`, `Cell::replace` / `take`, `marker::replace` / `take`, `mem::replace`, `Dir::copy`, `fs::copy`, `io::copy`, `io::copy_async`가 해당합니다. 짧은 쓰기(`Write::write -> usize`), `checked_*`, `str::trim` 같은 순수 메서드는 버릴 수 있는 결과가 아닙니다.

`#[must_use]`는 함수나 메서드, `struct`, `enum`에 붙일 수 있고, 메시지를 붙일 수 있습니다(`#[must_use("..")]`). 함수에 붙이면 메시지를 더합니다. 그 결과를 버리면 `unused_result` 대신 `unused_must_use` 경고가 납니다. 타입에 붙이면 더 강합니다. 그 타입의 값을 내는 식 문장과, 그 타입이면서 한 번도 읽지 않는 지역 변수에 `unused_must_use` 경고가 납니다. `#[discardable]` 함수가 돌려준 값이어도 마찬가지입니다. 경고에는 속성의 메시지가 함께 나옵니다. `async fn` 호출이나 `async` 블록의 값과 `thread::JoinHandle`([stdlib 3.4.2](../../refs-standard-libraries/300-std/304-thread.md#342-api))은 `#[must_use]`입니다. 기다리지 않은 future는 실행되지 않습니다. 합류하지 않은 스레드는 프로그램이 끝나기 전에 끝나지 않을 수 있습니다. `detach`는 스레드를 따로 실행한다는 뜻을 밝힙니다. 나머지는 [stdlib 0.5.14](../../refs-standard-libraries/000-meta/005-notation.md#0514-문서와-속성)에 있습니다. `#[must_use]` 타입은 속성이 붙은 바로 그 타입입니다. 이름이 같은 다른 패키지의 타입은 해당하지 않습니다.

타입의 메시지는 "this" 뒤에 이어지도록 씁니다. 경고는 `this <message>`로 나옵니다. 처음 나오는 `": "` 뒤의 글은 `help:` 줄이 되고, 그 안의 `{}`는 버려진 식의 소스(지역 변수면 그 이름)로 바뀝니다. `#[must_use("future is never awaited, so its body never runs: write `await {}`")]`는 ``this future is never awaited, so its body never runs`` 경고와 ``help: write `await fetch()` ``를 냅니다. 메시지가 없으면 경고가 타입을 밝힙니다. ``this value of type `T` is never used``.

## 6.2.12. `#[track_caller]` 호출 위치 전달

```nabi
#[track_caller]
fn expect_positive(n: i32) -> i32 {
    if n <= 0 { panic("not positive") }      // 위치: expect_positive 를 부른 곳
    n
}
```

- 함수는 호출 위치를 숨겨진 마지막 `str` 인자로 받습니다. 함수 안의 panic은 그 위치를 보고합니다([4.14.13](../004-functions/414-throws.md#41413-panic과-fatal-에러)).
- 추적 대상 함수가 다른 추적 대상 함수를 부르면 받은 위치를 그대로 넘깁니다.
- 추적 대상 함수를 함수 값으로 쓰면 그 값을 만든 위치를 보고합니다.
- `async fn`에 붙이면 호출만 추적하고 코루틴 본체는 추적하지 않습니다.
- `extern`(런타임) 선언에 붙이면 그 심볼이 위치 인자를 하나 더 받습니다([8.5.7](../008-abi/805-extern-symbols.md#857-진단-영역)).
- `main`, `extern "C" fn`, `#[export_name]` 함수에는 붙일 수 없습니다.

잘못된 입력에 panic을 일으키는 표준 라이브러리 함수(`panic`, `unreachable`, `assert*`, 인덱싱, 슬라이싱, `unwrap`, `List::insert` / `remove` 등)는 `#[track_caller]`입니다.

## 6.2.13. `#[deprecated_safe]` 지금은 안전, 나중에 `unsafe`

```nabi
#[deprecated_safe("`ptr` must point at a NUL-terminated string")]
pub fn from_ptr(ptr: Ptr<u8>) -> CStr { ... }
```

`#[deprecated_safe("note")]`는 나중 릴리스에서 `unsafe`가 될 라이브러리의 함수, 메서드, extern 함수, static을 표시합니다. `unsafe` 블록이나 `unsafe fn` 밖에서 그 함수를 호출하거나 그 static을 쓰면 린트 `deprecated_safe` 경고가 메시지와 함께 납니다. 호출을 `unsafe { .. }`로 감싸면 됩니다. 이 코드는 지금도 컴파일되고, 항목이 `unsafe`가 된 뒤에도 그대로 맞습니다. `unsafe` 안에서는 경고가 나지 않습니다.

이 속성은 표준 라이브러리와 라이브러리 패키지용입니다. 빌드하는 프로그램의 함수에 붙이면 에러입니다. 그 함수는 `unsafe fn`으로 만듭니다. 함수, 메서드, extern 함수, static이 아닌 항목에 붙여도 에러입니다.

## 6.2.14. `#[sealed]` 정의한 패키지에서만 구현

```nabi
/// `Atomic<T>`가 지원하는 원소 타입.
#[sealed]
pub trait AtomicPrimitive {}
```

트레잇에 `#[sealed]`를 붙이면 그 트레잇을 정의한 패키지만 구현할 수 있습니다. 다른 패키지에서 그 트레잇을 `impl`하면 에러입니다. 에러는 트레잇이 sealed라는 것과 그 트레잇을 가진 패키지를 알려 줍니다. 그 밖에는 다른 트레잇과 똑같이 동작합니다. 다른 패키지도 바운드(`T: AtomicPrimitive`)에 쓰고, 메서드를 부르고, `use`로 가져올 수 있습니다.

라이브러리가 그 트레잇을 구현한 타입을 모두 알아야 할 때 트레잇을 sealed로 만듭니다. 건전성 때문일 수도 있고(원자 연산은 그 타입에만 있습니다), 다른 impl은 무시되기 때문일 수도 있습니다. 표준 라이브러리는 `AtomicPrimitive`를 sealed로 둡니다([stdlib 2.16](../../refs-standard-libraries/200-core/216-sync.md)).

toolchain의 각 계층은 저마다 별개의 패키지입니다([5.6.4](../005-modules/506-visibility.md#564-pubpkg-패키지-내부)). `core`가 sealed로 둔 트레잇의 impl은 `core`에 있습니다. `#[sealed]`는 인자를 받지 않으며, 트레잇이 아닌 곳에 붙이면 에러입니다.

## 6.2.15. `#[internal]` toolchain 패키지끼리 공유

```nabi
/// `fd`의 준비를 기다리는 task를 모두 깨움.
#[internal]
pub fn wake_io(fd: i32) { .. }
```

`#[internal]`은 toolchain의 패키지인 `bare`, `core`, `std`가 서로 공유하지만 API는 아닌 `pub` 항목을 표시합니다. 함수, 메서드, `const`, `static`, 필드에 붙일 수 있습니다.

- 다른 패키지에서 쓰면(호출, 함수 값, 읽기) "internal to the Nabi toolchain" 에러입니다. 항목은 그대로 해소되므로 에러가 항목 이름을 알려 줍니다.
- `#[internal("..")]`은 대신 쓸 것을 적고, 에러가 그것을 보여 줍니다(`Int::from_literal`은 `s.parse::<Int>()`를 알려 줍니다). 설명이 없으면 에러는 그 항목이 컴파일러 전용이라고 알려 줍니다.
- `#[doc(hidden)]` 항목처럼 API 문서(`nabi doc`), 언어 서버의 자동 완성과 호버 목록, "did you mean" 제안에서 빠집니다.
- 새 가시성 단계가 아닙니다([5.6.1](../005-modules/506-visibility.md#561-네-단계)). 항목은 `pub`이고, 이 검사는 가시성과 따로 이루어집니다.
- toolchain의 패키지만 이 속성을 쓸 수 있습니다. 다른 패키지의 항목에 붙이면 에러입니다. 항목을 패키지 안에만 두려면 `pub(pkg)`로 만드세요.

이 속성이 붙은 항목은 [stdlib 0.4.4](../../refs-standard-libraries/000-meta/004-lang-slot-table.md)에 있습니다. 한 계층 안에서만 쓰는 항목은 `pub(pkg)`이고, 컴파일러가 lowering한 코드에서 부르는 함수는 lang 슬롯으로 찾으므로 둘 다 `#[internal]`이 필요 없습니다.

## 6.2.16. 정리

위의 속성은 컴파일러와 도구가 직접 인식하는 내장 속성입니다. 메타 블록으로 따로 정의하지 않아도 됩니다.

`#[lang]`, `#[literal]` 같은 매직 속성은 언어의 의미와 결합되어 있으므로 다른 절에서 정의합니다.

### 그 밖의 내장 속성

컴파일러는 다음 속성도 인식합니다. 각 속성은 해당 기능을 다루는 곳에서 정의합니다.

| 속성                                                                                                                                          | 붙는 곳                                        | 의미                                                                                                                                                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `#[path("file.nabi")]`                                                                                                                        | `mod name;`                                    | `name.nabi` 대신 그 파일에서 모듈을 읽음 ([5.4.6](../005-modules/504-modules.md#546-사용자-정의-경로-path))                                                                                                                                                      |
| `#![no_implicit_nabi]`                                                                                                                        | 파일 (내부)                                    | 그 파일의 묵시적 `use core::prelude::*;`를 끔 ([stdlib 0.2.6](../../refs-standard-libraries/000-meta/002-import.md#026-적용-해제-no_implicit_nabi))                                                                                                              |
| `#[export_name("sym")]`                                                                                                                       | `extern "C"` / `extern "system"` fn            | 함수를 맹글링하지 않은 심볼 `sym`으로 내보냄 (wasm32에서는 그 이름의 wasm export). 도달 불가 함수 제거의 루트 ([9.5.8](../009-tools/905-symbol-mangling.md)). 일반 함수에서는 에러 ([5.9.10](../005-modules/509-extern-block.md#5910-extern-fn-정의외부에-노출)) |
| `#[export]`                                                                                                                                   | `extern "C"` / `extern "system"` fn            | 함수 자신의 이름으로 쓰는 `#[export_name]` ([5.9.10](../005-modules/509-extern-block.md#5910-extern-fn-정의외부에-노출))                                                                                                                                         |
| `#[on_panic(return = v)]`, `#[on_panic]`                                                                                                      | `extern "C"` / `extern "system"` fn            | 함수 안의 panic을 보고한 뒤, 프로세스를 abort하는 대신 `v`(정수, 부동소수, `bool` 리터럴, null 포인터면 `0`, 결과가 없으면 없음)를 돌려줌 ([5.9.10](../005-modules/509-extern-block.md#on_panic-abort-대신-c에-줄-값))                                           |
| `#[errno]`                                                                                                                                    | `extern "C"` / `extern "system"` 블록이나 선언 | 호출마다 돌아오자마자 errno(Windows에서는 `GetLastError`도)를 저장해 `bare::ffi::errno()`가 읽게 함 ([stdlib 1.7.11](../../refs-standard-libraries/100-bare/107-ffi.md#1711-errno-errno와-getlasterror)). `extern "nabi"` 블록과 함수에서는 에러                 |
| `#[leaf]`                                                                                                                                     | `extern "C"` / `extern "system"` 블록이나 선언 | 호출 앞뒤의 park를 건너뜀. 싸지만 함수가 블록하거나 콜백하면 안 됨 ([stdlib 1.7.1](../../refs-standard-libraries/100-bare/107-ffi.md#leaf-짧은-호출)). `extern "nabi"` 블록에서는 에러                                                                           |
| `#[no_mangle]`                                                                                                                                | 함수                                           | 함수를 이름 린트와 미사용 함수 린트에서 뺌. 심볼은 바꾸지 않음. 심볼 이름은 `#[export_name]`으로 정함                                                                                                                                                            |
| `#[wit::export]`                                                                                                                              | 함수, `pub struct`                             | WIT export를 구현함. 함수 또는 resource ([stdlib 1.8](../../refs-standard-libraries/100-bare/108-wit.md))                                                                                                                                                        |
| `#[niche(..)]`                                                                                                                                | newtype struct                                 | 타입에 없는 값을 선언함. 그 값이 `T \| none`의 niche가 됨 ([2.7.4](../002-types/207-niche-optimization.md#274-opt-in-niche-niche))                                                                                                                               |
| `#[display("text")]`                                                                                                                          | `struct`, `enum`, enum variant                 | `f"text"`를 쓰는 `Display`를 구현함 ([stdlib 2.10.14](../../refs-standard-libraries/200-core/210-fmt.md#21014-derive-정책-요약))                                                                                                                                 |
| `#[intrinsic("nabi.OP.TYPE")]`                                                                                                                | 표준 라이브러리 전용                           | 함수나 메서드를 컴파일러 연산에 묶음. 사용자 코드에서는 에러 ([stdlib 0.3](../../refs-standard-libraries/000-meta/003-intrinsics.md))                                                                                                                            |
| `#[no_safepoint]`                                                                                                                             | `extern "nabi"` 블록                           | toolchain 내부용. 블록의 함수는 할당도 블로킹도 하지 않으므로 그 호출은 safepoint가 아님. 다른 블록에서는 에러 ([5.9.2](../005-modules/509-extern-block.md#592-abi-명시))                                                                                        |
| `#[sealed]`                                                                                                                                   | `trait`                                        | 정의한 패키지만 그 트레잇을 구현함 ([6.2.14](#6214-sealed-정의한-패키지에서만-구현))                                                                                                                                                                             |
| `#[internal]`                                                                                                                                 | 함수, 메서드, `const`, `static`, 필드          | `bare`, `core`, `std`끼리만 공유함 ([6.2.15](#6215-internal-toolchain-패키지끼리-공유))                                                                                                                                                                          |
| `#[runtime_attribute(name)]`                                                                                                                  | `struct`                                       | 런타임 속성 `#[name(..)]`을 선언합니다. 값은 `Inspect` 설명에 남습니다 ([6.10.8](610-reflection.md#6108-런타임-속성))                                                                                                                                            |
| `#[inspect(skip)]`                                                                                                                            | 필드                                           | 그 필드를 타입의 `Inspect` 설명에서 뺍니다 ([6.10.7](610-reflection.md#6107-typeinfo-타입의-설명))                                                                                                                                                               |
| `#[renamed_from("old")]`                                                                                                                      | 필드                                           | 필드의 예전 이름을 설명에 남깁니다 ([6.10.8](610-reflection.md#6108-런타임-속성))                                                                                                                                                                                |
| `#[available(macos = "13.0")]`                                                                                                                | 함수, 메서드, `extern "objc"` 블록의 메서드    | API가 필요로 하는 macOS. 배포 타깃이나 둘러싼 `if objc::available(macos: "13.0")`이 덮지 않으면 호출이 에러 ([stdlib 1.10.13](../../refs-standard-libraries/100-bare/110-objc.md#11013-가용성과-배포-타깃))                                                      |
| `#[objc::class(..)]`, `#[objc::protocol(..)]`, `#[objc::category(..)]`, `#[selector("..")]`, `#[returns_retained]`, `#[returns_not_retained]` | `extern "objc"` 블록, 그 메서드                | Objective-C 클래스와 그 메서드 ([stdlib 1.10.2](../../refs-standard-libraries/100-bare/110-objc.md#1102-extern-objc-블록))                                                                                                                                       |
