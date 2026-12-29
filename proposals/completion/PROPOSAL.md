---
status: Draft
category: tooling
created: 2026-12-23
from_commit: e812a39b
---

# Proposal: Completion

While someone types, an editor suggests what can come next: the fields and
methods after `.`, the variants after `::`, and the names that can be used at
the cursor. Inside a call, it shows the parameters. Kirby's language server does
none of this yet.

It has four parts:

1. [Members][Part 1]: after `.`.
2. [Variants and static methods][Part 2]: after `::`, and `.` on a type.
3. [Names and keywords][Part 3]: anywhere else.
4. [Parameter hints][Part 4]: inside the `(` of a call.

It needs the [Error Recovery Proposal], because code that is being typed usually
does not parse.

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

`krb lsp` does not answer `textDocument/completion` or
`textDocument/signatureHelp`. A file that ends a line in `tea.` has a parse
error, so nothing in it is type checked and the type of `tea` is not known.

The type tables alone do not hold what completion needs:

- **No scopes.** They list each declaration, not which ones can be named at a
  place. The checker knows this while it checks, and drops a scope when it
  leaves it.
- **No member lists.** A struct's fields and methods, and which are public, are
  held by the checker's types (`src/types.h`), which are valid until the session
  ends.

Parameter names are in the tables: each parameter is a declaration with its
function as parent.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `textDocument/completion` and `textDocument/signatureHelp` in `krb lsp`.
- Suggestions from the file, the project's libraries and the stdlib.

The following is not covered here:

- **Snippets.** The VS Code extension already has fixed ones
  (`vsc/snippets.json`). Ones filled from types are in the
  [Completion Extras Proposal].
- **Names that are not loaded, and ordering.** See the
  [Completion Extras Proposal].

### Implementation Plan

#### Part 1: Members

<!-- [Part 1]: #part-1-members -->

**Solves:** not knowing what a value has.

After `value.`, the server suggests the value's fields and methods, including
the methods of the traits it implements, and for a type parameter the methods of
its bounds. Numbers, strings, lists, arrays and tuples get their stdlib methods.
Private members are offered only where they can be used.

This part also adds the saved scopes ([Q-source]), which the later parts and the
[Refactorings Proposal] read. The type tables gain a list of scopes, each with
the text it covers, the scope around it, and its declarations. A local is visible
only after its declaration. The members of a type are read from the checker's
types before the session ends.

#### Part 2: Variants and static methods

<!-- [Part 2]: #part-2-variants-and-static-methods -->

**Solves:** not knowing what a type offers.

After `Shape::`, the variants of the enum. After `Shape.`, its static methods.
After a library prefix such as `pricing::`, the names of that library.

#### Part 3: Names and keywords

<!-- [Part 3]: #part-3-names-and-keywords -->

**Solves:** typing names from memory.

Anywhere else, the names that can be used at the cursor: locals declared before
it, parameters, the top level names, natives and keywords. In a type
annotation, only types ([Q-types-only]).

A function is written without parentheses. A setting of the VS Code extension,
`kirby.completion.addParentheses`, off by default, adds them ([Q-parens]). The
extension passes it to the server, so it belongs to the writer and not to
`kirby.project.toml`.

#### Part 4: Parameter hints

<!-- [Part 4]: #part-4-parameter-hints -->

**Solves:** not knowing what a function takes.

Inside the parentheses of a call, the server shows the signature with parameter
names, and marks the one being typed. The names come from the declaration. The
print natives have no declaration, so their text comes from `docs/hovers/`. A
call of a function value, whose type has no names, shows the types alone.

## Impacts

### Existing Syntax Or Behavior

- **No language change.**
- **The type tables** gain the scopes and the names in each. `krb types` output
  may change with them.

### Related Proposals

- [Error Recovery Proposal] — depends on it. Closed. Parts 1 and 2 need the line being
  typed to stay in the tree. There, `tea.` is a field read of `tea` with an
  empty name.
- [Type Info Proposal] — Closed. Its tables give the type before the `.` and the
  parameter names.
- [Language Server Proposal] — Closed. It built the server, and left completion
  out.
- [Code Navigation Proposal] — Closed. The other half of editor support.
- [Refactorings Proposal] — depends on the saved scopes.
- [Completion Extras Proposal] — adds to what is suggested.
- [Default In Place Proposal] — a struct literal can offer `..`.
- [Trait Types Proposal] — a trait typed value lists the trait's methods.

### Testing Plan

#### E2E Tests

Snapshot tests in `tests/lsp/`, one idea each.

##### NEW: tests/lsp/completion_after_a_dot.jsonl

A `didOpen` of a struct with one public field and one method, and a `main` whose
last line is `tea.`, then a completion request after the `.`.

###### Expected Outcome

The field and the method, each with its type.

##### NEW: tests/lsp/parameter_hint_on_the_second_argument.jsonl

A call written as `add(1, ` with no closing parenthesis, then a signature help
request.

###### Expected Outcome

`add(left: i64, right: i64): i64` with `right` marked.

Also: a private field inside and outside its `impl`; variants after `::`; a
local declared after the cursor is not offered.

## Questions

### **Q:** Where do the suggestions come from?

<!-- [Q-source]: #q-where-do-the-suggestions-come-from -->

**Status:** Answered

- **(a) Ask the checker.** The server gives it the cursor. While it checks, it
  notes the names in scope there and the type before a `.`. It already knows
  both, so the answer matches the language's rules.
- **(b) The checker saves every scope.** The type tables gain each scope and the
  names in it, and the server picks those visible at the cursor. gopls reads
  the scopes Go's checker saves ([gopls completion][gopls-completion]), and
  its extract refactoring reads them too ([gopls extract][gopls-extract]).
  clangd instead asks the compiler at the cursor
  ([clangd completion][clangd-completion]).

#### Answer

(b) (2026-12-24). The [Refactorings Proposal] reads the same scopes.

### **Q:** Are only types suggested in a type annotation?

<!-- [Q-types-only]: #q-are-only-types-suggested-in-a-type-annotation -->

**Status:** Answered

- **(a) Yes.**
- **(b) Suggest everything** and let the editor filter by what is typed. Less
  work, and offers values where they are errors.

#### Answer

(a) (2026-12-24).

### **Q:** Does choosing a function also write its parentheses?

<!-- [Q-parens]: #q-does-choosing-a-function-also-write-its-parentheses -->

**Status:** Answered

- **(a) No.** Only the name. Right for a function passed as a value.
- **(b) Yes,** with the cursor inside. Saves typing on a call.

#### Answer

It is a setting (2026-12-24). By default only the name is written. With the
setting on, the parentheses are written too, with the cursor inside, as
rust-analyzer does by default ([rust-analyzer settings][ra-callable]).

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Completion**: Suggestions an editor shows while you type.
- **Parameter hint**: The signature an editor shows inside a call. LSP calls it
  signature help.
- **Scope**: The part of a program where a name can be used.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Part 1]: #part-1-members
[Part 2]: #part-2-variants-and-static-methods
[Part 3]: #part-3-names-and-keywords
[Part 4]: #part-4-parameter-hints
[Q-source]: #q-where-do-the-suggestions-come-from
[Q-types-only]: #q-are-only-types-suggested-in-a-type-annotation
[Q-parens]: #q-does-choosing-a-function-also-write-its-parentheses

<!-- Outside links -->

[gopls-completion]: https://go.googlesource.com/tools/+/master/gopls/internal/golang/completion/completion.go
[gopls-extract]: https://go.googlesource.com/tools/+/master/gopls/internal/golang/extract.go
[clangd-completion]: https://llvm.googlesource.com/llvm-project/+/refs/heads/main/clang-tools-extra/clangd/CodeComplete.cpp
[ra-callable]: https://rust.googlesource.com/rust/+/be90b53d2b756c83f14ea80c4e607fc81dfa3d1d/src/tools/rust-analyzer/docs/user/generated_config.adoc

<!-- Related proposals -->

[Type Info Proposal]: ../type-info/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Error Recovery Proposal]: ../error-recovery/PROPOSAL.md
[Code Navigation Proposal]: ../code-navigation/PROPOSAL.md
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Refactorings Proposal]: ../refactorings/PROPOSAL.md
[Completion Extras Proposal]: ../completion-extras/PROPOSAL.md
