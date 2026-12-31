---
status: Draft
category: epic
created: 2026-09-18
from_commit: b56a2a9
---

# Proposal: Projects

This proposal adds a project structure & [conventions], a project manager CLI. Out of scope: dependency management, which is the [Dependencies Proposal], and requiring a main function to make Kirby files runnable/executable, which is the [Top-Level Declarations Proposal].

---

## How to read this document

### Living Document

This proposal is a living document while in Draft status. It's an ongoing process to understand the changes being proposed and what impacts they will have. That research is largely tracked in the form of [Questions].

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it' is defined in the [Glossary] below.

### Existing vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true for the current implementation.
- When the proposal text says Kirby "should" or "will" do something, that after changes presented in this proposal.

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

Kirby has only a small concept of a project (see What Exists Today). A project can have [Modules], but it can not use another project yet.

## What Exists Today

Checked at `a097505`, except the search for the project file, `name` and `krb check`,
which are newer:

- `krb init` writes `kirby.project.toml` in the current folder. It has
  `name`, taken from the folder, or commented out when the folder's name can not be
  one. Two more settings are commented out until set: `bin`, the file `krb run` runs
  when it is given no path, and `examples`, the folder `krb example NAME` runs
  `NAME.krb` from (`examples` by default).
- `krb check` checks the files in `src`, `bin` and `examples` ([Modules]).
- `krb config` prints the file, and `krb config KEY` prints one setting.
- `krb` finds the file from any folder inside a project. Given a file, it looks
  in the file's folder and then each folder above it. Given none, or when none of
  those has one, it looks in the current folder and each folder above it
  ([Q-root]). The language server uses `projectFindRoot` in `src/project.c` the
  same way for each open document.
- The file is named `kirby.project.toml`, not the `kirby.toml` of the
  [Conventions] below, and there is no setting for a source folder.
- The [Formatter Proposal] adds a `[format]` table for the style's settings, such as
  `number_suffix`. It is found as the rest of the file is ([Q-root]).

## Conventions

- Root project folder [kirby.toml]
- `name`: the first part of every module's name in the project ([Modules])
- Source folder: `src/**/*.krb`. Each file is a module, and the folders under `src` are part of its name: `src/cart/discount.krb` is `shop::cart::discount`
- `[dependencies]`: other projects ([Dependencies Proposal])
- `libs` is removed. A project file that still has it is an error

## Questions

### **Q:** How is the project root found?

<!-- [Q-root]: #q-how-is-the-project-root-found -->

**Status:** Partly answered

**Finding the root (answered 2026-12-21, built).** `krb` searches for
`kirby.project.toml` as the language server does. A command given a file, such as
`krb run path/to/file.krb`, searches the file's folder and then each folder
above it. A command given no file, such as `krb run`, `krb config` or
`krb example NAME`, searches from the current folder upward, and so does a
command whose file has no project above it. The nearest one is used, and paths
in the project file are relative to the folder it is in. `krb init` still writes
in the current folder.

The rest is open. The [Tooling Data Proposal] plans for the source path
recorded in compiled code to be relative to the project root in the long run
([Q-paths]), so that it reads the same on every machine. That needs answers this
proposal does not give yet:

- **A file outside a project.** `krb run file.krb` with no project around has no
  root. What path is recorded then?
- **What the path looks like.** Does it include the source folder
  (`src/main.krb` or `main.krb`)? Is it written with `/` on every system?
- **Files or names.** Answered in [Q-naming] of the [Modules] proposal: a module
  is a file, and its name comes from its path under `src`.
- **Editors.** The [Language Server Proposal] and `krb` find the root of a file
  the same way. They differ only for a file with no project above it: `krb` then
  looks from the current folder, and the server uses the editor's workspace
  folder.
- **Test files.** The [Testing Proposal] says test files should be project
  files. How the project file names them is open there ([Q-test-files]).

## Glossary

These are both technical and non technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer the proposed changes in this document
- **Project**: A folder containing a root project file, one or more Kirby source files

## Link References

[Testing Proposal]: ../testing/PROPOSAL.md
[Q-test-files]: ../testing/PROPOSAL.md#q-how-does-the-project-file-name-test-files

<!-- Link references are preferred for all types of links -->

[kirby.toml]: ./kirby.toml

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Conventions]: #conventions

<!-- Questions -->

[Q-root]: #q-how-is-the-project-root-found

<!-- Proposals -->

[Modules]: ../modules/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Dependencies Proposal]: ../dependencies/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md

<!-- Other proposals' questions -->

[Q-paths]: ../tooling-support-data/PROPOSAL.md#q-what-form-does-the-recorded-source-path-take
[Q-naming]: ../modules/PROPOSAL.md#q-is-a-module-named-by-its-file-path-or-by-a-namespace
