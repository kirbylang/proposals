---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Use In Blocks

A `use` line should be allowed inside a function or any other block, and only count there.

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

A `use` line can only be at the top of a file or a `module` block:

```kirby
fun main(): unit {
    use shop::math::add;
    @println(add(1, 2));
}
```

```
[bin/main.krb:2:5] Error at 'use': A 'use' line goes at the top of a file, not in a block.
```

A name that one function needs is then visible in the whole file, and can clash with the
rest of it.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A `use` line in the body of a function, method or lambda, and in any `{ }` block of code.
- Every form that a `use` line has at the top of a file.

The following is intentionally left out of scope for this proposal:

- `pub use` in a block. Nothing outside the block could reach the name.
- `module` blocks and declarations such as `struct` in a block. They stay at the top level.

### How It Works

- The name can be used in that block and the blocks inside it, and nowhere else.
- It hides the same name from the file around it, as a local variable does.
- A `use` of a trait lets the methods of the trait be called in that block only.

All three are what Rust does (run with rustc 1.100.1).

### Implementation Plan

#### Part 1: Parser

`useDeclaration()` in `src/parser.c` reports a `use` when `blockDepth` is above 0. Keep the line in the block instead.

#### Part 2: Looking up names

`src/modules.c` keeps one list of imports for each module, and the locals in lists that
shrink when a block ends. An import in a block has to be found before the module's own
names, and removed at the end of the block.

#### Part 3: Methods of traits

`moduleHasTrait()` in `src/modules.c` answers for a whole module. The type checker also
has to know which blocks it is in.

#### Part 4: Loading

Nothing changes. `sourceUsesProject()` in `src/project_files.c` looks for `use` anywhere in
the file already.

#### Part 5: Language server

Completion offers the name inside the block only.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Modules Proposal] — Closed. Put `use` lines at the top of a file, so that what a file needs is listed there.
- [Linter Proposal] — The `unused-use` rule has to look at one block for such a line.
- [Formatter Proposal] — Needs a layout for a `use` in a block.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `use_in_a_function` | Runs |
| `use_in_a_block_ends_with_it_error` | The name is unknown after the block |
| `use_in_a_block_hides_a_name_of_the_file` | The inner one is used in the block |
| `use_a_trait_in_a_function` | Its methods work there, and are an error in another function |
| `use_in_a_lambda` | Runs |

## Questions

### **Q:** Can the line come after the code that uses the name?

<!-- [Q-use-order]: #q-can-the-line-come-after-the-code-that-uses-the-name -->

**Status:** Open

- **(a) Yes.** It counts for the whole block, as in Rust (run).
- **(b) No.** It counts from its own line on, as a `let` does.
- **(c) It has to come first in the block,** as at the top of a file.

### **Q:** What if the block also has a variable with that name?

<!-- [Q-use-and-local]: #q-what-if-the-block-also-has-a-variable-with-that-name -->

**Status:** Open

```kirby
use shop::math::add;
let add = 1;
```

- **(a) The variable hides the `use` from there on.**
- **(b) An error,** as for a `use` and a declaration of one name in a file.

## Glossary

- **Changes**: the changes proposed in this document.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
