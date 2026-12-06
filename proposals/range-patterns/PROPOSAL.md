---
status: Draft # Draft | Closed
category: feature # epic | feature | tooling | experimental. See ROADMAP.md
created: 2026-12-05
from_commit: 0ace1301 # Commit kirbylang at time of proposal creation/update.
---

# Proposal: Range Patterns

This proposal lets a pattern in a `match` fit every number between two ends: `13..=19 => "teen"`. It reuses the `..` and `..=` operators of the [Ranges Proposal], and it is a pattern, not a `Range` value. The [Pattern Matching Proposal] left it out of its first version ([Q-first-version]).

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

A literal pattern fits one value. A `match` over a number that groups values into bands needs one arm per value, or a name and a chain of `if`:

```kirby
match (age) {
  0 => "baby",
  n => if (n < 13) "child" else if (n < 20) "teen" else "adult",
}
```

The conditions are in the arm, so the checker cannot see that they are separate cases, and a missing band is not an error. With the [Match Guards Proposal] each band is its own arm, but a guard still hides what is covered from the checker. A range in the pattern says "every value from here to here", and the checker can use it.

Several things that already exist shape the design:

- **`..` is a token, and `..=` is not.** `TOKEN_DOT_DOT` was built for `[a, ..]` in array patterns. `0..=3` scans as `..` then `=` (see the [Ranges Proposal]). The scanner already reads `1..2` as three tokens, a number, `..` and a number.
- **A rest in an array pattern is also `..`.** In `[first, ..]`, the `..` is the last item and has no number before it. A range pattern has a number on its left, so the two can be told apart by what comes before the `..`.
- **A whole number literal takes the kind of the value being matched.** The [Sized Number Types Proposal] is closed, and the [Pattern Matching Proposal] says that a literal pattern follows the same rule. A range pattern should do the same for both ends.
- **The Ranges Proposal is a draft.** Its ends are whole numbers only ([Q-ends] there), an end can't be left out, and a start after the end gives an empty range ([Q-empty] there).

## Proposed Changes

### The range pattern

```kirby
match (age) {
  0..13 => "child",
  13..=19 => "teen",
  _ => "adult",
}
```

- `a..b` fits the numbers from `a` up to but not including `b`. `a..=b` fits the numbers from `a` up to and including `b`. This is the same meaning as the [Ranges Proposal].
- Both ends are number literals, with an optional `-` ([Q-bounds]). They take the kind of the value being matched. A literal that does not fit the kind is a compile error, as it is for a single literal.
- A range that can fit nothing is a compile error: `10..0`, `10..10` and `10..=0` ([Q-empty-pattern]).
- A range pattern can be used anywhere a literal pattern can, including inside another pattern, as in `Point { x: 0..10, y }`.

### Checking that every case is handled

The checker adds up the ranges and literals of the arms. `0..=255` on a `u8` covers all of it, so no catch-all is needed, and the same is true of a set of ranges that touch, like `0..=9`, `10..=99` and `100..=255`. A gap is a compile error that names it, such as `Not handled: 100 to 255.` A `match` over an `i64` or an `f64` needs a catch-all unless the arms cover the whole kind, which is only likely for the small kinds. Rust's reference says the same: "Range patterns for fix-width integer and `char` types are irrefutable when they span the entire set of possible values of a type. For example, `0u8..=255u8` is irrefutable" ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read).

### Goals and Non Goals

What this proposal covers:

- `a..b` and `a..=b` as patterns, with both ends written
- The kind of the ends and the rule for an empty range
- Ranges in the check that every case is handled
- Compiling a range to the comparison instructions Kirby already has

The following is intentionally left out of scope for this proposal:

- A range with one end missing, `5..` and `..=5`. The [Ranges Proposal] does not have them either ([Q-open-ended])
- Ranges of anything other than numbers, such as strings
- Ends that are names of constants ([Q-bounds])
- A `Range` value as a pattern. `let r = 1..5; match (n) { r => ... }` means a name `r`, as any name does

### Implementation Plan

This plan is preliminary. It names the parts of the code that are expected to change so the size of the work is visible. It needs the `..` and `..=` tokens of the [Ranges Proposal].

#### Part 1: Parser and AST

- In a pattern, after a number literal, if the next token is `..` or `..=`, read the second number. A `NODE_PATTERN_RANGE` node holds the two ends and whether the second is included.
- The parser has to tell a range from the rest of an array pattern. A `..` right after a number literal is a range. A `..` after a `,` or `[` is the rest.

#### Part 2: Type checker

- Check that the value is a whole number kind ([Q-ends] in the Ranges Proposal), that both ends fit the kind, and that the range is not empty.
- Add the interval to the check that every case is handled. This is the new analysis. A literal is an interval of one number.

#### Part 3: Compiler

- A range is two comparisons joined: `OP_GREATER_EQUAL` against the start, then `OP_LESS` (or `OP_LESS_EQUAL` for `..=`) against the end. If either is false, jump to the next arm. These instructions exist in `src/opcode.h`.
- No new instruction is needed.

#### Part 4: Docs and tooling

- `docs/CHANGELOG.md`, the book page for `match`, `book/src/reference/ast.md`, and the VS Code grammar.

## Impacts

### Existing Syntax Or Behavior

- No existing program changes. A `..` after a number is an error in a pattern today.
- `[first, ..]` is unchanged. The rest has no number on its left.

### Related Proposals

- [Pattern Matching Proposal] — this proposal depends on it.
- [Ranges Proposal] — this proposal depends on it for the `..` and `..=` operators and their meaning. That proposal does not depend on this one.
- [Match Guards Proposal] — a guard can test anything a range tests, but the checker can't see through it. A range keeps the arm in the check that every case is handled.
- [Match Alternatives Proposal] — `0..=9 | 90..=99 => ...` is alternatives of ranges.
- [Sized Number Types Proposal] — the ends take the kind of the value being matched.
- [Binding Patterns Proposal] — `n @ 13..=19` names the number that fit the range. It is the main reason for that proposal ([Q-binding-syntax] there).
- [Destructuring Proposal] — `..` is also the rest of an array pattern.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

##### NEW: tests/run/match/match_range_exclusive_and_inclusive.krb

```kirby
fun band(age: i64): string {
  match (age) {
    0..13 => "child",
    13..=19 => "teen",
    _ => "adult",
  }
}

fun main(): unit {
  @println(band(12));
  @println(band(13));
  @println(band(19));
  @println(band(20));
}
```

###### Expected Outcome

Prints `child`, `teen`, `teen`, `adult`. 13 is the first value of the second arm because the first range does not include its end.

##### NEW: tests/run/match/match_range_negative_ends.krb

```kirby
fun main(): unit {
  @println(match (-3) {
    -10..0 => "below",
    0..=10 => "above",
    _ => "far",
  });
}
```

###### Expected Outcome

Prints `below`.

##### NEW: tests/run/match/match_range_every_number_kind.krb

One test per whole number kind (`i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, `u64`), each matching a value of that kind against a range written with plain literals. A ninth and tenth, for `f32` and `f64`, are errors ([Q-float-ranges]).

###### Expected Outcome

Each of the eight prints the arm of the range the value is in. A literal takes the kind of the value, so no suffix is written. The `f32` and `f64` tests are compile errors, exit code 65.

##### NEW: tests/run/match/match_range_covers_u8.krb

```kirby
fun main(): unit {
  let n: u8 = 200;

  @println(match (n) {
    0..=99 => "low",
    100..=255 => "high",
  });
}
```

###### Expected Outcome

Prints `high`. Compiles without `_`, because the two ranges cover every `u8`.

##### NEW: tests/run/match/match_range_gap_errors.krb

```kirby
fun main(): unit {
  let n: u8 = 200;

  @println(match (n) {
    0..=99 => "low",
    101..=255 => "high",
  });
}
```

###### Expected Outcome

Compile error that 100 is not handled. Exit code 65.

##### NEW: tests/run/match/match_range_empty_errors.krb

```kirby
fun main(): unit {
  @println(match (1) {
    10..0 => "a",
    _ => "b",
  });
}
```

###### Expected Outcome

Compile error that the range is empty. Exit code 65. Tests for `10..10` and `10..=0` are beside it.

##### NEW: tests/run/match/match_range_end_does_not_fit_errors.krb

```kirby
fun main(): unit {
  let n: u8 = 5;

  @println(match (n) {
    0..=300 => "a",
    _ => "b",
  });
}
```

###### Expected Outcome

Compile error that 300 does not fit in `u8`. Exit code 65.

##### NEW: tests/run/match/match_range_on_string_errors.krb

```kirby
fun main(): unit {
  @println(match ("a") {
    1..5 => "a",
    _ => "b",
  });
}
```

###### Expected Outcome

Compile error that a range pattern can not match a `string`. Exit code 65.

##### NEW: tests/run/match/match_range_in_struct_pattern.krb

```kirby
struct Point {
  pub var x: i64;
  pub var y: i64;
}

fun main(): unit {
  @println(match (Point { x: 3, y: 7 }) {
    Point { x: 0..10, y } => y,
    _ => 0,
  });
}
```

###### Expected Outcome

Prints `7`.

##### NEW: tests/run/match/match_range_and_array_rest.krb

```kirby
fun main(): unit {
  let values: [i64] = [3, 9, 9];

  @println(match (values) {
    [0..5, ..] => "starts low",
    _ => "other",
  });
}
```

###### Expected Outcome

Prints `starts low`. The first `..` is a range, and the second is the rest.

## Questions

### **Q-bounds:** What can the ends of a range pattern be?

<!-- [Q-bounds]: #q-bounds-what-can-the-ends-of-a-range-pattern-be -->

**Status:** Open

Rust allows "a character, byte, integer, or float literal", a `-` and a literal, or "a path" that "must resolve to a constant item" ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read).

Options: (a) Number literals only, with an optional `-`. The pattern is a plain description, and the checker can add up the intervals. (b) Also a name that is known when the program is compiled, such as a top-level `let` that is a comptime value ([Top-Level Declarations Proposal], built). `0..LIMIT` reads better than `0..100`, but the checker needs the value of the name while it adds up the intervals, and a `var` or a name that changes would have to be rejected with a clear message.

(a) is recommended for the first version. (b) can be added later without changing any program that uses (a).

### **Q-open-ended:** Can an end be left out?

<!-- [Q-open-ended]: #q-open-ended-can-an-end-be-left-out -->

**Status:** Open

Rust has `a..`, `..b` and `..=b` in patterns ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read). The [Ranges Proposal] leaves them out of the expression. `50..` in a pattern would mean "50 or more", which is what a `match` over a number most often needs, instead of writing the largest number of the kind as the end.

An open ended range in a pattern next to `..` as the rest of an array pattern is easy to misread, as in `[5.., ..]`.

Options: (a) No. Both ends are written. (b) `a..` and `..=b` are allowed in patterns, but not in expressions.

(a) is recommended while the [Ranges Proposal] has none. If it adds them, this proposal follows.

### **Q-empty-pattern:** Is an empty range an error?

<!-- [Q-empty-pattern]: #q-empty-pattern-is-an-empty-range-an-error -->

**Status:** Open

The [Ranges Proposal] decides what an empty range is in an expression ([Q-empty] there): it is a valid value that has no numbers. In a pattern, an empty range can never fit, so an arm with one can never be used. Rust's reference makes it an error: "it is an error to have a range pattern `10..=0`, but `10..=10` is allowed", and `10..0` and `10..10` are errors too ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read).

Options: (a) A compile error, as in Rust. (b) Allowed, and the arm never fits, like an empty range in a `for` loop that never runs.

(a) is recommended. The mistake is almost always a mix up of the two ends.

### **Q-float-ranges:** Can a range of decimal numbers be a pattern?

<!-- [Q-float-ranges]: #q-float-ranges-can-a-range-of-decimal-numbers-be-a-pattern -->

**Status:** Open

The [Ranges Proposal] only covers whole numbers ([Q-ends] there). A single decimal literal is allowed as a pattern in the first version of `match`, as `match_float_literal_arms` shows with an `f64` value. Rust allows float ranges, and says "the constant may not be a `NaN`" ([patterns reference](https://doc.rust-lang.org/reference/patterns.html), read).

Options: (a) Follow the Ranges Proposal: whole numbers only. A `f32` or `f64` value is a compile error in a range pattern. (b) Allow decimals. The checker cannot say that a set of `f64` ranges covers every value, so a catch-all is always needed, and `NaN` fits no range.

(a) is recommended while the Ranges Proposal has whole numbers only.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the proposed changes in this document
- **Arm**: One line of a `match`, made of a pattern, `=>`, and an expression.
- **Fit**: A pattern fits a value when the value has the shape the pattern describes.
- **Range pattern**: A pattern written `a..b` or `a..=b`. It fits every number from `a` up to `b`, not including `b` for `..` and including it for `..=`.
- **Rest**: The marker `..` at the end of a list or array pattern. It takes any items that are left.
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
[Ranges Proposal]: ../ranges/PROPOSAL.md
[Q-ends]: ../ranges/PROPOSAL.md#q-which-types-can-the-ends-have
[Q-empty]: ../ranges/PROPOSAL.md#q-what-does-a-range-with-the-start-after-the-end-do
[Match Guards Proposal]: ../match-guards/PROPOSAL.md
[Match Alternatives Proposal]: ../match-alternatives/PROPOSAL.md
[Binding Patterns Proposal]: ../binding-patterns/PROPOSAL.md
[Q-binding-syntax]: ../binding-patterns/PROPOSAL.md#q-binding-syntax-how-is-a-name-written-for-the-whole-value
[Sized Number Types Proposal]: ../sized-number-types/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md

<!-- Questions -->

[Q-bounds]: #q-bounds-what-can-the-ends-of-a-range-pattern-be
[Q-open-ended]: #q-open-ended-can-an-end-be-left-out
[Q-empty-pattern]: #q-empty-pattern-is-an-empty-range-an-error
[Q-float-ranges]: #q-float-ranges-can-a-range-of-decimal-numbers-be-a-pattern
