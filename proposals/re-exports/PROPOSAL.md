---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Re-Exports

`pub use` should bring a name into a module and make it a `pub` name of that module too.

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

A name can only be reached through the file that declares it:

```kirby
// src/money.krb, the module shop::money
pub struct Money { pub cents: i64; }
```

```kirby
// src/lib.krb, the module shop
pub use shop::money::Money;
```

```
[src/lib.krb:1:1] Error at 'pub': 'pub' is only valid on top-level declarations, struct fields and 'impl' methods.
```

So every user of `Money` writes `shop::money::Money`. Moving `Money` to another file
changes the `use` line of each of them, and a project can't offer a short list of the
names that it wants others to use.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `pub use shop::money::Money;`, after which `shop::Money` and `shop::money::Money` are the same struct.
- `as` and `{ }` in such a line, as in any `use` line.

The following is intentionally left out of scope for this proposal:

- `*`. See the [Prelude Wildcard Proposal].
- `pub` that stops at the project. See the [Project Visibility Proposal].

### How It Works

```kirby
// bin/main.krb
use shop::Money;

fun main(): unit { @println(Money { cents: 5 }.cents); }
```

- The name is a second way to reach one declaration. It is not a copy, so a value made
  through one name has the same type as one made through the other.
- A name that is private can't be made public this way. Rust has the same rule (error
  E0364, run with rustc 1.100.1).
- Without `pub`, a `use` line stays private to its module, as today.

### Implementation Plan

#### Part 1: Parser

Accept `pub` in front of `use`. `canBePublic()` in `src/parser.c` lists what it can be in front of.

#### Part 2: Looking up names

`declIn()` in `src/modules.c` finds only what a module declares. A path and a `use`
line also have to find the module's `pub use` names.

One pass over the `use` lines is enough today, because no line depends on another. With
`pub use`, a line can name something that another file's line brings in, in any order. The
pass has to repeat until nothing changes, as Rust's does. What is left then has no
declaration, such as two files that only name each other, and is an error (Rust: E0432,
run).

#### Part 3: Language server

Find references and rename go through such a line, and completion offers the names.

#### Part 4: Docs

`book/src/modules.md`, `docs/hovers/use.md` and `docs/CHANGELOG.md`.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Modules Proposal] — Closed. Left `pub use` open.
- [Prelude Wildcard Proposal] — A prelude is most useful when it can gather names from other files.
- [Linter Proposal] — A `pub use` is never unused.
- [Dependencies Proposal] — Lets a project move its files without breaking the projects that use it.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `pub_use_a_struct` | Both names are one type |
| `pub_use_with_as` | Runs |
| `pub_use_through_two_files` | Runs, whichever file comes first |
| `pub_use_a_private_name_error` | Error at the name |
| `pub_use_in_a_circle_error` | Names the `use` lines |
| `pub_use_a_trait` | A `use` of the new name lets its methods be called |

## Questions

### **Q:** Which path do errors show for a name with two?

<!-- [Q-shown-path]: #q-which-path-do-errors-show-for-a-name-with-two -->

**Status:** Open

- **(a) The one where it is declared,** `shop::money::Money`. It is the same everywhere, but
  the file may be one that the reader is not meant to know about.
- **(b) The one this file uses.** Errors already print most names as the file writes them.

### **Q:** Can a module be re-exported?

<!-- [Q-pub-use-module]: #q-can-a-module-be-re-exported -->

**Status:** Open

`pub use shop::internal::math;` would make `shop::math` a module.

- **(a) Yes,** as in Rust.
- **(b) Only declarations.** Each module then has one path.

## Glossary

- **Changes**: the changes proposed in this document.
- **Re-export**: a name that a module offers and another module declares.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Prelude Wildcard Proposal]: ../prelude-wildcard/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Dependencies Proposal]: ../dependencies/PROPOSAL.md
[Project Visibility Proposal]: ../project-visibility/PROPOSAL.md
