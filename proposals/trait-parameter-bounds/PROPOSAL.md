---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Trait Parameter Bounds

A trait's type parameters should be able to name the traits their arguments must implement, as in `trait Report[T: Display]`.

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

A function, struct and enum can bound a type parameter. A trait can not:

```kirby
trait Report[T: Display] {
  fun headline(self): T;
}
```

```
[main.krb:1:15] Error at ':': A trait's type parameters can't have bounds.
```

So a function that is bounded by the trait can't assume anything about `T`, and has to repeat the bound.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Bounds on a trait's parameters, checked where the trait is implemented and named

The following is intentionally left out of scope for this proposal:

- Generic supertraits. See the [Generic Supertraits Proposal].
- `where` clauses

### Implementation Plan

This plan is preliminary.

#### Part 1: Parser

Remove the error in `src/parser.c` and keep the bounds on the trait, as a struct does.

#### Part 2: Type checker

Check the arguments of `impl Report[Point] for X` and of a bound `R: Report[U]` against the trait's bounds, the same way arguments of a generic struct are checked (near line 780 of `src/typecheck.c`).

#### Part 3: Docs

`docs/TYPES.md`, `docs/CHANGELOG.md` and the book.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Generic Traits Proposal] — Closed. Left bounds on trait parameters out.
- [Generic Types Proposal] — Defines bounds.
- [Generic Supertraits Proposal] — A supertrait that passes on a parameter has to satisfy its bounds.
- [Associated Types Proposal] — Allows bounds on an associated type, which should follow the same rules.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/traits/trait_parameter_bound.krb

```kirby
trait Report[T: Display] {
  fun headline(self): T;
}

struct Weather {}

impl Report[string] for Weather {
  fun headline(self): string { "rain" }
}

fun main(): unit {
  @println(Weather {}.headline());
}
```

###### Expected Outcome

Prints `rain`.

##### NEW: tests/run/errors/trait_parameter_bound_not_met.krb

###### Expected Outcome

`impl Report[Point] for Weather`, where `Point` has no `Display`, does not compile and names the missing impl.

## Questions

### **Q:** Does a function that names the trait repeat the bound?

<!-- [Q-repeat-bound]: #q-does-a-function-that-names-the-trait-repeat-the-bound -->

**Status:** Open

In `fun show[R: Report[U], U](r: R)`, is `U` known to implement `Display`? Options: (a) Yes, the trait's bound carries over. (b) No, the function writes `U: Display`, as Rust requires for a bound on a trait's parameter.

## Glossary

- **Changes**: the changes proposed in this document.
- **Bound**: a trait that a type parameter's type must implement.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Generic Traits Proposal]: ../generic-traits/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Associated Types Proposal]: ../associated-types/PROPOSAL.md
[Generic Supertraits Proposal]: ../generic-supertraits/PROPOSAL.md
