---
status: Closed
category: feature
created: 2026-12-06
from_commit: 41758ea0
---

# Proposal: Never Type

Kirby has a type for an expression that never gives a value, because it stops the program: `never`. A call to `@panic` or `@exit` has it, and so does a call to a function of the program's own that is declared to return it. It fits wherever any other type is expected, and a call to it ends a path, so no value is needed after it. It replaced the special case that let only a call to `@panic` end a path.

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
  @println(describe(0));   // zero
}
```

It was built in [PR #253], in three parts: the type, replacing the special case for `@panic`, and the places a `never` value can go. Docs and tooling came with it. `???` is typed `never` when it is built, which belongs to the [Unimplemented Proposal], and a `match` on a generic enum of `never` belongs to the [Never Variant Match Proposal]. The sections below describe what was built. Work that is left belongs to other proposals ([What Is Left]).

---

## How to read this document

### Living Document

This proposal is Closed. It records what was built and why.

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it is defined in the [Glossary] below.

### Existing vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true for the current implementation. Examples were run on the `from_commit`, except those in the Problem Statement, which were run on `67fb75fd`, the commit before `never` was built.
- When the proposal text says Kirby "will" do something, another proposal plans it.
- The [Questions] are kept as they were asked, with the answer under each, so they describe Kirby from before [PR #253].

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

A path through a function can end without a value: `return`, `break` and `continue` do, and so does a call to `@panic`. The type checker has to know that, or it asks for a value on a path that never gets there. Before [PR #253], `@panic` was the one call that was known to end a path. Verified against `67fb75fd`, the commit before `never` was built:

```kirby
fun describe(n: i64): string {
  if (n == 0) {
    return "zero";
  } else {
    @panic("not zero");
  }
}
```

This compiled, because `typchkIsPanicCall` in `src/typecheck.c` recognised a call whose callee was the variable `@panic`. Four places used it: `typchkAlwaysJumps`, `typchkAlwaysYields` and `typchkCheckIfAlwaysReturns` in the type checker, and `daaCheckAssignmentStmt` in `src/definite_assignment.c`. The native function was typed `(string) -> unit`.

The special case had three limits:

- **A function of the program's own that only panics did not end a path.** `fun fail(message: string): unit { @panic(message); }` was typed `unit`, and there was no type to write instead. `if (n == 0) { return "zero"; } else { fail("not zero"); }` was `'describe' must return string on every path.`
- **It was a name check, not a type.** A function value, a method or a trait method had no way to say "this never returns".
- **The [Unimplemented Proposal] has the same need.** `???` is meant to stand in for any value, and that proposal planned a second special case in the checker for it, and listed a bottom type as an alternative.

Several other proposals will want a way to leave. `let ... else`, which the [Pattern Matching Proposal] leaves for later, needs the `else` block to end without a value, and the [Try Operator Proposal] has `?` and an error path.

## What Is Built

A type that has no values, written `never`. It is the type of:

- a call to `@panic(...)` or `@exit(...)`
- `???`, once it is built ([Unimplemented Proposal])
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

This runs and prints `zero` (verified against `from_commit`). The type is written `never` ([Q-name]).

### Goals and Non Goals

What this proposal covers:

- A type for an expression that never gives a value
- A function that can be declared to return it, and is checked to never return
- Removing the special case for `@panic`, so the same rule serves `return`, `break`, `continue`, `@panic`, `@exit` and the program's own functions, and `???` once it is built
- Telling definite assignment and the return check that a call of that type ends a path
- Letting a `never` value stand wherever the code after it can't run: as an operand, a cast, an index, a placeholder in an interpolated string, a `match` value, an item of a literal and a branch of an `if` or `match` ([Q-values], [Q-operators], [Q-literals])
- Letting a method that returns `never` implement a trait method that returns another type ([Q-trait-impl])

The following is intentionally left out of scope for this proposal:

- A value of type `never`. No value has it, so it is written as a return type, or as a type argument such as `Result[i64, never]` ([Q-places])
- Checking that a function that is not declared `never` actually returns
- Exceptions, or any way to catch a stopped program
- Taking a `never` value apart: a field, a method, a call, an index into it, or a tuple, list or struct pattern ([Q-take-apart])

### How it works

#### Part 1: The type

Built. The type is `TYPE_NEVER`, written `never`. It can be written as a return type or as a type argument ([Q-places]). A function that returns it cannot use `return` and has to end every path with a call to a function that returns `never`.

- A new type kind that `typesEqual` and the printing of types know. It is accepted wherever a type is expected, and left out when a type is inferred from several arms ([Q-subtype]).
- A function declared to return it has to end every path with something that is `never`. A path that can reach the end of the function, or a `return`, is a compile error.

#### Part 2: Replacing the special case

Built.

- `@panic` and `@exit` get the type. The types of the native functions are declared in `stdlib/stdlib.krb`, not in `src/native.c`. `@exit` calls the C `exit` function, so it never returns either. `@assert` stays `unit` ([Q-assert]).
- `typchkIsPanicCall` is replaced by a question about a call. `typchkAlwaysJumps`, `typchkAlwaysYields`, `typchkCheckIfAlwaysReturns` and `daaCheckAssignmentStmt` ask the same question, so a function of the program's own, a method, `@panic` and `@exit` all work without more changes.
  - Most of these checks run before the call has been typed, so they look at the callee's declared return type. Once a call has been typed, it keeps the answer in a flag (`neverReturns` on `CallNode`). Definite assignment reads the flag, because it has no types.
  - A branch can end with a call that cannot be typed early, such as a closure made inside that branch. The branch is judged again after it has been typed, so its type is left out as for any other branch that ends, and the value of the other branch is still checked.
- An `if` or `match` whose every branch ends a path is `never`.
- The tests named `native_fn_panic_*` in `tests/run/native_functions/` keep passing with no change in their output. One was added, `native_fn_panic_call_fits_where_a_number_is_expected`, and the comment of `native_fn_panic_in_own_function_does_not_end_the_path_errors` now says the function is declared to return `unit`.

#### Part 3: `???`

Not built, because `???` is not built. It moved to the [Unimplemented Proposal] when this proposal was closed ([What Is Left]), and is done when `???` is.

- `???` is typed `never`, so the check that makes it work only where an expected type exists goes away ([Unimplemented Proposal]).

#### Part 4: Where a `never` value can go

Built. Part 1 made `never` fit where a type is expected. This part checks every other place a value can sit, and the rule is: code after a `never` value can't run, so the value fits wherever a type is needed, except where there is nothing to take apart.

- **Items of lists, arrays and generic structs.** A `[never]` or `Box[never]` that exists, such as a parameter, is not accepted where `[i64]` or `Box[i64]` is expected, because a second name could add a number to it ([Q-values]). `itemTypeAccepts` in `src/types.c` makes the difference. A type parameter still takes it, so `fun count[T](items: [T])` accepts a `[never]`.
- **Trait methods.** `typeMethodFitsTrait` accepts a method that returns `never` for a trait method that returns another type, when the parameters match ([Q-trait-impl]).
- **Operators.** `typchkInferBinary` and `typchkInferUnary` accept a `never` operand. The other operand is still checked as if the `never` one had its type. Arithmetic and unary `-` give `never`, and a comparison gives `bool` ([Q-operators]). An error names the operand types as written, so `true + fail("x")` is `got bool and never`.
- **Inference.** A `never` value doesn't set a type that a later value can set. `pick(fail("x"), 7)` is an `i64`, and so is `[fail("x"), 1]`. This is `typchkOpenBindings` for calls and struct literals, and the skip in `typchkInferArray`. When every value is `never`, so is the type.
- **Casts, indexes, strings and `match`.** `fail("x") as f64` is an `f64`, `numbers[fail("x")]` and `$"total: {fail("x")}"` compile, and a `match` on a `never` value takes number, string, bool and enum variant patterns.
- **Literals that can't be made.** An array literal whose values are all `never`, a tuple literal with a `never` item, a generic struct literal whose type argument is `never` and a generic call that only a `never` argument fills are `never` themselves ([Q-literals]). That makes `[[fail("x")], [1]]` an array of `[i64; 1]`, and `if (ready) { [fail("x")] } else { [1] }` an `[i64; 1]`.
- **Trait bounds.** A `never` argument meets any trait bound of a type parameter, so `show(fail("x"))` compiles for `fun show[T: Display](value: T)`.
- **Functions.** `typeJoin` joins a function that returns `never` with a function of the same parameters that returns another type, for the branches of an `if` or `match` and the items of an array.

```kirby
fun total(ready: bool): [i64; 1] {
  let nested = [[fail("no first")], [1]];

  return if (ready) { [fail("not ready")] } else { nested[1] };
}
```

A `never` value can't be taken apart, so a field, a method, a call, an index into it and a tuple, list or struct pattern are errors ([Q-take-apart]).

#### Part 5: Docs and tooling

Built.

- The book has a `never` row in its builtin types table and a Never section in `book/src/basics.md`. `docs/TYPES.md` has a Never section, and the changelog has an entry under Next. The reference for `@panic` and `@exit` (`book/src/reference/builtin-functions.md`) and the AST reference (`neverReturns` on `CallNode`) say it too.
- The hovers for `@panic` and `@exit` in the VS Code extension show the new type, and the grammar highlights `never` as a primitive type.
- Also built with it, and not part of the type: writing type arguments on a call, such as `identity[i64](3)`, is `Can't write type arguments on a call. The type parameters are filled from the arguments, or from the type the result is used as, such as `let n: i64 = identity(3);`.` It was `Can't index into a fun (_) => _.` The new message is only given when the index is a type name, so indexing a generic function with a number keeps the old one. [Generic Types Proposal] 10.2 asks whether explicit type arguments should be allowed.

## What Is Left

| Work                                                                                                       | Where it belongs                              |
| ---------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| `???` typed `never`, so it fits any type and ends a path (Part 3)                                          | [Unimplemented Proposal]                      |
| A `match` on a generic enum of `never`, such as `Maybe[never]` ([Q-generic-enums])                         | [Never Variant Match Proposal]               |
| Taking a `never` value apart: a field, a method, a call, an index into it, a tuple, list or struct pattern | No proposal. Refused for now ([Q-take-apart]) |

Limits that stay for now:

- `never` can't be written as the type of a variable, parameter, struct field, tuple item or type alias ([Q-places]). A variable with no written type can still get `never`, as in `let v = fail("x");`, and nothing can be stored in it.
- Code after a call that never finishes compiles with no message. A rule for it belongs to the [Linter Proposal].

## Impacts

### Existing Syntax Or Behavior

- `@panic` changed type from `(string) -> unit` to `(string) -> never`, and so did `@exit` from `(i64) -> unit`. A program that uses their result as a `unit` is the only one affected. `var x = @panic("a"); x = 3;` was `Expected unit, got i64. 'x' is unit.` and is `Expected never, got i64. 'x' is never.` (verified on `67fb75fd` and on `from_commit`).
- `never` is a type name like `unit` and `bool`, not a reserved word ([Q-name]). `var never = 3;` still compiles, and `struct never`, `enum never`, `trait never` and `type never = ...` are `'never' is a built-in type and can't be the name of ...`.

### Related Proposals

- [Pattern Matching Proposal] — built a special case for `@panic` (`typchkIsPanicCall`) that this proposal removed. An arm of a `match` can stop the program (`0 => @panic("no")`), and the same holds for an arm that calls a function of the program's own (`never_call_in_match_arm_takes_the_other_type`).
- [Unimplemented Proposal] — `???` was planned to need an expected type. With this type it is an expression of any type, and the alternative it listed as a bottom type is this proposal. Part 3 moved there ([What Is Left]).
- [Try Operator Proposal] — `?` leaves the function on an error, the same shape as an arm that ends. `Result[i64, never]` needs generic enums.
- [Trait Types Proposal] — a call to a trait method that is declared to return `never` ends a path when it is called on a struct. A call through a trait typed value would end one too. A method that returns `never` can implement a trait method that returns another type ([Q-trait-impl]).
- [Enums Proposal] and [Generic Types Proposal] — `Result[i64, never]` and `Maybe[never]` need generic enums. How a `match` on one is covered is in the [Never Variant Match Proposal]. A variant built from a `never` value should follow the rule for literals ([Q-literals]).

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The tests are in the language repository:

- `tests/run/never_type/` has 72 programs, named for what they check. The ones for Part 4 include `never_list_as_wider_list_errors`, `never_method_implements_a_trait_method_that_returns_a_number`, `never_operand_in_arithmetic_is_never`, `never_argument_does_not_set_the_type_parameter_before_a_later_argument`, `never_operand_in_a_cast_stops_the_program`, `never_match_value_with_literal_patterns_stops_the_program`, `never_array_in_an_array_takes_the_other_item_type`, `never_struct_with_a_never_field_takes_the_other_type`, `never_function_in_a_branch_takes_the_other_function_type`, `never_value_cannot_be_used_like_a_value_errors` and `never_real_list_of_never_does_not_join_a_list_of_numbers_errors`.
- `tests/run/native_functions/native_fn_exit_*.krb` has 11 programs. Two were added, `native_fn_exit_ends_function_path` and `native_fn_exit_call_fits_where_a_number_is_expected`.
- `tests/run/native_functions/native_fn_panic_*.krb` has 14 programs ([Part 2](#part-2-replacing-the-special-case)).
- `unit/types.c` checks that `never` equals only itself, prints as `never`, and is accepted where any type is expected and nowhere as the expected type.

The three that follow are the closest to the ones this proposal first listed.

##### tests/run/never_type/never_function_ends_a_path.krb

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

###### Outcome

Prints `zero`. Exit code 0. Before [PR #253] it was `'describe' must return string on every path.`

##### tests/run/never_type/never_function_that_can_finish_errors.krb

```kirby
fun fail(message: string): never {
  @println(message);
}

fun maybeFail(broken: bool): never {
  if (broken) {
    @panic("broken");
  }
}

fun main(): unit {
  fail("oops");
}
```

###### Outcome

Two compile errors, `'fail' returns never, so every path has to stop the program.` and the same for `maybeFail`. Exit code 65.

##### tests/run/never_type/never_call_in_match_arm_takes_the_other_type.krb

```kirby
fun fail(message: string): never {
  @panic(message);
}

fun describe(quantity: i64): string {
  return match (quantity) {
    0 => fail("empty"),
    1 => "one",
    _ => "many",
  };
}

fun main(): unit {
  @println(describe(1));
  @println(describe(5));
}
```

###### Outcome

Prints `one` and `many`. The `fail` arm is `never`, so the `match` is a `string`. Exit code 0.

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

### **Q:** Where can the `never` type be written?

<!-- [Q-places]: #q-where-can-the-never-type-be-written -->

**Status:** Answered

The first build accepted `never` wherever a type can be written: for a variable, a parameter, a struct field, a tuple item, a type alias, as an item type of a list, inside a function type and as a type argument. No value has the type, so most of those places can never hold anything.

Options: (a) Anywhere a type can be written. (b) Only as a return type and as a type argument, such as `[never]`, `Box[never]` or the `never` in `Result[i64, never]`. (c) Only as a return type, as in PHP. This would rule out `Result[i64, never]`.

Other languages, checked for this proposal by running their compilers where one was available (versions in brackets):

- TypeScript [7.0.2] accepts `never` in every place tried: a variable (`const v: never = fail();`), a parameter, an interface field, and type arguments (`Result<number, never>`, `never[]`, `Promise<never>`). Only `const bad: never = 3;` is an error.
- Python accepts `Never` everywhere tried. mypy [2.3.1] takes a variable, a parameter, a class attribute and type arguments (`Result[int, Never]`, `list[Never]`, `dict[str, Never]`), and pyright takes a variable and a parameter. Both reject `bad: Never = 3`.
- Kotlin [2.5.0] accepts `Nothing` everywhere tried: a top level and a local variable, a parameter, a constructor property, a `typealias`, `Nothing?` and `List<Nothing>`. Only `val bad: Nothing = 3` is an error.
- Zig [0.17.1] is mixed for `noreturn`. A variable, `?noreturn` and `anyerror!noreturn` compile. A struct field can be declared, but the struct can't be given a size (`no size available for uninstantiable type`). A parameter (`parameter of type 'noreturn' not allowed`), an array, a pointer, a slice and a tuple field are errors.
- PHP [8.3.6] allows `never` only as a return type. A parameter is the fatal error `never cannot be used as a parameter type`, and a property is `Property C::$x cannot have type never`. PHP has no generic types.
- Rust [1.97.0] accepts `!` only as a return type on stable. `let v: !`, a field, a parameter, `Result<u32, !>` and `Vec<!>` are all error E0658, "the `!` type is experimental". With the feature switched on (`#![feature(never_type)]`, using `RUSTC_BOOTSTRAP=1` on a stable compiler) all of them compile, and only `let bad: ! = 3;` is an error (E0308). A variable with no annotation, `let v = fail();`, compiles on stable.
- Swift and Dart were not run, because no compiler for them was available. [Apple's page for `Never`](https://developer.apple.com/documentation/swift/never.md) says it is an enum with no cases and shows `Result<Int, Never>`, a type argument, with no variable. The Dart [null safety specification](https://github.com/dart-lang/language/blob/master/accepted/2.12/nnbd/feature-specification.md), the first 100,000 of 107,499 characters, calls `Never` a built-in, non-nullable type and infers `<Never>[]`, with no example of declaring a variable.

None of those languages stops at exactly a return type and a type argument. TypeScript, Python and Kotlin accept the type in every place. Rust on stable accepts it only as a return type. PHP accepts it only as a return type. Zig refuses it in some places, such as a parameter.

#### Answer

(b), December 2026, as the owner's wording in the non-goals says. A variable, parameter, struct field, tuple item or type alias with the type is `'never' can only be a return type or a type argument.` A list item type (`[never]`), a generic argument (`Box[never]`) and the return type of a function type (`fun (string) => never`) are accepted. A variable whose type is inferred as `never`, as in `let v = fail();`, is accepted too, as in Rust, because nothing is written and the code after it can never run.

### **Q:** Does a `[never]` that exists fit where `[i64]` is expected?

<!-- [Q-values]: #q-does-a-never-that-exists-fit-where-i64-is-expected -->

**Status:** Answered

A `never` expression fits anywhere ([Q-subtype]). Inside a list, array or generic struct it is different. `let nothing: [never] = [];` is a real list, and `let numbers: [i64] = nothing;` would give two names for one list. `numbers.push(9)` would then put a number in a list that `nothing` says is empty of values, and `nothing.pop()` would return a number as a `never`. Options: (a) Accept it, as for a single value. (b) Refuse it, so a list of `never` is only accepted where `[never]` or a type parameter is expected.

Other languages, run for this proposal:

- Rust [1.97] refuses `Vec<!>` as `Vec<i32>`.
- Kotlin refuses `MutableList<Nothing>` as `MutableList<Int>`, and accepts a read-only `List<Nothing>` as `List<Int>`.
- Scala [3.5.2] refuses `Array[Nothing]` and `ListBuffer[Nothing]` as the `Int` versions, and accepts a read-only `List[Nothing]`.

Kirby's lists can be changed through any name, so they are the mutable case.

#### Answer

(b), December 2026. `Expected [i64], got [never].` A type parameter still takes it. A literal is different, because it never produces a list ([Q-literals]).

### **Q:** Is an operator with a `never` operand accepted?

<!-- [Q-operators]: #q-is-an-operator-with-a-never-operand-accepted -->

**Status:** Answered

`1 + fail("x")` stops the program at the call, so the addition never runs. Options: (a) Accept it, check the other operand as if the `never` one had its type, and give `never` for arithmetic. (b) Refuse it.

Other languages, run for this proposal:

- TypeScript [7.0.2], Python (mypy and pyright), Flow and Zig accept it.
- Rust [1.97] refuses it.
- Kotlin and Scala refuse it. The errors are about choosing between overloaded `+` methods, so it reads as a side effect of overloading and not a rule about `Nothing`. That is not proven. Kirby's number operators are not overloaded.

#### Answer

(a), December 2026, because `never` is a bottom type. `true + fail("x")` is still an error, as the other operand is checked. The error names the operands as written: `got bool and never`. Arithmetic and unary `-` give `never`. A comparison such as `fail("x") < 2` is still a `bool`. The choice is in one place, `typchkInferBinary`.

### **Q:** Can a method that returns `never` implement a trait method that returns another type?

<!-- [Q-trait-impl]: #q-can-a-method-that-returns-never-implement-a-trait-method-that-returns-another-type -->

**Status:** Answered

`impl Source for Exhausted { fun next(self): never { @panic("no more numbers"); } }` for `fun next(self): i64;`. A call through the trait never gives back a value of the wrong type, because the method never returns. Options: (a) Accept it. (b) Require the same type.

Other languages, run for this proposal: TypeScript, Python, Zig, Kotlin and Scala accept it. Rust [1.97] refuses it.

#### Answer

(a), December 2026. The parameters still have to match. The other way round is an error: a trait method that returns `never` can't be implemented by a method that returns `i64`.

### **Q:** What can be done with a `never` value?

<!-- [Q-take-apart]: #q-what-can-be-done-with-a-never-value -->

**Status:** Answered

A `never` value fits where a value is used, such as an operand, a cast, an index, a placeholder in a string and the value of a `match` with literal or variant patterns. Taking it apart is another thing, as it has no fields, methods or items to look at. Options: (a) Refuse a field, a method, a call, an index into it and a pattern for a tuple, list or struct. (b) Accept them all, with the parts typed `never`.

Other languages, run for this proposal:

- A field or method on it is refused by Rust, TypeScript, Kotlin and Scala. Python accepts it.
- Calling it is refused by Rust, TypeScript and Scala. Kotlin and Python accept it.
- Taking a tuple apart is refused by TypeScript, pyright, mypy, Rust and Kotlin. Rust accepts list and struct patterns, and Scala accepts them all.
- A cast, an interpolated string and a `match` with literal patterns are accepted by Rust, TypeScript, Kotlin and Scala.

#### Answer

(a), December 2026. Most of the languages agree. Taking it apart could be allowed later, with the parts typed `never`, without breaking any program that compiles now.

### **Q:** Is a literal that holds a `never` value `never`?

<!-- [Q-literals]: #q-is-a-literal-that-holds-a-never-value-never -->

**Status:** Answered

`[[fail("x")], [1]]` has an inner literal that is typed `[never; 1]`, so the outer array gets that item type, and `[1]` doesn't fit it. The same happens for `if (c) { [fail("x")] } else { [1] }`. The inner array can't exist, because the program stops while building it. Options: (a) Type a literal that can't be made as `never`. (b) Join `[never; 1]` and `[i64; 1]` by hand in each place that compares types, which would also have to allow `[never]` values that exist, and that is the hole in [Q-values].

Rust gives the same result: an expression that diverges unifies with any type, so `vec![vec![panic!()], vec![1]]` and an `if` with `vec![panic!()]` in one branch compile. TypeScript, Python, Kotlin and Scala accept both forms too.

#### Answer

(a), December 2026. These are `never`: an array literal whose values are all `never`, a tuple literal with a `never` item, a generic struct literal whose type argument is `never`, and a generic call that only a `never` argument fills, such as `wrap(fail("x"))`. An array with a `never` value and other values, such as `[fail("x"), 1]`, takes the type of the other values. A `[never]` that exists, such as a parameter, is not a literal and is still refused ([Q-values]).

### **Q:** How is a `match` on a generic enum of `never` covered?

<!-- [Q-generic-enums]: #q-how-is-a-match-on-a-generic-enum-of-never-covered -->

**Status:** Open, moved to the [Never Variant Match Proposal]

Kirby has no generic enums yet (`enum Maybe[T] {...}` is `Expect '{' before enum body.`), so this can't be tried. When they exist, a `match` on `Maybe[never]` has to decide whether the `Some` arm can be left out, because a `Some(never)` can't be built. Options: (a) Allow it, as Rust does. (b) Require every arm, as TypeScript does (TS2366). A variant built from a `never` value should follow [Q-literals]. The same question comes up for `Result[i64, never]` in the [Result Proposal].

Rust [1.97] allows leaving out the arm, run for this proposal. TypeScript [7.0.2] gives TS2366, run for this proposal.

This was closed with the question open. It is now in the [Never Variant Match Proposal].

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Never type**: A type with no values. An expression of this type never finishes, so there is nothing to use.
- **Path**: One way the code in a function can run from the start to the end.
- **Ends a path**: A statement or expression after which the rest of the path does not run. `return`, `break`, `continue`, `@panic`, `@exit` and a call to any function that returns `never` do.
- **Type argument**: A type written inside the brackets of another type, such as the `i64` in `[i64]` or in `Box[i64]`.
- **Bottom type**: Another name for a type with no values that is a subtype of every type.
- **Literal**: A value written out in the code, such as `[1, 2]`, `(1, 2)` or `Box { item: 1 }`.
- **Divergence**: Another word for an expression that never finishes. Rust says an expression "diverges".

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals
[What Is Left]: #what-is-left

<!-- Related proposals -->

[Never Variant Match Proposal]: ../never-variant-match/PROPOSAL.md
[Try Operator Proposal]: ../try-operator/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Unimplemented Proposal]: ../unimplemented/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Enums Proposal]: ../enums/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md

<!-- Questions -->

[Q-name]: #q-what-is-the-type-called
[Q-subtype]: #q-is-never-accepted-where-any-type-is-expected
[Q-assert]: #q-is-a-failed-assert-never
[Q-places]: #q-where-can-the-never-type-be-written
[Q-values]: #q-does-a-never-that-exists-fit-where-i64-is-expected
[Q-operators]: #q-is-an-operator-with-a-never-operand-accepted
[Q-trait-impl]: #q-can-a-method-that-returns-never-implement-a-trait-method-that-returns-another-type
[Q-take-apart]: #q-what-can-be-done-with-a-never-value
[Q-literals]: #q-is-a-literal-that-holds-a-never-value-never
[Q-generic-enums]: #q-how-is-a-match-on-a-generic-enum-of-never-covered

<!-- External -->

[PR #253]: https://github.com/kirbylang/kirbylang/pull/253
