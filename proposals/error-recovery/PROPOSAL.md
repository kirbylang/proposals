---
status: Closed
category: feature
created: 2026-12-23
from_commit: 10627360
---

# Proposal: Error Recovery

While someone types, a file usually does not parse. Before this proposal, one
parse error meant there was no type information for the whole file, so hover and
go to definition answered nothing.

This proposal makes the front end keep working on a broken file. The parser
always builds a complete tree, marks the places where text is missing, and keeps
the code around them. The type checker then runs on that tree and says nothing
about the missing parts.

It has three parts, built in this order:

1. [Parse holes][Part 1]: the tree is always complete.
2. [Parser recovery][Part 2]: an unfinished line damages only itself.
3. [Checking broken code][Part 3]: the language server type checks a file with
   parse errors.

This was Part 8 of the [Type Info Proposal].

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

This describes Kirby before this proposal. Everything below was run on
`b35c750f`.

### A broken file has no types

`compileSource` (`src/compile_source.c`) runs the name pass, the top level check
and the type checker only when the parser reported no error:

```c
if (!hadError && typecheck) {
```

So one unfinished line turns off hover, go to definition and every type error in
the file.

### The tree has missing pieces

Where an expression or a literal pattern is missing, the parser returns `NULL`.
`krb parse` shows it as `<null>`:

```kirby
fun main(): unit {
  let total = 1 +
  let after = 2;
}
```

```
[main.krb:3:3] Error at 'let': Expect expression.
(fun main () : unit (block (let total (+ 1 <null>)) (let after 2)))
```

Some gaps cannot be seen at all. `let b =` prints as `(let b)`, and `return`
with a missing value prints as `(return)`, the same as `return;`.

The type checker is never given such a tree. With the three `!hadError` checks
removed in a test copy, one line was cut short in each of many test programs.
427 of the 3,924 runs crashed. 304 of them were in `typchkEnterExpr`, which
reads the span of the node it is given.

### The checker reports mistakes that are not there

In the same test copy, `tea.` also reports
`Tea has no field or method ''.`, because the checker looks up the empty name.

### A broken library turns off the program's checks

When a library in `libs` does not load, the language server shows the parse
errors of the open document and nothing else about it.

## Proposed Changes

Four rules hold after all three parts:

1. The parser always builds a complete tree.
2. Damage stays local. Text that is not part of the broken line is kept. An
   unclosed string is the exception ([Q-string]).
3. The checker treats a hole as unknown. It may report errors that follow from
   the missing text, as they are true of the file as written
   ([Q-follow-on]).
4. A file with an error is never compiled or run.

### Goals and Non Goals

What this proposal covers:

- A tree with no missing pieces for any input.
- Keeping the declarations around an unfinished line.
- Type errors, hover and go to definition in the language server while the file
  has a parse error.

The following is not covered here:

- **Completion.** It needs this proposal, and is the [Completion Proposal].
- **The `krb` command line.** `krb run`, `krb compile` and `krb types` stop at
  parse errors as they do today ([Q-command-line]).
- **Better parse error messages**, other than the one about strings in
  [Part 2]. Other messages change only where the parser now stops at a
  different token.
- **Changing how strings are written**, such as requiring `"..."` to close on
  its line ([Q-string]).
- **A tree that keeps every byte of the source**, with comments and spaces. The
  [Formatter Proposal] decides whether it needs one.
- **Parsing only what changed.** The whole file is parsed each time.

### Implementation Plan

#### Part 1: Parse holes

<!-- [Part 1]: #part-1-parse-holes -->

**Solves:** the missing pieces in the tree, and the crashes from reading them.

Built: where the parser has no expression, type or pattern to give, it gives a
`NODE_ERROR` node ([Q-hole-shape]). A missing name is a name of no characters,
placed after the last token read. `krb parse` prints both as `<missing>`. A
child that the writer may leave out, such as an `else` branch, stays `NULL`.

#### Part 2: Parser recovery

<!-- [Part 2]: #part-2-parser-recovery -->

**Solves:** the code lost next to an error.

Built:

- A token that cannot start an expression stays where it is, for the code around
  it.
- Every loop over statements, declarations, members or match arms skips a token
  that nothing read, so the parser always moves on.
- The shape of a half written line is kept. `tea.` is a field read of `tea` with
  an empty name.
- A line that stops early takes less of what follows. A name at the start of a
  new line can be where reading carries on.
- A `match` arm with nothing after its `=>` leaves the next arm alone, and a
  missing `,` between parameter lines keeps the function whole.
- A missing `}` is guessed at ([Q-missing-brace]).
- The language server shows a document's parse errors when a library does not
  load ([Q-broken-library]).
- An unclosed string is not recovered, because strings may span lines
  ([Q-string]). A parse error on the line where a string that spans lines closes
  gets a second sentence:

```
A string starting on line 2 ends here.
```

None of 3,924 test programs with one line cut short loses a later function or
type.

#### Part 3: Checking broken code

<!-- [Part 3]: #part-3-checking-broken-code -->

**Solves:** no types while the file is broken.

Built: the language server runs the name pass, the top level check and the type
checker on a file with parse errors. A hole has the unknown type, which fits
every other type ([Q-silence]). It is never written by a user. Hover shows it as
`_`.

The checker leaves out these errors:

- an error about a construct that did not parse in full, such as the number of
  items in a list that was never closed,
- an error about a name that is missing, or a type that is unknown,
- after any parse error, the top level rule for a statement at the top level,
  which may belong inside a body, and any undefined name in it. With braces that
  do not balance, this covers a variable too,
- an undetermined type of a string placeholder, anywhere in a file with a parse
  error.

Type errors in a statement left at the top level are still reported.

An unfinished statement has its other mistakes reported, such as the wrong
argument in `price("tea") +` ([Q-unfinished]).

A member name that is missing, after `.` or `::`, does not count as damage to
what is around it, so a mismatch there is still reported.

A declaration whose name is missing is given one that cannot be written, so its
body is checked like any other. That covers a nameless variant and the methods of
an `impl` with no type name. A later use of the name the writer meant to type
is reported as undefined ([Q-lost-name]).

A method left at its name, with no `(`, is taken to be an instance method.

A `let` or `var` whose value did not parse can have taken the next line as its
value, so a use of its name there is not reported as undefined. A function whose
signature did not parse does not report that the type of a returned value can't
be told.

When a library does not load, the server only parses the open document
([Q-broken-library]).

Mistakes in the values given to an unknown struct or field are reported, in any
file ([Q-parsing-files]).

Other errors that follow from missing text are reported beside the parse errors
([Q-follow-on]). For example, while the type in `type Stock = Result[i64` is
being typed, the checker reports `'Result' takes 2 type argument(s), got 1.`,
and `Unknown type.` where `Stock` is used.

The crash test of this part cuts a test program short at every character and
checks each with the type checker.

## Impacts

### Existing Syntax Or Behavior

- **No language change.**
- **More errors in a file that parses:** mistakes in the values given to an
  unknown struct or field are reported. On 54,295 test programs that were
  altered and still parse, the results otherwise differ from `main` only where
  `main` crashes.
- **Errors for a broken file:** the language server shows type errors beside
  parse errors.
- **`krb parse`** prints `<missing>` where it used to print `<null>`.

### Related Proposals

- [Type Info Proposal] — depends on it. This was its Part 8. The tables are what
  a broken file gets from [Part 3].
- [Language Server Proposal] — answers [Q-parse-errors] there, which is that
  hover and go to definition should work on a broken file.
- [Completion Proposal] — Closed. It depends on this one. A half typed name is an empty name in
  the tree.
- [Formatter Proposal] and [Linter Proposal] — both walk the tree. They do not
  run on a file with a parse error, so they never see a hole.

### Testing Plan

#### E2E Tests

The recovery that is built is covered by `tests/parse/recovery/` and
`tests/lsp/a_broken_library_*`.

##### tests/parse/recovery/missing_value_is_marked_in_the_tree.krb

```kirby
fun main(): unit {
  let total =
  let after = 2;
}
```

###### Expected Outcome

One error. `total` has `<missing>` as its value.

##### tests/parse/recovery/missing_return_value_is_marked_in_the_tree.krb

```kirby
fun price(): i64 {
  return
}
```

###### Expected Outcome

One error. The `return` has `<missing>` as its value.

##### tests/parse/recovery/missing_literal_pattern_is_marked_in_the_tree.krb

```kirby
fun main(): unit {
  match (1) { - => 1 }
}
```

###### Expected Outcome

One error. The arm's pattern is `<missing>`.

##### tests/lsp/a_broken_line_does_not_hide_other_type_errors.jsonl

A `didOpen` of this file:

```kirby
fun main(): unit {
  let total = 1 +
  let after: string = 2;
}
```

###### Expected Outcome

Two diagnostics, both on `after`'s line: the parse error for the value missing
from `total`, reported at the `let` that follows, and the type error on the value
of `after`.

##### tests/lsp/hover_on_a_file_that_does_not_parse.jsonl

A `didOpen` of this file, then a hover on `after`:

```kirby
fun main(): unit {
  let total = 1 +
  let after = 2;
  @println(after);
}
```

###### Expected Outcome

The hover answers `after: i64`.

##### tests/parse/recovery/unclosed_string_names_the_line_it_started_on.krb

```kirby
fun main(): unit {
  let label = "tea;
  @println("ok");
}
```

###### Expected Outcome

The error on line 3 also says `A string starting on line 2 ends here.`

##### tests/lsp/a_nameless_let_leaves_later_uses_undefined.jsonl

A `didOpen` of this file:

```kirby
fun main(): unit {
  let = 5;
  @println(price);
}
```

###### Expected Outcome

Two diagnostics: `Expect variable name.` and `Undefined variable 'price'.`

##### tests/lsp/a_wrong_argument_in_an_unfinished_sum_is_reported.jsonl

A `didOpen` of this file:

```kirby
fun price(cups: i64): i64 = cups;
fun main(): unit {
  let total: i64 = price("tea") +
}
```

###### Expected Outcome

Two diagnostics: `Expect expression.` and the wrong type of the argument to
`price`.

##### tests/lsp/an_undefined_name_in_an_unfinished_sum_is_reported.jsonl

A `didOpen` of this file:

```kirby
fun main(): unit {
  let total: i64 = tea_price +
}
```

###### Expected Outcome

Two diagnostics: `Expect expression.` and `Undefined variable 'tea_price'.`

#### Unit Tests

- The test of [Part 1] that no printed tree holds `<null>`, in `unit/parser.c`.
- The crash test of [Part 3], which also runs the type checker.
- The walk in `unit/type_info.c` that looks for an entry for every expression
  runs on a broken program too, and skips holes.

## Outcome

**Status:** Accepted

All three parts are built (kirbylang [PR #322], [PR #323], [PR #324],
[PR #325], [PR #326]).

Rule 3 changed. It said the checker reports nothing that only a hole causes. It
now allows errors that follow from the missing text ([Q-follow-on]).

## Questions

### **Q:** Is a hole a node, or a `NULL` that every walker checks?

<!-- [Q-hole-shape]: #q-is-a-hole-a-node-or-a-null-that-every-walker-checks -->

**Status:** Answered

- **(a) A node**, such as `NODE_ERROR`. It has a place, so an editor can ask what
  is at the cursor. A walker that forgets it reaches its `default` case instead
  of reading through `NULL`. rust-analyzer does this with `Expr::Missing`
  ([Q-partial] in the [Type Info Proposal]).
- **(b) Keep `NULL`** and add a check wherever a child is read. No new node, but
  one missed check is a crash.

#### Answer

(a) (2026-12-24).

### **Q:** How does the checker stay quiet about a hole?

<!-- [Q-silence]: #q-how-does-the-checker-stay-quiet-about-a-hole -->

**Status:** Answered

- **(a) A type for "unknown"** that fits every other type, so no comparison with
  it fails. One rule covers operators, calls and returns. It is a new kind of
  type that every `switch` over types has to handle.
- **(b) Give no type and return early**, as the checker does today after an
  error. No new kind of type, but each place has to know not to report, and one
  that is missed shows a false error.
- **(c) Skip every statement that holds a hole.** The least work. Hover stops
  working on the line being typed, which completion needs.

#### Answer

(a) (2026-12-24). The unknown type is internal to the checker. It cannot be
written in a program, so `let total: unknown = 1;` keeps reporting
`Unknown type.`. The checker makes it only where an error has already been
reported, as rustc does with its error type ([rustc dev guide][rustc-ty]).

### **Q:** What happens to a declaration with no name?

<!-- [Q-lost-name]: #q-what-happens-to-a-declaration-with-no-name -->

**Status:** Answered

`let = 5;` today reports `Expect variable name.` A later use of the name the
writer meant to type would be undefined.

- **(a) Keep the declaration with a hole for its name, and report undefined
  names as usual.** Simple. A rename in progress shows errors at the old uses,
  which are true.
- **(b) Report no undefined names inside a block that holds such a
  declaration.** Fewer errors, and some real ones are hidden.

#### Answer

(a) (2026-12-24). The parser cannot know which name the writer meant to type,
so a later use of that name is reported like any other undefined name.

### **Q:** Where does a string with no closing quote end?

<!-- [Q-string]: #q-where-does-a-string-with-no-closing-quote-end -->

**Status:** Answered

Strings may span lines, so the scanner cannot end every string at the end of its
line. When a later string exists, the open quote pairs with it, and no rule of
the scanner can tell that this was a mistake.

- **(a) End at the end of the line when no closing quote follows.** Helps only
  the last string of a file. Changes no program that works today.
- **(b) Strings may not span lines.** Recovers every time. Breaks programs that
  use them.
- **(c) Leave it.** The rest of the file is lost until the quote is closed.
  The VS Code extension types the closing quote for the writer
  (`vsc/language-configuration.json`).
- **(d) Keep the rule and improve the message.** A parse error right after a
  string that spans lines also says which line that string started on.

Other languages, each run on a file with an unclosed quote followed by a later
string:

| Language              | Can `"..."` span lines? | Where the error points          |
| --------------------- | ----------------------- | ------------------------------- |
| Go 1.27, gcc 13, clang 18, Java 21, Python 3.13, Node 22 | No | The line with the mistake |
| Rust 1.97, Ruby 3.3   | Yes                     | A later line                    |

#### Answer

(d) (2026-12-24). Strings still span lines.

### **Q:** Does the `krb` command line check broken files too?

<!-- [Q-command-line]: #q-does-the-krb-command-line-check-broken-files-too -->

**Status:** Answered

- **(a) Only the language server.** No change to the output of `krb run` and
  `krb compile`, and their tests.
- **(b) Every command.** A terminal user sees parse and type errors in one run.
  Many error snapshots change.

#### Answer

(a) (2026-12-23).

### **Q:** Where does a missing closing brace belong?

<!-- [Q-missing-brace]: #q-where-does-a-missing-closing-brace-belong -->

**Status:** Answered

- **(a) Use indentation, only when the braces of a file do not balance.** A
  declaration indented no further than the line that opened a body ends that
  body. It guesses wrong when the code is badly indented, and only in a file
  that already fails to parse.
- **(b) Do not guess.** Declarations after the unclosed body stay inside it.

#### Answer

(a) (2026-12-26, [PR #323] and `98166e84`). It applies to `struct`, `enum`, `impl`,
`trait`, `type`, `pub` and a named `fun` that start a line.

### **Q:** What does the server check when a library does not parse?

<!-- [Q-broken-library]: #q-what-does-the-server-check-when-a-library-does-not-parse -->

**Status:** Answered

- **(a) Only the syntax of the open document.** Nothing false is reported. Type
  errors and hover stay off until the library parses.
- **(b) Check the broken library with its holes, then the document.** Hover and
  type errors keep working. It needs [Part 3] first.

#### Answer

(a) (2026-12-26, [PR #324]). Whether to move to (b) once [Part 3] is built can be
decided then.

### **Q:** Are mistakes inside an unknown struct reported?

<!-- [Q-parsing-files]: #q-are-mistakes-inside-an-unknown-struct-reported -->

**Status:** Answered

- **(a) Leave them out.** Mistakes show up once the name is fixed.
- **(b) Report the real mistakes.** More errors sooner. Errors that only ask for
  a type the unknown struct or field would have given are left out.

#### Answer

(b) (2026-12-27). rustc, TypeScript, Pyright, Go and javac all report a mistake
inside a value given to an unknown name, as Kirby does for the arguments of an
unknown function.

### **Q:** Are errors that follow from missing text reported?

<!-- [Q-follow-on]: #q-are-errors-that-follow-from-missing-text-reported -->

**Status:** Answered

A line that is half typed can cause errors elsewhere in the file. After
`impl Poi`, a call to a method of `Point` reports that `Point` has no such
method.

- **(a) Report them.** Each one is true of the file as written, and shows what
  the unfinished text affects. There are more errors to read while typing.
- **(b) Leave out every error that missing text could cause**, such as a name
  that is not found. Less to read, but a real mistake of that kind shows only
  once the file parses.

#### Answer

(a) (2026-12-27). The extra errors are useful information. The errors left out
are listed in [Part 3].

### **Q:** Are other mistakes in an unfinished statement reported?

<!-- [Q-unfinished]: #q-are-other-mistakes-in-an-unfinished-statement-reported -->

**Status:** Answered

In `price("tea") +` the line is unfinished, and the argument is already wrong.

- **(a) Report only the parse error.** javac, rustc, mypy and pyright did this
  when run on such a line.
- **(b) Report the mistake too.** The TypeScript server, rust-analyzer, clangd
  and Go's type checker did this. What depends on the missing text, such as the
  type of the sum, is still not reported.

#### Answer

(b) (2026-12-27), to match most editor tools.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Tree**: What the parser builds from the source text (`AstNode` in
  `src/ast.h`).
- **Hole**: A place in the tree where text is missing.
- **Recovery**: What the parser does after an error so it can carry on.
- **Unknown type**: A type the checker gives to a hole. It fits every other
  type.
- **Name pass**: `namespacesApply`, which gives a library's names their prefix
  and finds undefined names.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Problem Statement]: #problem-statement
[Part 1]: #part-1-parse-holes
[Part 2]: #part-2-parser-recovery
[Part 3]: #part-3-checking-broken-code
[Q-hole-shape]: #q-is-a-hole-a-node-or-a-null-that-every-walker-checks
[Q-silence]: #q-how-does-the-checker-stay-quiet-about-a-hole
[Q-lost-name]: #q-what-happens-to-a-declaration-with-no-name
[Q-string]: #q-where-does-a-string-with-no-closing-quote-end
[Q-command-line]: #q-does-the-krb-command-line-check-broken-files-too
[Q-missing-brace]: #q-where-does-a-missing-closing-brace-belong
[Q-broken-library]: #q-what-does-the-server-check-when-a-library-does-not-parse
[Q-parsing-files]: #q-are-mistakes-inside-an-unknown-struct-reported
[Q-follow-on]: #q-are-errors-that-follow-from-missing-text-reported
[Q-unfinished]: #q-are-other-mistakes-in-an-unfinished-statement-reported

<!-- Outside links -->

[PR #322]: https://github.com/kirbylang/kirbylang/pull/322
[PR #323]: https://github.com/kirbylang/kirbylang/pull/323
[PR #324]: https://github.com/kirbylang/kirbylang/pull/324
[PR #325]: https://github.com/kirbylang/kirbylang/pull/325
[PR #326]: https://github.com/kirbylang/kirbylang/pull/326
[rustc-ty]: https://rustc-dev-guide.rust-lang.org/ty.html

<!-- Related proposals -->

[Type Info Proposal]: ../type-info/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Completion Proposal]: ../completion/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Q-parse-errors]: ../language-server/PROPOSAL.md#q-what-does-the-server-show-while-the-file-does-not-parse
[Q-partial]: ../type-info/PROPOSAL.md#q-does-the-checker-keep-going-past-a-parse-error
