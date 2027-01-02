# 9.11. nabi-mir file format

This section defines `<unit>.nabimir`, the file in which `nabic` hands the optimized nabi-mir of one codegen unit to a separately installed code generator ([8.11.13](../008-abi/811-backend-contract.md#81113-separately-installed-code-generators)). It holds everything the code generator contract ([8.11](../008-abi/811-backend-contract.md)) leaves to `nabic`: symbols and their linkage, type layouts, GC types, the safepoint facts, and the target. `nabic`'s own code generator compiles a unit read back from its file into the same object, byte for byte, as from the unit in memory; the toolchain's tests check this on every object format.

`--emit=mir` keeps printing nabi-mir as text for people to read ([9.9.1](909-debug-tools.md#991-intermediate-output---emit)).

## 9.11.1. Binary, not text

The format is binary.

- Its reader is a code generator, not a person: the text of `--emit=mir` is for reading and leaves out what a code generator needs (layouts, symbols, GC types, debug facts). A text form would need a grammar and a parser in every code generator for no reader that benefits from it.
- The optimized nabi-mir of a unit that instantiates much of the standard library is large; integers as LEB128 and every string once keep the file small and quick to write for every unit of every build.
- LEB128 is what LLVM and other code generators already read (`decodeULEB128`), and what `nabic` already writes for its incremental caches.
- NABIHIR ([9.4](904-nabihir-bytecode.md)) is source text because its reader is `nabic`'s parser; this file's reader is a code generator, which has no parser for Nabi.

## 9.11.2. Encodings

| Notation                                                  | Encoding                                                                                                                                          |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `u8`, `u16`, `u32`, `u64` in the header and section table | Fixed width, little-endian                                                                                                                        |
| `u8` elsewhere                                            | One byte                                                                                                                                          |
| `u`                                                       | Unsigned LEB128 (at most 10 bytes, a value of at most 64 bits)                                                                                    |
| `w`                                                       | A 128-bit integer: its low 64 bits as `u`, then its high 64 bits as `u` (a signed value in two's complement)                                      |
| `b`                                                       | One byte: `0` or `1`                                                                                                                              |
| `str`                                                     | A `u` index into the string table (9.11.4); `0` is the empty string                                                                               |
| `opt<T>`                                                  | `b`, then `T` when it is `1`                                                                                                                      |
| `list<T>`                                                 | `u` count, then that many `T`                                                                                                                     |
| `(T, U)`                                                  | `T`, then `U`                                                                                                                                     |
| `ty`                                                      | A `u` index into the type table (9.11.6)                                                                                                          |
| `fn`                                                      | A `u` function id: the `id` of a record of the function table (9.11.9)                                                                            |
| `static`                                                  | A `u` index into the static table (9.11.8)                                                                                                        |
| `local`, `block`                                          | A `u`: the local's or block's number within its function                                                                                          |
| `scope`                                                   | `u` scope, `u` parent scope (`0`: the function's own)                                                                                             |
| `pos`                                                     | A source position: `u` file (9.11.4; `0`: none), `u` line, `u` column (both 1-based; `0`: unknown), `u` start, `u` end (byte offsets in the file) |

A position is where a panic or the debug information names it: the file is the path `path:line:col` shows, after `nabic` has mapped positions in expanded code back to the text they came from. Values in the file are in the target's byte order only where they are bytes of target memory (a constant byte array, 9.11.7); every other number is encoded as above.

## 9.11.3. Layout

```
header (16 bytes)
  magic          4 bytes   "NABM"
  major          u16
  minor          u16
  flags          u32       0
  sections       u32       number of section table entries
section table    sections x 24 bytes
  kind           u32
  reserved       u32       0
  offset         u64       from the start of the file
  size           u64
sections         at their offsets
```

Each section kind appears at most once; `nabic` writes them in kind order. The kinds:

| Kind | Section   | Content |
| ---- | --------- | ------- |
| 1    | strings   | 9.11.4  |
| 2    | files     | 9.11.4  |
| 3    | unit      | 9.11.5  |
| 4    | target    | 9.11.5  |
| 5    | structs   | 9.11.6  |
| 6    | types     | 9.11.6  |
| 7    | GC types  | 9.11.7  |
| 8    | statics   | 9.11.8  |
| 9    | functions | 9.11.9  |
| 10   | debug     | 9.11.11 |

A reader skips a section of a kind it does not know. Sections 1 through 9 are present in every file; 10 only with `-g`. A section refers to strings and types by number, so a reader reads strings and types before the others.

## 9.11.4. Strings and files

**strings**: `u` count, then each string as `u` length and that many bytes of UTF-8. String 0 is the empty string. Each distinct string is stored once.

**files**: `list<str>`, the paths of the build's source files, as panics print them before remapping (9.11.5). File index `i` (from 1) is the `i`-th entry.

## 9.11.5. Unit and target

**unit**:

| Field       | Encoding           | Meaning                                                                                                                                                               |
| ----------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| producer    | `str`              | `nabic <version> (<compiler id>)`, as in NABIHIR ([9.4.4](904-nabihir-bytecode.md#944-header-and-producer))                                                           |
| name        | `str`              | The unit's name: its home module (`<root>` for the package root), or `<module>#k` for a bucket of a library's instances ([9.2.16](902-aot-pipeline.md#codegen-units)) |
| key         | `str`              | The unit's key ([9.2.16](902-aot-pipeline.md#codegen-units))                                                                                                          |
| std         | `b`                | A unit of the standard library's instances                                                                                                                            |
| opt         | `u8`               | `0` `-O0`, `1` `-O1`, `2` `-O2`, `3` `-O3`, `4` `-Os`, `5` `-Oz`                                                                                                      |
| flags       | `u`                | bit 0: overflow checks on; bit 1: `-g`; bit 2: `-C gc-load-barrier`; bit 3: `-C float-reassoc`; bit 4: `--heap-profile`, GC types are named                           |
| placeholder | `str`              | The package hash the program's own symbols carry in this build ([8.11.3](../008-abi/811-backend-contract.md#8113-symbols-and-linkage))                                |
| packages    | `list<(str, str)>` | Each linked package's name and symbol hash; the program's own is the empty name                                                                                       |
| digests     | `list<(str, str)>` | Each linked package's name and SHA-256                                                                                                                                |
| library     | `opt<str>`         | The library being built, when it is one                                                                                                                               |
| prebuilt    | `list<str>`        | Packages linked as prebuilt objects                                                                                                                                   |
| type offset | `u`                | Added to the program's own GC type ids                                                                                                                                |
| C entry     | `b`                | The program's entry is a C `main` of its own                                                                                                                          |
| remap       | `list<(str, str)>` | `--remap-path-prefix` rules, as given: a file path that starts with the first is printed with the second in its place                                                 |

**target**: the target ([0.6.5](../000-meta/006-platform-targets.md#065-target-specifications)) as the fields a code generator reads, then the whole specification:

| Field                                         | Encoding                                                                                                                                                                |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name                                          | `str` (built-in name or the specification file's stem)                                                                                                                  |
| arch, os, env, abi, vendor, family            | `str` each, as `cfg` names them                                                                                                                                         |
| endian                                        | `u8`: `0` little, `1` big                                                                                                                                               |
| pointer width, `wide_align`, max atomic width | `u` each (bits, bytes, bits)                                                                                                                                            |
| C ABI                                         | `u8`: `c_abi` (`Aarch64` 0, `X86_64SysV` 1, `X86_64Win` 2, `X86SysV` 3, `X86Win` 4, `ArmHf` 5, `Wasm32` 6, `Riscv64` 7, `Riscv32` 8, `Ppc64` 9, `S390x` 10, `Other` 11) |
| object format                                 | `u8`: `0` Mach-O, `1` ELF, `2` COFF, `3` wasm                                                                                                                           |
| CPU, features                                 | `str` each, after `-C target-cpu` and `-C target-feature`                                                                                                               |
| C symbol prefix                               | `str`                                                                                                                                                                   |
| stack probes                                  | `u8`: `0` inline, `1` call, `2` none                                                                                                                                    |
| threads                                       | `b`                                                                                                                                                                     |
| specification                                 | `str`: the `TargetSpec { .. }` text `nabic --print target-spec` prints                                                                                                  |

## 9.11.6. Types

**structs**: `list` of struct records, by ascending struct id; a type names a struct by its id.

| Field         | Encoding                | Meaning                                                                                                                                                                                                      |
| ------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| id            | `u`                     | The struct id                                                                                                                                                                                                |
| names         | `opt<(str, list<str>)>` | Its name and field names, for the debug information and messages                                                                                                                                             |
| key           | `opt<str>`              | Its build-independent name, for a struct a slice view reads                                                                                                                                                  |
| repr          | `opt<repr>`             | Its `#[repr(..)]`: `b` C, `b` transparent, `b` packed, `u` align (`0` without), `opt<u8>` enum tag primitive, `u8` C kind (`0` plain, `1` `f16`, `2` `bf16`, `3` SIMD vector, `4` SIMD mask, `5` `__int128`) |
| union members | `opt<list<ty>>`         | For a `union`: its declared fields' types                                                                                                                                                                    |
| debug fields  | `opt<list<dty>>`        | With `-g`: what the debugger shows of each field (9.11.11)                                                                                                                                                   |

**types**: `u` count, then the type records. A record refers only to types before it, so the table can be read in one pass; equal types are one record.

| Tag (`u8`) | Type             | Then                                                                                                         |
| ---------- | ---------------- | ------------------------------------------------------------------------------------------------------------ |
| 0          | `()`             |                                                                                                              |
| 1          | primitive        | `u8` primitive (below)                                                                                       |
| 2          | `any Tr` value   | (the `(u32 tag, payload)` pair of [8.8.9](../008-abi/808-lowering-types.md#889-representation-of-any-slots)) |
| 3          | tuple            | `list<ty>` fields                                                                                            |
| 4          | struct           | `u` struct id, `list<ty>` fields                                                                             |
| 5          | array            | `ty` element, `u` length                                                                                     |
| 6          | function pointer | `list<ty>` parameters, `ty` result                                                                           |
| 7          | GC reference     |                                                                                                              |
| 8          | union            | `list<(u tag, ty)>` variants, `u` words, `u8` kind: `0` a sum's payload, `1` plain                           |

Primitives: `0` `i8`, `1` `i16`, `2` `i32`, `3` `i64`, `4` `isize`, `5` `u8`, `6` `u16`, `7` `u32`, `8` `u64`, `9` `usize`, `10` `f32`, `11` `f64`, `12` `bool`, `13` `c_char`, `14` `char`, `15` `str`.

After its tag and operands each record has its layout, as `nabic` computes it for the target ([8.11.5](../008-abi/811-backend-contract.md#8115-data-layout)):

| Field       | Encoding  | Meaning                                                                                                                                                                                                                 |
| ----------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| size, align | `u`, `u`  | In bytes                                                                                                                                                                                                                |
| offsets     | `list<u>` | Tuples and structs: each field's offset; empty for other types                                                                                                                                                          |
| roots       | `list<u>` | Offsets of the words a shadow-stack frame registers for a local of this type, ascending ([8.11.6](../008-abi/811-backend-contract.md#8116-gc-allocation-roots-and-barriers)); empty when the type holds no GC reference |
| GC          | `b`       | The type holds a GC reference: a store of it into a GC object needs a write barrier                                                                                                                                     |

A function value is the tuple `(code, env)` of a function pointer and a GC reference; a throwing function's carrier is the tuple `(is_err, payload)`; a sum is the tuple `(i32, union)` of kind 0. The type table has no other kinds.

## 9.11.7. GC types and constants

**GC types**: `u` the first id, then a `list` of the program's GC types, each:

| Field  | Encoding  | Meaning                                                                                                                                                |
| ------ | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| symbol | `str`     | The `_Y<pkg>_gctype.<hash>` symbol holding the id at run time ([8.11.3](../008-abi/811-backend-contract.md#8113-symbols-and-linkage))                  |
| table  | `list<u>` | The ScanTable's `u32` words ([8.2.3](../008-abi/802-scan-table.md#823-serialization-format)), for reading only: the shared unit emits and registers it |

The `i`-th type (from 0) has id first id + `i`. An allocating rvalue names no GC type: the code generator finds it by the payload type's ScanTable, as [8.11.6](../008-abi/811-backend-contract.md#8116-gc-allocation-roots-and-barriers) says, and loads its id from the symbol.

After the `list` come the names of types that have none in the nabi-mir, for `--heap-profile`: each a `b` of 1, the `ty` and its name as `str`; a `b` of 0 ends them. In a build without `--heap-profile` there is only the 0.

**Constants** (`const`), by tag `u8`:

| Tag | Constant         | Then                                                |
| --- | ---------------- | --------------------------------------------------- |
| 0   | `()`             |                                                     |
| 1   | `bool`           | `b`                                                 |
| 2   | signed integer   | `w` value, `u8` primitive                           |
| 3   | unsigned integer | `w` value, `u8` primitive                           |
| 4   | float            | `u` bits (an `f32`'s in the low 32), `u8` primitive |
| 5   | `char`           | `u` code point                                      |
| 6   | string           | `str`                                               |
| 7   | bytes            | `u` length, that many bytes                         |
| 8   | none             |                                                     |

A constant takes the type of the place it is used in: an integer constant used as a float is that number converted, and `()` and none are the zero value of that type.

## 9.11.8. Statics

**statics**: `list` of the program's statics:

| Field    | Encoding   | Meaning                                                                                                                                                                                                                        |
| -------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| name     | `str`      | Its item path                                                                                                                                                                                                                  |
| symbol   | `str`      | Its linker symbol ([8.11.3](../008-abi/811-backend-contract.md#8113-symbols-and-linkage))                                                                                                                                      |
| type     | `ty`       |                                                                                                                                                                                                                                |
| flags    | `u`        | bit 0: `mut`; bit 1: defined outside the program (`extern`); bit 2: reached through `__imp_<symbol>` (a DLL's, Windows); bit 3: a C object (`nabi cc`); bit 4: thread-local C object; bit 5: C object visible outside its file |
| init     | `const`    | The initial value, for reading only: the shared unit defines the storage                                                                                                                                                       |
| lazy     | `opt<str>` | A lazy static ([8.11.10](../008-abi/811-backend-contract.md#81110-statics)): its initializer's symbol                                                                                                                          |
| position | `pos`      | The declaration                                                                                                                                                                                                                |

## 9.11.9. Functions

**functions**: `list` of function records: the unit's own functions, then every other function they call or take the address of. An own function has a body; any other is a declaration.

| Field                   | Encoding          | Meaning                                                                                                                                                                                                                                                                                                                                    |
| ----------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| id                      | `u`               | The function id `fn` refers to                                                                                                                                                                                                                                                                                                             |
| name                    | `str`             | The nabi-mir name                                                                                                                                                                                                                                                                                                                          |
| symbol                  | `str`             | Its linker symbol                                                                                                                                                                                                                                                                                                                          |
| defined                 | `b`               | The unit defines it: a body follows                                                                                                                                                                                                                                                                                                        |
| flags                   | `u`               | below                                                                                                                                                                                                                                                                                                                                      |
| linkage                 | `u8`              | `0` defined in this build, `1` `extern` (C or `extern "nabi"`), `2` in a prebuilt object                                                                                                                                                                                                                                                   |
| role                    | `u8`              | `0` plain, `1` the user's `main` (the shared unit's C `main` calls it), `2` the `any` dispatcher, `3` an `extern "C"` definition                                                                                                                                                                                                           |
| inline                  | `u8`              | `0` auto, `1` `#[inline]`, `2` `#[inline(always)]`, `3` `#[inline(never)]`, `4` `#[cold]`                                                                                                                                                                                                                                                  |
| ABI                     | `u8`, then        | `0` Nabi; `1` C: `b` variadic, `b` `extern "system"`                                                                                                                                                                                                                                                                                       |
| export name             | `opt<str>`        | `#[export_name]`                                                                                                                                                                                                                                                                                                                           |
| link name               | `opt<str>`        | `#[link_name]` of a C declaration                                                                                                                                                                                                                                                                                                          |
| wasm import             | `opt<(str, str)>` | Module and name of a wasm32 import                                                                                                                                                                                                                                                                                                         |
| instance                | `opt<str>`        | A generic instance's mangled type arguments                                                                                                                                                                                                                                                                                                |
| on panic                | `opt<const>`      | `#[on_panic(return = v)]`: the value a panic returns to C                                                                                                                                                                                                                                                                                  |
| summary                 | `u` ×6            | What a call does, known without the body: flags (bit 0 writes no memory the caller reads, bit 1 never reaches a safepoint, bit 2 cold), parameters whose values live on only in the result, parameters the result may be, and the handed-back parameter (`u` field + 1, `u` parameter, `u` changed fields); a code generator may ignore it |
| SIMD                    | `opt<simd>`       | A `core::simd` lane operation: `u8` `0` binary or `1` unary then `u8` operator, else `2` min, `3` max, `4` abs, `5` select, `6` load, `7` store, `8` splat, `9` sum, `10` any, `11` all, `12` count                                                                                                                                        |
| position                | `pos`             | The declaration                                                                                                                                                                                                                                                                                                                            |
| parameters              | `list<local>`     |                                                                                                                                                                                                                                                                                                                                            |
| parameter types, result | `list<ty>`, `ty`  |                                                                                                                                                                                                                                                                                                                                            |
| strips                  | `list<block>`     | Loop headers whose loops the optimizer bounded to a few iterations at a time                                                                                                                                                                                                                                                               |

A defined function then has:

| Field       | Encoding                       | Meaning                                                                                                                                                                                                    |
| ----------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| locals      | `list<(local, opt<str>, ty)>`  | Every local, the parameters included, with its name if the debug information shows it                                                                                                                      |
| pins        | `list<local>`                  | Locals that stay registered until their `StorageDead`                                                                                                                                                      |
| blocks      | `list<block record>`           | The first is the entry                                                                                                                                                                                     |
| bindings    | `list`                         | Named locals whose assignments the optimizer removed: `local`, `opt<operand>` the value they hold wherever they are visible, `list<opt<operand>>` the fields of a struct built in place, `u` line, `scope` |
| inlined     | `list`                         | Bodies inlined: `scope`, `str` callee path, `pos` declaration, `pos` call, `list<local>` the copies of its parameters                                                                                      |
| results     | `list<(local, u line, scope)>` | Locals an inlined body's result is assigned to                                                                                                                                                             |
| local types | `list<(local, dty)>`           | With `-g` only: what the debugger shows of named locals whose type alone does not tell it (9.11.11)                                                                                                        |

Bindings, inlined bodies and results are present without `-g` too: panics' backtraces name inlined frames from them.

Function flags:

| Bit | Meaning                                                                                                                                                    |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0   | Takes the `nabi_tls` address as its hidden last argument                                                                                                   |
| 1   | Never reaches a safepoint: no frame, no poll, and a call to it is not a safepoint ([8.11.7](../008-abi/811-backend-contract.md#8117-safepoints-and-polls)) |
| 2   | Re-entrant: polls before its first safepoint                                                                                                               |
| 3   | Entered other than by a direct Nabi call: polls at entry                                                                                                   |
| 4   | Defined in one unit and used by another: a global symbol                                                                                                   |
| 5   | A private copy shared by several units under its own symbol                                                                                                |
| 6   | `#[track_caller]`: the last parameter is the caller's position (`str`)                                                                                     |
| 7   | `#[no_safepoint]` runtime declaration                                                                                                                      |
| 8   | `#[errno]`: errno (and `GetLastError` on Windows) is saved after the call returns                                                                          |
| 9   | `#[leaf]`: the C call neither blocks nor calls back, so the thread does not park for it                                                                    |

**Block record**: `block` number, `list<local>` parameters, `list<block>` the loop headers a jump from this block polls at (the back edges that need a poll, [8.11.7](../008-abi/811-backend-contract.md#8117-safepoints-and-polls)), `list<statement>`, terminator.

**Operands**: `u8` `0` then `const`, or `1` then `local`.

**Statements**, by tag `u8`:

| Tag | Statement            | Then                                                                                   |
| --- | -------------------- | -------------------------------------------------------------------------------------- |
| 0   | `local = rvalue`     | `local`, rvalue                                                                        |
| 1   | array element write  | `local` array, `u` byte offset, operand index, operand value, `ty` element, `u` length |
| 2   | storage dead         | `local`                                                                                |
| 3   | buffer element store | operand buffer, operand index, operand value, `ty` element                             |
| 4   | position             | `pos`, `scope`                                                                         |
| 5   | raw store            | operand address, operand value, `ty`, `b` volatile                                     |
| 6   | heap field store     | operand object, `ty` payload (a tuple), `u` field, operand value                       |
| 7   | static store         | `static`, operand value, `ty`                                                          |

**Rvalues**, by tag `u8`:

| Tag | Rvalue              | Then                                                                                                           |
| --- | ------------------- | -------------------------------------------------------------------------------------------------------------- |
| 0   | use                 | operand                                                                                                        |
| 1   | binary              | `u8` op, `ty` operand type, operand, operand                                                                   |
| 2   | unary               | `u8` op, `ty` operand type, operand                                                                            |
| 3   | call                | `fn`, `list<operand>`, `ty` result                                                                             |
| 4   | struct value        | `ty`, `list<operand>` fields                                                                                   |
| 5   | field read          | operand, `u` field, `ty` field type                                                                            |
| 6   | cast                | operand, `ty` from, `ty` to                                                                                    |
| 7   | bitcast             | operand, `ty` from, `ty` to                                                                                    |
| 8   | with field          | operand, `ty` struct, `u` field, operand value                                                                 |
| 9   | array value         | `ty` element, `list<operand>`                                                                                  |
| 10  | array element read  | `local` array, `u` byte offset, operand index, `ty` element, `u` length                                        |
| 11  | function address    | `fn`, `ty`                                                                                                     |
| 12  | static read         | `static`, `ty`                                                                                                 |
| 13  | box                 | operand, `ty`                                                                                                  |
| 14  | buffer allocation   | `ty` element, operand length                                                                                   |
| 15  | raw load            | operand address, `ty`, `b` volatile                                                                            |
| 16  | local address       | `local`                                                                                                        |
| 17  | static address      | `static`                                                                                                       |
| 18  | size or alignment   | `ty`, `b` alignment                                                                                            |
| 19  | buffer element read | operand buffer, operand index, `ty` element                                                                    |
| 20  | buffer atomic       | `u8` op, operand buffer, operand index, `list<operand>`, `ty` element, `u8` order, `u8` failure order          |
| 21  | box read            | operand, `ty`                                                                                                  |
| 22  | heap allocation     | `ty` payload                                                                                                   |
| 23  | heap field read     | operand object, `ty` payload, `u` field                                                                        |
| 24  | indirect call       | operand callee, `list<operand>`, `list<ty>` parameters, `ty` result, ABI as in the function record             |
| 25  | select              | operand `bool`, `ty`, operand where it is true, operand where it is false; both are values, neither is skipped |

Operators (`u8`): `0` `+`, `1` `-`, `2` `*`, `3` `/`, `4` `%`, `6` negation, `7` `!`, `8` `&`, `9` `|`, `10` `^`, `11` `<<`, `12` `>>`, `13` `==`, `14` `!=`, `15` `<`, `16` `<=`, `17` `>`, `18` `>=`, `19` `&&`, `20` `||`, `21` logical not, `22` square root, `23` wrapping `+`, `24` wrapping `-`, `25` wrapping `*`, `26` count ones, `27` leading zeros, `28` trailing zeros, `29` byte swap, `30` rotate left. `5` is reserved (the floored `%%`, which never reaches a code generator). A comparison's result type is that of its destination.

Atomic operations: `0` load, `1` store, `2` compare-exchange (arguments: expected, new), `3` exchange, `4` add, `5` sub, `6` and, `7` or, `8` xor. Orders: `0` relaxed, `1` acquire, `2` release, `3` acq_rel, `4` seq_cst.

**Terminators**, by tag `u8`: `0` jump (`block`, `list<operand>` arguments for its parameters), `1` branch (operand condition, `block` and `list<operand>` when true, `block` and `list<operand>` when false), `2` return (`opt<operand>`), `3` unreachable. Coroutines are lowered before a unit is written; no suspend point reaches the file.

## 9.11.10. Meaning

Each statement, rvalue and terminator means what it means in nabi-mir; [8.11](../008-abi/811-backend-contract.md) gives what a code generator adds to it (checks, barriers, roots, polls, allocation). Data a nabi-mir value refers to that is not in the file is the shared unit's or another object's, reached by symbol.

## 9.11.11. Debug information

The debug section (with `-g`) holds `list<(u tag, str name, dty)>`, the types stored in `any` values by tag. The fields' debug types are in the struct records (9.11.6), and the local types in the function records (9.11.9).

A `dty` is `u8` `0` then `ty` (as the type says); `1` sum: `str` name, `ty`, `list<(u tag, str name, dty)>`; `2` GC buffer: `str` name, `dty` element; `3` `any`; `4` boxed value: `str` name, `dty`; `5` captured variable's cell: `dty`; `6` function value: `str` name, `ty`, `dty` environment.

## 9.11.12. Versions and compatibility

`major` and `minor` in the header are the format's version; this section describes `0.3`.

- A reader accepts a file whose `major` it reads. Within one `major`, a higher `minor` only adds section kinds, which an older reader skips; the encoding of an existing section, and so every statement, rvalue, type and constant tag, is unchanged.
- Any change to an existing section is a new `major`: a new statement, rvalue or type kind, a new field, a changed meaning. A reader rejects a `major` it does not read, naming both versions (exit status 2 of [8.11.13](../008-abi/811-backend-contract.md#81113-separately-installed-code-generators)).
- While `major` is `0`, a reader accepts only the exact `major.minor` it was built for.
- A component's version is its toolchain's ([8.11.13](../008-abi/811-backend-contract.md#81113-separately-installed-code-generators)), so a toolchain's `nabic` and its components always agree; the version rules matter for a component built outside the toolchain.

Writing is deterministic: the same unit gives the same bytes. Strings and types are numbered in the order the writer first meets them, walking the sections in the order unit, target, statics, functions, structs, GC types, debug, files.
