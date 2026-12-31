# 3.11. 패턴

패턴은 값의 모양을 검사하면서 그 일부를 변수에 바인딩하는 구조입니다. [`match` 표현식](312-match-expression.md)의 가지, [`if` 표현식](310-if-expression.md)의 `if let`, [분해 대입](315-destructuring.md)의 `let` 좌변 등 여러 자리에 나옵니다.

```
pattern         ::= or_pattern
or_pattern      ::= unary_pattern ("|" unary_pattern)*
unary_pattern   ::= literal_pattern
                  | identifier_pattern
                  | "_"                                  // wildcard
                  | "_" ":" type_expr                    // typed wildcard
                  | type_check_pattern
                  | type_pattern
                  | tuple_pattern
                  | slice_pattern
                  | struct_pattern
                  | enum_variant_pattern
                  | range_pattern
                  | bit_pattern
                  | binding_pattern
                  | "(" pattern ")"                      // grouping
literal_pattern ::= "-"? numeric_lit | string_lit | char_lit | sentinel_lit
identifier_pattern  ::= identifier                       // a binding
type_pattern    ::= identifier                           // a type name, on a sum or `any` scrutinee
binding_pattern ::= identifier "@" unary_pattern
type_check_pattern  ::= identifier ":" type_expr
tuple_pattern   ::= "(" (rest_item ("," rest_item)* ","?)? ")"
slice_pattern   ::= "[" (rest_item ("," rest_item)* ","?)? "]"
rest_item       ::= pattern | ".." identifier?           // ".." at most once
struct_pattern  ::= path "{" struct_fields? "}"
struct_fields   ::= field_pattern ("," field_pattern)* ("," ".." | ",")?
                  | ".."
field_pattern   ::= identifier (":" pattern)?
enum_variant_pattern ::= path ("(" (pattern | "..") ("," (pattern | ".."))* ","? ")")?   // ".." at most once
range_pattern   ::= literal_pattern (".." | "..=") literal_pattern
                  | literal_pattern ".."
                  | (".." | "..=") literal_pattern
bit_pattern     ::= "0b" ("0" | "1" | "?" | "_" | "a".."z")+   // at least one letter or "?"
irrefutable_pattern ::= pattern                          // one that always matches (3.11.6)
```

## 3.11.1. 패턴 종류

### 리터럴 패턴

리터럴 패턴은 값을 상수와 비교합니다.

```nabi
0
3.14f64
"hello"
true
none
'A'
```

[숫자 리터럴](../001-lexical/106-numeric-literals.md)부터 [진리값과 센티넬 리터럴](../001-lexical/109-other-literals.md)까지 모든 리터럴 형식이 패턴 자리에 올 수 있고, 매칭은 동등성 비교(`==`)로 합니다. 그래서 부동소수 리터럴 패턴 `0.0`은 `-0.0`과도 매칭하고, 어떤 리터럴도 NaN과는 매칭하지 않습니다. NaN은 가드에서 검사합니다(`x if x.is_nan() =>`). `int`를 매칭하는 정수 리터럴은 크기에 제한이 없습니다. `i128`과 `u128`을 포함한 고정 폭 정수에서는 타입의 범위를 벗어난 리터럴이 컴파일 에러입니다. 피검사 식이 합 타입이면 리터럴 / 범위 패턴은 자신이 들어맞는 항 타입과 매칭합니다(`1`은 `i32 | str`의 `i32` 항).

### 식별자 패턴(바인딩)

식별자 패턴은 매칭하면서 새 변수를 도입합니다.

```nabi
x
count
name
```

값이 무엇이든 항상 매칭되고, 그 값을 식별자에 바인딩합니다. [키워드](../001-lexical/105-keywords.md)의 예약어와 겹치면 안 됩니다. 맨 이름이 `use`로 가져온 `enum` 변형으로 해소되면 바인딩이 아니라 그 변형의 `enum` 패턴이 됩니다([5.5.7](../005-modules/505-use.md#enum-변형-가져오기)). 피검사 식 `enum` 타입의 변형인 맨 이름도 가져왔든 아니든 그 변형입니다([2.4.8](../002-types/204-enum.md#248-기대-타입으로-정하는-맨-변형)). 페이로드가 있는 변형은 페이로드 패턴(`V(..)`)과 함께 매칭합니다.

대소문자와 관계없이 `const`나 `static`으로 해소되는 이름(`LIMIT`, `limit`), 또는 대문자로 시작하며 피검사 식 `enum` 타입의 변형과 편집 거리 2 이내인 이름(`Green`에 대한 `Gren`)은 컴파일 에러입니다. 바인딩이 되면 모든 값에 매칭되기 때문입니다. 상수와 비교하려면 가드를 씁니다: `x if x == LIMIT`. 변형이라면 그 경로를 씁니다. 그 밖의 대문자 바인딩(`Foo =>`)은 그냥 바인딩이고 `non_snake_case` 린트가 붙습니다.

```nabi
const LIMIT: i32 = 5;
match n {
    LIMIT => ..,              // ERROR (E0103): 여기서 `LIMIT`은 모든 값에 매칭되는 바인딩이 됨
    x if x == LIMIT => ..,    // 상수와 비교
    _ => ..,
}
```

### 와일드카드 패턴: `_`

```nabi
_
```

와일드카드 패턴도 값이 무엇이든 항상 매칭되지만, 값을 바인딩하지 않고 버립니다. 쓰지 않을 부분을 명시적으로 무시할 때 씁니다.

타입을 붙인 와일드카드 `_: T`는 타입 검사 패턴처럼 값이 `T`일 때만 매칭되고, 아무것도 바인딩하지 않습니다.

```nabi
match v {
    _: i32 => "int",          // i32 이면 매칭, 바인딩 없음
    _ => "other",
}
```

### 타입 검사 패턴: ` name: Type`

```nabi
n: i32
v: User
```

타입 검사 패턴은 왼쪽 동적 슬롯이나 합 타입의 값이 지정한 타입일 때만 매칭됩니다. 매칭되면 그 타입으로 좁혀진 값이 식별자에 바인딩됩니다.

이 패턴은 [`any` 슬롯](../002-types/202-any-slot.md)과 [합 타입](../002-types/206-sum-types.md)의 좁히기 메커니즘을 패턴 형태로 쓴 것입니다.

`:` 뒤의 타입은 `type_expr` 전체이므로 `|`를 포함합니다. `n: i32 | i64`는 값을 합 타입 `i32 | i64`로 좁히는 타입 검사 패턴 하나입니다. 타입 검사 패턴 여럿을 or 패턴으로 묶으려면 `(n: i32) | (m: i64)`처럼 괄호를 씁니다. 일반 타입 `A`의 값에 `v: A | B`를 쓰면 항상 매칭되고, `v`는 그 값을 `A | B`로 본 것입니다.

```nabi
match v {
    n: i32 => use_int(n),       // v 가 i32 면 매칭
    s: str => use_str(s),       // v 가 str 면 매칭
}
```

### 튜플 패턴

```nabi
(a, b)
(_, second)
(first, ..rest)
(..init, last)
(head, ..mid, tail)
(..)
```

`(p)`는 그룹 패턴으로 `p`와 같으며, 튜플이 아닙니다. 항이 하나인 튜플은 후행 콤마를 붙여 `(p,)`로 씁니다. 튜플 타입(`(T,)`)과 튜플 식(`(e,)`)도 같은 규칙을 따릅니다.

튜플 패턴은 튜플의 각 항을 부분 패턴으로 매칭합니다. `..`는 나머지 패턴으로, 튜플의 일부를 무시하거나 변수 하나에 묶을 때 씁니다. `..`는 한 패턴에 한 번까지만 쓸 수 있습니다. 길이는 값과 일치해야 하며, `..`가 있으면 길이를 맞추지 않아도 됩니다.

### 슬라이스 패턴

```nabi
[]
[x]
[first, ..rest]
[.., last]
[first, .., last]
[0, n]
[[a, b], ..]
```

슬라이스 패턴은 `List<T>`, `Slice<T>`, `SliceMut<T>`, 고정 배열 `[T; N]`을 원소로 매칭하고, 그런 멤버가 하나인 합은 그 멤버로 매칭합니다. `..`가 없으면 항 수와 원소 수가 같은 값에, `..`가 있으면(한 번까지) 그 앞뒤 항 수 이상인 값에 맞고, 그 사이 원소는 무엇이든 됩니다. `..name`은 그 원소들을 묶습니다. 값의 슬라이스 `xs[a:b]`([3.6](306-indexing-and-slicing.md))이며, 원소를 공유하는 `Slice<T>`입니다. 각 항은 `..` 앞에서는 앞에서부터, 뒤에서는 뒤에서부터 센 자리의 원소에 매칭하고, 원소는 `xs[i]`가 읽는 대로 읽습니다. 튜플 패턴이 부분의 복사본을 묶듯 원소의 복사본입니다.

고정 배열은 길이를 알기에, 항이 길이에 맞지 않는 패턴은 컴파일 오류(E0101)이고 `let [a, b, c] = arr;`나 `let [first, ..rest] = arr;`로 분해할 수 있습니다. 리스트와 슬라이스의 길이는 실행 중에만 알 수 있으므로 `let`으로 분해할 때는 `let .. else`([3.16](316-let-else.md))를 씁니다.

완전성 검사는 길이를 셉니다. `[]`, `[x]`, `[x, y, ..]`는 모든 리스트를 덮고, 빠진 길이가 있는 `match`는 그 길이를 알려 줍니다(`` `[_, _, ..]` not covered ``).

### `enum` 패턴

```nabi
Circle(r)
Rectangle(w, h)
Pending
Click { x, y }
Click { x, .. }
Rectangle(..)
Rectangle(w, ..)
```

`enum` 패턴은 변형 이름으로 시작합니다. 튜플 변형은 위치 부분 패턴(`Circle(r)`)으로 씁니다. 이름 붙은 필드 변형은 필드 이름과 부분 패턴(`Click { x, y }`)으로, unit 변형은 이름만(`Pending`)으로 씁니다. 튜플 변형 패턴에는 나머지 `..`를 한 번 쓸 수 있습니다(`V(..)`, `V(a, ..)`, `V(.., z)`).

> [!NOTE]
> 다른 언어에서 `Option<T>`로 쓰는 것을 Nabi에서는 [합 타입](../002-types/206-sum-types.md)의 `T | none`으로 씁니다. 따라서 `Some(v)`나 `None` 같은 `enum` 변형 패턴은 없습니다. `T | none`은 타입 검사 패턴(`v: T`)과 리터럴 패턴(`none`)으로 매칭합니다.

### `struct` 패턴

```nabi
Point { x, y }
Point { x, .. }
Point { x: px, y: py }
Point { x, y: 0.0 }      // y 는 리터럴 매칭, x 는 바인딩
```

`struct` 패턴은 `struct` 이름과 `{ ... }` 안의 필드 부분 패턴으로 이루어집니다. 필드 이름과 바인딩 변수 이름이 같으면 줄여 쓸 수 있습니다. `Point { x }`는 `Point { x: x }`와 같습니다. `..`로 나머지 필드를 무시할 수 있습니다.

### 단순 타입 패턴

```nabi
i32
f64
bool
```

피검사 식이 합 타입이나 `any`이면, 맨 타입 이름(`f64 =>`, `i32 | str =>`)은 값이 그 타입인지만 검사하고 아무것도 바인딩하지 않는 타입 패턴입니다. 다른 피검사 식에서는 같은 이름이 식별자 패턴(바인딩)입니다.

### 범위 패턴

```nabi
1..5
1..=5
1..
..5
..=5
'a'..='z'
```

[범위 표현식](307-range-expressions.md)의 토큰을 패턴 자리에서 그대로 씁니다. 값이 범위 안에 있으면 매칭됩니다. 범위는 한쪽 끝을 비워 둘 수 있습니다. `lo..`는 `lo`와 그보다 큰 모든 값, `..hi`는 `hi`보다 작은 모든 값과 매칭하고, `..=hi`는 `hi`까지 포함합니다. 범위 패턴은 `int`, `i128`, `u128`을 포함한 모든 정수 타입과 `char`에 쓸 수 있습니다(`'a'..='z'`). 튜플이나 슬라이스 패턴 안에서 `..5`는 범위이고, `..`와 `..name`은 나머지입니다.

```nabi
match n {                                  // n: int
    ..0 => "negative",
    0..1_000_000_000_000_000_000_000 => "small",
    1_000_000_000_000_000_000_000.. => "large",
}
```

### 비트 패턴

```nabi
0b01_ddd_sss        // the top bits are 01; d and s are three bits each
0b1???_????         // the top bit is 1
```

비트 패턴은 2진 리터럴처럼 쓰고, 고정 폭 정수(`i8`~`i64`, `u8`~`u64`)의 모든 비트를 높은 비트부터 적습니다. `0`과 `1`은 그 비트와 매칭하고, `?`는 어느 쪽이든 매칭합니다. 소문자는 어느 쪽이든 매칭하면서 그 비트를 같은 이름의 변수에 바인딩합니다. `_`는 자리를 나누기만 하고 비트로 세지 않습니다.

변수는 매칭 대상과 같은 타입이고, 묶은 비트를 0부터 시작하는 수로 담습니다. 한 글자를 여러 곳에 쓰면 먼저 나온 것을 높은 자리로 하여 비트를 이어 붙입니다.

패턴의 비트 수는 타입의 비트 수와 정확히 같아야 합니다(E0100). `usize`와 `isize`는 폭이 타깃에 따라 다르므로 비트 패턴을 쓸 수 없습니다. 먼저 값을 변환하십시오. `0b` 뒤에 글자나 `?`가 있는 단어는 패턴 자리에서만 비트 패턴입니다. 다른 자리에서는 그 글자가 등록된 [리터럴 접미사](../001-lexical/106-numeric-literals.md)가 아니면 에러입니다.

완전성과 도달 불가능 가지를 검사할 때 비트 패턴은 리터럴, 범위와 함께 계산합니다([3.12.5](312-match-expression.md)). `0`이나 `1`이 하나도 없는 비트 패턴은 항상 매칭되므로 `let`에 쓸 수 있습니다.

```nabi
match op {                                  // op: u8
    0b0111_0110 => "halt",
    0b01_ddd_sss => f"ld {reg(d)}, {reg(s)}",
    0b10_ooo_sss => f"alu {o}, {reg(s)}",
    0b00??_???? | 0b11??_???? => "other",   // no gap: exhaustive
}

match word {                                // word: u32
    0biiiiiii_ttttt_sssss_010_iiiii_0100011 => store(s, t, i),   // i: 12 bits
    _ => illegal(),
}

let 0bhhhh_llll = byte;                     // byte: u8
```

### or 패턴

```nabi
1 | 2 | 3
"yes" | "y" | "Y"
Pending | Circle(0.0f64)
```

or 패턴은 여러 부분 패턴을 `|`로 묶습니다. 부분 패턴 중 하나라도 매칭되면 전체가 매칭됩니다. 부분 패턴이 바인딩하는 변수는 이름과 타입이 모두 같아야 합니다.

```nabi
match v {
    Ok(x) | OkAlt(x) => consume(x), // 두 변형 모두 같은 이름 x 의 같은 타입에 바인딩
}
```

### 바인딩 패턴: `name @ pat`

```nabi
n @ 1..=9
p @ Point { x: 0, .. }
```

`name @ pat`은 부분 패턴 `pat`이 매칭되면 값 전체를 `name`에 바인딩합니다. `pat` 안의 바인딩도 함께 만들어집니다. or 패턴은 `n @ (1 | 2)`처럼 괄호로 묶어 씁니다. 바인딩 패턴은 `match`뿐 아니라 `let`과 `for`의 패턴에도 쓸 수 있습니다.

```nabi
match age {
    n @ 0..=17 => f"minor {n}",
    n          => f"adult {n}",     // 나머지 모든 나이
}
```

## 3.11.2. 가드

```nabi
pattern if condition
```

가드는 패턴이 매칭된 뒤에 추가로 검사하는 `bool` 조건입니다. 조건이 `false`이면 그 가지는 매칭에 실패한 것으로 봅니다.

```nabi
match (x, y) {
    (a, b) if a == b => "equal",
    (a, b) if a > b  => "first bigger",
    _                => "second bigger",
}
```

가드는 [`if` 표현식](310-if-expression.md)의 조건과 의미가 같은 `bool` 타입 표현식입니다.

## 3.11.3. 완전성 검사

완전성 검사는 패턴 집합이 가능한 모든 입력을 덮는지 확인합니다. 정확한 규칙은 [`match` 표현식](312-match-expression.md)에서 정의합니다.

요약하면 닫힌 합 타입이나 `enum`을 매칭할 때는 모든 변형을 덮거나, 와일드카드, 식별자 패턴, 타입 패턴으로 나머지를 덮어야 합니다. 슬라이스 패턴은 길이를 덮습니다. 가장 긴 항 수까지의 각 길이를, `..` 패턴은 그 항 수 이상의 길이를 덮습니다.

## 3.11.4. or 패턴의 변수 바인딩 일관성

```nabi
(v: i32) | (_: i32) => v    // ERROR (E0102): 한쪽은 바인딩, 한쪽은 무시
(n: i32) | (n: i64) => ...  // ERROR (E0102): n 의 타입이 다름. 진단은 n: i32 | i64 를 제안
n: i32 | i64 => ...         // OK: n: i32 | i64
A(x) | B(y) => ...          // ERROR (E0102): x / y 가 비대칭
```

or 패턴 안의 모든 부분 패턴은 같은 이름의 변수를 같은 타입으로 바인딩해야 합니다. 한 이름의 타입은 모든 대안에서 같습니다.

## 3.11.5. 패턴 사용 위치 요약

| 위치            | 형태                                         |
| --------------- | -------------------------------------------- |
| `match` 가지    | `match v { pattern => expr, ... }`           |
| `if let`        | `if let pattern = expr { ... } else { ... }` |
| `let-else`      | `let pattern = expr else { ... };`           |
| `let` 분해 대입 | `let pattern = expr;`                        |
| `for` 루프      | `for pattern in iter { ... }`                |

위치마다 어떤 패턴을 허용하는지는 해당 위치의 사양에서 정의합니다. 반증 가능(refutable) 패턴을 허용하는 위치도 있고, 반증 불가능(irrefutable) 패턴만 허용하는 위치도 있습니다.

## 3.11.6. 반증 가능과 반증 불가능

반증 가능 패턴은 매칭이 실패할 수 있는 패턴입니다. 리터럴, `enum` 변형, 타입 검사, 범위 등이 여기에 속합니다. 반증 불가능 패턴은 항상 매칭되는 패턴입니다. 식별자, 와일드카드, 그리고 분해하는 모양을 타입이 보장하는 튜플이나 `struct`가 여기에 속합니다.

`let` 분해 대입은 반증 불가능 패턴만 허용하고, `match`, `if let`, `let-else`는 둘 다 허용합니다.
