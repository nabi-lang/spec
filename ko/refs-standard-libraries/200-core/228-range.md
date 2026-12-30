# 2.28. `range::`: 범위 타입

`core::range`에는 [refs-lang 3.7](../../refs-lang/003-expressions/307-range-expressions.md)의 범위 표현식이 만드는 여섯 타입과, 범위를 반복자로 만드는 트레잇 `Step`이 있습니다. `Range`와 `RangeInclusive`는 prelude에 있습니다. 나머지 타입과 `Step`은 `range::`나 `use`로 이름을 적습니다.

```nabi
// core::range
pub struct Range<T> { pub start: T; pub end: T; }                // a..b
pub struct RangeInclusive<T> { pub start: T; pub end: T; /* 비공개 */ }   // a..=b
pub struct RangeFrom<T> { pub start: T; }                         // a..
pub struct RangeTo<T> { pub end: T; }                             // ..b
pub struct RangeToInclusive<T> { pub end: T; }                    // ..=b
pub struct RangeFull;                                             // ..

pub trait Step: PartialOrd + Clone {
    fn forward_checked(self, count: usize) -> Self | none;
    fn backward_checked(self, count: usize) -> Self | none;
    fn steps_between(start: Self, end: Self) -> usize | none;
}
```

각 형태는 형태마다 하나씩 있는 `core::range`의 `#[literal]` 핸들러가 만듭니다([refs-lang 6.5](../../refs-lang/006-meta-system/605-literal-magic.md)). `Range`는 `range_type` lang item이기도 합니다. 경계는 공개 필드이므로 `r.start`와 `r.end`로 읽고, 구조체 리터럴은 표현식과 똑같이 범위를 만듭니다. `Range { start: 0, end: 5 }`는 `0..5`입니다. `RangeInclusive`에는 기본값이 있는 비공개 필드(아래 참고)도 있으므로, 그 리터럴도 `start`와 `end`만 적습니다.

`Step`이 왜 별도 트레잇인지는 [2.7.3](207-iter.md)에서, 각 범위 표현식이 어떻게 풀리는지는 [2.7.4](207-iter.md)에서 설명합니다. 이 페이지는 각 타입이 무엇을 제공하는지 나열합니다.

## 2.28.1. 트레잇 구현

| 트레잇                | `Range`         | `RangeInclusive` | `RangeFrom`     | `RangeTo`       | `RangeToInclusive` | `RangeFull` |
| --------------------- | --------------- | ---------------- | --------------- | --------------- | ------------------ | ----------- |
| `Clone`               | `T: Clone`      | `T: Clone`       | `T: Clone`      | `T: Clone`      | `T: Clone`         | 예          |
| `Copy`                | `T: Copy`       | 아니요           | 아니요          | 아니요          | 아니요             | 예          |
| `PartialEq` / `Eq`    | `T`에서         | `T`에서          | `T`에서         | `T`에서         | `T`에서            | 예          |
| `Hash`                | `T: Hash`       | `T: Hash`        | `T: Hash`       | `T: Hash`       | `T: Hash`          | 예          |
| `Debug`               | `T: Debug`      | `T: Debug`       | `T: Debug`      | `T: Debug`      | `T: Debug`         | 예          |
| `Iterator`            | `T: Step`       | `T: Step`        | `T: Step`       | 아니요          | 아니요             | 아니요      |
| `DoubleEndedIterator` | `T: Step`       | `T: Step`        | 아니요          | 아니요          | 아니요             | 아니요      |
| `ExactSizeIterator`   | `T: Step`       | `T: Step`        | 아니요          | 아니요          | 아니요             | 아니요      |
| `Contains<T>` (`in`)  | `T: PartialOrd` | `T: PartialOrd`  | `T: PartialOrd` | `T: PartialOrd` | `T: PartialOrd`    | 모든 `T`    |

`RangeInclusive`의 동등 비교와 해시는 비공개 필드도 포함합니다. 그래서 끝까지 순회한 범위는 경계가 같은 새 범위와 같지 않습니다.

`Debug`는 범위를 소스에 적는 모양 그대로 씁니다. `0..5`, `1..=3`, `3..`, `..3`, `..=3`, `..`입니다. 마지막 항목을 꺼낸 `RangeInclusive`는 ` (exhausted)`를 붙입니다. `2..=2 (exhausted)`입니다. `Display`는 없습니다.

`x in r`은 `Contains::contains(r, x)`이고([2.3](203-ops.md)) `PartialOrd`만 필요합니다. 그래서 부동소수 범위는 순회하지 못해도 포함 여부는 검사합니다.

| 범위    | `x in r`이 참인 경우 |
| ------- | -------------------- |
| `a..b`  | `a <= x && x < b`    |
| `a..=b` | `a <= x && x <= b`   |
| `a..`   | `a <= x`             |
| `..b`   | `x < b`              |
| `..=b`  | `x <= b`             |
| `..`    | 언제나               |

정렬 컬렉션은 여섯 가지 중 무엇이든 키 범위로 받고([2.9.5c](209-collections.md)), `std::random`은 `Range`와 `RangeInclusive`에서 표본을 뽑습니다([3.9](../300-std/309-random.md)).

## 2.28.2. 순회

`Range`, `RangeInclusive`, `RangeFrom`은 `T: Step`일 때 반복자입니다. 나머지 셋은 시작이 없으므로 순회하지 않습니다. 반복자인 범위는 그 자체가 반복자입니다. `next`와 `nth`는 `start`를 앞으로 옮기고 `next_back`은 `end`를 내리므로, 변수에 대고 부르면 그 변수를 소모합니다. 범위는 값이므로 `for i in r`과 어댑터(`r.collect()`, `r.rev()`)는 자기 복사본을 진행시키고 `r`은 그대로 둡니다.

- **`Range`는** `start`를 내고, 그다음 값이 `end`보다 작은 동안 다음 값을 하나씩 냅니다. `start >= end`이면 비어 있습니다. `next_back`은 `end - 1`부터 아래로 냅니다.
- **`RangeInclusive`는** `start`부터 `end`까지, `end`를 포함해 냅니다. `end`가 타입의 최댓값이어도 마찬가지입니다. `250u8..=255u8`은 여섯 값을 냅니다. 비공개 플래그가 어느 쪽 끝에서든 마지막 항목을 꺼냈음을 기록하고, 그 뒤로 범위는 비어 있습니다. `start > end`이면 처음부터 비어 있습니다.
- **`RangeFrom`에는** 끝이 없습니다. 다음 값이 타입의 최댓값을 넘어설 때 멈추며, 최댓값은 내지 않습니다. `(254u8..)`는 `254`만 냅니다. 양방향도 아니고 길이를 알 수도 없습니다.

```nabi
let v: List<i32> = (0..10).rev().collect();   //→ [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
let w: List<u8> = (254u8..).collect();        //→ [254]
let c: List<char> = ('a'..='e').collect();    //→ ['a', 'b', 'c', 'd', 'e']
```

`nth(n)`은 `forward_checked(n)` 호출 한 번이므로 `nth`와 `step_by`는 세 타입 모두에서 O(1)입니다. `RangeFrom::nth`가 최댓값을 넘으면 이진 탐색(O(log n))으로 마지막 값을 찾고, 한 칸씩 진행했을 때처럼 `none`을 돌려줍니다. `len()`과 `count()`는 `steps_between(start, end)`이고 `RangeInclusive`는 여기에 1을 더하며, O(1)입니다. `usize`에 들어가지 않는 길이는 `range length overflows usize`로 panic합니다(64비트 타깃에서 `(i64::MIN..=i64::MAX).len()`). `exact_len()`은 그 대신 `none`을 돌려줍니다.

## 2.28.3. `Step`

`Step`은 값을 몇 칸 옮깁니다. 어떤 타입에 `Step`을 구현하면 위의 세 범위가 그 타입 위를 순회합니다.

- `forward_checked(self, count)`는 `self`를 `count`칸 앞으로 옮긴 값이고, 타입의 마지막 값을 넘어서면 `none`입니다.
- `backward_checked(self, count)`는 `self`를 `count`칸 뒤로 옮긴 값이고, 타입의 첫 값을 넘어서면 `none`입니다.
- `steps_between(start, end)`는 `start`에서 `end`까지의 칸 수이고, `end`가 `start`보다 앞이거나 그 수가 `usize`에 들어가지 않으면 `none`입니다.

라이브러리는 모든 고정 폭 정수 타입(`i8`부터 `i64`, `isize`, `u8`부터 `u64`, `usize`)과 `char`에 `Step`을 구현합니다. `bool`, 부동소수, `Int`, `Float`에는 구현하지 않습니다. 그래서 `for x in 0.0..1.0`은 에러(E0068)이지만 `x in 0.0..1.0`은 에러가 아닙니다.

- **정수.** 한 칸은 `+ 1`입니다. `count`가 타입의 최댓값보다 크면, 0보다 작은 부호 있는 값이 위로 옮겨 가는 경우처럼 결과가 들어맞더라도 `none`입니다. `(-100i8).forward_checked(200)`은 `none`입니다. `steps_between`은 오버플로 없이 0을 가로질러 셉니다. `i8::steps_between(-128, 127)`은 `255`입니다.
- **`char`.** 한 칸은 다음 유니코드 스칼라 값으로 옮깁니다. 서로게이트 `0xD800..=0xDFFF`는 스칼라 값이 아니므로 양방향 모두에서, 그리고 셀 때도 건너뜁니다. `'\u{D7FF}'..='\u{E000}'`은 두 글자를 냅니다. `'\u{10FFFF}'` 너머는 `none`입니다.

```nabi
use core::range::Step;

'a'.forward_checked(2);                 //→ 'c'
255u8.forward_checked(1);               //→ none
i32::steps_between(3, 7);               //→ 4
i32::steps_between(7, 3);               //→ none
```

사용자 타입은 `use core::range::Step;`으로 `Step`을 구현합니다([2.7.3](207-iter.md)).
