# 2.29. `tuple::` - tuple trait implementations

`core::tuple` gives tuples their traits. The tuple type itself, `(A, B, ..)`, is part of the language ([2.9.6](209-collections.md)); this module declares no items of its own, only implementations, for every tuple of 1 to 12 elements.

```nabi
// core::tuple, for each arity from (A,) to (A, B, C, D, E, F, G, H, I, J, K, L)
impl<A: Clone, B: Clone, ..> Clone for (A, B, ..);
impl<A: Copy, B: Copy, ..> Copy for (A, B, ..);
impl<A: Default, B: Default, ..> Default for (A, B, ..);
impl<A: Debug, B: Debug, ..> Debug for (A, B, ..);
impl<A: PartialEq, B: PartialEq, ..> PartialEq for (A, B, ..);
impl<A: Eq, B: Eq, ..> Eq for (A, B, ..);
impl<A: Hash, B: Hash, ..> Hash for (A, B, ..);
impl<A: PartialEq + PartialOrd, B: PartialEq + PartialOrd, ..> PartialOrd for (A, B, ..);
impl<A: Ord, B: Ord, ..> Ord for (A, B, ..);
```

A tuple has a trait when every element type has it; a tuple with one element that lacks it does not. Tuples of more than 12 elements have none of these traits, and there is no `Display` for any tuple: format one with `{:?}` or write the parts.

## 2.29.1. Component-wise traits

- **`Clone`** clones each element; **`Copy`** holds when every element is `Copy`.
- **`Default`** is the tuple of the elements' defaults: `(i32, str, bool)` defaults to `(0, "", false)`.
- **`PartialEq`** compares element by element, from the first, and stops at the first pair that differs; `Eq` follows from the elements.
- **`Hash`** feeds the elements to the hasher in order, so equal tuples hash equally.

```nabi
let d: (i32, str, bool) = Default::default();   //→ (0, "", false)
let same = (1, "a") == (1, "a");                  //→ true
```

## 2.29.2. Ordering

`PartialOrd` and `Ord` are lexicographic: the first elements that differ decide, and later elements are compared only when all earlier ones are equal. `<`, `<=`, `>` and `>=` work on tuples directly, and a `List` of tuples sorts by the first element, then the second, and so on.

```nabi
(1, "b") < (1, "c");            //→ true: the first elements are equal, "b" < "c"
(1, 9) < (2, 0);                //→ true: 1 < 2 decides
(1, 2).cmp((1, 3));             //→ Ordering::Less
```

`PartialOrd` needs `PartialEq` of each element as well, since it tests `!=` to find the deciding pair. With floats, a `NaN` element makes `<` and `>` false at that position, as for the floats themselves.

## 2.29.3. `Debug`

`{:?}` writes the elements in parentheses, separated by `, `. A one-element tuple keeps its trailing comma, as it is written in source. `{:#?}` writes one element a line, indented, each followed by `,`.

```nabi
println(f"{(1, "a", true):?}");    // (1, "a", true)
println(f"{(1,):?}");              // (1,)
println(f"{(1, 2):#?}");
```

```text
(
    1,
    2,
)
```
