---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Paths Without Use

A name should be usable by its full path, with no `use` line.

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

A path in code has to start with a name from a `use` line:

```kirby
// src/math.krb, the module shop::math
pub fun add(a: i64, b: i64): i64 = a + b;
```

```kirby
// bin/main.krb
fun main(): unit { @println(shop::math::add(1, 2)); }
```

```
[bin/main.krb:1:29] Error at 'shop::math::add': Add 'use shop::math;' at the top of the file to use 'add'.
```

`use shop;` alone is enough to make `shop::math::add(1, 2)` work, but that line says
nothing that the path does not. It is the same for `std::date::Date`.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Paths that start with the project's name or `std`, wherever a path can be written: values, types, patterns, literals and `impl` headers.

The following is intentionally left out of scope for this proposal:

- Calling a trait's method without a `use` line for the trait. `value.label()` has no path in it. `shop::labels::Label.label(value)` works.

### How It Works

```kirby
// bin/main.krb
fun main(): unit {
    @println(shop::math::add(1, 2));
    @println(std::date::Date.new(0));
}
```

This changes an answer of the [Modules Proposal], whose Part 3 asks for a `use` line so that
all the files that a file needs are listed at its top.

### Implementation Plan

#### Part 1: Looking up names

`moduleWritten()` in `src/modules.c` finds the first part of a path among the blocks and `use` lines of the module. When it finds nothing, look for a project with that name, as `rootOfUse()` does.

#### Part 2: Loading

`krb` loads `src` only when `sourceUsesProject()` in `src/project_files.c` finds a `use` line
with the project's name. A path in code has to count too. The project's name is known by then,
so the check can look for that name with a `::` after it.

#### Part 3: Errors

The error that says to add a `use` line goes away for these paths.

#### Part 4: Language server

The code actions that write a type can use its full path. Today they offer nothing when the
file has no way to write the type.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning. Programs that were an error compile.

### Related Proposals

- [Modules Proposal] — Closed. This changes its Part 3.
- [Rename Files and Prefixes Proposal] — Renaming a file also changes the full paths in code.
- [Completion Extras Proposal] — Offers names that the file has no `use` line for.
- [Dependencies Proposal] — The name of a dependency would start a path too.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `full_path_to_a_function` | Runs with no `use` line |
| `full_path_to_a_struct_enum_and_pattern` | Runs |
| `full_path_to_std` | `std::date::Date.new(0)` runs |
| `full_path_to_a_private_name_error` | Says which file it is private to |
| `full_path_loads_src` | A mistake in another file of `src` is reported |

## Questions

### **Q:** What wins when a nearer name is the same as the project's?

<!-- [Q-first-name]: #q-what-wins-when-a-nearer-name-is-the-same-as-the-projects -->

**Status:** Open

In the project `shop`, a file can have `use shop::shop;` for `src/shop.krb`. `shop::total()` is
then a name in that module.

- **(a) The nearer one,** as in Rust (run). Nothing changes for programs of today. Rust writes
  `::std` for the other one.
- **(b) An error** that asks to rename it with `as`.

### **Q:** Should the linter have a rule against full paths?

<!-- [Q-linter-paths]: #q-should-the-linter-have-a-rule-against-full-paths -->

**Status:** Open

- **(a) No.** Both ways are fine.
- **(b) Yes, off by default,** for projects that want everything listed at the top.

## Glossary

- **Changes**: the changes proposed in this document.
- **Full path**: a path that starts at a project or `std`, such as `shop::math::add`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Rename Files and Prefixes Proposal]: ../rename-files-and-prefixes/PROPOSAL.md
[Completion Extras Proposal]: ../completion-extras/PROPOSAL.md
[Dependencies Proposal]: ../dependencies/PROPOSAL.md
