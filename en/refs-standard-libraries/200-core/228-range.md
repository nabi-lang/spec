# 2.28. `range::` - range types

`core::range` holds the six types that the range expressions of [refs-lang 3.7](../../refs-lang/003-expressions/307-range-expressions.md) build, and `Step`, the trait that makes a range an iterator. `Range` and `RangeInclusive` are in the prelude; the other types and `Step` are named through `range::` or a `use`.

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

Each form is built by a `#[literal]` handler of `core::range`, one per form ([refs-lang 6.5](../../refs-lang/006-meta-system/605-literal-magic.md)); `Range` is also the `range_type` lang item. The bounds are public fields, so `r.start` and `r.end` read them and a struct literal builds a range as the expression does: `Range { start: 0, end: 5 }` is `0..5`. `RangeInclusive` also has a private field with a default (below), so its literal names only `start` and `end` too.

Why `Step` is a trait of its own is explained in [2.7.3](207-iter.md), and how each range expression desugars in [2.7.4](207-iter.md); this page lists what each type provides.

## 2.28.1. Trait implementations

| Trait                 | `Range`         | `RangeInclusive` | `RangeFrom`     | `RangeTo`       | `RangeToInclusive` | `RangeFull` |
| --------------------- | --------------- | ---------------- | --------------- | --------------- | ------------------ | ----------- |
| `Clone`               | `T: Clone`      | `T: Clone`       | `T: Clone`      | `T: Clone`      | `T: Clone`         | yes         |
| `Copy`                | `T: Copy`       | no               | no              | no              | no                 | yes         |
| `PartialEq` / `Eq`    | from `T`        | from `T`         | from `T`        | from `T`        | from `T`           | yes         |
| `Hash`                | `T: Hash`       | `T: Hash`        | `T: Hash`       | `T: Hash`       | `T: Hash`          | yes         |
| `Debug`               | `T: Debug`      | `T: Debug`       | `T: Debug`      | `T: Debug`      | `T: Debug`         | yes         |
| `Iterator`            | `T: Step`       | `T: Step`        | `T: Step`       | no              | no                 | no          |
| `DoubleEndedIterator` | `T: Step`       | `T: Step`        | no              | no              | no                 | no          |
| `ExactSizeIterator`   | `T: Step`       | `T: Step`        | no              | no              | no                 | no          |
| `Contains<T>` (`in`)  | `T: PartialOrd` | `T: PartialOrd`  | `T: PartialOrd` | `T: PartialOrd` | `T: PartialOrd`    | any `T`     |

Equality and hashing of `RangeInclusive` include its private field, so a range that has been iterated to the end is not equal to a fresh one with the same bounds.

`Debug` writes a range as it is written in source: `0..5`, `1..=3`, `3..`, `..3`, `..=3`, `..`. A `RangeInclusive` whose last item has been taken adds ` (exhausted)`: `2..=2 (exhausted)`. There is no `Display`.

`x in r` is `Contains::contains(r, x)` ([2.3](203-ops.md)), and needs only `PartialOrd`, so float ranges test membership even though they do not iterate:

| Range   | `x in r` is true when |
| ------- | --------------------- |
| `a..b`  | `a <= x && x < b`     |
| `a..=b` | `a <= x && x <= b`    |
| `a..`   | `a <= x`              |
| `..b`   | `x < b`               |
| `..=b`  | `x <= b`              |
| `..`    | always                |

The sorted collections take any of the six as a key range ([2.9.5c](209-collections.md)), and `std::random` samples from `Range` and `RangeInclusive` ([3.9](../300-std/309-random.md)).

## 2.28.2. Iteration

`Range`, `RangeInclusive` and `RangeFrom` are iterators when `T: Step`; the other three have no start and do not iterate. An iterator range is itself the iterator: `next` and `nth` advance `start` and `next_back` lowers `end`, so calling them on a variable uses it up. A range is a value, so `for i in r` and the adapters (`r.collect()`, `r.rev()`) step their own copy and leave `r` as it was.

- **`Range`** yields `start`, then each next value, while it is below `end`. It is empty when `start >= end`. `next_back` yields from `end - 1` down.
- **`RangeInclusive`** yields `start` through `end`, `end` included, also when `end` is the type's maximum: `250u8..=255u8` yields six values. A private flag records that the last item was taken, from either end; after that the range is empty. It is empty from the start when `start > end`.
- **`RangeFrom`** has no end. It stops when the next value would pass the type's maximum, without yielding the maximum: `(254u8..)` yields only `254`. It is neither double-ended nor of known length.

```nabi
let v: List<i32> = (0..10).rev().collect();   //→ [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
let w: List<u8> = (254u8..).collect();        //→ [254]
let c: List<char> = ('a'..='e').collect();    //→ ['a', 'b', 'c', 'd', 'e']
```

`nth(n)` is one `forward_checked(n)` call, so `nth` and `step_by` are O(1) on all three. When `RangeFrom::nth` passes the maximum it finds the last value with a binary search (O(log n)) and returns `none`, as stepping would. `len()` and `count()` are `steps_between(start, end)`, plus one for `RangeInclusive`, in O(1). A length that does not fit in `usize` panics with `range length overflows usize` (`(i64::MIN..=i64::MAX).len()` on a 64-bit target); `exact_len()` returns `none` for it instead.

## 2.28.3. `Step`

`Step` moves a value a number of steps. Implementing it for a type makes the three ranges above iterate over that type.

- `forward_checked(self, count)` is `self` moved `count` steps forward, or `none` when that passes the type's last value.
- `backward_checked(self, count)` is `self` moved `count` steps back, or `none` when that passes the type's first value.
- `steps_between(start, end)` is the number of steps from `start` to `end`, or `none` when `end` is before `start` or the number does not fit in `usize`.

The library implements `Step` for every fixed-width integer type (`i8` to `i64`, `isize`, `u8` to `u64`, `usize`) and for `char`. It does not for `bool`, the floats, `Int` or `Float`, so `for x in 0.0..1.0` is an error (E0068) while `x in 0.0..1.0` is not.

- **Integers.** A step is `+ 1`. A `count` larger than the type's maximum gives `none`, even where the result would fit, as when a signed value below zero moves up: `(-100i8).forward_checked(200)` is `none`. `steps_between` counts across zero without overflow: `i8::steps_between(-128, 127)` is `255`.
- **`char`.** A step moves to the next Unicode scalar value. The surrogates `0xD800..=0xDFFF` are not scalar values and are skipped in both directions and in the count: `'\u{D7FF}'..='\u{E000}'` yields two characters. Past `'\u{10FFFF}'` is `none`.

```nabi
use core::range::Step;

'a'.forward_checked(2);                 //→ 'c'
255u8.forward_checked(1);               //→ none
i32::steps_between(3, 7);               //→ 4
i32::steps_between(7, 3);               //→ none
```

A user type implements `Step` with `use core::range::Step;` ([2.7.3](207-iter.md)).
