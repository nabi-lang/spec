# 3.18. `test::` - 매개변수를 받는 테스트의 값

매개변수가 있는 `#[test]` 함수([refs-lang 6.2.5](../../refs-lang/006-meta-system/602-built-in-attributes.md#625-test-테스트-함수-마커))는 여러 입력으로 실행되고, 인자는 저마다 그 타입에 맞춰 만들어집니다. `std::test`에는 이 값을 만드는 트레잇이 있습니다.

```nabi
// std::test
pub trait Generate {
    fn generate(ref g: Gen) -> Self;    // a value drawn from g
}

pub struct Gen { .. }
impl Gen {
    pub fn any<T: Generate>(ref self) -> T;
    pub fn range<R: SampleRange>(ref self, r: R) -> R::Item;
}
impl Rng for Gen {}
impl Debug for Gen {}
```

- `any()`는 그 자리에서 요구하는 타입의 아무 값입니다. `range(r)`는 정수 타입의 범위 `r`에 든 값이고, 양 끝이 다른 값보다 자주 나옵니다. `r`이 비어 있으면 panic합니다.
- `Gen`은 `random::Rng`이기도 해서([3.9](309-random.md)) `bool`, `choice`, `shuffle` 등을 쓸 수 있습니다.

## 3.18.1. 값을 만들 수 있는 타입

다음 타입이 `Generate`를 구현합니다. `i8`부터 `i64`, `u8`부터 `u64`, `isize`와 `usize`, `f32`, `f64`, `bool`, `char`, `str`, `List`, `Set`, `Dict`, 배열, 원소 2~4개인 튜플, `T | none`, `GcPtr`입니다. 다른 타입을 담는 타입은 담긴 타입도 구현해야 합니다.

숫자는 작은 값과 범위의 양 끝이 자주 나오고, 부동소수점에는 무한대와 NaN도 나옵니다. 리스트와 문자열은 짧은 것도 긴 것도 있고, 문자열에는 허술한 코드를 깨뜨리는 문자가 섞입니다. 긴 리스트는 실행 뒤쪽에 나옵니다.

## 3.18.2. 직접 만든 타입

`#[derive(Generate)]`는 필드마다 그 타입의 아무 값을 넣고, enum은 아무 variant나 고릅니다. 모든 값이 쓸 만하지는 않다면 `impl`을 직접 씁니다.

```nabi
use std::test::{Gen, Generate};

#[derive(Debug)]
struct Date { year: i64; month: i64; name: str; }

impl Generate for Date {
    fn generate(ref g: Gen) -> Date {
        Date { year: g.range(1900..2100), month: g.range(1..=12), name: g.any() }
    }
}
```

매개변수 타입에 `Generate`가 없으면 그 매개변수 자리의 에러이고, 써야 할 줄을 보여 줍니다.

## 3.18.3. 더 작은 입력

입력이 실패하면 `nabi test`는 `generate`가 `g`에서 뽑은 값을 낮춰 테스트를 다시 실행합니다. 매번 별도의 프로세스에서 실행하고, 같은 방식으로 실패하는 동안 되풀이합니다. 그래서 `impl`에 따로 쓸 것은 없습니다. 낮은 값을 뽑을수록 단순한 값이 되게만 하면 됩니다. 테스트와 상관없는 입력은 `return`으로 건너뜁니다.
