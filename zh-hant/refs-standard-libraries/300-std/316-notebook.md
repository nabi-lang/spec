# 3.16. `notebook::`：筆記本中的顯示更新與 comm

`std::notebook` 是儲存格在 `nabi jupyter`（[refs-lang 9.8](../../refs-lang/009-tools/908-jupyter-integration.md)）下所看到的筆記本前端：儲存格之後替換的輸出，以及 comm，也就是工作階段與前端之間的訊息（Jupyter 的 `comm_open` / `comm_msg` / `comm_close` 訊息）。comm 資料是以文字寫成的 JSON 物件。在筆記本之外（終端機 REPL、程式），`show` 等同於 `display`（[2.10](../200-core/210-fmt.md)），其餘一切什麼也不做。

```nabi
// std::notebook
pub fn show<T: RichDisplay>(id: str, x: T);
pub fn update<T: RichDisplay>(id: str, x: T);

pub fn open(target: str, data: str = "{}") -> Comm;

pub struct Comm {
    pub id: str;                // comm_id；空的表示沒有 comm
}
impl Comm {
    pub fn send(self, data: str);
    pub fn recv(self) -> str | none;
    pub fn close(self, data: str = "{}");
}
```

## 3.16.1. `show` / `update`

`show(id, x)` 像 `display(x)` 一樣以 `RichDisplay` 的呈現顯示 `x`，作為顯示 id 為 `id` 的輸出（帶有 `transient.display_id` 的 `display_data`）。`update(id, x)` 以 `x` 的呈現取代以該 id 顯示的每一個輸出（`update_display_data`），不論它在筆記本的哪裡，包括先前儲存格中的。id 由儲存格自行選擇；更新一個從未用來顯示的 id 不會改變任何東西。

```nabi
use std::notebook;

notebook::show("progress", Bar { done: 0 });
for i in 1..=10 {
    step(i);
    notebook::update("progress", Bar { done: i });
}
```

## 3.16.2. `open` / `Comm`

`open(target, data)` 開啟一個通往前端 `target` 處理常式的 comm（帶有 `data` 的 `comm_open`）並回傳它。沒有 `target` 處理常式的前端會立即關閉它。comm 跨儲存格保持開啟，直到任一方將它關閉；`Comm` 是由繫結保存的一般值。

- `send(data)` 把 `data` 傳送給前端（`comm_msg`）。
- `recv()` 以 JSON 文字回傳前端在該 comm 上傳送、尚未被任何 `recv` 取走的最早一則訊息的 `data`；沒有這樣的訊息或 comm 已關閉時回傳 `none`。它不會等待：要等待訊息的儲存格在迴圈中呼叫它。訊息一到達就被接收，因此執行中的儲存格也會收到在它執行期間傳來的訊息。
- `close(data)` 關閉 comm（`comm_close`）；之後對它的呼叫什麼也不做。

不是 JSON 物件的 `data` 不會被傳送：儲存格的 stderr 會收到 ``error: std::notebook: the data of `<op>` is not a JSON object: <data>``，而 `open` 回傳一個 `id` 為空的 `Comm`。在這樣的 `Comm` 上，就像筆記本之外的任何 `Comm`，每個方法都什麼也不做，`recv` 回傳 `none`。

```nabi
use std::notebook;

// 前端已為 `counter` 註冊了處理常式。
let c = notebook::open("counter", data: "{\"start\": 1}");
c.send("{\"n\": 2}");
let answer = c.recv() ?? "{}";
c.close();
```

核心本身沒有 comm target：前端開啟的 comm 會被立即關閉（[9.8.1](../../refs-lang/009-tools/908-jupyter-integration.md#支援的訊息)）。
