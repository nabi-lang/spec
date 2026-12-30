# 2.28. `range::`：範圍型別

`core::range` 容納 [refs-lang 3.7](../../refs-lang/003-expressions/307-range-expressions.md) 的範圍運算式所建立的六個型別，以及讓範圍成為迭代器的 trait `Step`。`Range` 與 `RangeInclusive` 位於 prelude 中；其他型別與 `Step` 透過 `range::` 或 `use` 指名。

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

每種形式都由 `core::range` 的一個 `#[literal]` 處理器建立，每種形式一個（[refs-lang 6.5](../../refs-lang/006-meta-system/605-literal-magic.md)）；`Range` 也是 `range_type` lang 槽位。邊界是公開欄位，因此 `r.start` 與 `r.end` 讀取它們，而結構字面值與運算式一樣建立範圍：`Range { start: 0, end: 5 }` 就是 `0..5`。`RangeInclusive` 另有一個帶預設值的私有欄位（見下文），因此它的字面值同樣只指名 `start` 與 `end`。

為什麼 `Step` 是獨立的 trait，說明於 [2.7.3](207-iter.md)，各範圍運算式如何去語法糖則說明於 [2.7.4](207-iter.md)；本頁列出每個型別提供的內容。

## 2.28.1. trait 實作

| trait                 | `Range`         | `RangeInclusive` | `RangeFrom`     | `RangeTo`       | `RangeToInclusive` | `RangeFull` |
| --------------------- | --------------- | ---------------- | --------------- | --------------- | ------------------ | ----------- |
| `Clone`               | `T: Clone`      | `T: Clone`       | `T: Clone`      | `T: Clone`      | `T: Clone`         | 是          |
| `Copy`                | `T: Copy`       | 否               | 否              | 否              | 否                 | 是          |
| `PartialEq` / `Eq`    | 依 `T`          | 依 `T`           | 依 `T`          | 依 `T`          | 依 `T`             | 是          |
| `Hash`                | `T: Hash`       | `T: Hash`        | `T: Hash`       | `T: Hash`       | `T: Hash`          | 是          |
| `Debug`               | `T: Debug`      | `T: Debug`       | `T: Debug`      | `T: Debug`      | `T: Debug`         | 是          |
| `Iterator`            | `T: Step`       | `T: Step`        | `T: Step`       | 否              | 否                 | 否          |
| `DoubleEndedIterator` | `T: Step`       | `T: Step`        | 否              | 否              | 否                 | 否          |
| `ExactSizeIterator`   | `T: Step`       | `T: Step`        | 否              | 否              | 否                 | 否          |
| `Contains<T>`（`in`） | `T: PartialOrd` | `T: PartialOrd`  | `T: PartialOrd` | `T: PartialOrd` | `T: PartialOrd`    | 任何 `T`    |

`RangeInclusive` 的相等性與雜湊包含其私有欄位，因此已迭代到結尾的範圍，與邊界相同的新範圍並不相等。

`Debug` 以原始碼中的寫法寫出範圍：`0..5`、`1..=3`、`3..`、`..3`、`..=3`、`..`。最後一個項目已被取出的 `RangeInclusive` 會加上 ` (exhausted)`：`2..=2 (exhausted)`。沒有 `Display`。

`x in r` 就是 `Contains::contains(r, x)`（[2.3](203-ops.md)），只需要 `PartialOrd`，因此浮點數範圍即使不能迭代，也能測試成員資格：

| 範圍    | `x in r` 為真的條件 |
| ------- | ------------------- |
| `a..b`  | `a <= x && x < b`   |
| `a..=b` | `a <= x && x <= b`  |
| `a..`   | `a <= x`            |
| `..b`   | `x < b`             |
| `..=b`  | `x <= b`            |
| `..`    | 一律為真            |

有序集合型別接受六者中的任何一個作為鍵範圍（[2.9.5c](209-collections.md)），`std::random` 從 `Range` 與 `RangeInclusive` 取樣（[3.9](../300-std/309-random.md)）。

## 2.28.2. 迭代

當 `T: Step` 時，`Range`、`RangeInclusive` 與 `RangeFrom` 是迭代器；其他三個沒有起點，不能迭代。作為迭代器的範圍本身就是迭代器：`next` 與 `nth` 推進 `start`，`next_back` 降低 `end`，因此對變數呼叫它們會把它用盡。範圍是值，因此 `for i in r` 與各配接器（`r.collect()`、`r.rev()`）步進的是自己的複本，`r` 保持原樣。

- **`Range`** 先產出 `start`，接著產出每個下一個值，只要它小於 `end`。當 `start >= end` 時它是空的。`next_back` 從 `end - 1` 往下產出。
- **`RangeInclusive`** 產出 `start` 到 `end`，包含 `end`，即使 `end` 是該型別的最大值也一樣：`250u8..=255u8` 產出六個值。一個私有旗標記錄最後一個項目已被取出，無論從哪一端；之後範圍就是空的。當 `start > end` 時，它從一開始就是空的。
- **`RangeFrom`** 沒有終點。當下一個值會超過該型別的最大值時它就停止，不產出最大值：`(254u8..)` 只產出 `254`。它既不是雙端的，長度也不是已知的。

```nabi
let v: List<i32> = (0..10).rev().collect();   //→ [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
let w: List<u8> = (254u8..).collect();        //→ [254]
let c: List<char> = ('a'..='e').collect();    //→ ['a', 'b', 'c', 'd', 'e']
```

`nth(n)` 是一次 `forward_checked(n)` 呼叫，因此 `nth` 與 `step_by` 在三者上都是 O(1)。當 `RangeFrom::nth` 超過最大值時，它以二分搜尋（O(log n)）找出最後一個值並回傳 `none`，與逐步前進的結果相同。`len()` 與 `count()` 是 `steps_between(start, end)`，`RangeInclusive` 再加一，為 O(1)。放不進 `usize` 的長度會以 `range length overflows usize` panic（在 64 位元目標上的 `(i64::MIN..=i64::MAX).len()`）；`exact_len()` 則改為對它回傳 `none`。

## 2.28.3. `Step`

`Step` 把一個值移動若干步。為某個型別實作它，會讓上述三種範圍能對該型別迭代。

- `forward_checked(self, count)` 是把 `self` 向前移動 `count` 步的結果，若超過該型別的最後一個值則為 `none`。
- `backward_checked(self, count)` 是把 `self` 向後移動 `count` 步的結果，若超過該型別的第一個值則為 `none`。
- `steps_between(start, end)` 是從 `start` 到 `end` 的步數，若 `end` 在 `start` 之前，或步數放不進 `usize`，則為 `none`。

函式庫為每個固定寬度整數型別（`i8` 到 `i64`、`isize`、`u8` 到 `u64`、`usize`）以及 `char` 實作了 `Step`。它沒有為 `bool`、浮點數、`Int` 或 `Float` 實作，因此 `for x in 0.0..1.0` 是錯誤（E0068），而 `x in 0.0..1.0` 不是。

- **整數。** 一步是 `+ 1`。大於該型別最大值的 `count` 會得到 `none`，即使結果放得下也一樣，例如小於零的有號值向上移動時：`(-100i8).forward_checked(200)` 是 `none`。`steps_between` 跨越零計數而不會溢位：`i8::steps_between(-128, 127)` 是 `255`。
- **`char`。** 一步移到下一個 Unicode 純量值。代理項 `0xD800..=0xDFFF` 不是純量值，在兩個方向與計數中都會被跳過：`'\u{D7FF}'..='\u{E000}'` 產出兩個字元。超過 `'\u{10FFFF}'` 則為 `none`。

```nabi
use core::range::Step;

'a'.forward_checked(2);                 //→ 'c'
255u8.forward_checked(1);               //→ none
i32::steps_between(3, 7);               //→ 4
i32::steps_between(7, 3);               //→ none
```

使用者型別以 `use core::range::Step;` 實作 `Step`（[2.7.3](207-iter.md)）。
