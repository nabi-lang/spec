# 2.25. `bench::`: 벤치마크 핸들

`core::bench`는 `nabi bench` 뒤에서 측정을 맡는 엔진입니다. `#[bench]` 함수는 `Bench`를 받아, 측정할 코드를 넘겨 `iter`를 부릅니다. 보정, 통계, 출력 줄은 모두 여기서 처리하고, 러너는 벤치마크마다 프로세스를 하나 띄울 뿐입니다([refs-lang 9.9.11](../../refs-lang/009-tools/909-debug-tools.md#9911-벤치마크)). 이 모듈은 prelude에 있으므로 `bench::Bench`에는 `use`가 필요 없습니다.

```nabi
// core::bench
pub struct Bench { /* 비공개 필드 */ }
impl Bench {
    pub fn iter<T>(ref self, f: fn() -> T);
    pub fn set_bytes(ref self, n: i64);
    pub fn set_items(ref self, n: i64);
}
impl Debug for Bench;                  // `Bench { name: "parse_1kb", .. }`
```

`Bench`에는 공개 생성자가 없습니다. `nabic bench`가 생성하는 하네스가 자기 명령줄(벤치마크 이름, `--iters`, `--samples`, 출력 형식, 이름 열의 너비)로 `Bench`를 만들어, 실행을 요청받은 벤치마크에 넘깁니다.

## 2.25.1. `#[bench]` 함수

`#[bench]` 함수는 매개변수를 정확히 하나, `Bench`만 받고 제네릭 매개변수가 없습니다. 다른 시그니처는 모두 에러입니다(`` `#[bench] fn f` must take one `Bench` parameter and no generics ``). 에러를 던져도 됩니다. 하네스는 에러를 던지는 벤치마크를 `try!`로 부르므로, 던진 에러는 panic처럼 그 벤치마크를 실패시킵니다. `#[should_panic]`과 `#[ignore]`는 `#[test]`의 것이므로 `#[bench]` 함수에서는 거부됩니다([refs-lang 9.1.2](../../refs-lang/009-tools/901-nabic-cli.md#nabic-bench-벤치마크)).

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
    let data: List<u8> = (0..4096).map(|i: i64| (i % 251) as u8).collect();   // 준비: 측정 안 함
    b.set_bytes(4096);
    b.iter(|| checksum(hint::black_box(data)));
}
```

```text
  checksum_4kb       3.40 us +/- 0.49 ns   1148 MiB/s
```

위의 `data` 만들기처럼 `iter` 전에 한 일은 측정되지 않습니다. `hint::black_box`([2.26](226-hint.md))는 옵티마이저가 `data`를 상수로 보고 호출을 접어 없애지 못하게 합니다.

## 2.25.2. `iter`: 측정

`b.iter(f)`는 `f`를 측정하고 결과를 출력합니다. 다음 단계를 모두 호출한 프로세스 안에서 실행합니다.

1. **보정.** `--iters=N`으로 횟수를 고정하지 않았다면, 표본당 호출 횟수는 1에서 시작해 그만큼의 호출을 한 번 돌리는 데 100 ms 이상 걸리거나 횟수가 10^9에 이를 때까지 늘어납니다.
2. **예열.** 그 횟수만큼의 호출을 한 번 돌리고, 그 시간은 버립니다.
3. **표본.** `--samples`번(주지 않으면 10번) 돌리고, 각각을 모노토닉 나노초 클록으로 잽니다. 표본 하나는 한 번 돌린 시간을 호출 횟수로 나눈 값입니다. 돌릴 때마다 런타임의 수집 카운터를 전후로 읽어, GC가 수집한 실행을 셉니다.
4. **보고.** 표본의 중앙값, 그 중앙값에 대한 중앙값 절대편차(MAD), Tukey 울타리 밖(제1사분위수보다 1.5 IQR 넘게 아래이거나 제3사분위수보다 1.5 IQR 넘게 위)의 표본 수를 계산해 한 줄로 출력합니다.

`f`의 결과는 모두 `black_box`를 거쳐 버려지므로, 값을 쓰지 않는 호출도 실제로 일어납니다. 수치는 [refs-lang 9.9.11](../../refs-lang/009-tools/909-debug-tools.md#9911-벤치마크)의 것과 같으며, 이 절은 그 수치를 계산하는 곳입니다.

`iter`는 부를 때마다 한 줄을 출력하므로, 벤치마크는 보통 한 번만 부릅니다. `iter`를 한 번도 부르지 않은 벤치마크는 아무것도 측정하지 않은 것입니다. 그 프로세스는 코드 3으로 끝나고, 러너는 실패가 아니라 경고를 출력합니다(``measured nothing: time the code with `b.iter(|| ..)` ``). `f`에서 panic이 나면 프로세스가 코드 101로 끝나고, 그 벤치마크만 실패합니다.

## 2.25.3. 처리량: `set_bytes` / `set_items`

`b.set_bytes(n)`은 `f` 한 번 호출이 `n`바이트를 처리한다는 뜻이고, `b.set_items(n)`은 `n`개 항목을 처리한다는 뜻입니다. 어느 쪽이든 줄에 처리량 열을 더합니다. 바이트는 초당 `MiB/s`(소수점 0자리), 항목은 초당 `Melem/s`(소수점 1자리)로 씁니다. `iter` 전에 설정합니다. 마지막으로 설정한 값을 쓰고, `0`(기본값)은 열이 없다는 뜻입니다. 둘 다 설정하면 줄에는 바이트가 보입니다. `#nabibench` 줄과 JSON 레코드는 언제나 두 수를 모두 `bytes=`와 `items=`로 싣습니다.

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

## 2.25.4. 출력

사람용 형식에서는 이름을 가장 긴 이름의 너비까지 채우고, 그다음 중앙값과 MAD를 각각 수가 1000 아래로 유지되는 단위(`ns`, `us`, `ms`, `s`)로 소수점 두 자리까지 쓰고, 그다음 처리량을 씁니다. 두 개수 중 하나라도 0이 아니면 `[<n> outliers, <m> gc]`를 붙입니다.

```text
  json::parse_1kb     1.84 us +/- 0.03 us   543 MiB/s   [2 outliers, 0 gc]
```

`nabi bench --format=nabibench`나 `--format=json`을 쓰면 줄은 그 대신 고정된 기계용 형식이 되고, 시간은 나노초 단위로 소수점 세 자리까지 씁니다([refs-lang 9.1.2](../../refs-lang/009-tools/901-nabic-cli.md#nabic-bench-벤치마크)).

```text
#nabibench name=sum_1000 median_ns=266.611 mad_ns=0.713 samples=3 outliers=0 gc=0 bytes=0 items=1000
```

`Bench`의 `Debug`는 이름만 보여 줍니다. `Bench { name: "sum_1000", .. }`입니다.

## 2.25.5. 다른 언어와 비교

| 언어     | 벤치마크 핸들                        | 측정 구간                   | 처리량                              |
|----------|--------------------------------------|-----------------------------|-------------------------------------|
| Rust     | `Bencher` (nightly), `criterion`     | `b.iter(\|\| ..)`           | `Throughput::Bytes` (criterion)     |
| Go       | `*testing.B`                         | `for b.Loop() { .. }`       | `b.SetBytes(n)`                     |
| Nabi     | `bench::Bench`                       | `b.iter(\|\| ..)`           | `b.set_bytes(n)`, `b.set_items(n)`  |

Nabi는 Rust의 클로저 형태를 따르므로 클로저 밖의 준비 코드는 절대 측정되지 않습니다. 그리고 Go처럼 통계를 라이브러리 안에 둡니다. 따로 더할 벤치마크 패키지가 없습니다.
