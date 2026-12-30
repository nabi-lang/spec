# 2.26. `hint::`：优化器提示

`core::hint` 存放优化器遵守的提示。它目前只有一项，即 `black_box`。该模块在 prelude 中，所以 `hint::black_box` 无须 `use`。

```nabi
// core::hint
pub fn black_box<T>(x: T) -> T;
```

## 2.26.1. `black_box`

`black_box(x)` 原样返回 `x`，但优化器无法看穿它。值被存入一个专属的槽，再用 volatile 读取读回（[1.5](../100-bare/105-volatile.md)），所以编译器必须假定结果可能是类型 `T` 的任何值，并且 `x` 已被使用：

- 产生 `x` 的计算不会被删除，即使没有其他地方使用它；
- 使用结果的计算不会被折叠为常量，即使 `x` 是常量。

```nabi
let x = hint::black_box(41) + 1;   //→ 42, computed at run time, not folded to 42
```

基准测试用它包住计时区域的输入，使工作不会被提升到循环之外或在编译时计算，也包住其结果，使工作不会作为死代码被删除（[2.25](225-bench.md)）。`Bench::iter` 已经让闭包的结果经过 `black_box`，所以通常包住输入就足够了：

```nabi
#[bench]
fn parse_1kb(b: bench::Bench) {
    let input = sample(1024);
    b.iter(|| parse(hint::black_box(input)));
}
```

`black_box` 只是关于优化的提示。它不影响程序计算的结果，它不是内存屏障，也不是同步点（[2.16](216-sync.md)），它也不能使计算耗时恒定：比较机密数据请用 `crypto::constant_time_eq`（[2.21](221-crypto.md)）。对于 `List` 这样的引用类型，经过 volatile 槽的是句柄，而不是元素；优化器仍然无法知道结果是哪个列表，所以不能对其内容做任何假定。代价是每次调用一次存储和一次读取。

## 2.26.2. 与其他语言的比较

| 语言 | 项                                             |
| ---- | ---------------------------------------------- |
| Rust | `std::hint::black_box`                         |
| Go   | 无；把结果存入包级变量                         |
| Zig  | `std.mem.doNotOptimizeAway`                    |
| C++  | `benchmark::DoNotOptimize`（Google Benchmark） |
| Nabi | `hint::black_box`                              |
