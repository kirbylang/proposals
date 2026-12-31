---
status: Draft # Draft | Closed
category: feature # epic | feature | tooling | experimental. See ROADMAP.md
created: 2026-12-05
from_commit: ee4518c2 # Commit kirbylang at time of proposal creation/update.
---

# Proposal: Default In Place

Two ways to get a default value without naming its type twice. `Default.default()` makes the default of whatever type the code around it expects, as in `let value: u8 = Default.default();`. `Point { .. }` builds a struct from its own `Default` impl, so a struct literal does not have to list every field. `Point { ..Default.default() }` is the same thing written out. Lists (`[T]`) get a `Default` impl so both work for them.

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

Everything below was run against the commit in `from_commit`.

**A default value needs its type written out, even when the type is already known.** Kirby has a `Default` trait (`trait Default { fun default(): Self; }` in `stdlib/stdlib.krb`), and every number type, `string`, `bool` and `unit` implement it. A program can only call it on a type name:

```kirby
fun main(): unit {
    let value: u8 = u8.default();
}
```

The annotation already says the type is `u8`. Calling `default` through the trait name, which is the way that reads as "whatever is expected here", is an error:

```kirby
fun main(): unit {
    let value: u8 = Default.default();
}
```

```text
[main.krb:2:29] Error at 'default': 'default' is a static method of 'Default'. Call it on a type instead.
```

The same happens for a struct field, an argument or a return value, where the type is also known from the code around the call.

**A struct literal has to list every field.** A field that is left out is a run time error, not a compile error:

```kirby
struct P {
    pub a: i64;
    pub b: string;
}

fun main(): unit {
    let p = P { a: 1 };
}
```

```text
Missing required field 'b'.
[main.krb:7:22] in main()
```

A struct that already says what its default is (`impl Default for P`) has no way to use it inside a literal. A struct with a private field is the sharper case. Code in another module than the struct's can not write the field at all (`Field 'value' is private to src/sb.krb.`), so the only way to make one is a `pub` function that the struct's own author wrote.

`..` is already a token (`TOKEN_DOT_DOT`, used for the rest of an array pattern in [Destructuring Proposal]), but a struct literal does not accept it:

```kirby
struct StringBuilder {
    value: [string];
}

impl Default for StringBuilder {
    fun default(): Self = Self { value: [] };
}

fun main(): unit {
    let builder = StringBuilder { .. };
}
```

```text
[main.krb:10:35] Error at '..': Expect field name.
```

**A list has no `Default`.** `impl Default for` exists for the primitives only. `let xs: [i64] = [];` is how an empty list is written, but a list can not be the result of `Default.default()`, and a struct with a list field can not use a default for that field.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `Default.default()` (the trait name, then a static method) makes a value of the type the surrounding code expects.
- A struct literal can end with `..`, and every field it does not name is taken from the struct's own `Default` impl. It can also end with `..Default.default()`, which means exactly the same.
- `[T]` implements `Default`, and the value is the empty list.

The following is intentionally left out of scope for this proposal:

- A `..` that takes each missing field from the field's own type's `Default`. This is the other reading of the request, and it is recorded as [Q-per-field].
- `..` followed by any value other than `Default.default()`, as in Rust's `..other`. It is a different feature ([Q-base-value]).
- `Default` for arrays `[T; N]`, tuples and enums ([Q-more-impls]).
- `..` for tuple structs, enums and generic structs. The [Tuple Structs Proposal] and [Generic Types Proposal] decide what a literal of those looks like first.
- A `derive`-style way to write `impl Default` without a body ([Macros Proposal]).

### Implementation Plan

#### Part 1: `Default.default()` takes its type from where it is used

The type checker already knows the trait call form `Trait.method(value)`. `Eq.equals(a, b)` finds the type of `a` and calls that type's `equals` (`typchkInferTraitCall` in `src/typecheck.c`). A trait name followed by a static method is the case that it rejects with `'default' is a static method of 'Default'`.

That case changes. A static method has no value to take the type from, so the type comes from the **expected type** of the call, the same one the checker already passes to array literals and calls (`env->_callExpected`, set in `typchkCheckInto`). Where the call has an expected type:

```kirby
fun origin(): Point = Default.default();      // return type
let value: u8 = Default.default();             // annotation
show(Default.default());                       // argument of a known function
let line = Line { start: Default.default() };  // field of a struct literal
```

then `Default.default()` means the same as writing the expected type before the dot: `Point.default()`, `u8.default()`. It compiles to the call that is compiled today for `u8.default()`, and nothing new reaches the VM:

```text
0000    1 OP_GET_GLOBAL       1 'u8.Default.default'
0002    | OP_CALL             0
```

Rules:

- The expected type must implement the trait. If it does not, the error names both: `'string' doesn't implement Default.`
- With no expected type, the call is an error that says what to add, in the style of the empty array literal's message: `Can't tell which type 'Default.default()' makes. Add a type, such as 'let x: u8 = Default.default();'.` See [Q-no-expected].
- The call's own arguments are checked against the method found, as `Point.make(1)` is today.
- The rule is for a static method whose return type is `Self`. A static method that returns something else has nothing to take `Self` from, and keeps today's error. See [Q-any-trait].
- `Default.default()` with a type parameter as the expected type (`fun zero[T: Default](): T = Default.default();`) works once a bound allows a static call through `T` ([Generic Types Proposal], "`T.default()`"). Until then it is the error that `T.default()` already is. See [Q-in-generic].

#### Part 2: `[T]` implements `Default`

A list's `default()` is an empty list. The standard library already holds the list methods in `impl[T] [T] { ... }`, and an impl for a trait there is accepted by the checker:

```kirby
impl[T] Default for [T] {
    fun default(): Self = [];
}
```

That is the whole of Part 2 if the checker finds that impl when Part 1 or Part 3 asks whether `[i64]` implements `Default`. Looking it up for a list is the only new work ([Q-list-lookup]). A program can't write this impl itself (`You can't write an impl for a list or array in user code.`), and that stays.

`[i64].default()` is not part of this. A `[` starts an array literal in an expression, so a type can not be written before the dot. A list's default is reached through Part 1 (`let xs: [i64] = Default.default();`) and Part 3.

#### Part 3: `..` fills the rest of a struct literal

A struct literal can end with `..`. The struct has to implement `Default`. Every field that the literal does not name is taken from `Struct.default()`:

```kirby
struct StringBuilder {
    value: [string];
}

impl StringBuilder {
    pub fun add(self, add: string): Self {
        self.value.push(add);

        self
    }
}

impl Default for StringBuilder {
    fun default(): Self = Self { value: [] };
}

impl Display for StringBuilder {
    fun to_string(self): string = @str_concat(self.value);
}

fun main(): unit {
    let builder = StringBuilder { .. };
}
```

Fields can come before it, and they win over the default:

```kirby
struct Config {
    pub name: string;
    pub retries: i64;
    pub verbose: bool;
}

impl Default for Config {
    fun default(): Self = Self { name: "app", retries: 3, verbose: false };
}

fun main(): unit {
    let c = Config { retries: 5, .. };
    @println(c.name);       // app
    @println(c.retries);    // 5
}
```

Rules:

- `..` is the last item in the braces. Only `Default.default()` may follow it. A comma may come after that, as in `Point { x: 1, .., }`, and nothing else: `Point { .., x: 1 }` is a parse error. The comma is not needed, and the [Linter Proposal] warns about it.
- `..Default.default()` is the explicit spelling of `..`, for a reader who wants the source of the fields written down. The two compile to the same code, and every rule below holds for both. The call has no arguments, and it is read by Part 1 with the struct as its expected type, so it needs no extra rule for finding `Point.default()`.
- Any other expression after `..` (`..other`, `..Point.default()`, `..Default.default(1)`) is a compile error: `After '..' only 'Default.default()' is allowed.` ([Q-base-value]).
- With a field list, a comma goes between the last field and `..`: `Point { x: 1, .. }`.
- It is an error when the struct does not implement `Default`: `Can't use '..' on 'Point', which doesn't implement Default.`
- A field that is named is checked as today. A field that is not named takes the type the struct declares, from the default value, which already has it.
- Fields are not read through `.`, so a private field is filled from the default without the program having the right to name it. The `StringBuilder { .. }` in `main` above works although `value` is private. A named private field is still the error it is today.
- Order: the named fields are evaluated first, in the order written, then `default()` is called once, then the remaining fields are taken from its result. A named field's slot in the default value is thrown away ([Q-eval-order]).
- A literal that names every field, and still ends with `..`, is an error: `'..' has no fields left to fill.` ([Q-all-named]).
- `..` is only for struct literals. A struct *pattern* does not accept `..` ([Destructuring Proposal]) and still does not.

##### How it is built

- **Parser.** In the struct literal loop (`src/parser.c`, the `do { ... } while (match(p, TOKEN_COMMA))` that reads `field: value` pairs, before `NODE_STRUCT_INIT` is made), a `TOKEN_DOT_DOT` where a field name is expected sets `fillFromDefault` on the node and ends the list. If an expression follows, it is parsed and kept on the node, and the checker decides whether it is allowed. One comma may come next, before the `}`. `StructInitNode` in `src/ast.h` gets that flag.
- **Type checker.** The struct is found as today. If the flag is set, the checker asks whether the struct implements `Default` (the same question Part 1 asks), and reports the errors above. If an expression follows `..`, it must be the call `Default.default()` with no arguments, and it is checked with the struct as its expected type (Part 1), so it can only be the struct's own `default()`. Anything else is the error above. The named fields are checked as today. The missing-field check stays a run time check ([Q-compile-missing]).
- **Compiler.** The named fields are pushed as pairs, as for `OP_STRUCT_INIT` today. With the flag, the default value is pushed after them, by the same call Part 1 compiles (`Point.Default.default`). `..` and `..Default.default()` give the same bytecode.
- **VM.** The loop at the end of `OP_STRUCT_INIT` that raises `Missing required field` takes the field from the default value instead, when the flag is set. A flag operand on `OP_STRUCT_INIT` or a second instruction next to it both do this. Reading the field directly, without `canAccess`, is what makes a private field work.

#### Part 4: Documentation and the editor

Both forms are documented in `book/` next to struct literals and traits. The VS Code grammar already scopes `..`, and needs no change. Completion, built by the [Completion Proposal], should also suggest `..` inside a struct literal when the struct implements `Default`.

## Impacts

### Existing Syntax Or Behavior

- No program that compiles today changes meaning. `Default.default()` and `Struct { .. }` are errors today, and the three errors listed in the Problem Statement are the ones that go away.
- `Default.default()` with no expected type is still an error, with a new message.
- `[T]` implementing `Default` makes a list satisfy a `Default` bound, and a list can fill one ([Generic Types Proposal] 4.7). Calling `T.default()` through the bound still waits for monomorphization, since there is no value to look the method up from.
- A struct literal that names every field has no `..` and is unchanged.
- `Missing required field` stays the answer for a literal without `..`.

### Related Proposals

- [Primitive Impls Proposal] — Closed. It gave the number types, `string`, `bool` and `unit` their `Default` impls, and lets the standard library write impls for lists. Part 2 adds `Default` for `[T]` the same way. That proposal is not changed.
- [Lists Proposal] — Closed. Its `[T]` is the type that gets a `Default`.
- [Array Length Value Proposal] — `Default` for an array needs `N` in a method with no `self` ([Q-static-n]).
- [Destructuring Proposal] — Closed. `..` ends an array pattern and means "any items that are left". Here it ends a struct literal and means "fill what is left". The two stand where a pattern or an expression is expected, so the parser can't confuse them. Patterns for structs and tuples still do not accept `..`.
- [Rest Binding Proposal] — `..rest` in a pattern takes the items that are left, where `..` in a struct literal fills them. Both put something after `..`, and a pattern is only read where a pattern is expected.
- [Top-Level Declarations Proposal] — Closed. Its table says a struct literal is a comptime value and "does not run a `Default` impl" (its A.7). That stays true for a literal without `..`. A literal that ends in `..` calls `default()`, which is code, so it is not a comptime value ([Q-comptime]). Nothing in that proposal changes.
- [Trait Types Proposal] — `Default` can't be used as a type, because `default()` uses `Self` outside the receiver ([Q-self-traits] there). `Default.default()` does not use `Default` as a type. The name stands for the trait in the same place `Eq.equals(a, b)` uses it, so the two don't conflict.
- [Generic Types Proposal] — it lists `T.default()` through a bound as work to be done. `Default.default()` with `T` expected is the same call written from the other side ([Q-in-generic]).
- [Set Proposal] — [Q-empty-set] there offers `Set.default()`. With this proposal a program can also write `let s: Set[i64] = Default.default();`, and `Set { .. }` would work if `Set` is a struct with a `Default` impl. Neither needs a change there.
- [Ranges Proposal] — `..` there is an operator between two values (`0..10`), and neither end can be left out. In a struct literal `..` stands alone where a field name goes, so the two can't be confused, and `{ x: 1.. }` stays a parse error.
- [Tuple Structs Proposal] and [Enums Proposal] — a literal like `Pair(1, 2)` and a variant have no field names, so `..` is not defined for them. This proposal leaves them alone.
- [Formatter Proposal] — `{ .. }` and `{ x: 1, .. }` need a layout rule: `..` is the last item, and the formatter does not write a comma after it.
- [Trailing Commas Proposal] — a comma may follow the last item wherever commas separate items, and `..` in a struct literal is no exception ([Q-rest-comma] there).
- [Lua Transpiler Proposal] — its first example is the `StringBuilder` of this proposal, with `StringBuilder.default()`. The writer sees `Default.default()` as an ordinary call to a known function once the checker has resolved it, and `..` as a call followed by field reads. Nothing changes there.
- [Mut Proposal] — `Default.default()` and `Point { .. }` make new values, which can start a `mut` name with no marker. The examples here that call `push` on a `let` list need `mut`.
- [Refactorings Proposal] — Closed. The language server offers to fill in the missing fields of a struct literal. A literal that ends in `..` has none, so the action should not be offered for one. That is part of Part 3 here.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases. A test is an `.argv` file: the arguments for `krb`, one per line. The program it runs is the file of the same name without `.argv`, written `$file` in the arguments. Language tests go in `tests/run/` and run with `run` and `$file`. See `tests/README.md` in kirbylang.

##### NEW: tests/run/types/default_in_place_annotation.krb

```kirby
fun main(): unit {
    let value: u8 = Default.default();
    let name: string = Default.default();
    let flag: bool = Default.default();

    @println(value);
    @println(name == "");
    @println(flag);
}
```

###### Expected Outcome

Prints `0`, `true` and `false`. Part 1.

##### NEW: tests/run/types/default_in_place_struct_argument_return_field.krb

```kirby
struct Point {
    pub x: i64;
    pub y: i64;
}

impl Default for Point {
    fun default(): Self = Self { x: 7, y: 8 };
}

struct Line {
    pub start: Point;
}

fun origin(): Point = Default.default();

fun show(p: Point): unit {
    @println(p.x);
}

fun main(): unit {
    show(Default.default());
    @println(origin().y);
    let line = Line { start: Default.default() };
    @println(line.start.x);
}
```

###### Expected Outcome

Prints `7`, `8` and `7`. The type comes from a parameter, a return type and a field.

##### NEW: tests/run/types/default_in_place_no_expected_type_errors.krb

```kirby
fun main(): unit {
    let value = Default.default();
}
```

###### Expected Outcome

Does not compile. The error says it can't tell which type the call makes and shows a fix. Exit code 65. See [Q-no-expected].

##### NEW: tests/run/types/default_in_place_type_without_impl_errors.krb

```kirby
struct Point {
    pub x: i64;
}

fun main(): unit {
    let p: Point = Default.default();
}
```

###### Expected Outcome

Does not compile. The error says `Point` doesn't implement `Default`. Exit code 65.

##### NEW: tests/run/types/default_in_place_list.krb

```kirby
fun main(): unit {
    let xs: [i64] = Default.default();
    xs.push(1);

    @println(xs);
}
```

###### Expected Outcome

Prints `[1]`. Parts 1 and 2: each call makes a new list, so the push does not show up anywhere else.

##### NEW: tests/run/types/default_in_place_other_trait_static_errors.krb

```kirby
trait Named {
    fun label(): string;
}

fun main(): unit {
    let s: string = Named.label();
}
```

###### Expected Outcome

Does not compile. `label` returns `string`, not `Self`, so the type can't come from the expected type, and the error is the one that exists today (`'label' is a static method of 'Named'. Call it on a type instead.`). Exit code 65. See [Q-any-trait].

##### NEW: tests/run/structs/struct_literal_rest_default.krb

```kirby
struct StringBuilder {
    value: [string];
}

impl StringBuilder {
    pub fun add(self, add: string): Self {
        self.value.push(add);

        self
    }
}

impl Default for StringBuilder {
    fun default(): Self = Self { value: [] };
}

impl Display for StringBuilder {
    fun to_string(self): string = @str_concat(self.value);
}

fun main(): unit {
    let builder = StringBuilder { .. };

    @println(builder.add("Hello").add(" ").add("World"));
}
```

###### Expected Outcome

Prints `Hello World`. The private field `value` is filled in from a function outside the struct. Parts 2 and 3.

##### NEW: tests/run/structs/struct_literal_rest_named_fields_win.krb

```kirby
struct Config {
    pub name: string;
    pub retries: i64;
    pub verbose: bool;
}

impl Default for Config {
    fun default(): Self = Self { name: "app", retries: 3, verbose: false };
}

fun main(): unit {
    let c = Config { retries: 5, .. };

    @println(c.name);
    @println(c.retries);
    @println(c.verbose);
}
```

###### Expected Outcome

Prints `app`, `5` and `false`.

##### NEW: tests/run/structs/struct_literal_rest_order.krb

```kirby
struct P {
    pub a: i64;
    pub b: i64;
}

impl Default for P {
    fun default(): Self {
        @println("default");

        Self { a: 0, b: 0 }
    }
}

fun one(): i64 {
    @println("one");

    1
}

fun main(): unit {
    let p = P { a: one(), .. };

    @println(p.a);
}
```

###### Expected Outcome

Prints `one`, `default` and `1`: the named fields are evaluated first, then `default()` once. See [Q-eval-order].

##### NEW: tests/run/structs/struct_literal_rest_without_default_errors.krb

```kirby
struct P {
    pub a: i64;
}

fun main(): unit {
    let p = P { .. };
}
```

###### Expected Outcome

Does not compile. The error says `..` can't be used on `P`, which doesn't implement `Default`. Exit code 65.

##### NEW: tests/run/structs/struct_literal_rest_explicit_default.krb

```kirby
struct Config {
    pub name: string;
    pub retries: i64;
}

impl Default for Config {
    fun default(): Self = Self { name: "app", retries: 3 };
}

fun main(): unit {
    let a = Config { ..Default.default() };
    let b = Config { retries: 5, ..Default.default() };

    @println(a.name);
    @println(a.retries);
    @println(b.name);
    @println(b.retries);
}
```

###### Expected Outcome

Prints `app`, `3`, `app` and `5`. The same output as with a bare `..`, and the same bytecode.

##### NEW: tests/run/structs/struct_literal_rest_other_value_errors.krb

```kirby
struct P {
    pub a: i64;
}

impl Default for P {
    fun default(): Self = Self { a: 0 };
}

fun main(): unit {
    let p = P { ..P.default() };
}
```

###### Expected Outcome

Does not compile. The error is `After '..' only 'Default.default()' is allowed.` Exit code 65. A second test with `..Default.default(1)` gives the same error ([Q-base-value]).

##### NEW: tests/run/structs/struct_literal_rest_trailing_comma.krb

```kirby
struct Config {
    pub retries: i64;
    pub verbose: bool;
}

impl Default for Config {
    fun default(): Self = Self { retries: 3, verbose: false };
}

fun main(): unit {
    let a = Config { retries: 5, .., };
    let b = Config { ..Default.default(), };
    @println(a.retries);
    @println(b.retries);
}
```

###### Expected Outcome

Prints `5` and `3`. Exit code 0.

##### NEW: tests/run/structs/struct_literal_rest_parse_errors.krb

A parse error stops the file, so each case is its own test: `P { .., a: 1 }` (a field after `..`), `P { .., , }` (two commas after `..`), `P { a: 1 .. }` (no comma before `..`) and `P { a: 1, ..Default.default(), b: 2 }` (a field after the call). `P { a: 1, ..p }` and `P { ..P.default() }` parse, and are the type error `After '..' only 'Default.default()' is allowed.` ([Q-base-value]).

###### Expected Outcome

Each does not compile and reports a parse error at the token that should not be there. Exit code 65.

##### NEW: tests/run/structs/struct_literal_rest_all_fields_named_errors.krb

```kirby
struct P {
    pub a: i64;
}

impl Default for P {
    fun default(): Self = Self { a: 0 };
}

fun main(): unit {
    let p = P { a: 1, .. };
}
```

###### Expected Outcome

Does not compile. The error says `..` has no fields left to fill. Exit code 65. See [Q-all-named].

##### NEW: tests/run/structs/struct_literal_rest_alias.krb

```kirby
struct P {
    pub a: i64;
}

impl Default for P {
    fun default(): Self = Self { a: 9 };
}

type Q = P;

fun main(): unit {
    let q = Q { .. };

    @println(q.a);
}
```

###### Expected Outcome

Prints `9`. A type alias of a struct works as it does for other literals (see `tests/run/types/alias_struct_calls_and_literals.krb`).

## Outcome

<!-- Appears only once the proposal is no longer Draft. -->

## Questions

### **Q-per-field:** Should `..` take each missing field from that field's own type's `Default`?

<!-- [Q-per-field]: #q-per-field-should--take-each-missing-field-from-that-fields-own-types-default -->

**Status:** Open

The request had two readings. (a) The struct implements `Default`, and `..` fills what is left from it (proposed). (b) Each field type implements `Default`, and `..` fills each missing field from its own type, so `P { a: 1, .. }` has `b` as `string.default()`.

(a) is the design, because the struct's author says what the default is, and a struct can have defaults that are not the field types' defaults (`retries: 3`). (b) needs no impl on the struct, and only works if every missing field's type has a `Default`, so one field with no impl makes `..` an error that names it. With Part 2, a list field works under both.

They can both exist, with (a) used when the struct has an impl and (b) when it has none. That makes `..` mean one of two things depending on a distant `impl`, which is the reason to pick one. (a) alone is the recommendation.

### **Q-no-expected:** What is `Default.default()` with no expected type?

<!-- [Q-no-expected]: #q-no-expected-what-is-defaultdefault-with-no-expected-type -->

**Status:** Open

`let x = Default.default();` has nothing to take the type from. Options: (a) An error that asks for a type (proposed, and the way an empty array literal is handled: `Can't tell the item type of an empty literal.`). (b) Take the type from the first use, as `Set.new()` is described to do in the [Set Proposal]. (b) is a form of inference Kirby does not have for variables today.

(a) is the recommendation.

### **Q-any-trait:** Is the trait name form for `Default` only, or for any trait?

<!-- [Q-any-trait]: #q-any-trait-is-the-trait-name-form-for-default-only-or-for-any-trait -->

**Status:** Open

A program can write `trait Zero { fun zero(): Self; }`. Options: (a) Any static trait method that returns `Self` takes its type from the expected type, so `let z: i64 = Zero.zero();` works (proposed). (b) Only `Default`. It is a special rule in the checker for one name.

(a) has one rule to learn and no special case. The cost is the same as for `Default`: the call is an error when nothing is expected. (a) is the recommendation.

### **Q-in-generic:** Does `Default.default()` work when the expected type is a type parameter?

<!-- [Q-in-generic]: #q-in-generic-does-defaultdefault-work-when-the-expected-type-is-a-type-parameter -->

**Status:** Open

`fun zero[T: Default](): T = Default.default();` gives the call an expected type `T`. `T.default()` is the error `Can't call a static method on type parameter 'T'.` today, and the [Generic Types Proposal] lists it as work. Options: (a) Both start to work together when generic types allows the call through a bound. (b) `Default.default()` works first, because a type parameter is a known expected type and the bound says `Default` exists, with the call looked up per copy after monomorphization.

(a) keeps the two spellings in step. (a) is the recommendation, and this proposal does not wait for it.

### **Q-list-lookup:** How does the checker find `Default` for a list?

<!-- [Q-list-lookup]: #q-list-lookup-how-does-the-checker-find-default-for-a-list -->

**Status:** Open

The standard library can hold `impl[T] Default for [T]`, and it loads. Whether the call and `..` find it for an expected type `[i64]` has not been tried, because there is no way to write the call today. Options: (a) Look up impls on list types the way methods on lists are found now (proposed). (b) Make the checker say that every list implements `Default`, and compile the call as an empty list (`OP_LIST 0`), with no impl in the standard library.

(b) is a few lines, and means a second place that knows what `Default` for a list is. (a) is the recommendation. If it turns out to be much more work than it looks, (b) is the fallback.

### **Q-more-impls:** Which other types should implement `Default`?

<!-- [Q-more-impls]: #q-more-impls-which-other-types-should-implement-default -->

**Status:** Open

Out of scope for now: an array `[T; N]` (`N` copies of `T`'s default, so `T` would need `Default`), a tuple whose items all have `Default`, and an enum (Rust needs a marked variant). A list is the one this proposal needs, because it is the common empty field.

Update (2026-12-12): a tuple of up to 8 items can have impls in the standard library ([PR #268]). A `Default` for one is still blocked. Its body would call `A.default()` and `B.default()`, and adding such an impl to the standard library gives `Can't call a static method on type parameter 'A'.` (checked). That is the limit [Q-in-generic] describes, and it waits on the [Generic Types Proposal]. An array `Default` has the same limit, and also needs `N` in a method with no `self`, which is [Q-static-n] in the [Array Length Value Proposal].

### **Q-base-value:** Should `..` take any value, as in `P { a: 1, ..other }`?

<!-- [Q-base-value]: #q-base-value-should--take-any-value-as-in-p--a-1-other- -->

**Status:** Open

Rust has `..other` to copy the rest from any value. This proposal allows one value, `Default.default()`, which is the same as a bare `..`. Allowing any value of the struct's type is a larger feature: the value could be a struct with private fields, which `..` here fills without naming, and an expression with effects would run in the middle of a literal. Because the parser keeps the expression, widening the rule later is a change to the checker only.

Left out. A separate proposal can add it.

### **Q-eval-order:** When is `default()` called, and is it wasteful to build fields that are thrown away?

<!-- [Q-eval-order]: #q-eval-order-when-is-default-called-and-is-it-wasteful-to-build-fields-that-are-thrown-away -->

**Status:** Open

`P { a: one(), .. }` calls `P.default()`, which builds a value for `a` too, and then the value is dropped. If building it has an effect (a print, a counter), it happens anyway. Options: (a) Named fields first in written order, then `default()` (proposed, the order Rust uses). (b) `default()` first, then the named fields. (c) Same as (a), but a default that is a plain literal is not built.

(a) is the recommendation. (c) needs the compiler to know what `default()` does, which it does not.

### **Q-all-named:** Is `..` an error when every field is named?

<!-- [Q-all-named]: #q-all-named-is--an-error-when-every-field-is-named -->

**Status:** Open

`P { a: 1, .. }` for a struct with only `a`. Options: (a) An error, since the `..` does nothing and probably hides a field that was removed later (proposed). (b) Allowed, so that a program that adds a field to a struct later keeps working, as `..` is meant to be a stable way to say "and the rest".

(b) is useful for generated code and matches Rust. (a) is the recommendation, because a `..` that never fills anything is almost always left over by mistake. It is one line to change.

### **Q-compile-missing:** Should a literal without `..` that misses a field be a compile error?

<!-- [Q-compile-missing]: #q-compile-missing-should-a-literal-without--that-misses-a-field-be-a-compile-error -->

**Status:** Open

Today a missing field is the run time error `Missing required field 'b'.`, and the type checker leaves it alone (`Missing required fields are a separate runtime-level check` in `typchkInferStructInit`). With `..` in the language the compile time check has a good error message to give: `Missing field 'b'. Add it, or end the literal with '..'.` It is a change to existing programs that run today only when the literal is never executed.

Not part of this proposal. A separate change, and the message above is the one to use.

### **Q-comptime:** Is a literal with `..` a comptime value?

<!-- [Q-comptime]: #q-comptime-is-a-literal-with--a-comptime-value -->

**Status:** Open

The [Top-Level Declarations Proposal] says a top level `let` may only hold a comptime value, and a struct literal is one because it runs no code. A literal with `..` runs `default()`. The answer there is that it is not one, so `let b = StringBuilder { .. };` at the top level is a run-time-initialized value like a call. This proposal does not change that table, and the question is whether it should.

### **Q-recursion:** What is `Self { .. }` inside the struct's own `default()`?

<!-- [Q-recursion]: #q-recursion-what-is-self----inside-the-structs-own-default -->

**Status:** Open

`fun default(): Self = Self { .. };` calls `default()`, which calls itself until the stack is full. Options: (a) Nothing special. It is a stack overflow like any recursive function. (b) A compile error when `..` is used inside the `default` of an `impl Default` for the same struct.

(b) is a small check with a message that says what happened. (b) is the recommendation, and (a) is acceptable if the check is more work than it looks.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Default**: The built-in trait `trait Default { fun default(): Self; }`. `default()` has no receiver and returns a value of the implementing type.
- **Static method**: A method with no `self` receiver, called on a type or trait name, such as `u8.default()`.
- **Expected type**: The type the code around an expression asks for, such as the annotation of a `let`, the type of a parameter, a field, or a return type.
- **Trait call**: A call of the form `Trait.method(...)`, where the trait name stands in for the type that the checker finds.
- **Comptime value**: A value the compiler can build without running any code (see the [Top-Level Declarations Proposal]).

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Lists Proposal]: ../lists/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Rest Binding Proposal]: ../rest-binding/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Q-self-traits]: ../trait-types/PROPOSAL.md#q-what-is-done-about-traits-that-use-self
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Set Proposal]: ../set/PROPOSAL.md
[Q-empty-set]: ../set/PROPOSAL.md#q-how-is-an-empty-set-written
[Ranges Proposal]: ../ranges/PROPOSAL.md
[Tuple Structs Proposal]: ../tuple-structs/PROPOSAL.md
[Enums Proposal]: ../enums/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Trailing Commas Proposal]: ../trailing-commas/PROPOSAL.md
[Q-rest-comma]: ../trailing-commas/PROPOSAL.md#q-rest-comma-should-a-comma-after--be-allowed-anywhere
[Lua Transpiler Proposal]: ../lua-transpiler/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Completion Proposal]: ../completion/PROPOSAL.md
[Refactorings Proposal]: ../refactorings/PROPOSAL.md
[Macros Proposal]: ../macros/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Array Length Value Proposal]: ../array-length-value/PROPOSAL.md
[Q-static-n]: ../array-length-value/PROPOSAL.md#q-static-n-does-n-work-in-a-method-with-no-self
[PR #268]: https://github.com/kirbylang/kirbylang/pull/268

<!-- Questions -->

[Q-per-field]: #q-per-field-should--take-each-missing-field-from-that-fields-own-types-default
[Q-no-expected]: #q-no-expected-what-is-defaultdefault-with-no-expected-type
[Q-any-trait]: #q-any-trait-is-the-trait-name-form-for-default-only-or-for-any-trait
[Q-in-generic]: #q-in-generic-does-defaultdefault-work-when-the-expected-type-is-a-type-parameter
[Q-list-lookup]: #q-list-lookup-how-does-the-checker-find-default-for-a-list
[Q-more-impls]: #q-more-impls-which-other-types-should-implement-default
[Q-base-value]: #q-base-value-should--take-any-value-as-in-p--a-1-other-
[Q-eval-order]: #q-eval-order-when-is-default-called-and-is-it-wasteful-to-build-fields-that-are-thrown-away
[Q-all-named]: #q-all-named-is--an-error-when-every-field-is-named
[Q-compile-missing]: #q-compile-missing-should-a-literal-without--that-misses-a-field-be-a-compile-error
[Q-comptime]: #q-comptime-is-a-literal-with--a-comptime-value
[Q-recursion]: #q-recursion-what-is-self----inside-the-structs-own-default
