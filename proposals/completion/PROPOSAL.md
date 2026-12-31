---
status: Closed
category: tooling
created: 2026-12-23
from_commit: 78df3f01
---

# Proposal: Completion

While someone types, an editor suggests what can come next: the fields and
methods after `.`, the variants after `::`, and the names that can be used at
the cursor. Inside a call, it shows the parameters. Kirby's language server did
none of this before this proposal.

It has five parts:

1. [Members][Part 1]: after `.`.
2. [Variants and static methods][Part 2]: after `::`, and `.` on a type.
3. [Names and keywords][Part 3]: anywhere else.
4. [Parameter hints][Part 4]: inside the `(` of a call.
5. [Skipped bodies][Part 5]: code the checker left out, where nothing could be
   suggested.

| Part | Status |
| ---- | ------ |
| 1    | Built  |
| 2    | Built  |
| 3    | Built  |
| 4    | Built  |
| 5    | Built  |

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

Checked on `86e36cff`, before this proposal was built.

`krb lsp` does not answer `textDocument/completion` or
`textDocument/signatureHelp`.

The server checks a file that has parse errors, but the code around the cursor
can still be read as something else. A line can end in a dot, so

```kirby
tea.
price(1);
```

is read as `tea.price(1)`, and nothing says that a name is being typed after
`tea.`.

The type tables alone do not hold what completion needs:

- **No scopes.** They list each declaration, not which ones can be named at a
  place. The checker knows this while it checks, and drops a scope when it
  leaves it.
- **No member lists.** A struct's fields and methods, and which are public, are
  held by the checker's types (`src/types.h`), which are valid until the session
  ends.

Parameter names are in the tables: each parameter is a declaration with its
function as parent. Ten natives have no declaration in `stdlib/stdlib.krb`, so
they have no parameter names: `@print`, `@println`, `@eprint`, `@eprintln`,
`@typeof`, `@is`, `@is_bool`, `@is_function`, `@is_number` and `@is_string`.

The checker also skips some function bodies, such as that of a function with an
unknown parameter type. Nothing in a skipped body has a type.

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

#### Reading code that is being typed

To answer a completion request, the server makes a copy of the open text, in
memory only, and writes a made-up name at the cursor. `tea.` becomes
`tea.kirbyCompletionMarker`, and `pri` becomes `prikirbyCompletionMarker`. It
parses and checks the copy. Where the made-up name ends up in the tree says what
is being typed: a member, a type, an expression, or a new name, for which
nothing is suggested.

rust-analyzer writes a name at the cursor too ([rust-analyzer
context][ra-context]), and gopls repairs the source it parses for the same
reason ([gopls parse][gopls-parse]).

#### Part 1: Members

<!-- [Part 1]: #part-1-members -->

**Solves:** not knowing what a value has.

After `value.`, the server suggests the value's fields and methods, including
the methods of the traits it implements, and for a type parameter the methods of
its bounds. Numbers, strings, lists, arrays and tuples get their stdlib methods.
Private members are offered only where they can be used.

This part also adds the saved scopes ([Q-source]), which the later parts and the
[Refactorings Proposal] read. The type tables gain a list of scopes, each with
the text it covers, and a list of the names in each scope, with the place from
which each can be used. A local can be used only after its declaration. The
scope around a scope is not stored, because it is the next larger one that covers
the same place. The members of a type are read from the checker's types before
the session ends.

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
annotation, only types ([Q-types-only]). Where a field name is written in a
struct literal or a struct pattern, only the fields that are not written yet
([Q-field-names]).

A function is written without parentheses. A setting of the VS Code extension,
`kirby.completion.addParentheses`, off by default, adds them ([Q-parens]). The
extension passes it to the server, so it belongs to the writer and not to
`kirby.project.toml`.

#### Part 4: Parameter hints

<!-- [Part 4]: #part-4-parameter-hints -->

**Solves:** not knowing what a function takes.

Inside the parentheses of a call, the server shows the signature with parameter
names, and marks the one being typed. The names come from the declaration. A
call of a function value or a variant, whose type has no names, shows the types
alone.

The server finds the call and the argument at the cursor from the tokens, not
from the syntax tree.

The ten natives that had no declaration have one in `stdlib/stdlib.krb`
([Q-print-natives]), such as:

```kirby
native fun @is[T](value: T, name: string): bool;
```

Hover, go to definition and find references then work on them as on any other
native. The declared print natives still write a value with its `Display` impl.

#### Part 5: Skipped bodies

<!-- [Part 5]: #part-5-skipped-bodies -->

**Solves:** no suggestions in a function while its signature has a type error.

The checker checks these bodies, which it used to skip, with the unknown type
for what is missing ([Q-skipped-bodies]):

- a function with a parameter that has no type or an unknown one, or with no
  return type,
- a method in an `impl` of an unknown type or an unknown trait,
- a method the trait does not declare, or declares differently,
- a lambda with a parameter type that is unknown or cannot be found.

A lambda in a call that does not have all its arguments yet gets its parameter
types from the parameter it is written for.

## Impacts

### Existing Syntax Or Behavior

- **Breaking: calls of the ten natives are type checked.** `@is(1)` and
  `let kind: i64 = @typeof(3);` are compile errors. Before, the first was a
  runtime error, and the second ran.
- **An arm of a `match` that prints returns `unit`.** The arms of a `match` need
  one type, also when its value is not used, so an arm that prints beside one
  that assigns needs braces around the assignment: `200 => { message = "ok"; }`.
- **More errors in a file that has one:** type errors in the bodies of [Part 5]
  are reported beside the one in the signature.
- **The type tables** gain the scopes and the names in each. `krb types` does not
  print them. It prints the type and the declaration of the ten natives.

### Related Proposals

- [Error Recovery Proposal] — depends on it. Closed. Parts 1 and 2 need the line being
  typed to stay in the tree. There, `tea.` is a field read of `tea` with an
  empty name.
- [Type Info Proposal] — Closed. Its tables give the type before the `.` and the
  parameter names.
- [Language Server Proposal] — Closed. It built the server, and left completion
  out.
- [Code Navigation Proposal] — Closed. The other half of editor support.
- [Refactorings Proposal] — Closed. It reads the saved scopes.
- [Completion Extras Proposal] — adds to what is suggested.
- [Embedded Library Proposal] — shows `@typeof` as an example of a native with no
  signature, which [Part 4] gave it. A host's own functions still have none.
- [Default In Place Proposal] — once `..` can be written in a struct literal, it
  should be suggested there. That is part of that proposal.
- [Trait Types Proposal] — once a value can have a trait type, its members are the
  trait's methods. That is part of that proposal.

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

Also: a private field inside and outside its module; variants after `::`; a
local declared after the cursor is not offered; a field already written in a
literal is not offered; a type error in each kind of body of [Part 5] is reported
once.

## Outcome

**Status:** Accepted

All five parts are built (kirbylang [PR #343], [PR #344], [PR #345]).

Built differently from the plan:

- The ten natives were declared first, in a change of their own, because it
  affects more than the editor.
- Parameter hints read the tokens around the cursor. The plan did not say how a
  call would be found.

The tests for the bodies of [Part 5] are in `tests/run/unknown_signatures/`. Most
places a suggestion can be asked for are tested in `unit/lsp_completion.c`, and
the rest in `tests/lsp/`.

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
setting on, the parentheses are written too, with the cursor inside.
rust-analyzer has the same choice as `add_parentheses`. Its default,
`fill_arguments`, also writes the parameter names ([rust-analyzer
settings][ra-callable]).

### **Q:** What is suggested where a field name is written?

<!-- [Q-field-names]: #q-what-is-suggested-where-a-field-name-is-written -->

**Status:** Answered

In `Tea { }`, only a field of `Tea` can be written first. The same goes for the
pattern `Tea { }`.

- **(a) The fields that are not written yet.** rust-analyzer ([rust-analyzer
  record][ra-record]) and TypeScript ([TypeScript completions][ts-completions])
  do this. gopls ([gopls completion][gopls-completion]) adds every name in scope
  while the literal is empty, because Go takes a value there without a field
  name. Kirby does not.
- **(b) Nothing,** until a later proposal.

#### Answer

(a) (2026-12-29).

### **Q:** Is a function's body checked when its signature has a type error?

<!-- [Q-skipped-bodies]: #q-is-a-functions-body-checked-when-its-signature-has-a-type-error -->

**Status:** Answered

- **(a) Yes,** with the unknown type for what is missing. Real type errors in
  the body are reported too, by `krb run` and `krb compile` as well.
- **(b) No.** Nothing is suggested in the body until the signature is fixed.

Go, rustc and TypeScript check the body of a function or a lambda with an unknown
parameter type. Go and rustc check a method on an unknown type. TypeScript checks
a method of a class that names an unknown interface. rustc does not check a
method in an `impl` of an unknown trait, though rust-analyzer still suggests
members in it.

#### Answer

(a) (2026-12-29), for every body listed in [Part 5], including those in an `impl`
of an unknown trait. The [Error Recovery Proposal] made the same choice for the
values given to an unknown struct.

### **Q:** Where do the signatures of the undeclared natives come from?

<!-- [Q-print-natives]: #q-where-do-the-signatures-of-the-undeclared-natives-come-from -->

**Status:** Answered

The files in `docs/hovers/` hold no signature. It was removed from them because
it could differ from the one in the stdlib.

- **(a) A signature in each of the ten files in `docs/hovers/`,** used for
  parameter hints and hover only. gopls does this, with a file of declarations
  that exist for documentation ([gopls format][gopls-format]).
- **(b) No hint for the ten.**
- **(c) Declare them in `stdlib/stdlib.krb`.** One place for the checker and the
  editor, as TypeScript has. Their calls are then type checked. The four print
  natives need a change in the checker for `Display`.

#### Answer

(c) (2026-12-29), for all ten.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Completion**: Suggestions an editor shows while you type.
- **Parameter hint**: The signature an editor shows inside a call. LSP calls it
  signature help.
- **Scope**: The part of a program where a name can be used.
- **Unknown type**: A type the checker gives to something it cannot know. It fits
  every other type, and cannot be written in a program.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Part 1]: #part-1-members
[Part 2]: #part-2-variants-and-static-methods
[Part 3]: #part-3-names-and-keywords
[Part 4]: #part-4-parameter-hints
[Part 5]: #part-5-skipped-bodies
[Q-source]: #q-where-do-the-suggestions-come-from
[Q-types-only]: #q-are-only-types-suggested-in-a-type-annotation
[Q-parens]: #q-does-choosing-a-function-also-write-its-parentheses
[Q-field-names]: #q-what-is-suggested-where-a-field-name-is-written
[Q-skipped-bodies]: #q-is-a-functions-body-checked-when-its-signature-has-a-type-error
[Q-print-natives]: #q-where-do-the-signatures-of-the-undeclared-natives-come-from

<!-- Outside links -->

[PR #343]: https://github.com/kirbylang/kirbylang/pull/343
[PR #344]: https://github.com/kirbylang/kirbylang/pull/344
[PR #345]: https://github.com/kirbylang/kirbylang/pull/345
[gopls-completion]: https://github.com/golang/tools/blob/622f56d6f9eea39e72932a06f22c5a85dc24af15/gopls/internal/golang/completion/completion.go
[gopls-extract]: https://go.googlesource.com/tools/+/master/gopls/internal/golang/extract.go
[clangd-completion]: https://llvm.googlesource.com/llvm-project/+/refs/heads/main/clang-tools-extra/clangd/CodeComplete.cpp
[ra-callable]: https://github.com/rust-lang/rust-analyzer/blob/7840703b44218e2f35f330868757f40bdd6228cf/crates/rust-analyzer/src/config.rs
[ra-context]: https://github.com/rust-lang/rust-analyzer/blob/7840703b44218e2f35f330868757f40bdd6228cf/crates/ide-completion/src/context.rs
[ra-record]: https://github.com/rust-lang/rust-analyzer/blob/7840703b44218e2f35f330868757f40bdd6228cf/crates/ide-completion/src/completions/record.rs
[gopls-parse]: https://github.com/golang/tools/blob/622f56d6f9eea39e72932a06f22c5a85dc24af15/gopls/internal/cache/parsego/parse.go
[gopls-format]: https://github.com/golang/tools/blob/622f56d6f9eea39e72932a06f22c5a85dc24af15/gopls/internal/golang/types_format.go
[ts-completions]: https://github.com/microsoft/TypeScript/blob/v5.9.3/src/services/completions.ts

<!-- Related proposals -->

[Type Info Proposal]: ../type-info/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Error Recovery Proposal]: ../error-recovery/PROPOSAL.md
[Code Navigation Proposal]: ../code-navigation/PROPOSAL.md
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Refactorings Proposal]: ../refactorings/PROPOSAL.md
[Completion Extras Proposal]: ../completion-extras/PROPOSAL.md
[Embedded Library Proposal]: ../embedded-library/PROPOSAL.md
