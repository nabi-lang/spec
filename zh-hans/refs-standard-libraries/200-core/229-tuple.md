# 2.29. `tuple::`：元组的 trait 实现

`core::tuple` 为元组提供 trait。元组类型 `(A, B, ..)` 本身属于语言（[2.9.6](209-collections.md)）；本模块不声明自己的项，只为 1 到 12 个元素的每种元组提供实现。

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

当每个元素类型都具有某个 trait 时，元组才具有它；只要有一个元素缺少它，元组就没有它。超过 12 个元素的元组没有这些 trait，任何元组都没有 `Display`：用 `{:?}` 格式化元组，或者分别写出各部分。

## 2.29.1. 逐分量的 trait

- **`Clone`** 克隆每个元素；每个元素都是 `Copy` 时，**`Copy`** 成立。
- **`Default`** 是由各元素默认值组成的元组：`(i32, str, bool)` 的默认值是 `(0, "", false)`。
- **`PartialEq`** 从第一个元素开始逐个比较，在第一对不同的元素处停止；`Eq` 由元素决定。
- **`Hash`** 按顺序把元素送入哈希器，所以相等的元组哈希值相等。

```nabi
let d: (i32, str, bool) = Default::default();   //→ (0, "", false)
let same = (1, "a") == (1, "a");                  //→ true
```

## 2.29.2. 排序

`PartialOrd` 和 `Ord` 按字典序：第一对不同的元素决定结果，只有在前面的元素全部相等时才比较后面的元素。`<`、`<=`、`>` 和 `>=` 可以直接用于元组，元组的 `List` 先按第一个元素排序，再按第二个，依此类推。

```nabi
(1, "b") < (1, "c");            //→ true: the first elements are equal, "b" < "c"
(1, 9) < (2, 0);                //→ true: 1 < 2 decides
(1, 2).cmp((1, 3));             //→ Ordering::Less
```

`PartialOrd` 还需要每个元素的 `PartialEq`，因为它用 `!=` 找出决定结果的那一对。对于浮点数，`NaN` 元素会使该位置上的 `<` 和 `>` 为假，与浮点数本身相同。

## 2.29.3. `Debug`

`{:?}` 把元素写在圆括号中，以 `, ` 分隔。单元素元组保留其末尾的逗号，与源代码中的写法一致。`{:#?}` 每行写一个元素，带缩进，每个元素后跟 `,`。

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
