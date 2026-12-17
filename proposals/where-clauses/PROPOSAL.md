---
status: Draft
category: experimental
created: 2026-12-12
from_commit: 4521dbb0
---

# Proposal: Where Clauses

A `where` clause lists the conditions a generic function, impl or method needs, after its signature instead of inside the brackets of its type parameters. This proposal asks whether Kirby needs one, and what it would be worth if it did.

---

## How to read this document

### Living Document

This proposal is a living document while in Draft status. It's an ongoing process to understand the changes being proposed and what impacts they will have. That research is largely tracked in the form of [Questions].

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it is defined in the [Glossary] below.

### Existing vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true for the current implementation.
- When the proposal text says Kirby "should" or "will" do something, that is true after changes presented in this proposal.

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code blocks.
- Any Kirby code will be displayed in `kirby` code blocks. Code that uses the proposed syntax does not run yet.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

A type parameter's conditions are written in the brackets after the name, and
that works for the common case:

```kirby
fun show[T: Display + Eq](a: T, b: T): string = a.to_string();
```

A condition on anything that is not a bare parameter cannot be written. The
[Associated Types Proposal] adds `I::Item`, a type that depends on a parameter.
These are not possible today, and would not be after that proposal:

```kirby
// does not run: Kirby has no 'where'
fun show_all[I: Iterator](items: I): string where I::Item: Display { ... }
```

```
[main.krb:1:45] Error at 'where': Expect '{' before function body.
```

Three things `where` could add, each checked in Rust (rustc 1.97.0):

**A condition on a type that is not a parameter.** `I::Item: Display` compiles
(`fn show_all<I: Iterator>(i: I) -> String where I::Item: Display`), and so
does `where Option<T>: Debug`. Without `where`, the first has an inline
spelling that costs one more type parameter,
`fn show_all<I: Iterator<Item = T>, T: Display>(i: I)`, which also compiles. The
second has none.

**A condition on one method.** A method can ask more of `T` than the type does:

```rust
impl<T> Boxed<T> {
  fn show(&self) -> String where T: Display { self.0.to_string() }
  fn len(&self) -> usize { 1 }
}
```

`Boxed(1).show()` runs. For `Boxed(P)` with a `P` that has no `Display`,
`b.len()` runs and `b.show()` is `error[E0277]: P doesn't implement Display`.
One impl block gives both methods, and only the one that needs `Display`
refuses.

**Readability.** `fn f<T: Clone>(t: T) -> T where T: Copy` compiles, so Rust
lets the same parameter have conditions in both places. A long list reads better
after the signature than inside the brackets.

Kirby today has the bracket form only. A plain impl takes its bounds from the
struct (`impl Box[T]` takes `T`'s bounds from `struct Box[T: Display]`), and an
impl on a list, array or tuple writes bounds after `impl`: `impl[T: Eq] Eq for
[T]`, one block for each set of bounds ([Generic Traits Proposal]). There is no
way to give one method of a generic struct a condition the struct does not
have.

Swift has the clause too. Its `where` constrains an associated type
(`associatedtype ChildScreen: Screen where ChildScreen.ItemType == ItemType`,
from [Hacking with Swift]). That page was read, not run.

## Proposed Changes

This proposal is experimental. Nothing else needs it, and it can be built last or never. The design below is the smallest one that adds what the problem statement lists.

### Goals and Non Goals

What this proposal covers:

- A `where` clause on a function: `fun f[T](x: T): R where T: Display { ... }`
- Conditions on `I::Item` and on other types built from a parameter
- A `where` clause on a method in an impl, so one method can need more than the
  impl does
- A `where` clause on an impl header, and on a trait declaration

The following is intentionally left out of scope for this proposal:

- Type equality, `I::Item == i64`. A named argument already says it: `I:
  Iterator[Item = i64]` ([Associated Types Proposal]).
- Changing the bracket form. It keeps working and means the same thing.
- A `where` clause on a struct, an enum or a type alias.
- Conditions on values, such as `where n > 0`.

### Implementation Plan

The parts are in the order they can be built. Each is its own patch.

#### Part 1: Parse

- `where` after a function's return type and before its body or `=`:
  `fun f[T](x: T): T where T: Display { ... }` and
  `fun f[T](x: T): T where T: Display = x;`.
- A list of conditions separated by commas, each `Type: Bound + Bound`. A
  trailing comma is allowed, as in other lists ([Trailing Commas Proposal]).
- `where` becomes a reserved word. A program that uses it as a name changes
  meaning ([Q-keyword]).

#### Part 2: Check

- A condition on a parameter, `where T: Display`, means what `T: Display` in
  the brackets means. Both can be written, and a parameter's bounds are all of
  them.
- A condition on another type, `where I::Item: Display`, is checked at each
  call, after the arguments are known: `I::Item` is replaced and the result must
  implement the bound. Inside the function the condition is assumed, as a
  parameter's bounds are.
- The error for an unmet condition names the condition, as the bound errors do
  now: `Point doesn't implement Display, required by 'I::Item'.`

#### Part 3: Conditions on a method

- `fun show(self): string where T: Display` inside `impl Boxed[T]`, where `T` is
  the struct's parameter. Without the condition the method is available for
  every `Boxed[T]`. With it, a call on a `Boxed[Point]` with no `Display` for
  `Point` is an error that says which condition failed.
- The impl block itself does not change, so `len` still works for every `T`.

#### Part 4: Impls and traits

- `impl[T] Display for Boxed[T] where T: Display`, with the same meaning as
  `impl[T: Display] Display for Boxed[T]`.
- `trait Source where Self: Display`, with the same meaning as `trait Source:
  Display`. This one is only for completeness and can be dropped ([Q-where-trait]).

## Impacts

### Existing Syntax Or Behavior

- `where` is an error where it appears today, so a program that uses it as a name is the only one that changes ([Q-keyword]).
- The bracket form is unchanged.

### Related Proposals

- [Associated Types Proposal] — gives `I::Item`, the type most conditions need. That proposal leaves `where` out and refers to this one ([Q-where]).
- [Generic Traits Proposal] — an impl on a generic struct takes its bounds on the impl block. A method-level `where` is a second place for them.
- [Generic Types Proposal] — bounds in brackets are built. `where` is a second spelling of them.
- [Generic Trait Methods Proposal] — a trait method with its own parameters can have its own conditions.
- [Style Guide Proposal] and [Formatter Proposal] — decide which spelling is written when both are allowed ([Q-both-places]).
- [Trailing Commas Proposal] — a `where` list takes a trailing comma.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The tests below use the proposed syntax. They go in `tests/run/where_clauses/`. A test is an `.argv` file: the arguments for `krb`, one per line. See `tests/README.md` in kirbylang.

##### NEW: tests/run/where_clauses/where_on_a_parameter.krb

```kirby
fun show[T](value: T): string where T: Display = value.to_string();

fun main(): unit {
  @println(show(7));
}
```

###### Expected Outcome

Prints `7`. The clause means what `T: Display` in the brackets means.

##### NEW: tests/run/where_clauses/where_on_an_associated_type.krb

```kirby
fun first_text[I: Iterator](items: I): string where I::Item: Display {
  // ...
}
```

###### Expected Outcome

Compiles for an `I` whose `Item` is `i64`. The body can call `to_string` on an item. (Needs the [Iterator Trait Proposal].)

##### NEW: tests/run/where_clauses/where_on_an_associated_type_not_met_errors.krb

The same function called with an iterator whose `Item` is a struct with no `Display`.

###### Expected Outcome

A compile error that names the condition and the struct.

##### NEW: tests/run/where_clauses/where_on_a_method.krb

```kirby
struct Boxed[T] { pub var value: T; }

impl Boxed[T] {
  pub fun show(self): string where T: Display = self.value.to_string();
  pub fun size(self): i64 = 1;
}

struct Plain { pub var n: i64; }

fun main(): unit {
  @println(Boxed { value: 1 }.show());
  @println(Boxed { value: Plain { n: 1 } }.size());
}
```

###### Expected Outcome

Prints `1` and `1`. `size` works for any `T`.

##### NEW: tests/run/where_clauses/where_on_a_method_not_met_errors.krb

The same two structs, with `Boxed { value: Plain { n: 1 } }.show()`.

###### Expected Outcome

A compile error that says `Plain` doesn't implement `Display`, required by `show` of `Boxed`.

##### NEW: tests/run/where_clauses/where_and_brackets_together.krb

`fun f[T: Eq](a: T, b: T): bool where T: Display = ...`

###### Expected Outcome

Compiles. A call with a type that has `Eq` and no `Display` is an error that names `Display`.

##### NEW: tests/run/where_clauses/where_with_a_trailing_comma.krb

`where T: Display, U: Eq,` before the body.

###### Expected Outcome

Compiles.

##### NEW: tests/run/where_clauses/where_as_a_name_errors.krb

`let where = 1;`

###### Expected Outcome

A parse error, as for any other reserved word.

## Questions

### **Q:** Does Kirby need a `where` clause at all?

<!-- [Q-needed]: #q-does-kirby-need-a-where-clause-at-all -->

**Status:** Open

An extra type parameter replaces the condition on `I::Item`
(`fun f[I: Iterator[Item = T], T: Display](i: I)`, as Rust's own compiled
example shows). The condition on a method has no replacement: the nearest is a
second impl block, which Kirby already needs for lists (`impl[T: Eq] Eq for [T]`),
but a generic struct takes its bounds from the struct and cannot have a second
block with other bounds.

Options: (a) Don't build it. Associated types work with named arguments, and a method that needs more than the struct uses a separate trait. (b) Build only the method condition (Part 3), since it has no other spelling. (c) Build all four parts.

Recommendation: (b) or (c) once there is a real method that needs it, such as `Boxed.show` above. Until then, (a). This is why the category is experimental.

### **Q:** Where does the clause go?

<!-- [Q-position]: #q-where-does-the-clause-go -->

**Status:** Open

Rust and Swift write it after the return type and before the body. In Kirby that is before `{` or `=`. Part 1 shows both. The alternative is inside the brackets after the list: `fun f[T, U where T: Eq](...)`, which keeps it near the parameters but is not what any language does.

Recommendation: after the return type.

### **Q:** Do the brackets and `where` both stay?

<!-- [Q-both-places]: #q-do-the-brackets-and-where-both-stay -->

**Status:** Open

Rust allows a parameter's bound in both places, and they add up (`fn f<T: Clone>(t: T) -> T where T: Copy` compiles). The alternatives are: `where` only for what the brackets can't say (`I::Item: Display`, a method condition), or `where` instead of the brackets.

Recommendation: both, with the same meaning, so no program that works today stops working. The [Style Guide Proposal] picks the one to write.

### **Q:** Is `where` a reserved word?

<!-- [Q-keyword]: #q-is-where-a-reserved-word -->

**Status:** Open

A clause after the return type needs `where` to be told apart from a name. In Kirby a function's return type is followed by `{` or `=`, so a parser could take a name `where` there, but a `where` that is also a name is hard to read and to explain.

Recommendation: reserve it. Check `tests/` and the book for programs that use `where` as a name (none are known).

### **Q:** Does a trait declaration take `where`?

<!-- [Q-where-trait]: #q-does-a-trait-declaration-take-where -->

**Status:** Open

`trait Source: Display` already says a supertrait. `trait Source where Self: Display` would mean the same. It would also allow a condition on an associated type, `where Self::Item: Display`, which the [Associated Types Proposal] allows as a bound on the declaration (`type Item: Display;`). Both together are two ways to say one thing.

Recommendation: leave the trait out of the first version and drop Part 4's trait line.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Where clause**: A list of conditions written after a signature, as in `where T: Display`
- **Bound**: The traits a type parameter must implement, as in `T: Display`
- **Condition**: One entry of a where clause, a type and the bounds it must meet
- **Associated type**: A type a trait names and each impl picks, as `Item` in `Iterator`

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Questions -->

[Q-needed]: #q-does-kirby-need-a-where-clause-at-all
[Q-position]: #q-where-does-the-clause-go
[Q-both-places]: #q-do-the-brackets-and-where-both-stay
[Q-keyword]: #q-is-where-a-reserved-word
[Q-where-trait]: #q-does-a-trait-declaration-take-where

<!-- Related proposals -->

[Associated Types Proposal]: ../associated-types/PROPOSAL.md
[Q-where]: ../associated-types/PROPOSAL.md#q-should-kirby-get-a-where-clause
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
[Generic Traits Proposal]: ../generic-traits/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Generic Trait Methods Proposal]: ../generic-trait-methods/PROPOSAL.md
[Style Guide Proposal]: ../style-guide/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Trailing Commas Proposal]: ../trailing-commas/PROPOSAL.md

<!-- Sources -->

[Hacking with Swift]: https://www.hackingwithswift.com/articles/74/understanding-protocol-associated-types-and-their-constraints
