---
status: Draft
category: feature
created: 2026-12-12
from_commit: 4521dbb0
---

# Proposal: Associated Types

A type that a trait leaves for each impl to choose, such as the item type of an
`Iterator`. The trait names it, the impl fills it in, and code that is generic
over the trait refers to it without a type parameter of its own.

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

The [Generic Traits Proposal] lets a trait take type parameters, as in
`trait Source[T]`. That is built ([PR #270], [PR #271], [PR #272]). A trait with
a parameter can be implemented more than once by one type:

```kirby
impl Source[i64] for Counter { pub fun next(self): i64 = self.n; }
impl Source[string] for Counter { pub fun next(self): string = "a"; }
```

That is the right tool when one type really has several impls, as `From[f64]`
and `From[string]` do. It is the wrong tool for a trait where each type has
one answer. A counter walks one kind of item. With a parameter, three things
go wrong, and each was checked with rustc 1.97.0.

**Every user of the trait has to name the item.** A function over any source
takes two parameters, and a function over a collection and its walk takes three:

```rust
trait Walk<T> { fn next(&mut self) -> Option<T>; }
trait Many<T, W: Walk<T>> { fn walker(&self) -> W; }
fn count<T, W: Walk<T>, M: Many<T, W>>(m: &M) -> usize { ... }
```

With an associated type the same function is `fn count<M: Many>(m: &M)`.

**A blanket impl cannot be written.** The Iterator proposal wants every
iterator to be loopable with `impl[T, I: Iterator[T]] Iterable[T] for I`. That
works because `T` appears in `Iterable[T]`. A blanket impl for a trait that has
no parameter does not:

```rust
trait Foo { fn go(&self); }
trait Src<T> { fn next(&mut self) -> T; }
impl<I: Src<T>, T> Foo for I { fn go(&self) {} }
// error[E0207]: the type parameter `T` is not constrained by the impl trait, self type, or predicates
```

With `type Item;` in `Src`, `impl<I: Src> Foo for I` compiles.

**A loop over a type is ambiguous.** `for (x in X)` has to know the item type.
With a parameter, `X` can implement `Iterator[i64]` and `Iterator[string]`
together, and the loop needs a rule or an error ([Q-one-impl] in the [Iterator
Trait Proposal]). With an associated type there is one answer per type.

Rust makes this split. `Iterator` has `type Item`, and a type with two impls is
`error[E0119]: conflicting implementations of trait Iterator for type C`. `Add`
keeps a parameter (`Add<i64>` and `Add<V>` on one type are allowed, and each
picks its own `type Output`). Java has no choice: `class C implements
Iterable<Integer>, Iterable<String>` is `error: repeated interface`.

Kirby cannot write a trait with an associated type today:

```kirby
trait Source {
  type Item;
  fun next(self): Self::Item;
}
```

```
[main.krb:2:3] Error at 'type': Expect method signature in trait body.
[main.krb:3:23] Error at '::': Expect ';' after trait method signature.
```

Kirby already has `type Name = ...;` for aliases (`tests/run/types/type_alias_simple.krb`).

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Declaring an associated type in a trait: `type Item;`
- Filling it in an impl: `type Item = i64;`
- Naming it in a trait's signatures, `Self::Item`, and in generic code,
  `I::Item`
- A bound on an associated type: `type Item: Display;`
- Pinning it in a bound: `I: Source[Item = i64]`
- A trait with both parameters and associated types: `Add[Rhs]` with
  `type Output;`

The following is intentionally left out of scope for this proposal:

- A `where` clause, for conditions between two types. See [Q-where].
- Defaults for an associated type ([Q-item-bounds]).
- Changing `Iterator`, `Iterable` or the operator traits. Those proposals
  decide how they use this one: the [Iterator Trait Proposal] first.
- Trait types (a trait name where a type is expected). See the [Trait Types Proposal].

### Implementation Plan

The parts are in the order they can be built. Each is its own patch.

#### Part 1: Parse

- `type Name;` inside a trait body, beside the method signatures.
- `type Name = Type;` inside a trait impl body, beside the methods.
- `Self::Name` and `Param::Name` in a type position. The parser already reads
  `::` for enum variants and library prefixes, and a type position has no
  variant, so there is no clash.
- A named argument in a bound or trait argument list: `Source[Item = i64]`,
  and after the positional ones, `Add[i64, Output = V]`. This shares the
  brackets that [Generic Traits Proposal] Part 1 reads.

#### Part 2: A trait keeps its associated types

- The trait `Type` gets a list of associated type names, next to its parameter
  names and methods.
- A declaration can have bounds, `type Item: Display;` or
  `type Iter: Iterator[Item = Self::Item];`, written as a parameter's bounds
  are. An impl's type must meet them, and generic code can use them on
  `I::Item`. A named argument can use `Self::Item`.
- An impl must fill every name, once. A missing one and an extra one are
  errors, worded like the existing missing-method errors.
- `Self::Item` in a method signature inside the trait stays unresolved. In an
  impl, the checker replaces it with the impl's type, so `fun next(self): i64`
  is checked against `fun next(self): Self::Item`.

#### Part 3: Use in generic code

- `I::Item`, with `I: Source`, is a type that depends on `I`. Inside the
  function it is opaque, as `T` is today: only what the bound says about it can
  be used. At a call, it is replaced with the argument's `Item`.
- A bound with a named argument, `I: Source[Item = i64]`, is checked at the
  call. A type whose `Item` is another type is an error that names both.
- A parameter with two bounds that both declare the same name (`T: A + B`,
  each with `type Item`) makes `T::Item` an error. See [Q-same-name].

#### Part 4: Parameters and associated types together

- A trait can take parameters and declare associated types. The parameters pick
  the impl and the associated type is that impl's answer, so
  `impl Add[i64] for V { type Output = V; ... }` and
  `impl Add[V] for V { type Output = i64; ... }` can both exist.
- A call on a value with several impls picks the impl as in the [Generic Traits
  Proposal], and the result type follows from the impl it picked.

## Impacts

### Existing Syntax Or Behavior

- `type` inside a trait body and inside an impl body are errors today, so no
  valid program changes meaning.
- A trait with no associated types is unchanged.
- `Name::Name` in a type position is an error today. `Color::Red` stays an
  enum variant in an expression.

### Related Proposals

- [Generic Traits Proposal] — built first. Its question "Does a generic trait
  need something other than parameters?" is answered by this proposal.
- [Iterator Trait Proposal] — the first user. `Iterator` has `type Item` ([Q-item-or-parameter]), and what `iter` returns ([Q-iter-type]) uses a bound on an associated type ([Q-item-bounds], decided).
- [From and Into Proposal] — designs an impl for a bare type parameter, which the general impl test here needs.
- [Trait Types Proposal] — a trait with an associated type used as a type has to
  say what the type is, as Rust requires (`&dyn Src` is `error[E0191]: the value
  of the associated type Item in Src must be specified`).
- [Generic Trait Methods Proposal] — a method's own parameters and an
  associated type can appear in one signature, such as `fun map[U](self, f: fun
  (Self::Item) => U)`. They are substituted together.
- [Generic Types Proposal] — monomorphization ([Part 5]) copies the impl's
  associated types with the rest of the impl.
- [Collection Methods Proposal] — `map` and `filter` over an `Iterator`.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The tests below use the proposed syntax. They go in `tests/run/associated_types/`.

##### NEW: tests/run/associated_types/trait_with_associated_type.krb

```kirby
trait Source {
  type Item;
  fun next(self): Self::Item;
}

struct Counter { pub var n: i64; }

impl Source for Counter {
  type Item = i64;
  pub fun next(self): i64 = self.n;
}

fun first[I: Source](i: I): I::Item = i.next();

fun main(): unit {
  @println(first(Counter { n: 7 }));
}
```

###### Expected Outcome

Prints `7`. `first` has one type parameter, and its result type is `Counter`'s
`Item`.

##### NEW: tests/run/associated_types/bound_pins_the_associated_type.krb

```kirby
fun total[I: Source[Item = i64]](i: I): i64 = i.next() + 1;
```

With `Counter` as above and a second struct whose `Item` is `string`, called on
both.

###### Expected Outcome

The call on `Counter` runs. The call on the other struct is a compile error that
says its `Item` is `string`, not `i64`.

##### NEW: tests/run/associated_types/trait_with_parameter_and_associated_type.krb

```kirby
trait Plus[Rhs] {
  type Output;
  fun plus(self, other: Rhs): Self::Output;
}

struct V { pub var n: i64; }

impl Plus[i64] for V {
  type Output = V;
  pub fun plus(self, other: i64): V = V { n: self.n + other };
}

impl Plus[V] for V {
  type Output = i64;
  pub fun plus(self, other: V): i64 = self.n + other.n;
}

fun main(): unit {
  let a: V = V { n: 1 }.plus(2);
  let b: i64 = V { n: 1 }.plus(V { n: 2 });
  @println(a.n);
  @println(b);
}
```

###### Expected Outcome

Prints `3` and `3`. The argument types pick the impl, and its `Output` is the
result.

##### NEW: tests/run/associated_types/blanket_impl_over_a_bound.krb

```kirby
trait Walk { type Item; fun next(self): Self::Item; }
trait Describe { fun describe(self): string; }

impl[I: Walk] Describe for I {
  pub fun describe(self): string = "a walk";
}
```

###### Expected Outcome

Compiles. Any type that implements `Walk` has `describe`. (The same impl with a
trait parameter in `Walk` and no parameter in `Describe` is the error shown in
the problem statement.) Whether a blanket impl is allowed at all is decided in
the [Iterator Trait Proposal] ([Q-iterator-is-iterable]). An impl for a bare
type parameter is designed in the [From and Into Proposal].

##### NEW: tests/run/associated_types/associated_type_bound.krb

```kirby
trait Shown {
  type Item: Display;
  fun get(self): Self::Item;
}

fun show[S: Shown](s: S): string = s.get().to_string();
```

With an impl whose `type Item = i64;`.

###### Expected Outcome

Compiles and runs. `to_string` is found through the bound on `Item`.

##### NEW: tests/run/associated_types/associated_type_bound_not_met_errors.krb

The same trait, with an impl whose `type Item = Point;` and no `Display` for `Point`.

###### Expected Outcome

A compile error that says `Point` does not implement `Display`, required by `Item` of `Shown`.

##### NEW: tests/run/associated_types/associated_type_missing_in_impl_errors.krb

An `impl Source for Counter` with no `type Item = ...;`.

###### Expected Outcome

A compile error that says `Counter` does not fill `Item` of `Source`.

##### NEW: tests/run/associated_types/associated_type_filled_twice_errors.krb

`type Item = i64;` written twice in one impl.

###### Expected Outcome

A compile error that names `Item`.

##### NEW: tests/run/associated_types/associated_type_not_in_trait_errors.krb

`type Other = i64;` in an impl of a trait that has no `Other`.

###### Expected Outcome

A compile error that says `Source` has no associated type `Other`.

##### NEW: tests/run/associated_types/associated_type_method_contradicts_impl_errors.krb

`type Item = i64;` with `pub fun next(self): string`.

###### Expected Outcome

The existing method signature mismatch error, naming `i64` as what the
signature should have been.

##### NEW: tests/run/associated_types/associated_type_ambiguous_name_errors.krb

A function with `T: A + B` where both traits declare `type Item`, returning
`T::Item`.

###### Expected Outcome

A compile error that names both traits ([Q-same-name]).

##### NEW: tests/run/associated_types/associated_type_on_a_type_with_no_trait_errors.krb

`i64::Item` and `Counter::Item` for a struct that is not a parameter.

###### Expected Outcome

A compile error that says `Item` is only available through a parameter's bound
or `Self` in a trait.

## Questions

### **Q:** What is the syntax to declare and fill an associated type?

**Status:** Answered

Options were: reuse `type` (`type Item;` in the trait, `type Item = i64;` in the
impl, as Rust does); a new keyword (`assoc Item;`); or no declaration in the
impl, with the checker reading the type from the method signatures (Swift
allows this: `associatedtype Item` in the protocol, and a conforming type
either writes `typealias Item = Int` or lets the compiler infer it).

#### Answer

Reuse `type`. No new keyword, and it reads like the alias form Kirby already
has. Decided 2026-12-12.

### **Q:** How is an associated type written where it is used?

**Status:** Answered

Inside a trait, `Self::Item`. For a generic parameter bound by the trait,
`I::Item`. Rust has both, and also a long form, `<I as Source>::Item`, which
compiles to the same type (checked with rustc 1.97.0). The other option was a
dot, `I.Item`, which matches member access but reads like a value named `I`.

#### Answer

`Self::Item` and `I::Item`. Decided 2026-12-12. The long form is not part of
this proposal. [Q-same-name] covers when the short form is ambiguous.

### **Q:** How does a bound pin an associated type?

**Status:** Answered

Rust writes `I: Iterator<Item = i64>`, and a type whose `Item` differs is
`error[E0271]: type mismatch resolving <D as Src>::Item == i64`. Kirby has no
`where` clause, and traits already take their arguments in brackets, so the
choices were: a named argument in the brackets, a `where` clause, or both.

#### Answer

A named argument in the brackets, `I: Source[Item = i64]`. A `where` clause is
not part of this proposal; see [Q-where]. Decided 2026-12-12.

### **Q:** Can one trait have both parameters and associated types?

**Status:** Answered

Rust does: `Add<Rhs>` has `type Output`, so `Add<i64>` and `Add<V>` on one type
each pick their own `Output` (checked with rustc 1.97.0). Without this, an
operator trait could never return a type other than its operands.

#### Answer

Yes. Decided 2026-12-12. Part 4 covers it.

### **Q:** What if a parameter has two bounds with the same associated type name?

<!-- [Q-same-name]: #q-what-if-a-parameter-has-two-bounds-with-the-same-associated-type-name -->

**Status:** Open

`fn f<T: A + B>(t: T) -> T::Item` is `error[E0221]: ambiguous associated type
Item in bounds of T` in Rust, when both `A` and `B` declare `Item` (checked with
rustc 1.97.0). Rust's way out is the long form, `<T as A>::Item`. Options: an
error that asks the user to rename one trait's type, since Kirby has no long
form; a Kirby form of the long form, such as `A::Item[T]` (not designed); or
allow only one bound per parameter that has a name `Item`.

Recommendation: the error for now. It is rare, since two traits with the same
associated name on one parameter is rare, and a long form can be added without
changing anything written before.

### **Q:** Can an associated type have a bound or a default?

<!-- [Q-item-bounds]: #q-can-an-associated-type-have-a-bound-or-a-default -->

**Status:** Answered

Rust allows `type Item: Display;` (a bound the impl's type must meet, so
generic code can call `to_string` on `I::Item`) and Swift allows
`associatedtype ItemType: Item`. Without a bound, generic code can do nothing
with `I::Item` except pass it along. A default (`type Item = i64;` in the trait)
is unstable in Rust and is not needed here.

Options: no bounds in this proposal, and add them later; or allow
`type Item: Display;` in Part 2. The [Iterator Trait Proposal] needs them:
`Iterable` has `type Iter: Iterator[Item = Self::Item];`, so generic code can
call `next` on the walk `iter` returns. Without bounds, `Iterable` has to
return a trait type or take a second parameter ([Q-iter-type]).

An `I: Source` function that needs to print the item can say
`I: Source[Item = i64]`, or take a second parameter `T: Display` with
`I: Source[Item = T]`, but only a bound on the declaration lets `Iterable` name
its walk.

#### Answer

Bounds are allowed, in Part 2, with the same syntax as a parameter's bounds:
`type Iter: Iterator[Item = Self::Item];`. Decided 2026-12-12. A default is not
part of this proposal, since Rust has not stabilized it either (`error[E0658]:
associated type defaults are unstable`, checked with rustc 1.97.0).

### **Q:** Should Kirby get a `where` clause?

<!-- [Q-where]: #q-should-kirby-get-a-where-clause
[Where Clauses Proposal]: ../where-clauses/PROPOSAL.md -->

**Status:** Open

A named argument covers "this associated type is `i64`". It does not cover a
condition between two types, such as two sources with the same item
(`B: Source[Item = A::Item]` can be written with a named argument, but a bound
on the item itself, `A::Item: Display`, cannot), and a long bound list is easier
to read after the signature. Rust and Swift both have `where`.

This is a separate feature with its own questions (where it goes, how it reads
beside type parameter lists, whether it replaces bounds in brackets). It has its
own experimental proposal, the [Where Clauses Proposal]. Nothing here needs it.

### **Q:** How does the compiled code hold an associated type?

<!-- [Q-runtime]: #q-how-does-the-compiled-code-hold-an-associated-type -->

**Status:** Open

Types are checked at compile time and not stored in the compiled code, so
the associated type of an impl has no run-time cost. The method names in
compiled code are `Trait.method`, or with parameters `Trait[args].method`
([Generic Traits Proposal]). An associated type is not part of that name,
since it does not pick the impl, so two impls that differ only by `Item` are
the "same arguments twice" error. Needs a test, and a note in
`docs/TYPES.md`.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Associated type**: A type a trait names and each impl picks, as `Item` in `trait Source { type Item; }`
- **Bound**: The traits a type parameter must implement, as in `T: Display`
- **Blanket impl**: An impl for every type that meets a bound, as in `impl[I: Walk] Describe for I`
- **Opaque**: A type that generic code knows only by its bounds, so it can call the bound's methods and nothing else

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Questions -->

[Q-same-name]: #q-what-if-a-parameter-has-two-bounds-with-the-same-associated-type-name
[Q-item-bounds]: #q-can-an-associated-type-have-a-bound-or-a-default
[Q-where]: #q-should-kirby-get-a-where-clause
[Q-runtime]: #q-how-does-the-compiled-code-hold-an-associated-type

<!-- Related proposals -->

[From and Into Proposal]: ../from-into/PROPOSAL.md
[Generic Traits Proposal]: ../generic-traits/PROPOSAL.md
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
[Q-one-impl]: ../iterator-trait/PROPOSAL.md#q-can-one-type-implement-iterator-for-more-than-one-item-type
[Q-iter-type]: ../iterator-trait/PROPOSAL.md#q-what-does-iter-return
[Q-item-or-parameter]: ../iterator-trait/PROPOSAL.md#q-is-the-item-type-an-associated-type-or-a-parameter
[Q-iterator-is-iterable]: ../iterator-trait/PROPOSAL.md#q-is-an-iterator-itself-loopable
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Generic Trait Methods Proposal]: ../generic-trait-methods/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Part 5]: ../generic-types/PROPOSAL.md#part-5--monomorphization
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md

<!-- Pull requests -->

[PR #270]: https://github.com/kirbylang/kirbylang/pull/270
[PR #271]: https://github.com/kirbylang/kirbylang/pull/271
[PR #272]: https://github.com/kirbylang/kirbylang/pull/272
