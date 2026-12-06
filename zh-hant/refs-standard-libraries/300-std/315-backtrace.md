# 3.15. `backtrace::`：擷取呼叫堆疊

`std::backtrace` 在程式要求的地方取得目前執行緒上進行中的呼叫：每個框架的函式，以及該呼叫的原始碼路徑與行號。它讀取與 panic 回溯相同的框架指標走訪與函式表（[refs-lang 9.9.6](../../refs-lang/009-tools/909-debug-tools.md#panic-回溯)），不需要 `-g`。

```nabi
// std::backtrace
pub struct Frame {
    pub address: usize;         // the return address into the function
    pub name: str;              // the function's Nabi path
    pub file: str | none;       // the call's source path, when known
    pub line: u32 | none;       // and its line
}

pub enum BacktraceStatus { Captured, Disabled, Unsupported }

pub struct Backtrace { .. }
impl Backtrace {
    pub fn capture() -> Backtrace;
    pub fn force_capture() -> Backtrace;
    pub fn disabled() -> Backtrace;
    pub fn status(self) -> BacktraceStatus;
    pub fn frames(self) -> List<Frame>;
}
```

## 3.15.1. `capture` / `force_capture`

`Backtrace::capture()` 依循 panic 回溯的開關 `NABI_BACKTRACE`（[refs-lang 4.14.13](../../refs-lang/004-functions/414-throws.md#41413-panic-與致命錯誤)）：為 `1` 或 `full` 時擷取堆疊；未設定、為空或為 `0` 時不走訪任何東西，回傳狀態為 `Disabled` 的空回溯。因此程式可以把 `capture()` 留在錯誤路徑中，只在使用者要求回溯時才付出代價。`Backtrace::force_capture()` 不論該變數為何都會擷取。`Backtrace::disabled()` 是 `Disabled` 的空回溯。

框架是堆疊上的 Nabi 函式，從最內層開始，從 `capture` 的呼叫者開始（`std::backtrace` 自己的框架會被省略），最多 256 個。如同 panic 的走訪，它在第一個不是 Nabi 程式碼的框架處停止。包住程式 `main` 的 C 進入點不會自成一個框架。

- `status()` 在取得了框架時為 `Captured`，在上述情況下為 `Disabled`，在沒有可取的框架時為 `Unsupported`：wasm32 與沒有作業系統的目標（沒有框架走訪），以及由另一個連結器（`NABI_CC`）連結、因而沒有函式表的程式。
- 被內嵌進其呼叫者的函式沒有自己的框架；呼叫者的框架給出呼叫它的那一行。框架的 `file` 與 `line` 是該框架所命名之函式中那次呼叫的位置，呼叫被內嵌進該函式時亦然。
- 在行表中該處沒有列的函式（編譯器產生的函式），其 `file` 與 `line` 為 `none`。

## 3.15.2. 列印

`Frame` 顯示為 `name at path:line`（沒有位置時只有名稱）。`Backtrace` 的顯示如同不含標頭的 panic 回溯：每個框架一行，帶有其編號，位置在其下一行。

```nabi
use std::backtrace::Backtrace;

fn check(n: i64) {
    if n < 0 {
        eprint(f"{Backtrace::force_capture()}");
    }
}

fn main() {
    check(-1);
}
```

```text
   0: check
             at main.nabi:5
   1: main
             at main.nabi:10
```

`Disabled` 的回溯顯示為 `disabled backtrace (set NABI_BACKTRACE=1 to capture one)`，`Unsupported` 的回溯顯示為 `unsupported backtrace`，各佔一行。`Frame`、`Backtrace` 與 `BacktraceStatus` 實作 `Debug`；`Frame` 與 `Backtrace` 實作 `Clone`。

執行環境端是 `nabi_backtrace_capture` 以及為框架命名的那些函式（[refs-lang 8.5.12](../../refs-lang/008-abi/805-extern-symbols.md#8512-輔助符號附錄非規範性)）。
