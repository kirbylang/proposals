---
status: Draft
category: feature
created: 2026-12-06
from_commit: c21e183b
---

# Proposal: Never Type

This proposal adds a type for an expression that never gives a value, because it stops the program or leaves the function. It replaces the special case that lets a call to `@panic` end a path, so a function of the program's own can do the same.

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

A path through a function can end without a value: `return`, `break` and `continue` do, and so does a call to `@panic`. The type checker has to know that, or it asks for a value on a path that never gets there. Today `@panic` is the one call that is known to end a path. Verified against `from_commit`:

```kirby
fun describe(n: i64): string {
  if (n == 0) {
    return "zero";
  } else {
    @panic("not zero");
  }
}
```

This compiles, because `typchkIsPanicCall` in `src/typecheck.c` recognises a call whose callee is the variable `@panic`. Four places use it: `typchkAlwaysJumps`, `typchkAlwaysYields` and `typchkCheckIfAlwaysReturns` in the type checker, and `daaCheckAssignmentStmt` in `src/definite_assignment.c`. The native function is still typed `(string) -> unit`.

The special case has three limits:

- **A function of the program's own that only panics does not end a path.** `fun fail(message: string): unit { @panic(message); }` is typed `unit`, and `if (n == 0) { return "zero"; } else { fail("not zero"); }` is `'describe' must return string on every path.`
- **It is a name check, not a type.** A function value, a method or a trait method has no way to say "this never returns".
- **The [Unimplemented Proposal] has the same need.** `???` is meant to stand in for any value, and that proposal builds a second special case in the checker for it, and lists a bottom type as an alternative.

Several other proposals will want a way to leave. `let ... else`, which the [Pattern Matching Proposal] leaves for later, needs the `else` block to end without a value, and the [Result Proposal] has `?` and an error path.

## Proposed Changes

A type that has no values, written here as `never`. It is the type of:

- a call to `@panic(...)`
- `???` ([Unimplemented Proposal])
- a call to a function declared to return `never`
- a block, `if` or `match` whose every path ends

A `never` is a subtype of every type, the one subtype rule Kirby would have. Where a type is expected, a `never` expression is accepted, so `0 => @panic("no")` in an arm of a `match` of `i64` values is an `i64` arm. Where a type is inferred, the arms that are `never` are left out, and a `match` or `if` whose arms are all `never` is `never`.

```kirby
fun fail(message: string): never {
  @panic(message);
}

fun describe(n: i64): string {
  if (n == 0) {
    return "zero";
  } else {
    fail("not zero");
  }
}
```

This does not run today. The type is written `never` ([Q-name]).

### Goals and Non Goals

What this proposal covers:

- A type for an expression that never gives a value
- A function that can be declared to return it, and is checked to never return
- Removing the special case for `@panic`, so the same rule serves `return`, `break`, `continue`, `@panic`, `???` and the program's own functions
- Telling definite assignment and the return check that a call of that type ends a path

The following is intentionally left out of scope for this proposal:

- A value of type `never`. No value has it, so it is written as a return type, or as a type argument such as `Result[i64, never]`
- Checking that a function that is not declared `never` actually returns
- Exceptions, or any way to catch a stopped program

### Implementation Plan

This plan is preliminary.

#### Part 1: The type

Built in the kirbylang commit that follows `from_commit`, together with Part 2. The type is `TYPE_NEVER`, written `never`, and a function that returns it cannot use `return` and has to end every path with `@panic`. A call to another function that returns `never` does not end a path yet, which is Part 3.

- A new type kind that `typesEqual` and the printing of types know. It is accepted wherever a type is expected, and left out when a type is inferred from several arms ([Q-subtype]).
- A function declared to return it has to end every path with something that is `never`. A path that can reach the end of the function, or a `return`, is a compile error.

#### Part 2: Replacing the special case

- `@panic` gets the type, in `src/native.c`. `@assert` stays `unit` ([Q-assert]).
- `typchkIsPanicCall` is replaced by a question about a call's type. `typchkAlwaysJumps`, `typchkAlwaysYields`, `typchkCheckIfAlwaysReturns` and `daaCheckAssignmentStmt` ask the same question, so a function of the program's own works without more changes.
- The tests named `native_fn_panic_*` in `tests/run/native_functions/` keep passing with no change in their output.

#### Part 3: `???`

- `???` is typed `never`, so the check that makes it work only where an expected type exists goes away ([Unimplemented Proposal]).

## Impacts

### Existing Syntax Or Behavior

- `@panic` changes type from `(string) -> unit` to `(string) -> never`. A program that uses its result as a `unit` is the only one affected. `var x = @panic("a");` is a `unit` today.
- `never` is a type name like `unit` and `bool`, not a reserved word ([Q-name]). `var never = 3;` still compiles, and `struct never`, `enum never`, `trait never` and `type never = ...` are `'never' is a built-in type and can't be the name of ...`.

### Related Proposals

- [Pattern Matching Proposal] — built a special case for `@panic` (`typchkIsPanicCall`) that this proposal removes. An arm of a `match` can stop the program (`0 => @panic("no")`), and with a never type the same would hold for an arm that calls a function of the program's own.
- [Unimplemented Proposal] — `???` needs an expected type today. With this type it would be an expression of any type, and the alternative it lists as a bottom type is this proposal.
- [Result Proposal] — `?` leaves the function on an error, the same shape as an arm that ends.
- [Trait Types Proposal] — a trait method could be declared to return `never`, and a call through a trait typed value would then end a path.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

##### NEW: tests/run/never_type/never_function_ends_a_path.krb

```kirby
fun fail(message: string): never {
  @panic(message);
}

fun describe(n: i64): string {
  if (n == 0) {
    return "zero";
  } else {
    fail("not zero");
  }
}

fun main(): unit {
  @println(describe(0));
}
```

###### Expected Outcome

Prints `zero`. Exit code 0. Without this proposal it is `'describe' must return string on every path.`

##### NEW: tests/run/never_type/never_function_that_returns_errors.krb

```kirby
fun fail(message: string): never {
  @println(message);
}

fun main(): unit {
  fail("oops");
}
```

###### Expected Outcome

Compile error that `fail` can return, and its type is `never`. Exit code 65.

##### NEW: tests/run/never_type/never_arm_takes_any_type.krb

```kirby
fun fail(message: string): never {
  @panic(message);
}

fun main(): unit {
  let n = 3;

  @println(match (n) {
    0 => "zero",
    _ => fail("not zero"),
  });
}
```

###### Expected Outcome

Compiles, because the `fail` arm is `never` and the `match` is a `string`. Then stops with the run time error `not zero`, exit code 70.

## Questions

### **Q:** What is the type called?

<!-- [Q-name]: #q-what-is-the-type-called -->

**Status:** Answered

Options: (a) A word, `never`. Primitive type names are not reserved in Kirby (`var unit = 1;` compiles, verified), so it would not have to be. (b) A symbol, `!`. A `!` token already exists (`!` and `!=` in `src/scanner.c`), so no new token is needed, and in a type position it is not ambiguous. (c) Reuse `unit` for functions that never return, and keep a special case. It is what Kirby does today for `@panic`.

Other languages, read for this proposal:

- Rust writes `!`, "a type with no values", and expressions of type `!` can be coerced into any type. It also writes `Result<u32, !>` for a result that cannot fail. [Rust reference](https://doc.rust-lang.org/reference/types/never.html).
- TypeScript writes `never`, a subtype of every type. A function expression that only throws is inferred as `never`, and a function declaration has to be annotated. [Marius Schulz](https://mariusschulz.com/blog/the-never-type-in-typescript), a blog and not the specification.
- Swift writes `Never`. `Result<Int, Never>` always succeeds, and a `switch` over it is exhaustive without the failure case. [Apple docs](https://developer.apple.com/documentation/swift/never.md).
- PHP writes `never` as a return type. A `return` in it is a compile error, and reaching the end is a `TypeError`. It is called the bottom type. [PHP manual](https://www.php.net/manual/en/language.types.never.php).
- Dart writes `Never`, and the static type of `throw e` is `Never`. [Dart null safety specification](https://github.com/dart-lang/language/blob/master/accepted/2.12/nnbd/feature-specification.md).
- Python has `Never` and `NoReturn`, with the same meaning. [typing specification](https://typing.python.org/en/latest/spec/special-types.html).
- Kotlin writes `Nothing`, a subtype of all other types, and `TODO()` has it. [CommonsWare](https://commonsware.com/Kotlin/pages/chap-nothing-001), a book site and not the Kotlin documentation.
- Zig writes `noreturn`, the type of `break`, `continue`, `return`, `unreachable` and `while (true) {}`. Its error unions are `E!T`, so its bare `!` is not never. [Zig documentation](https://ziglang.org/documentation/master/), the first 100,000 of 568,211 characters.
- Scala's `Nothing` was not confirmed.

#### Answer

`never`, December 2026. The owner noted that a bare `!` may come into the type space later, with `T ! E` as shorthand for `Result[T, E]`, so both looked reasonable. `never` reads well in `i64 ! never` for a result that cannot fail and does not use a lone punctuation mark as a return type, and it leaves `!` free for the `Result` shorthand. It is a type name like `unit`, `bool` and `i64`, which are not reserved either (`var unit = 1;` compiles), so `var never = 3;` still works. A struct, enum, trait or type alias can't be named `never`.

### **Q:** Is `never` accepted where any type is expected?

<!-- [Q-subtype]: #q-is-never-accepted-where-any-type-is-expected -->

**Status:** Answered

Kirby compares types by exact equality, with one exception for whole number literals. A `never` that is accepted anywhere would be the second exception, and the first real subtype rule. Options: (a) Accept it wherever a type is expected, and leave it out when a type is inferred from several arms. (b) Accept it only as a statement, a `return` value, and an arm of a `match` or an `if`.

Rust, TypeScript and Kotlin accept it wherever another type is expected (see [Q-name]). PHP allows it as a return type.

#### Answer

(a), December 2026. `let n: i64 = fail("x");` and `0 => fail("x")` in a `match` of `i64` both compile. Where a type is inferred from several arms or branches, the ones that are `never` are left out, and an `if` or `match` whose every arm is `never` is `never`.

### **Q:** Is a failed `@assert` `never`?

<!-- [Q-assert]: #q-is-a-failed-assert-never -->

**Status:** Answered

`@assert(cond, "message")` stops the program only when `cond` is false, so the call itself returns. Only `@panic` is `never`. The question is whether a call like `@assert(false, "x")` should be recognised as `never`. A constant false condition is rare.

#### Answer

No, decided while writing this proposal as a small matter. `@assert` stays `(bool, string) -> unit`, and a function that ends with `@assert(false, "x")` still needs a `return` or `@panic`.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Never type**: A type with no values. An expression of this type never finishes, so there is nothing to use.
- **Path**: One way the code in a function can run from the start to the end.
- **Ends a path**: A statement or expression after which the rest of the path does not run. `return`, `break`, `continue` and `@panic` do.
- **Bottom type**: Another name for a type with no values that is a subtype of every type.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Unimplemented Proposal]: ../unimplemented/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md

<!-- Questions -->

[Q-name]: #q-what-is-the-type-called
[Q-subtype]: #q-is-never-accepted-where-any-type-is-expected
[Q-assert]: #q-is-a-failed-assert-never
