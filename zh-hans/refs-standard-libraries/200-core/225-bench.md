# 2.25. `bench::`：基准测试句柄

`core::bench` 是 `nabi bench` 背后的测量引擎。`#[bench]` 函数接收一个 `Bench`，并用要计时的代码调用 `iter`；校准、统计和输出行都在这里完成，运行器只为每个基准测试启动一个进程（[refs-lang 9.9.11](../../refs-lang/009-tools/909-debug-tools.md#9911-基准测试)）。该模块在 prelude 中，所以 `bench::Bench` 无须 `use`。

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

`Bench` 没有公开的构造函数。`nabic bench` 生成的基准测试框架根据自己的命令行（基准测试的名称、`--iters`、`--samples`、输出形式和名称列的宽度）构造一个 `Bench`，并把它传给被要求运行的那个基准测试。

## 2.25.1. `#[bench]` 函数

`#[bench]` 函数恰好接受一个参数，即 `Bench`，并且没有泛型参数；其他任何签名都是错误（`` `#[bench] fn f` must take one `Bench` parameter and no generics ``）。它可以抛出：基准测试框架通过 `try!` 调用会抛出的基准测试，所以抛出的错误会像 panic 一样使该基准测试失败。`#[should_panic]` 和 `#[ignore]` 属于 `#[test]`，用在 `#[bench]` 函数上会被拒绝（[refs-lang 9.1.2](../../refs-lang/009-tools/901-nabic-cli.md#nabic-bench基准测试)）。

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

在 `iter` 之前完成的工作，例如上面构造 `data`，不计入测量。`hint::black_box`（[2.26](226-hint.md)）使优化器不能把 `data` 当作常量并把调用折叠掉。

## 2.25.2. `iter`：测量

`b.iter(f)` 测量 `f` 并打印结果。它执行以下步骤，全部在调用它的进程中进行：

1. **校准。** 除非 `--iters=N` 固定了次数，每个样本的调用次数从 1 开始增大，直到这么多次调用的一次运行至少耗时 100 ms，或次数达到 10^9。
2. **预热。** 以这个次数运行一次，其时间被丢弃。
3. **采样。** 运行 `--samples` 次（未给出时为 10 次），每次都用单调的纳秒时钟计时；一个样本是该次运行的时间除以调用次数。每次运行前后读取运行时的回收计数器，统计运行期间 GC 发生过回收的次数。
4. **报告。** 计算样本的中位数、样本相对于中位数的中位数绝对偏差（MAD），以及位于 Tukey 栅栏之外（低于第一四分位数或高于第三四分位数超过 1.5 个 IQR）的样本数，并打印为一行。

`f` 的每个结果都经过 `black_box` 后丢弃，所以即使值没有被使用，调用也照样进行。这些数值与 [refs-lang 9.9.11](../../refs-lang/009-tools/909-debug-tools.md#9911-基准测试) 中的相同；本节说明它们在哪里计算。

每次调用 `iter` 打印一行，所以基准测试通常只调用它一次。从未调用 `iter` 的基准测试什么也没有测量：其进程以代码 3 退出，运行器打印一条警告，而不是失败（``measured nothing: time the code with `b.iter(|| ..)` ``）。`f` 中的 panic 以代码 101 结束进程，只使该基准测试失败。

## 2.25.3. 吞吐量：`set_bytes` / `set_items`

`b.set_bytes(n)` 表示 `f` 的一次调用处理 `n` 个字节；`b.set_items(n)` 表示它处理 `n` 个项。两者都会在行中增加一列吞吐量：每秒字节数以 `MiB/s` 表示（0 位小数），每秒项数以 `Melem/s` 表示（1 位小数）。要在 `iter` 之前设置它们；使用最后设置的值，`0`（默认值）表示没有这一列。两者都设置时，行中显示字节数。`#nabibench` 行和 JSON 记录总是以 `bytes=` 和 `items=` 同时给出两个数值。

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

## 2.25.4. 输出

在人类可读形式中，名称先补齐到最长名称的宽度，然后是中位数和 MAD，各自使用让数值小于 1000 的单位（`ns`、`us`、`ms`、`s`），保留两位小数，然后是吞吐量，任一计数不为零时最后是 `[<n> outliers, <m> gc]`：

```text
  json::parse_1kb     1.84 us +/- 0.03 us   543 MiB/s   [2 outliers, 0 gc]
```

使用 `nabi bench --format=nabibench` 或 `--format=json` 时，这一行改为冻结的机器形式，时间以纳秒表示，保留三位小数（[refs-lang 9.1.2](../../refs-lang/009-tools/901-nabic-cli.md#nabic-bench基准测试)）：

```text
#nabibench name=sum_1000 median_ns=266.611 mad_ns=0.713 samples=3 outliers=0 gc=0 bytes=0 items=1000
```

`Bench` 的 `Debug` 只显示其名称：`Bench { name: "sum_1000", .. }`。

## 2.25.5. 与其他语言的比较

| 语言     | 基准测试句柄                         | 计时区域                    | 吞吐量                              |
|----------|--------------------------------------|-----------------------------|-------------------------------------|
| Rust     | `Bencher`（nightly）、`criterion`    | `b.iter(\|\| ..)`           | `Throughput::Bytes`（criterion）    |
| Go       | `*testing.B`                         | `for b.Loop() { .. }`       | `b.SetBytes(n)`                     |
| Nabi     | `bench::Bench`                       | `b.iter(\|\| ..)`           | `b.set_bytes(n)`、`b.set_items(n)`  |

Nabi 沿用 Rust 的闭包形式，所以闭包之外的准备工作从不计时，同时采用 Go 在库内完成统计的做法：无须另外添加基准测试包。
