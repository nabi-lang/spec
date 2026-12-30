# 3.8. `nabion::`：NABION 数据格式

NABION（Nabi Object Notation）是用 Nabi 字面量语法书写值的数据格式。文件扩展名是 `.nabion`。它的作用与 Rust 的 RON 和 Zig 的 ZON 相同；包清单 `nabi.nabion` 和锁文件 `nabi.lock`（[refs-lang 9.10.3](../../refs-lang/009-tools/910-nabi-frontend.md#9103-nabinabion--nabilock)）都使用这种格式。

## 3.8.1. 格式

NABION 是 Nabi 表达式语法的一个子集。库用自己针对该子集的词法分析器和递归下降解析器读取它；运行时不使用编译器的解析器。一个文件保存一个值。

| 形式      | 示例                                                                     | 说明                                                      |
| --------- | ------------------------------------------------------------------------ | --------------------------------------------------------- |
| none      | `none`                                                                   |                                                           |
| bool      | `true`、`false`                                                          |                                                           |
| 整数      | `42`、`-7`、`0xff`、`0b1010`、`0o17`、`1_000_000`                        | 无后缀                                                    |
| 浮点数    | `3.14`、`-1.5e-3`、`2E10`                                                | 无后缀                                                    |
| char      | `'a'`、`'\n'`                                                            | 不允许 `c'..'`                                            |
| 字符串    | `"text"`、原始字符串、多行字符串                                         | 不允许 f-string                                           |
| 列表      | `[a, b, c]`                                                              |                                                           |
| dict      | `{ "k": v, 1: w }`                                                       | 键是值（字符串、数字等）                                  |
| 元组      | `(a, b)`、`(a,)`                                                         | `(x)` 是分组，不是元组                                    |
| struct    | `Point { x: 1, y: 2 }`、`{ x: 1, y: 2 }`、`Pair(1, 2)`、`Unit {}`        | 名称可以省略。字段名是标识符。元组结构体写作 `Name(a, b)` |
| enum 变体 | `Shape::Unit`、`Shape::Circle(1.0, at: p)`、`Shape::Rect { w: 2, h: 3 }` | 用完整路径书写                                            |

- 允许尾随逗号。注释为 `//` 和 `/* */`。
- `{}` 既是空结构体也是空 dict（由目标类型决定）。一个 `{ .. }` 中可以全是字段（标识符键）或全是键（值键），但不能两者兼有；混用是错误。
- 不允许：裸标识符、运算符（只允许数字前的一元 `-`）、方法调用、`..`、块、f-string、Set 字面量（`{1, 2}`；Set 要写成列表）、`c'..'` 字面量、泛型路径（`List<i32>::..`），以及值之后剩余的词法单元。这些都是错误，错误会显示 `line:col`。
- NaN 和无穷大没有 NABION 写法。输入中的 `nan` / `inf` 会作为裸标识符被拒绝。
- NABION 浮点数是 `f64`。超出 `f64` 范围的浮点字面量（`1e999`）是错误，错误会写出范围：``float `1e999` is out of range (NABION floats are f64, up to about 1.8e308)``。`nabion::parse` 和工具链的读取器（`nabi.nabion`、`nabi.lock`、对 `.nabion` 文件运行 `nabi fmt`）遵循同一规则。
- 值最多嵌套 256 层，最外层和最内层都计入。更深的文本是错误（`nesting too deep (limit 256)`），因此任何文档都不会耗尽栈。
- `none`、`true` 和 `false` 是值，不是字段名：`{ true: 1 }` 是 dict，`P { true: 1 }` 是错误。
- 文档中有多个错误时，报告最靠前的一个。

> [!NOTE]
> 已知限制：工具链的读取器（对 `.nabion` 文件运行 `nabi fmt`）不接受第一个键为 `none` 的 dict（`{ none: 1 }`）。`std::nabion` 可以读取。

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

## 3.8.2. 与 Nabi 类型的对应

| NABION           | Nabi 类型                                                                |
| ---------------- | ------------------------------------------------------------------------ |
| `none`           | `T \| none` 的 `none`                                                    |
| `true` / `false` | `bool`                                                                   |
| 整数             | 所有整数类型、`int`。在期望浮点数的地方（`f32` / `f64` / `float`）也接受 |
| 浮点数           | `f32`、`f64`、`float`                                                    |
| char             | `char`                                                                   |
| 字符串           | `str`                                                                    |
| 列表             | `List<T>`、`[T; N]`、`Set<T>`                                            |
| dict             | `Dict<K, V>`                                                             |
| 元组             | 1 ~ 6 个元素的元组                                                       |
| struct           | `struct`（`#[derive(Nabion)]`）                                          |
| enum 变体        | `enum`（`#[derive(Nabion)]`）                                            |
| 任意值           | `Value`                                                                  |

## 3.8.3. 读取

`parse` 把文本读成 `Value`。

| 输入                    | `Value`                            |
| ----------------------- | ---------------------------------- |
| `{ ident: v, .. }`      | 无名 `Struct`                      |
| `{ "k": v, .. }`、`{}`  | `Dict`                             |
| `Name { f: v }`         | 具名 `Struct`                      |
| `A::B { f: v }`         | `Variant`（值在 `named` 中）       |
| `A::B(a, k: b)`、`A::B` | `Variant`（`args`、`named`）       |
| `Name(a, b)`            | 单段路径的 `Variant`（元组结构体） |
| 整数                    | `Int`（精确的 `int`）              |

在带类型的读取（`from_str`、`from_value`）中，由目标类型决定如何解释。

- 结构体目标接受 `Struct`、`{}` 和 `A::B { .. }`，所以带模块路径的结构体名（`geom::Point { .. }`）也被接受。
- 写出的名称必须与目标匹配。结构体比较路径的最后一段；枚举变体比较最后两段。
- 类型中没有的字段会被跳过，所以格式可以增加字段而不破坏旧的读取方。类型上带有 `#[nabion(deny_unknown_fields)]` 时，这是在该字段名位置报告的错误。这适用于结构体和具名变体。
- 缺失的字段如果有 `= default` 就取该默认值，类型为 `T | none` 时取 `none`，否则是错误（`FromNabion::from_missing`）。
- 超出目标整数类型范围的整数值是错误。
- 具名变体也可以写成 `E::V(a, k: b)` 来读取。位置参数按顺序填充字段，之后是具名参数。

## 3.8.4. 规范形式

`nabion::to_str` 和 `nabi`（编辑清单或写出 `nabi.lock` 时）输出的规范形式如下。规范形式同时也是可读形式，所以没有单独的美化函数。

- 缩进为 4 个空格。
- 值能在 100 列以内写下时写成一行；否则写成多行，每个元素后带逗号。
- 浮点数使用能读回同一值的最短写法（`1.0`、`1.0e300`）。没有 NABION 形式的浮点数会作为带路径的 `NabionError` 抛出：NaN / 无穷大（“NaN/infinity has no NABION form”），以及超出 `f64` 范围的 `float`（“float 1.2e600 is out of range (NABION floats are f64, up to about 1.8e308)”）。
- 只有具名值的变体只有一种规范形式 `E::V { .. }`（`Value::Variant` 不保存形式标志）。
- 字符串和 char 中的双向控制字符（U+202A-U+202E、U+2066-U+2069）以转义形式写出（`\u{202e}`）。
- `nabion::to_str_flat` 不论宽度如何，都把同样的文本写成一行。
- 把规范形式读回会得到同一个值（往返）。

`nabi fmt` 检查 `.nabion` 文件是否为 NABION，并且只重新缩进。它不会把文件改写成规范形式，所以注释和排版得以保留。

## 3.8.5. 库：`std::nabion`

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

- 有位置时，`NabionError` 的 `Display` 是 `line:col: msg`，否则是 `at <path>: msg`。带类型读取的错误带有 `.servers[1].port` 或 `.limits["cpu"]` 这样的路径，`from_str` 会把该路径转换为输入中的 `line:col`。
- `Value` 是 `#[non_exhaustive]` 的：标准库之外的 `match` 需要一个 `_` 分支。
- `Value::kind_name` 是错误消息中使用的种类名称，依次为 `"none"`、`"bool"`、`"integer"`、`"float"`、`"char"`、`"string"`、`"list"`、`"dict"`、`"tuple"`、`"struct"`，`Variant` 则为 ``"variant `<path>`"``。
- `Value` 上的 `==` 和 `hash` 是结构性的。dict 条目和结构体字段的比较与顺序无关，浮点值按同一性比较（NaN == NaN，-0.0 != 0.0）。无名空结构体与空 dict 相等。
- `Value` 上的 `Display`、`Debug`、`==` 和 `hash` 从不触发 panic。`Display` 不做检查地写出规范形式（NaN 显示为 `nan`）；`Debug` 把它写成一行。
- 标准实现：所有整数类型、`f32` / `f64`、`int` / `float`、`bool` / `char` / `str`、`Value`、`T | none`、`List`、`Set`、`Dict`、1 ~ 6 个元素的元组、`[T; N]`。

`@derive` 为 `#[derive(Nabion)]` 生成的代码调用 `Fields`、`struct_args`、`variant_of`、`variant_args`、`unknown_variant` 和 `from_value_at`。它们是 `pub(pkg)` 的：模板写出的名称在模板所在的模块中检查（[refs-lang 6.9.9](../../refs-lang/006-meta-system/609-template-tokens.md#展开中的名字)），所以 derive 在任何包中都能工作，而在 `std` 之外直接使用它们是错误。读取器和写入器是标准库私有的。

### 分段读写

`from_str` 和 `to_str` 会把整个文本和值放在内存中。`Reader` 和 `Writer` 只占用文档中最大一部分所需的内存：一百万行的列表只需要一行的内存。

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

- `Reader` 和 `Writer` 与 `io::BufReader`、`io::BufWriter` 一样拥有自己的流，分块读写，并与自身一起关闭它。`str` 通过 `io::Cursor::new(s)` 读取。`from_reader` 和 `to_writer` 借用流，整体处理一个文档。
- `enter` 进入接下来的组并说明其种类；`E::V(..)`、`E::V { .. }` 和 `Name(..)` 是 `Variant`。`more` 前进到列表或元组的下一项以及变体的下一个位置值，`field` 前进到下一个字段，`key` 前进到 dict 的下一个键。然后用 `read` 整体读取该值，或用 `skip` 跳过；不处理的值会被跳过。`leave` 跳过组中剩余的部分并离开该组。如果后面除注释外还有内容，`finish` 就是错误。
- `items` 进入接下来的列表，逐项读取，并在最后一项之后离开。它是 reader 的作用域视图（[2.23.1](../200-core/223-io.md#2231-read)）；提前结束的循环仍在列表之中。
- 被跳过的部分只检查括号、引号和注释。
- 错误带有以整个文档为准的 `line:col` 和路径。发生解码错误（是 NABION，但不是 `T`）之后，可以从下一项继续读取。
- `set_max_value` 限制一次 `read` 接受的文本大小，用于来自他人的文档。不设置则没有限制。
- `Writer` 写出规范形式，但用 `list`、`dict`、`structure` 或 `variant` 打开的组即使能放进一行，也是每项一行；空组是 `[]`、`{}` 或 `Name {}`。不能作为名称的名称、没有 NABION 写法的浮点数，以及超过上限的嵌套都是错误。
- 对于 `AsyncRead` 或 `AsyncWrite` 的流，需要等待流的方法有 `_async` 形式：`Reader` 有 `enter_async`、`more_async`、`field_async`、`key_async`、`read_async`、`skip_async`、`leave_async`、`finish_async` 和 `items_async`（一个 `TryStream`：`try for await row in r.items_async::<Row>()`），`Writer` 有 `write_async`、`end_async` 和 `finish_async`，它的其他方法从不等待。`from_reader_async` 和 `to_writer_async` 整体处理一个文档。因流而失败的 `Reader` 调用可以重新调用，并从原处继续；失败的 `skip` 可能已经跳过了一部分，此时只能用 `skip` 或 `leave` 继续。
- `NabionError::io_kind(self) -> IoErrorKind | none` 在流失败时是该 I/O 错误的种类，文档本身有误时是 `none`。
- 顺序不对的调用（没有下一个值时 `read`、在列表中 `field`、没有打开的组时 `end`）是程序的错误，会 panic。

### `#[derive(Nabion)]`

为结构体和枚举（包括泛型的）同时实现 `ToNabion` 和 `FromNabion`。

| 定义               | 书写形式        |
| ------------------ | --------------- |
| 带具名字段的结构体 | `Name { f: v }` |
| 元组结构体         | `Name(a, b)`    |
| 单元结构体         | `Name {}`       |
| 单元变体           | `E::V`          |
| 元组变体           | `E::V(a)`       |
| 具名变体           | `E::V { f: v }` |

字段的 `= default` 用于缺失的字段（3.8.3）。`#[nabion(..)]` 接受以下键，用逗号分隔；拼错的键或写错位置的键是错误，错误会列出有效的键。

| 位置             | 键                    | 含义                                                                     |
| ---------------- | --------------------- | ------------------------------------------------------------------------ |
| 类型、变体、字段 | `rename = "x"`        | 写作 `x`，读取时也用 `x` 代替原来的名称                                  |
| 变体、字段       | `alias = "x"`         | 也可以读作 `x`，便于格式更改名称                                         |
| 字段             | `skip`                | 不写出，读取时也不是格式的字段：其值是 `= default`，或其类型的 `Default` |
| 字段             | `omit_none`           | 为 `none` 时不写入文本                                                   |
| 类型             | `deny_unknown_fields` | 类型中没有的字段是错误（3.8.3）                                          |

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

- 错误使用文本中的名称来指代字段或变体。同时以名称和别名给出的字段算作给出两次。
- 如果 `rename` 不能作为名称（`"content-type"`），`to_str` 会抛出错误：这样的文本无法读回。
- 这些键属于 derive：`to_value_any` 和 `from_value_any` 依据类型的描述，使用其原来的名称。

derive 用元记号 `@Self.name`、`@Self.is_unit` / `is_tuple` / `is_named`、`@field.has_default` / `@field.default`、`@Self.derive_key`、`@variant.derive_key` 和 `@derive_attr` 构建（[refs-lang 6.9](../../refs-lang/006-meta-system/609-template-tokens.md)）。

```nabi
#[derive(Nabion)]
struct Server { host: str; port: u16 = 80; tls: bool | none; }

#[derive(Nabion)]
struct Config { name: str; servers: List<Server>; limits: Dict<str, i32>; }

let cfg: Config = try nabion::from_str(text);   // errors are "line:col: msg"
print(try nabion::to_str(cfg));
```

### 限制

- `Dict` / `Set` 按插入顺序写出，与迭代顺序相同（2.9）。
- 无法读取 `[T; 0]`。
- 元组最多 6 个元素。
- 工具链的读取器不接受第一个键为 `none` 的 dict（3.8.1）。

## 3.8.6. 与其他格式的比较

| 格式   | struct 写法         | 说明                           |
| ------ | ------------------- | ------------------------------ |
| RON    | `Name(field: v)`    | 与 Rust 不同的专用语法         |
| ZON    | `.{ .name = "x" }`  | Zig 的匿名结构体字面量         |
| NABION | `Name { field: v }` | 原样使用 Nabi 自己的字面量语法 |

NABION 不增加单独的语法，直接使用 Nabi 字面量，所以写在源代码中的值和写在文件中的值看起来一样。
