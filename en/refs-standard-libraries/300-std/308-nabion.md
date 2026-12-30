# 3.8. `nabion::` - the NABION data format

NABION (Nabi Object Notation) is a data format that writes values in Nabi's literal syntax. The file extension is `.nabion`. It fills the same role as Rust's RON and Zig's ZON; the package manifest `nabi.nabion` and the lockfile `nabi.lock` ([refs-lang 9.10.3](../../refs-lang/009-tools/910-nabi-frontend.md#9103-nabinabion--nabilock)) use this format.

## 3.8.1. Format

NABION is a subset of Nabi expression syntax. The library reads it with its own lexer and recursive-descent parser over that subset; the compiler's parser is not used at run time. One file holds one value.

| Form         | Example                                                                  | Notes                                                                             |
| ------------ | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------- |
| none         | `none`                                                                   |                                                                                   |
| bool         | `true`, `false`                                                          |                                                                                   |
| Integer      | `42`, `-7`, `0xff`, `0b1010`, `0o17`, `1_000_000`                        | No suffix                                                                         |
| Float        | `3.14`, `-1.5e-3`, `2E10`                                                | No suffix                                                                         |
| char         | `'a'`, `'\n'`                                                            | `c'..'` not allowed                                                               |
| String       | `"text"`, raw strings, multi-line strings                                | f-strings not allowed                                                             |
| List         | `[a, b, c]`                                                              |                                                                                   |
| dict         | `{ "k": v, 1: w }`                                                       | Keys are values (strings, numbers, etc.)                                          |
| Tuple        | `(a, b)`, `(a,)`                                                         | `(x)` is grouping, not a tuple                                                    |
| struct       | `Point { x: 1, y: 2 }`, `{ x: 1, y: 2 }`, `Pair(1, 2)`, `Unit {}`        | The name is optional. Field names are identifiers. Tuple structs are `Name(a, b)` |
| enum variant | `Shape::Unit`, `Shape::Circle(1.0, at: p)`, `Shape::Rect { w: 2, h: 3 }` | Written with the full path                                                        |

- A trailing comma is allowed. Comments are `//` and `/* */`.
- `{}` is both an empty struct and an empty dict (the target type decides). A single `{ .. }` may contain either fields (identifier keys) or keys (value keys), not both; mixing them is an error.
- Not allowed: bare identifiers, operators (only unary `-` before a number is allowed), method calls, `..`, blocks, f-strings, Set literals (`{1, 2}`; write a Set as a list), `c'..'` literals, generic paths (`List<i32>::..`), and tokens left after the value. All are errors showing `line:col`.
- NaN and infinity have no NABION notation. `nan` / `inf` in the input are rejected as bare identifiers.
- NABION floats are `f64`. A float literal past the `f64` range (`1e999`) is an error naming the range: ``float `1e999` is out of range (NABION floats are f64, up to about 1.8e308)``. `nabion::parse` and the toolchain's reader (`nabi.nabion`, `nabi.lock`, `nabi fmt` on a `.nabion` file) follow the same rule.
- Values nest at most 256 deep, the outermost and the innermost counted. Deeper text is an error (`nesting too deep (limit 256)`), so no document can exhaust the stack.
- `none`, `true` and `false` are values, never field names: `{ true: 1 }` is a dict, and `P { true: 1 }` is an error.
- Of several errors in a document, the first is reported.

> [!NOTE]
> Known limitation: the toolchain's reader (`nabi fmt` on a `.nabion` file) does not take a dict whose first key is `none` (`{ none: 1 }`). `std::nabion` reads it.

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

## 3.8.2. Correspondence with Nabi types

| NABION           | Nabi type                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------- |
| `none`           | `none` of `T \| none`                                                                        |
| `true` / `false` | `bool`                                                                                       |
| Integer          | Every integer type, `int`. Also accepted where a float is expected (`f32` / `f64` / `float`) |
| Float            | `f32`, `f64`, `float`                                                                        |
| char             | `char`                                                                                       |
| String           | `str`                                                                                        |
| List             | `List<T>`, `[T; N]`, `Set<T>`                                                                |
| dict             | `Dict<K, V>`                                                                                 |
| Tuple            | Tuples of 1 ~ 6 elements                                                                     |
| struct           | `struct` (`#[derive(Nabion)]`)                                                               |
| enum variant     | `enum` (`#[derive(Nabion)]`)                                                                 |
| Any value        | `Value`                                                                                      |

## 3.8.3. Reading

`parse` reads text into a `Value`.

| Input                   | `Value`                                             |
| ----------------------- | --------------------------------------------------- |
| `{ ident: v, .. }`      | Unnamed `Struct`                                    |
| `{ "k": v, .. }`, `{}`  | `Dict`                                              |
| `Name { f: v }`         | Named `Struct`                                      |
| `A::B { f: v }`         | `Variant` (values in `named`)                       |
| `A::B(a, k: b)`, `A::B` | `Variant` (`args`, `named`)                         |
| `Name(a, b)`            | `Variant` with a single-segment path (tuple struct) |
| Integer                 | `Int` (exact `int`)                                 |

In typed reads (`from_str`, `from_value`), the target type determines the interpretation.

- A struct target accepts `Struct`, `{}` and `A::B { .. }`, so struct names with a module path (`geom::Point { .. }`) are accepted too.
- A written name must match the target. For structs, the last path segment is compared; for enum variants, the last two segments.
- A field the type does not have is skipped, so a format can add fields without breaking older readers. With `#[nabion(deny_unknown_fields)]` on the type it is an error at the position of that field name. This applies to structs and to named variants.
- A missing field takes the field's `= default` if it has one, `none` if its type is `T | none`, and is an error otherwise (`FromNabion::from_missing`).
- An integer value outside the range of the target integer type is an error.
- Named variants can also be read as `E::V(a, k: b)`. Positional arguments fill the fields in order, followed by named arguments.

## 3.8.4. Canonical form

The canonical form emitted by `nabion::to_str` and by `nabi` (when editing the manifest or writing `nabi.lock`) is as follows. The canonical form is also the readable form, so there is no separate pretty function.

- Indentation is 4 spaces.
- A value is written on one line if it fits within 100 columns; otherwise on multiple lines with a comma after each element.
- Floats use the shortest notation that reads back to the same value (`1.0`, `1.0e300`). A float with no NABION form is thrown as a `NabionError` with its path: NaN / infinity ("NaN/infinity has no NABION form") and a `float` past the `f64` range ("float 1.2e600 is out of range (NABION floats are f64, up to about 1.8e308)").
- A variant with only named values has one canonical form, `E::V { .. }` (`Value::Variant` keeps no form flag).
- Bidi controls (U+202A-U+202E, U+2066-U+2069) in strings and chars are written escaped (`\u{202e}`).
- `nabion::to_str_flat` writes the same text on one line, whatever its width.
- Reading the canonical form back yields the same value (round-trip).

`nabi fmt` checks that a `.nabion` file is NABION and only re-indents it. It does not rewrite it into canonical form, so comments and layout are preserved.

## 3.8.5. Library: `std::nabion`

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

- `Display` of `NabionError` is `line:col: msg` if there is a position, otherwise `at <path>: msg`. Errors from typed reads carry paths such as `.servers[1].port` or `.limits["cpu"]`, and `from_str` converts that path to the `line:col` of the input.
- `Value` is `#[non_exhaustive]`: a `match` outside the standard library needs a `_` arm.
- `Value::kind_name` is the kind name used in error messages: in order, `"none"`, `"bool"`, `"integer"`, `"float"`, `"char"`, `"string"`, `"list"`, `"dict"`, `"tuple"`, `"struct"`, and for `Variant` ``"variant `<path>`"``.
- `==` and `hash` on `Value` are structural. Dict entries and struct fields are compared regardless of order, and floating-point values are compared by identity (NaN == NaN, -0.0 != 0.0). An unnamed empty struct and an empty dict are equal.
- `Display`, `Debug`, `==` and `hash` on `Value` never panic. `Display` writes the canonical form unchecked (a NaN shows as `nan`); `Debug` writes it on one line.
- Standard implementations: every integer type, `f32` / `f64`, `int` / `float`, `bool` / `char` / `str`, `Value`, `T | none`, `List`, `Set`, `Dict`, tuples of 1 ~ 6 elements, `[T; N]`.

The code `@derive` generates for `#[derive(Nabion)]` calls `Fields`, `struct_args`, `variant_of`, `variant_args`, `unknown_variant` and `from_value_at`. They are `pub(pkg)`: names a template writes are checked in the template's module ([refs-lang 6.9.9](../../refs-lang/006-meta-system/609-template-tokens.md#names-in-an-expansion)), so the derive works in any package, and a direct use outside `std` is an error. The reader and writer are private to the standard library.

### Reading and writing a part at a time

`from_str` and `to_str` hold the whole text and value. `Reader` and `Writer` take the memory of a document's largest part: a list of a million rows needs one row's.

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

- `Reader` and `Writer` own their stream, read and write it in chunks, and close it with themselves, as `io::BufReader` and `io::BufWriter` do. A `str` is read through `io::Cursor::new(s)`. `from_reader` and `to_writer` borrow the stream and take a document whole.
- `enter` goes into the group that comes next and says which it is; `E::V(..)`, `E::V { .. }` and `Name(..)` are a `Variant`. `more` goes to the next item of a list or tuple and the next positional value of a variant, `field` to the next field, `key` to the next dict key. Then `read` reads the value whole or `skip` passes it; one left alone is skipped. `leave` passes what is left of the group and goes out of it. `finish` is an error if anything but comments follows.
- `items` enters the list that comes next, reads each item, and leaves it after the last. It is a scoped view of the reader ([2.23.1](../200-core/223-io.md#2231-read)); a loop that ends early is still in the list.
- What is skipped is only checked for its brackets, quotes and comments.
- Errors have the `line:col` and path of the whole document. After a decode error (NABION, but not a `T`) reading goes on with the next item.
- `set_max_value` limits the text one `read` takes, for documents from others. There is no limit unless it is set.
- `Writer` writes the canonical form, but a group opened with `list`, `dict`, `structure` or `variant` has a line for each item even when it would fit in one; an empty one is `[]`, `{}` or `Name {}`. A name that is not one, a float without a NABION form and nesting past the limit are errors.
- Over a stream that is `AsyncRead` or `AsyncWrite`, what waits for it has an `_async` form: `enter_async`, `more_async`, `field_async`, `key_async`, `read_async`, `skip_async`, `leave_async`, `finish_async` and `items_async` (a `TryStream`: `try for await row in r.items_async::<Row>()`) of `Reader`, and `write_async`, `end_async` and `finish_async` of `Writer`, whose other methods never wait. `from_reader_async` and `to_writer_async` take a document whole. After a call of `Reader` fails for the stream it may be made again, and goes on from where it was; a failed `skip` may have got part of the way, and only `skip` or `leave` goes on from there.
- `NabionError::io_kind(self) -> IoErrorKind | none` is the kind of the I/O error when the stream failed, and `none` when the document is wrong.
- A call out of order (`read` with no value next, `field` in a list, `end` with nothing open) is a mistake in the program and panics.

### `#[derive(Nabion)]`

Implements both `ToNabion` and `FromNabion` for structs and enums (including generic ones).

| Definition               | Written form    |
| ------------------------ | --------------- |
| Struct with named fields | `Name { f: v }` |
| Tuple struct             | `Name(a, b)`    |
| Unit struct              | `Name {}`       |
| Unit variant             | `E::V`          |
| Tuple variant            | `E::V(a)`       |
| Named variant            | `E::V { f: v }` |

A field's `= default` is used for missing fields (3.8.3). `#[nabion(..)]` takes these keys, separated by commas; a misspelled one, or one in the wrong place, is an error naming the valid keys.

| On                   | Key                   | Meaning                                                                                                    |
| -------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------- |
| type, variant, field | `rename = "x"`        | It is written as `x`, and read as `x` in place of its own name                                             |
| variant, field       | `alias = "x"`         | It is read as `x` too, so that a format can change a name                                                  |
| field                | `skip`                | It is not written, and not a field of the format when read: it is its `= default`, or its type's `Default` |
| field                | `omit_none`           | It is left out of the text when it is `none`                                                               |
| type                 | `deny_unknown_fields` | A field the type does not have is an error (3.8.3)                                                         |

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

- Errors name a field or variant as the text does. A field given by its name and its alias is given twice.
- A `rename` that is not a name (`"content-type"`) makes `to_str` throw: the text would not read back.
- The keys are the derive's: `to_value_any` and `from_value_any` go by the type's description and use its own names.

The derive is built with the meta tokens `@Self.name`, `@Self.is_unit` / `is_tuple` / `is_named`, `@field.has_default` / `@field.default`, `@Self.derive_key`, `@variant.derive_key` and `@derive_attr` ([refs-lang 6.9](../../refs-lang/006-meta-system/609-template-tokens.md)).

```nabi
#[derive(Nabion)]
struct Server { host: str; port: u16 = 80; tls: bool | none; }

#[derive(Nabion)]
struct Config { name: str; servers: List<Server>; limits: Dict<str, i32>; }

let cfg: Config = try nabion::from_str(text);   // errors are "line:col: msg"
print(try nabion::to_str(cfg));
```

### Limitations

- `Dict` / `Set` are written in insertion order, as they iterate (2.9).
- `[T; 0]` cannot be read.
- Tuples are limited to 6 elements.
- The toolchain's reader does not take a dict whose first key is `none` (3.8.1).

## 3.8.6. Comparison with other formats

| Format | struct notation     | Notes                                  |
| ------ | ------------------- | -------------------------------------- |
| RON    | `Name(field: v)`    | A dedicated syntax different from Rust |
| ZON    | `.{ .name = "x" }`  | Zig's anonymous struct literal         |
| NABION | `Name { field: v }` | Nabi's own literal syntax as is        |

NABION adds no separate syntax and uses Nabi literals directly, so a value written in source and a value written in a file look the same.
