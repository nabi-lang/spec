# 3.16. `notebook::` - display updates and comms in a notebook

`std::notebook` is what a cell sees of the notebook front end under `nabi jupyter` ([refs-lang 9.8](../../refs-lang/009-tools/908-jupyter-integration.md)): outputs a cell replaces later, and comms, messages between the session and the front end (the Jupyter `comm_open` / `comm_msg` / `comm_close` messages). Comm data is a JSON object, as text. Outside a notebook (the terminal REPL, a program) `show` is `display` ([2.10](../200-core/210-fmt.md)) and everything else does nothing.

```nabi
// std::notebook
pub fn show<T: RichDisplay>(id: str, x: T);
pub fn update<T: RichDisplay>(id: str, x: T);

pub fn open(target: str, data: str = "{}") -> Comm;

pub struct Comm {
    pub id: str;                // the comm_id; empty: no comm
}
impl Comm {
    pub fn send(self, data: str);
    pub fn recv(self) -> str | none;
    pub fn close(self, data: str = "{}");
}
```

## 3.16.1. `show` / `update`

`show(id, x)` shows `x` by its `RichDisplay` renderings as `display(x)` does, as the output with display id `id` (`display_data` with `transient.display_id`). `update(id, x)` replaces every output shown with that id by `x`'s renderings (`update_display_data`), wherever it is in the notebook, an earlier cell's included. Ids are the cell's to choose; an id nothing was shown with updates nothing.

```nabi
use std::notebook;

notebook::show("progress", Bar { done: 0 });
for i in 1..=10 {
    step(i);
    notebook::update("progress", Bar { done: i });
}
```

## 3.16.2. `open` / `Comm`

`open(target, data)` opens a comm to the front end's handler for `target` (`comm_open` with `data`) and returns it. A front end with no handler for `target` closes it at once. The comm stays open across cells until either side closes it; `Comm` is a plain value that a binding keeps.

- `send(data)` sends `data` to the front end (`comm_msg`).
- `recv()` returns the `data` of the oldest message the front end sent on the comm that no `recv` took yet, as JSON text, and `none` when there is none or the comm is closed. It does not wait: a cell that waits for a message calls it in a loop. Messages are taken as they arrive, so a running cell receives one sent while it runs.
- `close(data)` closes the comm (`comm_close`); later calls on it do nothing.

`data` that is not a JSON object is not sent: the cell's stderr gets ``error: std::notebook: the data of `<op>` is not a JSON object: <data>``, and `open` returns a `Comm` with an empty `id`. On such a `Comm`, as on any `Comm` outside a notebook, every method does nothing and `recv` returns `none`.

```nabi
use std::notebook;

// The front end registered a handler for `counter`.
let c = notebook::open("counter", data: "{\"start\": 1}");
c.send("{\"n\": 2}");
let answer = c.recv() ?? "{}";
c.close();
```

The kernel itself has no comm targets: a comm the front end opens is closed at once ([9.8.1](../../refs-lang/009-tools/908-jupyter-integration.md#supported-messages)).
