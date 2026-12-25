---
status: Draft
category: tooling
created: 2026-12-23
from_commit: e812a39b
---

# Proposal: Code Navigation

An editor can show the outline of a file, list every place a name is used, and
rename a name everywhere. Kirby's language server does none of these yet. The
type checker already records each declaration and each use of a name, for hover
and go to definition, and these three features read the same records.

It has three parts:

1. [Document symbols][Part 1]: the outline of a file.
2. [Find references][Part 2]: every use of a name.
3. [Rename][Part 3]: change a name everywhere.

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

`krb lsp` answers `textDocument/hover` and `textDocument/definition` and no other
request about names. The checker records what these three features need
([Type Info Proposal]):

- a list of declarations, each with its kind, name, type, place and parent,
- a list of uses, each with its place and the declaration it refers to.

The records are not complete enough for every answer.

**A trait method and the methods that implement it are not linked.**

```kirby
trait Priced { fun price(self): i64; }
struct Tea { grams: i64; }
impl Priced for Tea { fun price(self): i64 = self.grams; }

fun main(): unit {
  let tea = Tea { grams: 1 };
  let cup = tea.price();
  let other = Priced.price(tea);
}
```

`tea.price()` is recorded as a use of the method in the `impl`. `Priced.price(tea)`
is recorded as a use of the method in the `trait`. Nothing says the two methods
belong together.

**A library does not know who uses it.** A request checks one file, with the
project's libraries listed before it. Checking a library file does not check the
program that uses it.

**One name can be two names.** In `P { x }`, both in a value and in a pattern,
the `x` refers to a variable and to a field. It has two uses at one place.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `textDocument/documentSymbol`, `textDocument/references`,
  `textDocument/prepareRename` and `textDocument/rename` in `krb lsp`.
- References and renames across the files of one project.
- Hover shows nothing on a blank spot ([Q-blank-hover]).

The following is not covered here. Each has its own proposal:

- **Completion and parameter hints:** the [Completion Proposal].
- **Searching the whole project by name:** the
  [Project Symbol Search Proposal].
- **Renaming files and library prefixes:** the
  [Rename Files and Prefixes Proposal].
- **Refactorings,** such as moving code into a function: the
  [Refactorings Proposal].

### Implementation Plan

#### Part 1: Document symbols

<!-- [Part 1]: #part-1-document-symbols -->

**Solves:** no outline, and no jumping to a function by name.

The server lists the declarations of the open file: functions, structs with
their fields, enums with their variants, traits with their methods, type
aliases, top level `let` and `var`, and the methods of each `impl`
([Q-outline-impl]). Parameters and local variables are left out. The checker starts recording
each `impl`, which the records have no entry for today. Each entry has
the whole declaration as its range and the name as its selection range, which
the records already hold.

Hover on a blank spot inside a block should show nothing. Today it shows the
block's type ([Q-blank-hover]).

#### Part 2: Find references

<!-- [Part 2]: #part-2-find-references -->

**Solves:** finding every place a name is used.

The server finds the declaration under the cursor, then returns every use of
it. The declaration itself is included when the request asks for it.

For a name declared in a library, the server also checks the files that load the
library: the project's `bin` file and the files of its examples folder
([Q-library-users]).

A trait method call and an `impl` method call are listed together
([Q-trait-links]). For this the checker records which trait method each `impl`
method implements.

#### Part 3: Rename

<!-- [Part 3]: #part-3-rename -->

**Solves:** changing a name by hand in many places.

Rename changes the declaration and every reference from [Part 2].

- A name from the stdlib, a builtin type, a native and `self` can't be renamed.
  `prepareRename` answers no for them.
- A name written with a library prefix, such as `pricing::Price`, keeps the
  prefix. Only the last part changes.
- Shorthand is written out. Renaming the field `x` to `left` turns `P { x }`
  into `P { left: x }`. Renaming the variable turns it into `P { x: left }`.
- A rename that would change what a name means is refused ([Q-collision]).
- Files with errors may hide uses, so rename is refused when any file it checks
  has an error, and the answer names the file ([Q-rename-errors]).

## Impacts

### Existing Syntax Or Behavior

- **No language change.**
- **The type tables** gain an entry for each `impl`, and the link between a trait
  method and the methods that implement it. `krb types` output may change with
  them.
- **Hover** no longer answers on a blank spot inside a block.

### Related Proposals

- [Type Info Proposal] — Closed. Its tables are what all three parts read.
- [Language Server Proposal] — Closed. It built the server, and left these
  features out.
- [Error Recovery Proposal] — not needed to build this. Without it, all three
  features answer nothing while a file does not parse.
- [Completion Proposal] — the other half of editor support.
- [Project Symbol Search Proposal], [Rename Files and Prefixes Proposal] and
  [Refactorings Proposal] — build on this one.

### Testing Plan

#### E2E Tests

Snapshot tests in `tests/lsp/`, one idea each.

##### NEW: tests/lsp/references_on_a_parameter.jsonl

A `didOpen` of `fun add(left: i64, right: i64): i64 = left + right;`, then
`textDocument/references` on `left` with the declaration included.

###### Expected Outcome

Two places: the parameter and the use in the sum.

##### NEW: tests/lsp/rename_a_field_written_as_shorthand.jsonl

A `didOpen` with `struct P { x: i64; }`, `let x = 1;` and `P { x }`, then a
rename of the field to `left`.

###### Expected Outcome

The field becomes `left` and the value becomes `P { left: x }`.

##### NEW: tests/lsp/hover_on_a_blank_line_shows_nothing.jsonl

A `didOpen` of a function with an empty line in its body, then
`textDocument/hover` on that line.

###### Expected Outcome

The result is `null`.

Also: an outline of a file with each kind of declaration; rename of a local
variable that another function also declares; rename refused on a stdlib name;
rename refused while a file has an error; rename refused when the new name is
already used; references on a trait method list the calls made through an
`impl`;
rename of a library function used by the program, in
`tests/fixtures/types_project`.

#### Unit Tests

Two checks on the tables that rename depends on, over the walk in
`unit/type_info.c`:

- every use points at a declaration with the same name,
- every parent's span holds the entry under it, which the outline depends on.

## Questions

### **Q:** Where do the methods of an `impl` go in the outline?

<!-- [Q-outline-impl]: #q-where-do-the-methods-of-an-impl-go-in-the-outline -->

**Status:** Answered

An `impl` is written apart from its struct, and an outline entry's range has to
hold its children.

- **(a) An entry for each `impl`**, such as `impl Priced for Tea`, with its
  methods under it. Matches the file. The records have no entry for an `impl`,
  so one has to be added.
- **(b) Methods at the top, named `Tea.price`.** No new records. A long file
  gives a flat list.

#### Answer

(a) (2026-12-24). rust-analyzer does the same ([source][ra-outline]).

### **Q:** Are calls through the trait and through the `impl` listed together?

<!-- [Q-trait-links]: #q-are-calls-through-the-trait-and-through-the-impl-listed-together -->

**Status:** Answered

- **(a) Yes.** The checker records which trait method each `impl` method
  implements. References on either one list both, and rename changes the trait,
  every `impl` and every call, which is the only rename that still compiles.
- **(b) No.** No change to the records. Renaming a trait method would break the
  program, so it has to be refused.

#### Answer

(a) (2026-12-24). rust-analyzer's find references also lists both
([source][ra-search]).

### **Q:** How are a library's users found?

<!-- [Q-library-users]: #q-how-are-a-librarys-users-found -->

**Status:** Answered

- **(a) Check every file that loads the library** on each request: `bin` and the
  examples. Complete for a project. One check per file, about 0.55 ms for a
  small file ([Language Server Proposal], Appendix B).
- **(b) Only the open documents.** Faster, and rename silently misses files.

#### Answer

(a) (2026-12-24).

### **Q:** Is rename allowed while a file has errors?

<!-- [Q-rename-errors]: #q-is-rename-allowed-while-a-file-has-errors -->

**Status:** Answered

A file with errors can have uses that were not recorded.

- **(a) Refuse,** and say which file has the error.
- **(b) Rename what was found.** Works mid edit, and can leave old names behind.

#### Answer

(a) (2026-12-24).

### **Q:** What happens when the new name is already taken?

<!-- [Q-collision]: #q-what-happens-when-the-new-name-is-already-taken -->

**Status:** Answered

- **(a) Check again after the rename.** Apply the change in memory, check, and
  refuse if there is a new error or a use now points at another declaration.
  One more check per rename.
- **(b) Do not check.** The editor's errors show the problem afterwards. A use
  that silently points elsewhere is not shown.

#### Answer

(a) (2026-12-24). gopls also refuses a rename that would hide another name
([gopls docs][gopls-rename]).

### **Q:** What does hover show between statements?

<!-- [Q-blank-hover]: #q-what-does-hover-show-between-statements -->

**Status:** Answered

Hover on a blank spot inside a block shows the block's type. This was left open
by the [Type Info Proposal].

- **(a) Nothing.**
- **(b) The block's type,** as today.

#### Answer

(a) (2026-12-24).

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Declaration**: The place where a name is introduced.
- **Use**: A place where a name refers to a declaration.
- **Outline**: The list of what a file declares, which an editor shows beside it.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Part 1]: #part-1-document-symbols
[Part 2]: #part-2-find-references
[Part 3]: #part-3-rename
[Q-outline-impl]: #q-where-do-the-methods-of-an-impl-go-in-the-outline
[Q-trait-links]: #q-are-calls-through-the-trait-and-through-the-impl-listed-together
[Q-library-users]: #q-how-are-a-librarys-users-found
[Q-rename-errors]: #q-is-rename-allowed-while-a-file-has-errors
[Q-collision]: #q-what-happens-when-the-new-name-is-already-taken
[Q-blank-hover]: #q-what-does-hover-show-between-statements

<!-- Outside links -->

[ra-outline]: https://rust-lang.github.io/rust-analyzer/src/ide/file_structure.rs.html
[ra-search]: https://rust-lang.github.io/rust-analyzer/src/ide_db/search.rs.html
[gopls-rename]: https://go.googlesource.com/tools/+/HEAD/gopls/doc/features/transformation.md

<!-- Related proposals -->

[Type Info Proposal]: ../type-info/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Error Recovery Proposal]: ../error-recovery/PROPOSAL.md
[Completion Proposal]: ../completion/PROPOSAL.md
[Project Symbol Search Proposal]: ../project-symbol-search/PROPOSAL.md
[Rename Files and Prefixes Proposal]: ../rename-files-and-prefixes/PROPOSAL.md
[Refactorings Proposal]: ../refactorings/PROPOSAL.md
