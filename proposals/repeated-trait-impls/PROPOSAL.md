---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Repeated Trait Impls

A struct can implement one generic trait several times with different arguments. Numbers, strings, `bool`, `unit`, lists, arrays and tuples should be able to as well.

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

```kirby
trait Source[T] {
  fun next(self): T;
}

struct Counter {}
impl Source[i64] for Counter { fun next(self): i64 { 1 } }
impl Source[string] for Counter { fun next(self): string { "one" } }
```

That compiles. The same two impls for `i64` do not:

```kirby
impl Source[i64] for i64 { fun next(self): i64 { 1 } }
impl Source[string] for i64 { fun next(self): string { "one" } }
```

```
Error at 'Source': 'i64' already implements 'Source'.
```

`[T]`, `[T; N]` and `(A, B)` give the same error.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- More than one impl of a generic trait, with different arguments, for every type that can have an impl
- Calls picked the same way as for a struct: by the arguments, the expected type, or `Source::[i64].next(x)`

The following is intentionally left out of scope for this proposal:

- Two impls with the same arguments, which stays an error
- Impls for only some item types, such as `impl Source[i64] for [string]`

### Implementation Plan

This plan is preliminary.

#### Part 1: Type checker

Keep a list of impls per trait for these types, as structs and enums do, where the two `already implements` errors are raised in `src/typecheck.c`.

#### Part 2: Names at run time

These types find a method by name at run time, under `Source.next`. Each impl needs its own name, such as `Source[i64].next`, and generic code has to pick the right one.

#### Part 3: Docs

`docs/TYPES.md`, `docs/CHANGELOG.md` and the book.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Generic Traits Proposal] — Closed. Built several impls for structs and enums.
- [Primitive Impls Proposal] — Closed. Impls for numbers, strings, lists and arrays.
- [Iterator Trait Proposal] — Uses an associated type for `Iterator`, so it does not need this.
- [From and Into Proposal] — Needs this, so that a number or a list can have an `Into` for each type that can be built from it. It also allows several impls when the method is static, which this proposal's types need too. Its general impl is compiled once per type, so those calls do not depend on [Q-bound-call].

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/traits/primitive_two_generic_impls.krb

```kirby
trait Scaled[T] {
  fun scaled(self, by: T): T;
}

impl Scaled[i64] for i64 {
  fun scaled(self, by: i64): i64 { self * by }
}

impl Scaled[f64] for i64 {
  fun scaled(self, by: f64): f64 { (self as f64) * by }
}

fun main(): unit {
  let price = 4;
  @println(price.scaled(3));
  @println(price.scaled(0.5));
}
```

###### Expected Outcome

Prints `12`, then `2`.

## Questions

### **Q:** What runs when a bound does not say the argument?

<!-- [Q-bound-call]: #q-what-runs-when-a-bound-does-not-say-the-argument -->

**Status:** Open

A generic call through a bound can leave the trait's argument open, and then the compiled code looks for `Source.next`. With two impls there is no single method by that name. Options: (a) Require the argument in the bound for these types. (b) Work it out where the generic function is called, and pass it on.

## Glossary

- **Changes**: the changes proposed in this document.
- **Generic trait**: a trait with type parameters.
- **Trait impl**: an `impl Trait for Type` block.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[From and Into Proposal]: ../from-into/PROPOSAL.md
[Generic Traits Proposal]: ../generic-traits/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
