---
status: Draft # Draft | Closed
category: feature # epic | feature | tooling | experimental. See ROADMAP.md
created: 2026-12-05
from_commit: ee4518c2 # Commit kirbylang at time of proposal creation/update.
---

# Proposal: Pipeline operator `|>` with the `_` placeholder

Add a `|>` operator that takes the value on its left and uses it in an expression on its right, wherever that expression writes `_`. It lets a chain of steps be written top to bottom instead of inside out:

```kirby
@prompt("What's your name")
|> @println("Hello " + _);
```

This is the same as:

```kirby
{
  let name = @prompt("What's your name");
  @println("Hello " + name)
};
```

The design follows the [Hack-style pipe of the JavaScript proposal][tc39] (the right side is any expression, and a placeholder says where the value goes) and uses `_` as the placeholder. [Gleam's pipe][gleam] is the other inspiration. It is covered under [Prior Art](#prior-art).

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

Kirby code that runs several steps on one value has two shapes today, and each has a cost.

Nested calls read from the inside out. The first step is the one furthest to the right:

```kirby
@println("Hello " + @prompt("What's your name"));
```

Naming each step reads in order, but every step needs a name that is used once:

```kirby
let name = @prompt("What's your name");
@println("Hello " + name);
```

A pipe keeps the order of the second form without the throwaway names. It also reads well with methods (`"abc".len()`) and with free functions together, because the placeholder can go anywhere in the next step, not only at the front.

## Proposed Changes

### The syntax

```
left |> right
```

- `left` is any expression.
- `right` is any expression that uses `_` at least once. `_` means "the value of `left`".
- The value of the whole pipe is the value of `right`.

```kirby
fun double(n: i64): i64 { n * 2 }

fun main(): unit {
  3 |> double(_) |> @println(_);    // prints 6
  "abc" |> _.len() |> @println(_); // prints 3
  5 |> _ + _ * 2 |> @println(_);    // prints 15
}
```

Each of the three lines was checked by running the block it stands for (`{ let t = 3; { let u = double(t); @println(u) } };` and so on) on the current build. They print `6`, `3` and `15`.

### What it means

`left |> right` evaluates `left` once and keeps the value in a hidden variable. Then it evaluates `right`, and every `_` in `right` reads that variable. The hidden variable is gone when the pipe ends.

Because the value is kept, `left` runs once however many times `_` is written, and it runs before anything in `right`:

```kirby
read_line() |> _ + _;   // read_line is called once
```

`left |> right` stands for a block with one hidden `let`:

```kirby
{ let hidden = left; right-with-_-replaced-by-hidden }
```

That is how to explain it. It is not how it is built ([Q-nodes]).

### Precedence and grouping

`|>` binds more loosely than every other binary operator and more tightly than `=`. It groups from left to right.

| Written                   | Means                         |
| ------------------------- | ----------------------------- |
| `a \|> f(_) \|> g(_)`     | `(a \|> f(_)) \|> g(_)`       |
| `a + b \|> f(_)`          | `(a + b) \|> f(_)`            |
| `a \|> _ + 1 \|> _ * 2`   | `(a \|> _ + 1) \|> _ * 2`     |
| `a \|> _ ?? 0`            | `a \|> (_ ?? 0)`              |
| `x = a \|> f(_)`          | `x = (a \|> f(_))`            |

The right side stops at the next `|>`. Everything tighter than a pipe, including `and`, `or`, `&&`, `||` and `??`, is part of the right side. The precedence table in `src/parser.c` gets one new row between `PREC_ASSIGNMENT` and `PREC_OR`. Why the loosest place: [Q-precedence].

A pipe can break across lines anywhere a binary operator can, because a statement ends at `;` and not at the end of a line. Today `1` and `+ 2` on separate lines are one expression (verified), and `|>` behaves the same way.

### Where `_` means the placeholder

- `_` is the placeholder only inside the right side of a pipe. It is the value of the **closest** pipe whose right side it is written in.
- In the left side of a pipe, `_` still belongs to the pipe around it: `a |> f(_, _ |> g(_))` calls `f(a, g(a))`.
- Outside a pipe, `_` is an ordinary name, exactly as today. This is the same rule that [Q-wildcard] gave `_` in patterns.
- Inside a pattern, `_` is still the pattern's "ignore this". A pattern is not an expression. `pair |> { let (_, b) = _; b }` ignores the first item and reads the pair through the placeholder.
- A `match` arm's catch-all `_ =>` from the [Pattern Matching Proposal] is a pattern too, so `value |> match (_) { 1 => "one", _ => "other" }` is fine, since `match` is built.
- `_` in a pipe cannot be assigned: `a |> (_ = 3)` is an error.

### Errors

| Mistake                                      | Message (proposed)                                         |
| -------------------------------------------- | ---------------------------------------------------------- |
| The right side never writes `_`              | `The right side of '\|>' has to use '_'.`                  |
| `_` is assigned to                           | `'_' in a pipe can't be assigned to.`                      |
| `_` is used inside a `fun` in the right side | `'_' can't be used inside a function in a pipe.` ([Q-closures]) |
| A lone `\|`                                  | Unchanged. The scanner still rejects it                    |

The right side being checked first means `a |> f(b)` is not read as "call `f` with `a` first", as Gleam would. It is an error with a message that says what to do.

### Types

- `left` is checked on its own. It gets no expected type from the pipe ([Q-left-type]).
- `_` has the type of `left`. It may be any type, including `unit`.
- The pipe has the type of `right`. If the pipe has an expected type, as in `let n: u8 = ...`, `right` gets it, which is how a block gets it today.

```kirby
let n: u8 = 5u8 |> _ + 1; // fine
let n: u8 = 5 |> _ + 1;   // Expected u8, got i64.
```

The second line is an error because `5` is checked alone and is an `i64`, the same as the block `{ let t = 5; t + 1 }` is today (verified, the message is `Expected u8, got i64.`).

### Goals and Non Goals

What this proposal covers:

- The token `|>`, its precedence, and its grouping.
- The placeholder `_` on the right side, and the rules for where it is the placeholder.
- A type check and bytecode that run `left` once.
- Tests, the changelog, the book and VS Code highlighting.

The following is intentionally left out of scope for this proposal:

- **Putting the value in the first argument when `_` is not written** (`a |> f(b)` as `f(a, b)`), which is what Gleam does. One rule is easier to learn. This can be added later without breaking any program, because that code is an error today.
- **Other placeholders and other pipe forms**, such as a pipe that skips on `None`, a pipe into a method (`a |> .len()`), or a pipe with `await`. Kirby has no `await`.
- **Partial application and function composition** (`f >> g`). A pipe is a way to write an expression, not a new kind of value.
- **Changing what `_` means in patterns, or reserving `_`.**
- **Formatting rules for long pipes.** They belong to the [Formatter Proposal].

### Implementation Plan

Each part is a patch that passes all tests on its own. They are in order.

#### Part 1: The token `|>`

Today `|` is only valid as the first half of `||` (`src/scanner.c`):

```c
case '|':
  return makeToken(scanner, match(scanner, '|') ? TOKEN_OR : TOKEN_ERROR);
```

The change adds the second possibility. `|>` and `||` cannot be mistaken for each other, and a program that writes `|>` today fails to compile, so nothing that works changes meaning.

```diff
 case '|':
-  return makeToken(scanner, match(scanner, '|') ? TOKEN_OR : TOKEN_ERROR);
+  if (match(scanner, '|'))
+    return makeToken(scanner, TOKEN_OR);
+  if (match(scanner, '>'))
+    return makeToken(scanner, TOKEN_PIPE_GREATER);
+  return makeToken(scanner, TOKEN_ERROR);
```

`TOKEN_PIPE_GREATER` is added to the "One or two character tokens" in `src/token.h`, and to `tokenTypeToString` in `src/token.c`. The parser has no rule for it yet, so a program that writes `|>` still fails to compile.

#### Part 2: Parse the pipe and the placeholder

The parser gets a precedence row, one infix rule, and two AST nodes:

```diff
 PREC_NONE,
 PREC_ASSIGNMENT, // =
+PREC_PIPE,       // |>
 PREC_OR,         // or || ??
```

```diff
+[TOKEN_PIPE_GREATER] = {NULL, pipe_, PREC_PIPE},
```

`pipe_` is like `or_` and `and_`. It has the left side, then parses the right side one level tighter so the right side stops at the next `|>`:

```c
static AstNode *pipe_(Parser *p, AstNode *left, bool canAssign) {
  (void)canAssign;

  // push a topic frame here
  AstNode *right = parse_precedence(p, PREC_OR);
  // pop it; if it was never used, report the missing '_'

  AstNode *node = astAlloc(NODE_PIPE, p->previous.line);
  node->as.pipe.left = left;
  node->as.pipe.right = right;
  return node;
}
```

New nodes, in `src/ast.h`:

- `NODE_PIPE`, with `left` and `right`.
- `NODE_TOPIC`, which has no data. It is what `_` becomes inside a right side.

The parser keeps a short stack of **topic frames**, one for each pipe whose right side it is in the middle of reading. A frame only holds "was `_` used?". `variable()` (`src/parser.c`), when it reads the name `_` and a frame is open, makes a `NODE_TOPIC` and marks the frame, instead of a `NODE_VARIABLE`. The left side is read before the frame is pushed, so a `_` there belongs to the outer pipe. A pattern is read by the pattern code, which never asks `variable()`, so `_` in a pattern is untouched. `NODE_TOPIC` takes the `canAssign` check the way `NODE_VARIABLE` does and fails with the message in the table above.

Doing it in the parser means that no later step has to find out which pipe a `_` belongs to.

`src/ast.c` prints the new nodes for `krb parse`: `NODE_TOPIC` as `_`, and `NODE_PIPE` as `(|> left right)`, in the same style as `(+ 1 2)`. The two nodes are also added to every `switch` over node kinds that has no `default`, as `NODE_PATTERN_WILDCARD` was.

#### Part 3: Type check

`typecheck.c` gets two cases:

- `NODE_PIPE`: check `left` with no expected type, push its type as the topic type, check `right` with the pipe's expected type, pop, and give the pipe the type of `right`.
- `NODE_TOPIC`: its type is the topic type on top of that stack.

The stack is needed because a nested pipe has a different `_`.

#### Part 4: Compile

`compiler.c` already has the pieces: a local no program can name (`addHiddenLocal`, used for destructuring) and a way to close a scope in expression position (`compileBlockExprClose`, which emits `OP_CLOSE_BLOCK_EXPR` to drop locals under the result). `NODE_PIPE` uses both:

1. `beginScope()`.
2. Compile `left`. Its value stays on the stack as the hidden local.
3. Compile `right`. Each `NODE_TOPIC` emits `OP_GET_LOCAL` for that slot. A nested pipe records its own slot, so the right one is read.
4. `compileBlockExprClose()`. It leaves the result of `right` on top and drops the hidden local.

There are no new opcodes.

Tests that already exist for locals in blocks (`tests/run/block_expressions/block_expression_locals_in_operand_positions.krb` and the others there) show the stack height is tracked in operand positions, such as the right side of `+`. The pipe tests repeat those positions.

A pipe at the top level of a file has no hidden local to use. See [Q-top-level].

#### Part 5: Docs and tooling

- `docs/CHANGELOG.md`: an entry under "Next".
- The book: a short chapter, using the example above.
- `vsc/syntaxes`: `|>` as an operator, and `_` highlighted as the placeholder inside a pipe. A TextMate grammar cannot always tell where the right side ends, so it may mark `_` everywhere it is a bare word. The wildcard in patterns already has its own scope (`variable.language.wildcard`), and the same scope is reasonable here.

## Prior Art

- **JavaScript, Hack-style pipe** ([proposal][tc39], stage 2). `value |> foo(%)`. The right side is any expression, and `%` is the placeholder. The right side must use it. The placeholder is only valid inside a pipe. It binds more loosely than all other binary operators. In JavaScript the placeholder can be used inside a nested closure, since its value never changes. The token for it (`%`) is still being decided there. This proposal copies all of the shape except the closure rule ([Q-closures]) and picks `_`, which the request asked for.
- **Gleam** ([tour][gleam]). `rocket |> launch(1, 2)` becomes `launch(rocket, 1, 2)`: the value is put in the first argument, so the right side is a call that is missing its first argument. Its function captures are the way to put the value in another position. That works well when every function takes its subject first. Kirby already has methods for that case (`"abc".len()`), and the placeholder form can also place the value anywhere in a larger expression (`_ + 1`, `"Hello " + _`), so only the placeholder form is proposed.

## Impacts

### Existing Syntax Or Behavior

All of these were run against the build at `from_commit`.

| Program                                              | Result today                                     | After this proposal                                          |
| ---------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------ |
| `"a" \|> "b"` (any use of `\|>`)                     | Scanner error at `\|>`                           | A pipe. No working program uses it, so none changes meaning  |
| `let _ = 5; @println(_ + 1);`                        | `6`, `_` is an ordinary variable                 | Unchanged, outside a pipe                                    |
| `@println("Hello " + _);` with no `_` declared       | `Undefined variable '_'.`                        | Unchanged, outside a pipe                                    |
| `fun twice(_: i64): i64 { _ * 2 }`                   | Works, `_` is a parameter                        | Unchanged                                                    |
| `1` then `+ 2` on the next line                      | `3`                                              | Unchanged. `\|>` can start a line the same way               |
| `let x = 1 + 1;` at the top of a file                | `2`                                              | Unchanged                                                    |
| `{ let t = 5; t + 1 }` where a `u8` is expected      | `Expected u8, got i64.`                          | Unchanged. A pipe with a literal on the left does the same   |

- **No program that compiles today changes.** `|>` is a scanner error now, so any program that writes it already fails. `_` only means the placeholder inside the right side of a `|>`, so no program that was written before it can hold one.
- **A variable named `_` and a pipe.** A program can have a variable or parameter called `_`, and then add a pipe whose right side writes `_`. The placeholder wins. That is a new program, not a changed one, and the choice is in [Q-shadow].
- **`||` is unchanged.** The scanner reads `||` before it tries `|>`.
- **Tools that read the AST** (the formatter, the language server, the debugger) get two new node kinds. The [Formatter Proposal] prints from the AST, which is the reason a pipe is a node of its own and not rewritten into a block ([Q-nodes]).

### Related Proposals

- [Destructuring Proposal] — Closed. It decided that `_` is a placeholder only inside a pattern and is an ordinary name elsewhere ([Q-wildcard]). This proposal follows that rule and adds a second place where `_` is special: the right side of `|>`. The cost it named for that choice (`_` meaning different things in different places) now has two places. Nothing in that proposal changes.
- [Pattern Matching Proposal] — its catch-all arm `_ =>` is a pattern, so it is not affected. Its `_` rule and this one should be described together in the book. A `match` can be the right side of a pipe, as in `value |> match (_) { ... }`. Its [Q-keyword] discussion of `_` also now has this second case to mention.
- [Formatter Proposal] — needs a spacing rule for `|>` and a decision on where to break a long pipe. A pipe is the case where breaking before each operator is most useful ([Q-long-lines] there).
- [Primitive Impls Proposal] — Closed. Method calls on values (`_.len()`) are what make the right side of a pipe useful without needing a free function.
- [Try Operator Proposal] — its `?` operator can be written in a right side (`value |> parse(_)?`). It needs no change, since the pipe has the loosest precedence.
- [Tooling Data Proposal] — a pipe adds a hidden local. The debugger should not show it by name. It is added with an empty name, as destructuring's hidden locals are.
- [Macros Proposal] — nothing depends on a pipe. Macro-written code could produce pipes, since they are ordinary nodes.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

A test is an `.argv` file: the arguments for `krb`, one per line. The program it runs is the file of the same name without `.argv`, written `$file` in the arguments. Language tests go in `tests/run/` and run with `run` and `$file`. See `tests/README.md` in kirbylang.

##### NEW: tests/run/pipeline/pipe_basic.krb

```kirby
fun double(n: i64): i64 { n * 2 }

fun main(): unit {
  3 |> double(_) |> @println(_);
  "abc" |> _.len() |> @println(_);
  5 |> _ + _ * 2 |> @println(_);
}
```

###### Expected Outcome

```
6
3
15
```

##### NEW: tests/run/pipeline/pipe_issue_example.krb

The example from the request, with `.krb.in` holding `Kirby`:

```kirby
fun main(): unit {
  @prompt("What's your name")
  |> @println("Hello " + _);
}
```

###### Expected Outcome

It prints the prompt, then `Hello Kirby`.

##### NEW: tests/run/pipeline/pipe_left_runs_once.krb

```kirby
fun next(): i64 { @println("called"); 4 }

fun main(): unit {
  @println(next() |> _ + _);
}
```

###### Expected Outcome

`called` once, then `8`.

##### NEW: tests/run/pipeline/pipe_precedence.krb

`a + b |> f(_)`, `x = a |> f(_)`, `a |> _ ?? 0`, `a |> _ and _`, and a three step chain, each printed.

###### Expected Outcome

Each line matches the grouping table above.

##### NEW: tests/run/pipeline/pipe_nested.krb

`1 |> _ + (10 |> _ * 2)`, and `a |> f(_, _ |> g(_))`, where the left `_` is the outer value.

###### Expected Outcome

`21`, and `f(a, g(a))`.

##### NEW: tests/run/pipeline/pipe_in_operand_positions.krb

A pipe as the right side of `+`, as an argument, as a `let` initializer, as an `if` condition, in a loop body, and with `return` and `break` inside the right side's block. The same positions as `block_expression_locals_in_operand_positions.krb`.

###### Expected Outcome

The right values, and no stack errors under `kirby-test`, which collects garbage on every allocation.

##### NEW: tests/run/pipeline/pipe_wildcard_pattern.krb

`pair |> { let (_, b) = _; b }` and `value |> match (_) { ... }` (once match exists).

###### Expected Outcome

`_` in the pattern ignores an item. `_` outside the pattern is the value.

##### NEW: tests/run/pipeline/pipe_underscore_outside.krb

`let _ = 5; @println(_ + 1);` plus a function with a parameter `_`.

###### Expected Outcome

`6` and the parameter's value. Unchanged by this proposal.

##### NEW: tests/run/pipeline/pipe_unit_value.krb

`@println(1) |> @println(_);`

###### Expected Outcome

`1`, then `()`. A `unit` value prints as `()`.

##### NEW: tests/run/pipeline/pipe_expected_type.krb

`let n: u8 = 5u8 |> _ + 1;` and the `5` version.

###### Expected Outcome

`6`, and for the second `Expected u8, got i64.`

##### NEW: tests/run/pipeline/errors/pipe_no_placeholder.krb

`3 |> double(4);`

###### Expected Outcome

`The right side of '|>' has to use '_'.` with the line.

##### NEW: tests/run/pipeline/errors/pipe_assign_to_placeholder.krb

`3 |> (_ = 4);`

###### Expected Outcome

`'_' in a pipe can't be assigned to.`

##### NEW: tests/run/pipeline/errors/pipe_missing_right.krb

`3 |> ;`

###### Expected Outcome

`Expect expression.`

##### NEW: tests/run/pipeline/errors/pipe_type_error.krb

`"a" |> _ + 1;` and `3 |> @println(_ + "x");`

###### Expected Outcome

The usual type errors, at the `+`, with the type of `_` being the left side's type.

##### NEW: tests/run/pipeline/errors/pipe_closure_placeholder.krb

`3 |> fun (): i64 { _ };` (if [Q-closures] is answered the first way)

###### Expected Outcome

`'_' can't be used inside a function in a pipe.`

##### NEW: tests/run/pipeline/errors/pipe_top_level.krb

A top-level `let x = 1 |> _ + 1;`

###### Expected Outcome

Depends on [Q-top-level].

##### NEW: tests/parse/pipe_tokens.krb

Run with `lex` and `$file`, on `a |> b || c`. It shows `|>` and `||` as different tokens.

###### Expected Outcome

`TOKEN_IDENTIFIER`, `TOKEN_PIPE_GREATER`, `TOKEN_IDENTIFIER`, `TOKEN_OR`, `TOKEN_IDENTIFIER` and the end of file.

##### NEW: tests/parse/pipe_grouping.krb

Run with `parse` and `$file`, on `a |> f(_) |> g(_)` inside a function. It shows the grouping.

###### Expected Outcome

`(|> (|> a (call f _)) (call g _))` inside the function, in the s-expression style the printer uses for `(call f 1)` today.

## Questions

### **Q:** Where does `|>` sit in the precedence table?

<!-- [Q-precedence]: #q-where-does--sit-in-the-precedence-table

**Status:** Open

The right side is any expression, so `a |> f(_) + 1` has to be read either as `a |> (f(_) + 1)` or as `(a |> f(_)) + 1`.

Options: (a) The loosest binary operator, just above `=`. The right side takes everything, and `a + b |> f(_)` pipes the sum. This is what the Hack pipe does. (b) Tighter than `or` and `??` but looser than `+`. `a |> _ ?? 0` would then need parentheses, which is a nuisance for the most common use, and `a + b |> f(_)` would pipe only `b`.

Leaning (a). The right side being one whole expression is the point of a placeholder. It also keeps the rule one line: "`|>` is looser than everything but `=`."

### **Q:** What if a variable named `_` is in scope?

<!-- [Q-shadow]: #q-what-if-a-variable-named-_-is-in-scope

**Status:** Open

`let _ = 5;` and a parameter `_` both work today ([Q-wildcard] kept them). Inside the right side of a pipe, `_` could mean the variable or the placeholder.

Options: (a) The placeholder always wins inside a right side. Simple, and no existing program is affected, since none has a pipe. A `let _ = 1;` written inside the right side's own block would declare something that can no longer be read there. (b) The variable wins when one is in scope. Then `_` means two things in the same pipe depending on what is declared far away, and adding a parameter named `_` to a function changes what its pipes do. (c) Make it an error to read a variable called `_` where a placeholder is open, and to declare one.

Leaning (a). The placeholder meaning can be told from the text of the pipe alone, which (b) cannot. (c) is stricter than it needs to be for a name nobody uses.

### **Q:** Can `_` be used inside a function written in the right side?

<!-- [Q-closures]: #q-can-_-be-used-inside-a-function-written-in-the-right-side

**Status:** Open

```kirby
3 |> { fun (x: i64): i64 { x + _ } }
```

The JavaScript proposal allows it. The value never changes, so a closure can hold it safely.

Here the hidden variable has no name (it is added with an empty name, as destructuring's are), and the compiler finds variables that a closure uses by name. Allowing `_` in a function means the compiler needs a way to capture a local with no name.

Options: (a) An error in the first version. A program can always give the value a name (`3 |> { let n = _; fun (x: i64): i64 { x + n } }`). Allowing it later breaks no program, but forbidding it later would. (b) Allowed. It is more useful. It is more compiler work, and it is the only place where a value from a pipe can outlive the pipe.

Leaning (a).

### **Q:** What does a pipe do at the top level of a file?

<!-- [Q-top-level]: #q-what-does-a-pipe-do-at-the-top-level-of-a-file

**Status:** Open

A top-level `let` has to be a comptime value ([Top-Level Declarations Proposal]), and `let x = 1 + 1;` is allowed today. A hidden local does not exist outside a function (`compilePatternPart` drops a destructured part as soon as it is read at the top level, and keeps a hidden local only inside a function).

Options: (a) A pipe is not a comptime value, so a top-level `let` with a pipe is the existing error `A top-level 'let' can only be assigned a comptime value.` (b) A pipe is a comptime value when both sides are. The compiler would fold it. More work for little use, since the right side is usually a call.

Leaning (a).

### **Q:** A new node, or rewrite into a block in the parser?

<!-- [Q-nodes]: #q-a-new-node-or-rewrite-into-a-block-in-the-parser

**Status:** Open

The parser could build `{ let hidden = left; right }` itself, with `_` as a variable reference. The typechecker and the compiler would need no change, so the work is smaller.

Options: (a) `NODE_PIPE` and `NODE_TOPIC`, as in the plan. (b) Rewrite into the block.

Leaning (a). The [Formatter Proposal] prints code from the AST, so it would print the block and not the pipe. Error messages and the [Tooling Data Proposal]'s spans would point at code the program never wrote. And an error such as the missing `_` is easier to report where the pipe is still known.

### **Q:** Does the left side learn its type from the right side?

<!-- [Q-left-type]: #q-does-the-left-side-learn-its-type-from-the-right-side

**Status:** Open

`let n: u8 = 5 |> _ + 1;` fails because `5` is an `i64` on its own. `5u8` fixes it.

Options: (a) No. The left side is checked on its own, like the initializer of a `let` with no annotation. Easy to explain. (b) Check the right side first and give `_` a type to match. The number literal rules ([Sized Number Types Proposal]) would then need a way to decide a kind from later use.

Leaning (a). It is the same answer as the block it stands for.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Pipe**: An expression `left |> right`.
- **Placeholder** (also **topic**): The name `_` written in the right side of a pipe. It stands for the value of the left side.
- **Right side**: Everything after `|>` that is part of the pipe, up to the next `|>` or the end of the expression.
- **Hidden local**: A local variable that no program can name. It holds the left side's value while the right side runs.
- **Topic frame**: A note the parser keeps while it reads a right side: that `_` means the placeholder here, and whether one was written.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals
[Q-precedence]: #q-where-does--sit-in-the-precedence-table
[Q-shadow]: #q-what-if-a-variable-named-_-is-in-scope
[Q-closures]: #q-can-_-be-used-inside-a-function-written-in-the-right-side
[Q-top-level]: #q-what-does-a-pipe-do-at-the-top-level-of-a-file
[Q-nodes]: #q-a-new-node-or-rewrite-into-a-block-in-the-parser
[Q-left-type]: #q-does-the-left-side-learn-its-type-from-the-right-side

<!-- Related proposals -->

[Try Operator Proposal]: ../try-operator/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Q-wildcard]: ../destructuring/PROPOSAL.md#q-is-the-underscore-a-placeholder-in-patterns
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Q-keyword]: ../pattern-matching/PROPOSAL.md#q-is-match-a-reserved-word
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Q-long-lines]: ../formatter/PROPOSAL.md#q-what-happens-to-a-line-that-is-still-too-long
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Macros Proposal]: ../macros/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Sized Number Types Proposal]: ../sized-number-types/PROPOSAL.md

<!-- External -->

[tc39]: https://github.com/tc39/proposal-pipeline-operator#this-proposal-hack-pipes
[gleam]: https://tour.gleam.run/functions/pipelines/
