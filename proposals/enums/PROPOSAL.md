---
status: Closed
category: feature
created: 2026-09-20
from_commit: 83b9d9d2
---

# Proposal: Enums

This proposal adds enums to Kirby: a type that is exactly one of a fixed set of named variants. A variant can be a plain name (`Red`), can carry values (`Bool(bool)`, or `Function { args: ..., body: ... }`), and an enum can take type parameters (`Option[T]`). It is heavily influenced by Rust. This is a skeleton built from [Issue #39], a first pass in three parts: Simple, With Values, and Generic Params. The three parts depend on different proposals, so the plan builds them in stages.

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

Kirby has no way to define a type that is "one of these alternatives". The workarounds all leave a gap:

- **Numbers or strings as names.** `let red = 0;` says nothing about which other numbers are valid colors, and nothing stops a color being added to a count.
- **A struct with a tag field.** It works, but the tag is again a number or a string, and every place that uses the struct must remember which fields go with which tag.
- **`nil` for "no value"** (since removed). Some natives may return nothing. `@argv`, `@prompt` and `@stdin` have no type signature, and `docs/TYPES.md` says why: they "return nothing on some paths and so need `Option[T]`".

[Issue #39] sketches enums in three parts. Simple:

```kirby
enum Colors {
  Red, // 0
  Green, // 1
  Blue, // 2
}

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

@assert(Colors.Red == Colors.Red, "Enum variants equal themselves");
@assert(Colors.Red == Colors.Blue, "Enum variants do equal each other");
```

The last line says variants "do equal each other". `Colors.Red == Colors.Blue` would be `false` for two different variants, so the assertion would fail. This proposal reads it as a typo for `!=`, in the same way the tuples issue asserts `(1, 2, 3) != (4, 5, 5)`.

With Values:

```kirby
enum AstNode {
  Bool(bool),
  String(string),
  Number(f64),
  Function {
    args: Array[AstNode],
    body: AstNode,
    returnType: AstNode,
  }
}
```

Generic Params:

```kirby
enum Option[T] {
  None,
  Some(T),
}

enum Result[T, E] {
  Err(E),
  Ok(T),
}
```

Verified against a clean build of `9726657a`, before Part A was built, `enum Enum { A, B, C }` reports `Error at 'enum': Expect ';' after expression.` and then `Error at '}': Expect expression.`

Several things that existed shape the design. Each was verified against `9726657a`; some have changed since (`enum` is now reserved, `@argv`, `@prompt` and `@stdin` are typed, and `nil` has been removed):

- **`enum` is a valid variable name.** `var enum = 1;` works. No `.krb` file in the repository uses it.
- **Declarations are top level only.** A `struct`, `impl`, `trait`, or `type` inside a function or block is a compile error: `'struct', 'impl', 'trait', and 'type' are declarations and can only appear at the top level.` The check is in `declaration()` in `src/parser.c`.
- **`impl` has no way to name an enum.** `impl Colors` for a name that is not a type reports `Unknown type 'Colors'.` The sketch needs `impl Display for Colors`.
- **The type checker has no enum kind.** The kinds are listed in `TypeKind` in `src/types.h`. Struct types are compared by name, and enum types should work the same way.
- **A value has no room for a tag.** A value is a bool, `nil`, a number, or a pointer to a heap object (`src/value.h`). Objects are the only kind that can carry extra data.
- **`Type.name` is already the way to reach a static method.** `Point.origin()` and `Struct.new(123)` work today. `Colors.Red` in the sketch looks the same. There is no `::` token.
- **Array types are written `[T]`.** `struct Node { pub var args: [Node]; }` compiles and checks its items: `Node { args: [1] }` reports `Expected Node, got i64.` A struct can also refer to itself directly as a field type: `struct Node { pub var next: Node; }` compiles. Generic arguments work for structs a program declares ([PR #169]): `struct Box[T]` and `Box[Node]` compile.
- **`==` on a struct calls its `Eq` `equals` method** ([PR #176](https://github.com/kirbylang/kirbylang/pull/176); see the [Generic Types Proposal] Part 1.4). `==` on other objects, such as arrays, compares identity.
- **`nil` has the type `unit`.** `let x: f64 = nil;` reports `Expected f64, got unit.` So `nil` cannot stand for a missing `f64` in the type system today. `??` exists, and is accepted on a typed value.
- **A struct without `Display` still prints.** `@println(S {})` writes `S instance`.

## Proposed Changes

### Part A: Enums with plain variants

```kirby
enum Colors {
  Red,
  Green,
  Blue,
}
```

#### Declaring

- An enum is declared at the top level with `enum`, a name, and a list of variants in braces. A trailing comma is allowed, as in the sketch. Kirby allows one wherever commas separate items ([Trailing Commas Proposal]).
- `enum` becomes a reserved word ([Q-keyword]).
- An enum needs at least one variant ([Q-empty]). Two variants cannot have the same name.
- An enum can be used before the line that declares it, the same as a struct.
- The type is compared by name, the same as a struct: two enums with the same variants are different types.

#### Writing a variant

- A variant is written with `::`, as in `Colors::Red`. `Colors.Red` is an error, and so is assigning to a variant ([Q-variant-access]).
- A type alias of an enum, and `Self` inside the enum's `impl` blocks, also work before `::`.

#### Methods and traits

- `impl Colors { ... }` and `impl Trait for Colors { ... }` work as they do for structs.
- A static method cannot have the name of a variant, including a method that comes from a trait. An instance method can.
- Operators other than `==` and `!=` need their trait, as for structs.

#### Equality

- `==` and `!=` between two values of the same enum are true when they are the same variant. This works without writing an `impl Eq` ([Q-equality]).
- Every enum counts as implementing `Eq`: it can be used where a `T: Eq` is needed, it has `.equals`, and `impl Ord` does not need a written `impl Eq`.
- A written `impl Eq` replaces how the enum compares.

#### Printing

- Printing an enum and interpolating it both need `impl Display`. Without one it is a compile error, for the enum on its own, in a list or array, or through a type parameter with no `Display` bound ([Q-print]).

```kirby
impl Display for Colors {
  fun to_string(self): string =
    if (self == Colors::Red) "Red" else if (self == Colors::Green) "Green" else "Blue";
}
```

#### Numbers

An enum has numbers if it writes a number type, or gives any variant a value. Otherwise it has none ([Q-discriminants]).

```kirby
enum(u8) A { Red, Green }     // u8: 0, 1
enum B { Red = 4, Green }     // i64: 4, 5
enum C { Red = 4u8, Green }   // u8: 4, 5
enum D { Red, Green }         // no numbers
```

- The number type is a whole number type, written as `enum(u8) Colors`.
- With no type written, a suffixed value sets the type. With no suffix either, it is `i64`.
- A value is written with `=`. It is a number literal with an optional `-`, not an expression. A suffix must match the enum's number type, and the number must fit in it.
- The first variant is `0` unless it has a value. A variant without a value is one more than the variant before it.
- No two variants share a number.
- `as` casts a variant to any whole number type that can hold every number of the enum. Any other cast of an enum is a compile error, and so is casting an enum with no numbers. All of this is checked at compile time.
- A number cannot be turned into a variant.

### Part B: Variants that carry values

A variant can hold values, in two shapes:

```kirby
enum Shape {
  Circle(f64),
  Rect { width: f64, height: f64 },
  Empty,
}
```

- **Tuple-like:** `Circle(f64)` holds values by position.
- **Struct-like:** `Rect { width: f64, height: f64 }` holds values by name.
- A single enum can mix plain, tuple-like, and struct-like variants, as `AstNode` does.
- The values in a variant are always public, as in Rust, so a pattern can read them from anywhere. They cannot be assigned. This holds for both shapes ([Q-variant-fields]).
- An enum can refer to itself, as `body: AstNode` does. Structs can already do this.
- A value is built with the enum and variant names: `Shape::Circle(1)`, `Shape::Rect { width: 1, height: 2 }` ([Q-variant-fields]).
- Two values are equal when they are the same variant and every value is equal. This works with no `impl Eq` when every value can be compared ([Q-equality-payload]). An enum with values can't have numbers ([Q-payload-numbers]).
- The values inside a variant can only be read with a pattern, because the value might be a different variant. This is why Part B depends on the [Pattern Matching Proposal]: without it a value can be built and can never be taken apart.
- `Array[AstNode]` in the sketch is written `[AstNode]`, which needs no generics and checks the items.
- Built in [PR #254]. Not built: a variant's name used as a function (`let make = Shape::Circle;` is `Variant 'Circle' holds values. Build it as 'Shape::Circle(f64)'.`), and `..` in a variant pattern, which is an error as it is in a tuple or struct pattern ([Q-tuple-rest]).

### Part C: Enums with type parameters

```kirby
enum Option[T] {
  None,
  Some(T),
}
```

- Type parameters are written in square brackets, as for generic structs (`Struct[T]`), which the checker accepts since [PR #169].
- Built in [PR #275] (the generic type information that structs and enums share) and [PR #276] (type parameters on enums, with bounds, and `Option::None` taking its type from where it is used). Verified on `8fcbf73d`.
- `Option[T]` and `Result[T, E]` are the two the sketch names. Where they are defined is [Q-option-home], and how `Option[T]` relates to `nil` is [Q-option-nil]. How `Result` is used, which natives return it, and the `?` operator are in the [Result Proposal].
- `??` accepts an `Option[T]` on the left and a `T` on the right, and gives a `T`: `None` takes the right side. This is the answer to [Q-option-nil]. Built in [PR #277] with no new instruction: the compiler uses the instructions it has. `??` on anything but an `Option` is a compile error.
- `Option[T]` is built in [PR #277], and `Result[T, E]` in [PR #279]. Both are declared at the end of `stdlib/stdlib.krb`. `Option` has `is_none`, `is_some`, `unwrap`, `expect`, `unwrap_or`, `unwrap_or_else` and `map`, which this proposal did not list. `Result` has `is_ok`, `is_err`, `unwrap` and `unwrap_err`. `Option` prints, as `Some(1)`. `Option` has no `Eq` impl, so `==` on it needs a written one ([Option Equality Proposal]). A variant on the right of `==` does not take its type from the left side ([Comparison Type Inference Proposal]).
- A variant with no values takes its type from where it is used. [PR #280] passes that expected type into `if` branches, `match` arms and the last line of a block. [PR #282] types it from the other items when nothing else gives a type: the other arguments of a generic call, the fields of a generic struct literal, the items of a list, and the other branch of an `if`/`else` or the other arms of a `match`, including nested ones. `[Option::None, Option::Some(1)]` needs no type. If nothing in the group fixes the type, the error is still `Can't tell the type arguments of 'Option'.` A tuple is not included: its items have independent types, so `(Option::None, Option::Some(1))` is correctly an error. A group that fixes only one of two type arguments is not enough: `[Result::Ok(1), Result::Err("x")]` is `Can't tell the type arguments of 'Result'.`, and its hint suggests `Result[i64, i64]`, which is wrong for the error type. Both are in the [Combined Type Arguments Proposal].
- Part C is built on the [Generic Types Proposal].
- A `match` on an enum of `never`, such as `Maybe[never]`, has to cover the variant that holds it today. Whether it should is in the [Never Variant Match Proposal]. `never` is built ([Never Type Proposal]), and a variant built from a `never` value should be `never` itself ([Q-literals]).
- The natives that the changelog listed as pending `Option[T]`: `@argv` returns an `Option[string]` ([PR #277]). `@prompt(message)` takes a string, `""` for no message, and returns an `Option[string]`, which is `None` when the input has ended and nothing was read. `@stdin()` takes no message and returns a `string`, empty when nothing was sent ([PR #281]). Both differ from the plan below, where each returned an `Option[T]` and took the message as optional. `@str_index_of` returns an `Option[i64]`, with the other natives in the [Result Proposal].
- Part C removed `nil` ([Q-option-nil]). `nil` is now an ordinary name, and `@is_nil` and the instruction that tested for `nil` are gone. `OP_NIL` and `NIL_VAL` are now `OP_UNIT` and `UNIT_VAL`. `()` prints as `()`, `@typeof(())` is `"()"`, and `$"{()}"` works ([Q-unit-methods]). Removing `nil` also tightened three rules: `!` needs a `bool`; an `if` without `else` is `unit`, so its block must be `unit` too; and a variable can no longer be read before it is assigned, following the definite assignment rules of Java.
- C builds an `Option` with `stdlibVariant` in `src/native.c`, which finds the enum by name on its first use and keeps it in `vm.stdlibEnums`, as Swift's `getOptionalDecl()` does ([Swift Optional lookup]). Natives that take an `Option` or a `Result` as an argument are in the [Native Enum Arguments Proposal].
- The sketch lists `Err` before `Ok` in `Result`, where Rust lists `Ok` first. The order only matters to a program if the enum has numbers ([Q-discriminants]).

### Goals and Non Goals

What this proposal covers:

- `enum` declarations with plain variants, and `impl` and trait impls on enums
- `==` and `!=` on enums
- Numbers on variants, and casting a variant to its number
- Requiring `Display` to print an enum
- Variants with values, in both shapes, and enums that refer to themselves
- Enums with type parameters, once generics exist
- `??` on an `Option[T]`
- Removing `nil`, once `Option[T]` exists
- Building the parts in an order where each can ship without the next

The following is intentionally left out of scope for this proposal:

- `match` and checking that every variant is handled. See the [Pattern Matching Proposal].
- Generating `Display` or `Eq` for an enum. The sketch writes `Display` by hand. See the [Macros Proposal].
- Turning a number into a variant
- Using a variant without writing the enum's name in front of it. [Q-bare-variants] is answered: a pattern writes the enum name. Leaving it out with a `use` line is the [Use Enum Variants Proposal].
- Declaring an enum inside a function or block. The top level rule for declarations stays.
- The `Result` type's uses: natives that return it and the `?` operator. See the [Result Proposal].

### Implementation Plan

This plan is preliminary. It names the parts of the code that are expected to change so the size of the work is visible. Part A needs nothing else. Part B needs the [Pattern Matching Proposal]. Part C needs the [Generic Types Proposal].

#### Part 1: Scanner and parser (A)

- A new keyword token, `TOKEN_ENUM`, in `src/token.h`, recognised in `identifierType` in `src/scanner.c`, and a new token, `TOKEN_COLON_COLON`, for `::`.
- An `enumDeclaration` next to `structDeclaration` in `src/parser.c`, and new AST nodes for a declaration and for a variant.
- `declaration()` checks a list of four keywords to give the top level error. `enum` joins that list, and the message changes to name it.

#### Part 2: Type checker (A)

- An enum type reuses the struct type in `src/types.h`, marked as an enum and holding its variants and their numbers. `impl`, `impl Trait for`, and comparing by name then share the struct code.
- `Colors::Red` is checked as a value of type `Colors`, and an unknown variant is a compile error.
- `==` and `!=` are allowed between two values of one enum type. An enum implements `Eq` when it has no values, or when every value it holds can be compared ([Q-equality], [Q-equality-payload]).
- Printing an enum without `Display` is an error ([Q-print]).
- The numbers are checked, and so are casts.

#### Part 3: Compiler and virtual machine (A)

- An enum declaration is its own kind of object (`ObjEnum`, made by `OP_ENUM`), not a struct. It holds the name, a table of variants and a table of methods. Each plain variant is one object (`ObjVariant`), created with the enum ([Q-representation]). The garbage collector in `src/gc.c` visits them.
- In the type checker an enum is its own type (`TYPE_ENUM`), not a struct with a flag. Structs and enums share one method table type (`TypeMethods`) and read their type data only through checked helpers, so asking an enum for struct data stops a debug build at once.
- New instructions create a variant (`OP_VARIANT`), set its number (`OP_VARIANT_NUMBER`), and read it (`OP_GET_VARIANT`).
- The compiler gives each enum an `Eq` `equals` method, which a written `impl Eq` replaces.

#### Part 4: Variants with values (B)

- The parser accepts the tuple-like and struct-like shapes in a declaration.
- Building a value. The `{` after an expression currently only accepts a struct name (`Only a struct name can be initialized with '{'.`), so building a struct-like variant needs it to accept the enum and variant names.
- A call to a variant with values is checked like a call to a function of those values that returns the enum type. The bare name is not a function value.
- A variant with values is one heap object that holds its enum, its position in the declaration and its values. `OP_NEW_VARIANT` builds one, `OP_TEST_VARIANT` tests which variant a value is, and `OP_GET_VARIANT_VALUE` reads a value. The variant instructions take the variant's position, so the virtual machine looks up no name. Each also has a name operand that the virtual machine skips, so a bytecode listing shows the name.

#### Part 5: Enums with type parameters (C)

Part C is built in two series. The first gives a program `Option[T]` to write and use. The second changes the language and the natives to use it.

First series (built: [PR #275], [PR #276], [PR #277]):

- The generic fields of a struct type (the parameter count, the parameters with their bounds, and the declaration an instance such as `Box[f64]` comes from with its type arguments) move into one part that the struct data and the enum data both hold, as they both hold the part for methods and trait impls. This changes no behavior. Swift does it with a base declaration that struct, enum and class share, and Rust with a separate `Generics` value that any item can have. Neither copies the fields into each kind.
- Type parameters on an enum declaration, with bounds as on a struct, and type arguments where an enum type is written. The error that an enum takes no type arguments goes, and the tests that expect it change.
- The type substitution helper in the [Generic Types Proposal] (3.6) and each walker over a type's arguments handle enum types, the same as struct types. A walker that misses the enum gives a wrong answer and no error.
- A variant is built with its type argument taken from its values or from where it is used. `Option::None` has no value, so it needs the expected type (built, [PR #276], [PR #280], [PR #282]).
- `Option[T]` is declared in `stdlib/stdlib.krb` ([Q-option-home]). Built.

Second series (built):

- Built ([PR #277]): the checker's rule for `??` accepts an `Option[T]` on the left when the right side is a `T`, and the compiler tests for `None` with the instructions it has.
- Built ([PR #279]): `Result[T, E]` is declared in `stdlib/stdlib.krb`, with the uses in the [Result Proposal].
- Built ([PR #277], [PR #281]): `@argv` returns an `Option[string]`, `@prompt` too, and `@stdin` a `string`. See Part C above for how this differs.
- Built: `nil` and `@is_nil` are removed, and `@println(());` writes `()`.

#### Part 6: Docs and tooling

- `docs/TYPES.md` gets an Enums section. `docs/CHANGELOG.md` gets an entry. The book in `book/src/` describes enums and the new token and instructions.
- `enum` in the VS Code grammar (`vsc/syntaxes/kirby.tmLanguage.json`), and a hover.

## Impacts

### Existing Syntax Or Behavior

- `enum` becomes a reserved word ([Q-keyword]). It is a valid variable name today, so a program that uses it as one would stop compiling. Nothing in this repository does.
- The top level declaration error message changes to include `enum`.
- `impl` and `impl Trait for` accept an enum.
- `::` becomes a token. It is used only to name a variant. Static methods stay on `.`.
- An enum without `Display` cannot be printed, while a struct without one prints as `S instance` today.
- Existing structs are unchanged.

### Related Proposals

- [Pattern Matching Proposal] — Part B depends on it. Part A is useful without it, using `==` and `if`. A pattern names a variant as `Colors::Red`, and the enum name is always written ([Q-bare-variants]). A `match` has to cover every variant, and a variant pattern is `NODE_PATTERN_VARIANT`. Patterns for the values a variant carries came with Part B, and a `match` has to cover those values too.
- [Destructuring Proposal] — `let` can not take an enum apart, because the value might be a different variant. That is done with `match`.
- [Tuple Structs Proposal] — a variant like `Circle(f64)` is a close relative of a tuple struct. Both need positional values, so how they are built ([Q-constructor]) and stored should agree.
- [Generic Types Proposal] — Part C depends on it. The type substitution helper in 3.6 needs to handle enum types, and 10.4 (`==` on objects) affects [Q-equality].
- [Primitive Impls Proposal] — a variant is an object and not a plain number ([Q-representation]), so its methods are found through the enum's own method table, the same way as for a struct, and it can fill a bounded type parameter. A variant cast to a number is an ordinary number.
- [Macros Proposal] — the sketch writes `impl Display for Colors` by hand. Derive-style macros (7.7 in the [Generic Types Proposal]) could write it. The macros question about what form syntax takes ([Q-syntax]) could be answered by an enum much like `AstNode`.
- [Modules Proposal] — how an enum and its variants are made visible outside a file.
- [Debugger Proposal] — its variables view shows arrays and struct values, so a new kind of object needs a display.
- [Collection Methods Proposal] — methods that look something up, like finding an item, are natural users of `Option[T]`.
- [String Interpolation Proposal] — an enum can be interpolated when it implements `Display`, the same rule as printing it ([Q-print]).
- [Never Type Proposal] — Closed. `never` fits where any type is expected, and a literal with a `never` value in it is `never` ([Q-literals]). How a `match` on an enum of `never` is covered moved here from that proposal, and then to the [Never Variant Match Proposal].
- [Result Proposal] — designs how `Result[T, E]` is used: which natives return it, the `?` operator, and the error type. Natives written in C that create an `Option` or a `Result` need a way for C to build a value of a declared enum, which [Q-option-home] leaves for when the first one is written.
- [Map Proposal] — `@map_get` returns an `Option[V]`.
- [For-Each Proposal] — `in` has the same reserved word question as `enum` ([Q-keyword-in]).
- [Iterator Trait Proposal] — an iterator's `next()` returns an `Option[T]`, so it needs Part C.
- [Trait Types Proposal] — an enum can implement a trait (Part 2), so an enum value converts to a trait type the same way a struct does.
- [Top-Level Declarations Proposal] — `enum` would join `fun`, `struct`, `impl`, `trait`, and `type` in the list of declarations a file's top level may hold. A plain variant, `Colors::Red`, only builds data, so it is a comptime value. A variant with values, `Shape::Circle(1)`, would count as one when its contents do. `Option` and `Result` in `stdlib/stdlib.krb` ([Q-option-home], option (a)) are declarations only, so they fit.
- [Trailing Commas Proposal] — a comma after the last variant, and after the last value a variant holds, follows its rule.
- [Formatter Proposal] — prints a comma after the last variant when it breaks the list over lines ([Q-trailing-format] there).
- [Option Equality Proposal] — holds work that was left when this proposal closed.
- [Comparison Type Inference Proposal] — holds work that was left when this proposal closed.
- [Combined Type Arguments Proposal] — holds work that was left when this proposal closed.
- [Never Variant Match Proposal] — holds work that was left when this proposal closed.
- [Collection Variant Equality Proposal] — holds work that was left when this proposal closed.
- [Native Enum Arguments Proposal] — holds work that was left when this proposal closed.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases. Tests for `match` on enums are here because that is where enums are used, and they need the [Pattern Matching Proposal].

##### NEW: tests/run/enums/enum_equality.krb

```kirby
enum Colors { Red, Green, Blue, }

fun main(): unit {
  @println(Colors::Red == Colors::Red);
  @println(Colors::Red != Colors::Blue);
}
```

###### Expected Outcome

Prints `true` twice. Exit code 0.

##### NEW: tests/run/enums/enum_impl.krb

```kirby
enum Colors { Red, Green }

impl Colors {
  pub fun is_red(self): bool = self == Colors::Red;
}

fun main(): unit {
  @println(Colors::Red.is_red());
  @println(Colors::Green.is_red());
}
```

###### Expected Outcome

Prints `true` then `false`.

##### NEW: tests/run/enums/enum_print_with_display.krb

```kirby
enum Colors { Red, Green }

impl Display for Colors {
  fun to_string(self): string = if (self == Colors::Red) "red" else "green";
}

fun main(): unit {
  @println(Colors::Red);
  @println($"{Colors::Green}");
}
```

###### Expected Outcome

Prints `red` then `green`.

##### NEW: tests/run/enums/enum_print_without_display_errors.krb

```kirby
enum Colors { Red }

fun main(): unit {
  @println(Colors::Red);
}
```

###### Expected Outcome

Compile error because `Colors` does not implement `Display`. Exit code 65.

##### NEW: tests/run/enums/enum_eq_impl.krb

```kirby
enum Colors { Red, Green }

impl Eq for Colors {
  fun equals(self, other: Self): bool = true;
}

fun main(): unit {
  @println(Colors::Red == Colors::Green);
}
```

###### Expected Outcome

Prints `true`.

##### NEW: tests/run/enums/enum_numbers.krb

```kirby
enum(u16) Status { Ok = 200, Created }

enum Level { Low, High }

fun main(): unit {
  @println(Status::Created as u16);
  @println(Status::Ok as i64);
}
```

###### Expected Outcome

Prints `201` then `200`.

##### NEW: tests/run/enums/enum_cast_errors.krb

```kirby
enum Plain { A }

enum(u16) Status { Ok = 300 }

fun main(): unit {
  let a = Plain::A as i64;
  let b = Status::Ok as u8;
}
```

###### Expected Outcome

Two compile errors: `Plain` has no numbers, and `u8` cannot hold `300`. Exit code 65.

##### NEW: tests/run/enums/enum_number_repeat_errors.krb

```kirby
enum Colors { Red = 1, Green = 0, Blue }

fun main(): unit {}
```

###### Expected Outcome

Compile error because `Blue` and `Red` would both be `1`. Exit code 65.

##### NEW: tests/run/enums/enum_unknown_errors.krb

```kirby
enum Colors { Red }

fun main(): unit {
  let c = Colors::Purple;
}
```

###### Expected Outcome

Compile error that `Colors` has no variant `Purple`. Exit code 65.

##### NEW: tests/run/enums/enum_dot_variant_errors.krb

```kirby
enum Colors { Red }

fun main(): unit {
  let c = Colors.Red;
}
```

###### Expected Outcome

Compile error, because a variant is written with `::`. Exit code 65.

##### NEW: tests/run/enums/enum_comparison_errors.krb

```kirby
enum A { X }

enum B { X }

fun main(): unit {
  let same = A::X == B::X;
}
```

###### Expected Outcome

Compile error because the two sides are different types. Exit code 65.

##### NEW: tests/run/enums/enum_static_clash_errors.krb

```kirby
enum Colors { Red }

impl Colors {
  pub fun Red(): Self = Self::Red;
}

fun main(): unit {}
```

###### Expected Outcome

Compile error that the name is already used by a variant. Exit code 65.

##### NEW: tests/run/enums/enum_duplicate_variant_errors.krb

```kirby
enum Colors { Red, Red }

fun main(): unit {}
```

###### Expected Outcome

Compile error that `Red` is declared twice. Exit code 65.

##### NEW: tests/run/enums/enum_empty_errors.krb

```kirby
enum Colors {}

fun main(): unit {}
```

###### Expected Outcome

Compile error that an enum needs a variant. Exit code 65.

##### NEW: tests/run/enums/enum_local_errors.krb

```kirby
fun main(): unit {
  enum Colors { Red }
}
```

###### Expected Outcome

Compile error that `enum` is a declaration and can only appear at the top level. Exit code 65.

##### NEW: tests/run/enums/enum_reserved_word_errors.krb

```kirby
fun main(): unit {
  var enum = 1;
}
```

###### Expected Outcome

Compile error. Exit code 65. Today this program compiles, so the change is documented in `docs/CHANGELOG.md`.

##### NEW: tests/run/enums/enum_variant_with_values.krb

```kirby
enum Value {
  Bool(bool),
  Number(f64),
}

fun main(): unit {
  let a = Value::Bool(true);
  let b = Value::Number(1);

  @println("built");
}
```

###### Expected Outcome

Prints `built`. Part B.

##### NEW: tests/run/enums/enum_variant_wrong_value_type.krb

```kirby
enum Value {
  Number(f64),
}

fun main(): unit {
  let a = Value::Number("a");
}
```

###### Expected Outcome

Compile error that `f64` was expected and `string` was given. Exit code 65.

##### NEW: tests/run/enums/enum_struct_like_variant.krb

```kirby
enum Shape {
  Rect { width: f64, height: f64 },
}

fun main(): unit {
  let r = Shape::Rect { width: 1, height: 2 };

  @println("built");
}
```

###### Expected Outcome

Prints `built`. The exact way to build a struct-like variant is [Q-variant-fields].

##### NEW: tests/run/enums/enum_recursive.krb

```kirby
enum List {
  End,
  Item(f64, List),
}

fun main(): unit {
  let list = List::Item(1, List::Item(2, List::End));

  @println("built");
}
```

###### Expected Outcome

Prints `built`.

##### NEW: tests/run/enums/enum_match_payload.krb

```kirby
enum Value {
  Bool(bool),
  Number(f64),
}

fun describe(v: Value): string {
  match (v) {
    Value::Bool(b) => if (b) "yes" else "no",
    Value::Number(n) => @number_to_string(n),
  }
}

fun main(): unit {
  @println(describe(Value::Bool(true)));
  @println(describe(Value::Number(3)));
}
```

###### Expected Outcome

Prints `yes` then `3`. Needs the [Pattern Matching Proposal].

##### NEW: tests/run/enums/enum_match_non_exhaustive.krb

```kirby
enum Colors {
  Red,
  Green,
}

fun name(c: Colors): string {
  match (c) {
    Colors::Red => "Red",
  }
}

fun main(): unit {}
```

###### Expected Outcome

Compile error that `Colors::Green` is not handled. Exit code 65. Needs the [Pattern Matching Proposal].

##### NEW: tests/run/enums/enum_generic_option.krb

The program uses the `Option` that `stdlib/stdlib.krb` declares. Declaring `enum Option[T]` in the test gives `Already declared in this scope.` ([Q-option-home]).

```kirby
fun main(): unit {
  let a: Option[f64] = Option::Some(1);

  @println(match (a) {
    Option::Some(n) => n,
    Option::None => 0,
  });
}
```

###### Expected Outcome

Prints `1`. Needs the [Pattern Matching Proposal] and the [Generic Types Proposal].

##### NEW: tests/run/enums/enum_generic_wrong_type.krb

The same applies: the test does not declare `Option`.

```kirby
fun main(): unit {
  let a: Option[string] = Option::Some(1);
}
```

###### Expected Outcome

Compile error that `string` was expected and `i64` was given. Exit code 65. Needs the [Generic Types Proposal]. Built, and the declaration clash is still there on `8fcbf73d`. The tests in the repository have different names.

## Outcome

**Status:** Accepted

Parts A, B and C are built. Part C landed in [PR #275], [PR #276], [PR #277], [PR #279], [PR #280], [PR #281] and [PR #282], and `nil` was removed in [PR #290]. What was left has its own proposals:

| Work | Where it went |
| --- | --- |
| `Eq` on `Option` | [Option Equality Proposal] |
| A variant on the right of `==` taking its type from the left | [Comparison Type Inference Proposal] |
| Several values that each give part of a type | [Combined Type Arguments Proposal] |
| A `match` on an enum of `never` | [Never Variant Match Proposal] |
| `==` on a variant that holds a list or an array | [Collection Variant Equality Proposal] |
| A native that takes an `Option` or a `Result` | [Native Enum Arguments Proposal] |

A variant's name used as a function, and `..` in a variant pattern, are not built and have no proposal.

## Questions

### **Q:** How is a variant written, and what else shares its name?

<!-- [Q-variant-access]: #q-how-is-a-variant-written-and-what-else-shares-its-name -->

**Status:** Answered

The sketch writes `Colors.Red`. Kirby already uses `Type.name` for static methods (`Point.origin()`, `Struct.new(123)`), and has no `::` token, so the sketch's form needs no new syntax. But a variant and a static method then share one set of names. `impl Colors { pub fun Red(): Self }` would clash with the variant `Red`, and building a variant with values, `Shape.Circle(1)`, is written exactly like calling a static method.

Options: (a) One shared set of names. A variant and a static method with the same name is a compile error. Simple, and easy to explain. (b) Two sets, told apart by context. Nothing clashes, but reading the code gets harder. (c) A different form for variants, such as `Colors::Red`. Clear, but a new token, and unlike everything else in Kirby.

A pattern has to write the enum's name ([Q-bare-variants], answered). Outside a pattern, leaving it out stays open.

#### Answer

(c), `Colors::Red`. `Colors.Red` does not reach a variant. Static methods stay on
`.` for now, and `::` is expected to be used for more later, such as longer names
through modules. A static method with the name of a variant is a compile error,
so that `Colors::name` can later reach a static method without two things
answering to one name. An instance method may share a variant's name. One risk is
accepted: if `Colors::method(value)` is added later, the variant wins, and such a
method can only be called on a value.

### **Q:** What is an enum value at run time?

<!-- [Q-representation]: #q-what-is-an-enum-value-at-run-time -->

**Status:** Answered

A value is a bool, `()`, a number, or a pointer to an object. There is no room in a value for a variant name.

Options: (a) Plain variants are numbers, and only variants with values are objects. No memory is used and `==` already works on numbers. But at run time `Colors.Red` is just `0`, so `@typeof` cannot tell it from a count, and a method call on it can only be resolved from the type the checker knows, the way the [Primitive Impls Proposal] does for `f64`. Two representations must also be kept in step. (b) Every variant is an object. Plain variants are created once, when the enum is declared, and shared, so `==` works by identity. A variant with values is a new object each time it is built. One representation, and a link from the object to its enum lets the virtual machine find methods, as it does for struct instances. (c) A new object for every use, even plain variants. Simplest to describe, wasteful, and `==` would need to look inside.

#### Answer

(b). Each plain variant is one object, created once and reused. In Part B, each
use of a variant with values creates a new object.

As built, December 2026: the enum itself is also its own object and its own type, and is not a struct that carries a flag. A variant points to an `ObjEnum`, and a method is looked up there. The first version reused the struct object. That let enum code reach struct-only code by mistake, and splitting them removed that. The only change a program can see is that `@typeof(Colors)` is `enum` and not `struct`. The bytecode for a declaration is `OP_ENUM` and not `OP_STRUCT`.

### **Q:** How does equality work on enums?

<!-- [Q-equality]: #q-how-does-equality-work-on-enums -->

**Status:** Answered

The sketch asserts that `Colors.Red == Colors.Red` with no `impl Eq` anywhere. For structs, `==` needs an `Eq` impl to compile, and then calls its `equals` method when it runs (verified on `main` at `89a0443`; see the [Generic Types Proposal] Part 1.4).

Options: (a) `==` works on any two values of one enum type with no `impl Eq`. Plain variants are equal if they are the same variant. Variants with values are equal if the variant is the same and each value is equal, item by item, as for tuples ([Q-equality-tuples]). (b) The same as structs: an `impl Eq` is needed, and `==` calls its `equals`. For a variant that carries values the author writes that method by hand. (c) Only plain enums can be compared until `Eq` can be generated by a macro.

#### Answer

For plain variants, (a): `==` works with no `impl Eq`. An enum with no values counts
as implementing `Eq`, and a written `impl Eq` replaces how it compares. Variants
with values are answered in [Q-equality-payload].

### **Q:** Can a program see or set the number of a variant?

<!-- [Q-discriminants]: #q-can-a-program-see-or-set-the-number-of-a-variant -->

**Status:** Answered

The sketch's comments (`// 0`, `// 1`, `// 2`) suggest every variant has a number, from its position. Options: (a) No. The order has no meaning to a program, and the comments only explain the sketch. This keeps the order free to change, and makes it the simplest representation ([Q-representation]). (b) Yes, there is a way to read it, such as a native function. Then the order of variants can never change without breaking users, and `Result` would number `Err` before `Ok`, unlike Rust. (c) Yes, and a variant can be given its own number, like `Red = 5`. This is C-like, and it makes the enum a set of numbers with names, which does not fit variants that carry values.

#### Answer

(c), and only for an enum that asks for it, by writing a number type or giving a
variant a value. The rules are in [Part A]. A variant can be cast to its number
with `as`. A number cannot be turned into a variant. Whether an enum with values
in its variants can have numbers is [Q-payload-numbers].

### **Q:** How are the values inside a variant declared, built, and read?

<!-- [Q-variant-fields]: #q-how-are-the-values-inside-a-variant-declared-built-and-read -->

**Status:** Answered

The sketch has two shapes, and each raises questions:

- **Declaring.** A struct-like variant writes `name: Type,` with commas, and a struct writes `pub var name: Type;` with semicolons. The values in a variant, in both shapes, are always public and never assignable. There is no `pub`, `let` or `var` on them. This is decided. A pattern is the only way to read a value, so a private one could only be matched inside the enum's own `impl` blocks, and a name bound by a pattern holds a copy, so there is nothing to assign to. Assigning could be added later with `var` if a way to reach the value is designed. Not decided: whether the separator should be a comma or a semicolon.
- **Building.** A tuple-like variant is built with a call, `Shape::Circle(1)`. That is the same call syntax the [Tuple Structs Proposal] asks about ([Q-constructor]), and the changelog says to deprecate calling structs. A struct-like variant would be built with braces, `Shape::Rect { width: 1, height: 2 }`. The parser only allows a struct name before `{` today.
- **Reading.** Only with a pattern. A `.0` is not offered, because the value might be a different variant.

The two proposals should agree on how a call builds a value.

#### Answer

Built in [PR #254].

- **Declaring.** Values are separated by commas, in both shapes, with a trailing comma allowed. A variant holds up to 255 values. A semicolon is `Expect ',' or '}' after variant.` They are always public and can't be assigned.
- **Building.** A tuple-like variant is built with a call, `Shape::Circle(2.0)`, and a struct-like variant with braces that name every value, `Shape::Rect { width: 3.0, height: 4.0 }`. Named values can be written in any order and are worked out in the order written.
- **Reading.** Only with a pattern. `shape.0` is `Can't access '.0' on a Shape.`

The call is the syntax that [Q-constructor] asks about for tuple structs, which is still open there. The two should agree.

### **Q:** Where do `Option` and `Result` live?

<!-- [Q-option-home]: #q-where-do-option-and-result-live -->

**Status:** Answered

Options: (Natives that return an `Option` or a `Result`, as the [Result Proposal] asks for, need C code to build one, which counts against (a).) (a) In `stdlib/stdlib.krb`, as ordinary Kirby enums. That file holds only `Date` today and runs before user code. It is simple and visible. But it puts `Option` and `Result` in every program's set of global names (the [String Interpolation Proposal] had the same worry about a `StringBuilder`, and chose a native instead), and native functions written in C would have to build a value of an enum declared in Kirby. (b) Built into the compiler, the way `Display`, `Eq`, `Ord`, and `Default` are already built in. C code can then create them, so natives could return `Option`. More C to write, and more to keep in step with Kirby's own rules. (c) Start with (a) for use in Kirby code, and give the natives an `Option` later once a way to build one from C is decided.

#### Answer

(a), for code written in Kirby. `Option[T]` and `Result[T, E]` are ordinary enums declared in `stdlib/stdlib.krb`, as `Display` and `Eq` are, and a program uses them with no import. A program that declares its own `Option` gets `Already declared in this scope.`, as it does today for `Date`.

As built ([PR #277]): a native written in C builds one with `stdlibVariant` in `src/native.c`, which looks the enum up by name in the globals on its first use and keeps it in `vm.stdlibEnums`, as Swift does ([Swift Optional lookup]). A native that takes an `Option` or a `Result` is in the [Native Enum Arguments Proposal].

### **Q:** How does `Option[T]` relate to `nil`?

<!-- [Q-option-nil]: #q-how-does-optiont-relate-to-nil -->

**Status:** Answered

`nil` has the type `unit`, so it cannot stand for a missing `f64` (verified: `let x: f64 = nil;` reports `Expected f64, got unit.`). That is why natives that may return nothing have no type. `??` picks the right side when the left is `nil`, and is accepted on typed values such as an `f64`.

Options: (a) Keep `nil` and `??` as they are. `Option[T]` is an ordinary enum next to them, and code chooses which to use. (b) Have `??` also work on `Option[T]`, choosing the right side for `None`. (c) Later, move "maybe no value" wholly to `Option[T]` and change what `nil` is.

#### Answer

(b), and (c) is the intent. `??` works on an `Option[T]` as long as the right side is a `T`, and the result is a `T`. `nil` goes away once `Option[T]` exists, and removing it is part of Part C.

As built: (b) is done ([PR #277]), and so is (c). `??` takes only an `Option`, and `nil`, `@is_nil` and `OP_JUMP_IF_NOT_NIL` are gone.

### **Q:** What should `unit`'s trait methods return?

[Q-unit-methods]: #q-what-should-units-trait-methods-return

**Status:** Answered

The [Primitive Impls Proposal] gave `unit` its impls. When this was asked, `to_string` was `"nil"`, `equals` is `true`, `cmp` is `0` and `default` is `()`. (Update (2026-12-13): the [Ordering Proposal] makes `cmp` return an `Ordering`, so `unit`'s `cmp` is `Ordering::Equal`.) Options: (a) keep all four. (b) keep only `Default`. (c) remove the impls. `$"{()}"` was rejected, which (a) would suggest allowing. `unit` is not the empty tuple ([Q-unit-empty]).

#### Answer

Update (2026-12-13): `unit` keeps its `Display`, which writes `()` and not `nil`. It also keeps `Eq`, `Ord` and `Default`. This replaces the earlier answer below, which removed `Display` and made `@println(());` a special case. `@println(());` and `$"{()}"` follow from the impl and need no exception. Built with the removal of `nil`.

Earlier answer, replaced: `unit` will have no `Display`. It keeps `Eq`, `Ord` and `Default`, as in Rust. `@println(());` will write `()`. Until `nil` is removed nothing changes. `$"{()}"` stays an error, because Kirby has no separate debug formatting.

### **Q:** How does an enum value print?

<!-- [Q-print]: #q-how-does-an-enum-value-print -->

**Status:** Answered

`@println` uses a struct's `Display` impl when it has one. Without one, a struct value prints as its name followed by `instance` (`S instance`, verified). Options: (a) The same for enums: `Display` if there is one, and `Colors instance` otherwise. No work, and not much use without a `Display`. (b) Without a `Display`, the variant, `Colors.Red`, and for a variant with values, `Shape.Circle(1)`. Friendlier and matches how a value is written.

#### Answer

Neither. Printing an enum and interpolating it both need `impl Display`, and
without one it is a compile error. The two work the same way. This also covers a
list or array of the enum, and a type parameter with no `Display` bound.

### **Q:** Is `enum` a reserved word?

<!-- [Q-keyword]: #q-is-enum-a-reserved-word -->

**Status:** Answered

`enum` is a valid variable name today (`var enum = 1;` works, verified). The choice is the same one the [Pattern Matching Proposal] has for `match` ([Q-keyword-match]): (a) reserve it, like every other keyword, and any program using `enum` as a name stops compiling. (b) Treat it as a keyword only where a declaration can start. Nothing breaks, but the parser has more to decide.

#### Answer

(a), `enum` is reserved. This does not decide `match` or `in`.

### **Q:** Can an enum have no variants?

<!-- [Q-empty]: #q-can-an-enum-have-no-variants -->

**Status:** Answered

Options: (a) No, it is a compile error. (b) Yes, as a type that has no values.

#### Answer

(a). An enum with no variants is a compile error.

### **Q:** How does equality work on variants with values?

<!-- [Q-equality-payload]: #q-how-does-equality-work-on-variants-with-values -->

**Status:** Answered

Each use of a variant with values creates a new object ([Q-representation]), so
comparing the objects themselves would make `Shape::Circle(1) == Shape::Circle(1)`
false. Options: (a) `==` works with no `impl Eq`: two values are equal if the
variant is the same and each value is equal, as for tuples
([Q-equality-tuples]). It needs every value to implement `Eq`. (b) An enum with
values needs a written `impl Eq`, which compares with patterns.

#### Answer

(a), built in [PR #254]. `==` and `!=` work with no `impl Eq` when every value can be compared: a number, `bool`, `string` or `unit`, a tuple of those, or a struct or enum that implements `Eq`. That includes an enum that holds itself. Two values are equal when they are the same variant and every value is equal, using a value's own `impl Eq` when it has one. Such an enum satisfies a `T: Eq` bound. A written `impl Eq` for the enum replaces the generated comparison.

A value that can't be compared, such as a struct with no `impl Eq`, stops the generated comparison. A list or an array does too ([Collection Variant Equality Proposal]). The error names the variant and the type: `Shape needs 'impl Eq for Shape' to support '==', because variant 'Owned' holds a Handle, which doesn't implement Eq.`

Whether an enum gets the generated comparison is decided where it is declared. In a file the order of declarations doesn't matter. In the REPL an `impl Eq` for a value's type has to be entered before the enum that holds it.

### **Q:** Should a variant that holds a list or an array be comparable?

<!-- [Q-equality-list]: #q-should-a-variant-that-holds-a-list-or-an-array-be-comparable -->

**Status:** Open, moved to the [Collection Variant Equality Proposal]

This was closed with the question open. It is now in the [Collection Variant Equality Proposal].

### **Q:** Can an enum with values in its variants have numbers?

<!-- [Q-payload-numbers]: #q-can-an-enum-with-values-in-its-variants-have-numbers -->

**Status:** Answered

Swift does not allow it: an [enum with a number type cannot have variants with
values][Swift raw value tests]. Rust allows [numbers on such an enum][Rust enum
reference] when the number type is written, but its reference describes a plain
`as` cast only for enums whose variants hold no values.

Options: (a) No. An enum has numbers or values, not both. (b) Yes, and `as` reads
the number. (c) Yes, but such an enum cannot be cast.

#### Answer

(a), built in [PR #254]. An enum has numbers or values, not both. `enum E { A = 1, B(i64) }` is `Enums with values can't have explicit numbers.`, and so is writing a number type after `enum`, as in `enum(u8) E { A, B(i64) }`. An enum with values can't be cast: `Can't cast Shape to i64, as 'Shape' has no numbers.`

### **Q:** How is a `match` on an enum of `never` covered?

<!-- [Q-never-match]: #q-how-is-a-match-on-an-enum-of-never-covered -->

**Status:** Open, moved to the [Never Variant Match Proposal]

This was closed with the question open. It is now in the [Never Variant Match Proposal].

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the proposed changes in this document
- **Enum**: A type whose values are each exactly one of a fixed set of named variants.
- **Variant**: One of the named alternatives of an enum. `Red` is a variant of `Colors`.
- **Plain variant**: A variant that carries no values.
- **Variant number**: The whole number an enum can give each variant, read with `as`.
- **Suffix**: The type written at the end of a number, like `u8` in `4u8`.
- **Interpolation**: Putting a value inside a string, as in `$"{name}"`.
- **Comptime value**: A value a file may use at its top level, because making it runs no code. See the [Top-Level Declarations Proposal].
- **Tuple-like variant**: A variant that carries values by position, like `Circle(f64)`.
- **Struct-like variant**: A variant that carries values by name, like `Rect { width: f64, height: f64 }`.
- **Type parameter**: A placeholder for a type that is filled in where the enum is used, like `T` in `Option[T]`.
- **Compared by name**: Two types are the same only if they are the same declaration. Structs, and enums as proposed, work this way.
- **Heap object**: A value that lives in memory managed by Kirby's garbage collector, such as a string, array, or struct instance.
- **Static method**: A function in an `impl` block that has no `self` and is called on the type, like `Point.origin()`.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals
[Part A]: #part-a-enums-with-plain-variants

<!-- Related proposals -->

[Option Equality Proposal]: ../option-equality/PROPOSAL.md
[Comparison Type Inference Proposal]: ../comparison-type-inference/PROPOSAL.md
[Combined Type Arguments Proposal]: ../combined-type-arguments/PROPOSAL.md
[Never Variant Match Proposal]: ../never-variant-match/PROPOSAL.md
[Collection Variant Equality Proposal]: ../collection-variant-equality/PROPOSAL.md
[Native Enum Arguments Proposal]: ../native-enum-arguments/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Tuple Structs Proposal]: ../tuple-structs/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Macros Proposal]: ../macros/PROPOSAL.md
[Modules Proposal]: ../modules/PROPOSAL.md
[Use Enum Variants Proposal]: ../use-enum-variants/PROPOSAL.md
[Debugger Proposal]: ../debugger/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Ordering Proposal]: ../ordering/PROPOSAL.md
[String Interpolation Proposal]: ../string-interpolation/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md
[Never Type Proposal]: ../never-type/PROPOSAL.md
[Q-generic-enums]: ../never-type/PROPOSAL.md#q-how-is-a-match-on-a-generic-enum-of-never-covered
[Q-literals]: ../never-type/PROPOSAL.md#q-is-a-literal-that-holds-a-never-value-never
[Map Proposal]: ../map/PROPOSAL.md
[For-Each Proposal]: ../for-each/PROPOSAL.md
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Trailing Commas Proposal]: ../trailing-commas/PROPOSAL.md
[Q-trailing-format]: ../formatter/PROPOSAL.md#q-should-lists-broken-over-lines-end-with-a-comma

<!-- Other proposals' questions -->

[Q-bare-variants]: ../pattern-matching/PROPOSAL.md#q-are-variant-names-written-in-full-in-patterns
[Q-keyword-match]: ../pattern-matching/PROPOSAL.md#q-is-match-a-reserved-word
[Q-constructor]: ../tuple-structs/PROPOSAL.md#q-how-is-a-tuple-struct-constructed
[Q-tuple-rest]: ../rest-position/PROPOSAL.md#q-tuple-rest-can--go-in-a-tuple-pattern
[Q-equality-tuples]: ../tuples/PROPOSAL.md#q-how-does-tuple-equality-compare-items
[Q-syntax]: ../macros/PROPOSAL.md#q-what-form-of-syntax-value-do-macros-receive-and-return
[Q-keyword-in]: ../for-each/PROPOSAL.md#q-is-in-a-reserved-word
[Q-unit-empty]: ../tuples/PROPOSAL.md#q-is-unit-the-empty-tuple

<!-- External -->

[Issue #39]: https://github.com/kirbylang/kirbylang/issues/39
[Rust enum reference]: https://doc.rust-lang.org/reference/items/enumerations.html
[Swift Optional lookup]: https://fuchsia.googlesource.com/third_party/swift/+/refs/tags/osx-passed/lib/AST/ASTContext.cpp
[Swift raw value tests]: https://fuchsia.googlesource.com/third_party/swift/+/1862c95a58d6461091e849224696b3e35cd13dcf/test/Parse/enum.swift

<!-- Questions -->

[Q-variant-access]: #q-how-is-a-variant-written-and-what-else-shares-its-name
[Q-representation]: #q-what-is-an-enum-value-at-run-time
[Q-equality]: #q-how-does-equality-work-on-enums
[Q-discriminants]: #q-can-a-program-see-or-set-the-number-of-a-variant
[Q-variant-fields]: #q-how-are-the-values-inside-a-variant-declared-built-and-read
[Q-option-home]: #q-where-do-option-and-result-live
[Q-option-nil]: #q-how-does-optiont-relate-to-nil
[Q-unit-methods]: #q-what-should-units-trait-methods-return
[Q-print]: #q-how-does-an-enum-value-print
[Q-keyword]: #q-is-enum-a-reserved-word
[Q-empty]: #q-can-an-enum-have-no-variants
[Q-equality-payload]: #q-how-does-equality-work-on-variants-with-values
[Q-equality-list]: #q-should-a-variant-that-holds-a-list-or-an-array-be-comparable
[Q-payload-numbers]: #q-can-an-enum-with-values-in-its-variants-have-numbers
[Q-never-match]: #q-how-is-a-match-on-an-enum-of-never-covered
[PR #169]: https://github.com/kirbylang/kirbylang/pull/169
[PR #254]: https://github.com/kirbylang/kirbylang/pull/254
[PR #265]: https://github.com/kirbylang/kirbylang/pull/265
[PR #275]: https://github.com/kirbylang/kirbylang/pull/275
[PR #276]: https://github.com/kirbylang/kirbylang/pull/276
[PR #277]: https://github.com/kirbylang/kirbylang/pull/277
[PR #279]: https://github.com/kirbylang/kirbylang/pull/279
[PR #280]: https://github.com/kirbylang/kirbylang/pull/280
[PR #281]: https://github.com/kirbylang/kirbylang/pull/281
[PR #290]: https://github.com/kirbylang/kirbylang/pull/290
[PR #282]: https://github.com/kirbylang/kirbylang/pull/282
