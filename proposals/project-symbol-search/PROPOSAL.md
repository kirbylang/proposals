---
status: Draft
category: tooling
created: 2026-12-24
from_commit: e812a39b
---

# Proposal: Project Symbol Search

An editor can jump to any function or type of a project when you type part of
its name. Kirby's language server does not do this yet.

It has one part: [Workspace symbols][Part 1].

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

Checked on `e812a39b`.

`krb lsp` does not answer `workspace/symbol`, the request behind "Go to Symbol
in Workspace". To reach a function in another file, the writer has to know which
file it is in, or search the text.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `workspace/symbol` in `krb lsp`.

The following is not covered here, and is not proposed yet:

- **Searching text**, which the editor already does.

### Implementation Plan

#### Part 1: Workspace symbols

<!-- [Part 1]: #part-1-workspace-symbols -->

**Solves:** finding a declaration without knowing its file.

The server parses the files the project names, which are its libraries, `bin`
and the examples ([Q-which-files]). It answers with the declarations whose names
contain the typed letters in order, ignoring case ([Q-match]). It lists the same kinds
of declaration as the outline of the [Code Navigation Proposal], each with its
file and place. A method is shown with the name of its type.

It reads them the way the outline does, without type checking them, so a file
with errors still gives the names it has, using what the
[Error Recovery Proposal] built.

## Impacts

### Existing Syntax Or Behavior

- **No language change.**

### Related Proposals

- [Code Navigation Proposal] — Closed. This depends on it, for the outline entries.
- [Error Recovery Proposal] — Closed. It lets broken files be listed.
- [Testing Proposal] — test files should become project files, so that they are
  searched too.

### Testing Plan

#### E2E Tests

##### NEW: tests/lsp/find_a_library_function_by_part_of_its_name.jsonl

In `tests/fixtures/types_project`, a `workspace/symbol` request with part of the
name of a library function, sent with only the `bin` file open.

###### Expected Outcome

The function, with the library file's location.

Also: `ordtot` finds `order_total`; a method is listed with its type; a query that matches nothing gives an
empty list.

## Questions

### **Q:** Which files are searched?

<!-- [Q-which-files]: #q-which-files-are-searched -->

**Status:** Answered

#### Answer

2026-12-24: the files the project names, the same set that rename uses. Test
files will need to become project files at some point, and are then searched
too. The [Testing Proposal] holds that.

The stdlib is not searched. rust-analyzer also searches only your own workspace
by [default][ra-config].

### **Q:** Which names match what is typed?

<!-- [Q-match]: #q-which-names-match-what-is-typed -->

**Status:** Answered

#### Answer

2026-12-24: the letters in order, not necessarily together, so `ordtot` finds
`order_total`. VS Code asks for this [kind of matching][vsc-symbols], ignoring
case, because it sorts and highlights the results itself.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Declaration**: The place a name is introduced, such as `fun total`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Part 1]: #part-1-workspace-symbols
[Q-which-files]: #q-which-files-are-searched
[Q-match]: #q-which-names-match-what-is-typed

<!-- Other tools -->

[ra-config]: https://rust-analyzer.github.io/book/configuration.html
[vsc-symbols]: https://jetbrains.github.io/kotlin-wrappers/kotlin-vscode/vscode/-workspace-symbol-provider/provide-workspace-symbols.html

<!-- Related proposals -->

[Code Navigation Proposal]: ../code-navigation/PROPOSAL.md
[Error Recovery Proposal]: ../error-recovery/PROPOSAL.md
[Testing Proposal]: ../testing/PROPOSAL.md
