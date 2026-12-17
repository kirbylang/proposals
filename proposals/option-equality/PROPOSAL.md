---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Option Equality

Two `Option` values should be comparable with `==` when the values they hold are.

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

`Result` implements `Eq` in `stdlib/stdlib.krb`. `Option` does not, so this does not compile:

```kirby
fun main(): unit {
  let seats: Option[i64] = Option::Some(1);
  @println(seats == Option::Some(1));
}
```

```
[main.krb:3:18] Error at '==': Option[i64] needs 'impl Eq for Option[i64]' to support '==', because variant 'Some' holds a _, which doesn't implement Eq.
```

The message also prints `_` where it should name the type.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `impl[T: Eq] Eq for Option[T]` in `stdlib/stdlib.krb`
- The `_` in the error message

The following is intentionally left out of scope for this proposal:

- Ordering two `Option` values. See the [Ordering Proposal].
- Working out the type of `Option::None` on one side of `==`. See the [Comparison Type Inference Proposal].

### Implementation Plan

This plan is preliminary.

#### Part 1: The impl

Add `impl[T: Eq] Eq for Option[T]` next to the `Display` impl. `None` equals `None`, and `Some(a)` equals `Some(b)` when `a == b`. Stack trace snapshots depend on the line numbers of `stdlib.krb`, so some `.err` files change.

#### Part 2: The message

Name the type a variant holds in the error, in `src/typecheck.c`.

#### Part 3: Docs

`docs/CHANGELOG.md` and the book.

## Impacts

### Existing Syntax Or Behavior

- **Breaking:** a program that writes its own `impl Eq` for `Option` would then have two, which is an error. It has to delete its own.

### Related Proposals

- [Enums Proposal] — Closed. Declares `Option[T]`. An enum with values needs an `impl Eq` when it takes type parameters.
- [Comparison Type Inference Proposal] — `a == Option::None` needs both proposals to work.
- [Ordering Proposal] — Changes the `Ord` trait, and leaves `Eq` as it is.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/enums/option/option_eq.krb

```kirby
fun main(): unit {
  let booked: Option[i64] = Option::Some(1);
  let free: Option[i64] = Option::None;
  @println(booked == booked);
  @println(booked == free);
}
```

###### Expected Outcome

Prints `true`, then `false`.

##### NEW: tests/run/errors/option_eq_without_eq_value.krb

```kirby
struct Seat {}

fun main(): unit {
  let a: Option[Seat] = Option::None;
  @println(a == a);
}
```

###### Expected Outcome

Does not compile. The error names `Seat` as the type that does not implement `Eq`.

## Questions

### **Q:** Does `Option` get anything besides `Eq`?

<!-- [Q-ne-method]: #q-does-option-get-anything-besides-eq -->

**Status:** Open

A method such as `contains(value)` would test for a given value without building an `Option` to compare with. Options: (a) `Eq` only. (b) `Eq` and `contains`, as Rust has on lists.

## Glossary

- **Changes**: the changes proposed in this document.
- **Eq**: the trait behind `==` and `!=`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Enums Proposal]: ../enums/PROPOSAL.md
[Ordering Proposal]: ../ordering/PROPOSAL.md
[Comparison Type Inference Proposal]: ../comparison-type-inference/PROPOSAL.md
