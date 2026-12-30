# 2.26. `hint::`: 최적화 힌트

`core::hint`에는 최적화기가 따르는 힌트가 있습니다. 지금은 항목이 `black_box` 하나입니다. 이 모듈은 prelude에 있으므로 `hint::black_box`에는 `use`가 필요 없습니다.

```nabi
// core::hint
pub fn black_box<T>(x: T) -> T;
```

## 2.26.1. `black_box`

`black_box(x)`는 `x`를 그대로 돌려주지만, 최적화기는 이를 꿰뚫어 볼 수 없습니다. 값은 전용 슬롯에 저장되었다가 volatile load로 다시 읽히므로([1.5](../100-bare/105-volatile.md)), 컴파일러는 결과가 `T` 타입의 어떤 값이든 될 수 있고 `x`가 쓰였다고 가정해야 합니다.

- `x`를 만든 계산은 다른 곳에서 쓰지 않더라도 제거되지 않습니다.
- 결과를 받는 계산은 `x`가 상수였더라도 상수로 접히지 않습니다.

```nabi
let x = hint::black_box(41) + 1;   //→ 42, 컴파일 시간에 42로 접히지 않고 실행 시간에 계산됨
```

벤치마크는 측정 구간의 입력을 감싸서 작업이 루프 밖으로 끌려 나가거나 컴파일 시간에 계산되지 않게 하고, 결과를 감싸서 작업이 죽은 코드로 제거되지 않게 합니다([2.25](225-bench.md)). `Bench::iter`는 이미 클로저의 결과를 `black_box`에 통과시키므로, 보통은 입력만 감싸면 충분합니다.

```nabi
#[bench]
fn parse_1kb(b: bench::Bench) {
    let input = sample(1024);
    b.iter(|| parse(hint::black_box(input)));
}
```

`black_box`는 최적화에 관한 힌트일 뿐입니다. 프로그램이 계산하는 내용에는 영향이 없고, 메모리 펜스나 동기화 지점도 아니며([2.16](216-sync.md)), 계산을 상수 시간으로 만들지도 않습니다. 비밀 값은 `crypto::constant_time_eq`로 비교합니다([2.21](221-crypto.md)). `List` 같은 참조 타입에서는 원소가 아니라 핸들이 volatile 슬롯을 거칩니다. 그래도 최적화기는 결과가 어느 리스트인지 알 수 없으므로 그 내용에 대해 아무것도 가정할 수 없습니다. 비용은 호출마다 store 하나와 load 하나입니다.

## 2.26.2. 다른 언어와 비교

| 언어 | 항목                                          |
| ---- | --------------------------------------------- |
| Rust | `std::hint::black_box`                        |
| Go   | 없음. 결과를 패키지 수준 변수에 저장함        |
| Zig  | `std.mem.doNotOptimizeAway`                   |
| C++  | `benchmark::DoNotOptimize` (Google Benchmark) |
| Nabi | `hint::black_box`                             |
