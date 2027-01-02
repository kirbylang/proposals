---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Folder Lib Files

`lib.krb` in a folder should be the module with the name of the folder.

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

`src/lib.krb` is the project's own module, `shop`. In any other folder the name means nothing
special:

```
src/math/lib.krb      shop::math::lib
src/math/trig.krb     shop::math::trig
```

To get a module `shop::math` today, its file goes beside the folder:

```
src/math.krb          shop::math
src/math/trig.krb     shop::math::trig
```

The files of one part of a project are then in two places.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `src/math/lib.krb` as the module `shop::math`.

The following is intentionally left out of scope for this proposal:

- Names that files of a folder share without `pub`. See the [Parent File Names Proposal].

### How It Works

```
src/math/lib.krb      shop::math
src/math/trig.krb     shop::math::trig
```

`src/math.krb` keeps working.

Rust has both forms too, with other names: `math.rs`, or `mod.rs` in the folder. `lib.rs` is
special only at the top of a crate (run with rustc 1.100.1: `math/lib.rs` is error E0583).

### Implementation Plan

#### Part 1: Names of files

`moduleNameOf()` in `src/project_files.c` compares a path with `src/lib.krb`. Leave out a last part that is `lib` in every folder.

#### Part 2: Errors

Two files for one module. The error names both.

#### Part 3: Language server

Go to definition on the module opens its `lib.krb`.

## Impacts

### Existing Syntax Or Behavior

- **Breaking:** `shop::math::lib` is no longer a module.

### Related Proposals

- [Modules Proposal] — Closed. Made `src/lib.krb` the project's own module.
- [Re-Exports Proposal] — Closed. The `lib.krb` of a folder can offer names, and modules, from the files beside it.
- [Rename Files and Prefixes Proposal] — Renaming such a folder renames a module.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `lib_file_in_a_folder` | Runs |
| `lib_file_and_a_file_with_the_name_of_the_folder_error` | Names `src/math.krb` and `src/math/lib.krb` |
| `lib_file_in_a_nested_folder` | `src/math/shapes/lib.krb` is `shop::math::shapes` |

## Questions

### **Q:** What if `src/math.krb` and `src/math/lib.krb` both exist?

<!-- [Q-both-files]: #q-what-if-srcmathkrb-and-srcmathlibkrb-both-exist -->

**Status:** Open

- **(a) An error,** as in Rust (E0761, run).
- **(b) They are one module in two files.** The [Modules Proposal] left that out.

### **Q:** Should only one of the two forms stay?

<!-- [Q-one-form]: #q-should-only-one-of-the-two-forms-stay -->

**Status:** Open

- **(a) Both stay,** as in Rust.
- **(b) Only `lib.krb`.** One way to do it, but a module with a folder has to move its file.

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
[Rename Files and Prefixes Proposal]: ../rename-files-and-prefixes/PROPOSAL.md
[Parent File Names Proposal]: ../parent-file-names/PROPOSAL.md
