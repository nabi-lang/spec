# 2.26. `hint::` - optimizer hints

`core::hint` holds the hints the optimizer honors. It has one item now, `black_box`. The module is in the prelude, so `hint::black_box` needs no `use`.

```nabi
// core::hint
pub fn black_box<T>(x: T) -> T;
```

## 2.26.1. `black_box`

`black_box(x)` returns `x` unchanged, but the optimizer cannot see through it. The value is stored in a slot of its own and read back with a volatile load ([1.5](../100-bare/105-volatile.md)), so the compiler must assume that the result could be any value of type `T` and that `x` was used:

- the computation that produced `x` is not removed, even if nothing else uses it;
- a computation that takes the result is not folded to a constant, even if `x` was one.

```nabi
let x = hint::black_box(41) + 1;   //→ 42, computed at run time, not folded to 42
```

A benchmark wraps the inputs of the timed region, so the work is not hoisted out of the loop or computed at compile time, and its result, so the work is not removed as dead ([2.25](225-bench.md)). `Bench::iter` already passes the closure's result through `black_box`, so wrapping the inputs is usually enough:

```nabi
#[bench]
fn parse_1kb(b: bench::Bench) {
    let input = sample(1024);
    b.iter(|| parse(hint::black_box(input)));
}
```

`black_box` is a hint about optimization only. It has no effect on what the program computes, it is not a memory fence or a synchronization point ([2.16](216-sync.md)), and it does not make a computation take constant time: compare secrets with `crypto::constant_time_eq` ([2.21](221-crypto.md)). For a reference type such as a `List`, the handle passes through the volatile slot, not the elements; the optimizer still cannot know which list the result is, so it cannot assume anything about its contents. The cost is one store and one load per call.

## 2.26.2. Comparison with other languages

| Language | Item                                              |
| -------- | ------------------------------------------------- |
| Rust     | `std::hint::black_box`                            |
| Go       | none; a result stored to a package-level variable |
| Zig      | `std.mem.doNotOptimizeAway`                       |
| C++      | `benchmark::DoNotOptimize` (Google Benchmark)     |
| Nabi     | `hint::black_box`                                 |
