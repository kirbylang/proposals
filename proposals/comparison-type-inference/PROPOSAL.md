---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Comparison Type Inference

In `a == b` and `a != b`, the type of one side should fill in the type arguments of the other.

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

A variant often does not say all its type arguments. `Result::Ok(1)` says what `T` is and nothing about `E`. Where a type is expected, the checker fills the rest in. It does not do that across `==`:

```kirby
fun main(): unit {
  let reading: Result[i64, string] = Result::Ok(1);
  @println(reading == Result::Ok(1));
}
```

```
[main.krb:3:31] Error at 'Ok': Can't tell the type arguments of 'Result'. Give the variable a type, such as 'Result[i64, i64]'.
```

`seats == Option::None` fails the same way. The suggested type is also wrong: the error type here is `string`.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- The type of the left side of `==` and `!=` is the expected type of the right side

The following is intentionally left out of scope for this proposal:

- Combining the type arguments of several values, such as the items of a list. See the [Combined Type Arguments Proposal].
- `impl Eq for Option[T]`. See the [Option Equality Proposal].

### Implementation Plan

This plan is preliminary.

#### Part 1: Type checker

In `typchkInferBinary` in `src/typecheck.c`, check the right side of `==` and `!=` with the left side's type as its hint, using `typchkInferHinted`, as `if` branches and `match` arms already do.

#### Part 2: Docs

`docs/TYPES.md` and `docs/CHANGELOG.md`.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning. Some programs that are errors today compile.

### Related Proposals

- [Enums Proposal] — Closed. Describes where a variant takes its type arguments from.
- [Option Equality Proposal] — `seats == Option::None` also needs `Option` to implement `Eq`.
- [Combined Type Arguments Proposal] — The same kind of gap for a group of values.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/enums/result/eq_variant_on_right.krb

```kirby
fun main(): unit {
  let reading: Result[i64, string] = Result::Ok(1);
  @println(reading == Result::Ok(1));
  @println(reading != Result::Err("lost"));
}
```

###### Expected Outcome

Prints `true` twice.

## Questions

### **Q:** What if only the right side knows the type?

<!-- [Q-left-side]: #q-what-if-only-the-right-side-knows-the-type -->

**Status:** Open

`Result::Ok(1) == reading` puts the incomplete value first. Options: (a) Only the left side gives the type, so this stays an error. (b) Either side does: when the left side is a variant that can't tell its type, check the right side first.

(b) is what the items of an `if`/`else` already do with `Option::None`.

## Glossary

- **Changes**: the changes proposed in this document.
- **Type argument**: the type written in brackets, such as `i64` in `Option[i64]`.
- **Expected type**: the type the surrounding code asks for.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Enums Proposal]: ../enums/PROPOSAL.md
[Option Equality Proposal]: ../option-equality/PROPOSAL.md
[Combined Type Arguments Proposal]: ../combined-type-arguments/PROPOSAL.md
