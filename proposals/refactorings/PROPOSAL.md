---
status: Closed
category: tooling
created: 2026-12-24
from_commit: 63934947
---

# Proposal: Refactorings

An editor can change code for you: give part of an expression a name, move
lines into a new function, or write out what is missing. Kirby's language server
offered none of this before this proposal.

It has four parts:

1. [Code actions][Part 1]: how the server offers a change.
2. [Extract a variable][Part 2].
3. [Extract a function][Part 3].
4. [Fill in what is missing][Part 4]: struct fields and match arms.

| Part | Status |
| ---- | ------ |
| 1    | Built  |
| 2    | Built  |
| 3    | Built  |
| 4    | Built  |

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

Checked on `a5947cc8`, before this proposal was built.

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

The following is not covered here, and is not proposed anywhere yet:

- **Other refactorings**, such as inlining a function or changing a signature.
- **Leaving out a type that is not needed** on an extracted variable
  ([Q-written-type]).
- **Extracting lines that only sometimes return** ([Q-return]).
- **Fixes for linter rules.** The [Linter Proposal] asks whether its rules offer
  them.

### Implementation Plan

#### Part 1: Code actions

<!-- [Part 1]: #part-1-code-actions -->

**Solves:** no way for the server to offer a change.

For a selection, the server lists the changes that apply to it, each as an edit
the editor applies. The editor can ask for some kinds of change only, and the
server then lists only those. An editor that takes only commands, and not code
actions, gets none.

A change that would add an error is not offered. The server applies the edit in
memory and checks the file again, as rename does. Rename refuses a file that has
any error. That rule does not fit here, because a `match` with a missing arm
already is an error. So the errors before and after the edit are compared by
their messages, because an edit moves lines. A message that is new, or that is
there more often than before, stops the change.

Only the open file is checked. A new name in a library can clash with one in a
file that uses the library.

The check finds errors, not changes in what the program does
([Q-when-code-runs]).

#### Part 2: Extract a variable

<!-- [Part 2]: #part-2-extract-a-variable -->

**Solves:** naming part of an expression by hand.

The selected expression becomes a `let` on the line before the statement that
holds it, and its place takes the name. When the expression is the whole
statement, that statement becomes the `let`.

```diff
 fun total(price: i64, cups: i64, tip: i64): i64 {
-  return price * cups + tip;
+  let value: i64 = price * cups;
+  return value + tip;
 }
```

**What can be selected.** The selection must be one whole expression. Spaces at
its ends are ignored ([Q-selection]). Not offered:

- an expression that is assigned to, such as the `order.cups` of
  `order.cups = 2`,
- one of type `unit` or `never`,
- a name that is being called. Without the call around it, `@println` no longer
  prints a value through its `Display`,
- the `if` after an `else`, which would run before the first `if`.

**The type is always written** ([Q-written-type]). It is the type the checker
recorded for the expression where it was. An expression whose type is not known is
not offered.

**Where the `let` goes.** It goes before the whole statement, also when the
selection is in the condition of a loop or of an `else if`
([Q-when-code-runs]). Code that is not in braces has no line to put it on, so
braces are added. This is the case for a `match` arm, a branch of an `if`, the
body of a loop, and a function body written with `=`. The `;` after a branch or a
loop body whose value is not used goes inside them.

```diff
-  Option::Some(ml) => ml * 2 + 1,
+  Option::Some(ml) => { let value: i64 = ml * 2; value + 1 },
```

**The name must be free in the whole function**, not only visible at that place.
Kirby does not let a function declare a name twice, even in an inner block, so a
`value` declared further down is a clash too. The names come from the
declarations in the type tables, and the top level ones from the saved scopes of
the [Completion Proposal].

The name is guessed from the code ([Q-new-name]). The first of these that gives
a name is used:

| The selected code | Name | Example |
| ----------------- | ---- | ------- |
| is an argument of a call | the parameter's name | `charge(price * cups)` with `fun charge(amount: i64)` gives `amount` |
| is a call | the function's or method's name | `order.total()` gives `total` |
| has a struct or enum type | the type's name, in the style of a variable | a `LineItem` gives `line_item` |
| reads a field | the field's name | `menu.price` gives `price` |
| is anything else | `value` | `price * cups` gives `value` |

A call named `new` is skipped, so `Order.new(item)` takes the type's name. A
taken name gets a number: `value2`. A call of a function by its plain name
always gets one, as in `order_number2`, because a variable can't have the name of
the function that its own value calls. After the edit, the editor opens a rename box
on the new name, so a wrong guess is fixed by typing over it. The same is done
for an extracted function. The server sends the command `kirby.renameAt` with the
edit, and the VS Code extension opens the box. The command is only sent to an
editor that asks for it.

#### Part 3: Extract a function

<!-- [Part 3]: #part-3-extract-a-function -->

**Solves:** moving lines into a function by hand.

The selected statements become a new function, written after the one they were
in. In an `impl` it is a private method of the same `impl`, so that it can use
the type's private members and type parameters. The function is named `extracted`
([Q-new-name]), with a number when that is taken. For a method, only a member of
the type with that name takes it. The types come from the type tables.

| In the selection | In the new function |
| ---------------- | ------------------- |
| A variable declared before it | A parameter |
| A variable declared in it and used after it | Returned |
| A variable declared before it, assigned in it and used after it, or by the next pass of a loop around it | A parameter, returned and assigned at the call: `total = extracted(total, cups);` |
| `self` | The method takes `self` and is called as `self.extracted()`. Without it, a method is static and called as `Self.extracted()` |
| The value of the block it ends | Returned, and the call is the value. A value of type `unit` is treated as a statement |
| A type parameter of the function | Copied, with its bounds |

From the `impl` of a trait, the method goes in a new `impl` of the type itself:
`impl Shelf[Item]` for `impl[Item: Display] Display for Shelf[Item]`. An `impl` of
a type can't declare a bound, so lines that need the `Display` there are not
offered.

Several returned values are returned as a tuple. A tuple can't be assigned to
variables that exist already, so those are assigned one by one:

```kirby
let (new_total, tip) = extracted(price, cups, total);
total = new_total;
```

A field that is changed needs nothing, because a struct is shared and not copied.

The text of the selection is moved as it is, so its comments stay. Its
indentation is changed to fit, except inside a string that spans lines.

It is not offered for a selection:

- that is not one or more whole statements of one block,
- with a `return`, unless it always returns, or ends where the function does
  ([Q-return]). The call is then `return extracted(cups);`,
- with a `break` or `continue` of a loop outside it,
- when a variable it takes or gives back is used by a lambda and is assigned. The
  lambda shares the variable, and a parameter is a copy,
- that gives a value and also assigns a variable needed afterwards,
- that gives a first value to a variable declared without one.

#### Part 4: Fill in what is missing

<!-- [Part 4]: #part-4-fill-in-what-is-missing -->

**Solves:** typing every field or variant.

In a struct literal, the missing fields are added. A field takes a visible
variable of the same name and type when there is one, written as the shorthand
`cups`, and otherwise `@panic("not filled in")` ([Q-placeholder]). It is not
offered when a missing field is private there, or for a top level variable, whose
value can't call a function.

In a `match`, an arm is added for each case that is not covered, with
`@panic("not filled in")` as its body. The type checker finds one missing case at
a time (`matchFindMissing` in `src/match_check.c`), so the case is added and the
check asked again until nothing is missing. When a case can only be covered by
`_`, as for numbers, a `_` arm is added. With no arms written, an enum or a bool
gets an arm for each of its values.

A `match` with no arms is a parse error. The check for missing cases runs for it
too, without adding an error. The parse error also hides other errors, such as a
missing `return`, which would look new once the arms are there. So the filled in
file is compared with the file with one `_` arm, and not with the file as it is.

A value of a variant is written as `_`, or as `ml: _` when it has a name. A
variant is written without type arguments, as `Option::None`. The checker's
message writes `Option[i64]::None`, which is not a valid pattern. A library's own
prefix is left out too.

## Impacts

### Existing Syntax Or Behavior

- **No language change.**
- **VS Code extension:** opens the rename box after an extraction.
- **The type tables** gain the missing cases of each `match`. `krb types` does not
  print them.

### Related Proposals

- [Completion Proposal] — Closed. This reads the scopes it saves.
- [Code Navigation Proposal] — Closed. This shares the check that rename makes before it
  answers.
- [Error Recovery Proposal] — Closed. Part 4 works on code that has errors.
- [Unimplemented Proposal] — its `???` is not used here ([Q-placeholder]).
- [Completion Extras Proposal] — its Part 2 suggests the same arms while typing.
- [Default In Place Proposal] — a struct literal that ends in `..` has no missing
  fields, so nothing should be offered for one. That is part of that proposal.

### Testing Plan

#### E2E Tests

Snapshot tests of `krb lsp` in `tests/lsp/`, one idea each. They cover what the
server sends. Each rule of an action has a unit test in
`unit/lsp_code_action.c`, which compares a program before and after the edit.

##### NEW: tests/lsp/extract_a_variable_from_a_sum.jsonl

A `didOpen` of a function that returns `price * cups + tip`, then a code action
request with `price * cups` selected, and the chosen edit.

###### Expected Outcome

`let value: i64 = price * cups;` before the statement, and `value` where the
selection was.

##### NEW: tests/lsp/fill_in_a_missing_struct_field.jsonl

A `didOpen` of the program in the [Problem Statement], then a code action inside
the braces.

###### Expected Outcome

`cups: @panic("not filled in")` is added.

##### NEW: tests/lsp/extract_lines_that_sometimes_return_is_not_offered.jsonl

A `didOpen` of a function that starts with `if (cups == 0) { return 0; }`, then a
code action request with that `if` selected.

###### Expected Outcome

No action to extract a function.

Also:

- **Actions:** only the kinds asked for; no action that adds an error; an action
  in a file that has another error.
- **Extract a variable (unit):** each row of the naming table in [Part 2]; a name taken
  before the place and one taken after it; spaces at the ends of the selection; a
  `match` arm, a branch and a function body without braces; no action on an
  expression that is assigned to or has type `unit`, a called name, or the `if`
  after an `else`.
- **Extract a function (unit):** each row of the table in [Part 3]; several returned
  values; lines that always return; comments and a string that spans lines; each
  selection that is not offered.
- **Fill in (unit):** a field from a variable, a private field, the arms of an enum, of
  a tuple of enums and of a number.

## Outcome

**Status:** Accepted

All four parts are built (kirbylang [PR #346]).

Built differently from the plan:

- Lines with a `return` are also offered when they end where the function does.
- A `match` with no arms is compared with a file that has a `_` arm.
- A new `impl` for a method from a trait's `impl` leaves out the bounds.

Extracting was tried on the programs in kirbylang's `tests/` and `examples/`, and
a sample of the changed programs was run. Their output only differed where the
order or the number of times that code runs changed ([Q-when-code-runs]), and in
stack traces and the numbers printed for lambdas.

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

### **Q:** What if extracting a variable changes when its code runs?

<!-- [Q-when-code-runs]: #q-what-if-extracting-a-variable-changes-when-its-code-runs -->

**Status:** Answered

#### Answer

2026-12-29: it is offered, and the writer decides whether it is right.

A `let` runs once, at its line. The code it was taken from may run many times or
not at all. This loop stops at 3:

```kirby
while (cups < 3) { cups = cups + 1; }
```

After extracting `cups < 3` it never stops, because `value` keeps its first
answer:

```kirby
let value: bool = cups < 3;
while (value) { cups = cups + 1; }
```

The right side of `&&`, `||` and `??` is the same. In
`@list_len(cups) > 0 && cups[0] > 1`, extracting `cups[0] > 1` reads the first
item before the length is checked. The file still compiles, so the check of
[Part 1] does not find either.

rust-analyzer does the same for `while` and `&&` ([extract_variable.rs][ra-variable]),
which was checked by running it. gopls puts the variable before a `for` too, from
reading [its source][gopls-extract].

Not chosen: not offering it in these places; and moving a loop's condition into
its body, which rewrites much more than was selected.

### **Q:** Does an extracted variable get a written type?

<!-- [Q-written-type]: #q-does-an-extracted-variable-get-a-written-type -->

**Status:** Answered

#### Answer

2026-12-29: always. Leaving it out where it is not needed can come later.

Kirby gives some expressions a type from where they are used. In `price * 2`,
where `price` is an `f64`, the `2` is an `f64`. In `let value = 2;` it is an
`i64`, and `price * value` is an error. `Option::None` and `[]` can't be given to
a `let` without a type at all.

rust-analyzer and gopls write no type for a variable.

### **Q:** Which selections can be extracted into a variable?

<!-- [Q-selection]: #q-which-selections-can-be-extracted-into-a-variable -->

**Status:** Answered

#### Answer

2026-12-29: one whole expression, ignoring spaces at the ends, as gopls does.

`price + cups + tip` is `(price + cups) + tip` to the parser. So `price + cups`
can be extracted, and `cups + tip` can't. gopls gives the same answers, which was
checked by running [`canExtractVariable`][gopls-extract] on this sum.

Not chosen:

- Widening the selection, as rust-analyzer does. It extracts the whole sum when
  `cups + tip` is selected, and works from a cursor with nothing selected.
- Taking any run of values joined by the same `+`, `*`, `&&` or `||`. This can be
  added later without changing the rest.

### **Q:** Can lines with a `return` be extracted into a function?

<!-- [Q-return]: #q-can-lines-with-a-return-be-extracted-into-a-function -->

**Status:** Answered

#### Answer

2026-12-29: only when the selection always returns. The call becomes
`return extracted(cups);`. Lines that only sometimes return can come later.

2026-12-30: also when the selection ends where the function does. Nothing is left
to run after it, so leaving the new function early does the same.

In the new function, `return` leaves that function and not the one it came from.
For lines that only sometimes return, the new function has to say whether it did.
rust-analyzer returns an `Option` ([extract_function.rs][ra-function]) and gopls
an extra `bool`, and both test it after the call.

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
[Problem Statement]: #problem-statement
[Part 1]: #part-1-code-actions
[Part 2]: #part-2-extract-a-variable
[Part 3]: #part-3-extract-a-function
[Part 4]: #part-4-fill-in-what-is-missing
[Q-placeholder]: #q-what-is-written-for-a-value-that-cannot-be-guessed
[Q-new-name]: #q-how-is-the-new-variable-or-function-named
[Q-when-code-runs]: #q-what-if-extracting-a-variable-changes-when-its-code-runs
[Q-written-type]: #q-does-an-extracted-variable-get-a-written-type
[Q-selection]: #q-which-selections-can-be-extracted-into-a-variable
[Q-return]: #q-can-lines-with-a-return-be-extracted-into-a-function

<!-- Other languages -->

[todo]: https://doc.rust-lang.org/std/macro.todo.html
[gopls-fill]: https://go.googlesource.com/tools/+/74a6bbb3463be9c30a133a80d4e5bbdbd0b6ee2c%5E%21/
[ra-variable]: https://github.com/rust-lang/rust-analyzer/blob/fbe7817207cf3e3163db4a1255bd5fad30cf91bd/crates/ide-assists/src/handlers/extract_variable.rs
[ra-function]: https://github.com/rust-lang/rust-analyzer/blob/fbe7817207cf3e3163db4a1255bd5fad30cf91bd/crates/ide-assists/src/handlers/extract_function.rs
[gopls-extract]: https://github.com/golang/tools/blob/2a74ffd7465898522ffb205c5a2b135fd9867bd7/gopls/internal/golang/extract.go
[suggest-name]: https://rust-lang.github.io/rust-analyzer/src/ide_db/syntax_helpers/suggest_name.rs.html

<!-- Outside links -->

[PR #346]: https://github.com/kirbylang/kirbylang/pull/346

<!-- Related proposals -->

[Completion Proposal]: ../completion/PROPOSAL.md
[Code Navigation Proposal]: ../code-navigation/PROPOSAL.md
[Error Recovery Proposal]: ../error-recovery/PROPOSAL.md
[Unimplemented Proposal]: ../unimplemented/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Completion Extras Proposal]: ../completion-extras/PROPOSAL.md
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
