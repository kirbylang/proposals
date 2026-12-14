---
status: Draft # Draft | Closed
category: feature # epic | feature | tooling | experimental. See ROADMAP.md
created: 2026-12-05
from_commit: ee4518c2 # Commit kirbylang at time of proposal creation/update.
---

# Proposal: Ranges

This proposal adds ranges: `0..10` for the whole numbers from 0 up to but not including 10, and `0..=10` for the whole numbers from 0 up to and including 10. A range is a value, and a `for (i in 0..10)` loop walks it. It is the proposal for GitHub issue #69, "Ranges". It takes over Part B of the [For-Each Proposal], which only sketched ranges, and designs them: the syntax, the type, how a loop uses them, and what is left out.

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

A program that wants "the numbers from 0 to 9" has one way to say it, the C-style `for` loop (`forStatement` in `src/parser.c`):

```kirby
for (var i = 0; i < 10; i = i + 1) {
  @println(i);
}
```

That says three things (a start, a limit, a step) for one idea. It is easy to get wrong, with `<=` where `<` was meant, or a step that never reaches the limit.

The loop is also awkward when the limit is not an `i64`. A whole number literal takes the type that is expected where it is used, but a variable keeps its own type, and `var i = 0` is an `i64`. Verified against a build of `from_commit`:

```kirby
let n: u8 = 5;
for (var i = 0; i < n; i = i + 1) { @println(i); }
// [line 1] Error at '<': '<' needs two numbers of the same type, got i64 and u8.
```

The fix is to write `var i: u8 = 0`, which repeats the type.

Going up to the largest value of a type is worse. `i + 1` is checked, so counting to the end fails on the last step:

```kirby
for (var i: u8 = 253; i <= 255; i = i + 1) { @println(i); }
// prints 253, 254, 255, then:
// Integer overflow: 255 + 1 doesn't fit in u8, which holds 0 to 255.
```

Other facts that shape the design:

- **`..` is already a token.** `TOKEN_DOT_DOT` was added for the `..` in `let [a, b, ..] = values;` ([Destructuring Proposal]), and `src/parser.c` only uses it inside `arrayPattern`. In an expression it is an error: `@println(1..2);` reports `Expect ')' after arguments.`
- **The scanner already reads `1..2` as three tokens.** `number` in `src/scanner.c` takes a `.` as part of a number only when a digit follows it, so `1..2` is `TOKEN_NUMBER`, `TOKEN_DOT_DOT`, `TOKEN_NUMBER`. The [For-Each Proposal] expected this to need a scanner rule. It does not. `1.5..2` works the same way, and `t.0..2` too, since a number right after a `.` is read as a tuple position.
- **There is no `..=`.** `0..=3` scans as `TOKEN_DOT_DOT` then `TOKEN_EQUAL`.
- **The loop does not exist yet.** `for (i in 0..3)` fails today at `i` with `Expect ';' after expression.` The [For-Each Proposal] adds the loop head.
- **Generic structs work.** `struct Box[T] { pub var value: T; }` is built (`docs/TYPES.md`, "Generic Structs"), and the standard library already declares a struct, `Date`, in `stdlib/stdlib.krb`. A struct can carry a bound, as in `struct Range[T: Ord]`. A range can be a struct that takes the type of its ends.
- **Number types are separate.** A range of `u8` and a range of `i64` should be different types, as the two numbers are.
- **A range has no printed form.** A struct prints as `R instance` today. Giving it a better one needs `impl Display for` a generic struct, which `docs/TYPES.md` says is not supported yet.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `a..b`, the numbers from `a` up to but not including `b`
- `a..=b`, the numbers from `a` up to and including `b`
- The type of a range, and which ends it accepts
- `for (i in range)` for a range, with no array made
- A few methods on a range
- How ranges relate to the traits in the [Iterator Trait Proposal]

The following is intentionally left out of scope for this proposal:

- Ranges with one end missing, `0..` and `..10`
- Ranges that count down, `10..0`. The range is empty ([Q-empty])
- A step other than one. This belongs to helper methods on iterators in the [Collection Methods Proposal]
- Ranges of decimals, strings, or any other type than whole numbers ([Q-ends])
- Slicing with a range, `list[1..3]` ([Q-slicing])
- Ranges as patterns in `match`. That is the [Range Patterns Proposal], which the [Pattern Matching Proposal] left out of its first version ([Q-first-version])
- The `for` loop itself, which is the [For-Each Proposal]

### Part A: Range expressions

```kirby
let a = 0..10;     // 0 up to but not including 10
let b = 0..=10;    // 0 up to and including 10
let c = n..n + 3;  // the ends are whole expressions
```

- `..` and `..=` are operators with two operands. Neither end can be left out.
- The left end is evaluated first, then the right end, each once.
- **Both ends have to be whole numbers of the same type.** Any of `i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32` and `u64` ([Q-ends]). The range then has that type's `Range`, so `0..n` for a `u8` named `n` is a `Range[u8]`.
- A whole number literal at one end takes the type of the other end, by the rule for number literals in `docs/TYPES.md`. This is the same rule that makes `0 + a` a `u8` when `a` is a `u8` (verified). Two literals, as in `0..10`, make a `Range[i64]` unless a type is expected.
- A range is empty when its start is not below its end (`a..b` with `a >= b`), or when its start is above its end (`a..=b` with `a > b`). That is not an error ([Q-empty]).

`..=` is a new token, `TOKEN_DOT_DOT_EQUAL`. It is checked for in the scanner right after `..`, so `0..=3` is one operator and `0.. = 3` is still two tokens.

#### Where it binds

`..` is looser than every operator except `=`. `0..n + 1` is `0..(n + 1)`, `a..b < c` is `a..(b < c)`, which is a type error, and `a or b..c` is `(a or b)..c`, which is one too. Neither `..` nor `..=` chains: `1..2..3` is a parse error. See [Q-precedence].

```c
// src/parser.c, as it is
typedef enum {
  PREC_NONE,
  PREC_ASSIGNMENT, // =
  PREC_OR,         // or || ??
  ...
```

```diff
   PREC_ASSIGNMENT, // =
+  PREC_RANGE,      // .. ..=
   PREC_OR,         // or || ??
```

The `..` in an array pattern, `[a, b, ..]`, is read by `arrayPattern` and not by the expression parser, so it is not affected. A pattern and an expression are never in the same place.

### Part B: The `Range` type

A range is a value, so it can be kept, passed to a function and looped over more than once:

```kirby
let ids = 1..=5;

for (id in ids) { @println(id); }
for (id in ids) { @println(id * 2); }   // starts again from 1
```

It is a struct in `stdlib/stdlib.krb`, next to `Date`:

```kirby
struct Range[T: Ord] {
    pub var start: T;
    pub var end: T;
    pub var inclusive: bool;
}
```

`0..3` is `Range { start: 0, end: 3, inclusive: false }`, and `0..=3` is the same with `inclusive: true`. The compiler builds that struct when it reads the operator. A range is not changed by a loop, because the loop keeps its own counter, so it does not matter whether two variables hold the same range.

One struct with a flag is simpler than two types, and a function that takes a `Range[i64]` accepts both kinds. It also makes the odd cases easy to see: `3..=3` is one number and `3..3` is none. Whether to use two types is [Q-type].

The bound `T: Ord` is on the struct, because an impl's type parameters take their bounds from the struct (`An impl's type parameters take their bounds from the struct.`, verified). Every whole number type implements `Ord` in `stdlib/stdlib.krb`. I wrote this struct and its two methods in a program and ran them against a build of `from_commit`: `contains` and `is_empty` gave the answers in Part D, for an `i64` range and a `Range[u8]`.

The fields are `pub var`, so a program can read `r.start` and `r.end`, and can also assign to them. Assigning to a field of a struct made with `let` is allowed today (verified with `r.start = 3;`), so a range made with `let` can be changed too. A loop that already started is not affected, since it keeps its own counter and end.

### Part C: Loops over ranges

With the loop of the [For-Each Proposal] Part A, a range is a collection:

```kirby
for (i in 0..3) {
  @println(i);   // 0, 1, 2
}

for (i in 0..=3) {
  @println(i);   // 0, 1, 2, 3
}
```

- `i` has the type of the ends. It is a new variable for each pass, with the same rules for `var` and assigning as for arrays ([For-Each Proposal Q-binding]).
- `break` and `continue` mean what they mean in any `for`.
- The ends are evaluated once, before the loop. Changing a variable that was used as an end does not change the loop.
- A range in the loop head makes no struct and no array. It compiles to a counted loop with two hidden locals, and a range held in a variable is read for its three fields in the same way ([Q-loop]).

**An inclusive range cannot be written as `i <= end` and `i + 1`.** The step after the last number would not fit, as the problem statement shows for `u8`. The same would happen at the largest `i64`. So the two kinds compile differently:

```kirby
// what the compiler writes for  for (i in a..b) body
var counter = a;
while (counter < b) {
  let i = counter;
  body;
  counter = counter + 1;     // counter < b, so this always fits
}

// what the compiler writes for  for (i in a..=b) body
var counter = a;
if (counter <= b) {
  while (true) {
    let i = counter;
    body;                    // `continue` jumps to the next line
    if (counter == b) { break; }
    counter = counter + 1;   // counter < b, so this always fits
  }
}
```

This is Kirby written to show the shape. I ran the inclusive form by hand against a build of `from_commit`, for `253..=255` in a `u8` and for the last two numbers of an `i64`, and it counted to the end with no overflow. The compiler emits the same thing as bytecode with the instructions that exist. No new instruction is expected.

### Part D: Methods

A range gets a small set of methods in an `impl Range[T]` block in `stdlib/stdlib.krb`:

| Method               | Returns | Gives                                                     |
| -------------------- | ------- | --------------------------------------------------------- |
| `contains(self, x)`  | `bool`  | whether `x` is in the range, respecting `inclusive`       |
| `is_empty(self)`     | `bool`  | whether the range has no numbers                          |

`(0..10).contains(5)` is `true`, `(0..10).contains(10)` is `false`, and `(0..=10).contains(10)` is `true`. They use `cmp` from `Ord`, which the struct's bound gives them. (Update (2026-12-13): the [Ordering Proposal] makes `cmp` return an `Ordering`, so `contains` compares the result with `Ordering` variants and not with `0`.) The names are in snake case, like `to_lower` and `is_leap` in `stdlib/stdlib.krb`.

There is no `len` in the first version. The number of items in `0..=255u8` is 256, which does not fit a `u8`, and the number of items in `i64::MIN..=i64::MAX` does not fit any whole number type. What `len` should return is part of [Q-methods].

### Implementation Plan

This plan is preliminary. It names the parts of the code that are expected to change so the size of the work is visible.

#### Part 1: Scanner and parser

- `TOKEN_DOT_DOT_EQUAL` in `src/token.h` and `src/token.c`, and a case in `scanner.c` after `TOKEN_DOT_DOT`: `match(scanner, '=')`.
- `PREC_RANGE` in `src/parser.c`, and two rows in the rule table for `TOKEN_DOT_DOT` and `TOKEN_DOT_DOT_EQUAL` with an infix function, `range`. The right end is read with `parse_precedence(p, PREC_RANGE + 1)`, which is what makes it not chain.
- A new AST node, `NODE_RANGE`, with `start`, `end` and `inclusive`. It prints as `(range 0 3)` and `(range-inclusive 0 3)` in `krb parse`.
- A `..` in an expression where an operand is missing, such as `0..` or `..3`, is the existing `Expect expression.`

#### Part 2: Type checker

- Both ends are checked to be whole numbers of one type. A literal end takes the other end's type, by the same code that does it for `+` and `<`.
- The node has the type `Range[T]`, where `Range` is the struct in the standard library.
- Errors, as proposed text (not yet written in C): `A range needs whole number ends, got f64.` and `A range's ends must be the same type, got u8 and u16.`
- In a for-each loop, a collection of type `Range[T]` gives the binding type `T`.

#### Part 3: Standard library

- `struct Range[T: Ord]` and `impl Range[T]` with `contains` and `is_empty`, in `stdlib/stdlib.krb`.
- The compiler needs to find `Range` by name when it builds the struct. `Date` is the only struct there today, and nothing in the compiler looks one up by name, so this is a small piece of new code.

#### Part 4: Compiler

- `NODE_RANGE` compiles to a struct with three fields, the same way a struct literal does.
- A for-each loop over a `NODE_RANGE` written in the head skips the struct and keeps only the counter and the end in hidden locals. Over any other `Range[T]` it reads the fields once. Both use the shapes in Part C.
- The hidden locals are the same kind as the ones in the [For-Each Proposal] Part 3, and the [Tooling Data Proposal] and [Debugger Proposal] should not show them.

#### Part 5: Docs and tooling

- `docs/TYPES.md`, the changelog, `..=` in the VS Code grammar, and a snippet for a range loop.

## Impacts

### Existing Syntax Or Behavior

- `..` and `..=` between two expressions were syntax errors, so no valid program changes meaning.
- `Range` is a new name in the standard library. A program that declares its own `Range` struct would clash with it, the same question as for `Iterator` ([Q-name-clash] in the [Iterator Trait Proposal]).
- `TOKEN_DOT_DOT` is now used in two places, array patterns and ranges. The parser tells them apart by where it is.
- `..=` is a new token. Today `..=` can only come from a mistake, since `..` is always followed by `]` or `,` in a pattern.

### Related Proposals

- [For-Each Proposal] — Part B of it moves here. This proposal needs its Part A for the loop head, and nothing else.
- [Iterator Trait Proposal] — gives `for` a rule for any type through `Iterable`. A range is one of the standard library types it lists. This proposal does not need the traits to loop over a range ([Q-loop]).
- [Generic Types Proposal] — `Range[T]` is a generic struct, and `T: Ord` is a trait bound on it. Both are built.
- [Generic Traits Proposal] — `impl Display for Range[T]` and `impl Eq for Range[T]` are impls of a trait on a generic struct, which `docs/TYPES.md` says are not supported yet. A range prints as `Range instance` until then ([Q-display]).
- [Pattern Matching Proposal] — a range of values in an arm, `1..5 => ...`, would reuse the operator and its precedence. It would be a pattern, not a `Range` value, and is the [Range Patterns Proposal] ([Q-first-version] there left it out of the first version).
- [Destructuring Proposal] — `..` already means "and the rest" in an array pattern. A range uses the same token in an expression, where it means something else.
- [Rest Binding Proposal] and [Rest Position Proposal] — `..rest`, `[first, .., last]` and `[.., last]` are read by `arrayPattern`. In a pattern `..` is never an operator between two values, so the parser tells them apart by where they are.
- [Collection Methods Proposal] — `slice` could take a range ([Q-slicing]), and helpers such as `step_by` and `rev` would be built on iterators.
- [Lists Proposal] — the natives for slicing a list or array, `@list_slice` and `@arr_slice`, take two positions. A range could give them.
- [Sized Number Types Proposal] — Closed. The rule that a whole number literal takes the type of the other end is its rule for number literals.
- [Tooling Data Proposal] and [Debugger Proposal] — the loop's hidden locals have no name.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

A test is an `.argv` file: the arguments for `krb`, one per line. The program it runs is the file of the same name without `.argv`, written `$file` in the arguments. Language tests go in `tests/run/` and run with `run` and `$file`; parser tests go in `tests/parse/` and run with `parse` and `$file`. See `tests/README.md` in kirbylang.

##### NEW: tests/parse/ranges/range_exclusive.krb

```kirby
let r = 0..3;
```

###### Expected Outcome

Prints `(let r (range 0 3))`.

##### NEW: tests/parse/ranges/range_inclusive_precedence.krb

```kirby
let r = a + 1..=b * 2;
```

###### Expected Outcome

Prints `(let r (range-inclusive (+ a 1) (* b 2)))`. The ends are whole arithmetic expressions.

##### NEW: tests/parse/ranges/range_chained_errors.krb

```kirby
let r = 1..2..3;
```

###### Expected Outcome

Does not parse. The error is at the second `..`.

##### NEW: tests/parse/ranges/range_open_end_errors.krb

```kirby
let r = 1..;
```

###### Expected Outcome

Does not parse. The error is `Expect expression.`, at `;`. A second file, `range_open_start_errors.krb` with `let r = ..3;`, has the same error at `..`.

##### NEW: tests/run/ranges/range_for_exclusive.krb

```kirby
for (i in 0..3) {
  @println(i);
}
```

###### Expected Outcome

Prints `0`, `1`, `2` on separate lines.

##### NEW: tests/run/ranges/range_for_inclusive.krb

```kirby
for (i in 0..=3) {
  @println(i);
}
```

###### Expected Outcome

Prints `0`, `1`, `2`, `3` on separate lines.

##### NEW: tests/run/ranges/range_for_empty.krb

```kirby
let low = 5;
let high = 2;

for (i in 3..3) { @println(i); }
for (i in low..high) { @println(i); }
for (i in low..=high) { @println(i); }

@println("done");
```

###### Expected Outcome

Prints `done` only. The reversed ranges use variables, because two literals in that order are a compile error under the recommendation of [Q-empty].

##### NEW: tests/run/ranges/range_for_single_number.krb

```kirby
for (i in 7..=7) { @println(i); }
```

###### Expected Outcome

Prints `7` once.

##### NEW: tests/run/ranges/range_ends_evaluated_once.krb

```kirby
fun bound(label: string, n: i64): i64 {
  @println(label);
  return n;
}

for (i in bound("start", 0)..bound("end", 2)) {
  @println(i);
}
```

###### Expected Outcome

Prints `start`, `end`, `0`, `1`. The start is evaluated before the end, and neither is evaluated again.

##### NEW: tests/run/ranges/range_for_largest_u8.krb

```kirby
for (i in 253u8..=255u8) {
  @println(i);
}
```

###### Expected Outcome

Prints `253`, `254`, `255`, and no overflow error. The step after `255` is never run.

##### NEW: tests/run/ranges/range_for_largest_i64.krb

```kirby
let top = 9223372036854775807;

for (i in top - 1..=top) {
  @println(i);
}
```

###### Expected Outcome

Prints `9223372036854775806` and `9223372036854775807`. Also shows that `top - 1..=top` is `(top - 1)..=top`.

##### NEW: tests/run/ranges/range_for_break_continue.krb

```kirby
for (i in 0..=6) {
  if (i == 2) { continue; }
  if (i == 5) { break; }

  @println(i);
}
```

###### Expected Outcome

Prints `0`, `1`, `3`, `4`. In the inclusive form `continue` still goes to the check for the last number.

##### NEW: tests/run/ranges/range_literal_takes_other_end_type.krb

```kirby
let n: u8 = 3;

for (i in 0..n) {
  @println(@typeof(i));
}
```

###### Expected Outcome

Prints `u8` three times. The `0` is a `u8`, so neither end needs an annotation.

##### NEW: tests/run/ranges/range_value_loops_twice.krb

```kirby
let ids = 1..=3;

for (id in ids) { @println(id); }
for (id in ids) { @println(id * 10); }
```

###### Expected Outcome

Prints `1`, `2`, `3`, then `10`, `20`, `30`. A loop does not use up the range.

##### NEW: tests/run/ranges/range_fields.krb

```kirby
let r = 2..=5;

@println(r.start);
@println(r.end);
@println(r.inclusive);
```

###### Expected Outcome

Prints `2`, `5`, `true`.

##### NEW: tests/run/ranges/range_contains.krb

```kirby
@println((0..10).contains(5));
@println((0..10).contains(10));
@println((0..=10).contains(10));
@println((0..10).contains(-1));
```

###### Expected Outcome

Prints `true`, `false`, `true`, `false`.

##### NEW: tests/run/ranges/range_is_empty.krb

```kirby
let a = 0;
let b = 0;
let high = 5;
let low = 2;

@println((a..b).is_empty());
@println((a..=b).is_empty());
@println((high..low).is_empty());
```

###### Expected Outcome

Prints `true`, `false`, `true`.

##### NEW: tests/run/errors/range_float_ends_errors.krb

```kirby
for (i in 0.5..2.5) {
  @println(i);
}
```

###### Expected Outcome

Does not compile. The error says a range needs whole number ends and names `f64`.

##### NEW: tests/run/errors/range_mixed_types_errors.krb

```kirby
let a: u8 = 1;
let b: u16 = 5;

let r = a..b;
```

###### Expected Outcome

Does not compile. The error says the ends must be the same type and names `u8` and `u16`.

##### NEW: tests/run/errors/range_reversed_literals_errors.krb

```kirby
for (i in 10..0) {
  @println(i);
}
```

###### Expected Outcome

Follows [Q-empty]. Under the recommended answer (b) it does not compile, and the error says the range is empty and that ranges do not count down. Under (a) the test is deleted, and under (c) it is a run time error.

## Questions

### **Q:** Is a range a value, or only part of a loop head?

<!-- [Q-type]: #q-is-a-range-a-value-or-only-part-of-a-loop-head -->

**Status:** Open

Options: (a) Only the loop head. `for (i in 0..3)` works and `let r = 0..3;` does not. No type is needed, and nothing is built. Smallest, but a range can not be passed to a function, kept, or have a method. (b) A value of one generic struct, `Range[T]`, with a flag for inclusive, as in Part B. (c) A value of two structs, `Range[T]` and `RangeInclusive[T]`, as Rust does. Each is simpler by itself, but a function that wants "any range of numbers" needs both, and the two share every method. (d) A new built-in type in the compiler. Does what (b) does, with its own heap object and instructions, and gives up the idea that the standard library is written in Kirby.

(b) is the recommendation. It needs nothing that is not built, and the struct's three fields are all that [Q-slicing] and a later `Iterable` impl would need to read.

### **Q:** Which types can the ends have?

<!-- [Q-ends]: #q-which-types-can-the-ends-have -->

**Status:** Open

Options: (a) Whole numbers only: `i8` to `i64` and `u8` to `u64`. A loop over them always works and always ends. (b) Any `Ord` type can be in a range, and only whole numbers can be looped over. `0.5..2.5` or two `Date`s would work for `contains`, and a loop over them would be a compile error, since there is no "next" decimal. (c) Any `Ord` type, and a loop needs a trait that gives the next value.

(a) is the recommendation. The issue only has whole numbers, and (b) can be added later without breaking a program that works under (a).

### **Q:** What does a range with the start after the end do?

<!-- [Q-empty]: #q-what-does-a-range-with-the-start-after-the-end-do -->

**Status:** Open

The issue leaves ranges that count down out of scope. `10..0` still has to mean something, since a program can write it. Options: (a) It is empty, and a loop over it runs zero times. The same as `3..3`, and what Rust does. A program that wanted to count down gets no error, only an empty loop. (b) The same as (a), and a compile error when both ends are number literals and the start is above the end, as Kirby does for an array index past the end (`Index 2 is out of range for [i64; 2].`, [Lists Proposal]). `10..0` is caught and `a..b` is not. (c) A run time error for any range with the start above the end. It catches `a..b` too, but a range built from computed values that happens to be reversed would stop the program instead of doing nothing.

(b) is the recommendation. The likely mistake is a literal countdown, and it is the one the compiler can see. `5..5` stays valid and empty. The tests below use variables where they want an empty range.

### **Q:** Where does `..` bind?

<!-- [Q-precedence]: #q-where-does--bind -->

**Status:** Open

Options: (a) Looser than every operator except `=`, as in Part A, so `0..n + 1` reads as expected and each end can be any expression. It is Rust's place for `..`, between `=` and `||`. It does not chain. (b) Looser than `+` and `-` and tighter than comparison, so `a..b < c` is `(a..b) < c`, which is a type error, and `a..b + 1` is `a..(b + 1)`. A range can not hold a comparison or `and`/`or` without parentheses, which a range of whole numbers never needs. (c) Any end that is not a name, a literal or a call needs parentheses, as in `0..(n + 1)`. No surprise, and more to write.

(a) is the recommendation, with `PREC_RANGE` just above `PREC_ASSIGNMENT`. Rust has the same order, and anyone who has read `0..n + 1` there reads it the same here.

### **Q:** Does the loop need a trait?

<!-- [Q-loop]: #q-does-the-loop-need-a-trait -->

**Status:** Open

The issue guesses at "some kind of trait like `Iter` that wouldn't be specific to Range". That trait is the [Iterator Trait Proposal]. It needs associated types and `Option[T]`, which are several steps away in the [ROADMAP](../../ROADMAP.md). Options: (a) The compiler loops over a `Range[T]` as it does over an array, with the shapes in Part C and no trait. The loop is available as soon as the loop head is. The range also implements `Iterable` in the standard library once the traits exist, so a generic function that takes any `Iterable[Item = T]` accepts a range. The two paths give the same numbers. (b) The loop works through `Iterable` only. No special case in the compiler, and ranges wait until associated types and `Option[T]` are built. (c) Only a range written in the loop head is looped, and a range in a variable is an error until (b).

(a) is the recommendation. A counted loop is the most common loop in the language, and it should not wait for associated types, and should not call `next` and build an `Option` on every pass.

### **Q:** What methods does a range get, and what does `len` return?

<!-- [Q-methods]: #q-what-methods-does-a-range-get-and-what-does-len-return -->

**Status:** Open

Part D has `contains` and `is_empty`. Both are in an `impl Range[T]` block, which works today for a generic struct. Options for `len`: (a) Leave it out. A loop and `contains` cover the common uses. (b) `len(self): u64`. Every range of a type up to 32 bits fits, and so does every range of `i64` or `u64` but one: `0..=u64::MAX` has 2^64 items, one more than a `u64` holds. (c) `len(self): Option[u64]`, with `None` when it does not fit. Exact, and waits for `Option[T]`. (d) A `len` that returns the type of the ends. It fails for `0..=255u8`, which has 256 items, and for `-100i8..100i8`, which has 200 items when an `i8` stops at 127.

Counting the items takes `end - start`, which has the same overflow problem as (d), so (b) would need to widen both ends first with `as`. (a) is the recommendation for the first version, and (c) once `Option[T]` exists.

### **Q:** Is a range printed as `0..3`?

<!-- [Q-display]: #q-is-a-range-printed-as-03 -->

**Status:** Open

`@println(0..3)` prints `Range instance`, like any struct without `Display`. Options: (a) Leave it until the [Generic Traits Proposal] allows `impl Display for Range[T]`. Then `0..3` prints as `0..3` and `0..=3` as `0..=3`. (b) Make `Range` a special case in the printer. Works now, and is one more thing the generic traits proposal would remove.

(a) is the recommendation. `Eq` has the same problem. Until then `==` on two ranges is whatever `==` does for any struct.

### **Q:** Can a range slice a list?

<!-- [Q-slicing]: #q-can-a-range-slice-a-list -->

**Status:** Open

The [For-Each Proposal] said a range "might later be a value of its own (for slicing)". Today `xs.slice(0, 2)` takes two positions (verified for a list), and `xs[1..3]` is a parse error: `Expect ']' after index.` Options: (a) Not in this proposal. (b) `xs[1..3]` is a copy of the items, like `slice`, and is a list for a list and an array for an array. (c) `xs.slice(1..3)` as a second form of the method. Needs the same checks as the two number form for a start past the end.

(a) is the recommendation. (b) is the most used form in other languages and belongs in its own proposal, since it changes what `[` accepts and what a slice of an array is.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Range**: A run of whole numbers from a start to an end, written `a..b` or `a..=b`.
- **Exclusive range**: A range that stops before its end. `0..3` has 0, 1 and 2.
- **Inclusive range**: A range that includes its end. `0..=3` has 0, 1, 2 and 3.
- **Empty range**: A range with no numbers, such as `3..3` or `5..2`.
- **Token**: A piece of source text the scanner reads as one unit, such as `..`.
- **Operand**: A value an operator works on. In `0..3`, the operands are `0` and `3`.
- **Precedence**: Which operator is applied first when there are several, as `*` before `+`.
- **Hidden local**: A variable the compiler makes for itself that the program can not name.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[For-Each Proposal]: ../for-each/PROPOSAL.md
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Generic Traits Proposal]: ../generic-traits/PROPOSAL.md
[Associated Types Proposal]: ../associated-types/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Range Patterns Proposal]: ../range-patterns/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Rest Binding Proposal]: ../rest-binding/PROPOSAL.md
[Rest Position Proposal]: ../rest-position/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Ordering Proposal]: ../ordering/PROPOSAL.md
[Lists Proposal]: ../lists/PROPOSAL.md
[Sized Number Types Proposal]: ../sized-number-types/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Debugger Proposal]: ../debugger/PROPOSAL.md

<!-- Other proposals' questions -->

[For-Each Proposal Q-binding]: ../for-each/PROPOSAL.md#q-can-the-loop-variable-be-assigned-to-and-can-it-have-a-type
[Q-first-version]: ../pattern-matching/PROPOSAL.md#q-which-patterns-are-in-the-first-version
[Q-name-clash]: ../iterator-trait/PROPOSAL.md#q-do-the-names-clash-with-a-programs-own

<!-- Questions -->

[Q-type]: #q-is-a-range-a-value-or-only-part-of-a-loop-head
[Q-ends]: #q-which-types-can-the-ends-have
[Q-empty]: #q-what-does-a-range-with-the-start-after-the-end-do
[Q-precedence]: #q-where-does--bind
[Q-loop]: #q-does-the-loop-need-a-trait
[Q-methods]: #q-what-methods-does-a-range-get-and-what-does-len-return
[Q-display]: #q-is-a-range-printed-as-03
[Q-slicing]: #q-can-a-range-slice-a-list
