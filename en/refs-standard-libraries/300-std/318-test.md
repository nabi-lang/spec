# 3.18. `test::` - values for tests that take parameters

A `#[test]` function with parameters ([refs-lang 6.2.5](../../refs-lang/006-meta-system/602-built-in-attributes.md#625-test-test-function-marker)) is run on many inputs, each argument made for its type. `std::test` has the trait that makes them.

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

- `any()` is any value of the type its place asks for. `range(r)` is a value of `r`, a range of any integer type; its ends come more often than the others. It panics when `r` is empty.
- `Gen` is a `random::Rng` too ([3.9](309-random.md)), for `bool`, `choice`, `shuffle` and the rest.

## 3.18.1. Types with values

These implement `Generate`: the integers `i8` to `i64`, `u8` to `u64`, `isize` and `usize`, `f32`, `f64`, `bool`, `char`, `str`, `List`, `Set`, `Dict`, arrays, tuples of 2 to 4, `T | none` and `GcPtr`, each when its parts do.

Numbers are often small and often at the ends of their range, floats include the infinities and NaN, lists and strings are short and long, and strings hold characters that break careless code. Longer lists come later in a run.

## 3.18.2. Your own types

`#[derive(Generate)]` fills each field with any value of its type and takes any variant of an enum. Write the `impl` when not every value is a good one:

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

A parameter whose type has no `Generate` is an error at the parameter that shows the line to write.

## 3.18.3. The smaller input

When an input fails, `nabi test` lowers what `generate` drew from `g` and runs the test again, each time in its own process, as long as it fails the same way. An `impl` therefore needs nothing more for it: the lower a draw, the simpler the value should be. An input a test is not about is skipped with `return`.
