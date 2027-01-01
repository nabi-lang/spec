# 3.11. Patterns

A pattern checks a value by shape while binding parts of it to variables. Patterns appear in several positions: the arms of the [`match` expression](312-match-expression.md), `if let` of the [`if` expression](310-if-expression.md), the `let` left-hand side of [destructuring assignment](315-destructuring.md), and others.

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

## 3.11.1. Kinds of patterns

### Literal patterns

A literal pattern compares the value with a constant.

```nabi
0
3.14f64
"hello"
true
none
'A'
```

Every literal form from [numeric literals](../001-lexical/106-numeric-literals.md) to [boolean and sentinel literals](../001-lexical/109-other-literals.md) may appear in pattern position; matching uses equality comparison (`==`). So a float literal pattern `0.0` also matches `-0.0`, and no literal matches a NaN: test it in a guard (`x if x.is_nan() =>`). On an `int`, an integer literal may have any size; on a fixed-width integer, `i128` and `u128` included, one outside the type's range is a compile error. On a sum scrutinee, a literal or range pattern matches the member type it fits (`1` matches the `i32` member of `i32 | str`).

### Identifier patterns (bindings)

An identifier pattern introduces a new variable as it matches.

```nabi
x
count
name
```

It always matches, whatever the value, and binds the value to the identifier. It must not collide with a reserved word of [keywords](../001-lexical/105-keywords.md). If a bare name resolves to an `enum` variant imported with `use`, it is not a binding but an `enum` pattern for that variant ([5.5.7](../005-modules/505-use.md#importing-enum-variants)). A bare name that is a variant of the scrutinee's `enum` type is that variant too, imported or not ([2.4.8](../002-types/204-enum.md#248-bare-variants-from-the-expected-type)); a variant with a payload is matched with its payload pattern (`V(..)`).

A name that resolves to a `const` or `static`, whatever its case (`LIMIT`, `limit`), or a capitalised name within two edits of a variant of the scrutinee's `enum` type (`Gren` for `Green`), is a compile error: as a binding it would match every value. To compare with a constant, write a guard: `x if x == LIMIT`; for a variant, write its path. Any other capitalised binding (`Foo =>`) is a plain binding, and gets the `non_snake_case` lint.

```nabi
const LIMIT: i32 = 5;
match n {
    LIMIT => ..,              // ERROR (E0103): `LIMIT` here would be a binding that matches every value
    x if x == LIMIT => ..,    // compares with the const
    _ => ..,
}
```

### Wildcard pattern: `_`

```nabi
_
```

The wildcard pattern also always matches, but discards the value instead of binding it. Use it to ignore a part explicitly.

A typed wildcard `_: T` matches only when the value is `T`, like a type-check pattern, and binds nothing.

```nabi
match v {
    _: i32 => "int",          // matches if i32, no binding
    _ => "other",
}
```

### Type-Check patterns: ` name: Type`

```nabi
n: i32
v: User
```

A type-check pattern matches only when the value of the dynamic slot or sum type on the left is of the given type. On a match, the value narrowed to that type is bound to the identifier.

This pattern expresses the narrowing mechanism of the [`any` slot](../002-types/202-any-slot.md) and [sum types](../002-types/206-sum-types.md) in pattern form.

The type after `:` is a full `type_expr`, so it includes `|`. `n: i32 | i64` is a single type-check pattern narrowing the value to the sum `i32 | i64`. An or-pattern of type-check patterns is written with parentheses: `(n: i32) | (m: i64)`. `v: A | B` on a value of plain type `A` always matches; `v` is the value as `A | B`.

```nabi
match v {
    n: i32 => use_int(n),       // matches if v is i32
    s: str => use_str(s),       // matches if v is str
}
```

### Tuple patterns

```nabi
(a, b)
(_, second)
(first, ..rest)
(..init, last)
(head, ..mid, tail)
(..)
```

`(p)` is a grouping pattern, the same as `p`, not a tuple. A one-element tuple is written with a trailing comma: `(p,)`. Tuple types (`(T,)`) and tuple expressions (`(e,)`) follow the same rule.

A tuple pattern matches each element of the tuple with a subpattern. `..` is the rest pattern, used to ignore part of the tuple or bind it to a single variable. `..` may appear at most once in a pattern, and the length must match the value (with `..` the length matches freely).

### Slice patterns

```nabi
[]
[x]
[first, ..rest]
[.., last]
[first, .., last]
[0, n]
[[a, b], ..]
```

A slice pattern matches a `List<T>`, `Slice<T>`, `SliceMut<T>` or fixed array `[T; N]` by its elements, and a sum with one such member by that member. Without `..` it matches a value of exactly as many elements as it has items; with `..` (at most once) a value of at least the items around it, the elements between them being any. `..name` binds those elements: the slice `xs[a:b]` of the value ([3.6](306-indexing-and-slicing.md)), a `Slice<T>` that shares the elements. Each item matches the element at its position, counted from the front before the `..` and from the back after it, read as `xs[i]` reads it: a copy of the element, as a tuple pattern binds a copy of its part.

On a fixed array the length is known: a pattern whose items do not fit it is a compile error (E0101), and `let [a, b, c] = arr;` or `let [first, ..rest] = arr;` destructures it. A list or slice's length is known only at run time, so a `let` takes it apart with `let .. else` ([3.16](316-let-else.md)).

Exhaustiveness counts lengths: `[]`, `[x]` and `[x, y, ..]` cover every list, and a match that misses a length names it (`` `[_, _, ..]` not covered ``).

### `enum` patterns

```nabi
Circle(r)
Rectangle(w, h)
Pending
Click { x, y }
Click { x, .. }
Rectangle(..)
Rectangle(w, ..)
```

An `enum` pattern starts with a variant name. A tuple variant uses positional subpatterns (`Circle(r)`), a named variant uses field names and subpatterns (`Click { x, y }`), and a unit variant uses just the name (`Pending`). A tuple variant pattern may use the rest `..` once (`V(..)`, `V(a, ..)`, `V(.., z)`).

> [!NOTE]
> What other languages express as `Option<T>` is expressed in Nabi as `T | none` of [sum types](../002-types/206-sum-types.md). There are therefore no `enum` variant patterns like `Some(v)` or `None`. Matching on `T | none` uses a type-check pattern (`v: T`) and a literal pattern (`none`).

### `struct` patterns

```nabi
Point { x, y }
Point { x, .. }
Point { x: px, y: py }
Point { x, y: 0.0 }      // y matches a literal, x is bound
```

A `struct` pattern consists of the `struct` name and field subpatterns inside `{ ... }`. When the field name and the binding variable name are the same, it can be abbreviated: `Point { x }` is the same as `Point { x: x }`. `..` ignores the remaining fields.

### Type patterns (simple)

```nabi
i32
f64
bool
```

If the scrutinee is a sum type or `any`, a bare type name (`f64 =>`, `i32 | str =>`) is a type pattern that only checks whether the value has that type and binds nothing. For any other scrutinee, the same name is an identifier pattern (binding).

### Range patterns

```nabi
1..5
1..=5
1..
..5
..=5
'a'..='z'
```

The tokens of [range expressions](307-range-expressions.md) are used as is in pattern position, and the pattern matches if the value lies within the range. A range may be open at one end: `lo..` matches `lo` and everything above it, `..hi` everything below `hi`, and `..=hi` also `hi`. Range patterns can be used with every integer type, `int`, `i128` and `u128` included, and with `char` (`'a'..='z'`). In a tuple or slice pattern, `..5` is a range, while `..` and `..name` are the rest.

```nabi
match n {                                  // n: int
    ..0 => "negative",
    0..1_000_000_000_000_000_000_000 => "small",
    1_000_000_000_000_000_000_000.. => "large",
}
```

### Bit patterns

```nabi
0b01_ddd_sss        // the top bits are 01; d and s are three bits each
0b1???_????         // the top bit is 1
```

A bit pattern is written like a binary literal and describes every bit of a fixed-width integer (`i8` to `i64`, `u8` to `u64`), highest first. `0` and `1` match that bit, `?` matches either, and a lowercase letter matches either and binds the bit to the variable of that name. `_` separates digits and counts as no bit.

A variable has the scrutinee's type and holds its bits as a number from 0 up. A letter used in several places joins its bits, the first the highest.

The pattern must have exactly as many bits as the type (E0100). `usize` and `isize` take none, since their width is the target's; convert the value first. A word after `0b` with a letter or a `?` is a bit pattern only in pattern position; elsewhere it is an error, unless the letters are a registered [literal suffix](../001-lexical/106-numeric-literals.md).

Bit patterns count for exhaustiveness and unreachable arms together with literals and ranges ([3.12.5](312-match-expression.md)). One without a `0` or `1` always matches, so `let` takes it.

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

### Or-Patterns

```nabi
1 | 2 | 3
"yes" | "y" | "Y"
Pending | Circle(0.0f64)
```

An or-pattern combines several subpatterns with `|`; the whole matches if any subpattern matches. The variables bound by the subpatterns must all have the same names and types.

```nabi
match v {
    Ok(x) | OkAlt(x) => consume(x), // both variants bind the same name x with the same type
}
```

### Binding patterns: `name @ pat`

```nabi
n @ 1..=9
p @ Point { x: 0, .. }
```

`name @ pat` binds the whole value to `name` if the subpattern `pat` matches. The bindings inside `pat` are also created. An or-pattern is wrapped in parentheses, as in `n @ (1 | 2)`. Binding patterns may be used not only in `match` but also in the patterns of `let` and `for`.

```nabi
match age {
    n @ 0..=17 => f"minor {n}",
    n          => f"adult {n}",     // every other age
}
```

## 3.11.2. Guards

```nabi
pattern if condition
```

A guard is a `bool` condition checked after the pattern matches; if the condition is `false`, the arm counts as a failed match.

```nabi
match (x, y) {
    (a, b) if a == b => "equal",
    (a, b) if a > b  => "first bigger",
    _                => "second bigger",
}
```

A guard is a `bool` expression with the same meaning as the condition of the [`if` expression](310-if-expression.md).

## 3.11.3. Exhaustiveness checking

Exhaustiveness checking verifies that a set of patterns covers every possible input; the exact rules are defined in the [`match` expression](312-match-expression.md).

In short, a match on a closed sum type or an `enum` must cover every variant, or cover the rest with a wildcard, identifier pattern, or type pattern. Slice patterns cover lengths: every length up to the longest item count, and a `..` pattern the lengths from its item count on.

## 3.11.4. Consistency of variable bindings in or-patterns

```nabi
(v: i32) | (_: i32) => v    // ERROR (E0102): one side binds, the other ignores
(n: i32) | (n: i64) => ...  // ERROR (E0102): n has different types; the diagnostic suggests n: i32 | i64
n: i32 | i64 => ...         // OK: n: i32 | i64
A(x) | B(y) => ...          // ERROR (E0102): x / y are asymmetric
```

Every subpattern of an or-pattern must bind variables of the same names with the same types. A name has a single type across all alternatives.

## 3.11.5. Summary of pattern positions

| Position            | Form                                         |
| ------------------- | -------------------------------------------- |
| `match` arm         | `match v { pattern => expr, ... }`           |
| `if let`            | `if let pattern = expr { ... } else { ... }` |
| `let-else`          | `let pattern = expr else { ... };`           |
| `let` destructuring | `let pattern = expr;`                        |
| `for` loop          | `for pattern in iter { ... }`                |

Which patterns each position allows is defined in that position's specification. Some positions allow refutable patterns; others allow only irrefutable patterns.

## 3.11.6. Refutable and irrefutable

A refutable pattern is one whose match can fail: literals, `enum` variants, type checks, ranges, and so on. An irrefutable pattern always matches: identifiers, wildcards, and tuples or `struct`s whose destructured shape is guaranteed by the type.

`let` destructuring allows only irrefutable patterns, whereas `match`, `if let`, and `let-else` allow both.
