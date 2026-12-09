---
status: Draft # Draft | Closed
category: feature # epic | feature | tooling | experimental. See ROADMAP.md
created: 2026-12-05
from_commit: 0ace1301 # Commit kirbylang at time of proposal creation/update.
---

# Proposal: Binding Patterns

This proposal lets a pattern give a name to the whole value that it fits, as well as to the parts inside it: a name for a whole list, and names for its first items. The [Pattern Matching Proposal] left it out of its first version ([Q-first-version]). The syntax is the main question here. The way Rust writes it, `name @ pattern`, clashes with Kirby's native functions.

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

A pattern is either a name, which takes the whole value, or a shape, which takes the parts. It can not do both. When the value after `match` is a variable, the arm can use the variable for the whole:

```kirby
match (values) {
  [] => 0,
  [first, ..] => first + @list_len(values),
}
```

When the value is the result of a call, there is no variable. The result lives only in a hidden temporary, and the arm can not reach it. Calling the function a second time repeats its work and its side effects, and it can give a different answer:

```kirby
match (read_values()) {
  [] => 0,
  [first, ..] => first + @list_len(read_values()),
}
```

The only way around it today is to name the result first, with a `let` before the `match`, which moves the value away from the place that uses it. A pattern that names the whole value fixes this where the pattern is.

Several things that already exist shape the design:

- **`@` at the start of a word means a native function.** `@println` is a native. An `@` followed by a space is a scanner error: `let b = a @ 2;` reports `Unexpected character.` (verified against `from_commit`). So `name @ pattern` as Rust writes it would need the scanner to give a meaning to a lone `@`.
- **`as` is already a keyword.** `TOKEN_AS` is the cast operator in `5 as f64`, and it is also how an enum with numbers is cast ([Enums Proposal]). It is only read in an expression today.
- **The rest of a pattern already has a name.** `..rest` is how the [Rest Binding Proposal] names the leftover items of a list or array. That proposal looked at `rest @ ..` and chose `..rest` instead. A binding for a whole value is a separate thing and the two do not depend on each other.
- **A pattern binds names as locals.** The [Pattern Matching Proposal] keeps the value in a hidden temporary. A name for the whole value is another local that holds the same value, so it needs no new instruction.
- **Names in a pattern follow the `let` rules.** Whether they are assignable follows the [Mut Proposal] ([Mut Proposal Q-patterns]) and `let` against `var`.

## Proposed Changes

### The binding

```kirby
match (values) {
  [] => 0,
  [first, ..] as whole => first + @list_len(whole),
}
```

The example uses `as`, one of the options in [Q-binding-syntax]. The proposed syntax does not run yet.

- A binding is a pattern, a marker, and a name. The pattern has to fit the value. If it does, the name holds the whole value and the names inside the pattern hold the parts.
- The name is a local variable, in scope in the arm's expression and in a guard ([Match Guards Proposal]).
- The names of one pattern are all different. `[a, ..] as a` is a compile error.
- A name that is already declared outside the pattern is shadowed inside the arm, as it is for any name in a pattern.
- A binding fits when its pattern fits. `x @ _` fits everything, so it is the same as the name `x`.
- The name has the type of the value the pattern was matched against.
- A binding can be inside another pattern: `Point { x: n @ 0..10, y }` ([Q-binding-nested]).

### Goals and Non Goals

What this proposal covers:

- A name for the whole value of a pattern, beside the names for its parts
- How the binding is written
- How it works with alternatives and with `let` and `var`
- Compiling it to the instructions Kirby already has

The following is intentionally left out of scope for this proposal:

- A name for the rest of a list or array. That is `..rest`, in the [Rest Binding Proposal]
- Borrowing or copying rules for the name. Kirby values are shared by reference, and the [Mut Proposal] decides what a name from a pattern can do ([Mut Proposal Q-patterns])

### Implementation Plan

This plan is preliminary. It names the parts of the code that are expected to change so the size of the work is visible.

#### Part 1: Scanner

- Only for the `@` form: a lone `@` has to become a token, `TOKEN_AT`, so that `name @ pattern` can be read. `@name` is still a native function, and an `@` followed by a letter is read first, as it is today. For `as` no scanner change is needed.

#### Part 2: Parser and AST

- A `NODE_PATTERN_BINDING` node holds a name token and the pattern. Where the name goes depends on [Q-binding-syntax].

#### Part 3: Type checker

- Check the pattern against the value, then declare the name with the value's type, with the names inside the pattern.
- A binding does not change what the pattern covers, so the check that every case is handled looks through it to the inner pattern.

#### Part 4: Compiler

- The value is in the hidden temporary. Test the inner pattern, then declare the name with `OP_GET_LOCAL` of the temporary's slot, and bind the inner names as before. No new instruction.

#### Part 5: Docs and tooling

- `docs/CHANGELOG.md`, the book page for patterns, `book/src/reference/ast.md`, `book/src/reference/tokens.md` if a token was added, and the VS Code grammar (the name is highlighted as a variable, as other names in a pattern are).

## Impacts

### Existing Syntax Or Behavior

- No existing program changes. A marker after a pattern is an error today.
- `@name` and `as` in expressions are unchanged.

### Related Proposals

- [Pattern Matching Proposal] — this proposal depends on it.
- [Destructuring Proposal] — a binding is a pattern, so it can be used after `let` and `var` when its inner pattern is allowed there ([Q-binding-let]).
- [Rest Binding Proposal] — names the leftover items, with `..rest`. It looked at `rest @ ..` and did not take it. This proposal does not change that answer.
- [Match Guards Proposal] — the name is in scope in the guard.
- [Match Alternatives Proposal] — how a name binds against `|` is [Q-binding-precedence].
- [Range Patterns Proposal] — `n as 13..=19` or `n @ 13..=19` names the number that fit the range. This is the most common use of a binding.
- [Enums Proposal] — a binding names the whole variant, `shape as Shape::Circle(radius)`. Variants carry values now ([PR #254]).
- [Mut Proposal] — a name from a binding follows the same rule as other names in a pattern ([Mut Proposal Q-patterns]).
- [Formatter Proposal] — needs a rule for the spaces around the marker.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases. They are written with `as`. If the answer to [Q-binding-syntax] is another form, the marker changes and the tests do not.

##### NEW: tests/run/match/match_binding_whole_list.krb

```kirby
fun main(): unit {
  let values: [i64] = [4, 5, 6];

  @println(match (values) {
    [] => 0,
    [first, ..] as whole => first + @list_len(whole),
  });
}
```

###### Expected Outcome

Prints `7`. The name `whole` holds the whole list and `first` holds `4`.

##### NEW: tests/run/match/match_binding_struct.krb

```kirby
struct Point {
  pub var x: i64;
  pub var y: i64;
}

fun main(): unit {
  @println(match (Point { x: 1, y: 2 }) {
    Point { x, y: 2 } as p => p.x + x,
    _ => 0,
  });
}
```

###### Expected Outcome

Prints `2`.

##### NEW: tests/run/match/match_binding_nested.krb

```kirby
fun main(): unit {
  let pair = ((1, 2), 3);

  @println(match (pair) {
    ((a, b) as inner, c) => inner.0 + inner.1 + a + b + c,
  });
}
```

###### Expected Outcome

Prints `9`.

##### NEW: tests/run/match/match_binding_failed_pattern_does_not_bind.krb

```kirby
fun main(): unit {
  let values: [i64] = [];

  @println(match (values) {
    [first, ..] as whole => first,
    _ => 0,
  });
}
```

###### Expected Outcome

Prints `0`. The inner pattern does not fit an empty list, so the arm is skipped.

##### NEW: tests/run/match/match_binding_same_name_errors.krb

```kirby
fun main(): unit {
  let values: [i64] = [1];

  @println(match (values) {
    [a, ..] as a => a,
    _ => 0,
  });
}
```

###### Expected Outcome

Compile error that `a` is already declared in this pattern. Exit code 65.

##### NEW: tests/run/match/match_binding_shadows_outer_name.krb

```kirby
fun main(): unit {
  let whole = 100;
  let values: [i64] = [1, 2];

  @println(match (values) {
    [_, ..] as whole => @list_len(whole),
    _ => 0,
  });
  @println(whole);
}
```

###### Expected Outcome

Prints `2` and then `100`. The name in the arm shadows the outer one for the length of the arm.

##### NEW: tests/run/match/match_binding_let.krb

```kirby
fun main(): unit {
  let values: [i64] = [1, 2];
  let [a, b] as both = values;

  @println(@list_len(both) + a + b);
}
```

###### Expected Outcome

Prints `5`, if [Q-binding-let] allows a binding after `let`.

##### NEW: tests/run/match/match_binding_with_alternatives.krb

```kirby
fun main(): unit {
  @println(match (2) {
    (1 | 2) as n => n + 10,
    _ => 0,
  });
}
```

###### Expected Outcome

Prints `12`. Needs the [Match Alternatives Proposal]. The parentheses make the name apply to both alternatives ([Q-binding-precedence]).

## Questions

### **Q-binding-syntax:** How is a name written for the whole value?

<!-- [Q-binding-syntax]: #q-binding-syntax-how-is-a-name-written-for-the-whole-value -->

**Status:** Open

How other languages write it:

- Rust writes `name @ pattern`, and its reference says "the identifier must be unique within the pattern" and "the variable will shadow any variables of the same name in scope" ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read).
- Python writes `pattern as name`, as in `case [a, b] as pair:`. Haskell writes `name@pattern`. Both are from memory and were not read for this proposal.
- Elixir writes `pair = {a, b}` inside a pattern. That is also from memory.

Options: (a) `name @ pattern`, as in Rust. The name comes first, so the reader sees what the whole value is called before its shape. `@` is a native function prefix, so a lone `@` needs a token of its own, and `@ ` with a space is an error today. `@name` and `name @ pattern` would then both exist, and `x @name` would be read as `x` followed by a native function. (b) `pattern as name`, as in Python. `as` is already a keyword, so no scanner change. It reads as "this pattern, as `name`". `as` is also the cast operator in expressions, and in a pattern it means something else. (c) `name = pattern`, as in Elixir. No new token, but `=` is assignment and `let name = ...` already uses it, so `let x = [a, b] = list;` would be hard to read.

(b) is recommended. It needs no scanner change, and it does not give a second meaning to `@`.

### **Q-binding-precedence:** How does a name bind against alternatives?

<!-- [Q-binding-precedence]: #q-binding-precedence-how-does-a-name-bind-against-alternatives -->

**Status:** Open

With the [Match Alternatives Proposal], `1 | 2 as n` can mean `(1 | 2) as n` or `1 | (2 as n)`. In the second, `n` exists only for the second alternative, and the alternatives bind different names, which that proposal makes a compile error ([Q-alt-bindings] there). Rust's reference says the same for its syntax: "`x @ A(..) | B(..)` will result in an error that `x` is not bound in all patterns" ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read).

Options: (a) The marker binds tighter than `|`, as in Rust. `1 | 2 as n` is `1 | (2 as n)`, an error, and `(1 | 2) as n` names the value. The parentheses are needed, but the mistake is a compile error and not a silent change. (b) The marker binds looser than `|`. `1 | 2 as n` names the value for both, with no parentheses.

(b) reads more naturally, and (a) is what Rust does. Neither is recommended yet. It only matters once both proposals are built.

### **Q-binding-let:** Is a binding allowed after `let` and `var`?

<!-- [Q-binding-let]: #q-binding-let-is-a-binding-allowed-after-let-and-var -->

**Status:** Open

`let [a, b] as both = values;` gives the parts and the whole in one line. Rust allows it: "identifier patterns are irrefutable if the `@` subpattern is irrefutable" ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read), so it follows whatever `let` does with its inner pattern.

Options: (a) Allowed wherever its inner pattern is. It follows the rule for the inner pattern, and `let` and `match` share one pattern. (b) Only in `match`. A binding in a `let` has little use, as `values` is already the whole.

(a) is recommended, because it is the same pattern in both places and the check costs nothing extra.

### **Q-binding-nested:** Can a binding be inside another pattern?

<!-- [Q-binding-nested]: #q-binding-nested-can-a-binding-be-inside-another-pattern -->

**Status:** Open

`Point { x: n @ 0..10, y }` and `((a, b) as inner, c)` put the binding inside. Rust allows this. The only reason to limit it to the top of an arm is that it is less to build and check.

Options: (a) Anywhere a pattern can go. (b) Only the whole pattern of an arm or of a `let`.

(a) is recommended. A binding is a pattern, and the parser already reads patterns that nest.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the proposed changes in this document
- **Arm**: One line of a `match`, made of a pattern, `=>`, and an expression.
- **Binding**: A name for the whole value that a pattern fits, written together with the pattern.
- **Fit**: A pattern fits a value when the value has the shape the pattern describes.
- **Hidden temporary**: A variable the compiler creates to hold the value being matched. The user never writes or sees it.
- **Rest**: The marker `..` at the end of a list or array pattern. It takes any items that are left.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Q-first-version]: ../pattern-matching/PROPOSAL.md#q-which-patterns-are-in-the-first-version
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Rest Binding Proposal]: ../rest-binding/PROPOSAL.md
[Match Guards Proposal]: ../match-guards/PROPOSAL.md
[Match Alternatives Proposal]: ../match-alternatives/PROPOSAL.md
[Q-alt-bindings]: ../match-alternatives/PROPOSAL.md#q-alt-bindings-must-every-alternative-bind-the-same-names
[Range Patterns Proposal]: ../range-patterns/PROPOSAL.md
[Enums Proposal]: ../enums/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Mut Proposal Q-patterns]: ../mut/PROPOSAL.md#q-patterns-is-a-name-from-a-pattern-mut
[Formatter Proposal]: ../formatter/PROPOSAL.md

<!-- Questions -->

[Q-binding-syntax]: #q-binding-syntax-how-is-a-name-written-for-the-whole-value
[Q-binding-precedence]: #q-binding-precedence-how-does-a-name-bind-against-alternatives
[Q-binding-let]: #q-binding-let-is-a-binding-allowed-after-let-and-var
[Q-binding-nested]: #q-binding-nested-can-a-binding-be-inside-another-pattern

<!-- External -->

[PR #254]: https://github.com/kirbylang/kirbylang/pull/254
