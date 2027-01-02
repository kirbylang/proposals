---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Use Self

`self` in the braces of a `use` line should bring in the module itself, next to names from it.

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

Using a module and a name from it takes two lines:

```kirby
use shop::math;
use shop::math::add;
```

One line is an error:

```kirby
use shop::math::{self, add};
```

```
[bin/main.krb:1:18] Error at 'self': Expect a name.
```

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `use shop::math::{self, add};`, which means the two lines above.
- `{self as maths, add}`.

The following is intentionally left out of scope for this proposal:

- `use shop::math::self;` without braces. It means the same as `use shop::math;`.
- Other forms in the braces. See the [Nested Use Lists Proposal].

### Implementation Plan

#### Part 1: Parser

Accept `self` as a name between the braces in `useDeclaration()` (`src/parser.c`).

#### Part 2: Looking up names

`resolveImport()` in `src/modules.c` looks an item up inside the module of the path. For `self`, the item is that module, with the last part of the path as its name.

#### Part 3: Language server

Hover, go to definition and completion on `self` there.

## Impacts

### Existing Syntax Or Behavior

- `self::name` at the start of a path keeps its meaning: the module the code is in.

### Related Proposals

- [Modules Proposal] — Closed. Gave `self` its meaning at the start of a path.
- [Nested Use Lists Proposal] — `self` would work in the inner braces too.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `use_self_and_a_name` | Runs, with `math::add` and `add` |
| `use_self_with_as` | Runs |
| `use_self_twice_error` | Error at the second |
| `use_self_without_a_path_error` | `use {self};` has no module to mean |

## Questions

### **Q:** Does `self` also bring in a struct or function with the name of the module?

<!-- [Q-self-scope]: #q-does-self-also-bring-in-a-struct-or-function-with-the-name-of-the-module -->

**Status:** Open

A module and a function can share a name: `src/math.krb`, and `pub fun math()` in
`src/lib.krb`. `use shop::math;` brings in both.

- **(a) Only the module.** `self` says which one is meant. Rust does this (run).
- **(b) Both,** so that it is exactly `use shop::math;`.

## Glossary

- **Changes**: the changes proposed in this document.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Nested Use Lists Proposal]: ../nested-use-lists/PROPOSAL.md
