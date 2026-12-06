# 2.25. `bench::`：基準測試控制代碼

`core::bench` 是 `nabi bench` 背後的量測引擎。`#[bench]` 函式接受一個 `Bench`，並以要計時的程式碼呼叫 `iter`；校準、統計與輸出的那一行都在這裡完成，執行器只為每個基準測試啟動一個行程（[refs-lang 9.9.11](../../refs-lang/009-tools/909-debug-tools.md#9911-基準測試)）。這個模組位於 prelude 中，因此 `bench::Bench` 不需要 `use`。

```nabi
// core::bench
pub struct Bench { /* private fields */ }
impl Bench {
    pub fn iter<T>(ref self, f: fn() -> T);
    pub fn set_bytes(ref self, n: i64);
    pub fn set_items(ref self, n: i64);
}
impl Debug for Bench;                  // `Bench { name: "parse_1kb", .. }`
```

`Bench` 沒有公開的建構函式。`nabic bench` 產生的 harness 依其命令列（基準測試的名稱、`--iters`、`--samples`、輸出形式與名稱欄的寬度）建立一個，並把它傳給被要求執行的基準測試。

## 2.25.1. `#[bench]` 函式

`#[bench]` 函式恰好接受一個參數，也就是 `Bench`，且沒有泛型參數；其他任何簽章都是錯誤（`` `#[bench] fn f` must take one `Bench` parameter and no generics ``）。它可以擲回：harness 透過 `try!` 呼叫會擲回的基準測試，因此擲回的錯誤會像 panic 一樣使該基準測試失敗。`#[should_panic]` 與 `#[ignore]` 屬於 `#[test]`，用在 `#[bench]` 函式上會被拒絕（[refs-lang 9.1.2](../../refs-lang/009-tools/901-nabic-cli.md#nabic-bench基準測試)）。

```nabi
fn checksum(data: List<u8>) -> u64 {
    let h = 0u64;
    for b in data {
        h = (h ^ (b as u64)).wrapping_mul(0x100000001b3u64);
    }
    h
}

#[bench]
fn checksum_4kb(b: bench::Bench) {
    let data: List<u8> = (0..4096).map(|i: i64| (i % 251) as u8).collect();   // setup: not timed
    b.set_bytes(4096);
    b.iter(|| checksum(hint::black_box(data)));
}
```

```text
  checksum_4kb       3.40 us +/- 0.49 ns   1148 MiB/s
```

在 `iter` 之前完成的工作，例如上面建立 `data`，不會被量測。`hint::black_box`（[2.26](226-hint.md)）防止最佳化器把 `data` 當作常數並把呼叫摺疊掉。

## 2.25.2. `iter`：量測

`b.iter(f)` 量測 `f` 並印出結果。它執行下列步驟，全部都在呼叫端的行程中：

1. **校準。** 除非 `--iters=N` 固定了次數，否則每個樣本的呼叫次數從 1 開始增加，直到一次執行那麼多次呼叫至少需要 100 ms，或次數達到 10^9。
2. **暖身。** 執行一次那麼多次的呼叫，其時間被捨棄。
3. **取樣。** 執行 `--samples` 次（未給出時為 10），每次都以單調的奈秒時鐘計時；一個樣本是該次執行的時間除以呼叫次數。在每次執行前後讀取執行環境的回收計數器，期間 GC 執行了回收的執行會被計數。
4. **回報。** 計算各樣本的中位數、它們相對於中位數的中位數絕對偏差（MAD），以及位於 Tukey 圍籬之外（低於第一四分位數或高於第三四分位數超過 1.5 IQR）的樣本數，並印成一行。

`f` 的每個結果都會經過 `black_box` 再被丟棄，因此值未被使用的呼叫仍然會執行。這些數字與 [refs-lang 9.9.11](../../refs-lang/009-tools/909-debug-tools.md#9911-基準測試) 的相同；本節是計算它們的地方。

每次呼叫 `iter` 印出一行，因此基準測試通常只呼叫它一次。從未呼叫 `iter` 的基準測試沒有量測到任何東西：其行程以結束碼 3 結束，執行器印出警告而不是失敗（``measured nothing: time the code with `b.iter(|| ..)` ``）。`f` 中的 panic 會以結束碼 101 結束行程，並只使該基準測試失敗。

## 2.25.3. 吞吐量：`set_bytes` / `set_items`

`b.set_bytes(n)` 表示一次 `f` 呼叫處理 `n` 個位元組；`b.set_items(n)` 表示它處理 `n` 個項目。兩者都會在那一行加上吞吐量欄：位元組為每秒 `MiB/s`（0 位小數），項目為每秒 `Melem/s`（1 位小數）。請在 `iter` 之前設定；使用最後設定的值，`0`（預設）表示沒有該欄。兩者都設定時，那一行顯示位元組。`#nabibench` 行與 JSON 紀錄一律以 `bytes=` 與 `items=` 帶有兩個數字。

```nabi
#[bench]
fn sum_1000(b: bench::Bench) {
    let xs: List<i64> = (0..1000).collect();
    b.set_items(1000);
    b.iter(|| hint::black_box(xs).iter().sum());
}
```

```text
  sum_1000         239.67 ns +/- 0.03 ns   4172.4 Melem/s
```

## 2.25.4. 輸出

在人類可讀的形式中，名稱補齊到最長名稱的寬度，接著是中位數與 MAD，各以使數字小於 1000 的單位（`ns`、`us`、`ms`、`s`）顯示兩位小數，然後是吞吐量，任一計數不為零時再接 `[<n> outliers, <m> gc]`：

```text
  json::parse_1kb     1.84 us +/- 0.03 us   543 MiB/s   [2 outliers, 0 gc]
```

使用 `nabi bench --format=nabibench` 或 `--format=json` 時，那一行改為凍結的機器形式，時間以奈秒表示到三位小數（[refs-lang 9.1.2](../../refs-lang/009-tools/901-nabic-cli.md#nabic-bench基準測試)）：

```text
#nabibench name=sum_1000 median_ns=266.611 mad_ns=0.713 samples=3 outliers=0 gc=0 bytes=0 items=1000
```

`Bench` 的 `Debug` 只顯示其名稱：`Bench { name: "sum_1000", .. }`。

## 2.25.5. 與其他語言的比較

| 語言     | 基準測試控制代碼                     | 計時區域                    | 吞吐量                              |
|----------|--------------------------------------|-----------------------------|-------------------------------------|
| Rust     | `Bencher`（nightly）、`criterion`    | `b.iter(\|\| ..)`           | `Throughput::Bytes`（criterion）    |
| Go       | `*testing.B`                         | `for b.Loop() { .. }`       | `b.SetBytes(n)`                     |
| Nabi     | `bench::Bench`                       | `b.iter(\|\| ..)`           | `b.set_bytes(n)`、`b.set_items(n)`  |

Nabi 採用 Rust 的閉包形式，因此閉包外的準備工作絕不會被計時，並採用 Go 在函式庫內進行的統計：不需要另外加入基準測試套件。
