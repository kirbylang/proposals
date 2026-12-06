---
status: Draft
category: feature
created: 2026-12-05
from_commit: ee4518c2
---

# Proposal: Trailing Commas

Let a comma follow the last item of every comma separated list, such as
`f(1, 2,)` and `[1, 2, 3,]`. Today some lists allow it and some do not.

The [Style Guide Proposal] and the [Formatter Proposal] want a list that is
written over several lines to end with a comma, so that adding an item to the
end changes one line, not two. The owner wants this, and asked for a proposal
first, to see what it touches.

---

## How to read this document

### Living Document

This proposal is a living document while in Draft status. It's an ongoing
process to understand the changes being proposed and what impacts they will
have. That research is largely tracked in the form of [Questions].

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it is
defined in the [Glossary] below.

### Existing vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true
  for the current implementation.
- When the proposal text says Kirby "should" or "will" do something, that is
  true after changes presented in this proposal.

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code
  blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

### What Kirby has today

Checked by running each form against the debug build at `from_commit` (see
[Appendix A]). "Accepted" means the parser takes a comma before the closing
bracket.

| List                                               | Example                     | Today                            |
| -------------------------------------------------- | --------------------------- | -------------------------------- |
| Struct literal fields                              | `P { x: 1, y: 2, }`         | Accepted                         |
| Enum variants                                      | `enum E { A, B, }`          | Accepted                         |
| Struct pattern fields                              | `let P { x, y, } = p;`      | Accepted                         |
| Array pattern items                                | `let [a, b,] = xs;`         | Accepted                         |
| Array pattern ending in `..`                       | `let [a, ..,] = xs;`        | Accepted                         |
| One item tuple, value and type                     | `(1,)`, `(i64,)`            | **Required**                     |
| One item tuple pattern                             | `let (a,) = t;`             | **Required**                     |
| Call arguments                                     | `f(1, 2,)`                  | "Expect expression."             |
| Array literal items                                | `[1, 2,]`                   | "Expect expression."             |
| Tuple literal with two or more items               | `(1, 2,)`                   | "Expect expression."             |
| Function parameters, with or without `self`        | `fun f(a: i64,)`            | "Expect parameter name."         |
| Lambda parameters                                  | `fun (a: i64,): i64 { a }`  | "Expect parameter name."         |
| Function type parameters                           | `fun (i64,) => i64`         | "Expect type name."              |
| Tuple type with two or more items                  | `(i64, i64,)`               | "Expect type name."              |
| Type arguments                                     | `Box[i64,]`                 | "Expect type name."              |
| Type parameters                                    | `struct Box[T,]`            | "Expect generic parameter name." |
| Tuple pattern with two or more items               | `let (a, b,) = t;`          | "Expect a pattern."              |

Struct declarations are not a comma list. Their fields end with `;`
(`pub var x: i64;`), so this proposal does not touch them.

So the language has no one rule. Where a list is accepted, the parser has a
comment `// Trailing comma` and checks for the closing bracket before reading
another item (`struct_`, `structPattern` and `arrayPattern` in
`src/parser.c`). The other lists use a plain `do { ... } while (match(p,
TOKEN_COMMA))` loop and fail on the closing bracket.

```c
    do {
      // Trailing comma
      if (check(p, TOKEN_RIGHT_BRACE))
        break;
      ...
    } while (match(p, TOKEN_COMMA));
```

### Other proposals

- The [Enums Proposal] and the [Pattern Matching Proposal] say a trailing comma
  is allowed after the last variant and the last arm. For enum declarations that
  is already true. A `match` accepts one after its last arm too (`match_trailing_comma` in `tests/parse/match/`).
- The [Rest Position Proposal] says `[.., last,]` is allowed. Today
  `[a, ..,]` is, and that proposal keeps it.
- The [Formatter Proposal] said "no list allows one", which is true only for the
  lists in the lower half of the table.

### What is missing

1. **One rule.** A reader cannot guess whether a list allows the comma. Adding a
   second item to a one item struct pattern works. Adding a second item to a
   one item call, with the comma left in, does not.
2. **A way to make the diff small.** When a list is written one item per line, a
   new last item changes two lines: the new one and the old last one, which
   needs a comma.
3. **A way to print the same layout for every list.** The formatter has to print
   a comma after the last item of some lists and not others.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A comma after the last item of every comma separated list ([The rule]).
- What stays an error ([Still an error]).
- The change to the parser, the tests and the docs ([Implementation Plan]).

The following is intentionally left out of scope for this proposal:

- **Printing the comma.** When the formatter prints one is the
  [Formatter Proposal]'s rule, and is written in the [Style Guide Proposal].
  This proposal only lets the parser read it.
- **A comma after a statement or a declaration.** Statements end with `;`.
- **Commas that are not in a list.** There is no new use of the comma.

### The rule

<!-- [The rule]: #the-rule -->

A list that is written with commas between its items may also end with one
comma, directly before the closing `)`, `]` or `}`. The lists are:

- the arguments of a call: `f(1, 2,)`
- the parameters of a function, method or lambda, including after `self`:
  `fun f(self, a: i64,)`
- the items of an array literal and a tuple literal: `[1, 2,]`, `(1, 2,)`
- the type arguments in `[ ]` and the type parameters in `[ ]`: `Box[i64,]`,
  `struct Box[T,]`
- the parameter types of a function type and the items of a tuple type:
  `fun (i64,) => i64`, `(i64, i64,)`
- the items of a tuple pattern: `let (a, b,) = t;`

The lists that already accept it (struct literals, enum variants, struct
patterns, array patterns) are unchanged.

```kirby
fun draw(
    shape: Shape,
    color: Color,
    width: f64,
): unit {
    paint(
        shape,
        color,
        width,
    );
}
```

The comma is only allowed. A list with or without it means the same thing and
compiles to the same code, so nothing changes in the compiler, the VM or the
bytecode.

### Still an error

<!-- [Still an error]: #still-an-error -->

- **An empty list with a comma:** `f(,)`, `[,]`, `fun f(,)`.
- **Two commas in a row:** `f(1,,)`.
- **A leading comma:** `f(, 1)`.
- **A comma after `..` in a struct literal:** `Point { x: 1, .., }`. The
  [Default In Place Proposal] says nothing may follow it, and that stays. This
  differs from an array pattern, where `[a, ..,]` is accepted today and stays
  accepted ([Q-rest-comma]).

The comma in a one item tuple, `(1,)`, `(i64,)` and `let (a,) = t;`, is still
required, because it is what tells a tuple from a grouping. With the rule above,
`(1,)` is the one item case of the same rule and `(1, 2,)` is the two item case.

### Implementation Plan

Only the parser changes. Each part is one patch that builds and passes on its
own, with tests written first.

#### Part 1: Calls, arrays and tuples

- Call arguments (`call`), array literals (`arrayLiteral`) and tuple literals
  (`tuple`) in `src/parser.c` check for the closing bracket after a comma and
  stop, the way `struct_` does.
- Tests in `tests/run/` for each, with the comma on one line and with one item
  per line, and a `parse` test for each. Error tests for `f(,)`, `[,]` and
  `f(1,,)`.

#### Part 2: Parameters and function types

- Function and method parameters (including after `self`), lambda parameters and
  the parameter list of a function type.
- Tests as in Part 1, including `fun f(self,)` and a lambda over several lines.

#### Part 3: Type lists

- Type arguments, type parameters, tuple types.
- Error tests for `Box[,]`.

#### Part 4: Tuple patterns

- A tuple pattern with two or more items may end with a comma. The comment
  `A , may only end a tuple pattern that has one item` in `tuplePattern` is
  replaced. The existing test `pattern_tuple_two_items_trailing_comma_errors`
  becomes a test that passes, and is renamed.

#### Part 5: Docs and editor support

- `book/src/basics.md`, `docs/TYPES.md` and `docs/CHANGELOG.md` say a list may
  end with a comma, and the lines about the one item tuple stay.
- The VS Code grammar is checked: the fields of a struct literal are already
  highlighted when the last one has no comma, and the same must hold when it
  has one ([Q-editor]).
- Parts 1 to 4 each add a line to `docs/CHANGELOG.md`.

## Impacts

### Existing Syntax Or Behavior

- **No program that runs today stops running.** The change only turns errors into
  accepted code. A test that expects `Expect expression.` for `[1, 2,]` would
  change, and a search of `tests/` finds one such test:
  `pattern_tuple_two_items_trailing_comma_errors`.
- **Error messages shift.** `[1, 2,]` no longer reports an error, but `[1,, 2]`
  still does, with the message it has now.
- **No bytecode or VM change.** The AST has no field for the comma, so the two
  spellings are equal. The formatter's check ([Formatter Proposal], Part 5)
  therefore needs no rule for it.

### Related Proposals

- [Style Guide Proposal] — the rule that a list written over several lines ends
  with a comma depends on this proposal.
- [Formatter Proposal] — [Q-trailing] is answered by it. The formatter prints the
  comma when a list is broken, and keeps `(1,)`.
- [Enums Proposal] — its trailing comma after the last variant is already
  accepted. Its text is updated to say that it is the general rule.
- [Pattern Matching Proposal] — a trailing comma after the last arm follows the
  same rule. Its text is updated to say that it is the general rule, not a
  special case.
- [Tuples Proposal] — the comma in `(1,)` is the one item case of the rule.
  Its text is updated to say so.
- [List Literals Proposal] — an array literal that ends with `; _` has a comma
  question: `[1, 2,; _]` ([Q-marker]).
- [Default In Place Proposal] — `..` stays the last thing in a struct literal.
- [Rest Position Proposal] — `[.., last,]` is covered by the rule.
- [Destructuring Proposal] — tuple patterns with two or more items may end with
  a comma, as array and struct patterns do.

### Testing Plan

Each part lists its tests. All use the snapshot format in `tests/README.md`:

- `tests/run/` — a call, an array, a tuple, a function, a lambda and a type each
  written with a trailing comma, and with one item per line, print the same as
  without the comma.
- `tests/parse/` — the AST for a list with and without the comma is the same.
- Error tests (one rule each): the empty list, the double comma, the leading
  comma, and the comma after `..` in a struct literal.

## Questions

### **Q-rest-comma:** Should a comma after `..` be allowed anywhere?

<!-- [Q-rest-comma]: #q-rest-comma-should-a-comma-after--be-allowed-anywhere -->

**Status:** Open

Array patterns accept `[a, ..,]` today and the [Rest Position Proposal] keeps it.
The [Default In Place Proposal] makes `Point { x: 1, .., }` an error. A formatter
that breaks a list over lines would print the comma after every item except a
`..` in a struct literal.

- **(a) Keep the difference.** Nothing changes for `[a, ..,]`. The struct literal
  `..` stays the last token.
- **(b) Allow it in both.** One rule, and no special case in the formatter. It
  changes the [Default In Place Proposal]'s rule and its error test.
- **(c) Reject it in both.** One rule too, but it breaks `[a, ..,]`, which works
  today and has tests.

### **Q-marker:** Where does a comma go before the `; _` marker?

<!-- [Q-marker]: #q-marker-where-does-a-comma-go-before-the-_-marker -->

**Status:** Open, depends on the [List Literals Proposal]

If an array literal ends with `; _` inside the brackets, a broken literal needs
a place for the comma:

```kirby
let names = [
    "ada",
    "grace",
    ; _
];
```

- **(a) No comma before the marker:** `"grace"; _`. The marker is not an item.
- **(b) A comma is allowed:** `"grace",; _`. Looks odd.
- **(c) The marker goes on the same line as the last item:** `"grace"; _`.

Either way nothing in this proposal depends on the answer, because it is only
about a form that does not parse yet.

### **Q-editor:** Does the VS Code grammar need a change?

<!-- [Q-editor]: #q-editor-does-the-vs-code-grammar-need-a-change -->

**Status:** Open, to check in Part 5

The changelog says the fields of a struct literal that spans several lines are
highlighted "including the last field ... that has no trailing comma". Struct
literals already accept the comma, so the grammar may already handle it. It has
not been checked for calls, parameters or types.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Trailing comma**: A comma after the last item of a list, just before the
  closing bracket.
- **List**: Items separated by commas inside `( )`, `[ ]` or `{ }`.
- **One item tuple**: A tuple with a single item, written `(1,)`. The comma tells
  it apart from `(1)`, which is a grouping.
- **Grouping**: Parentheses around one expression to set the order of operations.
- **AST**: The tree the parser builds from the source. See `book/src/reference/ast.md`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[The rule]: #the-rule
[Still an error]: #still-an-error
[Implementation Plan]: #implementation-plan
[Goals and Non Goals]: #goals-and-non-goals
[Appendix A]: #appendix-a--reproducing-the-claims

<!-- Questions -->

[Q-rest-comma]: #q-rest-comma-should-a-comma-after--be-allowed-anywhere
[Q-marker]: #q-marker-where-does-a-comma-go-before-the-_-marker
[Q-editor]: #q-editor-does-the-vs-code-grammar-need-a-change
[Q-trailing]: ../formatter/PROPOSAL.md#q-should-lists-broken-over-lines-end-with-a-comma

<!-- Proposals -->

[Style Guide Proposal]: ../style-guide/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Enums Proposal]: ../enums/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Tuples Proposal]: ../tuples/PROPOSAL.md
[List Literals Proposal]: ../list-literals/PROPOSAL.md
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
[Rest Position Proposal]: ../rest-position/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md

## Appendix A — Reproducing the claims

Run in `kirbylang` at `from_commit` with `just build`. Each case is a `main`
that uses the form, run with `./build/debug/kirby-test run FILE`.

```shell
run() { printf '%s\n' "$1" > /tmp/t.krb; ./build/debug/kirby-test run /tmp/t.krb 2>&1 | grep -E '^\[line|^[0-9a-z]+$' | head -1; }
M='fun main(): unit {'

# Accepted today
run "struct P { pub var x: i64; pub var y: i64; }
$M let p = P { x: 1, y: 2, }; @println(p.x); }"                 # 1
run "enum E { A, B, }
$M @println(E::A == E::B); }"                                   # false
run "$M let [a, b,] = [1, 2]; @println(a); }"                   # 1
run "$M let [a, ..,] = [1, 2]; @println(a); }"                  # 1
run "$M let (a,) = (1,); @println(a); }"                        # 1

# Rejected today
run "fun f(a: i64, b: i64): i64 { a + b }
$M @println(f(1, 2,)); }"                                       # Expect expression.
run "$M let xs = [1, 2,]; @println(xs.len()); }"                # Expect expression.
run "$M let t = (1, 2,); @println(t.1); }"                      # Expect expression.
run "fun f(a: i64,): i64 { a }
$M @println(f(1)); }"                                           # Expect parameter name.
run "$M let (a, b,) = (1, 2); @println(a); }"                   # Expect a pattern.
```

The parser's loops are listed by `grep -n TOKEN_COMMA src/parser.c`. Only the
struct literal, struct pattern and array pattern loops check for the closing
bracket before reading the next item.
