# 3.8. `nabion::`：NABION 資料格式

NABION（Nabi Object Notation）是以 Nabi 字面值語法寫出值的資料格式。副檔名為 `.nabion`。它的角色與 Rust 的 RON、Zig 的 ZON 相同；套件清單 `nabi.nabion` 與鎖定檔 `nabi.lock`（[refs-lang 9.10.3](../../refs-lang/009-tools/910-nabi-frontend.md#9103-nabinabion--nabilock)）都使用這個格式。

## 3.8.1. 格式

NABION 是 Nabi 運算式語法的子集。函式庫以自己的語彙分析器與遞迴下降剖析器讀取這個子集；執行時不使用編譯器的剖析器。一個檔案只保存一個值。

| 形式      | 範例                                                                     | 說明                                                      |
| --------- | ------------------------------------------------------------------------ | --------------------------------------------------------- |
| none      | `none`                                                                   |                                                           |
| bool      | `true`、`false`                                                          |                                                           |
| 整數      | `42`、`-7`、`0xff`、`0b1010`、`0o17`、`1_000_000`                        | 不加後綴                                                  |
| 浮點數    | `3.14`、`-1.5e-3`、`2E10`                                                | 不加後綴                                                  |
| char      | `'a'`、`'\n'`                                                            | 不允許 `c'..'`                                            |
| 字串      | `"text"`、原始字串、多行字串                                             | 不允許 f-string                                           |
| 串列      | `[a, b, c]`                                                              |                                                           |
| dict      | `{ "k": v, 1: w }`                                                       | 鍵是值（字串、數字等）                                    |
| 元組      | `(a, b)`、`(a,)`                                                         | `(x)` 是分組，不是元組                                    |
| struct    | `Point { x: 1, y: 2 }`、`{ x: 1, y: 2 }`、`Pair(1, 2)`、`Unit {}`        | 名稱可以省略。欄位名稱是識別字。元組結構寫成 `Name(a, b)` |
| enum 變體 | `Shape::Unit`、`Shape::Circle(1.0, at: p)`、`Shape::Rect { w: 2, h: 3 }` | 以完整路徑寫出                                            |

- 允許尾隨逗號。註解為 `//` 與 `/* */`。
- `{}` 既是空結構也是空字典（由目標型別決定）。一個 `{ .. }` 可以包含欄位（識別字鍵）或鍵（值鍵），但不能兩者都有；混用是錯誤。
- 不允許：裸識別字、運算子（只允許數字前的一元 `-`）、方法呼叫、`..`、區塊、f-string、Set 字面值（`{1, 2}`；Set 請寫成串列）、`c'..'` 字面值、泛型路徑（`List<i32>::..`），以及值之後剩下的語彙單元。這些都是會顯示 `line:col` 的錯誤。
- NaN 與無窮大沒有 NABION 表示法。輸入中的 `nan` / `inf` 會被當成裸識別字拒絕。
- NABION 的浮點數是 `f64`。超出 `f64` 範圍的浮點數字面值（`1e999`）是指出範圍的錯誤：``float `1e999` is out of range (NABION floats are f64, up to about 1.8e308)``。`nabion::parse` 與工具鏈的讀取器（`nabi.nabion`、`nabi.lock`、對 `.nabion` 檔案執行的 `nabi fmt`）遵循相同的規則。
- 值最多巢狀 256 層，最外層與最內層都計入。更深的文字是錯誤（`nesting too deep (limit 256)`），因此任何文件都不會耗盡堆疊。
- `none`、`true` 與 `false` 是值，不是欄位名稱：`{ true: 1 }` 是字典，`P { true: 1 }` 是錯誤。
- 文件中有多個錯誤時，回報最前面的一個。

> [!NOTE]
> 已知限制：工具鏈的讀取器（對 `.nabion` 檔案執行的 `nabi fmt`）不接受第一個鍵為 `none` 的字典（`{ none: 1 }`）。`std::nabion` 可以讀取。

```nabion
// config.nabion
Config {
    name: "geom",
    retries: 3,
    ratio: 0.75,
    tags: ["a", "b"],
    limits: { "cpu": 2, "mem": 512 },
    mode: Mode::Fast,
    proxy: none,
}
```

## 3.8.2. 與 Nabi 型別的對應

| NABION           | Nabi 型別                                                                |
| ---------------- | ------------------------------------------------------------------------ |
| `none`           | `T \| none` 的 `none`                                                    |
| `true` / `false` | `bool`                                                                   |
| 整數             | 所有整數型別、`int`。在預期浮點數（`f32` / `f64` / `float`）的地方也接受 |
| 浮點數           | `f32`、`f64`、`float`                                                    |
| char             | `char`                                                                   |
| 字串             | `str`                                                                    |
| 串列             | `List<T>`、`[T; N]`、`Set<T>`                                            |
| dict             | `Dict<K, V>`                                                             |
| 元組             | 1 ~ 6 個元素的元組                                                       |
| struct           | `struct`（`#[derive(Nabion)]`）                                          |
| enum 變體        | `enum`（`#[derive(Nabion)]`）                                            |
| 任意值           | `Value`                                                                  |

## 3.8.3. 讀取

`parse` 把文字讀成 `Value`。

| 輸入                    | `Value`                              |
| ----------------------- | ------------------------------------ |
| `{ ident: v, .. }`      | 無名稱的 `Struct`                    |
| `{ "k": v, .. }`、`{}`  | `Dict`                               |
| `Name { f: v }`         | 具名稱的 `Struct`                    |
| `A::B { f: v }`         | `Variant`（值在 `named` 中）         |
| `A::B(a, k: b)`、`A::B` | `Variant`（`args`、`named`）         |
| `Name(a, b)`            | 路徑只有一段的 `Variant`（元組結構） |
| 整數                    | `Int`（精確的 `int`）                |

在具型別的讀取（`from_str`、`from_value`）中，由目標型別決定如何解讀。

- 結構目標接受 `Struct`、`{}` 與 `A::B { .. }`，所以帶模組路徑的結構名稱（`geom::Point { .. }`）也會被接受。
- 寫出的名稱必須與目標相符。結構比較路徑的最後一段；enum 變體比較最後兩段。
- 型別沒有的欄位會被略過，所以格式可以新增欄位而不破壞舊的讀取器。若型別上有 `#[nabion(deny_unknown_fields)]`，這會是位於該欄位名稱處的錯誤。這適用於結構與具名變體。
- 缺少的欄位若有 `= default` 就取該預設值，型別為 `T | none` 時取 `none`，否則是錯誤（`FromNabion::from_missing`）。
- 超出目標整數型別範圍的整數值是錯誤。
- 具名變體也可以讀成 `E::V(a, k: b)`。位置引數依序填入欄位，接著是具名引數。

## 3.8.4. 正規形式

`nabion::to_str` 與 `nabi`（編輯清單或寫出 `nabi.lock` 時）輸出的正規形式如下。正規形式也就是易讀的形式，所以沒有另外的美化輸出函式。

- 縮排為 4 個空格。
- 值若能放進 100 欄就寫成一行；否則寫成多行，每個元素後面加逗號。
- 浮點數使用能讀回相同值的最短表示法（`1.0`、`1.0e300`）。沒有 NABION 形式的浮點數會以帶路徑的 `NabionError` 擲回：NaN / 無窮大（"NaN/infinity has no NABION form"），以及超出 `f64` 範圍的 `float`（"float 1.2e600 is out of range (NABION floats are f64, up to about 1.8e308)"）。
- 只有具名值的變體只有一種正規形式，即 `E::V { .. }`（`Value::Variant` 不保存形式旗標）。
- 字串與字元中的雙向控制字元（U+202A-U+202E、U+2066-U+2069）會以跳脫形式寫出（`\u{202e}`）。
- `nabion::to_str_flat` 不論寬度，都把相同的文字寫成一行。
- 讀回正規形式會得到相同的值（往返）。

`nabi fmt` 檢查 `.nabion` 檔案是否為 NABION，並且只重新縮排。它不會把檔案改寫成正規形式，所以註解與版面會保留。

## 3.8.5. 函式庫：`std::nabion`

```nabi
use std::nabion;

#[non_exhaustive]
pub enum Value {
    None,
    Bool(bool),
    Int(int),
    Float(float),
    Char(char),
    Str(str),
    List(List<Value>),
    Dict(Dict<Value, Value>),
    Tuple(List<Value>),
    Struct { name: str | none; fields: Dict<str, Value>; },
    Variant { path: str; args: List<Value>; named: Dict<str, Value>; },
}
impl Value {
    fn to_str(self) throws (NabionError) -> str;   // canonical form
    fn kind_name(self) -> str;       // kind name for error messages (below)
}                                    // + Display, Debug, PartialEq, Eq, Hash

/// `v` as a `Value` through its type's description (`core::reflect`):
/// `Inspect` structs and enums, lists, dicts, sums and primitives.
pub fn to_value_any(v: any) throws (NabionError) -> Value;
/// A value of the type `info` describes, made from `v`; a struct field
/// `v` leaves out takes its default.
pub fn from_value_any(info: core::reflect::TypeInfo, v: Value) throws (NabionError) -> any;

pub struct NabionError { .. }         // private fields (0.5.10); + Display, Debug, Error, PartialEq, Eq, Clone
impl NabionError {
    pub fn new(message: str) -> NabionError;      // a decode error with no position
    pub fn within(self, seg: str) -> NabionError; // self one level down: seg (".name", "[3]") goes in front of the path
    pub fn message(self) -> str;     // without the position Display adds
    pub fn line(self) -> u32;        // 1-based; 0 when the value did not come from text
    pub fn column(self) -> u32;      // 1-based, in code points; 0 as for line
    pub fn path(self) -> str;        // ".servers[2].port"; empty at the root
}

pub trait ToNabion { fn to_nabion(self) -> Value; }
pub trait FromNabion {
    fn from_nabion(v: Value) throws (NabionError) -> Self;
    fn from_missing() throws (NabionError) -> Self;   // default: error. none for T | none
}

pub fn parse(s: str) throws (NabionError) -> Value;
pub fn to_str<T: ToNabion>(v: T) throws (NabionError) -> str;       // canonical form
pub fn to_str_flat<T: ToNabion>(v: T) throws (NabionError) -> str;  // canonical form on one line
pub fn from_str<T: FromNabion>(s: str) throws (NabionError) -> T;
pub fn to_value<T: ToNabion>(x: T) -> Value;
pub fn from_value<T: FromNabion>(v: Value) throws (NabionError) -> T;
```

- `NabionError` 的 `Display` 在有位置時為 `line:col: msg`，否則為 `at <path>: msg`。具型別讀取產生的錯誤帶有 `.servers[1].port` 或 `.limits["cpu"]` 之類的路徑，`from_str` 會把該路徑轉換成輸入中的 `line:col`。
- `Value` 是 `#[non_exhaustive]`：標準函式庫之外的 `match` 需要 `_` 分支。
- `Value::kind_name` 是錯誤訊息中使用的種類名稱：依序為 `"none"`、`"bool"`、`"integer"`、`"float"`、`"char"`、`"string"`、`"list"`、`"dict"`、`"tuple"`、`"struct"`，`Variant` 則為 ``"variant `<path>`"``。
- `Value` 上的 `==` 與 `hash` 是結構性的。字典項目與結構欄位的比較不論順序，浮點值依同一性比較（NaN == NaN、-0.0 != 0.0）。無名稱的空結構與空字典相等。
- `Value` 上的 `Display`、`Debug`、`==` 與 `hash` 絕不觸發 panic。`Display` 不加檢查地寫出正規形式（NaN 顯示為 `nan`）；`Debug` 把它寫成一行。
- 標準實作：所有整數型別、`f32` / `f64`、`int` / `float`、`bool` / `char` / `str`、`Value`、`T | none`、`List`、`Set`、`Dict`、1 ~ 6 個元素的元組、`[T; N]`。

`@derive` 為 `#[derive(Nabion)]` 產生的程式碼會呼叫 `Fields`、`struct_args`、`variant_of`、`variant_args`、`unknown_variant` 與 `from_value_at`。它們是 `pub(pkg)`：樣板寫出的名稱在樣板所在的模組中檢查（[refs-lang 6.9.9](../../refs-lang/006-meta-system/609-template-tokens.md#展開中的名稱)），所以衍生在任何套件中都能運作，而在 `std` 之外直接使用則是錯誤。讀取器與寫入器是標準函式庫私有的。

### 分段讀寫

`from_str` 與 `to_str` 會把整個文字與值放在記憶體中。`Reader` 與 `Writer` 只佔用文件中最大一部分所需的記憶體：一百萬列的串列只需要一列的記憶體。

```nabi
pub fn from_reader<T: FromNabion, R: Read>(ref r: R) throws (NabionError) -> T;
pub fn to_writer<T: ToNabion, W: Write>(ref w: W, x: T) throws (NabionError);

#[non_exhaustive]
pub enum Group { List, Tuple, Dict, Struct(str | none), Variant(str) }

pub struct Reader<R> { .. }                                   // + Debug; Close if R is
impl<R: Read> Reader<R> {
    pub fn new(r: R) -> Reader<R>;
    pub fn set_max_value(ref self, bytes: usize);
    pub fn depth(self) -> usize;
    pub fn position(self) -> (u32, u32);
    pub fn enter(ref self) throws (NabionError) -> Group;
    pub fn more(ref self) throws (NabionError) -> bool;
    pub fn field(ref self) throws (NabionError) -> str | none;
    pub fn key<K: FromNabion>(ref self) throws (NabionError) -> K | none;
    pub fn read<T: FromNabion>(ref self) throws (NabionError) -> T;
    pub fn items<T: FromNabion>(ref self) -> Items<T, R>;     // a TryIterator over T
    pub fn skip(ref self) throws (NabionError);
    pub fn leave(ref self) throws (NabionError);
    pub fn finish(ref self) throws (NabionError);
    pub fn into_inner(self) -> R;
}

pub struct Writer<W> { .. }                                   // + Debug; Close if W is
impl<W: Write> Writer<W> {
    pub fn new(w: W) -> Writer<W>;
    pub fn write<T: ToNabion>(ref self, x: T) throws (NabionError);
    pub fn list(ref self) throws (NabionError);
    pub fn dict(ref self) throws (NabionError);
    pub fn structure(ref self, name: str = "") throws (NabionError);
    pub fn variant(ref self, path: str) throws (NabionError);
    pub fn field(ref self, name: str) throws (NabionError);
    pub fn key<K: ToNabion>(ref self, k: K) throws (NabionError);
    pub fn end(ref self) throws (NabionError);
    pub fn finish(ref self) throws (NabionError);
    pub fn into_inner(self) -> W;
}
```

```nabi
using r = nabion::Reader::new(try fs::open("table.nabion"));
_ = try r.enter();                                 // Table { version: 1, rows: [ .. ] }
while let name: str = try r.field() {
    if name != "rows" { continue; }                // passed unread
    try for row in r.items::<Row>() { add(row); }
}
try r.leave();
try r.finish();
```

- `Reader` 與 `Writer` 和 `io::BufReader`、`io::BufWriter` 一樣擁有自己的串流，分塊讀寫，並在關閉自身時一併關閉它。`str` 透過 `io::Cursor::new(s)` 讀取。`from_reader` 與 `to_writer` 借用串流，整體處理一份文件。
- `enter` 進入接下來的群組並說明其種類；`E::V(..)`、`E::V { .. }` 與 `Name(..)` 是 `Variant`。`more` 前進到串列或元組的下一項以及變體的下一個位置值，`field` 前進到下一個欄位，`key` 前進到字典的下一個鍵。接著以 `read` 整體讀取該值，或以 `skip` 略過；不處理的值會被略過。`leave` 略過群組中剩下的部分並離開該群組。如果後面除了註解還有內容，`finish` 就是錯誤。
- `items` 進入接下來的串列，逐項讀取，並在最後一項之後離開。它是 reader 的作用域檢視（[2.23.1](../200-core/223-io.md#2231-read)）；提前結束的迴圈仍在串列之中。
- 被略過的部分只檢查括號、引號與註解。
- 錯誤帶有以整份文件為準的 `line:col` 與路徑。發生解碼錯誤（是 NABION，但不是 `T`）之後，可以從下一項繼續讀取。
- `set_max_value` 限制一次 `read` 接受的文字大小，用於來自他人的文件。不設定則沒有限制。
- `Writer` 寫出正規形式，但以 `list`、`dict`、`structure` 或 `variant` 開啟的群組即使能放進一行，也是每項一行；空群組是 `[]`、`{}` 或 `Name {}`。不能作為名稱的名稱、沒有 NABION 表示法的浮點數，以及超過上限的巢狀都是錯誤。
- 對於 `AsyncRead` 或 `AsyncWrite` 的串流，需要等待串流的方法有 `_async` 形式：`Reader` 有 `enter_async`、`more_async`、`field_async`、`key_async`、`read_async`、`skip_async`、`leave_async`、`finish_async` 與 `items_async`（一個 `TryStream`：`try for await row in r.items_async::<Row>()`），`Writer` 有 `write_async`、`end_async` 與 `finish_async`，它的其他方法從不等待。`from_reader_async` 與 `to_writer_async` 整體處理一份文件。因串流而失敗的 `Reader` 呼叫可以重新呼叫，並從原處繼續；失敗的 `skip` 可能已經略過了一部分，此時只能以 `skip` 或 `leave` 繼續。
- `NabionError::io_kind(self) -> IoErrorKind | none` 在串流失敗時是該 I/O 錯誤的種類，文件本身有誤時是 `none`。
- 順序不對的呼叫（沒有下一個值時 `read`、在串列中 `field`、沒有開啟的群組時 `end`）是程式的錯誤，會 panic。

### `#[derive(Nabion)]`

為結構與 enum（包括泛型的）同時實作 `ToNabion` 與 `FromNabion`。

| 定義           | 寫出的形式      |
| -------------- | --------------- |
| 具名欄位的結構 | `Name { f: v }` |
| 元組結構       | `Name(a, b)`    |
| 單元結構       | `Name {}`       |
| 單元變體       | `E::V`          |
| 元組變體       | `E::V(a)`       |
| 具名變體       | `E::V { f: v }` |

缺少的欄位使用該欄位的 `= default`（3.8.3）。`#[nabion(..)]` 接受以下的鍵，以逗號分隔；拼錯的鍵或寫錯位置的鍵是列出有效鍵的錯誤。

| 位置             | 鍵                    | 意義                                                                     |
| ---------------- | --------------------- | ------------------------------------------------------------------------ |
| 型別、變體、欄位 | `rename = "x"`        | 寫成 `x`，讀取時也以 `x` 取代原本的名稱                                  |
| 變體、欄位       | `alias = "x"`         | 也可以讀成 `x`，方便格式更改名稱                                         |
| 欄位             | `skip`                | 不寫出，讀取時也不是格式的欄位：其值是 `= default`，或其型別的 `Default` |
| 欄位             | `omit_none`           | 為 `none` 時不寫入文字                                                   |
| 型別             | `deny_unknown_fields` | 型別沒有的欄位是錯誤（3.8.3）                                            |

```nabi
#[derive(Nabion)]
#[nabion(rename = "Service")]
struct Config {
    #[nabion(rename = "maxRetries", alias = "retries")]
    max_retries: i32 = 3;
    #[nabion(omit_none)]
    proxy: str | none;
    #[nabion(skip)]
    cache: List<i32>;
}
// Service { maxRetries: 3 }
```

- 錯誤以文字中的名稱指稱欄位或變體。同時以名稱與別名給出的欄位算是給出兩次。
- 如果 `rename` 不能作為名稱（`"content-type"`），`to_str` 會擲出錯誤：這樣的文字無法讀回。
- 這些鍵屬於衍生：`to_value_any` 與 `from_value_any` 依據型別的描述，使用其原本的名稱。

衍生是以元語彙單元 `@Self.name`、`@Self.is_unit` / `is_tuple` / `is_named`、`@field.has_default` / `@field.default`、`@Self.derive_key`、`@variant.derive_key` 與 `@derive_attr` 建構的（[refs-lang 6.9](../../refs-lang/006-meta-system/609-template-tokens.md)）。

```nabi
#[derive(Nabion)]
struct Server { host: str; port: u16 = 80; tls: bool | none; }

#[derive(Nabion)]
struct Config { name: str; servers: List<Server>; limits: Dict<str, i32>; }

let cfg: Config = try nabion::from_str(text);   // errors are "line:col: msg"
print(try nabion::to_str(cfg));
```

### 限制

- `Dict` / `Set` 依插入順序寫出，與迭代順序相同（2.9）。
- 無法讀取 `[T; 0]`。
- 元組最多 6 個元素。
- 工具鏈的讀取器不接受第一個鍵為 `none` 的字典（3.8.1）。

## 3.8.6. 與其他格式的比較

| 格式   | struct 表示法       | 說明                           |
| ------ | ------------------- | ------------------------------ |
| RON    | `Name(field: v)`    | 與 Rust 不同的專用語法         |
| ZON    | `.{ .name = "x" }`  | Zig 的匿名結構字面值           |
| NABION | `Name { field: v }` | 直接使用 Nabi 本身的字面值語法 |

NABION 沒有另加語法，而是直接使用 Nabi 字面值，所以寫在原始碼中的值與寫在檔案中的值看起來一樣。
