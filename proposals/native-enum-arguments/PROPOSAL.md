---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Native Enum Arguments

A built-in function written in C should be able to take an `Option` or a `Result` as an argument.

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

Natives return `Option` and `Result` values, for example `@getenv` and `@parse_int`. No native takes one. C has a function that builds a variant (`stdlibVariant` in `src/native.c`) and no matching function that reads one.

No planned native needs this today.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A C helper that reads an `Option` or a `Result` argument

The following is intentionally left out of scope for this proposal:

- Adding a native that uses the helper for its own sake. The first native that needs one brings it in.
- Arguments of enums that a program declares

### Implementation Plan

This plan is preliminary.

#### Part 1: The helper

Read the variant's position and value from `ObjVariant` in `src/object.h`, which holds `index`, `valueCount` and `values`. The position comes from the order in `stdlib.krb`: `None` then `Some`, `Err` then `Ok`.

#### Part 2: The signature

Native types are declared in `stdlib/stdlib.krb`, such as `native fun @getenv(name: string): Option[string];`. A parameter type of `Option[T]` should already parse. The checker has to be tried with one.

#### Part 3: Tests

A native has no body in Kirby, so the helper is tested with the first native that uses it, and with a C unit test.

## Impacts

### Existing Syntax Or Behavior

- None until a native uses the helper.

### Related Proposals

- [Enums Proposal] — Closed. Declares `Option[T]` and builds them from C.
- [Result Proposal] — Closed. Added the natives that return these types.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: unit/native_enum_arguments.c

###### Expected Outcome

The helper reads `Some`, `None`, `Ok` and `Err` values and gives back what each holds. It runs under the stress collector.

## Questions

### **Q:** Which native is the first to take one?

<!-- [Q-first-native]: #q-which-native-is-the-first-to-take-one -->

**Status:** Open

Without a caller, the helper can't be tried from Kirby. Options: (a) Wait for a native that needs it. (b) Pick one now and build both together.

## Glossary

- **Changes**: the changes proposed in this document.
- **Native function**: a function written in C and built into the language. Its name starts with `@`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Enums Proposal]: ../enums/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md
