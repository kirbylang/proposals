---
status: Draft
category: tooling
created: 2027-01-01
from_commit: caf8ac47
---

# Proposal: Rename Aliases

Renaming a name that a `use` line gives with `as` should change every file that uses it.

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

`sencha` is a name of the module `shop`, for a function that is declared as `green`:

```kirby
// src/menu.krb
pub fun green(): i64 = 300;
```

```kirby
// src/lib.krb
pub use shop::menu::green as sencha;
```

```kirby
// bin/main.krb
use shop::sencha;

fun main(): unit { @println(sencha()); }
```

Renaming `sencha` in the editor is refused in every file:

```
'sencha' is a name that a 'use' line gives with 'as'. Change it there.
```

Changing it there breaks `bin/main.krb`, and every other file that uses the name. Before
`pub use`, such a name was only used in its own file, so the advice was good enough.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Renaming an `as` name from any place where it is written: the line that gives it, a `use`
  line that names it, or code.
- `as` in a `pub use` line, and in a `use` line that is private to its file.

The following is intentionally left out of scope for this proposal:

- Giving a name an `as` by renaming it in a `use` line. Renaming `Tea` in
  `pub use shop::menu::Tea;` renames the struct, as today.

### How It Works

Renaming `sencha` to `matcha` changes:

```diff
 // src/lib.krb
-pub use shop::menu::green as sencha;
+pub use shop::menu::green as matcha;
```

```diff
 // bin/main.krb
-use shop::sencha;
+use shop::matcha;

-fun main(): unit { @println(sencha()); }
+fun main(): unit { @println(matcha()); }
```

- `green` keeps its name. Renaming `green` keeps `sencha`, as today.
- A file that gives the name another one, with `use shop::sencha as tea;`, changes only in
  front of `as`.
- The rules for any rename apply ([Code Navigation Proposal]). It is refused while a file has
  an error, and when the result would not compile or would change what a name means.

TypeScript does the same for `export { green as sencha }` (run with 5.9.3). rust-analyzer
refuses, with `Renaming aliases is currently unsupported`. Its source says why: it
[doesn't track aliases][ra-alias] (read).

### Implementation Plan

#### Part 1: Which line gave a name

<!-- [Part 1]: #part-1-which-line-gave-a-name -->

An `InfoUse` in `src/type_info.h` says which declaration a name refers to, and not which name
was written. It should also hold the place of the `as` name that it was written with, if any.

The pass over names knows this. When it looks up a name through an `Import`
(`src/modules.c`), it can follow `Binding.import` from one `use` line to the next. The first
one whose `target` differs from its `source` gives the name. Nothing reads those links yet.

#### Part 2: Rename

<!-- [Part 2]: #part-2-rename -->

`isAlias()` in `src/lsp_references.c` compares the text with the declaration's name, and
`refusalOfName()` in `src/lsp_rename.c` refuses. Instead, the `as` name is what is renamed,
and the places are the uses that [Part 1] gives it.

`planChanges()` finds which places to change by comparing text. With [Part 1], renaming a
declaration can also leave out the uses that are written with an `as` name of the same text.

#### Part 3: Find references

<!-- [Part 3]: #part-3-find-references -->

Depends on [Q-references].

## Impacts

### Existing Syntax Or Behavior

- **No language change.**

### Related Proposals

- [Re-Exports Proposal] — Closed. Made an `as` name usable in other files, and links each
  import to the next.
- [Code Navigation Proposal] — Closed. Find references and rename.
- [Linter Proposal] — `unused-use` also has to know which line a name came through.
- [Rename Files and Prefixes Proposal] — Renames modules. An `as` name for a module
  ([Q-module-alias]) is close to it.

### Testing Plan

#### E2E Tests

The tests go in `tests/lsp/`.

| Test | Expected outcome |
| --- | --- |
| `rename_a_pub_use_alias_changes_every_file` | Edits in both files above, and none in `src/menu.krb` |
| `rename_a_pub_use_alias_from_a_file_that_uses_it` | The same edits |
| `rename_an_alias_of_an_alias` | `pub use shop::sencha as tea;` changes only in front of `as` |
| `rename_an_alias_private_to_its_file` | Edits in that file only |
| `rename_an_alias_to_a_name_that_is_taken_error` | Refused |
| `rename_a_declaration_keeps_an_alias_of_the_same_text` | The `as` name stays |

`rename_a_name_that_a_use_line_gives_error` and
`rename_a_function_keeps_the_name_a_pub_use_gives_it` expect the refusal, and change.

## Questions

### **Q:** What does find references list for an `as` name?

<!-- [Q-references]: #q-what-does-find-references-list-for-an-as-name -->

**Status:** Open

Today, from `sencha` or from `green`, it lists every use of the function under both names.

- **(a) Every use, as today.** One answer wherever it is asked.
- **(b) From `sencha` only the uses of `sencha`, and from `green` all of them.** The list then
  matches what a rename changes. TypeScript does this (run).

Rename does not depend on the answer.

### **Q:** Can an `as` name of a module be renamed?

<!-- [Q-module-alias]: #q-can-an-as-name-of-a-module-be-renamed -->

**Status:** Open

`use shop::cart as basket;` gives a name to a module. Rename on the name of any module does
nothing today, as a module is not in the table of declarations (`TypeInfo`).

- **(a) Yes, here.** Modules then need a place in that table.
- **(b) Later,** with find references on modules.

### **Q:** What happens when the new name is the declaration's own?

<!-- [Q-drop-as]: #q-what-happens-when-the-new-name-is-the-declarations-own -->

**Status:** Open

Renaming `sencha` to `green` gives `pub use shop::menu::green as green;`.

- **(a) Leave it.** It compiles and means the same.
- **(b) Remove the `as green`.** The rename of a field already writes the short form when the
  two names become the same.

## Glossary

- **Changes**: the changes proposed in this document.
- **Alias**: a name that a `use` line gives with `as`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Part 1]: #part-1-which-line-gave-a-name

<!-- Related proposals -->

[Re-Exports Proposal]: ../re-exports/PROPOSAL.md
[Code Navigation Proposal]: ../code-navigation/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Rename Files and Prefixes Proposal]: ../rename-files-and-prefixes/PROPOSAL.md

<!-- Questions -->

[Q-references]: #q-what-does-find-references-list-for-an-as-name
[Q-module-alias]: #q-can-an-as-name-of-a-module-be-renamed

<!-- Sources -->

[ra-alias]: https://github.com/rust-lang/rust/blob/8fa4b7bfca30a67e44bb3fd5bb0ce33099975313/src/tools/rust-analyzer/crates/ide/src/rename.rs#L324
