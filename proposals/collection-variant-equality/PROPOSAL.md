---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Collection Variant Equality

A list and an array can be compared with `==`, but an enum that holds one can't get `==` without a written impl. This proposal removes that difference. The question was open in the [Enums Proposal].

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
enum Row {
  Cells([i64]),
}

fun main(): unit {
  let cells: [i64] = [1];
  @println(Row::Cells(cells) == Row::Cells(cells));
}
```

```
Row needs 'impl Eq for Row' to support '==', because variant 'Cells' holds a [i64], which doesn't implement Eq.
```

The message is wrong: `[i64]` does implement `Eq`.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Whether a list or an array in a variant counts as comparable
- An error message that is true

The following is intentionally left out of scope for this proposal:

- `Option` having an `Eq` impl. See the [Option Equality Proposal].

### Implementation Plan

This plan is preliminary.

#### Part 1: Type checker

`typchkValueHasEq` in `src/typecheck.c` accepts numbers, `bool`, `string`, `unit`, tuples of those, and structs and enums that can be compared. It gets a case for lists and arrays, if [Q-equality-list] says so.

#### Part 2: Comparison code

The generated `equals` compares the contents, as `==` on a list does.

#### Part 3: Docs

`docs/TYPES.md` and `docs/CHANGELOG.md`.

## Impacts

### Existing Syntax Or Behavior

- Programs that write their own `impl Eq` keep it.

### Related Proposals

- [Enums Proposal] — Closed. Gives an enum an `equals` method when every value it holds can be compared.
- [Collection Methods Proposal] — Built `Eq` on lists and arrays.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/enums/enum_eq_list_value.krb

```kirby
enum Row {
  Cells([i64]),
}

fun main(): unit {
  let first: [i64] = [1, 2];
  let second: [i64] = [1, 2];
  @println(Row::Cells(first) == Row::Cells(second));
}
```

###### Expected Outcome

Prints `true`.

## Questions

### **Q:** Should a variant that holds a list or an array be comparable?

<!-- [Q-equality-list]: #q-should-a-variant-that-holds-a-list-or-an-array-be-comparable -->

<!-- [Q-equality-list]: #q-should-a-variant-that-holds-a-list-or-an-array-be-comparable -->

**Status:** Open

A tuple of comparable values can be held by a variant, and a list or an array can not (checked on `from_commit`):

```kirby
enum E {
    T((i64, i64)),
    L([i64]),
}

fun main(): unit {
    @println(E::T((1, 2)) == E::T((1, 2)));   // true
    let a: [i64] = [1, 2];
    @println(E::L(a) == E::L(a));
}
```

The second comparison is a compile error:

```
E needs 'impl Eq for E' to support '==', because variant 'L' holds a [i64], which doesn't implement Eq.
```

A variant that holds `[i64; 2]` gives the same error with `[i64; 2]`. A tuple that holds a list is refused as well. Since [PR #265], a list and an array implement `Eq` when their items do, and `==` on them compares contents, so the message is no longer true. The check is `typchkValueHasEq` in `src/typecheck.c`, which accepts numbers, `bool`, `string`, `unit`, tuples of those, and structs and enums that can be compared. It has no case for a list or an array.

Options: (a) A list or array whose items can be compared counts, and the generated comparison compares its contents the way `==` on a list does. An enum with a list in a variant gets `==` and satisfies `T: Eq` with no written impl. (b) Leave it. The enum author writes `impl Eq`. The error message changes to say that lists are not covered, since it is wrong today.

(a) makes the rule for a variant the same as the rule for `==` on the value held. Nothing in the generated code was checked, so how much work (a) is has not been measured.

## Glossary

- **Changes**: the changes proposed in this document.
- **Variant**: one of the named forms of an enum, such as `Cells`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Enums Proposal]: ../enums/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Option Equality Proposal]: ../option-equality/PROPOSAL.md

<!-- Questions and external links -->

[Q-equality-list]: #q-should-a-variant-that-holds-a-list-or-an-array-be-comparable
[PR #265]: https://github.com/kirbylang/kirbylang/pull/265
