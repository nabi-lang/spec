# 2.26. `hint::`：最佳化器提示

`core::hint` 容納最佳化器會遵守的提示。目前它只有一個項目，`black_box`。這個模組位於 prelude 中，因此 `hint::black_box` 不需要 `use`。

```nabi
// core::hint
pub fn black_box<T>(x: T) -> T;
```

## 2.26.1. `black_box`

`black_box(x)` 原樣回傳 `x`，但最佳化器無法看穿它。值被存入自己的槽位，再以 volatile 載入讀回（[1.5](../100-bare/105-volatile.md)），因此編譯器必須假設結果可能是型別 `T` 的任何值，且 `x` 已被使用：

- 產生 `x` 的計算不會被移除，即使沒有其他地方使用它；
- 以結果為輸入的計算不會被摺疊成常數，即使 `x` 是常數。

```nabi
let x = hint::black_box(41) + 1;   //→ 42, computed at run time, not folded to 42
```

基準測試把計時區域的輸入包起來，讓工作不會被提升到迴圈外或在編譯時計算，也把其結果包起來，讓工作不會被當作無用程式碼移除（[2.25](225-bench.md)）。`Bench::iter` 已經讓閉包的結果經過 `black_box`，因此通常只要包住輸入就夠了：

```nabi
#[bench]
fn parse_1kb(b: bench::Bench) {
    let input = sample(1024);
    b.iter(|| parse(hint::black_box(input)));
}
```

`black_box` 只是關於最佳化的提示。它對程式計算的內容沒有任何影響，它不是記憶體屏障或同步點（[2.16](216-sync.md)），也不會使計算花費固定時間：比較秘密值請使用 `crypto::constant_time_eq`（[2.21](221-crypto.md)）。對於 `List` 這類參照型別，經過 volatile 槽位的是控制代碼，而不是元素；最佳化器仍然無法知道結果是哪個串列，因此無法對其內容做任何假設。代價是每次呼叫一次儲存與一次載入。

## 2.26.2. 與其他語言的比較

| 語言 | 項目                                           |
| ---- | ---------------------------------------------- |
| Rust | `std::hint::black_box`                         |
| Go   | 無；把結果存入套件層級的變數                   |
| Zig  | `std.mem.doNotOptimizeAway`                    |
| C++  | `benchmark::DoNotOptimize`（Google Benchmark） |
| Nabi | `hint::black_box`                              |
