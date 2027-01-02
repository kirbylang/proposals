---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Project Visibility

A declaration should be able to be public inside its project and hidden from other projects.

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

A name is private to its file, or public to everyone. A helper that two files of a project
share has to be `pub`:

```kirby
// src/rounding.krb
pub fun round_cents(cents: i64): i64 = cents / 10 * 10;
```

Once another project can use this one, `round_cents` is part of what it offers. Taking `pub`
away later breaks the projects that use it.

Until the [Dependencies Proposal] is built, there is no difference.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A way to mark a declaration, field or method as public inside its project only.

The following is intentionally left out of scope for this proposal:

- Hiding a name from some files of the project.

### How It Works

Rust writes it as `pub(crate)`. Kirby's word is open ([Q-project-pub-syntax]). With
`pub(project)`:

```kirby
pub(project) fun round_cents(cents: i64): i64 = cents / 10 * 10;
```

A `pub` declaration can't have such a type in its signature, as other projects could not name
it. That is the rule for private types today.

### Implementation Plan

#### Part 1: Parser

Read it wherever `pub` can be written.

#### Part 2: Visibility

`Visibility` in `src/decl.h` is public, or restricted to a module. It gets a third kind, for a
project. `Decl.isPublic` is a `bool`, and becomes a `Visibility`. `isAccessibleFrom()` and
`isGreaterThan()` in `src/modules.c` compare the projects of the two modules. The same flag on
fields and methods is in `src/types.h`.

#### Part 3: Errors

`'round_cents' is private to the project 'shop'.`

#### Part 4: Language server

Completion leaves the name out in another project.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Modules Proposal] — Closed. Left this question open.
- [Dependencies Proposal] — Gives it a purpose. Best built before projects are shared, as narrowing a name later breaks its users.
- [Re-Exports Proposal] — Closed. A `pub use` can only name what is `pub`, so it can't name this. Whether `pub(project) use` is allowed has to be decided.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `project_name_used_from_another_file` | Runs |
| `project_field_and_method` | Run |
| `project_type_in_a_public_signature_error` | Error at the type |
| `project_name_used_from_another_project_error` | Says which project. Needs the [Dependencies Proposal] |

## Questions

### **Q:** How is it written?

<!-- [Q-project-pub-syntax]: #q-how-is-it-written -->

**Status:** Open

- **(a) `pub(project)`,** after Rust's `pub(crate)`.
- **(b) A word of its own,** such as `internal` in C#, Kotlin and Swift. It is a new reserved word.

### **Q:** Can it name a module, as in `pub(shop::math)`?

<!-- [Q-pub-in-module]: #q-can-it-name-a-module-as-in-pubshopmath -->

**Status:** Open

Rust has `pub(in path)`.

- **(a) No.** Private, project and public are enough.
- **(b) Yes.**

## Glossary

- **Changes**: the changes proposed in this document.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Dependencies Proposal]: ../dependencies/PROPOSAL.md
[Re-Exports Proposal]: ../re-exports/PROPOSAL.md

<!-- Questions -->

[Q-project-pub-syntax]: #q-how-is-it-written
