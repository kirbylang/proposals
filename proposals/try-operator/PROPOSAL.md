---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Try Operator

A `?` after a `Result` gives the value inside an `Ok`, and returns an `Err` from the function it is in. This proposal also holds the open question of what the error type should be. It was Part C of the [Result Proposal].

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

A function that calls two things that can fail needs a `match` for each, only to pass the error on. This compiles on `from_commit`:

```kirby
fun read_number(path: string): Result[i64, string] {
  match (@read_file_to_string(path)) {
    Result::Ok(text) => match (@parse_int(text)) {
      Result::Ok(number) => Result::Ok(number * 2),
      Result::Err(error) => Result::Err(error),
    },
    Result::Err(error) => Result::Err(error),
  }
}
```

A lone `?` is a scanner error today.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A `?` operator that returns an `Err` to the caller early
- What the error type is for natives and for user code

The following is intentionally left out of scope for this proposal:

- Which functions return a `Result`. See the [Result Proposal] and the [Non-Stopping Functions Proposal].
- Exceptions, meaning a `throw` and a `catch` that cross function calls without the signature showing it

### Implementation Plan

This plan is preliminary.

#### Part 1: The operator

`?` after an expression of type `Result[T, E]` gives the `T` when it is `Ok`, and returns the `Err` from the function it is in when it is not:

```kirby
fun read_number(path: string): Result[i64, string] {
  let text = @read_file_to_string(path)?;
  let number = @parse_int(@str_trim(text))?;

  Result::Ok(number * 2)
}
```

This means the same as:

```kirby
fun read_number(path: string): Result[i64, string] {
  let text = match (@read_file_to_string(path)) {
    Result::Ok(value) => value,
    Result::Err(error) => return Result::Err(error),
  };
  ...
}
```

- The function that contains `?` must return a `Result` with the same error type `E` ([Q-try-mismatch]). Anything else is a compile error that names both types.
- `?` has the same precedence as a call or a property read, so `a.b()?.c()?` reads left to right.
- In a lambda, `?` returns from the lambda.
- The scanner today makes a lone `?` an error token (`case '?'` in `src/scanner.c` returns `TOKEN_ERROR` unless a second `?` follows). `??` is the or-else operator and stays as it is. Two `?` in a row always read as `??`, so `f()??` needs a space to try twice.
- `?` at the top level of a script, outside any function, is [Q-try-top-level].
- Whether `?` also works on `Option` is [Q-try-option]. Whether it is a postfix `?` or a `try` word is [Q-try-syntax].
- A variant is written in full, as `Result::Ok(value)`, both to build it and to match it.

#### Part 2: Scanner and parser

- A `TOKEN_QUESTION` for a lone `?`, in `src/scanner.c`.
- A postfix rule for it in the parse rule table in `src/parser.c`, and a new AST node.

#### Part 3: Type checker

- `?` is checked against the type of its operand and the return type of the enclosing function, which is already tracked for `return`.

#### Part 4: Compiler

- `?` compiles as a hidden temporary, a test of the variant, and a `return` of the `Err` on one path. This is the same shape as a `match` arm, and `??` on an `Option` is compiled the same way (`compileOptionNullish` in `src/compiler.c`). No new instruction is expected.

#### Part 5: Docs and tooling

- `docs/TYPES.md`, `docs/CHANGELOG.md`, the book, and `?` in the VS Code grammar.

## Impacts

### Existing Syntax Or Behavior

- A lone `?` was a scanner error and becomes an operator. `??` is unchanged.

### Related Proposals

- [Result Proposal] — Closed. Built `Result[T, E]`, its methods and the natives that return it.
- [From and Into Proposal] — Declares `From[T]`, which converting an error type would use ([Q-try-mismatch]).
- [Enums Proposal] — Closed. `Result[T, E]` is an enum in `stdlib/stdlib.krb`.
- [Trait Types Proposal] — An error that any struct can implement is a use of a trait type ([Q-error-type]).
- [Never Type Proposal] — Closed. `never` is the type of `?` leaving the function.
- [Top-Level Declarations Proposal] — Puts a script's statements in `main`, which `?` at the top level depends on ([Q-try-top-level]).
- [Non-Stopping Functions Proposal] — Adds more functions that return a `Result`. Neither proposal needs the other.
- [Unimplemented Proposal] — Adds `???`. A lone `?` is this operator, and `??` stays the or-else operator.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/result/try_operator.krb

```kirby
fun twice(text: string): Result[i64, string] {
  let number = @parse_int(text)?;

  Result::Ok(number * 2)
}

fun main(): unit {
  @println(twice("21"));
  @println(twice("x"));
}
```

###### Expected Outcome

Prints `Ok(42)`, then an `Err` with the message for `"x"`.

##### NEW: tests/run/errors/try_operator_outside_result_function.krb

```kirby
fun quantity(text: string): i64 {
  @parse_int(text)?
}
```

###### Expected Outcome

Does not compile. The error says `?` needs a function that returns a `Result`, and names the return type.

##### NEW: tests/run/errors/try_operator_error_type_mismatch.krb

###### Expected Outcome

A function returning `Result[i64, string]` uses `?` on a `Result[i64, ParseError]`. It does not compile, and the error names both error types ([Q-try-mismatch]).

## Questions

### **Q:** What is the error type?

<!-- [Q-error-type]: #q-what-is-the-error-type -->

**Status:** Open

Natives need a fixed answer, because C code builds the value. User code needs a choice.

Options: (a) `string`. The native error text goes in as it is, and a program can print it. Simple, and a program can not tell kinds of error apart except by comparing text. (b) A user struct for user code and `string` for natives. Natives stay simple and user code can be precise. (c) A built-in `Error` trait with a `message()` method, and `Result[T, Error]` where any struct that implements it can be the error. This needs [Trait Types Proposal]. (d) A built-in `Error` struct with a message and a kind.

(a) for natives and (b) for user code is the smallest start. (c) is the likely end if trait types land.

The natives that return a `Result` are built with `string` as the error type. `resultErr` in `src/native.c` builds every one of them, so changing the type later is one place. `E` has to implement `Display`.

### **Q:** Is it `expr?` or `try expr`?

<!-- [Q-try-syntax]: #q-is-it-expr-or-try-expr -->

**Status:** Open

Options: (a) A postfix `?`, as Rust has it. It chains left to right (`a()?.b()?`), and costs one character. (b) A prefix `try` keyword, as Swift and Zig have it. It is easier to see, and a chain needs brackets. (c) No operator, and use `match` every time.

The scanner already treats a lone `?` as an error, so (a) needs no change to what existing programs mean. (b) reserves a word that is a valid variable name today.

### **Q:** Must the error types match?

<!-- [Q-try-mismatch]: #q-must-the-error-types-match -->

**Status:** Open

Options: (a) They must be the same type. Easy to check and to read, and a function that calls two things with different error types must convert one by hand with `match`. (b) The error is converted automatically if the caller's error type can be built from the callee's (Rust's `From`). Convenient, and needs a trait for it and generics. The trait is designed in the [From and Into Proposal].

(a) is the recommendation. It does not stop (b) later.

### **Q:** Does the early return operator work on `Option` too?

<!-- [Q-try-option]: #q-does-the-early-return-operator-work-on-option-too -->

**Status:** Open

`expr?` on an `Option[T]` would give the `T` for `Some` and return `None` from a function that returns an `Option`. Options: (a) Yes. The same character for the same idea. (b) No, `Result` only. Simpler, and `match` or `??` covers `Option`.

`??` would already cover a default for an `Option` ([Q-option-nil] in the [Enums Proposal]). (a) is the recommendation.

### **Q:** What does the early return operator do at the top level of a script?

<!-- [Q-try-top-level]: #q-what-does-the-early-return-operator-do-at-the-top-level-of-a-script -->

**Status:** Open

A script's statements are not in a function that returns a `Result`. Options: (a) A compile error, as in Part C. (b) The script ends with the error text and exit code 70, the same as an uncaught failure does today. (c) Same as (b), but only in a `main` function, which is where a script's statements now live ([Top-Level Declarations Proposal]).

(b) matches what failures do today, and makes a short script easy to write. (a) is the safest start.

## Glossary

- **Changes**: the changes proposed in this document.
- **Result**: an enum with two variants, `Ok(value)` for success and `Err(error)` for failure.
- **Early return**: leaving a function before its last statement with a value.
- **Native function**: a function written in C and built into the language. Its name starts with `@`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Enums Proposal]: ../enums/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md
[From and Into Proposal]: ../from-into/PROPOSAL.md
[Never Type Proposal]: ../never-type/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Unimplemented Proposal]: ../unimplemented/PROPOSAL.md
[Non-Stopping Functions Proposal]: ../non-stopping-functions/PROPOSAL.md

<!-- Questions and external links -->

[Q-error-type]: #q-what-is-the-error-type
[Q-try-syntax]: #q-is-it-expr-or-try-expr
[Q-try-mismatch]: #q-must-the-error-types-match
[Q-try-option]: #q-does-the-early-return-operator-work-on-option-too
[Q-try-top-level]: #q-what-does-the-early-return-operator-do-at-the-top-level-of-a-script
[Q-option-nil]: ../enums/PROPOSAL.md#q-how-does-optiont-relate-to-nil
