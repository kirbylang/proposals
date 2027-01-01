---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Module Constants

A top-level `let` should be able to use a top-level `let` from another module.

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

In one file, a `let` can use one above it:

```kirby
let PI = 3;
let TAU = PI * 2;
```

From another file it can't:

```kirby
// src/math.krb
pub let PI = 3;
```

```kirby
// bin/main.krb
use shop::math;

let TAU = math::PI * 2;
```

```
[bin/main.krb:3:5] Error at 'TAU': A top-level 'let' can only be assigned a comptime value.
```

`math::PI` is a comptime value, so the message is also wrong. Inside a function,
`math::PI * 2` works.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Using a `let` of another module in a top-level `let` or `var`, when its value is a comptime value.

The following is intentionally left out of scope for this proposal:

- More kinds of comptime values, such as the result of a function.
- Using a `let` that is written further down in one file ([Q-const-order]).
- Using one as the length of an array.

### How It Works

The value of a top-level `let` is worked out when its file is loaded. `krb` loads files in the
order of their paths, so `src/math.krb` can be loaded after a file that needs `PI`. The
declarations have to run in the order that they need each other.

### Implementation Plan

#### Part 1: The check

`topLevelCheck()` in `src/top_level.c` runs on one file and keeps the names of the `let`s above the current one. It has to know the comptime `let`s of every file.

#### Part 2: Order

Sort the top-level `let`s and `var`s by what they use, over all files of the project, before
they are compiled. Go does this for package variables.

#### Part 3: Circles

Two `let`s that need each other are an error that names both. Rust: E0391 (run with rustc
1.100.1).

#### Part 4: Message

Until then, the error can say that a `let` from another file can't be used here. That part can be built alone.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Modules Proposal] — Closed.
- [Top-Level Declarations Proposal] — Closed. Says what a comptime value is.
- [Macros Proposal] — Builds on comptime values.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `let_uses_a_let_of_another_module` | Runs, whichever file is loaded first |
| `let_uses_an_imported_let` | Runs with `use shop::math::PI;` |
| `lets_that_use_each_other_error` | Names both |
| `let_uses_a_var_of_another_module_error` | A `var` is not a comptime value |

## Questions

### **Q:** Can a `let` use one that is further down in the same file?

<!-- [Q-const-order]: #q-can-a-let-use-one-that-is-further-down-in-the-same-file -->

**Status:** Open

It is an error today. Sorting would make it possible.

- **(a) Allow it,** so that one file follows the same rule as two.
- **(b) Keep the error.**

## Glossary

- **Changes**: the changes proposed in this document.
- **Comptime value**: a value that is known when the program is compiled.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Macros Proposal]: ../macros/PROPOSAL.md

<!-- Questions -->

[Q-const-order]: #q-can-a-let-use-one-that-is-further-down-in-the-same-file
