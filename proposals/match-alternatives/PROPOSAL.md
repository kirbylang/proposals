---
status: Draft # Draft | Closed
category: feature # epic | feature | tooling | experimental. See ROADMAP.md
created: 2026-12-05
from_commit: 0ace1301 # Commit kirbylang at time of proposal creation/update.
---

# Proposal: Match Alternatives

This proposal lets one arm of a `match` list several patterns, so that they share one expression: `1 | 2 | 3 => "small"`. The arm is used when any of the patterns fits. The [Pattern Matching Proposal] left this out of its first version ([Q-first-version]).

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

Without alternatives, two cases that give the same result need two arms with the same expression:

```kirby
match (day) {
  Day::Saturday => "weekend",
  Day::Sunday => "weekend",
  _ => "weekday",
}
```

The expression has to be written twice, and changed twice. For a large expression the arms are easy to let drift apart. A function that holds the expression is a workaround, not a fix.

Several things that already exist shape the design:

- **A single `|` is a scanner error.** `let a = 1 | 2;` reports `Error: | 2;` (verified against `from_commit`). `||` is the `or` operator, and `or` is also a word: `true || false` and `true or false` are both `true` (verified).
- **`|>` is proposed, not built.** The [Pipeline Proposal] adds `|>`. `let a = 5 |> 3;` is a scanner error today (verified). A scanner that reads the longest token first can have both `|` and `|>`.
- **`,` already separates arms.** In the [Pattern Matching Proposal] an arm ends with a comma. Commas inside `( )` and `[ ]` are part of tuple, list and array patterns.
- **Patterns nest.** A struct, tuple, list or array pattern holds other patterns, so an alternative could be one of them or a part inside one ([Q-alt-nested]).

## Proposed Changes

### The alternatives

```kirby
match (n) {
  1 | 2 | 3 => "small",
  4 | 5 => "medium",
  _ => "large",
}
```

- Alternatives are patterns separated by `|`. They are tried from left to right, and the first one that fits is used.
- The arm's expression is written once, and it is worked out once, for the alternative that fit.
- Every alternative has to bind the same names, and each name has to have the same type in all of them. Otherwise the expression would not know which names exist. `Point { x, y: 0 } | Point { x: 0, y }` is a compile error, because `y` is bound in one alternative and not the other ([Q-alt-bindings]).
- Alternatives count together for the check that every case is handled. `true | false => 1` covers a `bool`, and `Color::Red | Color::Green` covers two variants of an enum.

### Goals and Non Goals

What this proposal covers:

- Several patterns in one arm, separated by `|`
- The rule for the names the alternatives bind
- Alternatives in the check that every case is handled
- Compiling alternatives to the instructions Kirby already has

The following is intentionally left out of scope for this proposal:

- Alternatives in `let` and `var` patterns. A pattern with alternatives can fail, and [Q-refutable] in the [Pattern Matching Proposal] (answered: a plain `let` rejects an enum variant or a literal, and keeps a list) decides what `let` does with a pattern that can fail
- Alternatives in a condition, for example `x == 1 | 2`
- Any other use of `|`, such as a bitwise or

### Implementation Plan

This plan is preliminary. It names the parts of the code that are expected to change so the size of the work is visible.

#### Part 1: Scanner

- A new token for a single `|`, `TOKEN_BAR`, in `src/scanner.c`. The scanner reads `||` and `|>` first, so those are unchanged.

#### Part 2: Parser and AST

- After a pattern in an arm, while the next token is `TOKEN_BAR`, read another pattern. Keep them in a list on one arm node, or in one `NODE_PATTERN_ALT` node ([Q-alt-nested] decides which).

#### Part 3: Type checker

- Check each alternative against the value. Check that the alternatives bind the same names with the same types, and declare those names once.
- In the check that every case is handled, treat the alternatives as a union of what each one covers.

#### Part 4: Compiler

- Test the alternatives in order. When one fits, bind its names into the same local slots every alternative uses, and jump to the arm's expression. When none fits, go to the next arm.
- This needs no new instruction. It is `OP_JUMP_IF_FALSE` and `OP_JUMP` over the tests of the [Pattern Matching Proposal].

#### Part 5: Docs and tooling

- `docs/CHANGELOG.md`, the book page for `match`, `book/src/reference/tokens.md` and `ast.md`, and `|` in the VS Code grammar.

## Impacts

### Existing Syntax Or Behavior

- A single `|` becomes a token. It is a scanner error today, so no program that compiles changes.
- `||` and `or` are unchanged. They are the logical operator, in an expression. `|` is only read in a pattern.

### Related Proposals

- [Pattern Matching Proposal] — this proposal depends on it. The first version of `match` has one pattern per arm.
- [Match Guards Proposal] — a guard on an arm with alternatives ([Q-guard-alternatives]).
- [Binding Patterns Proposal] — a name that captures the whole value, `n @ 1 | 2`, needs a rule for how it binds against `|` ([Q-binding-precedence] there).
- [Range Patterns Proposal] — `1..=5 | 10..=15` is alternatives of ranges.
- [Pipeline Proposal] — `|>` is a separate token, and both should be read by one rule in the scanner.
- [Formatter Proposal] — the alternatives of one arm need a rule for when they are broken over several lines.
- [Destructuring Proposal] — a pattern with alternatives can fail, so `let` and `var` do not take them until [Q-refutable] is answered.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

##### NEW: tests/run/match/match_alternatives_numbers.krb

```kirby
fun size(n: i64): string {
  match (n) {
    1 | 2 | 3 => "small",
    4 | 5 => "medium",
    _ => "large",
  }
}

fun main(): unit {
  @println(size(2));
  @println(size(5));
  @println(size(9));
}
```

###### Expected Outcome

Prints `small`, `medium`, `large`. Exit code 0.

##### NEW: tests/run/match/match_alternatives_enum_variants.krb

```kirby
enum Day {
  Monday,
  Saturday,
  Sunday,
}

fun kind(day: Day): string {
  match (day) {
    Day::Saturday | Day::Sunday => "weekend",
    Day::Monday => "weekday",
  }
}

fun main(): unit {
  @println(kind(Day::Sunday));
  @println(kind(Day::Monday));
}
```

###### Expected Outcome

Prints `weekend`, `weekday`. Compiles without `_`, because the three variants are all covered ([Q-alt-exhaustive] is the rule).

##### NEW: tests/run/match/match_alternatives_same_names.krb

```kirby
fun main(): unit {
  @println(match ((1, 2)) {
    (n, 0) | (0, n) => n,
    (a, b) => a + b,
  });
}
```

###### Expected Outcome

Prints `3`. The first arm does not fit `(1, 2)`, because neither alternative has a zero where it needs one. Both alternatives bind `n`.

##### NEW: tests/run/match/match_alternatives_different_names_errors.krb

```kirby
fun main(): unit {
  @println(match ((1, 2)) {
    (n, 0) | (0, m) => 1,
    _ => 0,
  });
}
```

###### Expected Outcome

Compile error that `n` is not bound in every alternative. Exit code 65.

##### NEW: tests/run/match/match_alternatives_name_type_errors.krb

```kirby
fun main(): unit {
  @println(match ((1, "a")) {
    (n, _) | (_, n) => 1,
  });
}
```

###### Expected Outcome

Compile error that `n` is `i64` in one alternative and `string` in the other. Exit code 65.

##### NEW: tests/run/match/match_alternatives_type_mismatch_errors.krb

```kirby
fun main(): unit {
  @println(match (1) {
    1 | "a" => 1,
    _ => 0,
  });
}
```

###### Expected Outcome

Compile error that a `string` pattern can not match an `i64`. Exit code 65.

##### NEW: tests/run/match/match_alternatives_missing_variant_errors.krb

```kirby
enum Day {
  Monday,
  Saturday,
  Sunday,
}

fun main(): unit {
  @println(match (Day::Monday) {
    Day::Saturday | Day::Sunday => "weekend",
  });
}
```

###### Expected Outcome

Compile error that `Day::Monday` is not handled. Exit code 65.

##### NEW: tests/run/match/match_alternatives_in_let_errors.krb

```kirby
fun main(): unit {
  let 1 | 2 = 1;
}
```

###### Expected Outcome

Compile error. Exit code 65. A pattern with alternatives is not allowed after `let` until [Q-refutable] in the [Pattern Matching Proposal] is answered.

##### NEW: tests/run/match/match_single_bar_still_an_error.krb

```kirby
fun main(): unit {
  let a = 1 | 2;
}
```

###### Expected Outcome

Compile error. Exit code 65. `|` is read only in a pattern.

## Questions

### **Q-alt-separator:** What separates the alternatives?

<!-- [Q-alt-separator]: #q-alt-separator-what-separates-the-alternatives -->

**Status:** Open

Rust writes `1 | 2 => ...` ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read: "`p | q`"). Python writes `case 1 | 2:` and Gleam writes `1 | 2 ->` (both from memory, not read for this proposal). Kotlin has no alternatives in a pattern: a branch lists conditions with commas, `1, 2 -> ...`, and "you can't use guard conditions when you have multiple conditions separated by a comma" ([control flow](https://kotlinlang.org/docs/_llms/control-flow.txt), read). Swift also uses commas, from memory.

Options: (a) `|`. It is what most languages with this feature use. It needs one new token, and `|` stays an error everywhere but in a pattern. (b) The word `or`: `1 or 2 => ...`. No new token, but `or` is the logical operator and `1 or 2` reads like a condition. In a pattern it means something else. (c) A comma: `1, 2 => ...`. No new token, but a comma already ends an arm, and in a tuple pattern `(1, 2)` it means something else, so an arm's pattern would be read differently with and without parentheses.

(a) is recommended. It is the one spelling that cannot be confused with a tuple or a condition.

### **Q-alt-nested:** Can alternatives be inside another pattern?

<!-- [Q-alt-nested]: #q-alt-nested-can-alternatives-be-inside-another-pattern -->

**Status:** Open

`Point { x: 1 | 2, y }` and `[1 | 2, ..]` put the alternatives inside. Rust allows it, with the rule that `c(p | q, ..rest)` covers what `c(p, ..rest) | c(q, ..rest)` covers ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read).

Options: (a) Only at the top of an arm: `1 | 2 => ...`. It is a list on the arm, with no new node and a smaller check that every case is handled. A nested case has to be written out, which repeats the rest of the pattern. (b) Anywhere a pattern can go. It needs a pattern node for alternatives and a check that works through the nesting. It is what makes `Some(1 | 2)` work once enums carry values.

Starting with (a) and adding (b) later does not break any program. The proposal does not recommend one.

### **Q-alt-bindings:** Must every alternative bind the same names?

<!-- [Q-alt-bindings]: #q-alt-bindings-must-every-alternative-bind-the-same-names -->

**Status:** Open

The arm's expression is written once, so it can only use names that exist whichever alternative fit. Rust's rule is that the alternatives bind "the same set of bindings", and that each name has the same type in all of them ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read).

Options: (a) The same rule. A name that is missing from one alternative, or has a different type, is a compile error. (b) A name missing from an alternative has the value `nil`. Kirby has `nil`, but this would make every name optional and hide a mistake.

(a) is recommended.

### **Q-alt-exhaustive:** How do alternatives count in the check that every case is handled?

<!-- [Q-alt-exhaustive]: #q-alt-exhaustive-how-do-alternatives-count-in-the-check-that-every-case-is-handled -->

**Status:** Open

Rust's reference says "a pattern `p | q` is considered to cover `p` as well as `q`" ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read). This is the only sensible rule, so it is stated here as the plan, not as a choice. The open part is the work. For a top-level list of alternatives, the check adds up what each one covers. Nested alternatives ([Q-alt-nested]) have to be spread out first: `c(p | q)` is checked as `c(p)` and `c(q)`.

### **Q-guard-alternatives:** Does a guard apply to every pattern of an arm?

<!-- [Q-guard-alternatives]: #q-guard-alternatives-does-a-guard-apply-to-every-pattern-of-an-arm -->

**Status:** Open

With the [Match Guards Proposal], `1 | 2 if (ready) => ...` could mean the guard applies to both patterns, or only to `2`. Rust's reference says that when a guard is false "the next pattern, including other matches with the `|` operator in the same arm, is tested" ([match expressions](https://doc.rust-lang.org/reference/expressions/match-expr.html), read). That means the guard applies to every alternative, and is tried for each alternative that fits, with the names that alternative bound. The names are the same in every alternative ([Q-alt-bindings]) but their values can differ: for `(n, _) | (_, n) if (n > 5)` on the pair `(1, 9)`, the first alternative gives `n = 1` and the second gives `n = 9`.

Options: (a) As in Rust. The guard is tried for each alternative that fits, one after another, and the arm is used as soon as one of them passes. The pair `(1, 9)` uses the arm, with `n = 9`. (b) The guard is tried only for the first alternative that fits. If it is false the arm is skipped, so `(1, 9)` does not use the arm even though the second alternative would have passed.

(a) is recommended. It matches Rust, and an arm is never skipped when one of its patterns fits and passes the guard. It can wait until both proposals are built.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the proposed changes in this document
- **Alternatives**: Several patterns in one arm, separated by `|`. The arm is used when any one of them fits.
- **Arm**: One line of a `match`, made of a pattern, `=>`, and an expression.
- **Fit**: A pattern fits a value when the value has the shape the pattern describes.
- **Handling every case**: A `match` handles every case when every possible value fits at least one arm. Also called being exhaustive.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Q-first-version]: ../pattern-matching/PROPOSAL.md#q-which-patterns-are-in-the-first-version
[Q-refutable]: ../pattern-matching/PROPOSAL.md#q-what-does-let-do-with-a-pattern-that-can-fail
[Match Guards Proposal]: ../match-guards/PROPOSAL.md
[Binding Patterns Proposal]: ../binding-patterns/PROPOSAL.md
[Q-binding-precedence]: ../binding-patterns/PROPOSAL.md#q-binding-precedence-how-does-a-name-bind-against-alternatives
[Range Patterns Proposal]: ../range-patterns/PROPOSAL.md
[Pipeline Proposal]: ../pipeline/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md

<!-- Questions -->

[Q-alt-separator]: #q-alt-separator-what-separates-the-alternatives
[Q-alt-nested]: #q-alt-nested-can-alternatives-be-inside-another-pattern
[Q-alt-bindings]: #q-alt-bindings-must-every-alternative-bind-the-same-names
[Q-alt-exhaustive]: #q-alt-exhaustive-how-do-alternatives-count-in-the-check-that-every-case-is-handled
[Q-guard-alternatives]: #q-guard-alternatives-does-a-guard-apply-to-every-pattern-of-an-arm
