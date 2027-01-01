---
status: Draft
category: tooling
created: 2026-12-24
from_commit: 78df3f01
---

# Proposal: Completion Extras

The [Completion Proposal] suggests what is already loaded, where it can be
used. This proposal adds more: names from files the project does not load yet,
a better order, and longer templates that depend on the types.

It has three parts:

1. [Order the list][Part 1].
2. [Templates from types][Part 2].
3. [Names that are not loaded][Part 3].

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

Checked on `78df3f01`.

Suggestions have no order of their own. The server lists every name that fits,
and the editor sorts them.

The VS Code extension has fixed snippets, such as `for`, `while`, `if` and
`match` (`vsc/snippets.json`). They do not know the types in the file, so the
`match` snippet cannot list an enum's variants.

A function in a file that has no `use` line cannot be used, and nothing suggests
adding the file.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- The order of suggestions.
- Templates that are filled from the types: match arms and trait methods.
- Suggesting names from project files that are not loaded.

The following is not covered here, and is not proposed yet:

- **Suggesting from outside the project.** Waits for the [Dependencies Proposal].
- **Learning an order from what the writer picks.**

### Implementation Plan

#### Part 1: Order the list

<!-- [Part 1]: #part-1-order-the-list -->

**Solves:** the wanted name being far down.

Suggestions whose type fits the place come first, then the nearest
declarations: locals, parameters, the file, the project, the stdlib.

#### Part 2: Templates from types

<!-- [Part 2]: #part-2-templates-from-types -->

**Solves:** typing what the types already say.

Inside `match (shape) { }`, one suggestion writes an arm for each variant. Inside
`impl Describe for Recipe { }`, one writes each method the trait requires, with
its signature.

#### Part 3: Names that are not loaded

<!-- [Part 3]: #part-3-names-that-are-not-loaded -->

**Solves:** not knowing a file has what you need.

The [Modules Proposal] is built, so this no longer waits ([Q-unloaded]). All of a
project's `src` is loaded for a file that has a `use` line for the project, and for a
file in `src`. For any other file the server would have to load `src` first.

`pub` names of the project's modules that the file does not use are offered after
all others. Picking one writes the name and adds the `use` line.

The same goes for the methods of a trait that the file has no `use` line for. They are
not suggested today, as calling one is an error.

## Impacts

### Existing Syntax Or Behavior

- **No language change.**

### Related Proposals

- [Completion Proposal] — Closed. This adds to what it suggests.
- [Refactorings Proposal] — Closed. Filling in missing match arms writes the same
  text as Part 2. The type tables hold the missing cases of each `match`, which
  Part 2 can read.
- [Projects Proposal] and [Modules Proposal] — either may change how a file is
  loaded. The Modules Proposal has: Part 3 builds on its `use` lines.

### Testing Plan

#### E2E Tests

##### NEW: tests/lsp/match_arms_are_suggested_from_the_enum.jsonl

A completion request inside an empty `match` on an enum with two variants.

###### Expected Outcome

One suggestion that writes both arms.

Also: a value of the wanted type is listed before others.

## Questions

### **Q:** Should a suggestion be allowed to edit `kirby.project.toml`?

<!-- [Q-unloaded]: #q-should-a-suggestion-be-allowed-to-edit-kirbyprojecttoml -->

**Status:** Answered

#### Answer

2026-12-24: not for now. Part 3 waits until the [Modules Proposal] decides how
files are loaded.

2026-12-30: the question is gone. A file is loaded because of a `use` line, so a
suggestion edits only the open file.

Not chosen: editing `libs` when a suggestion is picked, which can still fail to
check because the order of `libs` matters; and naming the file to add.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Snippet**: Text an editor inserts, with places to fill in.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Part 1]: #part-1-order-the-list
[Part 2]: #part-2-templates-from-types
[Part 3]: #part-3-names-that-are-not-loaded
[Q-unloaded]: #q-should-a-suggestion-be-allowed-to-edit-kirbyprojecttoml

<!-- Related proposals -->

[Completion Proposal]: ../completion/PROPOSAL.md
[Refactorings Proposal]: ../refactorings/PROPOSAL.md
[Projects Proposal]: ../projects/PROPOSAL.md
[Modules Proposal]: ../modules/PROPOSAL.md
[Dependencies Proposal]: ../dependencies/PROPOSAL.md
