---
status: Draft
category: feature
created: 2026-12-23
from_commit: e812a39b
---

# Proposal: Error Recovery

While someone types, a file usually does not parse. Today one parse error means
there is no type information for the whole file, so hover and go to definition
answer nothing. The parser can also lose the code around an unfinished line.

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

Everything below was run on `e812a39b`.

### A broken file has no types

`compileSource` (`src/compile_source.c`) runs the name pass, the top level check
and the type checker only when the parser reported no error:

```c
if (!hadError && typecheck) {
```

So one unfinished line turns off hover, go to definition and every type error in
the file.

### The tree has missing pieces

Where an expression is missing, the parser leaves a `NULL` pointer. `krb parse`
shows it as `<null>`:

```kirby
fun main(): unit {
  let total = 1 +
  let after = 2;
  @println(after);
}
```

```
[main.krb:3:3] Error at 'let': Expect expression.
(fun main () : unit (block (let total (+ 1 <null>)) (call @println after)))
```

The type checker was never given such a tree. With the three `!hadError` checks
removed in a test copy, one line was cut short in each of many test programs.
144 of the 1,006 runs crashed. Two of the crashes, looked at in a debugger, read
a `NULL` node in `typchkInferBinary` and in `typchkEndsInBareVariant`.

### Code next to the error is lost

In the example above, `let after = 2;` is gone from the tree. `parse_precedence`
takes the next token before it knows whether that token can start an expression,
so the `let` is used up:

```c
advance(parser);

PrefixParseFn prefixRule = get_rule(parser->previous.type)->prefix;

if (prefixRule == NULL) {
  parse_error(parser, "Expect expression.");
  return NULL;
}
```

The same happens to a closing brace. Here `b` ends up inside `a`:

```kirby
fun a(n: i64): unit {
  let x = n /
}
fun b(): unit {}
```

```
[main.krb:3:1] Error at '}': Expect expression.
[main.krb:5:1] Error at end: Expect '}' after block.
(fun a (n : i64) : unit (block (let x (/ n <null>)) (fun b () : unit (block))))
```

`self.` at the end of a method does the same to the method's `}`, and the next
method disappears.

| Unfinished line, followed by `let after = 2;`                              | Is `after` kept? |
| -------------------------------------------------------------------------- | ---------------- |
| `let b = 1 +`, `let b =`, `brew(`, `Tea { grams:`, `if (tea.`              | No               |
| An unterminated string                                                     | No, nor anything else after it |
| `tea.`, `brew(tea`, an open `(` or `[`, a missing `;`, `Option::`, a match arm with no value, an open `if` block | Yes              |

### A lost declaration makes errors that are not real

In the same test copy, the checker reports the loss as a mistake of the writer:

```
[main.krb:3:3] Error at 'let': Expect expression.
[main.krb:4:12] Error at 'after': Undefined variable 'after'.
```

A missing piece can also reach the checker as a name. `tea.` reported
`Can't access '..' on a i64.`.

## Proposed Changes

Four rules hold after all three parts:

1. The parser always builds a complete tree.
2. Damage stays local. Text that is not part of the broken line is kept. An
   unclosed string is the exception ([Q-string]).
3. The checker treats a hole as unknown and reports nothing that only the hole
   causes.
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

**Solves:** the missing pieces in the tree, and the crashes they cause.

Where the parser has no expression, type or pattern to give, it should build a
hole: a node that says text is missing here, with the place it was expected
([Q-hole-shape]). No list or field of a node should hold `NULL` to mean
"missing".

Every walk over the tree then handles one new case: `ast.c`, `namespaces.c`,
`top_level.c`, `definite_assignment.c`, `typecheck.c` and `compiler.c`. The
compiler never sees a hole, because a file with an error is not compiled, so its
case is an assert. `krb parse` prints a hole where it prints `<null>` today, so
those snapshots change.

This part changes nothing for a file that parses.

#### Part 2: Parser recovery

<!-- [Part 2]: #part-2-parser-recovery -->

**Solves:** the code lost next to an error.

- **A token that cannot start what is expected stays where it is.** The parser
  reports the error, builds a hole, and leaves the `let` or `}` for whoever can
  use it.
- **Some tokens always end the broken part.** `synchronize` already stops before
  `let`, `fun`, `}` and the other words that start a statement or a
  declaration. The places that read a name or a list should stop at the same
  tokens.
- **The shape of a half written line is kept.** `tea.` should be a field read
  of `tea` with a hole for the name, and `if (tea.` an `if` with that condition.
  The hole for a name must not be a name the checker looks up.
- **An unclosed string is not recovered.** Strings may span lines, so the
  scanner cannot tell where the writer meant to close it ([Q-string]). Instead,
  a parse error on the line where a string that spans lines closes gets a second
  sentence:

  ```
  A string starting on line 2 ends here.
  ```

#### Part 3: Checking broken code

<!-- [Part 3]: #part-3-checking-broken-code -->

**Solves:** no types while the file is broken.

The language server should run the name pass, the top level check and the type
checker on a file with parse errors. A hole has the unknown type, which fits every
other type, so nothing that only follows from a hole is reported ([Q-silence]).
Every `switch` over kinds of type handles it. It is never written by a user.
This includes:

- an operator, a call or a `match` with a hole inside,
- "not all paths return a value" and other checks of a whole body that has a
  hole.

A declaration whose name is missing keeps a hole for its name. A later use of
the name the writer meant to type is reported as undefined ([Q-lost-name]).

The parse errors and the type errors of the parts that did parse are then shown
together. Hover and go to definition answer from the same run.

Names inside a struct literal of an unknown struct, or inside an unknown field,
have no entry today. A half typed struct name makes this common, so they should
be checked and recorded.

The crash test of this part cuts test programs short at many places and checks
each with the type checker. None may crash.

## Impacts

### Existing Syntax Or Behavior

- **No language change.** A file that parses behaves as it does today.
- **Errors for a broken file** can change. The parser no longer uses up the
  token it rejected, so later messages in the same file can differ. The language
  server also shows type errors beside parse errors.
- **`krb parse`** prints holes in place of `<null>`.

### Related Proposals

- [Type Info Proposal] — depends on it. This was its Part 8. The tables are what
  a broken file gets from [Part 3].
- [Language Server Proposal] — answers [Q-parse-errors] there, which is that
  hover and go to definition should work on a broken file.
- [Formatter Proposal] and [Linter Proposal] — both walk the tree. They do not
  run on a file with a parse error, so they never see a hole.

### Testing Plan

#### E2E Tests

##### NEW: tests/parse/recovery/unfinished_sum_keeps_the_next_declaration.krb

```kirby
fun main(): unit {
  let total = 1 +
  let after = 2;
  @println(after);
}
```

###### Expected Outcome

One error, `Expect expression.` at `let`. The tree has `total` with a hole, then
`after`, then the print.

##### NEW: tests/parse/recovery/unfinished_line_keeps_the_next_function.krb

```kirby
fun a(n: i64): unit {
  let x = n /
}
fun b(): unit {}
```

###### Expected Outcome

One error. `a` and `b` are both at the top of the tree.

##### NEW: tests/lsp/a_broken_line_does_not_hide_other_type_errors.jsonl

A `didOpen` of this file:

```kirby
fun main(): unit {
  let total = 1 +
  let after: string = 2;
}
```

###### Expected Outcome

Two diagnostics: the parse error on `total`'s line, and the type error on
`after`'s line. Nothing is reported about `total`.

##### NEW: tests/lsp/hover_on_a_file_that_does_not_parse.jsonl

A `didOpen` of the first program above, then a hover on `after`.

###### Expected Outcome

The hover answers `after: i64`.

Each row of the table in the [Problem Statement] also gets a `tests/parse/`
test. The unterminated string row records that the rest of the file is still
lost.

##### NEW: tests/parse/recovery/unclosed_string_names_the_line_it_started_on.krb

```kirby
fun main(): unit {
  let label = "tea;
  @println("ok");
}
```

###### Expected Outcome

The error on line 3 also says `A string starting on line 2 ends here.`

##### NEW: tests/lsp/a_nameless_let_leaves_later_uses_undefined.jsonl

A `didOpen` of this file:

```kirby
fun main(): unit {
  let = 5;
  @println(price);
}
```

###### Expected Outcome

Two diagnostics: `Expect variable name.` and `Undefined variable 'price'.`

#### Unit Tests

- The crash test of [Part 3], in `unit/`.
- The walk in `unit/type_info.c` that looks for an entry for every expression
  runs on a broken program too, and skips holes.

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

<!-- Outside links -->

[rustc-ty]: https://rustc-dev-guide.rust-lang.org/ty.html

<!-- Related proposals -->

[Type Info Proposal]: ../type-info/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Completion Proposal]: ../completion/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Q-parse-errors]: ../language-server/PROPOSAL.md#q-what-does-the-server-show-while-the-file-does-not-parse
[Q-partial]: ../type-info/PROPOSAL.md#q-does-the-checker-keep-going-past-a-parse-error
