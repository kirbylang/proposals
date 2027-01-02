---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Names Through Super

`super::` should reach the names that the module around a block brings in with `use`, and not only the ones it declares.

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
// src/tea.krb has `pub struct Tea { pub grams: i64; }`

// bin/main.krb
use shop::tea::Tea;

module local {
    pub fun weigh(tea: super::Tea): i64 = tea.grams;
}
```

```
[bin/main.krb:4:24] Error at 'super::Tea': The file has no 'Tea'.
```

The block needs its own `use shop::tea::Tea;`. In Rust the same program works (run with rustc
1.100.1).

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `super::name` and `self::name`, in code and in `use` lines, for a name from a `use` line.

The following is intentionally left out of scope for this proposal:

- Blocks that see the names around them without `super::`. They don't, as in Rust.
- Other files. A `use` line stays private to its module.

### How It Works

A `use` line is private to its module. A `module` block can use the private names of the modules
around it, so this makes `use` lines follow the same rule as declarations.

### Implementation Plan

#### Part 1: Looking up names

`resolveNameInModule()` in `src/modules.c` finds what a module declares and its `pub use` names,
and skips its private imports. When the module is the block's own or one around it, those count too.
`importCanDefineName()` has to agree, as a `use` line can then wait for a private one.

#### Part 2: Order

`use super::Tea;` in a block needs no more. The `use` lines are resolved in passes, in any order.

#### Part 3: Language server

Completion after `super::` offers the names.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Modules Proposal] — Closed. Added `super` and `self`.
- [Re-Exports Proposal] — Closed. A `pub use` makes the name visible to other files too, and
  `super::` already reaches it.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `super_reaches_a_used_name` | Runs, for a struct, a function and a module |
| `use_super_of_a_used_trait` | Its methods work in the block |
| `used_name_reached_from_another_file_error` | Still an error |

## Questions

## Glossary

- **Changes**: the changes proposed in this document.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Re-Exports Proposal]: ../re-exports/PROPOSAL.md
