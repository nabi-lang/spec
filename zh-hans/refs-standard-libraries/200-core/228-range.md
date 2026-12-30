# 2.28. `range::`：区间类型

`core::range` 存放 [refs-lang 3.7](../../refs-lang/003-expressions/307-range-expressions.md) 的区间表达式所构造的六种类型，以及使区间成为迭代器的 trait `Step`。`Range` 和 `RangeInclusive` 在 prelude 中；其他类型和 `Step` 通过 `range::` 或 `use` 指名。

```nabi
// core::range
pub struct Range<T> { pub start: T; pub end: T; }                // a..b
pub struct RangeInclusive<T> { pub start: T; pub end: T; /* private */ }   // a..=b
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

每种形式由 `core::range` 的一个 `#[literal]` 处理函数构造，每种形式一个（[refs-lang 6.5](../../refs-lang/006-meta-system/605-literal-magic.md)）；`Range` 也是 `range_type` lang item。边界是公开字段，所以 `r.start` 和 `r.end` 可以读取它们，结构体字面量也能像表达式一样构造区间：`Range { start: 0, end: 5 }` 就是 `0..5`。`RangeInclusive` 还有一个带默认值的私有字段（见下文），所以它的字面量同样只写 `start` 和 `end`。

`Step` 为何是单独的 trait 在 [2.7.3](207-iter.md) 中说明，每种区间表达式如何脱糖在 [2.7.4](207-iter.md) 中说明；本页列出每种类型提供的内容。

## 2.28.1. trait 实现

| trait                 | `Range`         | `RangeInclusive` | `RangeFrom`     | `RangeTo`       | `RangeToInclusive` | `RangeFull` |
| --------------------- | --------------- | ---------------- | --------------- | --------------- | ------------------ | ----------- |
| `Clone`               | `T: Clone`      | `T: Clone`       | `T: Clone`      | `T: Clone`      | `T: Clone`         | 有          |
| `Copy`                | `T: Copy`       | 无               | 无              | 无              | 无                 | 有          |
| `PartialEq` / `Eq`    | 来自 `T`        | 来自 `T`         | 来自 `T`        | 来自 `T`        | 来自 `T`           | 有          |
| `Hash`                | `T: Hash`       | `T: Hash`        | `T: Hash`       | `T: Hash`       | `T: Hash`          | 有          |
| `Debug`               | `T: Debug`      | `T: Debug`       | `T: Debug`      | `T: Debug`      | `T: Debug`         | 有          |
| `Iterator`            | `T: Step`       | `T: Step`        | `T: Step`       | 无              | 无                 | 无          |
| `DoubleEndedIterator` | `T: Step`       | `T: Step`        | 无              | 无              | 无                 | 无          |
| `ExactSizeIterator`   | `T: Step`       | `T: Step`        | 无              | 无              | 无                 | 无          |
| `Contains<T>`（`in`） | `T: PartialOrd` | `T: PartialOrd`  | `T: PartialOrd` | `T: PartialOrd` | `T: PartialOrd`    | 任何 `T`    |

`RangeInclusive` 的相等比较和哈希包括其私有字段，所以已迭代到末尾的区间与边界相同的新区间不相等。

`Debug` 按源代码中的写法写出区间：`0..5`、`1..=3`、`3..`、`..3`、`..=3`、`..`。最后一项已被取出的 `RangeInclusive` 会加上 ` (exhausted)`：`2..=2 (exhausted)`。没有 `Display`。

`x in r` 就是 `Contains::contains(r, x)`（[2.3](203-ops.md)），只需要 `PartialOrd`，所以浮点数区间虽然不能迭代，却可以判断成员关系：

| 区间    | `x in r` 为真的条件 |
| ------- | ------------------- |
| `a..b`  | `a <= x && x < b`   |
| `a..=b` | `a <= x && x <= b`  |
| `a..`   | `a <= x`            |
| `..b`   | `x < b`             |
| `..=b`  | `x <= b`            |
| `..`    | 总是                |

有序集合接受这六种中的任何一种作为键区间（[2.9.5c](209-collections.md)），`std::random` 从 `Range` 和 `RangeInclusive` 中采样（[3.9](../300-std/309-random.md)）。

## 2.28.2. 迭代

当 `T: Step` 时，`Range`、`RangeInclusive` 和 `RangeFrom` 是迭代器；其他三种没有起点，不能迭代。作为迭代器的区间本身就是迭代器：`next` 和 `nth` 推进 `start`，`next_back` 降低 `end`，所以在变量上调用它们会把它用完。区间是值，所以 `for i in r` 和适配器（`r.collect()`、`r.rev()`）步进的是它们自己的副本，`r` 保持原样。

- **`Range`** 产生 `start`，然后依次产生下一个值，只要它小于 `end`。当 `start >= end` 时它为空。`next_back` 从 `end - 1` 开始向下产生。
- **`RangeInclusive`** 产生从 `start` 到 `end` 的值，包括 `end`，`end` 是类型的最大值时也一样：`250u8..=255u8` 产生六个值。一个私有标志记录最后一项已被取出（无论从哪一端）；此后区间为空。当 `start > end` 时它一开始就为空。
- **`RangeFrom`** 没有终点。当下一个值将超过类型的最大值时它停止，而不产生该最大值：`(254u8..)` 只产生 `254`。它既不是双端的，长度也不已知。

```nabi
let v: List<i32> = (0..10).rev().collect();   //→ [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
let w: List<u8> = (254u8..).collect();        //→ [254]
let c: List<char> = ('a'..='e').collect();    //→ ['a', 'b', 'c', 'd', 'e']
```

`nth(n)` 是一次 `forward_checked(n)` 调用，所以 `nth` 和 `step_by` 在这三种区间上都是 O(1)。当 `RangeFrom::nth` 超过最大值时，它用二分查找（O(log n)）找到最后一个值并返回 `none`，与逐步前进的结果相同。`len()` 和 `count()` 就是 `steps_between(start, end)`，对 `RangeInclusive` 再加一，以 O(1) 计算。放不进 `usize` 的长度会以 `range length overflows usize` 触发 panic（在 64 位目标上的 `(i64::MIN..=i64::MAX).len()`）；`exact_len()` 则对其返回 `none`。

## 2.28.3. `Step`

`Step` 把一个值移动若干步。为某个类型实现它，就能让上面三种区间在该类型上迭代。

- `forward_checked(self, count)` 是 `self` 向前移动 `count` 步的结果，超过类型的最后一个值时为 `none`。
- `backward_checked(self, count)` 是 `self` 向后移动 `count` 步的结果，超过类型的第一个值时为 `none`。
- `steps_between(start, end)` 是从 `start` 到 `end` 的步数，`end` 在 `start` 之前或步数放不进 `usize` 时为 `none`。

标准库为每个定宽整数类型（`i8` 到 `i64`、`isize`、`u8` 到 `u64`、`usize`）以及 `char` 实现 `Step`。它不为 `bool`、浮点数、`Int` 或 `Float` 实现，所以 `for x in 0.0..1.0` 是错误（E0068），而 `x in 0.0..1.0` 不是。

- **整数。** 一步就是 `+ 1`。大于类型最大值的 `count` 给出 `none`，即使结果本可以放得下，例如负的有符号值向上移动时：`(-100i8).forward_checked(200)` 是 `none`。`steps_between` 跨越零计数而不会溢出：`i8::steps_between(-128, 127)` 是 `255`。
- **`char`。** 一步移到下一个 Unicode 标量值。代理项 `0xD800..=0xDFFF` 不是标量值，在两个方向上以及计数时都被跳过：`'\u{D7FF}'..='\u{E000}'` 产生两个字符。超过 `'\u{10FFFF}'` 为 `none`。

```nabi
use core::range::Step;

'a'.forward_checked(2);                 //→ 'c'
255u8.forward_checked(1);               //→ none
i32::steps_between(3, 7);               //→ 4
i32::steps_between(7, 3);               //→ none
```

用户类型通过 `use core::range::Step;` 实现 `Step`（[2.7.3](207-iter.md)）。
