# 2.22. `encoding::`：hex、base32、base64 與百分比編碼

`core::encoding` 把位元組轉成文字再轉回來：使用程式最常遇到的三種 RFC 4648 編碼，hex（base16）、base32 與 base64，以及 URI（RFC 3986）與 HTML 表單的百分比編碼。它們是純計算，在每個目標上的行為完全相同，因此位於 `core`（0.1）。每種編碼各是一個模組（`encoding::hex`、`encoding::base32`、`encoding::base64` 與 `encoding::percent`）；前三者有相同的四個函式，`encoding::DecodeError` 是它們都會擲回的錯誤。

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

位元組引數是 `AsBytes`（[2.11.13](211-conversion.md#21113-asbytes-trait位元組作為檢視)）：串列、檢視、陣列或字串的 UTF-8 位元組。`encode` 回傳新的 `str`，`decode` 回傳新的 `List<u8>`。`_into` 形式寫入 `out` 的開頭，`out` 是呼叫端已決定大小之串列的可寫入檢視（[2.9.7](209-collections.md)），並回傳寫入的位元組數；它們不配置任何記憶體。解碼後的位元組若是 UTF-8 文字，可以透過 `str::from_utf8` 成為 `str`（[2.15.6](215-string.md#2156-utf-8-不變式行程內的每個字串)）。

```nabi
encoding::hex::encode("hi");                   //→ "6869"
encoding::hex::decode("6869");                 //→ [104, 105]
encoding::base64::encode("foob");              //→ "Zm9vYg=="
encoding::base64::decode("Zm9vYg");            //→ [102, 111, 111, 98]
```

`use core::encoding::base64;` 可以把呼叫縮短為 `base64::encode(x)`。

## 2.22.1. Hex

`hex::encode` 把每個位元組寫成兩個十六進位數字，高四位元在前（`[0x00, 0xff]` → `"00ff"`）；數字 `a` 到 `f` 為小寫，使用 `Case::Upper` 時為大寫。`hex::decode` 每個位元組讀取兩個數字，大小寫皆接受（`"DeadBeef"`）。文字長度必須為偶數；除此之外不接受任何東西：沒有 `0x` 前綴，也沒有空格或分隔符。

`hex::encode_into` 需要 `out` 有 `2 * data.len()` 個位元組，`hex::decode_into` 需要 `text.len() / 2` 個；較短的 `out` 是呼叫端的錯誤，會觸發 panic 並指出應給的大小（``hex::encode_into: `out` holds 3 bytes but the text needs 4, two per byte; size `out` as `2 * data.len()` ``，`decode_into` 則為 ``size `out` as `text.len() / 2` ``）。

## 2.22.2. Base64

`base64::encode` 把每 3 個位元組視為四個 6 位元的值，每個值寫一個字元。最後剩 1 或 2 個位元組的組會產生 2 或 3 個字元，可以用 `=` 填補到 4 個。`Codec` 選擇字母表與填補方式：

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

`Alphabet::Standard` 是 RFC 4648 第 4 節（`A`-`Z`、`a`-`z`、`0`-`9`、`+`、`/`）；`Alphabet::UrlSafe` 是第 5 節的 URL 與檔名安全字母表，以 `-` 和 `_` 取代 `+` 和 `/`。填補方式指出 `encode` 寫出什麼，以及 `decode` 接受什麼：

| `Padding`         | `encode` 寫出 `=` | `decode` 接受        |
| ----------------- | ----------------- | -------------------- |
| `Present`         | 是                | 只接受有填補的文字   |
| `Absent`          | 否                | 只接受無填補的文字   |
| `PresentOptional` | 是                | 有填補或無填補的文字 |
| `AbsentOptional`  | 否                | 有填補或無填補的文字 |

`STANDARD` 是預設引數：編碼時填補，解碼時兩種形式都接受。要嚴格的解碼器，換一個 codec 即可：`Codec::new(Alphabet::Standard, Padding::Present)`。

| 輸入       | `STANDARD`   | `STANDARD_NO_PAD` |
| ---------- | ------------ | ----------------- |
| `""`       | `""`         | `""`              |
| `"f"`      | `"Zg=="`     | `"Zg"`            |
| `"fo"`     | `"Zm8="`     | `"Zm8"`           |
| `"foo"`    | `"Zm9v"`     | `"Zm9v"`          |
| `"foobar"` | `"Zm9vYmFy"` | `"Zm9vYmFy"`      |

若有填補，就必須正確：結尾有一或兩個 `=`，使長度成為 4 的倍數。最後一個字元中剩餘的位元會被忽略。空白字元與換行不會被略過：分行的文字（PEM、MIME）要先合併，例如使用 `split_whitespace`（[2.15.2](215-string.md#2152-str不可變的-utf-8-字串)）。

```nabi
let raw: List<u8> = [0xfb, 0xff, 0xbf];
base64::encode(raw);                           //→ "+/+/"
base64::encode(raw, base64::URL_SAFE);         //→ "-_-_"
base64::encode(raw, base64::STANDARD_NO_PAD);  //→ "+/+/"
base64::decode("-_-_", base64::URL_SAFE);      //→ [251, 255, 191]
```

`encoded_len(n, codec)` 是 `encode` 對 `n` 個位元組產生的長度，`encode_into` 需要 `out` 有這麼多空間。`decoded_len_max(n)` 是 `n` 個字元最多能解碼成的位元組數；這個長度的 `out` 對 `decode_into` 永遠足夠，`decode_into` 只有在 `out` 短於文字（扣除填補）可能需要的長度時才會觸發 panic。過短的 `out` 是呼叫端的錯誤，不是解碼錯誤。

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

`base32::encode` 把每 5 個位元組分成八個 5 位元的值，每個值寫一個字元。最後一組為 1、2、3 或 4 個位元組時得到 2、4、5 或 7 個字元，可以用 `=` 填補到 8 個。`Alphabet::Standard` 是 RFC 4648 第 6 節（`A`-`Z`、`2`-`7`）；`Alphabet::Hex` 是第 7 節的 base32hex（`0`-`9`、`A`-`V`），其文字的排序與所編碼位元組的順序一致。填補方式直接使用 `base64::Padding`，意義相同（[2.22.2](#2222-base64)）；各函式、`encoded_len`、`decoded_len_max` 與 `_into` 形式的行為都與 base64 相同。

| 輸入       | `STANDARD`           | `HEX`                |
| ---------- | -------------------- | -------------------- |
| `""`       | `""`                 | `""`                 |
| `"f"`      | `"MY======"`         | `"CO======"`         |
| `"fo"`     | `"MZXQ===="`         | `"CPNG===="`         |
| `"foo"`    | `"MZXW6==="`         | `"CPNMU==="`         |
| `"foob"`   | `"MZXW6YQ="`         | `"CPNMUOG="`         |
| `"fooba"`  | `"MZXW6YTB"`         | `"CPNMUOJ1"`         |
| `"foobar"` | `"MZXW6YTBOI======"` | `"CPNMUOJ1E8======"` |

`encode` 寫出大寫字母；`decode` 依 RFC 4648 對 base32 的要求接受大小寫兩種形式。除此之外解碼是嚴格的，因此每個位元組串只有一種寫法，這在 base32 文字用作鍵或識別碼時很重要：存在的填補必須使長度成為 8 的倍數（一、三、四或六個 `=`），最後一組有 2、4、5、7 或 8 個字元，最後一個字元中剩餘的位元必須為 0（base64 會忽略它們）。不略過空白。

```nabi
base32::encode("foobar");                      //→ "MZXW6YTBOI======"
base32::encode("foobar", base32::HEX_NO_PAD);  //→ "CPNMUOJ1E8"
base32::decode("mzxw6ytboi");                  //→ [102, 111, 111, 98, 97, 114]
base32::decode("MZ");                          // throws InvalidByte at byte 1
```

## 2.22.4. 百分比編碼

```nabi
// core::encoding::percent
#[non_exhaustive]
enum EncodeSet { Unreserved, Path, PathSegment, Query, Fragment, UserInfo, Form }   // Copy, Eq, Hash, Debug
```

百分比編碼（RFC 3986 第 2.1 節）把一個位元組寫成 `%` 加兩位十六進位數字。文字依其 UTF-8 位元組編碼，因此 `"é"` 是 `%C3%A9`。`EncodeSet` 指定 URI 的某個部分原樣保留哪些字元；`encode` 跳脫其餘每個位元組，`%` 一律跳脫：

| `EncodeSet`   | 原樣保留的字元                                                | 語法                                           |
| ------------- | ------------------------------------------------------------- | ---------------------------------------------- |
| `Unreserved`  | `A-Z a-z 0-9 - . _ ~`                                         | RFC 3986 2.3 `unreserved`                      |
| `Path`        | unreserved、sub-delims `! $ & ' ( ) * + , ; =`、`:`、`@`、`/` | RFC 3986 3.3 `path`                            |
| `PathSegment` | 同 `Path`，但不含 `/`                                         | RFC 3986 3.3 `segment`                         |
| `Query`       | 同 `Path`，再加 `?`                                           | RFC 3986 3.4 `query`                           |
| `Fragment`    | 同 `Query`                                                    | RFC 3986 3.5 `fragment`                        |
| `UserInfo`    | unreserved、sub-delims、`:`                                   | RFC 3986 3.2.1 `userinfo`                      |
| `Form`        | `A-Z a-z 0-9 * - . _`；空格寫成 `+`                           | WHATWG URL `application/x-www-form-urlencoded` |

預設的 `Unreserved` 在任何部分都安全，解碼後與輸入完全相同：它適用於單一查詢鍵或值，或來自使用者輸入的路徑區段。`Query` 與 `Fragment` 保留 `&`、`=` 與 `+`，因為它們編碼的是已經帶有分隔符號的整個查詢；應以 `Unreserved` 或 `Form` 分別建構每個鍵與值，再把它們接起來。跳脫依 RFC 3986 的建議寫成大寫。`encoded_len` 是 `encode` 給出的長度。

`decode` 把每個 `%XX`（大小寫皆可）轉成對應的位元組，其他位元組（包括 `+`）原樣通過；它傳回位元組。`decode_str` 要求這些位元組是 UTF-8 並傳回 `str`；`decode_form` 對表單鍵或值做同樣的事，並把 `+` 讀作空格。後面沒有兩位十六進位數字的 `%` 是錯誤，不會原樣通過：字面的 `%` 寫成 `%25`。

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

## 2.22.5. 解碼錯誤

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

解碼器在遇到第一個問題時擲回 `DecodeError`。`kind` 說明問題的種類，`position` 指出問題在 `text` 中的位元組偏移。訊息以編碼名稱開頭，指出偏移，並說明應該改寫成什麼：

| 問題                               | `kind`           | 訊息範例                                                                                                                                                                |
| ---------------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 長度為奇數的 hex                   | `InvalidLength`  | `hex: odd length 3; every byte takes two digits, so write "0f" rather than "f"`                                                                                         |
| 不是 hex 數字                      | `InvalidByte`    | `hex: 'g' at byte 1 is not a hex digit; use 0-9, a-f or A-F`                                                                                                            |
| 另一種 base64 字母表的字元         | `InvalidByte`    | `base64: '-' at byte 2 is url-safe base64; decode with base64::URL_SAFE`                                                                                                |
| 不是 base64 字元                   | `InvalidByte`    | `base64: '*' at byte 1 is not base64; use A-Z, a-z, 0-9, + and /`                                                                                                       |
| 結尾之前出現 `=`                   | `InvalidPadding` | `base64: '=' at byte 1: '=' pads only the end of the text`                                                                                                              |
| 填補沒有結束一個 4 字元的組        | `InvalidPadding` | `base64: padded text must be a multiple of 4 characters long, not 7; fix the '=' count or drop the padding`                                                             |
| codec 不接受的填補                 | `InvalidPadding` | `base64: '=' at byte 2, but this codec takes no padding; drop the '=' or decode with base64::STANDARD`                                                                  |
| codec 要求填補卻沒有填補           | `InvalidPadding` | `base64: text of 2 characters has no '=' padding, which this codec requires; pad it to a multiple of 4 or decode with base64::STANDARD`                                 |
| 最後一組只剩一個字元               | `InvalidLength`  | `base64: text is cut short at byte 4; a last group needs 2 to 4 characters`                                                                                             |
| 另一種 base32 字母表的字元         | `InvalidByte`    | `base32: '1' at byte 1 is base32hex; decode with base32::HEX`                                                                                                           |
| 設定了資料結尾之後的位元           | `InvalidByte`    | `base32: 'Z' at byte 1 sets bits past the end of the data; the last character must be 'Y'`                                                                              |
| base32 最後一組為 1、3 或 6 個字元 | `InvalidLength`  | `base32: text is cut short at byte 2; a last group has 2, 4, 5, 7 or 8 characters, not 3`                                                                               |
| 後面沒有兩位十六進位數字的 `%`     | `InvalidByte`    | `percent: '%' at byte 0 is followed by 'G', not two hex digits; write a '%' itself as %25`                                                                              |
| 在結尾被截斷的 `%`                 | `InvalidLength`  | `percent: '%' at byte 3 is cut short; an escape is '%' and two hex digits, and a '%' itself is written %25`                                                             |
| 解碼結果不是 UTF-8                 | `InvalidUtf8`    | `percent: the text decodes to bytes that are not UTF-8, from byte 2; escape each UTF-8 byte of the text, as %C3%A9 for U+00E9, or decode to bytes with percent::decode` |

奇數長度 hex 的位置是它的最後一個數字；缺少填補時是文字的結尾；填補長度錯誤時是第一個 `=`。空格或可列印 ASCII 範圍之外的位元組以其值顯示（`byte 0x20`、`byte 0x0a`）。在所有編碼中，都從開頭掃描，字元錯誤會先於長度與填補錯誤回報：hex `"0g1"` 是位元組 1 的 `InvalidByte`，而不是奇數長度。base32 像 base64 一樣回報填補與長度錯誤，只是每組 8 個字元。損壞的跳脫的位置是第一個錯誤的數字，文字已結束時是 `%`；不是 UTF-8 的文字的位置是錯誤序列開始處的跳脫或位元組。

## 2.22.6. 與其他語言的比較

| 語言   | Hex                          | Base64                                                                       |
| ------ | ---------------------------- | ---------------------------------------------------------------------------- |
| Rust   | 第三方 `hex` crate           | 第三方 `base64` crate（`STANDARD`、`URL_SAFE_NO_PAD` 等 engine）             |
| Python | `bytes.hex`、`bytes.fromhex` | `base64.b64encode`、`base64.urlsafe_b64encode` 等                            |
| Go     | `encoding/hex`               | `encoding/base64`（`StdEncoding`、`RawURLEncoding` 等）                      |
| Zig    | `std.fmt.hex`                | `std.base64`（`standard`、`url_safe_no_pad` 等）                             |
| Nabi   | `hex::encode`、`hex::decode` | `base64::encode`、`base64::decode`（`STANDARD`、`URL_SAFE_NO_PAD` 等 codec） |

Nabi 遵循 Go 與 Zig：每種編碼一個模組，變體以 codec 值而非旗標表示，常見情況使用 `str` 形式，另有不配置記憶體的緩衝區形式（`_into`）。填補方針同時指明兩端，如同 Kotlin 的 `PaddingOption`，因此 `STANDARD` 會寫出填補，但仍接受沒有填補的文字。

| 語言   | Base32                                                           | 百分比編碼                                                         |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------------------------ |
| Rust   | 第三方 `data-encoding` crate                                     | 第三方 `percent-encoding` crate（`AsciiSet`）與 `form_urlencoded`  |
| Python | `base64.b32encode`、`base64.b32hexencode`                        | `urllib.parse.quote(s, safe=...)`、`quote_plus`、`unquote`         |
| Go     | `encoding/base32`（`StdEncoding`、`HexEncoding`）                | `net/url`（`PathEscape`、`QueryEscape`、`PathUnescape`）           |
| Nabi   | `base32::encode`、`base32::decode`（`STANDARD`、`HEX` 等 codec） | `percent::encode(x, EncodeSet::Path)`、`decode_str`、`decode_form` |

與 Python 的 `quote` 和 Go 的 `url.PathEscape` 一樣，依 URI 的部分選擇集合。Python 的 `unquote` 會讓損壞的跳脫原樣通過，而 `percent::decode` 會擲回錯誤，因此打錯字不會被悄悄解碼成不同的文字。
