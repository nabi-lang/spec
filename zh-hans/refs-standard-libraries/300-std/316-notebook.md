# 3.16. `notebook::`：笔记本中的显示更新与 comm

`std::notebook` 是单元格在 `nabi jupyter`（[refs-lang 9.8](../../refs-lang/009-tools/908-jupyter-integration.md)）下能看到的笔记本前端部分：单元格之后替换的输出，以及 comm，即会话与前端之间的消息（Jupyter 的 `comm_open` / `comm_msg` / `comm_close` 消息）。comm 数据是以文本形式给出的 JSON 对象。在笔记本之外（终端 REPL、程序），`show` 等同于 `display`（[2.10](../200-core/210-fmt.md)），其余一切什么也不做。

```nabi
// std::notebook
pub fn show<T: RichDisplay>(id: str, x: T);
pub fn update<T: RichDisplay>(id: str, x: T);

pub fn open(target: str, data: str = "{}") -> Comm;

pub struct Comm {
    pub id: str;                // comm_id；为空表示没有 comm
}
impl Comm {
    pub fn send(self, data: str);
    pub fn recv(self) -> str | none;
    pub fn close(self, data: str = "{}");
}
```

## 3.16.1. `show` / `update`

`show(id, x)` 像 `display(x)` 一样按 `RichDisplay` 渲染显示 `x`，作为显示 id 为 `id` 的输出（带 `transient.display_id` 的 `display_data`）。`update(id, x)` 用 `x` 的渲染替换以该 id 显示的每一个输出（`update_display_data`），无论它在笔记本的何处，包括之前单元格中的。id 由单元格自行选择；更新一个从未用于显示的 id 不会改变任何东西。

```nabi
use std::notebook;

notebook::show("progress", Bar { done: 0 });
for i in 1..=10 {
    step(i);
    notebook::update("progress", Bar { done: i });
}
```

## 3.16.2. `open` / `Comm`

`open(target, data)` 打开一个通往前端 `target` 处理器的 comm（带 `data` 的 `comm_open`）并返回它。没有 `target` 处理器的前端会立即关闭它。comm 跨单元格保持打开，直到任意一方将其关闭；`Comm` 是一个由绑定保存的普通值。

- `send(data)` 把 `data` 发送给前端（`comm_msg`）。
- `recv()` 以 JSON 文本返回前端在该 comm 上发送、尚未被任何 `recv` 取走的最早一条消息的 `data`；没有这样的消息或 comm 已关闭时返回 `none`。它不会等待：需要等待消息的单元格在循环中调用它。消息一到达就被接收，因此正在运行的单元格也能收到在它运行期间发来的消息。
- `close(data)` 关闭 comm（`comm_close`）；之后对它的调用什么也不做。

不是 JSON 对象的 `data` 不会被发送：单元格的 stderr 收到 ``error: std::notebook: the data of `<op>` is not a JSON object: <data>``，并且 `open` 返回一个 `id` 为空的 `Comm`。在这样的 `Comm` 上，与笔记本之外的任何 `Comm` 一样，每个方法都什么也不做，`recv` 返回 `none`。

```nabi
use std::notebook;

// 前端已为 `counter` 注册了处理器。
let c = notebook::open("counter", data: "{\"start\": 1}");
c.send("{\"n\": 2}");
let answer = c.recv() ?? "{}";
c.close();
```

内核本身没有 comm target：前端打开的 comm 会被立即关闭（[9.8.1](../../refs-lang/009-tools/908-jupyter-integration.md#支持的消息)）。
