---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Parent File Names

A file in the folder of a module should be able to use the private names of that module, as a `module` block inside it can.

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

A `module` block can use the private names of the file around it:

```kirby
// src/math.krb
fun square(n: i64): i64 = n * n;

pub module trig {
    pub fun area(side: i64): i64 = super::square(side);
}
```

Moving the block to its own file breaks it, though the module is still `shop::math::trig`:

```kirby
// src/math/trig.krb
use shop::math::square;

pub fun area(side: i64): i64 = square(side);
```

```
[src/math/trig.krb:1:17] Error at 'square': 'square' is private to src/math.krb.
```

`square` has to become `pub`, and is then visible to everyone.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Using the private declarations, fields and methods of `shop::math` in `shop::math::trig`, when both are files.

The following is intentionally left out of scope for this proposal:

- The other direction. `src/math.krb` sees only the `pub` names of `src/math/trig.krb`.
- Two files beside each other.

### How It Works

In Rust, a module in its own file can use the private names of the modules above it (run with rustc 1.100.1).

### Implementation Plan

#### Part 1: Visibility

`isInside()` in `src/modules.c` goes up from a module only while it is a block. It would go up
through files as well. `isAccessibleFrom()`, which every check of visibility goes
through, and the type checker's `moduleIsInside()` both use it.

#### Part 2: Errors

`private to src/math.krb` has to stay true for the files that still can't use the name.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning. Names that were hidden from a file become visible to it.

### Related Proposals

- [Modules Proposal] — Closed. Made a file the limit for private names.
- [Project Visibility Proposal] — Another way to share a name without making it `pub` for everyone.
- [Folder Lib Files Proposal] — `src/math/lib.krb` would be the module whose names the folder sees.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `file_uses_a_private_name_of_its_parent` | Runs, for a function, a field and a method |
| `file_uses_a_private_name_two_levels_up` | Runs |
| `parent_uses_a_private_name_of_a_file_error` | Says which file it is private to |
| `file_uses_a_private_name_of_a_file_beside_it_error` | Says which file it is private to |

## Questions

### **Q:** Does `super::square` work at the top of a file?

<!-- [Q-file-super]: #q-does-supersquare-work-at-the-top-of-a-file -->

**Status:** Open

It is the error `'super' can only be used in a 'module' block.` today, so that a path never
leaves the file.

- **(a) Yes,** as in Rust. Moving a block to its own file then changes nothing inside it.
- **(b) No.** The file writes `use shop::math::square;`.

### **Q:** Does every file see the private names of `src/lib.krb`?

<!-- [Q-root-names]: #q-does-every-file-see-the-private-names-of-srclibkrb -->

**Status:** Open

`shop` is above every module of the project.

- **(a) Yes,** as in Rust. A private name in `lib.krb` is then visible in the whole project.
- **(b) No.** Only folders below `src` count.

## Glossary

- **Changes**: the changes proposed in this document.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Project Visibility Proposal]: ../project-visibility/PROPOSAL.md
[Folder Lib Files Proposal]: ../folder-lib-files/PROPOSAL.md
