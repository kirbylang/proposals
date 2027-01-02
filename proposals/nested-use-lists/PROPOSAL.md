---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Nested Use Lists

Braces in a `use` line should be able to hold paths and more braces.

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

Names from several modules need a line for each module:

```kirby
use shop::math::{add, sub};
use shop::cart;
```

```kirby
use shop::{math::{add, sub}, cart};
```

```
[bin/main.krb:1:16] Error at '::': Expect '}' after the names.
```

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Paths in braces, as in `use shop::{math::add, cart};`.
- Braces in braces, to any depth.

The following is intentionally left out of scope for this proposal:

- `self` in braces. See the [Use Self Proposal].

### How It Works

The nested line means the same as the separate lines.

### Implementation Plan

#### Part 1: Syntax tree

`UseNode` in `src/ast.h` has one path and a list of names. Either an item gets a path of its own,
or the parser makes one `UseNode` for each module.

#### Part 2: Parser

`useDeclaration()` in `src/parser.c` reads the braces with a loop, and would call itself for each item.

#### Part 3: Looking up names

`addImports()` and `finalizeImports()` in `src/modules.c` handle each item with the path in front of it.

#### Part 4: Language server

Hover, go to definition and completion inside the inner braces.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Modules Proposal] — Closed.
- [Use Self Proposal] — `self` would work in the inner braces too.
- [Formatter Proposal] — Needs a layout for nested braces, and has to keep them when a name is removed.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `use_with_a_path_in_braces` | Runs |
| `use_with_braces_in_braces` | Runs, with `as` in the inner ones |
| `use_with_empty_inner_braces_error` | Error at the braces |
| `use_nested_missing_module_error` | Error at the part that is missing |

## Questions

### **Q:** Should the formatter join or split such lines?

<!-- [Q-use-merge]: #q-should-the-formatter-join-or-split-such-lines -->

**Status:** Open

- **(a) Leave them as written.**
- **(b) One line for each module.** Changes to them are then easier to read in git.

## Glossary

- **Changes**: the changes proposed in this document.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Use Self Proposal]: ../use-self/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
