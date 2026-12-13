---
status: Closed
category: feature
created: 2026-09-20
from_commit: 459ce07d
---

# Proposal: Tuples

Kirby has tuples: fixed size groups of values where each value can have a
different type. A tuple is written `(a, b, c)`, its type is written
`(A, B, C)`, and its items are read by position, like `values.0`.

It was implemented and merged in [PR #205]. The sections below describe that
implementation. Work that is left belongs to other proposals
([What Is Left](#what-is-left)).

---

## How to read this document

### Living Document

This proposal is Closed. It records what was built and why.

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it is defined in the [Glossary] below.

### Existing vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true for the current implementation. Examples were run on the `from_commit`.
- When the proposal text says Kirby "will" do something, another proposal plans it.
- The [Questions] are kept as they were asked, so they describe Kirby from before [PR #205].

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

Before [PR #205], Kirby had two ways to group values. Neither fit the case of "a
few values of different types, with no declaration":

- **Lists and arrays** hold many items, but every item must have the same type.
- **Structs** can hold different types, but every group needs a `struct`
  declaration, named fields, and a `Name { field: value }` literal. A function
  that wanted to return two values had to declare a struct first.

[Issue #33] proposed tuples. Its sketch used a `number` type, which Kirby does
not have. It has ten number kinds instead ([Sized Number Types Proposal]).

## What Is Built

### 1. Literals and types

- A tuple literal is two or more expressions in parentheses: `(1, "a")`. One
  item needs a trailing comma: `(1,)`. A tuple of two or more items may end with one too: `(1, 2,)` ([Trailing Commas Proposal]).
- `(x)` is still a grouping and `()` is still the unit value.
- A tuple type is written the same way: `(f64, string)`, and `(f64,)` for one
  item.
- Tuple types are compared by their parts. `(f64, string)` is the same type
  wherever it is written, and order matters.
- A tuple has at most 255 items.

```kirby
fun sumAndProduct(a: f64, b: f64): (f64, f64) = (a + b, a * b);

fun main(): unit {
    let result = sumAndProduct(3, 4);

    @println(result.0); // 7
    @println(result.1); // 12
}
```

### 2. Tuple types inside other types

A tuple type can be used wherever a type is, including inside lists, arrays,
struct fields, generic arguments and type aliases.

```kirby
struct Box[T] {
    pub value: T;
}

type Pair[T] = (T, T);

fun second[T](pair: Pair[T]): T = pair.1;

fun main(): unit {
    let points: [(f64, f64)] = [(0, 1), (2, 3)];
    let boxed: Box[(i64, string)] = Box { value: (1, "a") };

    @println(points[1].0); // 2
    @println(boxed.value.1); // a
    @println(second(("x", "y"))); // y
}
```

A type parameter inside a tuple type is filled in item by item. A value that
gives one parameter two types is a compile error, such as an `(i64, string)`
passed as `(T, T)`.

### 3. Number literals

A number in a tuple literal takes its type from the matching item. The type can
come from what is expected, from the other side of `==` or `!=`, or from the
other branch of an `if`/`else`. A number that doesn't fit is a compile error.

```kirby
fun main(): unit {
    let p: (u8, i64) = (1, 2);

    @println(p == (1, 2)); // true
}
```

### 4. Reading items

- `values.0`, `values.1`, and so on read an item by position. The position is
  written in the source, so the compiler knows the item's type.
- `nested.0.1` reads an item of an item.
- A position past the end is a compile error:
  `(i64, i64) does not have field '2'.`
- `values[0]` is a compile error: `Tuples can not be indexed.`
- An item can't be assigned to: `Tuple items can't be assigned.`
- Sometimes the checker doesn't know a value's type. Reading a position that the
  value doesn't have is then a run time error:
  `Value has no tuple position 2.`

### 5. Equality

`==` and `!=` compare two tuples of the same type item by item. Each side is
evaluated once, and comparing stops at the first pair that differs. Every item's
type must implement `Eq`, or the comparison is a compile error. A nested tuple is
allowed when its own items are. A list or an array is allowed when its items
implement `Eq` ([PR #265]), so `(a, 1) == (b, 1)` compares the lists `a` and `b`
by their items.

```kirby
fun main(): unit {
    @println((1, 2) == (1, 2)); // true
    @println((1, 2) != (1, 3)); // true
}
```

A comparison needs room for local values while it runs. A very large one is the
compile error `Tuples are too large to compare.`

### 6. Printing

`@print` and `@println` write a tuple as its items in parentheses, `(1, a)`, with
`(1,)` for one item. A tuple with any item types can be printed. Items are written
the way printing a list writes them: an item whose type has an `impl Display` is
written with it, at any depth, and the rest are printed as they were.
`@typeof` gives `"tuple"`.

A tuple of up to 8 items implements `Display` when its items do, so it can be
interpolated into a string: `$"{pair}"` is `(1, a)`. A tuple with an item that
has no `Display` can't be interpolated. See [Q-tuple-traits].

### 7. How it works

- The scanner reads only whole number digits straight after a `.`, so `0.1`
  there is two positions.
- `TYPE_TUPLE` in `src/types.h` holds the item types.
- A tuple is its own heap object, `ObjTuple`.
- `OP_TUPLE` builds a tuple from the top values on the stack. `OP_GET_TUPLE_ITEM`
  reads the item at a fixed position.
- `==` is compiled to item reads, comparisons and jumps. There is no instruction
  that compares two tuples.

## What Is Left

| Work                                                        | Where it belongs                                       |
| ----------------------------------------------------------- | ------------------------------------------------------ |
| Matching on a tuple                                         | [Pattern Matching Proposal]                            |
| Methods on tuples other than `Display`, `Eq` and `Ord`      | [Collection Methods Proposal]                          |
| `Default`, and traits for 9 or more items                   | [Collection Methods Proposal] ([Q-tuple-traits])       |
| Reading a tuple struct's field by position                  | [Tuple Structs Proposal]                               |
| Specializing generic code used with tuple types             | [Generic Types Proposal] Part 5                        |

No proposal plans named items, assigning
to an item, a length native, joining or splitting tuples, an empty tuple, or
writing the `unit` type as `()`.

## Impacts

### Existing Syntax Or Behavior

- Every new form was a compile error before, so no valid program changed meaning.
- Tuples are the first built-in object type whose `==` looks inside it. `==` on
  two lists still compares identity.

### Related Proposals

- [Collection Methods Proposal] — treats tuples as a possible collection type. Both proposals spell the type `(f64, string)` ([Q-type-spelling]). The question there about whether collection types are one category or two ([Q-category]) is informed by this one: a tuple has a fixed size and its item types are known at compile time.
- [Primitive Impls Proposal] — `unit` has impls ([Q-unit]). The [Enums Proposal] Part C removes `nil` and `unit`'s `Display`, and `()` then prints as `()` ([Q-unit-methods]). `unit` is not the empty tuple ([Q-unit-empty]).
- [Generic Types Proposal] — 10.4 is about `==` on objects, which tuple equality depends on. The substitution helper in 3.6 covers tuple types, which answers the tuple half of 10.9.
- [Tuple Structs Proposal] — uses the same syntax to read a field by position.
- [Destructuring Proposal] — built. Tuple patterns take a tuple apart, as in `let (a, b) = t;`.
- [Pattern Matching Proposal] — tuple patterns in `match` arms build on tuples.
- [Map Proposal] and [For-Each Proposal] — looping over a map gives a pair of key and value, which is a tuple. `for ((key, value) in map)` uses a tuple pattern from the [Destructuring Proposal], which is built, and a loop head that takes a pattern ([Q-pattern]).
- [Top-Level Declarations Proposal] — a tuple literal only builds data, so it is a comptime value when its items are, and can start a top-level `let` or `var`.
- [Formatter Proposal] — the trailing comma in a one-item tuple, `(1,)`, is what tells it apart from a grouping, so the formatter always keeps it. A tuple of two or more items may end with a comma too ([Trailing Commas Proposal]). A tuple literal is a list for its line breaking rules.
- [Mut Proposal] — its answer to [Q-mutability] says "Kirby has no `mut`", which is true today. If `mut` is built, a tuple item still can not be assigned, and a list inside a tuple can be pushed to only through a `mut` tuple.

### Testing Plan

The E2E tests are in `tests/run/tuples/` in the language repository. The tests for
one generic parameter given two types are
`tests/run/generics/generic_parameter_conflict_in_one_value.krb` and
`generic_parameter_repeated_in_one_value.krb`.

## Questions

### **Q:** How should `pair.0.1` be scanned?

<!-- [Q-nested-access]: #q-how-should-pair01-be-scanned -->

**Status:** Answered

Reading an item of an item, like `nested.0.1`, is the natural way to use nested tuples. It does not work with the current scanner, which reads `0.1` as one number (verified: `a.0.1` scans as `a`, `.`, `0.1`).

Options: (a) after a `.` token, the scanner reads only whole number digits, so `0.1` becomes `0`, `.`, `1`. (b) The parser splits a number token like `0.1` into two positions when it follows a `.`. (c) Require parentheses, `(nested.0).1`, and leave the scanner alone. (a) is the smallest change but the scanner then has to remember the previous token. (c) is the simplest to build but is surprising to write.

[Tuple Structs Proposal] needs the same answer for `self.0.1`.

#### Answer

(a). After a `.` token the scanner reads only whole number digits, so
`nested.0.1` is `nested`, `.`, `0`, `.`, `1`. [Swift][swift-lexer] and
[Gleam][gleam-lexer] solve it in the scanner this way. No valid program has a
decimal number straight after a `.`. Rust instead [splits the number in the
parser][rust-parser], which is not followed here.

### **Q:** What is a tuple at run time?

<!-- [Q-representation]: #q-what-is-a-tuple-at-run-time -->

**Status:** Answered

Options: (a) A new kind of heap object that holds a fixed list of items. `ObjArray` (from the [Lists Proposal]) is already a heap object whose count never changes, with no `capacity`, so this would be a second object of the same shape. Every place that looks at objects (`@typeof`, printing, `==`, the garbage collector) gets an explicit tuple case. (b) Reuse `ObjArray` and rely on the type checker to stop a tuple being used as an array. This is the least new code, but at run time a tuple and an array look the same, so `@typeof` and `@println` cannot tell them apart. The `@arr*` natives take `[T; N]`, so the type checker stops `@arrLen(tuple)`, but nothing at run time would. (c) A struct that the compiler generates with fields named `0`, `1`, and so on, which shares work with [Tuple Structs Proposal]. But tuple types are compared by their parts and struct types by name, so each tuple type would need its own generated struct.

#### Answer

(a). A tuple is its own kind of heap object, `ObjTuple`, so the virtual machine
can tell it apart from an array. Other languages do the same: CPython has
[its own tuple object][cpython-tuple] and Rune has [its own tuple type][rune-tuple].

### **Q:** How does tuple equality compare items?

<!-- [Q-equality]: #q-how-does-tuple-equality-compare-items -->

**Status:** Answered

The sketch says equality is "based on the items equality". Today `==` on two objects asks whether they are the same object (`valuesEqual` in `src/value.c`). `@println([1, 2] == [1, 2]);` prints `false`. Two structs that both `impl Eq` are compared by `==` through their `equals` method ([PR #176](https://github.com/kirbylang/kirbylang/pull/176); described in the [Generic Types Proposal] Part 1.4).

Options: (a) Items are compared the way `==` compares that item's type today: numbers, bools, and strings by value, nested tuples item by item, and anything else by identity. (b) Items are compared through `Eq` where the item's type has one. The [Generic Types Proposal] 10.4 is answered, so `==` on a struct already works this way.

Changing arrays is out of scope here. The [Collection Methods Proposal] will make lists and arrays compare their contents through `Eq` ([Q-list-equality]), which favors (b).

#### Answer

(b), for now. Items are compared through `Eq`, and every item's type must
implement it. Comparing tuples that hold a list or an array is a compile error,
although `==` on two lists on their own compiles and compares identity. The
[Collection Methods Proposal] will make lists and arrays compare their contents
and implement `Eq` ([Q-list-equality]), and such tuples can be compared from
then on. No program that works before that change behaves differently after it.

Update (2026-12-12): lists and arrays compare their contents through `Eq`
([PR #265]), and a tuple that holds one can be compared. The other way round does
not work yet: a list of tuples can not use `==`, `contains` or `index_of`,
because a tuple implements no `Eq` ([Q-tuple-traits]).

Update (2026-12-12): a tuple of up to 8 items implements `Eq` and `Ord` when its
items do ([PR #268], [Q-tuple-traits]), so a list of tuples can use `==`, `contains` and
`index_of`, and a tuple fills a `T: Eq` bound. `==` on two tuples still compares
the items in the compiler.

### **Q:** Is `unit` the empty tuple?

<!-- [Q-unit-empty]: #q-is-unit-the-empty-tuple -->

**Status:** Answered

Options: (a) No. `unit` and `()` stay as they are and no tuple type has zero items. (b) Yes. `()` becomes the tuple with no items and `unit` becomes another way to write its type.

At run time `()` is `nil` today. Making it a tuple object would change how `nil ?? x` behaves. (a) avoids that, and matches the [Primitive Impls Proposal] treating `unit` as a primitive.

#### Answer

(a). There is no empty tuple. `()` is the unit value and is expected to become
the way the `unit` type is written too. It is still not a tuple. OCaml also
writes its unit value `()` and calls the type `unit`. Renaming the type is not
part of this proposal.

### **Q:** Can an item of a tuple be assigned to?

<!-- [Q-mutability]: #q-can-an-item-of-a-tuple-be-assigned-to -->

**Status:** Answered

The sketch does not say. Array items can be assigned today, even through a `let` binding: `let a = [1, 2]; a[0] = 9;` works (verified). `let` only stops the name being pointed somewhere else. Struct fields can be assigned only when declared with `var`: `let s = S { x: 1 }; s.x = 2;` works for a `var x` field and is a run time error (`Field 'x' is immutable`) for any other.

Options: (a) Tuple items cannot be assigned. `(1, 2)` never changes, which makes item by item equality safer. (b) Items can be assigned, like struct fields. [Tuple Structs Proposal] makes fields immutable unless marked `var`, the same as regular struct fields, so the two proposals should agree.

#### Answer

(a). Tuple items cannot be assigned at first, and `values.0 = 5` is a compile
error. Rust allows it on a `mut` binding, and Kirby has no `mut`. As with an
immutable struct field, only the item cannot be reassigned. A list held in a
tuple can still be pushed to.

### **Q:** Is a tuple type written `(A, B)` or `Tuple[A, B]`?

<!-- [Q-type-spelling]: #q-is-a-tuple-type-written-a-b-or-tuplea-b -->

**Status:** Answered

The sketch writes `(number, number)`. A spelling like `Tuple[f64, string]` was also considered. Square brackets after a name are how Kirby writes generic arguments (`Box[T]`), and a tuple has a different number of type arguments each time, which generics do not support. The parenthesized form matches the value syntax.

#### Answer

`(A, B)`. The type looks like the value: `(1, "a")` has the type `(i64, string)`. Square brackets are taken. After a name they are generic arguments (`Box[f64]`), and on their own they are an array type (`[f64]`). `[i64, string]` would read as an odd array type, and `[T; n]` is planned for fixed size arrays (see the [Lists Proposal]). The [Collection Methods Proposal] uses the same spelling.

### **Q:** Should a tuple have a length native?

<!-- [Q-len]: #q-should-a-tuple-have-a-length-native -->

**Status:** Answered

The sketch asks for it. But the length of a tuple is part of its type and is always known at compile time, so the answer is never a surprise. Options: (a) add a native such as `@tupleLen`. `@arrLen` can't simply take a tuple,, because its signature is `fun ([T; N]) => i64`. (b) Leave it out, and keep `@strLen` and `@listLen` for values whose length can change.

#### Answer

(b). There is no length native. The length is part of the tuple's type.

### **Q:** Can a tuple type be used inside other types?

<!-- [Q-nested-types]: #q-can-a-tuple-type-be-used-inside-other-types -->

**Status:** Answered

Options: (a) Yes, wherever a type can be written, including with type
parameters. The substitution helper ([Generic Types Proposal] 3.6) has to
recurse into a tuple's item types. (b) Not at first, so `[(f64, f64)]` and
`Box[(f64, f64)]` are rejected until a later change.

#### Answer

(a). Without it a function couldn't return a list of pairs, and a map's entries
couldn't be pairs. This answers the tuple half of the [Generic Types Proposal]
10.9.

### **Q:** How does a tuple become text?

<!-- [Q-printing]: #q-how-does-a-tuple-become-text -->

**Status:** Answered

Options: (a) Printing works for any tuple, like printing a list, and
interpolation is an error. (b) A tuple implements `Display` when all its items
do, calling each item's `toString`, so it can be interpolated and fills a
`T: Display` bound.

#### Answer

(a), for now. Tuples implement no traits, so (b) can be added later without
changing a program that compiles under (a).

Update (2026-12-12): lists and arrays now implement `Display`, `Eq` and `Ord`
([PR #265]), and that made the missing tuple traits more noticeable. A tuple of
up to 8 items now implements them too, so (b) was built ([PR #268], [Q-tuple-traits], in the
[Collection Methods Proposal]). Printing a tuple is unchanged. The print
functions write a tuple themselves.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the changes this proposal made
- **Tuple**: A fixed size group of values. Each value can have a different type.
- **Item**: One value inside a tuple.
- **Position**: The number that says which item of a tuple is meant. The first item is at position `0`.
- **Grouping**: Parentheses around a single expression, like `(1 + 2)`. The parentheses only change the order things are worked out. They do not make a value.
- **Unit**: The value written `()`, which stands for "nothing useful". Its type is `unit`.
- **Heap object**: A value that lives in memory managed by Kirby's garbage collector, such as a string, array, or struct instance.
- **Compared by their parts**: Two types are the same when their parts are the same, whatever they are called. Function types, array types, and tuple types work this way. Struct types are compared by name instead.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Tuple Structs Proposal]: ../tuple-structs/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Map Proposal]: ../map/PROPOSAL.md
[For-Each Proposal]: ../for-each/PROPOSAL.md
[Sized Number Types Proposal]: ../sized-number-types/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Lists Proposal]: ../lists/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Trailing Commas Proposal]: ../trailing-commas/PROPOSAL.md

<!-- Other proposals' questions -->

[Q-category]: ../collection-methods/PROPOSAL.md#q-is-collection-type-one-category-or-two
[Q-unit]: ../primitive-impls/PROPOSAL.md#q-does-unit-get-impls-too
[Q-unit-methods]: ../enums/PROPOSAL.md#q-what-should-units-trait-methods-return
[Q-list-equality]: ../collection-methods/PROPOSAL.md#q-should--and-contains-on-lists-use-the-item-types-eq
[Q-tuple-traits]: ../collection-methods/PROPOSAL.md#q-should-a-tuple-implement-eq-ord-and-display
[Q-pattern]: ../for-each/PROPOSAL.md#q-can-a-pattern-replace-the-name
[Enums Proposal]: ../enums/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Q-mutability]: #q-can-an-item-of-a-tuple-be-assigned-to

<!-- External -->

[PR #205]: https://github.com/kirbylang/kirbylang/pull/205
[PR #265]: https://github.com/kirbylang/kirbylang/pull/265
[PR #268]: https://github.com/kirbylang/kirbylang/pull/268

[cpython-tuple]: https://github.com/python/cpython/blob/21f63a8894668b1e7eb466702d4208e3a5f15c14/Include/cpython/tupleobject.h#L5
[rune-tuple]: https://github.com/rune-rs/rune/blob/c1fc9bf9d389c8ea78b5f467f1ddfd539ce531b3/crates/rune/src/runtime/tuple.rs#L146-L151
[swift-lexer]: https://github.com/swiftlang/swift/blob/edc9ab60fa8631c8b25169cedf7a402a7c9a0837/lib/Parse/Lexer.cpp#L1207-L1212
[gleam-lexer]: https://github.com/gleam-lang/gleam/blob/160e954668d1afc92670d7e4d005a7f81002ac73/compiler-core/src/parse/lexer.rs#L1211-L1224
[rust-parser]: https://github.com/rust-lang/rust/blob/b2238fc4e6a5d91a6199868df5c3b75694832bd6/compiler/rustc_parse/src/parser/expr.rs#L631-L677
[Issue #33]: https://github.com/kirbylang/kirbylang/issues/33

<!-- Questions -->

[Q-unit-empty]: #q-is-unit-the-empty-tuple
[Q-type-spelling]: #q-is-a-tuple-type-written-a-b-or-tuplea-b
