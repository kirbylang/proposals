---
status: Draft
category: tooling
created: 2026-12-24
from_commit: e812a39b
---

# Proposal: Rename Files and Library Prefixes

A project's `kirby.project.toml` names its files and the prefixes of its
libraries. Renaming either should update everything that refers to it. Kirby's
language server does neither yet.

It has two parts:

1. [Rename a library prefix][Part 1]. Dropped: the [Modules Proposal] is built, and
   there are no prefixes any more.
2. [Rename a file][Part 2].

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

A library can be given a prefix:

```toml
libs = [["pricing", "src/pricing.krb"]]
```

Its names are then written `pricing::total`. Changing the prefix means editing
`kirby.project.toml` and every such use by hand.

Renaming `src/pricing.krb` in the editor leaves the path in `libs` pointing at a
file that is gone. The same holds for `bin` and `examples`.

`libs` and prefixes are gone since the [Modules Proposal] was built. What is left is
the same problem in another place: renaming `src/pricing.krb` changes the name of its
module, and every `use shop::pricing;` is then an error until it is edited by hand.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Updating the `use` lines, and the paths that start with their names, when a file or
  folder in `src` is renamed.
- Updating `kirby.project.toml` when a file or folder it names is renamed.

The following is not covered here, and is not proposed yet:

- **Moving a declaration** from one file to another.

### Implementation Plan

#### Part 1: Rename a library prefix

<!-- [Part 1]: #part-1-rename-a-library-prefix -->

**Solves:** changing a prefix by hand.

**Dropped.** The [Modules Proposal] removed `libs` and its prefixes. A module is named
by its file, so renaming the file ([Part 2]) is how the name is changed. What follows
is the plan as it was.

Rename on the `pricing` of `pricing::total` should change every use of the prefix
in the files the project names, and the entry in `libs`. The rules of the
[Code Navigation Proposal] apply: refused while a file has an error, and refused
when the result would not check or would change what a name means.

#### Part 2: Rename a file

<!-- [Part 2]: #part-2-rename-a-file -->

**Solves:** a project that stops loading after a file is renamed.

When the editor renames a file or folder (`workspace/willRenameFiles`), the
server should answer with the edits that keep the project working:

- For a file under `src`, whose name is part of its module's name: the `use` lines that
  name it, and a path such as `cart::total` when the last part changes.
- For a path that `kirby.project.toml` names (`bin` and `examples`): that path.

The toml file must be changed without losing its comments or layout: only
the text of the changed value is replaced.

## Impacts

### Existing Syntax Or Behavior

- **No language change.**

### Related Proposals

- [Code Navigation Proposal] — Closed. This depends on it, for rename.
- [Projects Proposal] — may change what `kirby.project.toml` holds.
- [Rename Aliases Proposal] — renames the names that `use` lines give with `as`.
- [Modules Proposal] — its first stage is built. It removed prefixes, and added the
  `use` lines that a file rename has to change.

### Testing Plan

#### E2E Tests

##### NEW: tests/lsp/renaming_a_module_updates_the_use_lines.jsonl

A `workspace/willRenameFiles` request for `src/pricing.krb`, which a program and a file
in `src` use.

###### Expected Outcome

Edits to both `use` lines, and to each `pricing::` in those files.

##### NEW: tests/lsp/renaming_the_bin_file_updates_the_project_file.jsonl

The same request for the file that `bin` names.

###### Expected Outcome

One edit, to the path in `bin`. Comments in the project file are untouched.

## Questions

### **Q:** Is prefix rename built before modules?

<!-- [Q-prefix-when]: #q-is-prefix-rename-built-before-modules -->

**Status:** Answered

#### Answer

2026-12-24: no. How prefixes are defined is a stopgap until modules, so work on
renaming them could be thrown away. Updating `kirby.project.toml` when a file is
renamed ([Part 2]) does not depend on that and stays.

### **Q:** Where can a prefix rename be started?

<!-- [Q-prefix-from]: #q-where-can-a-prefix-rename-be-started -->

**Status:** Dropped with [Part 1].

- **(a) Only from a use in a `.krb` file.** The server already reads those.
- **(b) Also from `kirby.project.toml`.** The extension would have to send toml
  files to the server.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Prefix**: The name written before `::` to reach a library's names.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Part 1]: #part-1-rename-a-library-prefix
[Part 2]: #part-2-rename-a-file
[Q-prefix-from]: #q-where-can-a-prefix-rename-be-started
[Q-prefix-when]: #q-is-prefix-rename-built-before-modules

<!-- Related proposals -->

[Code Navigation Proposal]: ../code-navigation/PROPOSAL.md
[Projects Proposal]: ../projects/PROPOSAL.md
[Modules Proposal]: ../modules/PROPOSAL.md
[Rename Aliases Proposal]: ../rename-aliases/PROPOSAL.md
