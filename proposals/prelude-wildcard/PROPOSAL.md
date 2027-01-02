---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Prelude Wildcard

`*` should bring in every public name of a module called `prelude`, and of no other module.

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

Each name has to be written in a `use` line. That is meant for most modules, as it keeps the
origin of a name in the file. A project can have a few names that nearly every file needs, and
each file then starts with the same list:

```kirby
use shop::labels::{Label, Priced};
use shop::money::Money;
```

Traits make this longer, as calling their methods needs a `use` line for each.

```kirby
use shop::prelude::*;
```

```
[bin/main.krb:1:20] Error at '*': Expect a name after '::'.
```

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `use shop::prelude::*;`, for a module called `prelude`.

The following is intentionally left out of scope for this proposal:

- `*` for any other module. It is an error that says so.
- Preludes that need no `use` line. Only `std::prelude` has that.
- `*` in braces, and with `as`.

### How It Works

- It brings in every name that is `pub` in the module. A trait among them lets its methods be
  called.
- The file's own names and the names of its other `use` lines win over those from a `*`.
- The names from a `*` win over those of `std::prelude`.
- When two `*` lines bring in one name, using it is an error. Not using it is fine.

The last three are Rust's rules (run with rustc 1.100.1).

### Implementation Plan

#### Part 1: Parser

Accept `*` as the last part of a `use` path in `useDeclaration()` (`src/parser.c`).

#### Part 2: Looking up names

Look in the modules of the `*` lines after the file's own names and its imports, and before
`std::prelude` (`lookUp()` in `src/modules.c`). `moduleHasTrait()` needs the same.

If a prelude can have a `pub use` with `*`, `resolveImports()` has to know it too. Two preludes that
name each other are then not a mistake, and looking up a name has to stop when it comes back to where
it started. Rust's lookup has a [check for that][rust-cycle], besides its repeated passes (read).

#### Part 3: Errors

`'*' can only be used with a module called 'prelude'.`

#### Part 4: Language server

Completion offers the names, and go to definition on `*` opens the prelude.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Modules Proposal] — Closed. Left `*` out, as a new name in a module can break the files that use it.
- [Re-Exports Proposal] — Closed. A prelude can offer names that other files declare.
- [Linter Proposal] — Whether a `*` line can be unused.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `use_a_prelude` | Runs, for a function, a struct and a trait's method |
| `use_star_of_another_module_error` | Says that only a prelude can be used this way |
| `own_name_wins_over_a_prelude` | Runs with the file's own |
| `two_preludes_with_one_name_error` | Error where the name is used |
| `two_preludes_with_one_unused_name` | Runs |

## Questions

### **Q:** Where can a prelude be?

<!-- [Q-prelude-place]: #q-where-can-a-prelude-be -->

**Status:** Open

- **(a) Any module whose last name is `prelude`,** such as `shop::math::prelude`. Rust libraries
  often have several.
- **(b) Only `src/prelude.krb`,** so that a project has one.

### **Q:** Does `*` bring in modules too?

<!-- [Q-prelude-modules]: #q-does--bring-in-modules-too -->

**Status:** Open

- **(a) Every public name,** also of modules, as in Rust.
- **(b) Only declarations.**

## Glossary

- **Changes**: the changes proposed in this document.
- **Prelude**: a module that gathers the names most files need.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Re-Exports Proposal]: ../re-exports/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md

<!-- Sources -->

[rust-cycle]: https://github.com/rust-lang/rust/blob/8fa4b7bfca30a67e44bb3fd5bb0ce33099975313/compiler/rustc_resolve/src/imports.rs#L313-L367
