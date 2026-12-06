# 2.25. `bench::` - the benchmark handle

`core::bench` is the measuring engine behind `nabi bench`. A `#[bench]` function receives a `Bench` and calls `iter` with the code to time; the calibration, the statistics and the output line are all done here, and the runner only starts one process per benchmark ([refs-lang 9.9.11](../../refs-lang/009-tools/909-debug-tools.md#9911-benchmarks)). The module is in the prelude, so `bench::Bench` needs no `use`.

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

`Bench` has no public constructor. The harness that `nabic bench` generates builds one from its command line (the benchmark's name, `--iters`, `--samples`, the output form and the width of the name column) and passes it to the benchmark it was asked to run.

## 2.25.1. `#[bench]` functions

A `#[bench]` function takes exactly one parameter, the `Bench`, and has no generic parameters; any other signature is an error (`` `#[bench] fn f` must take one `Bench` parameter and no generics ``). It may throw: the harness calls a throwing benchmark through `try!`, so a thrown error fails that benchmark like a panic. `#[should_panic]` and `#[ignore]` belong to `#[test]` and are rejected on a `#[bench]` function ([refs-lang 9.1.2](../../refs-lang/009-tools/901-nabic-cli.md#nabic-bench-benchmarks)).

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

Work done before `iter`, such as building `data` above, is not measured. `hint::black_box` ([2.26](226-hint.md)) keeps the optimizer from treating `data` as a constant and folding the call away.

## 2.25.2. `iter` - the measurement

`b.iter(f)` measures `f` and prints the result. It runs these steps, all in the calling process:

1. **Calibrate.** Unless `--iters=N` fixed the count, the number of calls per sample starts at 1 and grows until one run of that many calls takes at least 100 ms, or the count reaches 10^9.
2. **Warm up.** One run of that many calls, whose time is discarded.
3. **Sample.** `--samples` runs (10 unless given), each timed with a monotonic nanosecond clock; a sample is the run's time divided by the number of calls. The runtime's collection counter is read around each run, and a run during which the GC collected is counted.
4. **Report.** The median of the samples, their median absolute deviation (MAD) about it, and the number of samples outside the Tukey fences (more than 1.5 IQR below the first quartile or above the third) are computed and printed as one line.

Every result of `f` is passed through `black_box` and dropped, so a call whose value is unused is still made. The figures are the same as those of [refs-lang 9.9.11](../../refs-lang/009-tools/909-debug-tools.md#9911-benchmarks); this section is where they are computed.

Each call of `iter` prints one line, so a benchmark normally calls it once. A benchmark that never calls `iter` measured nothing: its process exits with code 3 and the runner prints a warning, not a failure (``measured nothing: time the code with `b.iter(|| ..)` ``). A panic in `f` ends the process with code 101 and fails that benchmark only.

## 2.25.3. Throughput - `set_bytes` / `set_items`

`b.set_bytes(n)` says that one call of `f` processes `n` bytes; `b.set_items(n)` that it processes `n` items. Either adds a throughput column to the line: bytes per second in `MiB/s` (0 decimals), items per second in `Melem/s` (1 decimal). Set them before `iter`; the last value set is used, and `0` (the default) means no column. When both are set, the line shows the bytes. The `#nabibench` line and the JSON records always carry both numbers as `bytes=` and `items=`.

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

## 2.25.4. Output

In the human form, the name is padded to the width of the longest name, then the median and the MAD each in the unit that keeps the number below 1000 (`ns`, `us`, `ms`, `s`) with two decimals, then the throughput, then `[<n> outliers, <m> gc]` when either count is not zero:

```text
  json::parse_1kb     1.84 us +/- 0.03 us   543 MiB/s   [2 outliers, 0 gc]
```

With `nabi bench --format=nabibench` or `--format=json` the line is the frozen machine form instead, with the times in nanoseconds to three decimals ([refs-lang 9.1.2](../../refs-lang/009-tools/901-nabic-cli.md#nabic-bench-benchmarks)):

```text
#nabibench name=sum_1000 median_ns=266.611 mad_ns=0.713 samples=3 outliers=0 gc=0 bytes=0 items=1000
```

`Debug` of a `Bench` shows only its name: `Bench { name: "sum_1000", .. }`.

## 2.25.5. Comparison with other languages

| Language | Benchmark handle                     | Timed region                | Throughput                          |
|----------|--------------------------------------|-----------------------------|-------------------------------------|
| Rust     | `Bencher` (nightly), `criterion`     | `b.iter(\|\| ..)`           | `Throughput::Bytes` (criterion)     |
| Go       | `*testing.B`                         | `for b.Loop() { .. }`       | `b.SetBytes(n)`                     |
| Nabi     | `bench::Bench`                       | `b.iter(\|\| ..)`           | `b.set_bytes(n)`, `b.set_items(n)`  |

Nabi follows Rust's closure form, so setup outside the closure is never timed, and takes Go's in-library statistics: there is no separate benchmarking package to add.
