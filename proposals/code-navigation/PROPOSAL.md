---
status: Closed
category: tooling
created: 2026-12-23
from_commit: 86e36cff
---

# Proposal: Code Navigation

An editor can show the outline of a file, list every place a name is used, and
rename a name everywhere. Kirby's language server did none of these before
this proposal. The
type checker already records each declaration and each use of a name, for hover
and go to definition, and these three features read the same records.

It has three features, and [Part 4] gives the order to build them in:

1. [Document symbols][Part 1]: the outline of a file.
2. [Find references][Part 2]: every use of a name.
3. [Rename][Part 3]: change a name everywhere.

| Part | Status |
| ---- | ------ |
| 1    | Built |
| 2    | Built |
| 3    | Built |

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

Checked on `1f5473e1`.

`krb lsp` answers `textDocument/hover` and `textDocument/definition` and no other
request about names. The checker records what these three features need
([Type Info Proposal]):

- a list of declarations, each with its kind, name, type, place and parent,
- a list of uses, each with its place and the declaration it refers to.

The records are not complete enough for every answer.

**A trait method and the methods that implement it are not linked.**

```kirby
trait Priced { fun price(self): i64; }
struct Tea { pub let grams: i64; }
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

**Some names are not recorded.** Each of these has no use or no declaration, so
references would miss it and rename would be refused:

- a generic function used as a value, such as `let f: fun (i64) => i64 = same;`,
- a struct or enum name used as a value, such as `@typeof(Point)`,
- the parameters of a trait's method signature,
- a built-in type an `impl` is written for, such as `impl Priced for i64`,
- the `equals` that every enum gets.

In `Source::[i64].next(x)`, the use of the trait also covers the `::[i64]`, which
a rename would then delete.

**Positions are wrong in a library with a prefix.** The checker measures the full
name. In a library with the prefix `pricing`, the use of `Price` in
`Price { cents: 0 }` is as long as `pricing::Price`, so it covers `cents` too.
Hover and go to definition on `cents` answer for `Price` today.

**A member of a value with an unknown type is not recorded, and is not an
error.** A generic native held in a variable has no type, so nothing checked
through it is recorded:

```kirby
struct Ticket { pub let price: i64; }

fun main(): unit {
  let copy = @list_copy;
  let tickets: [Ticket] = [Ticket { price: 25 }];
  @println(copy(tickets)[0].price);
}
```

If `price` is renamed in the struct and the literal only, the program still
compiles, and stops with `Undefined property 'price'.` when it runs.

**The records can be missing altogether.** When a library of the project has an
error, there are no records for the program. An `impl` of an unknown trait
records none of its methods. An outline built from the records would be empty or
short.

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

The server reads the outline from the syntax tree of the open file, not from
the records ([Q-outline-source]), so it works while the file or a library has
errors. It registers the project's prefixes before it parses, so that
`impl Priced for pricing::Price` is read correctly.

It lists the declarations of the file: functions, structs with
their fields, enums with their variants, traits with their methods, type
aliases, top level `let` and `var`, and the methods of each `impl`
([Q-outline-impl]). Parameters and local variables are left out. So is a half
written declaration with no name. Each entry has the whole declaration as its
range and the name as its selection range.

Hover on a blank spot inside a block should show nothing. Today it shows the
block's type ([Q-blank-hover]).

#### Part 2: Find references

<!-- [Part 2]: #part-2-find-references -->

**Solves:** finding every place a name is used.

The server finds the declaration under the cursor, then returns every use of
it. The declaration itself is included when the request asks for it. References
on a struct or enum include `Self` ([Q-self-refs]).

Before this, the checker records the names listed in the [Problem Statement]
that it does not record today, and takes the position of a name from the source
as it is written. It also lists each member used on a value of unknown type,
which has no declaration to point at.

Most natives are declared in the stdlib with `native fun`, and work like any
stdlib name. `@print`, `@println`, `@eprint`, `@eprintln`, `@typeof`, `@is`,
`@is_bool`, `@is_function`, `@is_number` and `@is_string` were not declared when
this was built. The [Completion Proposal] declared them, so they now work the same
way.

For a name declared in a library, the server also checks the files that load the
library: the project's `bin` file and the files of its examples folder
([Q-library-users]). It also checks the last library in `libs`, which loads all
the others, so that a project with no program is still covered. To find the
examples, the server has to be able to list a folder.

For a name from the stdlib, the result is every use in the project's files, and
none of the stdlib's own ([Q-stdlib-refs]).

A trait method call and an `impl` method call are listed together
([Q-trait-links]). For this the checker records which trait method each `impl`
method implements.

#### Part 3: Rename

<!-- [Part 3]: #part-3-rename -->

**Solves:** changing a name by hand in many places.

Rename changes the declaration and every reference from [Part 2].

- A name from the stdlib, a builtin type, a native, `self` and `Self` can't be
  renamed. `prepareRename` answers no for them. So does a method that
  implements a stdlib trait, such as `to_string`.
- A top level `main` can't be renamed, and no top level function can be renamed
  to `main`. The server checks a file as a library, where a missing `main` is
  not an error.
- Renaming a struct or enum leaves `Self` as it is.
- A field or method can't be renamed while a checked file uses its name on a
  value of unknown type, because the server can't tell whether that use is the
  same member. The answer names the place.
- A name written with a library prefix, such as `pricing::Price`, keeps the
  prefix. Only the last part changes.
- Shorthand is written out. Renaming the field `x` to `left` turns `P { x }`
  into `P { left: x }`. Renaming the variable turns it into `P { x: left }`.
  A rename started on the `x` of `P { x }` renames the variable
  ([Q-shorthand-rename]).
- When a rename makes a field and its value or binding the same name, the
  shorthand is written: `P { x: left }` becomes `P { left }`.
- A client that takes `documentChanges` gets the version of each open file with
  its edits, so it can turn down edits to a file that has changed since.
- A rename that would change what a name means is refused ([Q-collision]).
- Files with errors may hide uses, so rename is refused when any file it checks
  has an error, and the answer names the file ([Q-rename-errors]).

#### Part 4: Order of work

<!-- [Part 4]: #part-4-order-of-work -->

Each step is one patch. It builds, passes all tests and makes sense alone, and
its tests are written first. Steps 1 to 5 don't need each other, though 3, 4
and 5 all change `src/typecheck.c`. Step 6 needs 3, 4 and 5. Steps 7, 8 and 9
each need the one before. Each step with a change a user can see adds its own
`docs/CHANGELOG.md` line.

**1. Hover shows nothing on a blank spot.** `InfoExpr` records that an entry is
a block or a function body, and hover answers `null` when that is the smallest
entry. This replaces the tests
`hover_between_statements_shows_the_type_of_the_block` and
`hover_on_a_keyword_in_a_comment_shows_the_block_type`. Hover on a space inside
`1 + 2` still shows the sum's type.

**2. Outline** ([Part 1]). A new `src/lsp_outline.{h,c}`. A client that does not
announce `hierarchicalDocumentSymbolSupport` gets the protocol's flat list.

**3. Name positions.** The syntax tree nodes for a type, a struct literal, a
variable and an assignment keep the span of the name as written, and the
checker uses it in place of `typchkNameSpanAtStart`. The use in
`Source::[i64].next(x)` covers only `Source`.

**4. The remaining records.** The names the [Problem Statement] lists as not
recorded, and a list of the members read or assigned on a value of unknown type.
The test that walks the type tables then also checks that every name has a use.

**5. Trait method links** ([Q-trait-links]). `InfoDef` records which trait
method an `impl` method implements, for a struct or enum, a primitive, and a
list, array or tuple. `krb types` prints it.

**6. References in one file** ([Part 2]). A new `src/lsp_references.{h,c}`. The
cursor just after the last letter counts as on the name. Results are sorted and
have no duplicates.

**7. References across a project** ([Part 2]). Start with a throwaway prototype
on a project with a prefixed library and two programs, to find out whether the
points below are enough and how long a request takes.

- Each check numbers its declarations separately, so a declaration is matched
  between checks by its file and position.
- A library is named by a relative path when it is loaded and by a full path
  when it is open, so paths are made full first.
- Open documents that are not saved are read and listed. `FileSource` gains
  `list`.
- What is needed is copied out while a check is open, because its tables are not
  valid afterwards.
- A file open in the editor is answered with the URI the editor used for it.

**8. Rename** ([Part 3]). `textDocument/prepareRename` and
`textDocument/rename`, with a new `src/lsp_rename.{h,c}`. The new name has to
scan as one identifier. The changed text is checked in memory, in a second set
of documents over the first. A refusal is a `RequestFailed` error whose message
says why. The check functions have to return a file's errors, which
`lspCheckWithInfo` drops today.

**9. Documentation.** `docs/CLI.md`, `book/src/cli.md`, the file list in
`AGENTS.md`, and the `kirby-add-language-feature` skill, so that a new kind of
declaration gets an outline entry and a rename test.

## Impacts

### Existing Syntax Or Behavior

- **No language change.**
- **The type tables** gain the names listed in the [Problem Statement] and the
  link between a trait method and the methods that implement it. `krb types`
  output changes with them.
- **Go to definition** starts working on those names, and it and hover give the
  right answer in a library with a prefix.
- **Hover** no longer answers on a blank spot inside a block.

### Related Proposals

- [Type Info Proposal] — Closed. Its tables are what all three parts read.
- [Language Server Proposal] — Closed. It built the server, and left these
  features out.
- [Error Recovery Proposal] — Closed. With it, the type tables that all three
  features read exist while a file does not parse.
- [Completion Proposal] — Closed. The other half of editor support.
- [Project Symbol Search Proposal] and [Rename Files and Prefixes Proposal] —
  build on this one.
- [Refactorings Proposal] — Closed. It checks a change in memory as rename does.

### Testing Plan

#### E2E Tests

Snapshot tests in `tests/lsp/`, one idea each.

##### NEW: tests/lsp/references_on_a_parameter.jsonl

A `didOpen` of `fun add(left: i64, right: i64): i64 = left + right;`, then
`textDocument/references` on `left` with the declaration included.

###### Expected Outcome

Two places: the parameter and the use in the sum.

##### NEW: tests/lsp/rename_a_field_written_as_shorthand.jsonl

A `didOpen` of:

```kirby
struct P { pub let x: i64; }
fun main(): unit {
  let x = 1;
  let point = P { x };
}
```

then a rename of the field to `left`, started on its declaration.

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
already used; rename of a field refused when it is read on a value of unknown
type; hover on a field in a library with a prefix; references on a trait method
list the calls made through an `impl`; rename of a library function used by the
program, in `tests/fixtures/types_project`.

#### Unit Tests

Checks over the walk in `unit/type_info.c`:

- every name that refers to a declaration has a use,
- every use points at a declaration with the same name. `Self` and a name with a
  prefix, such as `pricing::Price`, are the exceptions.

Over the outline: each entry's range holds its name and its children.

A parent in the type tables does not always hold the entry under it: a method's
parent is its struct, which is written elsewhere.

## Outcome

**Status:** Accepted

All three parts are built (kirbylang [PR #335], [PR #336], [PR #337],
[PR #338], [PR #340], [PR #341], [PR #342]).

[Part 3] gained two behaviors after the first rename patch, to match other
language servers: writing the shorthand when a rename leaves two names the same,
and sending file versions with the edits.

The test that renames a library function uses a project written in the test, not
`tests/fixtures/types_project`.

The unit check that every use points at a declaration with the same name is not
written.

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

### **Q:** Is the outline read from the records or from the syntax tree?

<!-- [Q-outline-source]: #q-is-the-outline-read-from-the-records-or-from-the-syntax-tree -->

**Status:** Answered

- **(a) The records.** One list of declaration kinds. The outline is short or
  empty when a check fails or can't run, and each `impl` needs a new record.
- **(b) The syntax tree.** Works with errors. A new kind of declaration has to be
  added to the outline separately.

#### Answer

(b) (2026-12-28). rust-analyzer also reads its outline from syntax
([source][ra-outline]).

### **Q:** Which name does a rename on the `x` of `P { x }` change?

<!-- [Q-shorthand-rename]: #q-which-name-does-a-rename-on-the-x-of-p--x--change -->

**Status:** Answered

- **(a) The variable.** The field can still be renamed from its declaration or
  from `point.x`.
- **(b) The field.**

#### Answer

(a) (2026-12-28), in values and in patterns. rust-analyzer picks the variable too
([source][ra-rename]).

### **Q:** Do references on a struct or enum include `Self`?

<!-- [Q-self-refs]: #q-do-references-on-a-struct-or-enum-include-self -->

**Status:** Answered

- **(a) Yes.** `Self` refers to it.
- **(b) No.** Only the places where the name is written.

#### Answer

(a) (2026-12-28). rust-analyzer includes it ([source][ra-search]).

### **Q:** What do references on a stdlib name list?

<!-- [Q-stdlib-refs]: #q-what-do-references-on-a-stdlib-name-list -->

**Status:** Answered

- **(a) Every use in the project's files.** On a method of an `impl` of a stdlib
  trait, this lists every such method and every call, for any type.
- **(b) Nothing.**

#### Answer

(a) (2026-12-28).

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Declaration**: The place where a name is introduced.
- **Use**: A place where a name refers to a declaration.
- **Outline**: The list of what a file declares, which an editor shows beside it.
- **Syntax tree**: The parsed form of a file, made before type checking.
- **Records**: The type tables, which the checker fills in.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Problem Statement]: #problem-statement
[Questions]: #questions
[Part 1]: #part-1-document-symbols
[Part 2]: #part-2-find-references
[Part 3]: #part-3-rename
[Part 4]: #part-4-order-of-work
[Q-outline-impl]: #q-where-do-the-methods-of-an-impl-go-in-the-outline
[Q-trait-links]: #q-are-calls-through-the-trait-and-through-the-impl-listed-together
[Q-library-users]: #q-how-are-a-librarys-users-found
[Q-rename-errors]: #q-is-rename-allowed-while-a-file-has-errors
[Q-collision]: #q-what-happens-when-the-new-name-is-already-taken
[Q-blank-hover]: #q-what-does-hover-show-between-statements
[Q-outline-source]: #q-is-the-outline-read-from-the-records-or-from-the-syntax-tree
[Q-shorthand-rename]: #q-which-name-does-a-rename-on-the-x-of-p--x--change
[Q-self-refs]: #q-do-references-on-a-struct-or-enum-include-self
[Q-stdlib-refs]: #q-what-do-references-on-a-stdlib-name-list

<!-- Outside links -->

[PR #335]: https://github.com/kirbylang/kirbylang/pull/335
[PR #336]: https://github.com/kirbylang/kirbylang/pull/336
[PR #337]: https://github.com/kirbylang/kirbylang/pull/337
[PR #338]: https://github.com/kirbylang/kirbylang/pull/338
[PR #340]: https://github.com/kirbylang/kirbylang/pull/340
[PR #341]: https://github.com/kirbylang/kirbylang/pull/341
[PR #342]: https://github.com/kirbylang/kirbylang/pull/342
[ra-outline]: https://rust-lang.github.io/rust-analyzer/src/ide/file_structure.rs.html
[ra-search]: https://rust-lang.github.io/rust-analyzer/src/ide_db/search.rs.html
[ra-rename]: https://rust-lang.github.io/rust-analyzer/src/ide/rename.rs.html
[gopls-rename]: https://go.googlesource.com/tools/+/HEAD/gopls/doc/features/transformation.md

<!-- Related proposals -->

[Type Info Proposal]: ../type-info/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Error Recovery Proposal]: ../error-recovery/PROPOSAL.md
[Completion Proposal]: ../completion/PROPOSAL.md
[Project Symbol Search Proposal]: ../project-symbol-search/PROPOSAL.md
[Rename Files and Prefixes Proposal]: ../rename-files-and-prefixes/PROPOSAL.md
[Refactorings Proposal]: ../refactorings/PROPOSAL.md
