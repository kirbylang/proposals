---
status: Draft # Draft | Closed
category: feature # epic | feature | tooling | experimental. See ROADMAP.md
created: 2026-12-05
from_commit: 0ace1301 # Commit kirbylang at time of proposal creation/update.
---

# Proposal: Match Guards

This proposal lets an arm of a `match` carry a condition: `n if (n < 0) => "negative"`. The arm is used only when its pattern fits the value and the condition is `true`. Otherwise the `match` goes on to the next arm. The [Pattern Matching Proposal] left this out of its first version ([Q-first-version]).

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

A pattern says what shape a value has. It cannot say anything about what is inside it. A `match` that needs "a number below zero" or "a list whose first item is bigger than its second" has to take the value with a name and test it inside the arm:

```kirby
match (n) {
  0 => "zero",
  n => if (n < 0) "negative" else "positive",
}
```

That works with the `match` that the [Pattern Matching Proposal] built, but the `if` is inside the arm. If the condition is false there is no way to say "try the next arm instead". Every arm after it would have to repeat the test, and the checker could not see that the arms are separate cases.

Several things that already exist shape the design:

- **`if` is an expression, and its condition is in parentheses.** `if (cond) a else b` is the form Kirby uses everywhere (`if`, `while`, `for`). Verified against `from_commit`.
- **`if` is already a keyword,** so no new word or token is needed.
- **`=>` is already a token** (`TOKEN_FAT_ARROW`), and it ends the pattern part of an arm.
- **The instructions needed exist.** `OP_JUMP_IF_FALSE` and `OP_JUMP` (`src/opcode.h`) are what `if` uses.

## Proposed Changes

### The guard

```kirby
match (n) {
  0 => "zero",
  n if (n < 0) => "negative",
  _ => "positive",
}
```

- A guard is `if`, a condition in parentheses, after the pattern and before `=>`.
- The arms are tried from the top. For an arm with a guard, the pattern is tried first. If it fits, the names it binds are in scope, and the condition is worked out. The arm is used only when the condition is `true`.
- The condition has to be a `bool`. Anything else is a compile error.
- The names of the pattern are in scope in the condition and in the arm's expression. A guard that fails does not leave its names behind for the next arm.
- A guard can follow any pattern, including `_`: `_ if (ready) => ...`.
- The condition is only worked out when the pattern fits, and only in the order of the arms. A guard that prints something prints only for the arms that were tried.

### Checking that every case is handled

A guard is a test that the checker cannot work out, so an arm with a guard does not count toward covering any value. In this `match`, the checker still reports that `true` and `false` need arms without a guard:

```kirby
match (flag) {
  true if (ready) => 1,
  false => 0,
}
```

The error says that `true` is not handled. This is the rule Kotlin uses.

### Goals and Non Goals

What this proposal covers:

- A guard after the pattern of a `match` arm
- Which names are in scope in the guard
- The effect of a guard on the check that every case is handled
- Compiling a guard to the instructions Kirby already has

The following is intentionally left out of scope for this proposal:

- `if let` and `while let`, and a pattern that is tested inside a guard (`if (let ...)`). The [Pattern Matching Proposal] leaves them out as well
- Guards on anything other than a `match` arm, for example on a `let` pattern
- Working out that two guards can never both be false (so an arm can never be reached)

### Implementation Plan

This plan is preliminary. It names the parts of the code that are expected to change so the size of the work is visible. It builds on the `NODE_MATCH` node and the arm tests of the [Pattern Matching Proposal].

#### Part 1: Parser and AST

- After the pattern of an arm, if the next token is `TOKEN_IF`, read `(`, an expression and `)`. Keep the expression on the arm node as `guard`, or `NULL` for an arm with none.
- This is the only parser change, and it is in the code that reads an arm. No new token.

#### Part 2: Type checker

- Declare the pattern's names, then check the guard as a `bool`, then check the arm's expression. The names stay in scope for both.
- In the check that every case is handled, skip an arm that has a guard.

#### Part 3: Compiler

- Compile the pattern test and the names as for an arm without a guard. Then compile the condition, and `OP_JUMP_IF_FALSE` to the code that drops the arm's names and goes on to the next arm.
- The cleanup path is the new part. An arm without a guard drops its names only after the arm's expression, on the way out. An arm with a guard also has to drop them when the guard is false.

#### Part 4: Docs and tooling

- `docs/CHANGELOG.md`, the book page for `match`, `docs/TYPES.md`, and the `match` hover in the VS Code extension.
- The tooling data for local variables in the [Tooling Data Proposal] and [Debugger Proposal] must know the names are alive in the guard.

## Impacts

### Existing Syntax Or Behavior

- No existing program changes. `if` after a pattern is only possible inside a `match`, which did not exist before the [Pattern Matching Proposal].
- `if (...)` in an arm's expression is unchanged. `n => if (n < 0) 1 else 2` is an ordinary arm, with the `if` after the `=>`.

### Related Proposals

- [Pattern Matching Proposal] — this proposal depends on it. It is the first thing to build after it, because it needs no new token.
- [Match Alternatives Proposal] — a guard on an arm with several patterns applies to all of them ([Q-guard-alternatives] there).
- [Binding Patterns Proposal] — a name that captures the whole value can be used in the guard.
- [Range Patterns Proposal] — a range covers many cases that a guard would otherwise test, such as `n if (n >= 0 && n < 10)`. A guard is still needed for conditions that are not a range.
- [Mut Proposal] — a name bound in a guarded arm follows the same rule as in any arm ([Mut Proposal Q-patterns]).
- [Formatter Proposal] — a guard needs a formatting rule when it lands.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

##### NEW: tests/run/match/match_guard_picks_arm.krb

```kirby
fun sign(n: i64): string {
  match (n) {
    0 => "zero",
    n if (n < 0) => "negative",
    _ => "positive",
  }
}

fun main(): unit {
  @println(sign(0));
  @println(sign(-4));
  @println(sign(9));
}
```

###### Expected Outcome

Prints `zero`, `negative`, `positive`. Exit code 0.

##### NEW: tests/run/match/match_guard_false_goes_to_next_arm.krb

```kirby
fun main(): unit {
  @println(match (5) {
    n if (n > 10) => "big",
    n if (n > 3) => "medium",
    _ => "small",
  });
}
```

###### Expected Outcome

Prints `medium`. The first guard is false, so the first arm is skipped and its name `n` is dropped before the second arm.

##### NEW: tests/run/match/match_guard_sees_pattern_names.krb

```kirby
fun main(): unit {
  let pair = (3, 4);

  @println(match (pair) {
    (a, b) if (a < b) => b - a,
    (a, b) => a - b,
  });
}
```

###### Expected Outcome

Prints `1`. Both names of the tuple pattern are in scope in the guard and in the arm.

##### NEW: tests/run/match/match_guard_runs_in_order.krb

```kirby
fun check(label: string, answer: bool): bool {
  @println(label);
  answer
}

fun main(): unit {
  @println(match (1) {
    _ if (check("first", false)) => "a",
    _ if (check("second", true)) => "b",
    _ if (check("third", true)) => "c",
    _ => "d",
  });
}
```

###### Expected Outcome

Prints `first`, `second` and then `b`. `third` is never worked out. The last arm has no guard, as [Q-guard-exhaustive] requires.

##### NEW: tests/run/match/match_guard_not_bool_errors.krb

```kirby
fun main(): unit {
  @println(match (1) {
    n if (n + 1) => "a",
    _ => "b",
  });
}
```

###### Expected Outcome

Compile error that the condition has to be a `bool`. Exit code 65.

##### NEW: tests/run/match/match_guard_does_not_cover_bool.krb

```kirby
fun main(): unit {
  let flag = true;
  let ready = false;

  @println(match (flag) {
    true if (ready) => 1,
    false => 0,
  });
}
```

###### Expected Outcome

Compile error that `true` is not handled. Exit code 65.

##### NEW: tests/run/match/match_guard_pattern_fails_first.krb

```kirby
fun main(): unit {
  let values: [i64] = [];

  @println(match (values) {
    [first, ..] if (first > 0) => first,
    _ => 0,
  });
}
```

###### Expected Outcome

Prints `0`. The pattern does not fit an empty list, so the condition is not worked out and `first` is never read.

## Questions

### **Q-guard-parens:** Are the parentheses around the condition needed?

<!-- [Q-guard-parens]: #q-guard-parens-are-the-parentheses-around-the-condition-needed -->

**Status:** Open

Rust writes `pattern if condition => ...`, with no parentheses, and Kotlin writes `is Animal.Cat if !animal.mouseHunter -> ...` ([Kotlin control flow](https://kotlinlang.org/docs/_llms/control-flow.txt), [Rust match expressions](https://doc.rust-lang.org/reference/expressions/match-expr.html), both read). Swift uses a `where` word instead of `if`, and Python writes `case pattern if condition:` (not read for this proposal).

Options: (a) Require parentheses, `n if (n < 0) => ...`, like every other `if` in Kirby. It is consistent and the end of the condition is always clear. (b) No parentheses, `n if n < 0 => ...`. It is shorter. `=>` is not an operator, so the condition ends at it without ambiguity, but it would be the only `if` in Kirby without parentheses.

The examples in this proposal use (a).

### **Q-guard-exhaustive:** Does a guarded arm count toward handling every case?

<!-- [Q-guard-exhaustive]: #q-guard-exhaustive-does-a-guarded-arm-count-toward-handling-every-case -->

**Status:** Open

The condition can depend on anything, so the checker cannot know when it is true. Options: (a) A guarded arm never counts. A `match` has to end with an arm that has no guard, or arms that between them cover every value. This is the rule in Kotlin: "If you use guard conditions in `when` expressions without an `else` branch, the compiler requires you to handle every possible case" ([control flow](https://kotlinlang.org/docs/_llms/control-flow.txt)). (b) Count a guard that is the literal `true`. It is not useful.

(a) is recommended. It is the only rule that keeps the check from accepting a `match` that can stop the program.

### **Q-guard-order:** What happens when the condition stops the program?

<!-- [Q-guard-order]: #q-guard-order-what-happens-when-the-condition-stops-the-program -->

**Status:** Open

A condition can call a function that fails at run time, for example `check(n)` with an integer overflow inside. The proposal says the condition is worked out in arm order and only after the pattern fits, so the program stops at the first failing condition and later arms are never tried. This is how Python describes it: "Guard evaluation must stop once a case block is selected" ([PEP 634](https://peps.python.org/pep-0634/)). It is stated here so a test can check it, and is not expected to change.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the proposed changes in this document
- **Arm**: One line of a `match`, made of a pattern, `=>`, and an expression.
- **Guard**: A condition after the pattern of an arm, written `if (condition)`. The arm is used only when the pattern fits and the condition is `true`.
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
[Match Alternatives Proposal]: ../match-alternatives/PROPOSAL.md
[Q-guard-alternatives]: ../match-alternatives/PROPOSAL.md#q-guard-alternatives-does-a-guard-apply-to-every-pattern-of-an-arm
[Binding Patterns Proposal]: ../binding-patterns/PROPOSAL.md
[Range Patterns Proposal]: ../range-patterns/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Mut Proposal Q-patterns]: ../mut/PROPOSAL.md#q-patterns-is-a-name-from-a-pattern-mut
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Debugger Proposal]: ../debugger/PROPOSAL.md

<!-- Questions -->

[Q-guard-parens]: #q-guard-parens-are-the-parentheses-around-the-condition-needed
[Q-guard-exhaustive]: #q-guard-exhaustive-does-a-guarded-arm-count-toward-handling-every-case
[Q-guard-order]: #q-guard-order-what-happens-when-the-condition-stops-the-program
