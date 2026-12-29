# 3.18. `test::`：带参数的测试所用的值

带参数的 `#[test]` 函数（[refs-lang 6.2.5](../../refs-lang/006-meta-system/602-built-in-attributes.md#625-test-测试函数标记)）会用许多输入运行，每个实参都按其类型生成。`std::test` 提供生成这些值的 trait。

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

- `any()` 是其所在位置要求的类型的任意值。`range(r)` 是 `r` 中的一个值，`r` 是任意整数类型的范围；两端的值比其他值出现得更频繁。`r` 为空时会 panic。
- `Gen` 也是 `random::Rng`（[3.9](309-random.md)），可以使用 `bool`、`choice`、`shuffle` 等。

## 3.18.1. 可以生成值的类型

以下类型实现了 `Generate`：整数 `i8` 到 `i64`、`u8` 到 `u64`、`isize` 和 `usize`，`f32`、`f64`、`bool`、`char`、`str`、`List`、`Set`、`Dict`、数组、2 到 4 个元素的元组、`T | none` 和 `GcPtr`；包含其他类型的，其组成部分也须实现。

数字常常很小，也常常位于范围的两端；浮点数包括无穷大和 NaN；列表和字符串有短有长，字符串含有会使粗心的代码出错的字符。较长的列表在一次运行的后段出现。

## 3.18.2. 自己的类型

`#[derive(Generate)]` 为每个字段填入其类型的任意值，对枚举取任意变体。如果并非每个值都合适，就自己写 `impl`：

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

如果参数的类型没有 `Generate`，则在该参数处报错，并给出应写的那一行。

## 3.18.3. 更小的输入

输入失败时，`nabi test` 会降低 `generate` 从 `g` 抽取的值并再次运行测试，每次都在单独的进程中，只要它仍以同样方式失败就继续。因此 `impl` 不需要为此多写什么：抽取的值越低，得到的值就应越简单。与测试无关的输入用 `return` 跳过。
