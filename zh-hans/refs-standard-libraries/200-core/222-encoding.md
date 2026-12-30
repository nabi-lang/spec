# 2.22. `encoding::`：hex、base32、base64 与百分号编码

`core::encoding` 把字节转换为文本并转换回来：用程序最常遇到的三种 RFC 4648 编码，即 hex（base16）、base32 和 base64，以及 URI（RFC 3986）和 HTML 表单的百分号编码。它们是纯计算，在每个目标上的行为都相同，所以放在 `core` 中（0.1）。每种编码是一个模块，即 `encoding::hex`、`encoding::base32`、`encoding::base64` 和 `encoding::percent`；前三个有同样的四个函数，`encoding::DecodeError` 是它们都会抛出的错误。

```nabi
// core::encoding::hex
enum Case { Lower, Upper }
fn encode<B: AsBytes>(data: B, case: Case = Case::Lower) -> str;
fn decode<B: AsBytes>(text: B) throws (DecodeError) -> List<u8>;
fn encode_into<B: AsBytes>(data: B, out: SliceMut<u8>, case: Case = Case::Lower) -> usize;
fn decode_into<B: AsBytes>(text: B, out: SliceMut<u8>) throws (DecodeError) -> usize;

// core::encoding::base64
fn encode<B: AsBytes>(data: B, codec: Codec = STANDARD) -> str;
fn decode<B: AsBytes>(text: B, codec: Codec = STANDARD) throws (DecodeError) -> List<u8>;
fn encode_into<B: AsBytes>(data: B, out: SliceMut<u8>, codec: Codec = STANDARD) -> usize;
fn decode_into<B: AsBytes>(text: B, out: SliceMut<u8>, codec: Codec = STANDARD) throws (DecodeError) -> usize;
const fn encoded_len(n: usize, codec: Codec = STANDARD) -> usize;
const fn decoded_len_max(n: usize) -> usize;

// core::encoding::base32
fn encode<B: AsBytes>(data: B, codec: Codec = STANDARD) -> str;
fn decode<B: AsBytes>(text: B, codec: Codec = STANDARD) throws (DecodeError) -> List<u8>;
fn encode_into<B: AsBytes>(data: B, out: SliceMut<u8>, codec: Codec = STANDARD) -> usize;
fn decode_into<B: AsBytes>(text: B, out: SliceMut<u8>, codec: Codec = STANDARD) throws (DecodeError) -> usize;
const fn encoded_len(n: usize, codec: Codec = STANDARD) -> usize;
const fn decoded_len_max(n: usize) -> usize;

// core::encoding::percent
fn encode<B: AsBytes>(data: B, set: EncodeSet = EncodeSet::Unreserved) -> str;
fn encoded_len<B: AsBytes>(data: B, set: EncodeSet = EncodeSet::Unreserved) -> usize;
fn decode<B: AsBytes>(text: B) throws (DecodeError) -> List<u8>;
fn decode_str<B: AsBytes>(text: B) throws (DecodeError) -> str;
fn decode_form<B: AsBytes>(text: B) throws (DecodeError) -> str;
```

字节参数是 `AsBytes`（[2.11.13](211-conversion.md#21113-asbytes-trait字节视图)）：列表、视图、数组或字符串的 UTF-8 字节。`encode` 返回新的 `str`，`decode` 返回新的 `List<u8>`。`_into` 形式写入 `out` 的开头部分，`out` 是调用方设定好大小的列表的可写视图（[2.9.7](209-collections.md)），它们返回写入的字节数；它们不做任何分配。解码后的字节如果是 UTF-8 文本，可以通过 `str::from_utf8` 变为 `str`（[2.15.6](215-string.md#2156-utf-8-不变式进程内的每个字符串)）。

```nabi
encoding::hex::encode("hi");                   //→ "6869"
encoding::hex::decode("6869");                 //→ [104, 105]
encoding::base64::encode("foob");              //→ "Zm9vYg=="
encoding::base64::decode("Zm9vYg");            //→ [102, 111, 111, 98]
```

写 `use core::encoding::base64;` 可以把调用缩短为 `base64::encode(x)`。

## 2.22.1. Hex

`hex::encode` 把每个字节写成两位数字，高半字节在前（`[0x00, 0xff]` → `"00ff"`）；数字 `a` 到 `f` 为小写，使用 `Case::Upper` 时为大写。`hex::decode` 每个字节读取两位数字，大小写都接受（`"DeadBeef"`）。文本长度必须为偶数；不接受其他任何内容：没有 `0x` 前缀，没有空格或分隔符。

`hex::encode_into` 需要 `out` 有 `2 * data.len()` 个字节，`hex::decode_into` 需要 `text.len() / 2` 个字节；`out` 更短属于调用方的 bug，会触发 panic 并给出应有的大小（``hex::encode_into: `out` holds 3 bytes but the text needs 4, two per byte; size `out` as `2 * data.len()` ``，`decode_into` 则为 ``size `out` as `text.len() / 2` ``）。

## 2.22.2. Base64

`base64::encode` 把每 3 个字节看作四个 6 位值，每个值写一个字符。最后不足 3 字节的一组（1 或 2 个字节）给出 2 或 3 个字符，可以用 `=` 填充到 4 个。`Codec` 选择字母表和填充方式：

```nabi
#[non_exhaustive]
enum Alphabet { Standard, UrlSafe }
enum Padding { Present, Absent, PresentOptional, AbsentOptional }
struct Codec { .. }                    // Copy, Eq, Hash, Debug
impl Codec {
    const fn new(alphabet: Alphabet, padding: Padding) -> Codec;
    const fn alphabet(self) -> Alphabet;
    const fn padding(self) -> Padding;
}
const STANDARD: Codec;                 // Standard, PresentOptional
const STANDARD_NO_PAD: Codec;          // Standard, Absent
const URL_SAFE: Codec;                 // UrlSafe, PresentOptional
const URL_SAFE_NO_PAD: Codec;          // UrlSafe, Absent
```

`Alphabet::Standard` 是 RFC 4648 第 4 节的字母表（`A`-`Z`、`a`-`z`、`0`-`9`、`+`、`/`）；`Alphabet::UrlSafe` 是第 5 节的 URL 与文件名安全字母表，用 `-` 和 `_` 代替 `+` 和 `/`。填充方式规定了 `encode` 写出什么以及 `decode` 接受什么：

| `Padding`         | `encode` 写出 `=` | `decode` 接受      |
| ----------------- | ----------------- | ------------------ |
| `Present`         | 是                | 仅带填充的文本     |
| `Absent`          | 否                | 仅不带填充的文本   |
| `PresentOptional` | 是                | 带或不带填充的文本 |
| `AbsentOptional`  | 否                | 带或不带填充的文本 |

`STANDARD` 是默认实参：编码时填充，解码时两种形式都接受。严格的解码器只需换一个编解码器：`Codec::new(Alphabet::Standard, Padding::Present)`。

| 输入       | `STANDARD`   | `STANDARD_NO_PAD` |
| ---------- | ------------ | ----------------- |
| `""`       | `""`         | `""`              |
| `"f"`      | `"Zg=="`     | `"Zg"`            |
| `"fo"`     | `"Zm8="`     | `"Zm8"`           |
| `"foo"`    | `"Zm9v"`     | `"Zm9v"`          |
| `"foobar"` | `"Zm9vYmFy"` | `"Zm9vYmFy"`      |

存在的填充必须正确：末尾有一个或两个 `=`，使长度成为 4 的倍数。最后一个字符中剩余的位被忽略。空白和换行不会被跳过：按行折断的文本（PEM、MIME）要先拼接起来，例如用 `split_whitespace`（[2.15.2](215-string.md#2152-str不可变的-utf-8-字符串)）。

```nabi
let raw: List<u8> = [0xfb, 0xff, 0xbf];
base64::encode(raw);                           //→ "+/+/"
base64::encode(raw, base64::URL_SAFE);         //→ "-_-_"
base64::encode(raw, base64::STANDARD_NO_PAD);  //→ "+/+/"
base64::decode("-_-_", base64::URL_SAFE);      //→ [251, 255, 191]
```

`encoded_len(n, codec)` 是 `encode` 对 `n` 个字节给出的长度，`encode_into` 需要 `out` 有这么长。`decoded_len_max(n)` 是 `n` 个字符最多解码出的字节数；这个长度的 `out` 对 `decode_into` 总是足够，只有当 `out` 短于文本（去掉填充后）可能需要的长度时，`decode_into` 才会触发 panic。`out` 过短属于调用方的 bug，而不是解码错误。

```nabi
// A 32-byte key as base64 into bytes 4.. of a frame.
let end = 4 + base64::encoded_len(32);
let n = base64::encode_into(key, frame[4:end]);   // n == 44
```

## 2.22.3. Base32

```nabi
// core::encoding::base32
#[non_exhaustive]
enum Alphabet { Standard, Hex }
pub use base64::Padding;               // the same type as base64's
struct Codec { .. }                    // Copy, Eq, Hash, Debug; new, alphabet, padding as in base64
const STANDARD: Codec;                 // Standard, PresentOptional
const STANDARD_NO_PAD: Codec;          // Standard, Absent
const HEX: Codec;                      // Hex, PresentOptional
const HEX_NO_PAD: Codec;               // Hex, Absent
```

`base32::encode` 把每 5 个字节分成八个 5 位的值，每个值写一个字符。最后一组为 1、2、3 或 4 个字节时得到 2、4、5 或 7 个字符，可以用 `=` 填充到 8 个。`Alphabet::Standard` 是 RFC 4648 第 6 节（`A`-`Z`、`2`-`7`）；`Alphabet::Hex` 是第 7 节的 base32hex（`0`-`9`、`A`-`V`），其文本的排序与所编码字节的顺序一致。填充方式直接使用 `base64::Padding`，含义相同（[2.22.2](#2222-base64)）；各函数、`encoded_len`、`decoded_len_max` 和 `_into` 形式的行为都与 base64 相同。

| 输入       | `STANDARD`           | `HEX`                |
| ---------- | -------------------- | -------------------- |
| `""`       | `""`                 | `""`                 |
| `"f"`      | `"MY======"`         | `"CO======"`         |
| `"fo"`     | `"MZXQ===="`         | `"CPNG===="`         |
| `"foo"`    | `"MZXW6==="`         | `"CPNMU==="`         |
| `"foob"`   | `"MZXW6YQ="`         | `"CPNMUOG="`         |
| `"fooba"`  | `"MZXW6YTB"`         | `"CPNMUOJ1"`         |
| `"foobar"` | `"MZXW6YTBOI======"` | `"CPNMUOJ1E8======"` |

`encode` 写出大写字母；`decode` 按 RFC 4648 对 base32 的要求接受大小写两种形式。除此之外解码是严格的，因此每个字节串只有一种写法，这在 base32 文本用作键或标识符时很重要：存在的填充必须使长度成为 8 的倍数（一、三、四或六个 `=`），最后一组有 2、4、5、7 或 8 个字符，最后一个字符中剩余的位必须为 0（base64 会忽略它们）。不跳过空白。

```nabi
base32::encode("foobar");                      //→ "MZXW6YTBOI======"
base32::encode("foobar", base32::HEX_NO_PAD);  //→ "CPNMUOJ1E8"
base32::decode("mzxw6ytboi");                  //→ [102, 111, 111, 98, 97, 114]
base32::decode("MZ");                          // throws InvalidByte at byte 1
```

## 2.22.4. 百分号编码

```nabi
// core::encoding::percent
#[non_exhaustive]
enum EncodeSet { Unreserved, Path, PathSegment, Query, Fragment, UserInfo, Form }   // Copy, Eq, Hash, Debug
```

百分号编码（RFC 3986 第 2.1 节）把一个字节写成 `%` 加两位十六进制数字。文本按其 UTF-8 字节编码，所以 `"é"` 是 `%C3%A9`。`EncodeSet` 指定 URI 的某个部分原样保留哪些字符；`encode` 转义其余每个字节，`%` 总是被转义：

| `EncodeSet`   | 原样保留的字符                                                | 语法                                           |
| ------------- | ------------------------------------------------------------- | ---------------------------------------------- |
| `Unreserved`  | `A-Z a-z 0-9 - . _ ~`                                         | RFC 3986 2.3 `unreserved`                      |
| `Path`        | unreserved、sub-delims `! $ & ' ( ) * + , ; =`、`:`、`@`、`/` | RFC 3986 3.3 `path`                            |
| `PathSegment` | 同 `Path`，但不含 `/`                                         | RFC 3986 3.3 `segment`                         |
| `Query`       | 同 `Path`，再加 `?`                                           | RFC 3986 3.4 `query`                           |
| `Fragment`    | 同 `Query`                                                    | RFC 3986 3.5 `fragment`                        |
| `UserInfo`    | unreserved、sub-delims、`:`                                   | RFC 3986 3.2.1 `userinfo`                      |
| `Form`        | `A-Z a-z 0-9 * - . _`；空格写成 `+`                           | WHATWG URL `application/x-www-form-urlencoded` |

默认的 `Unreserved` 在任何部分都安全，并且解码后与输入完全相同：它适用于单个查询键或值，或来自用户输入的路径段。`Query` 和 `Fragment` 保留 `&`、`=` 和 `+`，因为它们编码的是已经带有分隔符的整个查询；应当用 `Unreserved` 或 `Form` 分别构造每个键和值，再把它们连接起来。转义按 RFC 3986 的建议写成大写。`encoded_len` 是 `encode` 给出的长度。

`decode` 把每个 `%XX`（大小写均可）转换为对应的字节，其他字节（包括 `+`）原样通过；它返回字节。`decode_str` 要求这些字节是 UTF-8 并返回 `str`；`decode_form` 对表单键或值做同样的事，并把 `+` 读作空格。后面没有两位十六进制数字的 `%` 是错误，不会被原样通过：字面的 `%` 写成 `%25`。

```nabi
use core::encoding::percent;
use core::encoding::percent::EncodeSet;

percent::encode("a b&c");                              //→ "a%20b%26c"
percent::encode("/docs/a b.md", EncodeSet::Path);      //→ "/docs/a%20b.md"
percent::encode("안녕");                               //→ "%EC%95%88%EB%85%95"
percent::encode("x=1 & y", EncodeSet::Form);           //→ "x%3D1+%26+y"
percent::decode_str("caf%C3%A9");                      //→ "café"
percent::decode_form("a+b%2Bc");                       //→ "a b+c"
percent::decode("100%");                               // throws InvalidLength at byte 3
```

## 2.22.5. 解码错误

```nabi
// core::encoding
struct DecodeError { .. }
impl DecodeError {
    fn kind(self) -> DecodeErrorKind;
    fn position(self) -> usize;        // byte offset in the text
    fn message(self) -> str;           // the Display text
}
#[non_exhaustive]
enum DecodeErrorKind { InvalidByte, InvalidLength, InvalidPadding, InvalidUtf8 }   // Copy, Eq, Hash, Debug
impl Display for DecodeError; impl Debug for DecodeError; impl Error for DecodeError;
impl Clone for DecodeError; impl PartialEq for DecodeError; impl Eq for DecodeError;
```

解码器在遇到第一个问题时抛出 `DecodeError`。`kind` 说明问题的种类，`position` 给出问题在 `text` 中的字节偏移。消息以编码名开头，指出偏移，并说明应当改写成什么：

| 问题                               | `kind`           | 消息示例                                                                                                                                                                |
| ---------------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 长度为奇数的 hex                   | `InvalidLength`  | `hex: odd length 3; every byte takes two digits, so write "0f" rather than "f"`                                                                                         |
| 不是 hex 数字                      | `InvalidByte`    | `hex: 'g' at byte 1 is not a hex digit; use 0-9, a-f or A-F`                                                                                                            |
| 另一种 base64 字母表的字符         | `InvalidByte`    | `base64: '-' at byte 2 is url-safe base64; decode with base64::URL_SAFE`                                                                                                |
| 不是 base64 字符                   | `InvalidByte`    | `base64: '*' at byte 1 is not base64; use A-Z, a-z, 0-9, + and /`                                                                                                       |
| 末尾之前出现 `=`                   | `InvalidPadding` | `base64: '=' at byte 1: '=' pads only the end of the text`                                                                                                              |
| 填充没有结束一个 4 字符组          | `InvalidPadding` | `base64: padded text must be a multiple of 4 characters long, not 7; fix the '=' count or drop the padding`                                                             |
| 编解码器不接受的填充               | `InvalidPadding` | `base64: '=' at byte 2, but this codec takes no padding; drop the '=' or decode with base64::STANDARD`                                                                  |
| 编解码器要求填充却没有填充         | `InvalidPadding` | `base64: text of 2 characters has no '=' padding, which this codec requires; pad it to a multiple of 4 or decode with base64::STANDARD`                                 |
| 最后一组只剩一个字符               | `InvalidLength`  | `base64: text is cut short at byte 4; a last group needs 2 to 4 characters`                                                                                             |
| 另一种 base32 字母表的字符         | `InvalidByte`    | `base32: '1' at byte 1 is base32hex; decode with base32::HEX`                                                                                                           |
| 设置了数据末尾之后的位             | `InvalidByte`    | `base32: 'Z' at byte 1 sets bits past the end of the data; the last character must be 'Y'`                                                                              |
| base32 最后一组为 1、3 或 6 个字符 | `InvalidLength`  | `base32: text is cut short at byte 2; a last group has 2, 4, 5, 7 or 8 characters, not 3`                                                                               |
| 后面没有两位十六进制数字的 `%`     | `InvalidByte`    | `percent: '%' at byte 0 is followed by 'G', not two hex digits; write a '%' itself as %25`                                                                              |
| 在末尾被截断的 `%`                 | `InvalidLength`  | `percent: '%' at byte 3 is cut short; an escape is '%' and two hex digits, and a '%' itself is written %25`                                                             |
| 解码结果不是 UTF-8                 | `InvalidUtf8`    | `percent: the text decodes to bytes that are not UTF-8, from byte 2; escape each UTF-8 byte of the text, as %C3%A9 for U+00E9, or decode to bytes with percent::decode` |

hex 长度为奇数时，位置是最后一位数字；缺少填充时，位置是文本末尾；填充长度错误时，位置是第一个 `=`。空格或可打印 ASCII 之外的字节以其值表示（`byte 0x20`、`byte 0x0a`）。所有编码都从头扫描，先报告字符错误，再报告长度和填充错误：hex `"0g1"` 是第 1 字节处的 `InvalidByte`，而不是奇数长度。base32 像 base64 一样报告填充和长度错误，只是每组 8 个字符。损坏的转义的位置是第一个错误的数字，文本已结束时是 `%`；不是 UTF-8 的文本的位置是错误序列开始处的转义或字节。

## 2.22.6. 与其他语言的比较

| 语言   | Hex                          | Base64                                                                         |
| ------ | ---------------------------- | ------------------------------------------------------------------------------ |
| Rust   | 第三方 `hex` crate           | 第三方 `base64` crate（`STANDARD`、`URL_SAFE_NO_PAD` 等引擎）                  |
| Python | `bytes.hex`、`bytes.fromhex` | `base64.b64encode`、`base64.urlsafe_b64encode` 等                              |
| Go     | `encoding/hex`               | `encoding/base64`（`StdEncoding`、`RawURLEncoding` 等）                        |
| Zig    | `std.fmt.hex`                | `std.base64`（`standard`、`url_safe_no_pad` 等）                               |
| Nabi   | `hex::encode`、`hex::decode` | `base64::encode`、`base64::decode`（`STANDARD`、`URL_SAFE_NO_PAD` 等编解码器） |

Nabi 遵循 Go 和 Zig 的做法：每种编码一个模块，变体作为编解码器值而不是标志，常见情况用 `str` 形式，另有不做任何分配的缓冲区形式（`_into`）。填充策略同时规定编码和解码两侧，与 Kotlin 的 `PaddingOption` 一样，所以 `STANDARD` 写出填充，同时仍然接受不带填充的文本。

| 语言   | Base32                                                             | 百分号编码                                                         |
| ------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Rust   | 第三方 `data-encoding` crate                                       | 第三方 `percent-encoding` crate（`AsciiSet`）和 `form_urlencoded`  |
| Python | `base64.b32encode`、`base64.b32hexencode`                          | `urllib.parse.quote(s, safe=...)`、`quote_plus`、`unquote`         |
| Go     | `encoding/base32`（`StdEncoding`、`HexEncoding`）                  | `net/url`（`PathEscape`、`QueryEscape`、`PathUnescape`）           |
| Nabi   | `base32::encode`、`base32::decode`（`STANDARD`、`HEX` 等编解码器） | `percent::encode(x, EncodeSet::Path)`、`decode_str`、`decode_form` |

与 Python 的 `quote` 和 Go 的 `url.PathEscape` 一样，按 URI 的部分选择集合。Python 的 `unquote` 会让损坏的转义原样通过，而 `percent::decode` 会抛出错误，所以笔误不会被悄悄解码成不同的文本。
