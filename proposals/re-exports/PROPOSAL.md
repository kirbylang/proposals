---
status: Closed
category: feature
created: 2027-01-01
from_commit: caf8ac47
---

# Proposal: Re-Exports

`pub use` brings a name into a module and makes it a `pub` name of that module too.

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

Before this proposal, a name could only be reached through the file that declares it:

```kirby
// src/money.krb, the module shop::money
pub struct Money { pub cents: i64; }
```

```kirby
// src/lib.krb, the module shop
pub use shop::money::Money;
```

```
[src/lib.krb:1:1] Error at 'pub': 'pub' is only valid on top-level declarations, struct fields and 'impl' methods.
```

So every user of `Money` wrote `shop::money::Money`. Moving `Money` to another file
changed the `use` line of each of them, and a project couldn't offer a short list of the
names that it wants others to use.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `pub use shop::money::Money;`, after which `shop::Money` and `shop::money::Money` are the same struct.
- `as` and `{ }` in such a line, as in any `use` line.
- Modules as well as declarations ([Q-pub-use-module]).

The following is intentionally left out of scope for this proposal:

- `*`. See the [Prelude Wildcard Proposal].
- `pub` that stops at the project. See the [Project Visibility Proposal].

### How It Works

```kirby
// bin/main.krb
use shop::Money;

fun main(): unit { @println(Money { cents: 5 }.cents); }
```

- The name is a second way to reach one declaration. It is not a copy, so a value made
  through one name has the same type as one made through the other.
- A name that is private can't be made public this way. Rust has the same rule (error
  E0364, run with rustc 1.100.1).
- A `pub` name in a private `module` block can. That is how a file offers a few names of a
  block and keeps the rest to itself, as in Rust (run). `cart::rates::Coupon` stays an
  error when `rates` is private, also when `cart::Coupon` is a `pub use` of it.
- A `pub` type of a private `module` block can be in the signature of a `pub` declaration, as
  in Rust (run). Others can use its values, and can't write its name without a `pub use` for
  it. A type that is not `pub` is an error, also when it is only reached through another
  type's signature. Rust warns in the same places (`private_interfaces`, run).
- A `use` line without `pub` can't be used from another file. The error says so, and gives
  the line to write instead.
- The new name can't be that of a type or a module that the module already has.
- Without `pub`, a `use` line stays private to its module.

### Implementation

The names and the structure follow rustc's resolver ([imports][rust-imports],
[effective visibility][rust-effective], [private types][rust-private]), read at the pinned
commit.

#### Part 1: Parser

`canBePublic()` in `src/parser.c` accepts `pub` in front of `use`.

#### Part 2: Who can use what

A name can now be reached through more than one path, so walking up from a declaration no
longer tells who can use it. Each declaration and module has an `EffectiveVisibility`
(`src/decl.h`), which starts private. `computeEffectiveVisibilities()` in `src/modules.c`
widens it until nothing changes. `modulesCheckPrivateInPublic()` passes it on through
signatures, to find private types that leak.

#### Part 3: Resolving the lines

Each name of a `use` line is an `Import`, with a `Binding` for each namespace: values, and
types with modules. `resolveImports()` goes over the lines that are left until a pass gets no
further, as a line can name what another one brings in, in any order. What is left then never
leads to a declaration, and is an error. Rust reports it as E0432 (run).

A `Binding` links to the import it came through, so the whole way to a declaration is known.
Nothing reads that yet. The [Rename Aliases Proposal] needs it, and so does the linter.

#### Part 4: Language server

Find references, rename, hover, go to definition and completion go through such a line. They
needed no change, except that an `as` name can't be renamed ([Rename Aliases Proposal]).

#### Part 5: Docs

`book/src/modules.md`, `docs/hovers/use.md` and `docs/CHANGELOG.md`.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Modules Proposal] — Closed. Left `pub use` open.
- [Rename Aliases Proposal] — Renaming a name that a `pub use` gives with `as`.
- [Prelude Wildcard Proposal] — A prelude is most useful when it can gather names from other files.
- [Linter Proposal] — A `pub use` is never unused.
- [Dependencies Proposal] — Lets a project move its files without breaking the projects that use it.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `pub_use_a_struct` | Both names are one type |
| `pub_use_with_as` | Runs |
| `pub_use_through_two_files` | Runs, whichever file comes first |
| `pub_use_a_private_name_errors` | Error at the name |
| `pub_use_in_a_circle_errors` | Error at each `use` line, which names the next one |
| `pub_use_a_module` | Its names are reached through both paths |
| `pub_use_a_name_of_a_private_module_block` | Runs |
| `private_module_block_with_a_pub_use_name_errors` | The path through the private block is still an error |
| `pub_use_a_function_that_returns_a_type_of_a_private_block` | Runs |
| `private_type_behind_a_type_of_a_private_block_errors` | Error at the private type |
| `name_of_a_private_use_line_in_another_file_errors` | Each error gives the line to write |
| `type_error_names_where_a_pub_use_name_is_declared` | See [Q-shown-path] |
| `pub_use_a_trait` | A `use` of the new name lets its methods be called |

## Outcome

**Status:** Accepted

Built in [PR #367] (`caf8ac47`).

Kirby differs from Rust here on purpose:

- A private type in a `pub` signature is an error. Rust warns.
- Re-exporting a module under its own name, where it already is, is accepted and does nothing.
  Rust rejects it (E0255).

Moved out: renaming an `as` name is the [Rename Aliases Proposal].

## Questions

### **Q:** Which path do errors show for a name with two?

<!-- [Q-shown-path]: #q-which-path-do-errors-show-for-a-name-with-two -->

**Status:** Answered

- **(a) The one where it is declared,** `shop::money::Money`. Type errors print this:
  `Expected i64, got shop::money::Money.` It is the same in every file, and says where to
  look.
- **(b) The one this file uses.** Shorter, but one type then has several names in the errors
  of one run.

#### Answer

2027-01-01: (a), as built and as Rust does within a crate.

A suggestion to add a `use` line is different, as the reader copies it. It gives a path
that works in that file: the declared one, or the `pub use` when the declared one goes through
a private `module` block.

**Rust** (rustc 1.100.1, run, and the [source][rust-paths] read):

| Case | Shown |
| --- | --- |
| Only one type has the name | `Money`, with no path |
| Two types have it, in the crate being compiled | Where each is declared, `x::Money`, also when `x` is private |
| Two types have it, in another crate | The shortest public path, so the `pub use`: `shop2::Money`, and not `shop2::money::Money` |
| `std::any::type_name` | Always where it is declared, `shop2::hidden::Coin` |
| `use` suggestion, in the crate being compiled | Where it is declared. For a private module that line is itself an error (E0603) |
| `use` suggestion, for another crate | The public path |

A Kirby project is what a crate is in Rust, and there are no other projects yet. So (a) is what
Rust does in the same place, without its wrong suggestion. What to show for a type of another
project belongs to the [Dependencies Proposal].

**Other languages:**

| Language | Shown | Checked |
| --- | --- | --- |
| Python | Where it is declared: `shop._money.Money` | Run, 3.13 |
| TypeScript | `Money`. Where it is declared when two have the name: `import("shop/money").Money` | Run, 7.1.2 |
| Haskell (GHC) | As the file can write it, also with its `as` name. Where it is declared when the file can't | [Source][ghc-names], through a summary |
| OCaml | With `-short-paths`, the shortest of its paths | [Manual][ocaml-short-paths] |

### **Q:** Can a module be re-exported?

<!-- [Q-pub-use-module]: #q-can-a-module-be-re-exported -->

**Status:** Answered

`pub use shop::internal::math;` makes `shop::math` a module.

- **(a) Yes,** as in Rust.
- **(b) Only declarations.** Each module then has one path.

#### Answer

2027-01-01: (a).

## Glossary

- **Changes**: the changes proposed in this document.
- **Re-export**: a name that a module offers and another module declares.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Rename Aliases Proposal]: ../rename-aliases/PROPOSAL.md
[Prelude Wildcard Proposal]: ../prelude-wildcard/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Dependencies Proposal]: ../dependencies/PROPOSAL.md
[Project Visibility Proposal]: ../project-visibility/PROPOSAL.md

<!-- Questions -->

[Q-pub-use-module]: #q-can-a-module-be-re-exported
[Q-shown-path]: #q-which-path-do-errors-show-for-a-name-with-two

<!-- Pull requests -->

[PR #367]: https://github.com/kirbylang/kirbylang/pull/367

<!-- Sources -->

[rust-imports]: https://github.com/rust-lang/rust/blob/8fa4b7bfca30a67e44bb3fd5bb0ce33099975313/compiler/rustc_resolve/src/imports.rs#L765-L812
[rust-effective]: https://github.com/rust-lang/rust/blob/8fa4b7bfca30a67e44bb3fd5bb0ce33099975313/compiler/rustc_resolve/src/effective_visibilities.rs
[rust-private]: https://github.com/rust-lang/rust/blob/8fa4b7bfca30a67e44bb3fd5bb0ce33099975313/compiler/rustc_privacy/src/lib.rs#L1462-L1490
[rust-paths]: https://github.com/rust-lang/rust/blob/8fa4b7bfca30a67e44bb3fd5bb0ce33099975313/compiler/rustc_middle/src/ty/print/pretty.rs#L399-L700
[ghc-names]: https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/Types/Name/Ppr.hs
[ocaml-short-paths]: https://www.cs.cornell.edu/courses/cs3110/2020sp/manual-4.8/comp.html
