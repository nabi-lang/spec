# 2.29. `tuple::`: 튜플 트레잇 구현

`core::tuple`은 튜플에 트레잇을 줍니다. 튜플 타입 `(A, B, ..)` 자체는 언어의 일부입니다([2.9.6](209-collections.md)). 이 모듈은 자기 항목을 선언하지 않고, 원소가 1개부터 12개인 모든 튜플에 대한 구현만 둡니다.

```nabi
// core::tuple, (A,)부터 (A, B, C, D, E, F, G, H, I, J, K, L)까지 항의 수마다
impl<A: Clone, B: Clone, ..> Clone for (A, B, ..);
impl<A: Copy, B: Copy, ..> Copy for (A, B, ..);
impl<A: Default, B: Default, ..> Default for (A, B, ..);
impl<A: Debug, B: Debug, ..> Debug for (A, B, ..);
impl<A: PartialEq, B: PartialEq, ..> PartialEq for (A, B, ..);
impl<A: Eq, B: Eq, ..> Eq for (A, B, ..);
impl<A: Hash, B: Hash, ..> Hash for (A, B, ..);
impl<A: PartialEq + PartialOrd, B: PartialEq + PartialOrd, ..> PartialOrd for (A, B, ..);
impl<A: Ord, B: Ord, ..> Ord for (A, B, ..);
```

튜플은 모든 원소 타입이 어떤 트레잇을 가질 때 그 트레잇을 가집니다. 그 트레잇이 없는 원소가 하나라도 있는 튜플은 가지지 않습니다. 원소가 12개를 넘는 튜플에는 이 트레잇이 하나도 없고, 어떤 튜플에도 `Display`는 없습니다. 튜플은 `{:?}`로 포맷하거나 부분을 따로 씁니다.

## 2.29.1. 원소별 트레잇

- **`Clone`은** 원소를 하나씩 복제합니다. **`Copy`는** 모든 원소가 `Copy`일 때 성립합니다.
- **`Default`는** 원소들의 기본값으로 이루어진 튜플입니다. `(i32, str, bool)`의 기본값은 `(0, "", false)`입니다.
- **`PartialEq`는** 첫 원소부터 원소끼리 비교하고, 처음으로 다른 쌍에서 멈춥니다. `Eq`는 원소에서 따라옵니다.
- **`Hash`는** 원소를 차례로 해셔에 넣으므로, 같은 튜플은 같은 해시를 가집니다.

```nabi
let d: (i32, str, bool) = Default::default();   //→ (0, "", false)
let same = (1, "a") == (1, "a");                  //→ true
```

## 2.29.2. 순서

`PartialOrd`와 `Ord`는 사전식입니다. 처음으로 다른 원소가 결과를 정하고, 뒤 원소는 앞 원소가 모두 같을 때만 비교합니다. `<`, `<=`, `>`, `>=`를 튜플에 바로 쓸 수 있고, 튜플의 `List`는 첫 원소, 그다음 둘째 원소, 이런 식으로 정렬됩니다.

```nabi
(1, "b") < (1, "c");            //→ true: 첫 원소가 같고 "b" < "c"
(1, 9) < (2, 0);                //→ true: 1 < 2가 결정함
(1, 2).cmp((1, 3));             //→ Ordering::Less
```

`PartialOrd`는 각 원소의 `PartialEq`도 필요합니다. 결정하는 쌍을 찾으려고 `!=`를 검사하기 때문입니다. 부동소수에서는 `NaN` 원소가 있으면 그 자리에서 `<`와 `>`가 거짓이 됩니다. 부동소수 자체와 같습니다.

## 2.29.3. `Debug`

`{:?}`는 원소를 괄호 안에 `, `로 구분해 씁니다. 원소가 하나인 튜플은 소스에 적는 모양대로 끝의 쉼표를 남깁니다. `{:#?}`는 원소를 한 줄에 하나씩 들여 쓰고, 각각 뒤에 `,`를 붙입니다.

```nabi
println(f"{(1, "a", true):?}");    // (1, "a", true)
println(f"{(1,):?}");              // (1,)
println(f"{(1, 2):#?}");
```

```text
(
    1,
    2,
)
```
