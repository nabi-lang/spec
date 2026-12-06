# 2.29. `tuple::`：元組的 trait 實作

`core::tuple` 賦予元組其 trait。元組型別本身 `(A, B, ..)` 是語言的一部分（[2.9.6](209-collections.md)）；這個模組不宣告自己的項目，只為 1 到 12 個元素的每種元組提供實作。

```nabi
// core::tuple, for each arity from (A,) to (A, B, C, D, E, F, G, H, I, J, K, L)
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

當每個元素型別都具有某個 trait 時，元組才具有它；只要有一個元素缺少它，元組就沒有。超過 12 個元素的元組不具有這些 trait 中的任何一個，任何元組都沒有 `Display`：請以 `{:?}` 格式化，或分別寫出各部分。

## 2.29.1. 逐成分的 trait

- **`Clone`** 複製每個元素；當每個元素都是 `Copy` 時，**`Copy`** 成立。
- **`Default`** 是由各元素預設值組成的元組：`(i32, str, bool)` 的預設值是 `(0, "", false)`。
- **`PartialEq`** 從第一個元素開始逐一比較，並在第一對不同的元素處停止；`Eq` 由元素而來。
- **`Hash`** 依序把元素送入雜湊器，因此相等的元組有相同的雜湊。

```nabi
let d: (i32, str, bool) = Default::default();   //→ (0, "", false)
let same = (1, "a") == (1, "a");                  //→ true
```

## 2.29.2. 排序

`PartialOrd` 與 `Ord` 採字典序：由第一對不同的元素決定，只有在前面的元素全部相等時才比較後面的元素。`<`、`<=`、`>` 與 `>=` 可以直接用於元組，元組的 `List` 先依第一個元素排序，再依第二個，依此類推。

```nabi
(1, "b") < (1, "c");            //→ true: the first elements are equal, "b" < "c"
(1, 9) < (2, 0);                //→ true: 1 < 2 decides
(1, 2).cmp((1, 3));             //→ Ordering::Less
```

`PartialOrd` 也需要每個元素的 `PartialEq`，因為它以 `!=` 測試來找出決定性的那一對。對於浮點數，`NaN` 元素會使 `<` 與 `>` 在該位置為假，與浮點數本身相同。

## 2.29.3. `Debug`

`{:?}` 把元素寫在括號內，以 `, ` 分隔。單一元素的元組保留其結尾逗號，與原始碼中的寫法相同。`{:#?}` 每行寫一個元素並加上縮排，每個元素後面接著 `,`。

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
