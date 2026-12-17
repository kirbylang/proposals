---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Never Variant Match

A value of type `never` can't exist, so a variant that holds one can't be built. This proposal decides whether a `match` still has to name it.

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
fun main(): unit {
  let reading: Result[i64, never] = Result::Ok(1);
  match (reading) {
    Result::Ok(value) => @println(value),
  }
}
```

```
[main.krb:3:3] Error: This match doesn't cover Result[i64, never]::Err(_). Add an arm for it or a '_' arm.
```

The `Err` arm can never run. `Option[never]` is the same with `Some`.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Whether an arm for a variant that can't be built is required

The following is intentionally left out of scope for this proposal:

- Other uses of `never`. See the [Never Type Proposal].

### Implementation Plan

This plan is preliminary.

#### Part 1: Coverage check

If [Q-never-match] is answered yes, `src/match_check.c` leaves out a variant when one of its values has type `never`. Writing the arm stays allowed.

#### Part 2: Docs

`docs/TYPES.md` and `docs/CHANGELOG.md`.

## Impacts

### Existing Syntax Or Behavior

- Under either answer, programs that compile today still compile.

### Related Proposals

- [Never Type Proposal] — Closed. Raised the question and moved it to the Enums proposal.
- [Enums Proposal] — Closed. Built generic enums, so the question can be tried.
- [Pattern Matching Proposal] — Closed. A `match` has to cover every case.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/match/match_never_variant_left_out.krb

```kirby
fun main(): unit {
  let reading: Result[i64, never] = Result::Ok(1);
  match (reading) {
    Result::Ok(value) => @println(value),
  }
}
```

###### Expected Outcome

If the answer is yes, prints `1`. If no, does not compile and the error names the missing arm.

## Questions

### **Q:** Does a `match` need an arm for a variant that holds `never`?

<!-- [Q-never-match]: #q-does-a-match-need-an-arm-for-a-variant-that-holds-never -->

**Status:** Open

Options: (a) No. The arm may be left out, as Rust allows. (b) Yes, every variant is named, as TypeScript requires (TS2366).

Rust 1.97 and TypeScript 7.0.2 were both run for the [Never Type Proposal].

## Glossary

- **Changes**: the changes proposed in this document.
- **never**: the type of something that does not finish, such as a call to `@panic`. No value has this type.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Enums Proposal]: ../enums/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Never Type Proposal]: ../never-type/PROPOSAL.md

<!-- Questions and external links -->

[Q-never-match]: #q-does-a-match-need-an-arm-for-a-variant-that-holds-never
