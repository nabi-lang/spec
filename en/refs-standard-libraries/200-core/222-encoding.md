# 2.22. `encoding::` - hex, base32, base64 and percent encoding

`core::encoding` turns bytes into text and back: with the three encodings of RFC 4648 that programs meet most, hex (base16), base32 and base64, and with the percent encoding of URIs (RFC 3986) and HTML forms. They are pure computation and behave identically on every target, so they live in `core` (0.1). Each encoding is a module, `encoding::hex`, `encoding::base32`, `encoding::base64` and `encoding::percent`; the first three have the same four functions, and `encoding::DecodeError` is the error all of them throw.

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

Byte arguments are `AsBytes` ([2.11.13](211-conversion.md#21113-asbytes-trait---bytes-as-a-view)): a list, a view, an array or a string's UTF-8 bytes. `encode` returns a new `str` and `decode` a new `List<u8>`. The `_into` forms write to the front of `out`, a writable view of a list the caller sized ([2.9.7](209-collections.md)), and return how many bytes they wrote; they allocate nothing. Decoded bytes that are UTF-8 text become a `str` through `str::from_utf8` ([2.15.6](215-string.md#2156-utf-8-invariant---every-in-process-string)).

```nabi
encoding::hex::encode("hi");                   //→ "6869"
encoding::hex::decode("6869");                 //→ [104, 105]
encoding::base64::encode("foob");              //→ "Zm9vYg=="
encoding::base64::decode("Zm9vYg");            //→ [102, 111, 111, 98]
```

`use core::encoding::base64;` shortens the calls to `base64::encode(x)`.

## 2.22.1. Hex

`hex::encode` writes each byte as two digits, high half first (`[0x00, 0xff]` → `"00ff"`); the digits `a` to `f` are lowercase, or uppercase with `Case::Upper`. `hex::decode` reads two digits per byte and accepts both cases (`"DeadBeef"`). The text must have an even length; nothing else is accepted: no `0x` prefix, no spaces or separators.

`hex::encode_into` needs `2 * data.len()` bytes of `out` and `hex::decode_into` needs `text.len() / 2`; a shorter `out` is a bug in the caller and panics with the size to give it (``hex::encode_into: `out` holds 3 bytes but the text needs 4, two per byte; size `out` as `2 * data.len()` ``, and for `decode_into` ``size `out` as `text.len() / 2` ``).

## 2.22.2. Base64

`base64::encode` takes each 3 bytes as four 6-bit values and writes one character per value. A final group of 1 or 2 bytes gives 2 or 3 characters, which `=` may pad to 4. A `Codec` picks the alphabet and the padding:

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

`Alphabet::Standard` is RFC 4648 section 4 (`A`-`Z`, `a`-`z`, `0`-`9`, `+`, `/`); `Alphabet::UrlSafe` is the URL and file name safe alphabet of section 5, which has `-` and `_` in place of `+` and `/`. The padding names what `encode` writes and what `decode` takes:

| `Padding`         | `encode` writes `=` | `decode` takes          |
| ----------------- | ------------------- | ----------------------- |
| `Present`         | yes                 | padded text only        |
| `Absent`          | no                  | unpadded text only      |
| `PresentOptional` | yes                 | padded or unpadded text |
| `AbsentOptional`  | no                  | padded or unpadded text |

`STANDARD` is the default argument: it pads on encode and takes either form on decode. A strict decoder is one codec away: `Codec::new(Alphabet::Standard, Padding::Present)`.

| Input      | `STANDARD`   | `STANDARD_NO_PAD` |
| ---------- | ------------ | ----------------- |
| `""`       | `""`         | `""`              |
| `"f"`      | `"Zg=="`     | `"Zg"`            |
| `"fo"`     | `"Zm8="`     | `"Zm8"`           |
| `"foo"`    | `"Zm9v"`     | `"Zm9v"`          |
| `"foobar"` | `"Zm9vYmFy"` | `"Zm9vYmFy"`      |

Padding that is present must be correct: one or two `=` at the end that bring the length to a multiple of 4. Bits left over in the last character are ignored. Whitespace and line breaks are not skipped: text wrapped in lines (PEM, MIME) is joined first, for example with `split_whitespace` ([2.15.2](215-string.md#2152-str---immutable-utf-8-string)).

```nabi
let raw: List<u8> = [0xfb, 0xff, 0xbf];
base64::encode(raw);                           //→ "+/+/"
base64::encode(raw, base64::URL_SAFE);         //→ "-_-_"
base64::encode(raw, base64::STANDARD_NO_PAD);  //→ "+/+/"
base64::decode("-_-_", base64::URL_SAFE);      //→ [251, 255, 191]
```

`encoded_len(n, codec)` is the length `encode` gives for `n` bytes, and `encode_into` needs that much of `out`. `decoded_len_max(n)` is the most bytes `n` characters decode to; an `out` of that length is always enough for `decode_into`, which panics only if `out` is shorter than the text, less its padding, can need. A short `out` is a bug in the caller, not a decode error.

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

`base32::encode` takes each 5 bytes as eight 5-bit values and writes one character per value. A final group of 1, 2, 3 or 4 bytes gives 2, 4, 5 or 7 characters, which `=` may pad to 8. `Alphabet::Standard` is RFC 4648 section 6 (`A`-`Z`, `2`-`7`); `Alphabet::Hex` is base32hex, section 7 (`0`-`9`, `A`-`V`), whose text sorts in the order of the bytes it encodes. The padding policy is `base64::Padding` itself, with the same meaning ([2.22.2](#2222-base64)), and the functions, `encoded_len`, `decoded_len_max` and the `_into` forms work as base64's.

| Input      | `STANDARD`           | `HEX`                |
| ---------- | -------------------- | -------------------- |
| `""`       | `""`                 | `""`                 |
| `"f"`      | `"MY======"`         | `"CO======"`         |
| `"fo"`     | `"MZXQ===="`         | `"CPNG===="`         |
| `"foo"`    | `"MZXW6==="`         | `"CPNMU==="`         |
| `"foob"`   | `"MZXW6YQ="`         | `"CPNMUOG="`         |
| `"fooba"`  | `"MZXW6YTB"`         | `"CPNMUOJ1"`         |
| `"foobar"` | `"MZXW6YTBOI======"` | `"CPNMUOJ1E8======"` |

`encode` writes upper case; `decode` takes either case, as RFC 4648 asks of base32. Otherwise decoding is strict, so each byte string has one spelling, which matters where base32 text is a key or an identifier: padding that is present must bring the length to a multiple of 8 (one, three, four or six `=`), a last group has 2, 4, 5, 7 or 8 characters, and the bits left over in the last character must be 0 (base64 ignores them). Whitespace is not skipped.

```nabi
base32::encode("foobar");                      //→ "MZXW6YTBOI======"
base32::encode("foobar", base32::HEX_NO_PAD);  //→ "CPNMUOJ1E8"
base32::decode("mzxw6ytboi");                  //→ [102, 111, 111, 98, 97, 114]
base32::decode("MZ");                          // throws InvalidByte at byte 1
```

## 2.22.4. Percent encoding

```nabi
// core::encoding::percent
#[non_exhaustive]
enum EncodeSet { Unreserved, Path, PathSegment, Query, Fragment, UserInfo, Form }   // Copy, Eq, Hash, Debug
```

Percent encoding (RFC 3986 section 2.1) writes a byte as `%` and two hex digits. Text is encoded as its UTF-8 bytes, so `"é"` is `%C3%A9`. An `EncodeSet` says which characters a part of a URI keeps as they are; `encode` escapes every other byte, and `%` always:

| `EncodeSet`   | Kept as they are                                                  | Grammar                                        |
| ------------- | ----------------------------------------------------------------- | ---------------------------------------------- |
| `Unreserved`  | `A-Z a-z 0-9 - . _ ~`                                             | RFC 3986 2.3 `unreserved`                      |
| `Path`        | unreserved, the sub-delims `! $ & ' ( ) * + , ; =`, `:`, `@`, `/` | RFC 3986 3.3 `path`                            |
| `PathSegment` | as `Path`, but not `/`                                            | RFC 3986 3.3 `segment`                         |
| `Query`       | as `Path`, and `?`                                                | RFC 3986 3.4 `query`                           |
| `Fragment`    | as `Query`                                                        | RFC 3986 3.5 `fragment`                        |
| `UserInfo`    | unreserved, the sub-delims, `:`                                   | RFC 3986 3.2.1 `userinfo`                      |
| `Form`        | `A-Z a-z 0-9 * - . _`; a space is written `+`                     | WHATWG URL `application/x-www-form-urlencoded` |

`Unreserved`, the default, is safe in any part and comes back exactly as it went in: it is the set for one query key or value, or a path segment taken from user input. `Query` and `Fragment` keep `&`, `=` and `+`, since they encode a whole query that already has its separators; build each key and value with `Unreserved` or `Form` and join them. Escapes are written in upper case, as RFC 3986 recommends. `encoded_len` is the length `encode` gives.

`decode` turns each `%XX` (either case) into its byte and passes every other byte through, `+` too; it returns bytes. `decode_str` requires them to be UTF-8 and returns a `str`; `decode_form` does the same for a form key or value and reads `+` as a space. A `%` that is not followed by two hex digits is an error, not passed through: a literal `%` is written `%25`.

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

## 2.22.5. Decode errors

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

A decoder throws `DecodeError` at the first problem. `kind` says what kind of problem it is and `position` the byte offset in `text` where it is. The message starts with the encoding, names the offset and says what to write instead:

| Problem                                     | `kind`           | Example message                                                                                                                                                         |
| ------------------------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| hex of odd length                           | `InvalidLength`  | `hex: odd length 3; every byte takes two digits, so write "0f" rather than "f"`                                                                                         |
| not a hex digit                             | `InvalidByte`    | `hex: 'g' at byte 1 is not a hex digit; use 0-9, a-f or A-F`                                                                                                            |
| a character of the other base64 alphabet    | `InvalidByte`    | `base64: '-' at byte 2 is url-safe base64; decode with base64::URL_SAFE`                                                                                                |
| not a base64 character                      | `InvalidByte`    | `base64: '*' at byte 1 is not base64; use A-Z, a-z, 0-9, + and /`                                                                                                       |
| `=` before the end                          | `InvalidPadding` | `base64: '=' at byte 1: '=' pads only the end of the text`                                                                                                              |
| padding that does not end a group of 4      | `InvalidPadding` | `base64: padded text must be a multiple of 4 characters long, not 7; fix the '=' count or drop the padding`                                                             |
| padding the codec does not take             | `InvalidPadding` | `base64: '=' at byte 2, but this codec takes no padding; drop the '=' or decode with base64::STANDARD`                                                                  |
| no padding where the codec requires it      | `InvalidPadding` | `base64: text of 2 characters has no '=' padding, which this codec requires; pad it to a multiple of 4 or decode with base64::STANDARD`                                 |
| one character left in the last group        | `InvalidLength`  | `base64: text is cut short at byte 4; a last group needs 2 to 4 characters`                                                                                             |
| a character of the other base32 alphabet    | `InvalidByte`    | `base32: '1' at byte 1 is base32hex; decode with base32::HEX`                                                                                                           |
| bits set past the end of the data           | `InvalidByte`    | `base32: 'Z' at byte 1 sets bits past the end of the data; the last character must be 'Y'`                                                                              |
| a base32 last group of 1, 3 or 6 characters | `InvalidLength`  | `base32: text is cut short at byte 2; a last group has 2, 4, 5, 7 or 8 characters, not 3`                                                                               |
| `%` without two hex digits                  | `InvalidByte`    | `percent: '%' at byte 0 is followed by 'G', not two hex digits; write a '%' itself as %25`                                                                              |
| `%` cut short at the end                    | `InvalidLength`  | `percent: '%' at byte 3 is cut short; an escape is '%' and two hex digits, and a '%' itself is written %25`                                                             |
| decoded text that is not UTF-8              | `InvalidUtf8`    | `percent: the text decodes to bytes that are not UTF-8, from byte 2; escape each UTF-8 byte of the text, as %C3%A9 for U+00E9, or decode to bytes with percent::decode` |

The position of an odd hex length is its last digit; of missing padding, the end of the text; of padding of the wrong length, its first `=`. A space or a byte outside printable ASCII is shown by its value (`byte 0x20`, `byte 0x0a`). In every encoding character errors are reported before length and padding errors, scanning from the start: hex `"0g1"` is `InvalidByte` at byte 1, not an odd length. Base32 reports padding and length as base64 does, with groups of 8. The position of a broken escape is its first bad digit, or the `%` when the text ends; of text that is not UTF-8, the escape or byte where the bad sequence starts.

## 2.22.6. Comparison with other languages

| Language | Hex                          | Base64                                                                         |
| -------- | ---------------------------- | ------------------------------------------------------------------------------ |
| Rust     | third-party `hex` crate      | third-party `base64` crate (`STANDARD`, `URL_SAFE_NO_PAD`, ... engines)        |
| Python   | `bytes.hex`, `bytes.fromhex` | `base64.b64encode`, `base64.urlsafe_b64encode`, ...                            |
| Go       | `encoding/hex`               | `encoding/base64` (`StdEncoding`, `RawURLEncoding`, ...)                       |
| Zig      | `std.fmt.hex`                | `std.base64` (`standard`, `url_safe_no_pad`, ...)                              |
| Nabi     | `hex::encode`, `hex::decode` | `base64::encode`, `base64::decode` (`STANDARD`, `URL_SAFE_NO_PAD`, ... codecs) |

Nabi follows Go and Zig: one module per encoding, the variants as codec values rather than flags, a `str` form for the common case and a buffer form (`_into`) that allocates nothing. The padding policy names both sides, as Kotlin's `PaddingOption` does, so `STANDARD` writes padding and still accepts text without it.

| Language | Base32                                                             | Percent encoding                                                        |
| -------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| Rust     | third-party `data-encoding` crate                                  | third-party `percent-encoding` crate (`AsciiSet`) and `form_urlencoded` |
| Python   | `base64.b32encode`, `base64.b32hexencode`                          | `urllib.parse.quote(s, safe=...)`, `quote_plus`, `unquote`              |
| Go       | `encoding/base32` (`StdEncoding`, `HexEncoding`)                   | `net/url` (`PathEscape`, `QueryEscape`, `PathUnescape`)                 |
| Nabi     | `base32::encode`, `base32::decode` (`STANDARD`, `HEX`, ... codecs) | `percent::encode(x, EncodeSet::Path)`, `decode_str`, `decode_form`      |

As in Python's `quote` and Go's `url.PathEscape`, the set is chosen per part of the URI. Unlike Python's `unquote`, which passes a broken escape through, `percent::decode` throws, so a typo is not silently decoded to different text.
