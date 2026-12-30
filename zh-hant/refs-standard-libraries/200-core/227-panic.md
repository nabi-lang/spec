# 2.27. `panic::`：panic 與斷言

`core::panic` 容納在程式有 bug 時結束程式的函式：三個編譯器鉤子，以及建立在它們之上的斷言。panic 把訊息印到 stderr，並以結束碼 `101` 結束行程；它不是錯誤值，`catch` 無法攔截它（[refs-lang 3.14.8](../../refs-lang/003-expressions/314-error-control-flow.md#3148-panic-與致命錯誤)）。除了 `oom` 之外，六個函式都位於 prelude 中。

```nabi
// core::panic
#[lang("panic_fn")] #[track_caller]
pub const fn panic(msg: str) -> !;
#[lang("oom_fn")]
pub const fn oom() -> !;
#[lang("unreachable_fn")] #[track_caller]
pub const fn unreachable() -> !;

#[track_caller]
pub const fn assert(cond: bool, msg: str = "");
#[track_caller]
pub const fn assert_eq<T: PartialEq + Debug>(left: T, right: T, msg: str = "");
#[track_caller]
pub const fn assert_ne<T: PartialEq + Debug>(left: T, right: T, msg: str = "");
```

它們背後的模型（編譯器在何處呼叫鉤子、OOM、自動插入的 `unreachable`）在 [2.14.5](214-error.md) 中；本頁規範每個函式。想在行程結束前看到 panic 的程式，以 `std::panic::set_hook` 設定鉤子（[3.12](../300-std/312-panic.md)）。

## 2.27.1. `panic`

`panic(msg)` 印出報告，並以結束碼 `101` 結束行程。它絕不回傳：其型別 `!` 符合任何預期的型別，因此可以放在需要值的地方。

```text
thread 'main' panicked at src/main.nabi:13:43:
bad state
```

第一行指出執行緒與位置；第二行是 `msg`。`panic` 帶有 `#[track_caller]`：位置是 `#[track_caller]` 函式鏈之外第一個呼叫者的位置，因此來自 `assert` 或 `unwrap` 的 panic 指向呼叫它們的那一行，而不是函式庫內部。`panic` 是 `panic_fn` lang 槽位：編譯器插入的 panic（溢位、除以零、邊界檢查、`try!`）都經過它，標準函式庫的 panic 也是。

## 2.27.2. `oom`

`oom()` 回報記憶體已耗盡，並以結束碼 `101` 結束行程。它是致命錯誤，不是 panic：其訊息是 `fatal error: out of memory`，不指出任何位置，也不帶有 `#[track_caller]`。執行環境自己的配置失敗也結束於同一個 `nabi_oom` 符號，因此兩者產生相同的輸出。`oom` 不在 prelude 中；自行偵測到配置失敗的程式呼叫 `core::panic::oom()`。

## 2.27.3. `unreachable`

`unreachable()` 就是 `panic("internal error: entered unreachable code")`：它標示程式認為絕不可能到達的程式碼，若終究到達了，就以呼叫者的位置 panic。它是 `unreachable_fn` lang 槽位，編譯器把它放在經證明無法到達的死分支中。

```nabi
fn digit(c: char) -> u32 {
    if !c.is_ascii_digit() { unreachable() }     // the callers pass only digits
    (c as u32) - ('0' as u32)
}
```

## 2.27.4. `assert` / `assert_eq` / `assert_ne`

`assert(cond, msg)` 在 `cond` 為 `false` 時 panic。`assert_eq(left, right, msg)` 在 `left == right` 為 `false` 時 panic，`assert_ne(left, right, msg)` 則在它為 `true` 時 panic。兩個運算元的型別都是同一個 `T`，它必須是 `PartialEq` 與 `Debug`。斷言帶有 `#[track_caller]`，因此報告指出斷言所在的那一行。`msg` 是選擇性的；給出時，`: msg` 接在第一行之後。

```nabi
fn checked_div(a: i64, b: i64) -> i64 {
    assert(b != 0, "divisor is zero");
    a / b
}

assert_eq(checked_div(7, 2), 3);
assert_eq([1, 2], [1, 3], "lists differ");
```

```text
thread 'main' panicked at src/main.nabi:7:5:
assertion `left == right` failed: lists differ
  left: [1, 2]
 right: [1, 3]
```

| 函式        | 訊息                                                                                         |
| ----------- | -------------------------------------------------------------------------------------------- |
| `assert`    | `assertion failed`，或 `assertion failed: <msg>`                                             |
| `assert_eq` | ``assertion `left == right` failed[: <msg>]``，接著是 `  left: <Debug>` 與 ` right: <Debug>` |
| `assert_ne` | ``assertion `left != right` failed[: <msg>]``，接著是相同的兩行                              |

運算元只在斷言失敗時才以 `{:?}` 格式化。斷言一律會檢查：沒有任何建置設定檔或最佳化等級會移除它們。

## 2.27.5. 在常數求值中

六個函式都是 `const fn`，因此可以從 `const fn` 或常數初始化式中呼叫。編譯器求值常數時到達的 panic 是帶有該訊息的編譯錯誤：

```nabi
const fn half(n: i64) -> i64 {
    assert(n % 2 == 0, "odd");
    n / 2
}

const H: i64 = half(3);   // error[E0079]: const `H` cannot be evaluated at compile time: panicked: assertion failed: odd
```
