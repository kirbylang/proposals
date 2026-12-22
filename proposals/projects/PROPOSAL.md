---
status: Draft
category: epic
created: 2026-09-18
from_commit: b56a2a9
---

# Proposal: Projects

This proposal adds a project structure & [conventions], a project manager CLI. Out of scope: dependency management, and requiring a main function to make Kirby files runnable/executable, which is the [Top-Level Declarations Proposal].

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

Kirby has only the smallest concept of a project (see What Exists Today) and without [Modules], Kirby is limited to executing single files.

## What Exists Today

Checked at `a097505`:

- `krb init` writes `kirby.project.toml` in the current folder. It has two
  settings, both commented out until set: `bin`, the file `krb run` runs when
  it is given no path, and `examples`, the folder `krb example NAME` runs
  `NAME.krb` from (`examples` by default).
- `krb config` prints the file, and `krb config KEY` prints one setting.
- `krb` reads the file from the current folder only. It does not look in the
  folders above it, and `krb run path/to/file.krb` does not read it at all.
  It should look above ([Q-root]). The language server already does:
  `projectFindRoot` in `src/project.c` finds the nearest folder at or above a
  file that holds a `kirby.project.toml`, and the server uses it for every open
  document.
- The file is named `kirby.project.toml`, not the `kirby.toml` of the
  [Conventions] below, and there is no setting for a source folder.
- The [Formatter Proposal] adds a `[format]` table for the style's settings, such as
  `number_suffix`. Its lookup depends on [Q-root].

## Conventions

- Root project folder [kirby.toml]
- Source folder: `src/**/*.krb`

## Questions

### **Q:** How is the project root found?

<!-- [Q-root]: #q-how-is-the-project-root-found -->

**Status:** Partly answered

**Finding the root (answered 2026-12-21, not built).** `krb` should search for
`kirby.project.toml` as the language server does. A command given a file, such as
`krb run -p path/to/file.krb`, searches the file's folder and then each folder
above it. A command given no file, such as `krb run`, `krb config` or
`krb example NAME`, searches from the current folder upward. Paths in the project
file are relative to the folder it is in. This does not change which commands
read the project file. `krb init` still writes in the current folder.

The rest is open. The [Tooling Data Proposal] plans for the source path
recorded in compiled code to be relative to the project root in the long run
([Q-paths]), so that it reads the same on every machine. That needs answers this
proposal does not give yet:

- **A file outside a project.** `krb run file.krb` with no project around has no
  root. What path is recorded then?
- **What the path looks like.** Does it include the source folder
  (`src/main.krb` or `main.krb`)? Is it written with `/` on every system?
- **Files or names.** Whether a module is a file or a name is [Q-naming] in the
  [Modules] proposal, and decides how much the path matters.
- **Editors.** The [Language Server Proposal] finds the root of each open file
  with `projectFindRoot`, which walks up from the file, and checks the file with
  the project's libraries. `krb` does not do that yet, so until the answer above
  is built the two can disagree about which project a file belongs to.

## Glossary

These are both technical and non technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer the proposed changes in this document
- **Project**: A folder containing a root project file, one or more Kirby source files

## Link References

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
[Formatter Proposal]: ../formatter/PROPOSAL.md

<!-- Other proposals' questions -->

[Q-paths]: ../tooling-support-data/PROPOSAL.md#q-what-form-does-the-recorded-source-path-take
[Q-naming]: ../modules/PROPOSAL.md#q-is-a-module-named-by-its-file-path-or-by-a-namespace
