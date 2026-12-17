---
status: Closed
category: feature
created: 2026-11-24
from_commit: 83b9d9d2
---

# Proposal: Generic Traits

A trait that has type parameters of its own, such as `Iterator[T]`, and trait
impls on generic types, such as `impl Display for Box[T]`. Nothing else
designs these. The [For-Each Proposal] sketches `trait Iterator[T]` and says it
depends on them, and the [Enums Proposal] and [Collection Methods Proposal] need
methods on generic types.

This proposal is closed. Parts 1 to 4 below are built ([PR #270], [PR #271], [PR #272] are the last
three patches). The problem statement describes the code before they were.
Trait types are decided in the [Trait Types Proposal] and associated types in
the [Associated Types Proposal].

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
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

Type parameters work on functions, structs and aliases ([Generic Types Proposal]
Part 3), and a parameter can be bound to traits (Part 4, [PR #176]). Two things
are still missing, and both show up as soon as the standard library is written
in Kirby.

**A trait cannot have type parameters.** This is what `Iterator[T]` needs:

```kirby
trait Source[T] {
  fun next(self): T;
}
```

```
[main.krb:1:13] Error at '[': Expect '{' before trait body.
```

A trait's `Type` has no list of parameters. It holds static methods, instance
methods, an optional supertrait and a built-in flag (`src/types.h`).

**A trait cannot be implemented for a generic struct.** A plain impl works:

```kirby
struct Box[T] { pub var value: T; }
impl Box[T] { pub fun get(self): T = self.value; }
```

A trait impl does not. Written without parameters it is rejected, and written
with them it does not parse:

```kirby
impl Display for Box { pub fun to_string(self): string = "box"; }
// [main.krb:2:18] Error at 'Box': Trait implementations on generic structs aren't supported yet.

impl Display for Box[T] { pub fun to_string(self): string = "box"; }
// [main.krb:2:21] Error at '[': Expect '{' before impl body.
```

The first message comes from `typecheck.c`. The second comes from the parser,
which reads the target of a trait impl as one name.

A trait with a parameter on a list fails at the trait itself, so
`impl[T] Source[T] for [T]` cannot be written either. Lists, arrays and tuples
already take trait impls, with the type parameters and bounds written after
`impl`, as in `impl[T: Display] Describe for [T]`. A generic struct does not.

Until both exist, a method that needs `Iterator[T]`, such as `map` on a list,
cannot be written in Kirby, and `for (x in v)` over a user type cannot be
written. Methods that need only a bound on the item, such as `join` and
`contains`, are already written in Kirby ([PR #265]).

## Proposed Changes

This section lists what the design covers and the order it was built in.

### Goals and Non Goals

What this proposal covers:

- Declaring a trait with type parameters: `trait Iterator[T] { ... }`
- Implementing a trait for a type, with the trait's arguments:
  `impl Iterator[f64] for Counter`
- Implementing a trait for a generic type, with the type's parameters and bounds
  written after `impl`: `impl[T: Display] Display for Box[T]`
- Implementing the same trait for one type more than once, with different
  arguments: `impl Source[i64] for Counter` and `impl Source[string] for Counter`
- Naming such a trait in a bound: `I: Iterator[f64]`
- Method signatures inside the trait that use the trait's parameters

The following is intentionally left out of scope for this proposal:

- Making each generic function a separate copy (see [Generic Types Proposal] Part 5)
- Associated types. See the [Associated Types Proposal]
- Trait types (a trait name where a type is expected). See the [Trait Types Proposal]

### Implementation Plan

The parts below are in the order they were built. Each is one or more patches.
At run time a method is stored under the trait's name with its arguments, as
`Source[i64].next`. A generic impl, a primitive impl and a bound that leaves
the arguments open fall back to `Source.next`.

#### Part 1: Parse the parameters

- `trait Name[T, U] { ... }` and a target with arguments in a trait impl, as
  `impl Trait[A] for Type`. A trait impl on a generic struct takes the header
  that lists, arrays and tuples already take, as `impl[T: Display] Display for
  Box[T]`.
- A bound with arguments: `T: Iterator[f64]` ([Q-bound-syntax]).
- A call that names the trait's arguments, `Source::[i64].next(c)`. The `::`
  matches the enum variant and library prefix syntax, and the brackets match
  every other place a type argument is written. Rust needs `Source::<i64>::next`
  because its type arguments follow the name.

#### Part 2: A trait keeps its parameters

- The trait `Type` gets a list of parameter names. A method signature inside the
  trait can use them, the same way a generic struct's fields can.
- A use of a trait with the wrong number of arguments is an error, worded like
  the existing `'Box' takes 1 type parameter(s), but this impl declares 0.`

#### Part 3: Trait impls on generic types

- Remove `Trait implementations on generic structs aren't supported yet.` The
  struct's parameters are in scope inside the impl, as they are for a plain
  impl today.
- A generic struct has one impl of a trait, for every argument, with the bounds
  on the impl block. `Box[f64]` implements the trait when `Box[T]` does and the
  bounds hold ([Q-impl-match]).
- A struct or enum may have several impls of one generic trait when their
  arguments differ. Two impls with the same arguments are an error, as two
  impls of a plain trait are today ([Q-same-trait-twice]). A generic struct
  has one impl only, and lists, arrays, tuples and primitives still have one
  impl of a trait.

#### Part 4: Bounds and calls

- A bound with arguments is checked at the call site, like the bounds of
  [PR #176].
- A method called through such a bound has the trait's parameters replaced by
  the arguments, using the substitution helper from the [Generic Types Proposal]
  3.6.
- A call on a value whose type has several impls of the trait picks the impl
  from the argument types or from the type the result is used as. If neither
  decides, the call is an error that names the impls, and
  `Source::[i64].next(counter)` always works ([Q-same-trait-twice]).
- A type with several impls of a trait cannot fill a bound that leaves the
  arguments open, such as `S: Source[T]`, because a generic body cannot pick
  the impl when it runs. It can fill `S: Source[i64]`.

## Impacts

### Existing Syntax Or Behavior

- `trait Name[...]` and `impl Trait for Type[...]` are errors today, so no valid
  program changes meaning.
- The message `Trait implementations on generic structs aren't supported yet.`
  goes away. `docs/TYPES.md` lists it as a limitation (twice), and
  `book/src/traits.md` says it too.

### Related Proposals

- [Generic Types Proposal] — type parameters and bounds are built. Monomorphization
  ([Part 5]) must copy generic trait impls, and the orphan rule (6.4) must say who
  may write `impl Iterator[f64] for Counter`.
- [For-Each Proposal] — Part C moved to the [Iterator Trait Proposal], which defines `Iterator` and `Iterable` with the [Associated Types Proposal].
- [Iterator Trait Proposal] — uses an associated type for `Iterator`, not a parameter ([Q-item-or-parameter]), so its [Q-one-impl] is answered no. Its blanket impl question ([Q-iterator-is-iterable]) needs an impl over a bound.
- [Enums Proposal] — Part C: methods on `Option[T]` and `Result[T, E]` need trait
  impls on generic types.
- [Collection Methods Proposal] — methods built from `Iterator`.
- [Primitive Impls Proposal] — lists have impls in the standard library, so
  `impl[T] Source[T] for [T]` needs only generic traits. Whether such an impl
  can require something of `T` is [Q-list-bounds] in the
  [Collection Methods Proposal]: it can. List and array impls can have bounds
  ([PR #265]), as in `impl[T: Eq] Eq for [T]`.
- [Trait Types Proposal] — a function taking any `Iterable[Item = T]`.
- [Generic Trait Methods Proposal] — a trait method with type parameters of its own, such as `fun map[U](self, f: fun (T) => U)`. A trait's parameters (Part 2 here) and a method's own parameters have to be stored side by side and substituted together.
- [Generic Supertraits Proposal] — was left out of this proposal.
- [Trait Parameter Bounds Proposal] — was left out of this proposal.
- [Repeated Trait Impls Proposal] — was left out of this proposal.
- [From and Into Proposal] — declares `From[T]` and `Into[T]`, and allows several impls when the method is static.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

##### NEW: tests/run/generic_traits/trait_with_type_parameter.krb

```kirby
trait Source[T] {
  fun next(self): T;
}

struct Counter { pub var n: i64; }

impl Source[i64] for Counter {
  pub fun next(self): i64 = self.n;
}

fun main(): unit {
  let c = Counter { n: 7 };
  @println(c.next());
}
```

###### Expected Outcome

Prints `7`.

##### NEW: tests/run/generic_traits/trait_impl_on_generic_struct.krb

```kirby
struct Box[T] { pub var value: T; }

impl[T: Display] Display for Box[T] {
  pub fun to_string(self): string = "Box(" + self.value.to_string() + ")";
}

fun main(): unit {
  @println(Box { value: 1 }.to_string());
}
```

###### Expected Outcome

Prints `Box(1)`. The test calls `to_string` itself because `@println` does not
use `Display` yet ([Print Through Display Proposal]); it prints `Box instance`
for a struct today. The struct declares no bound. The impl block does ([Q-impl-bounds]), so a `Box[Point]` with no `Display` for `Point` has no `to_string`. A number fills the bound ([Generic Types Proposal] [4.7][gt-4.7]), and the call to `to_string` is found by name when it runs.

##### NEW: tests/run/generic_traits/trait_implemented_with_two_arguments.krb

```kirby
trait Source[T] {
  fun next(self): T;
}

struct Counter { pub var n: i64; }

impl Source[i64] for Counter {
  pub fun next(self): i64 = self.n;
}

impl Source[string] for Counter {
  pub fun next(self): string = "a";
}

fun main(): unit {
  let c = Counter { n: 7 };
  let n: i64 = c.next();
  let s: string = c.next();
  @println(n);
  @println(s);
  @println(Source::[i64].next(c));
}
```

###### Expected Outcome

Prints `7`, `a` and `7`. The expected type of each `let` picks the impl, and
`Source::[i64].next(c)` names it.

##### NEW: tests/run/generic_traits/trait_implemented_with_two_arguments_ambiguous_call_errors.krb

The same two impls, then `let x = c.next();`.

###### Expected Outcome

A compile error that says `Counter` implements `Source[i64]` and `Source[string]`
and shows the qualified call.

##### NEW: tests/run/generic_traits/trait_implemented_with_same_arguments_twice_errors.krb

`impl Source[i64] for Counter` written twice.

###### Expected Outcome

A compile error, as for a plain trait implemented twice.

##### NEW: tests/run/generic_traits/impl_trait_without_arguments_errors.krb

```kirby
trait Source[T] {
  fun next(self): T;
}

struct Counter { pub var n: i64; }

impl Source for Counter {
  pub fun next(self): i64 = self.n;
}
```

###### Expected Outcome

A compile error that says `Source` takes 1 type parameter and none were given.

## Outcome

**Status:** Accepted

Parts 1 to 4 are built ([PR #270], [PR #271], [PR #272]). The limits that were left have their own proposals:

| Work | Where it went |
| --- | --- |
| A generic trait as a supertrait | [Generic Supertraits Proposal] |
| Bounds on a trait's type parameters | [Trait Parameter Bounds Proposal] |
| More than one impl of a generic trait with a static method | [From and Into Proposal] |
| More than one impl of a generic trait for numbers, strings, `bool`, `unit`, lists, arrays and tuples | [Repeated Trait Impls Proposal] |

Associated types are in the [Associated Types Proposal], and trait types in the [Trait Types Proposal].

## Questions

### **Q:** How is a trait's argument written in an impl and in a bound?

**Status:** Answered

`impl Source[i64] for Counter` and `I: Source[i64]`, as in Rust. A call that
names the arguments is written `Source::[i64].next(c)`. Type arguments appear
only in type positions elsewhere in Kirby, and `::` is used only for enum
variants and library prefixes, so `Source::[i64]` joins the two. Rust writes
`<Counter as Source<i64>>::next(&c)` or `Source::<i64>::next(&c)`. The existing `impl Box[T]` already puts the parameters after the name.

Lists, arrays and tuples write the parameters and their bounds right after
`impl`, as in `impl[T: Display] Describe for [T]`. A struct's plain impl
rejects that form (`impl[T: Display] Box[T]` reports `A struct's impl takes its
type parameters from the struct, as in 'impl Box[T]'.`). A trait impl on a
generic struct uses the header form, so the question left is how a trait's
arguments are written in the impl and in a bound.

### **Q:** Does `Box[f64]` implement a trait when `Box[T]` does?

**Status:** Answered

Option (a). A generic struct has one impl of a trait, for every argument, and
the bounds are on the impl block. A second impl of the same trait for the same
generic struct with other arguments is an error. Option (b) is not built.
The question below is how bounds are written.

`typeStructImplementsTrait` takes a type and a trait name. A generic struct's
impl is written once for all arguments, but it may be written only for some
(`impl Display for Box[string]`). Options: (a) one impl per generic struct,
for every argument, with bounds on the parameters; (b) impls for specific
arguments too. (b) needs a rule for two impls that both match.

### **Q:** Can one type implement the same trait with different arguments?

**Status:** Answered

Yes, when the arguments differ. `impl From[f64] for X` together with `impl
From[string] for X` is allowed, and so are `impl Source[i64] for Counter` and
`impl Source[string] for Counter`. Two impls with the same arguments are an
error.

A call such as `c.next()` is resolved like this:

- If the argument types or the type the result is used as pick one impl, that
  impl runs: `let n: i64 = c.next();` and `X.from(1.0)`.
- If they do not, the call is an error that names the impls, as a call to a
  method that two traits both give a type already is (`Named.label(value)`).
- A call that names the trait and its arguments always works:
  `Source::[i64].next(c)`.

Rust does the same (checked with rustc 1.97.0): `let n: i64 = c.next();`
compiles when `C` implements both `Source<i64>` and `Source<String>`, a bare
`let x = c.next();` is error E0283 ("type annotations needed"), and
`<C as Source<i64>>::next(&c)` compiles. Swift has no protocol parameters, and
bans a type conforming to one protocol twice
([SE-0143](https://github.com/apple/swift-evolution/blob/master/proposals/0143-conditional-conformances.md)).

Two impls that overlap, such as `impl[T] Source[T] for Box[T]` with
`impl Source[i64] for Box[i64]`, are an error ([Q-impl-match]).

The methods of each impl are stored under the trait's name with its arguments,
as `Source[i64].next`, so each set of arguments has its own name in the compiled
code.

This was built for methods that take `self`. Two impls whose method is static, as
`From[f64]` and `From[string]` have, are still an error. The
[From and Into Proposal] changes that.

### **Q:** Does a trait impl on a generic struct keep taking its bounds from the struct?

**Status:** Answered

The bounds are written on the impl block, as `impl[T: Display] Display for
Box[T]`. The struct needs no bound. This is the form lists, arrays and tuples
use, and Rust puts bounds there too: the Comprehensive Rust page on
[conditional methods](https://google.github.io/comprehensive-rust/idiomatic/polymorphism/generics/conditional-methods.html)
writes `pub struct Value<T>(T);` and then `impl<T: std::fmt::Display> Value<T>`,
and the [Rust reference](https://doc.rust-lang.org/reference/items/implementations.html)
writes impl parameters "directly after the `impl` keyword". Rust also accepts
the bound on the struct. A plain impl such as `impl Box[T]` keeps taking its
bounds from the struct. Whether it should follow later is not decided.

The options considered were:

`impl Display for Box[T]` needs `T: Display` to call `self.value.to_string()`.
A plain impl already takes its bounds from the struct, and writing them on the
impl is an error (`tests/run/errors/generic_bound_on_impl.krb`):

```
[./tests/run/errors/generic_bound_on_impl.krb:5:15] Error at ':': An impl's type parameters take their bounds from the struct.
```

- The same rule for trait impls, so the struct has to declare the bound. Not chosen.
- A trait impl may add bounds the struct does not have, so `Box[string]` and
  `Box[Point]` can implement `Display` while `Box[T]` with no bound does not.
  Chosen. It needs the check from [Q-impl-match].

Lists, arrays and tuples already work this way: their bounds are written on the
impl block, as in `impl[T: Eq] Eq for [T]` ([PR #265]), and one block is
written for each set of bounds.

### **Q:** Do trait types accept a generic trait?

**Status:** Answered elsewhere. The [Trait Types Proposal] decides it.

The [Trait Types Proposal] asks whether `Iterable[Item = f64]` can stand where a type is
expected. A trait that mentions `Self` outside its receiver cannot be a trait
type, and a trait with parameters may need a second rule.

### **Q:** Does a generic trait need something other than parameters?

**Status:** Answered. Yes: associated types, in the [Associated Types Proposal].
Parameters stay for a trait where one type has several impls, as `From[f64]` and
`From[string]` do. An associated type is for a trait where each type has one
answer, as the item of an `Iterator`.

Rust's `Iterator` has an associated type, `Item`, rather than a parameter. With
a parameter, `I: Iterator[T]` names the item type in every signature that uses it.
Parameters were enough for the For-Each sketch. The [Associated Types Proposal] adds the other kind.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Generic trait**: A trait with type parameters of its own, like `Iterator[T]`
- **Bound**: The traits a type parameter must implement, as in `T: Display`
- **Orphan rule**: The rule that decides which module may write an impl, so two modules cannot write the same one

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Generic Supertraits Proposal]: ../generic-supertraits/PROPOSAL.md
[Trait Parameter Bounds Proposal]: ../trait-parameter-bounds/PROPOSAL.md
[Repeated Trait Impls Proposal]: ../repeated-trait-impls/PROPOSAL.md
[From and Into Proposal]: ../from-into/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Part 5]: ../generic-types/PROPOSAL.md#part-5--monomorphization
[gt-4.7]: ../generic-types/PROPOSAL.md#47-a-primitive-fills-a-bound
[For-Each Proposal]: ../for-each/PROPOSAL.md
[Associated Types Proposal]: ../associated-types/PROPOSAL.md
[PR #270]: https://github.com/kirbylang/kirbylang/pull/270
[PR #271]: https://github.com/kirbylang/kirbylang/pull/271
[PR #272]: https://github.com/kirbylang/kirbylang/pull/272
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
[Enums Proposal]: ../enums/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Q-list-bounds]: ../collection-methods/PROPOSAL.md#q-can-a-list-or-array-impl-require-something-of-its-item-type
[Q-one-impl]: ../iterator-trait/PROPOSAL.md#q-can-one-type-implement-iterator-for-more-than-one-item-type
[Q-item-or-parameter]: ../iterator-trait/PROPOSAL.md#q-is-the-item-type-an-associated-type-or-a-parameter
[Q-iterator-is-iterable]: ../iterator-trait/PROPOSAL.md#q-is-an-iterator-itself-loopable
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Generic Trait Methods Proposal]: ../generic-trait-methods/PROPOSAL.md
[Print Through Display Proposal]: ../print-through-display/PROPOSAL.md

<!-- Questions -->

[Q-bound-syntax]: #q-how-is-a-traits-argument-written-in-an-impl-and-in-a-bound
[Q-impl-match]: #q-does-boxf64-implement-a-trait-when-boxt-does
[Q-same-trait-twice]: #q-can-one-type-implement-the-same-trait-with-different-arguments
[Q-impl-bounds]: #q-does-a-trait-impl-on-a-generic-struct-keep-taking-its-bounds-from-the-struct

<!-- Pull requests -->

[PR #176]: https://github.com/kirbylang/kirbylang/pull/176
[PR #265]: https://github.com/kirbylang/kirbylang/pull/265
