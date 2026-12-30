# 2.22. `encoding::`: hex, base32, base64와 퍼센트 인코딩

`core::encoding`은 바이트를 텍스트로 바꾸고 다시 되돌립니다. 인코딩은 RFC 4648 가운데 프로그램이 가장 자주 만나는 세 가지, hex(base16), base32, base64와, URI(RFC 3986)와 HTML 폼의 퍼센트 인코딩입니다. 순수 계산이고 모든 타깃에서 똑같이 동작하므로 `core`(0.1)에 둡니다. 인코딩마다 모듈이 하나씩 있고(`encoding::hex`, `encoding::base32`, `encoding::base64`, `encoding::percent`), 앞의 세 모듈은 같은 네 함수를 가집니다. 모두 던지는 에러는 `encoding::DecodeError`입니다.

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

바이트 인자는 `AsBytes`([2.11.13](211-conversion.md#21113-asbytes-트레잇-바이트-뷰))입니다. 리스트, view, 배열, 또는 문자열의 UTF-8 바이트를 받습니다. `encode`는 새 `str`을, `decode`는 새 `List<u8>`을 돌려줍니다. `_into` 형태는 호출자가 크기를 맞춘 리스트의 쓰기 가능한 view인 `out`([2.9.7](209-collections.md))의 앞쪽에 쓰고, 쓴 바이트 수를 돌려줍니다. 메모리는 할당하지 않습니다. 디코딩한 바이트가 UTF-8 텍스트이면 `str::from_utf8`([2.15.6](215-string.md#2156-utf-8-불변식-프로세스-안의-모든-문자열))로 `str`이 됩니다.

```nabi
encoding::hex::encode("hi");                   //→ "6869"
encoding::hex::decode("6869");                 //→ [104, 105]
encoding::base64::encode("foob");              //→ "Zm9vYg=="
encoding::base64::decode("Zm9vYg");            //→ [102, 111, 111, 98]
```

`use core::encoding::base64;`를 쓰면 호출이 `base64::encode(x)`로 짧아집니다.

## 2.22.1. Hex

`hex::encode`는 각 바이트를 상위 4비트부터 두 자리로 씁니다(`[0x00, 0xff]` → `"00ff"`). `a`부터 `f`까지는 소문자로 쓰고, `Case::Upper`이면 대문자로 씁니다. `hex::decode`는 바이트마다 두 자리를 읽고 대소문자를 모두 받습니다(`"DeadBeef"`). 텍스트의 길이는 짝수여야 합니다. 그 밖의 것은 받지 않습니다. `0x` 접두, 공백, 구분자 모두 받지 않습니다.

`hex::encode_into`에는 `out`이 `2 * data.len()`바이트, `hex::decode_into`에는 `text.len() / 2`바이트 필요합니다. `out`이 이보다 짧으면 호출자의 버그이므로 줄 크기를 알려 주며 panic합니다(``hex::encode_into: `out` holds 3 bytes but the text needs 4, two per byte; size `out` as `2 * data.len()` ``, `decode_into`는 ``size `out` as `text.len() / 2` ``).

## 2.22.2. Base64

`base64::encode`는 3바이트씩을 6비트 값 네 개로 보고 값마다 한 글자를 씁니다. 마지막 묶음이 1바이트나 2바이트이면 2글자나 3글자가 되고, `=`로 4글자까지 채울 수 있습니다. 알파벳과 패딩은 `Codec`이 고릅니다.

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

`Alphabet::Standard`는 RFC 4648 4절의 알파벳(`A`-`Z`, `a`-`z`, `0`-`9`, `+`, `/`)입니다. `Alphabet::UrlSafe`는 5절의 URL과 파일 이름에 안전한 알파벳으로, `+`와 `/` 대신 `-`와 `_`를 씁니다. 패딩은 `encode`가 무엇을 쓰고 `decode`가 무엇을 받는지 정합니다.

| `Padding`         | `encode`가 `=`를 씀 | `decode`가 받는 텍스트 |
| ----------------- | ------------------- | ---------------------- |
| `Present`         | 예                  | 패딩 있는 텍스트만     |
| `Absent`          | 아니요              | 패딩 없는 텍스트만     |
| `PresentOptional` | 예                  | 패딩이 있든 없든       |
| `AbsentOptional`  | 아니요              | 패딩이 있든 없든       |

기본 인자는 `STANDARD`입니다. 인코딩할 때 패딩을 쓰고, 디코딩할 때는 두 형태를 모두 받습니다. 엄격한 디코더는 코덱 하나로 얻습니다. `Codec::new(Alphabet::Standard, Padding::Present)`입니다.

| 입력       | `STANDARD`   | `STANDARD_NO_PAD` |
| ---------- | ------------ | ----------------- |
| `""`       | `""`         | `""`              |
| `"f"`      | `"Zg=="`     | `"Zg"`            |
| `"fo"`     | `"Zm8="`     | `"Zm8"`           |
| `"foo"`    | `"Zm9v"`     | `"Zm9v"`          |
| `"foobar"` | `"Zm9vYmFy"` | `"Zm9vYmFy"`      |

패딩이 있다면 올발라야 합니다. 끝에 `=`가 하나나 둘 있어서 길이를 4의 배수로 맞춰야 합니다. 마지막 글자에 남는 비트는 무시합니다. 공백과 줄바꿈은 건너뛰지 않습니다. 여러 줄로 나뉜 텍스트(PEM, MIME)는 먼저 이어 붙입니다. 예를 들어 `split_whitespace`([2.15.2](215-string.md#2152-str-불변-utf-8-문자열))로 이어 붙일 수 있습니다.

```nabi
let raw: List<u8> = [0xfb, 0xff, 0xbf];
base64::encode(raw);                           //→ "+/+/"
base64::encode(raw, base64::URL_SAFE);         //→ "-_-_"
base64::encode(raw, base64::STANDARD_NO_PAD);  //→ "+/+/"
base64::decode("-_-_", base64::URL_SAFE);      //→ [251, 255, 191]
```

`encoded_len(n, codec)`은 `n`바이트를 `encode`한 길이이고, `encode_into`에는 `out`이 그만큼 필요합니다. `decoded_len_max(n)`은 `n`글자가 디코딩될 수 있는 최대 바이트 수입니다. `out`이 이 길이이면 `decode_into`에 언제나 충분합니다. `decode_into`는 `out`이 패딩을 뺀 텍스트에 필요할 수 있는 길이보다 짧을 때만 panic합니다. `out`이 짧은 것은 디코딩 에러가 아니라 호출자의 버그입니다.

```nabi
// 32바이트 키를 base64로 frame의 4번 바이트부터 씀.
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

`base32::encode`는 5바이트마다 5비트 값 여덟 개로 나누고 값마다 글자 하나를 씁니다. 마지막 묶음이 1, 2, 3, 4바이트이면 글자는 2, 4, 5, 7개이고, `=`로 8개까지 패딩할 수 있습니다. `Alphabet::Standard`는 RFC 4648 6절(`A`-`Z`, `2`-`7`)이고, `Alphabet::Hex`는 7절의 base32hex(`0`-`9`, `A`-`V`)로, 텍스트가 인코딩한 바이트와 같은 순서로 정렬됩니다. 패딩 방식은 `base64::Padding`을 그대로 쓰고 뜻도 같습니다([2.22.2](#2222-base64)). 함수, `encoded_len`, `decoded_len_max`, `_into` 형태도 base64와 똑같이 동작합니다.

| 입력       | `STANDARD`           | `HEX`                |
| ---------- | -------------------- | -------------------- |
| `""`       | `""`                 | `""`                 |
| `"f"`      | `"MY======"`         | `"CO======"`         |
| `"fo"`     | `"MZXQ===="`         | `"CPNG===="`         |
| `"foo"`    | `"MZXW6==="`         | `"CPNMU==="`         |
| `"foob"`   | `"MZXW6YQ="`         | `"CPNMUOG="`         |
| `"fooba"`  | `"MZXW6YTB"`         | `"CPNMUOJ1"`         |
| `"foobar"` | `"MZXW6YTBOI======"` | `"CPNMUOJ1E8======"` |

`encode`는 대문자로 쓰고, `decode`는 RFC 4648이 base32에 요구하는 대로 대소문자를 모두 받습니다. 그 밖에는 디코딩이 엄격하므로 바이트열마다 철자가 하나뿐입니다. base32 텍스트를 키나 식별자로 쓸 때 중요합니다. 패딩이 있으면 길이를 8의 배수로 맞춰야 하고(`=` 1, 3, 4, 6개), 마지막 묶음은 2, 4, 5, 7, 8글자이며, 마지막 글자에 남는 비트는 0이어야 합니다(base64는 무시합니다). 공백은 건너뛰지 않습니다.

```nabi
base32::encode("foobar");                      //→ "MZXW6YTBOI======"
base32::encode("foobar", base32::HEX_NO_PAD);  //→ "CPNMUOJ1E8"
base32::decode("mzxw6ytboi");                  //→ [102, 111, 111, 98, 97, 114]
base32::decode("MZ");                          // throws InvalidByte at byte 1
```

## 2.22.4. 퍼센트 인코딩

```nabi
// core::encoding::percent
#[non_exhaustive]
enum EncodeSet { Unreserved, Path, PathSegment, Query, Fragment, UserInfo, Form }   // Copy, Eq, Hash, Debug
```

퍼센트 인코딩(RFC 3986 2.1절)은 바이트 하나를 `%`와 hex 숫자 두 개로 씁니다. 텍스트는 UTF-8 바이트로 인코딩하므로 `"é"`는 `%C3%A9`입니다. `EncodeSet`은 URI의 각 부분이 그대로 두는 글자를 정합니다. `encode`는 나머지 바이트를 모두 이스케이프하고, `%`는 언제나 이스케이프합니다.

| `EncodeSet`   | 그대로 두는 글자                                              | 문법                                           |
| ------------- | ------------------------------------------------------------- | ---------------------------------------------- |
| `Unreserved`  | `A-Z a-z 0-9 - . _ ~`                                         | RFC 3986 2.3 `unreserved`                      |
| `Path`        | unreserved, sub-delims `! $ & ' ( ) * + , ; =`, `:`, `@`, `/` | RFC 3986 3.3 `path`                            |
| `PathSegment` | `Path`에서 `/`를 뺀 것                                        | RFC 3986 3.3 `segment`                         |
| `Query`       | `Path`와 `?`                                                  | RFC 3986 3.4 `query`                           |
| `Fragment`    | `Query`와 같음                                                | RFC 3986 3.5 `fragment`                        |
| `UserInfo`    | unreserved, sub-delims, `:`                                   | RFC 3986 3.2.1 `userinfo`                      |
| `Form`        | `A-Z a-z 0-9 * - . _`, 공백은 `+`로 씀                        | WHATWG URL `application/x-www-form-urlencoded` |

기본값인 `Unreserved`는 어느 부분에서나 안전하고 넣은 그대로 돌아옵니다. 쿼리 키나 값 하나, 사용자 입력에서 온 경로 세그먼트에 쓰는 집합입니다. `Query`와 `Fragment`는 구분자가 이미 들어 있는 쿼리 전체를 인코딩하므로 `&`, `=`, `+`를 그대로 둡니다. 키와 값은 하나씩 `Unreserved`나 `Form`으로 만든 뒤 이어 붙입니다. 이스케이프는 RFC 3986이 권하는 대로 대문자로 씁니다. `encoded_len`은 `encode`가 내는 길이입니다.

`decode`는 `%XX`(대소문자 무관)를 그 바이트로 바꾸고 다른 바이트는 `+`까지 그대로 통과시켜 바이트를 돌려줍니다. `decode_str`는 그 바이트가 UTF-8이어야 하고 `str`를 돌려줍니다. `decode_form`은 폼 키나 값에 같은 일을 하며 `+`를 공백으로 읽습니다. 뒤에 hex 숫자 두 개가 없는 `%`는 그대로 통과시키지 않고 에러로 봅니다. `%` 자체는 `%25`로 씁니다.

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

## 2.22.5. 디코딩 에러

```nabi
// core::encoding
struct DecodeError { .. }
impl DecodeError {
    fn kind(self) -> DecodeErrorKind;
    fn position(self) -> usize;        // 텍스트 안의 바이트 오프셋
    fn message(self) -> str;           // Display 텍스트
}
#[non_exhaustive]
enum DecodeErrorKind { InvalidByte, InvalidLength, InvalidPadding, InvalidUtf8 }   // Copy, Eq, Hash, Debug
impl Display for DecodeError; impl Debug for DecodeError; impl Error for DecodeError;
impl Clone for DecodeError; impl PartialEq for DecodeError; impl Eq for DecodeError;
```

디코더는 처음 만난 문제에서 `DecodeError`를 던집니다. `kind`는 문제의 종류를, `position`은 문제가 있는 `text` 안의 바이트 오프셋을 알려 줍니다. 메시지는 인코딩 이름으로 시작하고, 오프셋을 밝히고, 대신 무엇을 쓸지 말합니다.

| 문제                               | `kind`           | 메시지 예                                                                                                                                                               |
| ---------------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 길이가 홀수인 hex                  | `InvalidLength`  | `hex: odd length 3; every byte takes two digits, so write "0f" rather than "f"`                                                                                         |
| hex 숫자가 아님                    | `InvalidByte`    | `hex: 'g' at byte 1 is not a hex digit; use 0-9, a-f or A-F`                                                                                                            |
| 다른 base64 알파벳의 글자          | `InvalidByte`    | `base64: '-' at byte 2 is url-safe base64; decode with base64::URL_SAFE`                                                                                                |
| base64 글자가 아님                 | `InvalidByte`    | `base64: '*' at byte 1 is not base64; use A-Z, a-z, 0-9, + and /`                                                                                                       |
| 끝이 아닌 곳의 `=`                 | `InvalidPadding` | `base64: '=' at byte 1: '=' pads only the end of the text`                                                                                                              |
| 4글자 묶음을 끝맺지 않는 패딩      | `InvalidPadding` | `base64: padded text must be a multiple of 4 characters long, not 7; fix the '=' count or drop the padding`                                                             |
| 코덱이 받지 않는 패딩              | `InvalidPadding` | `base64: '=' at byte 2, but this codec takes no padding; drop the '=' or decode with base64::STANDARD`                                                                  |
| 코덱이 요구하는 패딩이 없음        | `InvalidPadding` | `base64: text of 2 characters has no '=' padding, which this codec requires; pad it to a multiple of 4 or decode with base64::STANDARD`                                 |
| 마지막 묶음에 글자 하나만 남음     | `InvalidLength`  | `base64: text is cut short at byte 4; a last group needs 2 to 4 characters`                                                                                             |
| 다른 base32 알파벳의 글자          | `InvalidByte`    | `base32: '1' at byte 1 is base32hex; decode with base32::HEX`                                                                                                           |
| 데이터 끝을 넘는 비트가 켜짐       | `InvalidByte`    | `base32: 'Z' at byte 1 sets bits past the end of the data; the last character must be 'Y'`                                                                              |
| 1, 3, 6글자인 base32 마지막 묶음   | `InvalidLength`  | `base32: text is cut short at byte 2; a last group has 2, 4, 5, 7 or 8 characters, not 3`                                                                               |
| hex 숫자 두 개가 뒤따르지 않는 `%` | `InvalidByte`    | `percent: '%' at byte 0 is followed by 'G', not two hex digits; write a '%' itself as %25`                                                                              |
| 끝에서 잘린 `%`                    | `InvalidLength`  | `percent: '%' at byte 3 is cut short; an escape is '%' and two hex digits, and a '%' itself is written %25`                                                             |
| UTF-8이 아닌 디코딩 결과           | `InvalidUtf8`    | `percent: the text decodes to bytes that are not UTF-8, from byte 2; escape each UTF-8 byte of the text, as %C3%A9 for U+00E9, or decode to bytes with percent::decode` |

hex 길이가 홀수이면 위치는 마지막 숫자, 패딩이 없으면 텍스트의 끝, 패딩 길이가 틀리면 첫 `=`입니다. 공백이나 출력 가능한 ASCII 밖의 바이트는 그 값으로 보입니다(`byte 0x20`, `byte 0x0a`). 모든 인코딩에서 디코더는 처음부터 훑으며 글자 에러를 길이나 패딩 에러보다 먼저 보고합니다. hex `"0g1"`은 홀수 길이가 아니라 바이트 1의 `InvalidByte`입니다. base32는 패딩과 길이를 base64처럼 보고하되 묶음이 8글자입니다. 깨진 이스케이프의 위치는 첫 잘못된 숫자이고, 텍스트가 끝나 버렸으면 `%`입니다. UTF-8이 아닌 텍스트의 위치는 잘못된 시퀀스가 시작하는 이스케이프나 바이트입니다.

## 2.22.6. 다른 언어와 비교

| 언어   | Hex                          | Base64                                                                     |
| ------ | ---------------------------- | -------------------------------------------------------------------------- |
| Rust   | 서드파티 `hex` 크레이트      | 서드파티 `base64` 크레이트(`STANDARD`, `URL_SAFE_NO_PAD` 등 engine)        |
| Python | `bytes.hex`, `bytes.fromhex` | `base64.b64encode`, `base64.urlsafe_b64encode`, ...                        |
| Go     | `encoding/hex`               | `encoding/base64` (`StdEncoding`, `RawURLEncoding`, ...)                   |
| Zig    | `std.fmt.hex`                | `std.base64` (`standard`, `url_safe_no_pad`, ...)                          |
| Nabi   | `hex::encode`, `hex::decode` | `base64::encode`, `base64::decode` (`STANDARD`, `URL_SAFE_NO_PAD` 등 코덱) |

Nabi는 Go와 Zig처럼 인코딩마다 모듈을 하나 두고, 변형을 플래그가 아니라 코덱 값으로 고릅니다. 흔한 경우를 위한 `str` 형태와, 할당하지 않는 버퍼 형태(`_into`)를 함께 둡니다. 패딩 정책은 Kotlin의 `PaddingOption`처럼 양쪽을 모두 정하므로, `STANDARD`는 패딩을 쓰면서도 패딩 없는 텍스트를 받습니다.

| 언어   | Base32                                                         | 퍼센트 인코딩                                                        |
| ------ | -------------------------------------------------------------- | -------------------------------------------------------------------- |
| Rust   | 서드파티 `data-encoding` 크레이트                              | 서드파티 `percent-encoding` 크레이트(`AsciiSet`)와 `form_urlencoded` |
| Python | `base64.b32encode`, `base64.b32hexencode`                      | `urllib.parse.quote(s, safe=...)`, `quote_plus`, `unquote`           |
| Go     | `encoding/base32` (`StdEncoding`, `HexEncoding`)               | `net/url` (`PathEscape`, `QueryEscape`, `PathUnescape`)              |
| Nabi   | `base32::encode`, `base32::decode` (`STANDARD`, `HEX` 등 코덱) | `percent::encode(x, EncodeSet::Path)`, `decode_str`, `decode_form`   |

Python의 `quote`, Go의 `url.PathEscape`처럼 집합은 URI의 부분마다 고릅니다. 깨진 이스케이프를 그대로 통과시키는 Python의 `unquote`와 달리 `percent::decode`는 에러를 던지므로, 오타가 다른 텍스트로 조용히 디코딩되지 않습니다.
