---
status: Draft
category: feature
created: 2026-09-20
from_commit: c55e404
---

# Proposal: Tuple Structs

This proposal adds tuple structs to Kirby: structs whose fields have no names and are read by position. `struct Value(f64);` declares one, `Value(123)` builds one, and `val.0` reads its field. Fields are private and cannot be assigned to unless marked otherwise, the same as the fields of a regular struct. This is a skeleton built from [Issue #23], which is a rough sketch, so the details are expected to change.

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

Wrapping one value, or a small group of values, in its own type needs a full struct with named fields today:

```kirby
struct Value {
  pub value: f64;
}

let val = Value { value: 123 };

@println(val.value);
```

When the name of the field says nothing more than the name of the struct, it is noise. It also does not help to use a `type` alias. An alias is only another name for the same type. Verified against `from_commit`, this compiles and runs:

```kirby
type Meters = f64;
type Feet = f64;

let m: Meters = 1;
let f: Feet = m;
```

So an alias cannot stop a length in meters being used as a length in feet. A tuple struct is a new type with its own identity and almost no ceremony.

[Issue #23] lists these requirements:

- Tuple struct fields are private and immutable by default
- `pub` makes the field public
- `var` makes the field mutable
- Fields are referenced by numeric position, `self.0`, `self.1`

and gives these examples (shown here with `print` written as `@println`, and the output Kirby really prints for a number):

```kirby
struct Value(f64);

impl Value {
  pub fun value(self) = self.0;
}

let val = Value(123);

@println(val.value()); // 123
```

```kirby
struct Value(pub f64);

let val = Value(123);

@println(val.0); // 123

val.0 = 456; // Error. Fields on tuple structs are immutable by default
```

```kirby
struct Value(pub var f64);

let val = Value(123);

val.0 = 456;

@println(val.0); // 456
```

```kirby
struct Value(var f64);

impl Value {
  pub fun new(value: f64): Self = Self(value);

  pub fun get(self): f64 = self.0;

  pub fun set(self, value: f64): unit {
    self.0 = value;
  }
}

let val = Value.new(123);

val.set(456);

@println(val.get()); // 456
```

None of this works today. Verified against a clean build of `from_commit`, `struct Value(f64);` reports `Expect '{' before struct body.` and then `Expect '}' after struct body.`

One detail in the sketch needs fixing to run at all. The first example's `pub fun value(self) = self.0;` has no return type, and Kirby methods need one today (verified with a method named `get`, which reports `'get' needs a return type.`). This proposal uses `pub fun value(self): f64 = self.0;`.

Several rules for regular structs at `from_commit` affect this design. Each was verified:

- **Calling a struct.** `Struct(123)` fails at run time with `Can only call functions and structs.` (exit code 70), and the type checker does not stop it. Even `Self(1)` inside an `impl` block compiles and only fails when it runs. The 0.4.0 entry in `docs/CHANGELOG.md` says "Deprecate the call syntax e.g. `Point()`". See [Q-constructor].
- **Field mutability.** A field cannot be assigned unless it is declared with `var`. The `let` keyword is optional, so `let x: f64;` and `x: f64;` mean the same thing. Assigning to an immutable field is a run time error: `Field 'x' is immutable` (exit code 70). This only stops the field being reassigned. The value it holds can still change, such as a list being pushed to. See [Q-enforcement].
- **Field privacy.** A private field can be used by the methods in the struct's own `impl` block, on any instance of that struct. Visibility is per struct, not per instance. Reading one from outside is a run time error, not a compile error: `Field 'balance' is private to 'Account'.` See [Q-enforcement].
- **Printing.** `@println(S { x: 1 });` prints `S instance`.

## Proposed Changes

### Declaration

A tuple struct is declared with a type for each field in parentheses. Each field can have `pub` and then `let` or `var` in front of its type, which is the same order a regular struct uses. `let` is optional and means the same as leaving it out:

```kirby
struct Meters(f64);             // private, cannot be assigned
struct Feet(let f64);           // the same as Meters
struct Point(pub f64, pub f64); // public, cannot be assigned
struct Counter(pub var f64);    // public, can be assigned
```

| Declared as   | Read outside `impl` | Assign                  |
| ------------- | ------------------- | ----------------------- |
| `f64`         | no                  | no                      |
| `let f64`     | no                  | no                      |
| `pub f64`     | yes                 | no                      |
| `pub let f64` | yes                 | no                      |
| `var f64`     | no                  | yes, inside `impl` only |
| `pub var f64` | yes                 | yes                     |

Like a regular struct, a tuple struct has its own type, and two tuple structs with the same fields are still different types. The declaration must be at the top level, the same as `struct`.

### Taking one apart

A tuple struct pattern is the struct's name and a pattern for each field in parentheses. It is used where the [Destructuring Proposal] allows a pattern, which is a `let` or `var`, inside a function or at the top level of a file.

```kirby
struct Point(pub f64, pub f64);

let Point(x, y) = Point(1, 2);
let Point(first, _) = Point(3, 4);
```

- Every field has to be listed, as in a struct pattern. A field that is not needed is `_`. `..` is not allowed, as in tuple and struct patterns. [Q-tuple-rest] asks whether tuple patterns should allow it.
- The name has to be the tuple struct of the value, and each name gets the type of its field. A pattern with the wrong number of fields is a type error.
- Reading a private field follows the same rules as `val.0`. `_` still reads the field, so it is checked the same way.
- `let` makes every name immutable and `var` makes every name assignable, as for any pattern.

### Building and reading

- `Value(123)` builds a value. Inside an `impl` block, `Self(value)` does the same. The number and types of the arguments are checked. How this is written is [Q-constructor].
- `val.0`, `val.1`, and so on read a field by position, using the syntax from the [Tuples Proposal].
- `impl Value { ... }` and `impl Trait for Value { ... }` work as they do for regular structs.
- How a tuple struct is stored is [Q-representation]. Whether `==` compares its fields is [Q-equality]. How it prints is [Q-print].

```kirby
struct Meters(pub f64);
struct Feet(pub f64);

let m: Meters = Meters(1);
let f: Feet = m; // Compile error: a Meters is not a Feet
```

### Goals and Non Goals

What this proposal covers:

- Declaring a tuple struct with positional fields
- `pub`, `let` and `var` on each field, the same as a regular struct
- Building a value and reading a field by position
- `impl` blocks and trait impls on tuple structs
- Taking a tuple struct apart with a pattern, such as `let Value(v) = x;`. The [Destructuring Proposal] built the pattern syntax and nodes for structs, tuples, lists and arrays, and left this one for here because it needs tuple structs

The following is intentionally left out of scope for this proposal:

- Tuple struct patterns in `match`. See the [Pattern Matching Proposal].
- Unit structs with no fields at all, such as `struct Marker;`. They are wanted later, following Rust ([Q-struct-value])
- Generic tuple structs, such as `struct Wrapper[T](T);`. See the [Generic Types Proposal].
- Structs with both named and positional fields

### Implementation Plan

This plan is preliminary. It names the parts of the code that are expected to change so the size of the work is visible.

#### Part 1: Parser

- `structDeclaration` in `src/parser.c` currently expects `{` after the struct name. It should also accept `(`, then a list of fields, each `[pub] [let | var] Type`, then `)` and `;`.

#### Part 2: Reading a field by position

- Reading `.0` is shared with tuples, which are built ([Tuples Proposal]). The parser accepts a number after a `.`, and the scanner reads `self.0.1` as two positions ([Q-nested-access-tuples]).
- The type checker only allows a position on a tuple type, and rejects every assignment to a position. Both rules need to allow tuple structs.
- `OP_GET_TUPLE_ITEM` only reads tuples, so reading a tuple struct's field needs either a wider instruction or another one.

#### Part 3: Type checker

- A tuple struct is a struct type whose fields are named `0`, `1`, and so on. These are not valid names in Kirby code, so they cannot clash with anything the user writes.
- A struct type today records each field's name and type, and nothing else. Regular struct fields are checked for privacy and mutability when the program runs, using the flags `OP_FIELD` carries. Tuple struct fields can be checked the same way, or the struct type can record the flags so the checker rejects `val.0 = 456` earlier (see [Q-enforcement]).
- The struct name becomes callable. The call is checked like a function call: one argument per field, each of the field's type, returning the struct's type. `Self(...)` in an `impl` block is the same.

#### Part 4: Compiler and virtual machine

- Reuse the struct opcodes. `OP_STRUCT` and `OP_FIELD` declare the struct and its fields, and `OP_FIELD` already carries a flag for public or private and a flag for mutable.
- Building a value from a call needs the virtual machine to accept a struct in call position. Today it reports `Can only call functions and structs.` for a call with arguments.

#### Part 5: Patterns

- The parser reads a name followed by `(` after `let` or `var` as a tuple struct pattern. `pattern` in `src/parser.c` does the same inside another pattern. A `(` after a name is also how a call starts, but a pattern is only read straight after `let` or `var`, or inside a pattern.
- The pattern holds the name and one pattern per field. It can be a new node kind, or the struct pattern node with fields named `0`, `1`, and so on. A new kind needs a case in `astPatternForEachName`, the type checker, the compiler and the printed syntax tree, as the other pattern kinds have.
- The type checker looks up the tuple struct, checks the field count, and gives each name its field's type. After an error it declares the names without a type, as the other patterns do.
- The compiler reads each field with the same instruction that `val.0` uses, from the hidden local that holds the value.

#### Part 6: Docs and tooling

- `docs/TYPES.md` gets a Tuple Structs section under Structs. `docs/CHANGELOG.md` gets an entry.
- Check the VS Code extension for anything that needs updating.

## Impacts

### Existing Syntax Or Behavior

- `struct Name(` is a compile error today, so no valid program changes meaning.
- Calling a regular struct name with `()` behaves as it does today. Tuple structs would be the first structs where `Name(...)` is valid, which needs care while the call syntax on structs is being deprecated ([Q-constructor]).
- Regular structs, and every rule in the Problem Statement, are unchanged.
- Fields work the same way as on regular structs: private and immutable by default, with `pub`, `var` and an optional `let`.

### Related Proposals

- [Tuples Proposal] — built. This proposal uses its syntax for reading by position, and its answer to [Q-nested-access-tuples]. Tuple items cannot be assigned to ([Q-mutability-tuples]), which matches a field here that is not marked `var`.
- [Destructuring Proposal] — built. This proposal adds the tuple struct pattern `let Value(v) = x;` to the patterns it built, and reuses its hidden local, its `_`, and its rules for what a pattern can and can't have.
- [Pattern Matching Proposal] — tuple struct patterns in `match` arms depend on this proposal.
- [Enums Proposal] — a variant like `Bool(bool)` is a close relative of a tuple struct. Both need positional fields, and the two should share how they are stored and how they are written. A variant is written with the enum's name and `::`, as in `Shape::Circle(1)`.
- [Generic Types Proposal] — generic tuple structs would need the same substitution work as generic structs (Part 3.5 there). Out of scope here.
- [Top-Level Declarations Proposal] — a tuple struct declaration is a declaration, and it must be at the top level anyway. A value built as `Meters(1)` only builds data, so it would count as a comptime value when its arguments do, the same as a struct literal, once [Q-constructor] settles how it is written. The samples here that use top-level statements are converted the next time this proposal is edited ([Q-samples]).
- [Mut Proposal] — [Q-immutability] says a list in an immutable field can be pushed to. Under the [Mut Proposal] that holds only when the struct is `mut` ([Mut Proposal Q-field-depth]). `var` on a field stays, and an assignment needs both.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

##### NEW: tests/tuple_structs/tuple_struct_method.krb

```kirby
struct Value(f64);

impl Value {
  pub fun value(self): f64 = self.0;
}

let val = Value(123);

@println(val.value());
```

###### Expected Outcome

Prints `123`. Exit code 0.

##### NEW: tests/tuple_structs/tuple_struct_multiple_fields.krb

```kirby
struct Pair(pub f64, pub string);

let p = Pair(1, "a");

@println(p.0);
@println(p.1);
```

###### Expected Outcome

Prints `1` then `a`.

##### NEW: tests/tuple_structs/tuple_struct_private_field_outside.krb

```kirby
struct Value(f64);

let val = Value(123);

@println(val.0);
```

###### Expected Outcome

An error saying the field is private. Whether it is a compile error (exit code 65) or a run time error (exit code 70) is [Q-enforcement].

##### NEW: tests/tuple_structs/tuple_struct_immutable_assign.krb

```kirby
struct Value(pub f64);

let val = Value(123);

val.0 = 456;
```

###### Expected Outcome

An error saying the field cannot be assigned to. Whether it is a compile error or a run time error is [Q-enforcement].

##### NEW: tests/tuple_structs/tuple_struct_var_assign.krb

```kirby
struct Value(pub var f64);

let val = Value(123);

val.0 = 456;

@println(val.0);
```

###### Expected Outcome

Prints `456`.

##### NEW: tests/tuple_structs/tuple_struct_new_get_set.krb

```kirby
struct Value(var f64);

impl Value {
  pub fun new(value: f64): Self = Self(value);

  pub fun get(self): f64 = self.0;

  pub fun set(self, value: f64): unit {
    self.0 = value;
  }
}

let val = Value.new(123);

val.set(456);

@println(val.get());
```

###### Expected Outcome

Prints `456`. Covers `Self(...)`, and assigning a `var` field from inside `impl`.

##### NEW: tests/tuple_structs/tuple_struct_wrong_argument_count.krb

```kirby
struct Value(f64);

let val = Value(1, 2);
```

###### Expected Outcome

Compile error about the number of arguments. Exit code 65.

##### NEW: tests/tuple_structs/tuple_struct_wrong_argument_type.krb

```kirby
struct Value(f64);

let val = Value("a");
```

###### Expected Outcome

Compile error that `f64` was expected and `string` was given. Exit code 65.

##### NEW: tests/tuple_structs/tuple_struct_position_out_of_range.krb

```kirby
struct Value(pub f64);

let val = Value(1);

@println(val.1);
```

###### Expected Outcome

Compile error that the struct has no field at position `1`. Exit code 65.

##### NEW: tests/tuple_structs/tuple_struct_distinct_types.krb

```kirby
struct Meters(pub f64);
struct Feet(pub f64);

let m: Meters = Meters(1);
let f: Feet = m;
```

###### Expected Outcome

Compile error that a `Feet` was expected and a `Meters` was given. Exit code 65.

##### NEW: tests/tuple_structs/tuple_struct_destructure.krb

```kirby
struct Point(pub f64, pub f64);

let Point(x, y) = Point(1, 2);
let Point(first, _) = Point(3, 4);

@println(x + y);
@println(first);
```

###### Expected Outcome

Prints `3`, then `3`.

##### NEW: tests/tuple_structs/tuple_struct_destructure_wrong_field_count.krb

```kirby
struct Point(pub f64, pub f64);

let Point(x) = Point(1, 2);
```

###### Expected Outcome

Compile error that the pattern for `Point` has one field and `Point` has two. Exit code 65.

##### NEW: tests/tuple_structs/tuple_struct_destructure_private_field.krb

```kirby
struct Meters(f64);

let Meters(value) = Meters(1);
```

###### Expected Outcome

An error saying the field is private. It is reported the same way as reading `Meters(1).0` from outside the `impl`, which is [Q-enforcement].

## Questions

### **Q:** How is a tuple struct constructed?

<!-- [Q-constructor]: #q-how-is-a-tuple-struct-constructed -->

**Status:** Open

The sketch builds a value with a call, `Value(123)`, and `Self(value)` inside `impl`. The 0.4.0 entry in `docs/CHANGELOG.md` says to deprecate "the call syntax e.g. `Point()`". That deprecation presumably means calling a regular struct like a function, which `Struct(123)` fails at run time today (verified). Tuple structs would give the same shape a new meaning for one kind of struct.

Options: (a) Use the call, as sketched. It is short and familiar from other languages, and the checker can treat a tuple struct's name as a function of its fields. The deprecation is then only for regular structs, and the changelog wording should say so. (b) Use braces with positions, `Value { 0: 123 }`, which follows how regular structs are built and does not touch the call syntax. It is more to type and looks odd. (c) Provide no literal and require an `impl` block to define a `new` function. This makes tuple structs much less useful.

### **Q:** Should fields be immutable by default?

<!-- [Q-immutability]: #q-should-fields-be-immutable-by-default -->

**Status:** Answered

Yes. The sketch makes a tuple struct field immutable unless it is marked `var`. When this proposal was drafted, regular struct fields had no immutable form, so the two kinds of struct would have differed. Regular struct fields are now immutable unless declared with `var`, and `let` is an optional keyword that changes nothing, so `x: f64;` and `let x: f64;` are the same. Tuple struct fields follow the same rules, including an optional `let`: `struct Value(let f64);` is the same as `struct Value(f64);`.

Immutable only means the field cannot be reassigned. The value in it can still change, so a list in an immutable field can be pushed to.

Tuple items cannot be assigned to ([Q-mutability-tuples]).

### **Q:** When are visibility and mutability checked?

<!-- [Q-enforcement]: #q-when-are-visibility-and-mutability-checked -->

**Status:** Open

Privacy and mutability are both checked when the program runs today. `@println(a.balance);` on a private field reports `Field 'balance' is private to 'Account'.`, and assigning to an immutable field reports `Field 'x' is immutable`. Both exit with code 70. The struct type the checker builds only records each field's name and type, so it cannot report either earlier.

Options: (a) Check both at run time, the same as regular structs. It is the smallest change, because `OP_FIELD` already carries the public and mutable flags. A mistake is only found when the line runs. (b) Check both at compile time, by recording them in the struct type. Errors are found earlier and the sketch's "Error." comments read naturally. (c) Do (b) for tuple structs and leave regular structs as they are.

### **Q:** Is a tuple struct a regular struct with numbered fields?

<!-- [Q-representation]: #q-is-a-tuple-struct-a-regular-struct-with-numbered-fields -->

**Status:** Open

Options: (a) Yes. The compiler declares a struct whose fields are named `0`, `1`, and so on. The existing struct opcodes, the garbage collector, `impl` blocks, and trait impls all work with no new code. (b) A new kind of heap object. More code, but positions could be looked up by number rather than by name.

(a) is the smaller change. It also means anything that lists a struct's fields would see fields named `0` and `1`, which should be checked before choosing it.

### **Q:** Does equality compare tuple structs by their fields?

<!-- [Q-equality]: #q-does-equality-compare-tuple-structs-by-their-fields -->

**Status:** Open

A wrapper type like `Meters(1)` is most useful when `Meters(1) == Meters(1)` is `true`. For regular structs, `==` needs an `Eq` impl and calls its `equals` method ([PR #176](https://github.com/kirbylang/kirbylang/pull/176); described in the [Generic Types Proposal] Part 1.4), so equality is whatever the impl says.

Options: (a) Same as regular structs: the author writes `impl Eq`. It is consistent. (b) Compare fields item by item, like the rule for tuples ([Q-equality-tuples]). More useful, but differs from regular structs.

### **Q:** How does a tuple struct print?

<!-- [Q-print]: #q-how-does-a-tuple-struct-print -->

**Status:** Open

A regular struct value prints as its name followed by `instance`, so `@println(S { x: 1 });` prints `S instance` (verified). Options: (a) Do the same, `Value instance`. (b) Print the name and the fields, `Value(123)`, which matches how the value is built. (a) needs no work, and (b) is friendlier.

### **Q:** Is a struct's name a value?

<!-- [Q-struct-value]: #q-is-a-structs-name-a-value -->

**Status:** Answered

Today a struct's name can be passed and printed: with `struct P {}`, `f(P)` is
not checked against the parameter's type, and `@println(P);` writes `P`. In Rust
`struct P {}` declares only a type, and a unit struct `struct P;` also declares
a value.

The direction is to follow Rust, so that a unit struct can be added later:
`struct P {}` should not be a value. `@instanceOf(value, P)` was a native that
took a struct's name as a value.

Options for it: (a) remove `@instanceOf`. (b) allow a struct's name only as that
argument. (c) replace it with a form that takes a type.

#### Answer

(a). `@instanceOf` is removed. Stopping `struct P {}` from being a value belongs
with unit structs, which this proposal leaves out of scope.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the proposed changes in this document
- **Tuple struct**: A struct whose fields have no names and are read by position.
- **Position**: The number that says which field is meant. The first field is at position `0`.
- **Field**: One value stored in a struct.
- **Private field**: A field that can only be used inside the `impl` blocks of its own struct.
- **Immutable**: Cannot be reassigned. The value it holds can still change.
- **Alias**: Another name for an existing type, made with `type`. It does not make a new type.
- **Call syntax**: Writing a name followed by arguments in parentheses, like `Value(123)`.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Tuples Proposal]: ../tuples/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Q-tuple-rest]: ../rest-position/PROPOSAL.md#q-tuple-rest-can--go-in-a-tuple-pattern
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Enums Proposal]: ../enums/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Mut Proposal Q-field-depth]: ../mut/PROPOSAL.md#q-field-depth-does-mut-reach-into-a-structs-fields

<!-- Other proposals' questions -->

[Q-nested-access-tuples]: ../tuples/PROPOSAL.md#q-how-should-pair01-be-scanned
[Q-mutability-tuples]: ../tuples/PROPOSAL.md#q-can-an-item-of-a-tuple-be-assigned-to
[Q-equality-tuples]: ../tuples/PROPOSAL.md#q-how-does-tuple-equality-compare-items
[Q-struct-value]: #q-is-a-structs-name-a-value
[Q-samples]: ../top-level-declarations/PROPOSAL.md#q-when-do-code-samples-in-other-proposals-change

<!-- External -->

[Issue #23]: https://github.com/kirbylang/kirbylang/issues/23

<!-- Questions -->

[Q-constructor]: #q-how-is-a-tuple-struct-constructed
[Q-immutability]: #q-should-fields-be-immutable-by-default
[Q-enforcement]: #q-when-are-visibility-and-mutability-checked
[Q-representation]: #q-is-a-tuple-struct-a-regular-struct-with-numbered-fields
[Q-equality]: #q-does-equality-compare-tuple-structs-by-their-fields
[Q-print]: #q-how-does-a-tuple-struct-print
