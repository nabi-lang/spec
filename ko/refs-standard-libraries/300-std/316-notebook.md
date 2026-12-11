# 3.16. `notebook::`: 노트북의 표시 갱신과 comm

`std::notebook`은 `nabi jupyter`([refs-lang 9.8](../../refs-lang/009-tools/908-jupyter-integration.md)) 아래에서 셀이 보는 노트북 프런트엔드의 부분입니다. 셀이 나중에 바꾸는 출력과, 세션과 프런트엔드가 주고받는 메시지인 comm(Jupyter의 `comm_open` / `comm_msg` / `comm_close` 메시지)을 다룹니다. comm 데이터는 텍스트로 쓴 JSON 객체입니다. 노트북 밖(터미널 REPL, 프로그램)에서는 `show`가 `display`([2.10](../200-core/210-fmt.md))와 같고 나머지는 아무 일도 하지 않습니다.

```nabi
// std::notebook
pub fn show<T: RichDisplay>(id: str, x: T);
pub fn update<T: RichDisplay>(id: str, x: T);

pub fn open(target: str, data: str = "{}") -> Comm;

pub struct Comm {
    pub id: str;                // comm_id. 비어 있으면 comm이 없음
}
impl Comm {
    pub fn send(self, data: str);
    pub fn recv(self) -> str | none;
    pub fn close(self, data: str = "{}");
}
```

## 3.16.1. `show` / `update`

`show(id, x)`는 `display(x)`처럼 `x`를 `RichDisplay` 렌더링으로 보여 주되, 표시 id가 `id`인 출력으로 보여 줍니다(`transient.display_id`가 있는 `display_data`). `update(id, x)`는 그 id로 보여 준 출력을 노트북 어디에 있든, 앞 셀의 것까지 모두 `x`의 렌더링으로 바꿉니다(`update_display_data`). id는 셀이 정합니다. 아무것도 보여 주지 않은 id를 갱신하면 아무것도 바뀌지 않습니다.

```nabi
use std::notebook;

notebook::show("progress", Bar { done: 0 });
for i in 1..=10 {
    step(i);
    notebook::update("progress", Bar { done: i });
}
```

## 3.16.2. `open` / `Comm`

`open(target, data)`는 프런트엔드의 `target` 처리기로 comm을 열고(`data`를 담은 `comm_open`) 그 comm을 돌려줍니다. `target` 처리기가 없는 프런트엔드는 곧바로 닫습니다. comm은 어느 한쪽이 닫을 때까지 셀을 넘어 열려 있습니다. `Comm`은 바인딩이 간직하는 보통 값입니다.

- `send(data)`는 `data`를 프런트엔드에 보냅니다(`comm_msg`).
- `recv()`는 프런트엔드가 그 comm으로 보낸 메시지 가운데 아직 어떤 `recv`도 가져가지 않은 가장 오래된 것의 `data`를 JSON 텍스트로 돌려주고, 그런 메시지가 없거나 comm이 닫혔으면 `none`을 돌려줍니다. 기다리지 않습니다. 메시지를 기다리는 셀은 반복문에서 부릅니다. 메시지는 도착하는 대로 받으므로, 실행 중인 셀도 실행 중에 온 메시지를 받습니다.
- `close(data)`는 comm을 닫습니다(`comm_close`). 그 뒤의 호출은 아무 일도 하지 않습니다.

JSON 객체가 아닌 `data`는 보내지 않습니다. 셀의 stderr에 ``error: std::notebook: the data of `<op>` is not a JSON object: <data>``가 가고, `open`은 `id`가 빈 `Comm`을 돌려줍니다. 그런 `Comm`에서는, 노트북 밖의 `Comm`과 마찬가지로 모든 메서드가 아무 일도 하지 않고 `recv`는 `none`을 돌려줍니다.

```nabi
use std::notebook;

// 프런트엔드가 `counter` 처리기를 등록해 두었습니다.
let c = notebook::open("counter", data: "{\"start\": 1}");
c.send("{\"n\": 2}");
let answer = c.recv() ?? "{}";
c.close();
```

커널 자신에게는 comm target이 없습니다. 프런트엔드가 여는 comm은 곧바로 닫힙니다([9.8.1](../../refs-lang/009-tools/908-jupyter-integration.md#지원하는-메시지)).
