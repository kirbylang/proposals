---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Generic Supertraits

A trait with type parameters should be usable as a supertrait, as in `trait Numbered: Source[i64]`.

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

A supertrait is a trait that another trait requires. A trait without parameters can be one. A generic trait can not:

```kirby
trait Source[T] {
  fun next(self): T;
}

trait Numbered: Source[i64] {
  fun label(self): string;
}
```

```
[main.krb:5:23] Error at '[': Expect '{' before trait body.
```

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `trait Numbered: Source[i64]`, with the argument written
- A supertrait that uses the trait's own parameter, as `trait Peek[T]: Source[T]`

The following is intentionally left out of scope for this proposal:

- Bounds on a trait's parameters. See the [Trait Parameter Bounds Proposal].
- Associated types. See the [Associated Types Proposal].

### Implementation Plan

This plan is preliminary.

#### Part 1: Parser

Accept type arguments after a supertrait name, in the same way a bound does (`src/parser.c`).

#### Part 2: Type checker

An impl of `Numbered` needs an impl of `Source[i64]` for the same type. A bound `I: Numbered` also gives the methods of `Source[i64]`. `docs/TYPES.md` lists this as a limitation today.

#### Part 3: Names at run time

A method is stored under the trait's name with its arguments, such as `Source[i64].next`. A call through a supertrait has to use the same name.

#### Part 4: Docs

`docs/TYPES.md`, `docs/CHANGELOG.md` and the book.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Generic Traits Proposal] — Closed. Left generic supertraits unsupported.
- [Associated Types Proposal] — Allows a bound on an associated type, which also has to work through a supertrait.
- [Trait Parameter Bounds Proposal] — A supertrait that passes on a parameter has to satisfy its bounds.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/traits/generic_supertrait.krb

```kirby
trait Source[T] {
  fun next(self): T;
}

trait Numbered: Source[i64] {
  fun label(self): string;
}

struct Ticket {}

impl Source[i64] for Ticket {
  fun next(self): i64 { 7 }
}

impl Numbered for Ticket {
  fun label(self): string { "ticket" }
}

fun show[I: Numbered](item: I): unit {
  @println($"{item.label()} {item.next()}");
}

fun main(): unit {
  show(Ticket {});
}
```

###### Expected Outcome

Prints `ticket 7`.

##### NEW: tests/run/errors/generic_supertrait_missing_impl.krb

###### Expected Outcome

`impl Numbered for Ticket` with no `impl Source[i64] for Ticket` does not compile, and the error names `Source[i64]`.

## Questions

### **Q:** Can a trait require one generic trait twice?

<!-- [Q-two-supertraits]: #q-can-a-trait-require-one-generic-trait-twice -->

**Status:** Open

`trait Both: Source[i64] + Source[string]` would give two methods named `next`. Options: (a) Allow it, and a call picks by the expected type or names the trait, as for two impls. (b) An error.

## Glossary

- **Changes**: the changes proposed in this document.
- **Supertrait**: a trait that another trait requires, written after `:`.
- **Generic trait**: a trait with type parameters.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Generic Traits Proposal]: ../generic-traits/PROPOSAL.md
[Associated Types Proposal]: ../associated-types/PROPOSAL.md
[Trait Parameter Bounds Proposal]: ../trait-parameter-bounds/PROPOSAL.md
