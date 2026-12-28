# 3.18. `test::`：帶參數之測試所用的值

帶參數的 `#[test]` 函式（[refs-lang 6.2.5](../../refs-lang/006-meta-system/602-built-in-attributes.md#625-test-測試函式標記)）會以許多輸入執行，每個引數都依其型別產生。`std::test` 提供產生這些值的 trait。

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

- `any()` 是其所在位置要求之型別的任意值。`range(r)` 是 `r` 中的一個值，`r` 是任意整數型別的範圍；兩端的值比其他值更常出現。`r` 為空時會 panic。
- `Gen` 也是 `random::Rng`（[3.9](309-random.md)），可以使用 `bool`、`choice`、`shuffle` 等。

## 3.18.1. 可以產生值的型別

以下型別實作了 `Generate`：整數 `i8` 到 `i64`、`u8` 到 `u64`、`isize` 與 `usize`，`f32`、`f64`、`bool`、`char`、`str`、`List`、`Set`、`Dict`、陣列、2 到 4 個元素的元組、`T | none` 與 `GcPtr`；包含其他型別者，其組成部分也須實作。

數字常常很小，也常常位於範圍的兩端；浮點數包括無限大與 NaN；串列與字串有短有長，字串含有會讓粗心的程式碼出錯的字元。較長的串列在一次執行的後段出現。

## 3.18.2. 自己的型別

`#[derive(Generate)]` 為每個欄位填入其型別的任意值，對列舉取任意變體。若並非每個值都合適，就自己寫 `impl`：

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

若參數的型別沒有 `Generate`，則在該參數處報錯，並顯示應寫的那一行。

## 3.18.3. 更小的輸入

輸入失敗時，`nabi test` 會降低 `generate` 從 `g` 抽取的值並再次執行測試，每次都在單獨的行程中，只要它仍以同樣方式失敗就繼續。因此 `impl` 不需要為此多寫什麼：抽取的值越低，得到的值就應越簡單。與測試無關的輸入以 `return` 跳過。
