---
status: Closed
category: feature
created: 2026-12-05
from_commit: 9b59cd33
---

# Proposal: Trailing Commas

Wherever commas separate items, a comma may also follow the last one. This
includes arguments, parameters, literals, types and patterns.

```kirby
fun total_price(
    price: i64,
    quantity: i64,
): i64 = price * quantity;

fun main(): unit {
    let total = total_price(
        12,
        3,
    );

    @println(total); // 36
}
```

It was built in [PR #261]. Only the parser changed. The rule has no exceptions:
when `..` in a struct literal is built, a comma may follow it too
([Q-rest-comma]).

---

## How to read this document

### Living Document

This proposal is Closed. It records what was built and why.

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it is
defined in the [Glossary] below. "List" means the Kirby type, such as `[i64]`,
and not any run of items with commas between them.

### Existing vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true
  for the current implementation. Examples were run on the `from_commit`.
- When the proposal text says Kirby "will" do something, another proposal plans
  it.
- The [Problem Statement] and the [Questions] describe Kirby from before
  [PR #261].

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code
  blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

The [Style Guide Proposal] and the [Formatter Proposal] want items that are
written one per line to end with a comma, so that adding an item to the end
changes one line, not two. Kirby accepted that comma in some places and not
others, so a reader could not guess where it was allowed.

Checked on `80595903`, the commit before [PR #261]:

| Where commas separate items                       | Example                        | Before [PR #261]                 |
| ------------------------------------------------- | ------------------------------ | -------------------------------- |
| Struct literal fields                             | `P { x: 1, y: 2, }`            | Accepted                         |
| Enum variants                                     | `enum E { A, B, }`             | Accepted                         |
| The values a variant declares                     | `enum E { A(i64, i64,) }`      | Accepted                         |
| Named values of a variant literal                 | `E::N { a: 1, b: 2, }`         | Accepted                         |
| `match` arms                                      | `_ => 3, }`                    | Accepted                         |
| Struct pattern fields                             | `let P { x, y, } = p;`         | Accepted                         |
| Array pattern items                               | `let [a, b,] = xs;`            | Accepted                         |
| Array pattern ending in `..`                      | `let [a, ..,] = xs;`           | Accepted                         |
| Variant pattern values                            | `E::A(a, b,) => 1`             | Accepted                         |
| One item tuple: value, type and pattern           | `(1,)`, `(i64,)`, `(a,)`       | **Required**                     |
| Call arguments, including a variant with values   | `f(1, 2,)`, `E::A(1, 2,)`      | "Expect expression."             |
| Array literal items                               | `[1, 2,]`                      | "Expect expression."             |
| Tuple literal with two or more items              | `(1, 2,)`                      | "Expect expression."             |
| Parameters of a function, method or lambda        | `fun f(a: i64,)`               | "Expect parameter name."         |
| Function type parameters                          | `fun (i64,) => i64`            | "Expect type name."              |
| Tuple type with two or more items                 | `(i64, i64,)`                  | "Expect type name."              |
| Type arguments                                    | `Box[i64,]`                    | "Expect type name."              |
| Type parameters                                   | `struct Box[T,]`               | "Expect generic parameter name." |
| Tuple pattern with two or more items              | `let (a, b,) = t;`             | "Expect a pattern."              |

Kirby accepts every form in this table.

## What Is Built

### The rule

<!-- [The rule]: #the-rule -->

Wherever commas separate items, one comma may also follow the last item,
directly before the closing `)`, `]` or `}`. The comma changes nothing: the
code means the same with or without it, and the compiler, the VM and the
bytecode did not change.

The comma in a one item tuple, `(1,)`, `(i64,)` and `let (a,) = t;`, is still
required, because it is what tells a tuple from a grouping.

Struct declaration fields end with `;`, so the rule does not apply to them.
Brackets that hold one thing take no comma: `[i64]`, `[i64; 3]`, `xs[0]` and
`enum(u8)`.

### Still an error

<!-- [Still an error]: #still-an-error -->

- **A comma with no item before it:** `f(,)`, `[,]`, `fun f(,)`, `f(, 1)`.
- **Two commas in a row:** `f(1,,)`.

### The parser

The loops in `src/parser.c` that did not accept the comma now use one helper:

```c
// Matches a `,` and says whether another list item follows it, rather than the
// closing bracket of a trailing comma
static bool match_next_item(Parser *parser, TokenType close) {
  return match(parser, TOKEN_COMMA) && !check(parser, close);
}
```

It serves call arguments, array and tuple literals, parameters (also after
`self`), function and tuple types, type arguments, type parameters and tuple
patterns. The places that already accepted the comma were left as they were.

### Docs and editor support

`book/src/basics.md` and `docs/TYPES.md` each have a Trailing Commas section,
and the changelog has an entry. The VS Code grammar needed no change
([Q-editor]).

## Impacts

### Existing Syntax Or Behavior

No program that ran before stops running. The change only turns errors into
accepted code.

### Related Proposals

- [Style Guide Proposal] — items written one per line end with a comma.
- [Formatter Proposal] — prints that comma, and keeps `(1,)` ([Q-trailing]).
- [Enums Proposal], [Pattern Matching Proposal] and [Tuples Proposal] — their
  commas after the last variant, the last arm and a tuple's last item are this
  rule.
- [Default In Place Proposal] — a comma will be allowed after `..` in a struct
  literal ([Q-rest-comma]).
- [Linter Proposal] — will warn about a comma after `..`, which compiles and
  runs.
- [List Literals Proposal] — decides where a comma goes before `; _`
  ([Q-marker]).
- [Rest Position Proposal] — `[.., last,]` follows the rule.
- [Destructuring Proposal] — tuple patterns of two or more items may end with a
  comma, as struct and array patterns do.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The tests are in the language repository:

- `tests/run/trailing_commas/` has programs that use the comma, and one for each
  error in [Still an error].
- `tests/parse/trailing_commas/` has the tree for each form that was added, such
  as `(let (pattern-tuple guest_name room_number) booking)`.
- `pattern_tuple_two_items_trailing_comma_errors` expected the old error and was
  removed.

## Outcome

**Status:** Accepted

Built in [PR #261] (`9b59cd33`). The first plan made a comma after `..` in a
struct literal an error. It will be allowed instead ([Q-rest-comma]), and is
built with that `..` by the [Default In Place Proposal].

## Questions

### **Q-rest-comma:** Should a comma after `..` be allowed anywhere?

<!-- [Q-rest-comma]: #q-rest-comma-should-a-comma-after--be-allowed-anywhere -->

**Status:** Answered

Array patterns accept `[a, ..,]` today and the [Rest Position Proposal] keeps it.
The [Default In Place Proposal] makes `Point { x: 1, .., }` an error. A formatter
that writes one item per line would print the comma after every item except a
`..` in a struct literal.

- **(a) Keep the difference.** Nothing changes for `[a, ..,]`. The struct literal
  `..` stays the last token.
- **(b) Allow it in both.** One rule, and no special case in the formatter. It
  changes the [Default In Place Proposal]'s rule and its error test.
- **(c) Reject it in both.** One rule too, but it breaks `[a, ..,]`, which works
  today and has tests.

#### Answer

**(b).** A comma is allowed after `..` in both. `[a, ..,]` still works, and the
[Default In Place Proposal] allows `Point { x: 1, .., }`. The comma is not
needed, so the [Linter Proposal] will warn about it. The program still compiles
and runs.

Rust 1.97.0 was checked for comparison. It allows the comma in `[a, ..,]` and
`(a, ..,)`, and rejects it in struct patterns and struct literals.

### **Q-marker:** Where does a comma go before the `; _` marker?

<!-- [Q-marker]: #q-marker-where-does-a-comma-go-before-the-_-marker -->

**Status:** Moved to the [List Literals Proposal]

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

`; _` does not parse yet, so this was not decided here. It is part of
[Q-layout] in the [List Literals Proposal].

### **Q-editor:** Does the VS Code grammar need a change?

<!-- [Q-editor]: #q-editor-does-the-vs-code-grammar-need-a-change -->

**Status:** Answered

The changelog says the fields of a struct literal that spans several lines are
highlighted "including the last field ... that has no trailing comma". Struct
literals already accept the comma, so the grammar may already handle it. It has
not been checked for calls, parameters or types.

#### Answer

No. The grammar was run over calls, literals, parameters, types and patterns,
on one line and over several, with and without the comma. Everything other than
the added comma was highlighted the same.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Trailing comma**: A comma after the last item, just before the closing
  bracket.
- **One item tuple**: A tuple with a single item, written `(1,)`. The comma tells
  it apart from `(1)`, which is a grouping.
- **Grouping**: Parentheses around one expression to set the order of operations.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Problem Statement]: #problem-statement
[Still an error]: #still-an-error

<!-- Questions -->

[Q-rest-comma]: #q-rest-comma-should-a-comma-after--be-allowed-anywhere
[Q-marker]: #q-marker-where-does-a-comma-go-before-the-_-marker
[Q-editor]: #q-editor-does-the-vs-code-grammar-need-a-change
[Q-trailing]: ../formatter/PROPOSAL.md#q-should-lists-broken-over-lines-end-with-a-comma
[Q-layout]: ../list-literals/PROPOSAL.md#q-layout-how-is-an-array-literal-laid-out-over-several-lines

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
[Linter Proposal]: ../linter/PROPOSAL.md

<!-- Implementation -->

[PR #261]: https://github.com/kirbylang/kirbylang/pull/261
