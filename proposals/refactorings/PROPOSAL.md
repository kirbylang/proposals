---
status: Draft
category: tooling
created: 2026-12-24
from_commit: 78df3f01
---

# Proposal: Refactorings

An editor can change code for you: give part of an expression a name, move
lines into a new function, or write out what is missing. Kirby's language server
offers none of this yet.

It has four parts:

1. [Code actions][Part 1]: how the server offers a change.
2. [Extract a variable][Part 2].
3. [Extract a function][Part 3].
4. [Fill in what is missing][Part 4]: struct fields and match arms.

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

Checked on `78df3f01`.

The only change to code that `krb lsp` makes is a rename. It does not answer
`textDocument/codeAction`, which is how an editor asks what can be done with a
selection.

Writing a change by hand means finding every part it needs. A struct literal
with a missing field compiles, and stops the program when it runs, with
`Missing required field 'cups'.` The writer then types the field:

```kirby
struct Order { pub item: string; pub cups: i64; }

fun main(): unit {
  let order = Order { item: "tea" };
}
```

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `textDocument/codeAction` in `krb lsp`.
- Extract a variable, extract a function, and fill in missing struct fields and
  match arms.

The following is not covered here, and is not proposed yet:

- **Other refactorings**, such as inlining a function or changing a signature.
- **Fixes for linter rules.** The [Linter Proposal] asks whether its rules offer
  them.

### Implementation Plan

#### Part 1: Code actions

<!-- [Part 1]: #part-1-code-actions -->

**Solves:** no way for the server to offer a change.

For a selection, the server should list the changes that apply to it, each as an
edit the editor applies. A change that would add an error is not offered. The
server checks this as rename does: it applies the edit in memory and checks the
file again.

#### Part 2: Extract a variable

<!-- [Part 2]: #part-2-extract-a-variable -->

**Solves:** naming part of an expression by hand.

The selected expression becomes a `let` on the line before the statement that
holds it, and its place takes the name. The name must not already be visible
there, which the saved scopes of the [Completion Proposal] answer.

The name is guessed from the code ([Q-new-name]). The first of these that gives
a name is used:

| The selected code | Name | Example |
| ----------------- | ---- | ------- |
| is an argument of a call | the parameter's name | `charge(price * cups)` with `fun charge(amount: i64)` gives `amount` |
| is a call | the function's or method's name | `order.total()` gives `total` |
| has a struct or enum type | the type's name, in the style of a variable | a `LineItem` gives `line_item` |
| reads a field | the field's name | `menu.price` gives `price` |
| is anything else | `value` | `price * cups` gives `value` |

A call named `new` is skipped, so `Order::new(item)` takes the type's name. A
taken name gets a number: `value2`. After the edit, the editor opens a rename box
on the new name, so a wrong guess is fixed by typing over it. The same is done
for an extracted function. Opening the box needs a change in the VS Code
extension.

#### Part 3: Extract a function

<!-- [Part 3]: #part-3-extract-a-function -->

**Solves:** moving lines into a function by hand.

The selected statements become a new function. A variable declared outside the
selection and used inside it becomes a parameter. A variable declared inside and
used after it becomes the return value. The types come from the type tables. The
function is named `extracted` ([Q-new-name]). A
selection that cannot be moved, such as one with a `break` of a loop outside it,
is not offered.

#### Part 4: Fill in what is missing

<!-- [Part 4]: #part-4-fill-in-what-is-missing -->

**Solves:** typing every field or variant.

In a struct literal, the missing fields are added. A field takes a visible
variable of the same name and type when there is one, and otherwise
`@panic("not filled in")` ([Q-placeholder]). In a `match`, an arm is added for each variant
that is not covered, with `@panic("not filled in")` as its body.

## Impacts

### Existing Syntax Or Behavior

- **No language change.**
- **VS Code extension:** opens the rename box after an extraction.

### Related Proposals

- [Completion Proposal] — Closed. This reads the scopes it saves.
- [Code Navigation Proposal] — Closed. This shares the check that rename makes before it
  answers.
- [Error Recovery Proposal] — Closed. Part 4 works on code that has errors.
- [Unimplemented Proposal] — its `???` is not used here ([Q-placeholder]).

### Testing Plan

#### E2E Tests

Snapshot tests in `tests/lsp/`, one idea each.

##### NEW: tests/lsp/extract_a_variable_from_a_sum.jsonl

A `didOpen` of a function that returns `price * cups + tip`, then a code action
request with `price * cups` selected, and the chosen edit.

###### Expected Outcome

`let value = price * cups;` before the statement, and `value` where the selection
was.

##### NEW: tests/lsp/fill_in_a_missing_struct_field.jsonl

A `didOpen` of the program in the [Problem Statement], then a code action inside
the braces.

###### Expected Outcome

`cups: @panic("not filled in")` is added.

Also: one test for each row of the naming table in [Part 2], and one for a taken
name; extract a function with a parameter and a return value; no action on a
selection that cannot be moved; fill match arms.

## Questions

### **Q:** What is written for a value that cannot be guessed?

<!-- [Q-placeholder]: #q-what-is-written-for-a-value-that-cannot-be-guessed -->

**Status:** Answered

#### Answer

2026-12-24: `@panic("not filled in")`. It type checks for any type, since it
returns `never`, and running it says what is missing.

rust-analyzer writes [`todo!()`][todo] by default for the same job. gopls writes
the type's empty value when no variable fits ([commit][gopls-fill]).

Not chosen: a default for the type, such as `0`, which looks finished when it is
not; and `???` of the [Unimplemented Proposal], which is not built.

### **Q:** How is the new variable or function named?

<!-- [Q-new-name]: #q-how-is-the-new-variable-or-function-named -->

**Status:** Answered

#### Answer

2026-12-24: guess the name from the code, in the order rust-analyzer
[uses][suggest-name], and then open a rename box on it. The table is in
[Part 2]. Names of variables in a sum are not joined into one name.

An extracted function has nothing to guess from and is named `extracted`.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Refactoring**: A change to code that keeps what it does.
- **Code action**: LSP's name for a change an editor offers for a selection.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Part 1]: #part-1-code-actions
[Part 2]: #part-2-extract-a-variable
[Part 3]: #part-3-extract-a-function
[Part 4]: #part-4-fill-in-what-is-missing
[Q-placeholder]: #q-what-is-written-for-a-value-that-cannot-be-guessed
[Q-new-name]: #q-how-is-the-new-variable-or-function-named

<!-- Other languages -->

[todo]: https://doc.rust-lang.org/std/macro.todo.html
[gopls-fill]: https://go.googlesource.com/tools/+/74a6bbb3463be9c30a133a80d4e5bbdbd0b6ee2c%5E%21/
[suggest-name]: https://rust-lang.github.io/rust-analyzer/src/ide_db/syntax_helpers/suggest_name.rs.html

<!-- Related proposals -->

[Completion Proposal]: ../completion/PROPOSAL.md
[Code Navigation Proposal]: ../code-navigation/PROPOSAL.md
[Error Recovery Proposal]: ../error-recovery/PROPOSAL.md
[Unimplemented Proposal]: ../unimplemented/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
