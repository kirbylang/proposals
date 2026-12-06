---
status: Draft
category: feature
created: 2026-09-20
from_commit: c21e183b
---

# Proposal: Pattern Matching

This proposal adds a `match` expression to Kirby. It picks the first arm whose pattern fits a value, and the value of the whole `match` is the value of that arm. It is heavily influenced by Rust. The only sketch of it is a short example in [Issue #39], the enums issue, so this skeleton is mostly a set of questions. It builds on the patterns from the [Destructuring Proposal].

**Where it stands.** The first version is built in `from_commit`, in six steps: the `match` expression, a check that every value and every arm can be reached, struct and tuple patterns, literals inside patterns, list and array patterns, and enum variant patterns (plain variants only, because enums have no values inside a variant yet). `@panic` also ends a path, which `match` needed. Every question below is answered, and each answer says what was built. The text of the proposal keeps the design as it was written, and the Implementation Plan and Testing Plan say what exists now.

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

Kirby chooses between alternatives with `if` and `else`, which is already an expression. Choosing between many values means a chain of comparisons, and there is no way at all to choose by the shape of a value:

```kirby
fun describe(n: f64): string =
  if (n == 0) "zero" else if (n == 1) "one" else "many";
```

That works (verified against `0ace1301`, the commit before `match` was built). It does not scale, it cannot take a value apart, and nothing checks that every case was handled.

[Issue #39] has the only sketch of `match`, inside an enum example that says the syntax does not exist yet:

```kirby
impl Display for Colors {
  fun to_string(self): string {
    // Nonexistant pattern matching syntax
    match self {
      Red => "Red",
      Green => "Green",
      Blue => "Blue",
    }
  }
}
```

It also says "Destructuring needed for pattern matching also doesn't exist yet." That is the [Destructuring Proposal].

The sketch did not work before this proposal was built. Verified against a clean build of `0ace1301`, `match x { 1 => @println("one"), }` reports `Error at 'match': Expect ';' after expression.` because `match` is an ordinary word.

Several things that already exist shape the design. Each was verified:

- **`if` is an expression, and its condition is in parentheses.** `if (cond) a else b` has a value, and its branches are expressions. `while (...)` and `for (...)` also use parentheses.
- **A `{` after an expression starts a struct literal.** The parser treats `{` as an infix operator of call strength (`[TOKEN_LEFT_BRACE] = {blockExpr, struct_, PREC_CALL}` in `src/parser.c`). So `var x = 1; x { y: 2 };` reports `Unknown struct 'x'.`, and `self { x: 1 }` inside a method reports `Only a struct name can be initialized with '{'.` The sketch's `match self {` would read `self {` the same way if the value after `match` is parsed as an ordinary expression. See [Q-scrutinee].
- **`=>` is already a token,** `TOKEN_FAT_ARROW`, used in function types like `fun (f64) => f64`.
- **Some pattern symbols are not tokens.** A single `|` is a scanner error (`||` is the `or` operator) and `..` does not exist (a single `.` does). `@` at the start of a word means a native function, so `name @ pattern` from Rust would clash.
- **`match`, `enum`, and `_` were valid variable names at `0ace1301`.** `var match = 2;` and `var _ = 3;` both work. No `.krb` file in the repository uses `match` or `_` as a name.
- **The type checker compares types by exact equality.** There is no subtype rule that would let two arms of different types meet at a common type. The one exception is a whole number literal, which takes the kind of the other `if`/`else` branch, so `if (c) 1 else 2.5` is an `f64`.
- **`==` on numbers and strings compares by value.** `"a" + "b" == "ab"` is `true`. Objects such as arrays and structs compare by identity.

## Proposed Changes

### The `match` expression

```kirby
match (value) {
  pattern => expression,
  pattern => expression,
}
```

- The value is worked out once. The arms are tried from the top. The first arm whose pattern fits gives the value of the `match`.
- It is an expression, so it can be a function's last expression or the initializer of a `let`.
- Every arm's expression must have the same type, and that is the type of the `match`.
- Arms are separated by commas and a trailing comma is allowed, as in the sketch. This is the general rule for lists in the [Trailing Commas Proposal].
- The value is written in parentheses, like the condition of `if`, `while` and `for` ([Q-scrutinee]). More about arm syntax is [Q-arm-syntax].

```kirby
fun describe(n: f64): string {
  match (n) {
    0 => "zero",
    1 => "one",
    _ => "many",
  }
}
```

### Patterns

Patterns are the ones from the [Destructuring Proposal], plus patterns that can fail to fit. They can be added in stages, according to what each one depends on:

- **Needs nothing new.** A literal (`1`, `"a"`, `true`), a name that takes whatever value is there, and the placeholder `_`, which the destructuring work built (`NODE_PATTERN_WILDCARD`).
- **Built by the destructuring work.** Struct patterns, list and array patterns, and tuple patterns, all of which can be nested. Tuple struct patterns follow the [Tuple Structs Proposal].
- **Needs enums.** A variant, with or without patterns for the values it carries, like `Colors::Red` or `Shape::Circle(radius)`. See the [Enums Proposal]. The enum name is always written in front of the variant ([Q-bare-variants]). Only plain variants exist so far, because enums cannot carry values yet.
- **Left out of the first version.** A condition on an arm (`pattern if (condition)`), several patterns for one arm, a range of values, and a name that also captures the whole value. Each has its own proposal: the [Match Guards Proposal], the [Match Alternatives Proposal], the [Range Patterns Proposal] and the [Binding Patterns Proposal]. See [Q-first-version].

### Checking that every case is handled

A `match` has to have an arm for every possible value, or the program does not compile. A name or `_` catches everything not handled before it. How this works for each type is in [Q-exhaustive].

The reverse is also an error: an arm that can never run, because the arms before it already handle every value it fits, does not compile ([Q-unreachable]). This holds for a `match` used as a statement too.

### Patterns that can fail

The destructuring work already has a pattern that can fail: a pattern for a list or an array, `[a, b]`. For a fixed size array `[T; n]` the checker knows the length, so a pattern of the wrong length is a compile error. For a list `[T]` the length is only known at run time, so `let [a, b] = list;` stops the program with `Expected a list with 2 items, got a list with 3 items.` if the list is the wrong length. A pattern can also end with `..` to fit a value with at least that many items, as in `[a, b, ..]`.

Before `match`, that was the only case, and the compiler had no name for it. The type checker sets a flag on the array pattern node (`checkLength`), and the compiler emits one of two instructions that stop the program when the length is wrong (`OP_ASSERT_LENGTH` and `OP_ASSERT_MIN_LENGTH`, named `OP_CHECK_*` before this proposal was built). Enum variants and literals can also fail, and `match` needs a different reaction to a failure: it tries the next arm instead of stopping.

What was built:

- The compiler asks `patternCanFail` of each pattern. It is true for a literal, a variant, an array pattern that tests its length, and any pattern with a part that can fail.
- The compiler has two families of instructions for a failing part. One stops the program, for `let` and `var`: `OP_ASSERT_LENGTH` and `OP_ASSERT_MIN_LENGTH`. The other leaves a `bool`, and the arm jumps to the next one when it is false, for `match`: `OP_TEST_LENGTH` and `OP_TEST_MIN_LENGTH`. A literal or a variant is tested with `OP_EQUAL`.
- What `let` and `var` do with a pattern that can fail is [Q-refutable].
- The names of the pattern node and the instructions are [Q-pattern-names].
- Where `..` can go, and whether it can have a name, is [Q-rest-position], and is answered by the [Rest Binding Proposal] and the [Rest Position Proposal].

### Goals and Non Goals

What this proposal covers:

- A `match` expression with arms of `pattern => expression`
- Literal, name, and placeholder patterns
- The destructuring patterns, and enum variant patterns, in `match` arms
- Type checking the patterns against the value, and the arms against each other
- Checking that every case is handled
- Knowing which patterns can fail, and reacting to a failure by trying the next arm
- Refusing an arm that can never run
- A call to `@panic` ending a path, so an arm or a branch can stop the program instead of giving a value
- Compiling to the instructions Kirby already has where possible

The following is intentionally left out of scope for this proposal:

- `if let`, `while let`, and `let ... else`
- Arm conditions, several patterns per arm, ranges, and capturing patterns. They are the [Match Guards Proposal], [Match Alternatives Proposal], [Range Patterns Proposal] and [Binding Patterns Proposal] ([Q-first-version])
- Making matching fast, for example by building a decision tree instead of trying arms in order
- Matching on the type of a value at run time

### Implementation Plan

This is what was built, in the order it was delivered. Names are the ones in the code.

#### Part 1: Scanner

- A `match` keyword, `TOKEN_MATCH`, in `identifierType` in `src/scanner.c`. It is a reserved word ([Q-keyword]).
- No other token. `=>` and `..` already exist, and `_` is read as a placeholder by the parser inside a pattern ([Q-wildcard]).

#### Part 2: Parser and AST

- `NODE_MATCH` holds the value and a list of arms (`MatchArmNode`), each a pattern and a body. It is read as a prefix expression, the same way `if` is. The value is read between `(` and `)`, so the `{` after `)` starts the arms and is not a struct literal. A `match` at the start of a statement needs no `;`, as `if` does.
- The pattern nodes the [Destructuring Proposal] built are kept: `NODE_PATTERN_NAME`, `NODE_PATTERN_WILDCARD`, `NODE_PATTERN_STRUCT`, `NODE_PATTERN_TUPLE` and `NODE_PATTERN_ARRAY`. Two new kinds were added, `NODE_PATTERN_LITERAL` and `NODE_PATTERN_VARIANT` (`Color::Red`). The parser sets a flag while it reads the pattern of an arm, and a literal or a variant is only a pattern there. In a `let` or `var` a literal is `Expect a pattern.` and a variant is `A variant pattern can only be an arm of a match.`

#### Part 3: Type checker

- `typchkInferMatch` infers the value, checks each pattern against it with `typchkCheckPattern`, checks each arm's body with the pattern's names in scope, and requires one type across the arms. A literal of a different kind of value than its part is `This pattern is a string, but the value it is matched against is an i64.` A number literal against a number type of another kind, such as `1.5` against an `i64`, still reads `Expected i64, got f64.` It was left that way on purpose in December 2026, because a float literal can still adapt to a float type.
- `src/match_check.c` checks that every value and every arm can be reached, with Maranget's usefulness algorithm ([Q-exhaustive], [Q-unreachable]). The matched type is described as a shape: `bool` (two values), an enum (one value per variant), a tuple, a struct, or an array of known length of 32 items or fewer (one value built from its parts), or a list (one case for each length up to the longest pattern, and one for all longer lists, each made of its items), or anything else (open: numbers, strings and longer arrays have too many values to list). Each arm becomes a pattern of that shape. A struct whose members are not reliable, or a generic one, is only guarded at run time.
- A fixed size array pattern of the wrong length is a compile error, in `match` and in `let`.
- `typchkIsPanicCall` lets `@panic` end a path in the type checker and in the definite assignment check ([Q-panic]).

#### Part 4: Compiler

- The value is kept in a hidden temporary. Each arm is compiled as tests followed by a jump. `compilePatternTests` reads each part that can fail from the temporary, with the same instructions a `let` uses (`OP_GET_TUPLE_ITEM`, `OP_GET_PROPERTY`, `OP_GET_FIXED_INDEX`), and tests it with `OP_EQUAL`, `OP_TEST_LENGTH` or `OP_TEST_MIN_LENGTH`. Each failed test jumps to the next arm. The names of the pattern are declared only after every test passed, so no hidden local exists at a jump. The result is left on the stack like an `if` expression.
- If no arm fits, `OP_NO_MATCH` stops the program. The checker makes that impossible for a `match` it understands, so it is only a guard.
- A variant is compared with `OP_EQUAL`, so a custom `impl Eq` does not change it, and a numbered enum is matched by variant, not by number.

#### Part 5: Docs and tooling

- `match` and `=>` in the VS Code grammar, a hover for `match`, and a snippet.
- The book (`book/src/basics.md`), the opcode reference, the AST reference and the changelog.

## Impacts

### Existing Syntax Or Behavior

- `match` becomes a reserved word ([Q-keyword]). It was a valid variable name before, so a program that uses it as a name stops compiling. Nothing in this repository does. `var match = 1;` then reports `Expect variable name.`, the same error that `var enum = 1;` reports today (verified). `_` is not reserved: it is a placeholder only inside a pattern, and stays an ordinary name elsewhere ([Q-wildcard]), so a `match` arm can use it as a catch-all without changing any program. The [Pipeline Proposal] adds a second place where `_` is special, the right side of `|>`. A catch-all arm is a pattern, so it is not affected.
- `=>` is already a token, so no change to the scanner is needed for it.
- `if`, `else`, and the comparison operators are unchanged, and `if` chains keep working.
- A `{` after an expression is still a struct literal. The value after `match` is in parentheses, as the condition of `if (...) {` already is, so the `{` after the closing `)` does not need a special rule ([Q-scrutinee]). A struct literal inside the parentheses, `match (Box { value: 1 }) { ... }`, is an ordinary expression.

### Related Proposals

- [Destructuring Proposal] — this proposal depends on it. The patterns and their AST nodes are shared. It also settled the meaning of `_` for patterns ([Q-wildcard]). Its answer about list and array patterns that do not fit ([Q-array-mismatch]) is that a plain `let` stops the program, and in a `match` an arm that does not fit falls through to the next. What `let` does with a pattern that can fail is [Q-refutable], and the names of its instructions are [Q-pattern-names].
- [Rest Binding Proposal] and [Rest Position Proposal] — they answer [Q-rest-position]: a name for the rest, and `..` at the start or in the middle. A pattern in an arm is the same pattern, so `[first, ..rest]` and `[first, .., last]` work in arms with no change to `match`. Tuple and struct patterns stay as they are ([Q-tuple-rest]).
- [Enums Proposal] — the main reason for this proposal. An enum with values inside a variant cannot be used without it. Fieldless enums can be used with `==` alone.
- [Tuples Proposal] and [Tuple Structs Proposal] — their patterns depend on them.
- [Unimplemented Proposal] — `???` type-checks only where an expected type exists, and `if` branches are not such a place. Whether arms are one is [Q-arms-expected]. `@panic` ends a path now as a special case in the checker ([Q-panic]), which that proposal describes as a problem for `???`. The [Never Type Proposal] is the general fix.
- [Never Type Proposal] — a function that always panics does not end a path, and neither does a `???`. A never type would fix both, and `@panic` would stop being a special case.
- [Lists Proposal] — a pattern for a list or array has a fixed length, or at least that length when it ends with `..`. It always fits a fixed size array `[T; n]` of that length, or one that is long enough with `..`, and a list `[T]` is covered when its arms cover every length: `[]` and `[first, ..]` together do, with no catch-all. A longer array, or one whose length is a type parameter, needs a catch-all (a name, `_` or `[..]`). The syntax `[a, b]` stands for both types, as the literal `[1, 2]` does, and that is why naming the pattern is hard ([Q-pattern-names]).
- [List Literals Proposal] — Draft. It makes a bare literal a list and adds `; _` for an array literal, so the list/array choice for `[1, 2]` is no longer only the expected type. The test `match_list_pattern_picks_by_length` writes `let values: [i64] = [1, 2];` because a bare `[1, 2]` is an array today. After that proposal `let values = [1, 2];` is a list, and `[1, 2; _]` is the array whose `_` arm can't be reached. The pattern syntax `[a, b]` is unchanged.
- [Generic Types Proposal] — matching an `Option[T]` needs generic enums. A literal pattern compares with `==`, so it depends on how `==` behaves (10.4 there).
- [Sized Number Types Proposal] — Closed. A whole number literal takes the expected kind where its value fits, and is an `i64` otherwise. A literal pattern like `1` should follow the same rule and take the kind of the value being matched, so `1` matches a `u8` or an `f64`.
- [Macros Proposal] — macros are described as ordinary Kirby code working on syntax as data. `match` and enums would be the natural way to write that code.
- [Tooling Data Proposal] and [Debugger Proposal] — each arm introduces local variables.
- [Result Proposal] — the main way to take a `Result` apart. Its `?` operator compiles to a test of the variant and an early return, the same shape as a `match` arm, and should reuse this proposal's compiler work.
- [Pipeline Proposal] — `_` is also the placeholder of `|>`, but only in an expression. A pattern, including a catch-all arm, keeps `_` as "ignore this". A `match` can be the right side of a pipe: `value |> match (_) { ... }`.
- [Ranges Proposal] — `a..b` and `a..=b` in expressions. A range of values in an arm would reuse the operators, and is part of [Q-first-version].
- [For-Each Proposal] — a pattern in a loop head (`for ((key, value) in map)`) uses the patterns from the [Destructuring Proposal]. `in` has the same reserved word question as `match` ([Q-keyword-in]).
- [Trait Types Proposal] — getting a struct back out of a trait typed value would need a type pattern ([Q-downcast]).
- [Trailing Commas Proposal] — a trailing comma after the last arm follows the rule that every list may end with one.
- [Formatter Proposal] — prints a comma after the last arm when it breaks the `match` over lines ([Q-trailing-format] there). A `match` also needs its own formatting rule when it lands.
- [Mut Proposal] — a name bound in a `match` arm follows the same rule as in a `let` pattern ([Mut Proposal Q-patterns]).
- [Match Guards Proposal], [Match Alternatives Proposal], [Range Patterns Proposal] and [Binding Patterns Proposal] — the patterns that the first version leaves out ([Q-first-version]). Each builds on this proposal.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests cover valid and invalid parser, compiler and run time cases. The headings below are the tests of the first version that matter most, under the names they have. There are about 80 programs in `tests/run/match/` and 24 in `tests/parse/match/` (list, array, tuple, struct, literal and enum variant patterns, unreachable arms, scope, and `@panic` in `tests/run/native_functions/`). Plain variant tests are in `tests/run/match/match_enum_variant_*`. Tests for variants with values are in the [Enums Proposal].

##### Built: tests/run/match/match_number_literals.krb

```kirby
fun describe(n: f64): string {
  match (n) {
    0 => "zero",
    1 => "one",
    _ => "many",
  }
}

fun main(): unit {
  @println(describe(0));
  @println(describe(1));
  @println(describe(7));
}
```

###### Expected Outcome

Prints `zero`, `one`, `many`. Exit code 0.

##### Built: tests/run/match/match_string_and_bool_literals.krb

```kirby
fun main(): unit {
  let s = "a" + "b";

  let result = match (s) {
    "ab" => 1,
    _ => 0,
  };

  @println(result);
}
```

###### Expected Outcome

Prints `1`. The string was built at run time, so this checks that strings are compared by value.

##### Built: tests/run/match/match_bool_both_cases.krb

```kirby
fun main(): unit {
  let flag = true;

  @println(match (flag) {
    true => "yes",
    false => "no",
  });
}
```

###### Expected Outcome

Prints `yes`. Compiles without `_`, because `true` and `false` are every value a `bool` can have ([Q-exhaustive]).

##### Built: tests/run/match/match_name_binds_value.krb

```kirby
fun main(): unit {
  @println(match (5) {
    0 => 0,
    n => n + 1,
  });
}
```

###### Expected Outcome

Prints `6`. The name `n` takes the value.

##### NEW: tests/run/match/match_first_arm_wins.krb

```kirby
fun main(): unit {
  @println(match (1) {
    1 => "first",
    _ => "second",
  });
}
```

###### Expected Outcome

Prints `first`.

##### Built: tests/run/match/match_integer_without_catch_all_errors.krb

```kirby
fun main(): unit {
  @println(match (1) {
    0 => "zero",
  });
}
```

###### Expected Outcome

Compile error `This match doesn't cover every i64 value. Add a '_' arm.` Exit code 65. The check works on types, so it cannot name one number that is missing. See [Q-exhaustive].

##### Built: tests/run/match/match_arm_types_differ_errors.krb

```kirby
fun main(): unit {
  @println(match (1) {
    0 => "zero",
    _ => 1,
  });
}
```

###### Expected Outcome

Compile error that the arms have different types. Exit code 65.

##### Built: tests/run/match/match_pattern_type_mismatch_errors.krb

```kirby
fun main(): unit {
  @println(match (1) {
    "a" => 1,
    _ => 2,
  });
}
```

###### Expected Outcome

Compile error `This pattern is a string, but the value it is matched against is an i64.` Exit code 65.

##### Built: tests/parse/match/match_missing_parentheses_errors.krb

```kirby
fun main(): unit {
  let n = 1;

  @println(match n {
    _ => 0,
  });
}
```

###### Expected Outcome

Compile error. Exit code 65. The value after `match` has to be in parentheses ([Q-scrutinee]).

##### Built: tests/parse/match/match_value_is_any_expression.krb

```kirby
struct Box {
  pub var value: f64;
}

fun main(): unit {
  @println(match (Box { value: 4 }) {
    Box { value } => value,
  });
}
```

###### Expected Outcome

Prints `4`. A struct literal inside the parentheses is an ordinary expression.

##### Built: tests/run/match/match_bool_missing_case_errors.krb

```kirby
fun main(): unit {
  let flag = true;

  @println(match (flag) {
    true => "yes",
  });
}
```

###### Expected Outcome

Compile error `This match doesn't cover false. Add an arm for it or a '_' arm.` Exit code 65. See [Q-exhaustive].

##### Built: tests/parse/match/match_is_reserved_errors.krb

```kirby
fun main(): unit {
  var match = 1;
}
```

###### Expected Outcome

Compile error `Expect variable name.`, as `var enum = 1;` has. Exit code 65. Before `match` was built this program compiled, so the change is a **Breaking** entry in `docs/CHANGELOG.md`.

##### Built: tests/run/match/match_list_pattern_picks_by_length.krb

```kirby
fun main(): unit {
  let values: [i64] = [1, 2];

  @println(match (values) {
    [a, b] => a + b,
    _ => 0,
  });
}
```

###### Expected Outcome

Prints `3`. A list with a different length takes the `_` arm. The type is written out because `[1, 2]` on its own is an array `[i64; 2]`, whose length the checker knows, so there a `_` arm after `[a, b]` is `This arm can never run, because earlier arms already cover every value it fits.`

##### Built: tests/run/match/match_list_pattern_rest_takes_any_extra_items.krb

```kirby
fun main(): unit {
  let values: [i64] = [1, 2, 3];

  @println(match (values) {
    [a, b, c, d, ..] => a + b + c + d,
    [a, ..] => a,
    _ => 0,
  });
}
```

###### Expected Outcome

Prints `1`. The first arm needs at least four items, so it does not fit and the match tries the next arm instead of stopping the program.

##### Built: tests/run/match/match_struct_pattern_takes_value.krb

```kirby
struct Box {
  pub var value: f64;
}

fun main(): unit {
  let box = Box { value: 4 };

  @println(match (box) {
    Box { value } => value,
  });
}
```

###### Expected Outcome

Prints `4`. Compiles without `_`, because a struct pattern that lists every field always fits.

## Questions

### **Q:** Does the value after `match` need parentheses?

<!-- [Q-scrutinee]: #q-does-the-value-after-match-need-parentheses -->

**Status:** Answered

The sketch writes `match self {`. Read as an ordinary expression, `self {` is the start of a struct literal, and fails today with `Only a struct name can be initialized with '{'.` (verified with `self { x: 1 }` in a method). Rust has the same trap and avoids it by not allowing struct literals in that position.

Options: (a) Require parentheses, `match (self) {`, like `if (...)`, `while (...)`, and `for (...)`. It needs no special rule in the parser and is consistent with the rest of Kirby. (b) No parentheses, and the parser does not treat `{` as a struct literal while reading the value. It matches the sketch and Rust, but the parser needs a mode for it, and `match Box { value: 1 } {` would not work without wrapping the literal in parentheses. (c) No parentheses, and the value can only be a name or a call. Simple, and limiting.

The examples in this proposal use (a).

#### Answer

(a), decided 2026-12-05. The value is in parentheses: `match (self) { ... }`. It follows `if (...)`, `while (...)` and `for (...)`, so the parser needs no mode for it.

What other languages do, from pages read for this question (current pages, not pinned to a commit):

- Rust writes no parentheses, and its grammar for the value is "Expression except StructExpression" ([match expressions](https://doc.rust-lang.org/reference/expressions/match-expr.html)). That is the trap described above, avoided by a rule in the grammar.
- Kotlin writes `when (x) { ... }` ([control flow](https://kotlinlang.org/docs/_llms/control-flow.txt)) and Zig writes `switch (x) { ... }` ([zig.guide](https://zig.guide/language-basics/switch)).
- Python has no parentheses and no braces: `match x:` ends in a colon ([PEP 634](https://peps.python.org/pep-0634/)). Swift and Gleam have no parentheses either. That was not read for this question.

### **Q:** Are variant names written in full in patterns?

<!-- [Q-bare-variants]: #q-are-variant-names-written-in-full-in-patterns -->

**Status:** Answered

The sketch writes `Red => "Red"`, with the variant name on its own. But a name on its own in a pattern already means "take the value and call it this", as in `n => n + 1`. `Red => "Red"` would then match everything, and `Red` would be a new variable. Rust has the same trap and requires the enum name unless the variants are brought into scope.

Options: (a) Always write the enum name, `Colors::Red => "Red"`. It is clear and matches how the value is written elsewhere. (b) Let the checker resolve a bare name as a variant when the value being matched is an enum with a variant of that name. It is short, but a typo in a variant name silently becomes a catch-all variable. (c) A separate way to bring variants into scope, which depends on the [Modules Proposal].

The [Enums Proposal] writes a variant as `Colors::Red` when a value is built ([Q-variant-access]).

#### Answer

(a), December 2026. A variant is always written with its enum name in a pattern: `Colors::Red => "Red"`. `Self::Red` works inside an `impl` of the enum, and a type alias of the enum works too. A bare `Red` stays a name that takes the value. Built: `match_enum_variant_arms_cover_every_variant`, `match_enum_variant_in_a_method_as_self`, `match_enum_variant_through_type_alias`. A variant of another enum is `This pattern is a Fruit, but the value it is matched against is a Color.`, and an unknown variant is an error that names the enum. Option (c) stays with the [Modules Proposal]. A variant pattern is only an arm of a `match`, or a part of one, because it can fail ([Q-refutable]).

Rust and Gleam need the enum name too unless the variants are brought into scope; this is Rust's reasoning in the paragraph above.

### **Q:** What does it mean for a `match` to handle every case?

<!-- [Q-exhaustive]: #q-what-does-it-mean-for-a-match-to-handle-every-case -->

**Status:** Answered

Options for a `match` that does not handle everything: (a) It is a compile error, listing what is missing. (b) It compiles and stops with a run time error if the value does not fit any arm. (c) A compile error for some types and a run time error for others.

How each type counts: `bool` has two values, so `true` and `false` together handle everything. An enum has its variants. A number and a `string` have too many values to list, so they always need a name or `_` at the end. An array pattern has a fixed length and arrays vary, so a list of array patterns needs a catch-all. A struct or tuple pattern that lists every field always fits.

(a) is the reason to have `match` rather than a chain of `if`. It needs an analysis in the type checker that (b) does not. It is also the part of this proposal that grows most as more kinds of pattern are added.

#### Answer

(a), decided 2026-12-05. A `match` that does not handle every value is a compile error that names what is missing. The rules in the second paragraph above stand: `bool` needs `true` and `false`, an enum needs every variant, a number or a `string` needs a name or `_`, a list is covered when its arms cover every length (`[]` and `[first, ..]`, or `[]`, `[a]` and `[a, b, ..]`), and a struct or tuple pattern that lists every field always fits. The first version of this check asked for a catch-all on every list. It was changed afterwards, and the items of a list pattern count too. The first version has no arm conditions, so every arm counts toward covering a value. When arm conditions are added, an arm with one stops counting ([Match Guards Proposal]).

What other languages do:

- Compile error: Kotlin, for a `when` used as an expression ("If you don't cover all cases, the compiler throws an error", [control flow](https://kotlinlang.org/docs/_llms/control-flow.txt)); Zig ("All possible values must have an associated branch", [zig.guide](https://zig.guide/language-basics/switch)); Gleam, which checks all patterns since v0.33 ([release notes](https://gleam.run/news/v0.33-exhaustive-gleam/)); Swift ("a `switch` has to be exhaustive", [a tutorial](https://flaviocopes.com/courses/swift/swift-conditionals-switch/), not the Swift book). Rust is also a compile error. That is from memory: the reference page for `match` does not mention it.
- Run time error: Elixir raises `CaseClauseError` when no clause fits ([docs](https://elixir.hexdocs.pm/CaseClauseError.html)). Python does nothing when no `case` fits ([PEP 634](https://peps.python.org/pep-0634/)).
- Gleam's note says the first check "did not work for more complex patterns", so the analysis grows with the kinds of pattern. This matches the paragraph above that it is the part of this proposal that grows most.

### **Q:** Which patterns are in the first version?

<!-- [Q-first-version]: #q-which-patterns-are-in-the-first-version -->

**Status:** Answered

Rust has several more patterns than this proposal lists. Each needs something Kirby does not have today:

- **A condition on an arm,** `pattern if condition => ...`. No new symbol, since `if` already exists. The checker would need to leave conditions out of its analysis of handled cases.
- **Several patterns for one arm,** like `1 | 2 => ...`. A single `|` is a scanner error today, and `||` is `or`. Kirby's logical `or` is a word, so `1 or 2 => ...` would need no new token, but it reads like the logical operator.
- **Ranges,** like `1..5`. `..` is a token, from array patterns (`[a, ..]`), and the [Ranges Proposal] uses it between two expressions. A range pattern would also have to say whether the end is included, `1..5` or `1..=5`, and it would be a pattern, not a `Range` value.
- **A name that also captures the whole value,** Rust's `name @ pattern`. `@` at the start of a word already means a native function, so this clashes.

Options: (a) Only what the sections above list, and add the rest later as their own proposals. (b) Add the arm condition now, since it needs nothing new, and leave the rest. (c) Decide each of these here.

#### Answer

(a), decided 2026-12-05. The first version has only the patterns listed under "Patterns": literals, names, `_`, the destructuring patterns, and enum variants. The four patterns above each become their own proposal, and each can be built after the first version without changing it:

- A condition on an arm: the [Match Guards Proposal]. It needs no new token and is the one to build first.
- Several patterns for one arm: the [Match Alternatives Proposal].
- A range of values: the [Range Patterns Proposal]. It needs the [Ranges Proposal].
- A name that also captures the whole value: the [Binding Patterns Proposal].

### **Q:** What are the details of arm syntax?

<!-- [Q-arm-syntax]: #q-what-are-the-details-of-arm-syntax -->

**Status:** Answered

The sketch has commas between arms, no braces around arm expressions, and a trailing comma. Still to decide:

- Can an arm's expression be a block, `pattern => { ... }`? A block is already an expression in Kirby. Does an arm with a block still need a comma after it?
- Can a `match` be used as a statement? An `if` at the start of a statement is read by `statementExpression` in `src/parser.c`, which ends the statement after the `if` so that no `;` is needed. A `match` written on its own line would need the same rule.
- Does a name inside a pattern shadow a variable of the same name outside it? For example `n => n + 1` when `n` is already declared. Most likely yes, for the length of the arm.

#### Answer

Built, December 2026, checked by running programs against `from_commit`:

- **A block can be an arm's body.** `0 => { @println("zero"); },` and `0 => { let a = 1; a + 1 }` work, and the comma after a block is optional (`match_block_arm_needs_no_comma` in `tests/parse/match/`).
- **A `match` can be a statement.** It ends the statement with no `;`, as `if` does (`match_statement_needs_no_semicolon`). A statement `match` has to cover every value too, as in Rust and Swift (Kotlin only requires it for an expression).
- **A name in a pattern does not shadow.** Kirby has no shadowing: `let n = 1; { let n = 2; }` is `Already declared in this scope.` A name in an arm that is already declared is the same error (`let n = 1; match (n) { n => n + 1 }`). The names of an arm exist only inside the arm (`match_arm_name_scope_errors`), and a closure can capture them (`match_arm_name_captured_by_closure`). So the likely answer in the paragraph above was wrong.

### **Q:** Are arms checked against the type the `match` is expected to have?

<!-- [Q-arms-expected]: #q-are-arms-checked-against-the-type-the-match-is-expected-to-have -->

**Status:** Answered

Kirby's checker has two modes: inferring a type with no context, and checking against an expected type. The [Unimplemented Proposal] says `???` type-checks only in the second mode, and lists the branches of an `if` as a place where it is a compile error, because those branches are inferred, not checked against an expectation.

Options: (a) Infer every arm and require them to be equal, the same as `if`. It is simpler, but `???` is an error in an arm, which is exactly where a stub for an unfinished case is wanted. (b) When the `match` has an expected type, such as a function's declared return type, check each arm against it. `???` then works in an arm. (b) would raise the same question for `if` too.

#### Answer

(b) for number literals, December 2026. When the `match` has an expected type, a plain number in an arm takes the number type of the matched value or of the expected type, so `200` is a `u8` where one is wanted (`match_arms_take_expected_number_type`, `match_literal_takes_value_kind`). The arms are otherwise inferred and have to be equal (`match_arm_types_differ_errors`), as in `if`. A float literal does not adapt to `f32`: `let x: f32 = 0.5;` is `Expected f32, got f64.` today, so neither does a float in an arm.

`???` is not built yet, so whether it works in an arm is left to the [Unimplemented Proposal]. An arm that stops the program with `@panic` works already, because `@panic` accepts being any type in an arm ([Q-panic]).

### **Q:** What does `let` do with a pattern that can fail?

<!-- [Q-refutable]: #q-what-does-let-do-with-a-pattern-that-can-fail -->

**Status:** Answered

Today, `let [a, b] = list;` is allowed for a list, and stops the program if the length is wrong. That is how Python and Elixir work. Rust and Gleam are stricter: a plain `let` only takes a pattern that always fits, and a pattern that can fail goes through `match`, `if let` or `let ... else` in Rust, or `let assert` in Gleam, which stops the program on failure. C++ only allows structured bindings of an array with the right size, and checks it at compile time.

This matters more once enums arrive. `let Shape::Circle(radius) = shape;` can fail whenever `shape` is another variant. The same question applies to a literal in a pattern, such as `let 0 = count;`, which has no use in a `let`.

Options: (a) Keep the destructuring behavior for lists, and reject every other pattern that can fail in a plain `let`. Enum variants and literals would need `match`. Lists keep working in a `let`, and the language has a rule with one exception. (b) Reject every pattern that can fail in a plain `let`, as Rust does. Lists could then be taken apart only in `match`, or through `let ... else` or `if let` if those are added, which this proposal leaves out. The rule is simple, and `let [first, second] = line.split(",");` stops working. (c) Allow it everywhere, with a marker such as `let assert [a, b] = list;` or the Rust form `let [a, b] = list else { ... };`. (c) makes the failure visible where it is written. `assert` is also a native function name (`@assert`), and a variable named `assert` is valid today, so the parser would have to treat it as a word only after `let` or `var`.

A smaller point in `match`: for a fixed size array, a pattern of the wrong length can never fit. It could be a compile error, as in `let`, or it could be allowed and never match, so a `match` over several lengths does not need the pattern removed. The first is what Rust does for a fixed size array.

The lean so far is not to add `let assert`, and to follow Rust for enums: a plain `let` rejects an enum variant pattern. Nothing is decided.

#### Answer

Decided 2026-12-05, built in `from_commit`:

- **A list in a plain `let` stays as it is.** `let [a, b] = list;` stops the program when the length is wrong (`Expected a list with 2 items, got a list with 3 items.`, exit 70). Better control comes with a later proposal, so a failure is still a run time error in the meantime.
- **An enum variant or a literal in a plain `let` or `var` is a compile error.** A literal is `Expect a pattern.` and a variant is `A variant pattern can only be an arm of a match.` (`match_enum_variant_in_let_errors`, `match_enum_variant_in_var_errors`). Rust (E0005) and Gleam reject it too.
- **A fixed size array of the wrong length is a compile error in a `match` arm** as in a `let` (`Expected an array with 2 items, got [i64; 3].`). A list of the wrong length does not fit, and the next arm is tried.
- **No `nil` pattern.** `Option[T]` comes after this proposal, and `Some(x)` and `None` will be variant patterns.

Later, in a proposal of its own: `let ... else`. The lean is that the `else` block has to leave the function or loop (`return`, `break`, `continue`, and now `@panic`), as in Rust, and that a separate `let assert` is not needed. Not decided.

### **Q:** What are the pattern node and instruction names once patterns can fail?

<!-- [Q-pattern-names]: #q-what-are-the-pattern-node-and-instruction-names-once-patterns-can-fail -->

**Status:** Answered

The destructuring work names things by the first type that used them:

- `NODE_PATTERN_ARRAY` and `PatternArrayNode` match a list or an array, written `[a, b]`. They copy `NODE_ARRAY`, the literal `[1, 2]`, which becomes a list or an array depending on the expected type. The parser cannot tell which, because the syntax is the same, so one node is needed, and the name has the same problem for the literal.
- `OP_CHECK_LENGTH` and `OP_CHECK_MIN_LENGTH` stop the program if a list or array has the wrong length. They do not say that, and "check" could mean a test that gives a `bool`.
- `OP_GET_FIXED_INDEX` reads the item at an index that is in the instruction, from a list or an array. It is named like `OP_GET_INDEX`, whose index comes from the stack. It is not part of this question.

The names `NODE_PATTERN_LIST_OR_ARRAY` and `NODE_PATTERN_SEQUENCE` were considered. The first fixes the node to two types, so it would be wrong if a third kind of value is added that is read by position. The second is how Python names it, but "sequence" is not a word Kirby uses anywhere, and strings could count as one. A name from the syntax, `NODE_PATTERN_BRACKET`, stays correct, but the other patterns are named after what they match. No name was clearly better, so the destructuring work kept `NODE_PATTERN_ARRAY`, and a comment on the node says it matches lists and arrays.

This is a sign of a bigger design point, not just a naming problem: one syntax stands for two types, and the pattern has no property for "can this fail". Both are better named once this proposal adds that property.

Options: (a) Keep the names, with a comment. It is the smallest change and stays consistent with `NODE_ARRAY`. (b) Rename the pattern node to a name that does not mention a type, and rename `NODE_ARRAY` the same way, in one change. (c) Name the instructions by what they do when a pattern fails: `OP_EXPECT_LENGTH` and `OP_EXPECT_MIN_LENGTH` to stop the program, and `OP_TEST_LENGTH` and `OP_TEST_MIN_LENGTH` to leave a `bool` for `match`. Python names its test instructions `MATCH_*` (`MATCH_SEQUENCE`), and the JVM's `checkcast` uses "check" for something that fails. No other VM seen uses "expect" or "assert" in an instruction, so that part is a choice, not a convention.

The lean is (a) until this proposal is built, and then (c) together with the property for "can fail", because the names would then follow from it.

#### Answer

The node name follows (a), and the instruction names follow (c) with one change, December 2026. `NODE_PATTERN_ARRAY` is kept, with a comment that it matches lists and arrays. The stopping pair is `OP_ASSERT_LENGTH` and `OP_ASSERT_MIN_LENGTH`, not `OP_EXPECT_*`, because "assert" is what Kirby already calls a check that stops the program (`@assert`). The bool-leaving pair is `OP_TEST_LENGTH` and `OP_TEST_MIN_LENGTH`. "Can fail" is not a stored property: the compiler works it out with `patternCanFail`. Renaming `NODE_ARRAY` and the pattern node together is left alone.

### **Q:** Where can `..` go in a pattern, and can it have a name?

<!-- [Q-rest-position]: #q-where-can--go-in-a-pattern-and-can-it-have-a-name -->

**Status:** Answered

The destructuring work lets a list or array pattern end with `..`, as in `[a, b, ..]`. It has to be the last item and it has no name. Both limits come from what the compiler can do, not from the design:

- `..` at the start or in the middle, as in `[first, .., last]`, means `last` is at the position `length - 1`. For an array the checker knows the length. For a list it is only known at run time, so reading from the end needs another instruction, such as one that reads at an index counted from the end.
- A name for the rest, such as `[first, ..rest]` or `rest @ ..`, has to build a new list or array from the leftover items, and the type of the new value has to be decided. For a list it is a list. For an array `[T; n]` it is an array of length `n` minus the items named, which needs the type system to do arithmetic on lengths.
- `..` in a tuple or struct pattern is not allowed today. For a struct it would mean "ignore the other fields", which [Q-partial] in the [Destructuring Proposal] left as a list of every field for now.

In `match`, an arm like `[first, ..]` needs "at least one item" to fit, so it is the natural way to take a list apart one item at a time, for example `[] => ..., [first, ..rest] => ...`. That is the main reason to want a name for the rest.

Options: (a) Keep the limits until a use needs more. (b) Allow `..` anywhere, with the instruction that counts from the end. (c) Also allow a name for the rest. (c) makes more sense once lists can be built from a slice of another list, which the [Lists Proposal] does not describe yet.

#### Answer

Split into two proposals. (c) is the [Rest Binding Proposal]: `..rest` as the last part of a pattern, so `[] => ..., [first, ..rest] => ...` works. A list's rest is a list. An array's rest is an array whose length is the length of the array minus the named items, which is a subtraction the type checker can do when the length is written in the type ([Q-rest-type] there). (b) is the [Rest Position Proposal], with the instruction that counts from the end. Together they allow `[first, ..middle, last]`. `..` in a tuple or struct pattern stays as it is ([Q-tuple-rest]).

### **Q:** What happens to an arm that can never run?

<!-- [Q-unreachable]: #q-what-happens-to-an-arm-that-can-never-run -->

**Status:** Answered

An arm can never run when the arms before it already handle every value it fits, for example any arm after `_`, or `_` after `true` and `false`. Options: (a) A warning. Rust, Scala, Haskell and Swift only warn. (b) A compile error. Python errors for an irrefutable case that is not last. (c) Nothing.

Kirby has no warnings yet, and a dead arm is almost always a mistake, so (b).

#### Answer

(b), 2026-12-05. An arm that earlier arms cover completely is `This arm can never run, because earlier arms already cover every value it fits.` This holds for a name or `_` arm that is not last, a repeated number or string, a `_` after `true` and `false`, a `_` after a full array pattern, and a float literal equal to an earlier one (`0`, `0.0` and `-0.0` are the same). Two list patterns are never repeats of each other, only dead after a catch-all. A `match` used as a statement is checked the same way. Floats stay allowed as patterns: a float fits a literal when it equals it, as with `==`, so `-0.0` fits `0` and a `NaN` takes the catch-all, and a name or `_` arm is required (`match_float_literal_arms`, `match_float_not_a_number_takes_catch_all`). Rust only warns about float literal patterns.

`OP_NO_MATCH` stays after the last arm of a `match` with no name or `_` arm. It is a guard against a bug in the checker, not an error a program can reach.

### **Q:** Does `@panic` end a path?

<!-- [Q-panic]: #q-does-panic-end-a-path -->

**Status:** Answered

`@panic` is typed `(string) -> unit`, so the checker saw it as a call that returns. A function ending in `if (a) { return 1; } else { @panic("never"); }` was `must return i64 on every path`, and `var label: string; if (ready) { label = "go"; } else { @panic("..."); } @println(label);` was `'label' might not be assigned yet.` An arm that panics, as in `0 => @panic("no")`, has the same trouble.

Options: (a) Leave it, and write `return` after it. (b) A special case in the checker: a call to `@panic` ends a path. (c) A never type, which is the general fix and is what the [Unimplemented Proposal] points at.

#### Answer

(b) now and (c) as its own proposal, December 2026. A call to `@panic`, as a statement, as the last expression of a block, or as an arm body, ends a path in `typchkAlwaysJumps`, `typchkAlwaysYields`, `typchkCheckIfAlwaysReturns` and in definite assignment (`typchkIsPanicCall`, `native_fn_panic_*` tests). The limit: a user function that only panics does not end a path, because it is typed `unit`. The [Never Type Proposal] covers that.

### **Q:** Is `match` a reserved word?

<!-- [Q-keyword]: #q-is-match-a-reserved-word -->

**Status:** Answered

`match` was a valid variable name (`var match = 2;` worked at `0ace1301`, verified), and the same is true of `enum`, which the [Enums Proposal] reserves. That does not decide this question.

Options: (a) A reserved word, like every other keyword in Kirby's scanner. It is simple, and a program that uses `match` as a name stops compiling. (b) Only a keyword where a statement or expression is expected to start, so `match` can still be a variable name elsewhere. Nothing breaks, but the parser has more to decide, and `match (x)` could be a call of a function named `match`.

The changelog can record whichever is chosen. For `_`, [Q-wildcard] chose the second: it is a placeholder only inside patterns. `in`, from the [For-Each Proposal], has the same question ([Q-keyword-in]), and the two should make the same choice.

#### Answer

(a), decided 2026-12-05. `match` is a reserved word, like `enum`. `var match = 1;` stops compiling. The same question for `in` is still open in the [For-Each Proposal] ([Q-keyword-in]), and this answer does not settle it. That proposal said the two should make the same choice.

Python makes `match` a soft keyword, so it can still be a name ([PEP 634](https://peps.python.org/pep-0634/)). Option (b) is that choice.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the proposed changes in this document
- **Pattern matching**: Choosing what to do based on the shape and contents of a value.
- **Arm**: One line of a `match`, made of a pattern, `=>`, and an expression.
- **Pattern**: A description of the shape of a value, written with names where the pieces should go. See the [Destructuring Proposal].
- **Fit**: A pattern fits a value when the value has the shape the pattern describes.
- **Placeholder**: The pattern `_`, which fits any value and does not name it.
- **Can fail**: A pattern can fail if some values of the right type do not fit it. A list pattern can fail because lists have different lengths. Also called refutable.
- **Rest**: The marker `..` in a list or array pattern. It takes any items that are left. It has to be last until the [Rest Position Proposal] is built.
- **Unreachable arm**: An arm that no value can reach, because the arms before it already handle every value it fits.
- **Handling every case**: A `match` handles every case when every possible value fits at least one arm. Also called being exhaustive.
- **Variant**: One of the named alternatives of an enum. See the [Enums Proposal].
- **Value being matched**: The expression right after `match`.
- **Hidden temporary**: A variable the compiler creates to hold the value being matched. The user never writes or sees it.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Rest Binding Proposal]: ../rest-binding/PROPOSAL.md
[Rest Position Proposal]: ../rest-position/PROPOSAL.md
[Q-tuple-rest]: ../rest-position/PROPOSAL.md#q-tuple-rest-can--go-in-a-tuple-pattern
[Q-rest-type]: ../rest-binding/PROPOSAL.md#q-rest-type-is-the-rest-of-an-array-an-array-or-a-list
[Enums Proposal]: ../enums/PROPOSAL.md
[Tuples Proposal]: ../tuples/PROPOSAL.md
[Tuple Structs Proposal]: ../tuple-structs/PROPOSAL.md
[Unimplemented Proposal]: ../unimplemented/PROPOSAL.md
[Never Type Proposal]: ../never-type/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Sized Number Types Proposal]: ../sized-number-types/PROPOSAL.md
[Macros Proposal]: ../macros/PROPOSAL.md
[Modules Proposal]: ../modules/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Debugger Proposal]: ../debugger/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md
[For-Each Proposal]: ../for-each/PROPOSAL.md
[Ranges Proposal]: ../ranges/PROPOSAL.md
[Pipeline Proposal]: ../pipeline/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Lists Proposal]: ../lists/PROPOSAL.md
[List Literals Proposal]: ../list-literals/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Trailing Commas Proposal]: ../trailing-commas/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Match Guards Proposal]: ../match-guards/PROPOSAL.md
[Match Alternatives Proposal]: ../match-alternatives/PROPOSAL.md
[Range Patterns Proposal]: ../range-patterns/PROPOSAL.md
[Binding Patterns Proposal]: ../binding-patterns/PROPOSAL.md
[Mut Proposal Q-patterns]: ../mut/PROPOSAL.md#q-patterns-is-a-name-from-a-pattern-mut
[Q-trailing-format]: ../formatter/PROPOSAL.md#q-should-lists-broken-over-lines-end-with-a-comma

<!-- Other proposals' questions -->

[Q-wildcard]: ../destructuring/PROPOSAL.md#q-is-the-underscore-a-placeholder-in-patterns
[Q-array-mismatch]: ../destructuring/PROPOSAL.md#q-what-happens-when-an-array-pattern-does-not-fit
[Q-partial]: ../destructuring/PROPOSAL.md#q-must-a-pattern-list-every-field-and-every-item
[Q-variant-access]: ../enums/PROPOSAL.md#q-how-is-a-variant-written-and-what-else-shares-its-name
[Q-keyword-in]: ../for-each/PROPOSAL.md#q-is-in-a-reserved-word
[Q-downcast]: ../trait-types/PROPOSAL.md#q-can-the-original-type-be-recovered-from-a-trait-typed-value

<!-- External -->

[Issue #39]: https://github.com/kirbylang/kirbylang/issues/39

<!-- Questions -->

[Q-scrutinee]: #q-does-the-value-after-match-need-parentheses
[Q-bare-variants]: #q-are-variant-names-written-in-full-in-patterns
[Q-exhaustive]: #q-what-does-it-mean-for-a-match-to-handle-every-case
[Q-first-version]: #q-which-patterns-are-in-the-first-version
[Q-arm-syntax]: #q-what-are-the-details-of-arm-syntax
[Q-arms-expected]: #q-are-arms-checked-against-the-type-the-match-is-expected-to-have
[Q-keyword]: #q-is-match-a-reserved-word
[Q-refutable]: #q-what-does-let-do-with-a-pattern-that-can-fail
[Q-pattern-names]: #q-what-are-the-pattern-node-and-instruction-names-once-patterns-can-fail
[Q-unreachable]: #q-what-happens-to-an-arm-that-can-never-run
[Q-panic]: #q-does-panic-end-a-path
[Q-rest-position]: #q-where-can--go-in-a-pattern-and-can-it-have-a-name
