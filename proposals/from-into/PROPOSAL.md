---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: From and Into

Two traits in the standard library for turning a value of one type into another, `From[T]` and `Into[T]`, as Rust has them. A program writes `From`, and gets `Into` for free from one general impl.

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

A program can declare the two traits itself and write both impls for each conversion, as `examples/convert.krb` does:

```kirby
trait From[T] {
  fun from(value: T): Self;
}

trait Into[T] {
  fun into(self): T;
}
```

Nothing connects the two. `impl From[f64] for Meters` does not give `f64` an `into` method, so a function cannot ask for "anything that turns into a `Meters`" unless someone writes a second impl.

Rust connects them with one impl in its standard library:

```rust
impl<T, U> Into<U> for T
where
    U: From<T>,
{
    fn into(self) -> U {
        U::from(self)
    }
}
```

Kirby has no `where`, so the same impl is written with the bound after the parameter:

```kirby
impl[T, U: From[T]] Into[U] for T {
  fun into(self): U = U.from(self);
}
```

Four things stop this from working.

**An impl cannot be written for a bare type parameter.** The impl above is an error:

```
Error at 'T': A struct's impl takes the impl's type parameters in order, as in 'impl[T] Display for Box[T]'.
```

**Generic code cannot call a static method on a type parameter.**

```kirby
fun make[T, U: From[T]](value: T): U = U.from(value);
```

```
Error at 'U': Can't call a static method on type parameter 'U'.
```

A generic function is compiled once, and its type arguments are gone when the program runs. The one compiled `make` cannot know which type's `from` to call.

**A type cannot implement `From` twice.** A struct can implement a generic trait several times when the methods take `self`. It cannot when the method is static, as `from` is:

```kirby
struct Meters { pub var n: f64; }
impl From[f64] for Meters { pub fun from(value: f64): Self = Meters { n: value }; }
impl From[i64] for Meters { pub fun from(value: i64): Self = Meters { n: value as f64 }; }
```

```
Error at 'from': 'from' is already provided to 'Meters' by another trait.
```

**A number or a string cannot implement `Into` twice.** `impl Into[Meters] for f64` with `impl Into[Seconds] for f64` is `'f64' already implements 'Into'.` The general impl gives `f64` one `Into` for each type that has a `From[f64]`, so this has to work. It is the [Repeated Trait Impls Proposal].

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `From[T]` and `Into[T]` declared in the standard library
- Several impls of a generic trait whose method is static
- An impl for a bare type parameter
- The general impl of `Into` from `From`
- Every type converting into itself

The following is intentionally left out of scope for this proposal:

- Conversions that can fail (Rust's `TryFrom` and `TryInto`)
- Conversions between number kinds in the standard library ([Q-number-conversions])
- Converting an error automatically in the `?` operator. See the [Try Operator Proposal]
- A `where` clause. See the [Where Clauses Proposal]

### What Rust Does

Checked with rustc 1.97.0:

| Program | Result |
| --- | --- |
| `From<f64>` and `From<i64>` for one type, and `From<f64>` for two types | Compiles. `let a: Meters = 2.0.into();` picks by the type it is used as |
| A function bounded `T: Into<Meters>` given an `i64`, and given a `Meters` | Compiles |
| `impl From<Feet> for Meters` and also `impl Into<Meters> for Feet` | `error[E0119]: conflicting implementations` |
| `impl Into<Meters> for Feet` alone, then `Meters::from(feet)` | `error[E0308]`. `Into` does not give `From` |
| `let x = 1.0f64.into();` | `error[E0283]: type annotations needed` |
| `impl<T> From<T> for Box<T>` | Compiles, and `1.into()` can give a `Box<i64>` |
| `impl From<Meters> for f64` | Compiles. The trait's argument is the program's own type |

### Implementation Plan

Parts 1 and 2 can be built now ([Q-ship-order]). Parts 3 and 4 wait for monomorphization ([Generic Types Proposal] Part 5) and the [Repeated Trait Impls Proposal].

#### Part 1: Several impls with a static method

A struct or enum may implement a generic trait more than once when the trait's parameter appears in a static method's parameters. The argument types pick the impl:

```kirby
let a = Meters.from(2.0);  // From[f64]
let b = Meters.from(3i64); // From[i64]
```

A static method that does not use the trait's parameter, as in `trait Make[T] { fun make(): Self; }`, has nothing to pick by, so two impls of it stay an error (`tests/run/generic_traits/trait_implemented_with_two_arguments_static_method_errors.krb`).

At run time each method is stored under the trait's name with its arguments, as `From[f64].from`, the same way instance methods are.

#### Part 2: The traits in the standard library

```kirby
trait From[T] {
  fun from(value: T): Self;
}

trait Into[T] {
  fun into(self): T;
}
```

Until Part 4, a program writes each `Into` it wants by hand.

Today only the standard library can implement one of its own traits for a number, a string, a `bool`, a list or an array. A program should be able to implement `From` and `Into` for them when the trait's argument is a type the program declares ([Q-primitive-impls]):

```kirby
impl From[Meters] for f64 { fun from(value: Meters): f64 = value.n; }
```

`impl From[i64] for f64` stays an error, since neither type is the program's.

#### Part 3: An impl for a bare type parameter

The type checker accepts an impl whose target is one of its own type parameters:

```kirby
impl[T] From[T] for T {
  fun from(value: T): T = value;
}
```

- The impl applies to every type that meets the bounds.
- Every parameter has to appear in the trait's arguments or the target, or in a bound's argument for one that does.
- Two impls of one trait that could both apply to a type are an error.
- To find the methods of a value of type `X`, the checker also looks at these impls. For `Into`, the choices are `X` itself and every `U` that has a `From[X]`. With a generic `From`, such as `impl[T] From[T] for Box[T]`, `U` is worked out from `X`, as `Box[X]`.
- Who may write such an impl is [Q-who-writes-general].

#### Part 4: The general impls

The standard library adds:

```kirby
impl[T] From[T] for T {
  fun from(value: T): T = value;
}

impl[T, U: From[T]] Into[U] for T {
  fun into(self): U = U.from(self);
}
```

This needs monomorphization, which makes a separate copy of `into` for each pair of types a program uses. In each copy `U` is a known type, so `U.from(self)` is a direct call.

After this:

- A program writes `From`, and `into` works on the source type and fills a bound `Into[U]`.
- A program may still write `impl Into[U] for T` when `U` has no `From[T]`. When `U` does have one, the hand-written impl is an error, since two impls would apply.
- A type converts into itself ([Q-self-conversion]), so `fun area[D: Into[Meters]](d: D)` accepts a `Meters`.
- `into` needs the result's type to be known. `let x = 2.0.into();` is an error, and `let x: Meters = 2.0.into();` works. `Into::[Meters].into(2.0)` also works.
- How a method named `into` or `from` in a program's own trait fits with these impls is [Q-method-clash].

## Impacts

### Existing Syntax Or Behavior

- **A program that declares `trait From` or `trait Into` stops compiling** after Part 2, with `'From' is a builtin trait and can't be redeclared.` `examples/convert.krb` is one, and it changes in the same patch.
- **A type's own `from` still wins.** `Date.from(string)` in the standard library and `LogLevel.from(i64)` in `examples/log.krb` are not trait methods, and keep their meaning.
- **Part 4 breaks some programs written after Part 2:**
  - A hand-written `impl Into[U] for T` where `U` has `From[T]` becomes an error.
  - `let x = value.into();` with one hand-written `Into` compiles after Part 2. After Part 4 the value also converts into itself, so there are two choices and it is an error.
  - `color.into() == "red"` is the same case. A comparison does not say which type is wanted. See the [Comparison Type Inference Proposal].

### Related Proposals

- [Generic Types Proposal] — Part 4 here needs Part 5, monomorphization. The orphan rule in 6.4 has to allow `impl From[Meters] for f64` in the module that declares `Meters` ([Q-primitive-impls]).
- [Generic Traits Proposal] — Closed. Built several impls of a generic trait. Static methods were left as one impl, and Part 1 here changes that.
- [Repeated Trait Impls Proposal] — needed by Part 4, so that a number or a list can have several `Into`s. Its impls need Part 1 here too, for static methods.
- [Primitive Impls Proposal] — Closed. Lets only the standard library implement its traits for primitives. Part 2 here relaxes that for `From` and `Into`.
- [Iterator Trait Proposal] — asks for an impl over a bound ([Q-iterator-is-iterable]). Part 3 here designs an impl for a bare type parameter. The associated type in its impl is not covered here.
- [Associated Types Proposal] — has a test for a general impl over a bound.
- [Try Operator Proposal] — converting error types with `From` is one of its options.
- [Where Clauses Proposal] — experimental. Would be a second way to write the bound.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/from_into/from_two_source_types.krb

```kirby
struct Meters { pub var n: f64; }

impl From[f64] for Meters {
  pub fun from(value: f64): Self = Meters { n: value };
}

impl From[i64] for Meters {
  pub fun from(value: i64): Self = Meters { n: value as f64 };
}

fun main(): unit {
  @println(Meters.from(2.5).n);
  @println(Meters.from(3i64).n);
}
```

###### Expected Outcome

Prints `2.5`, then `3`.

##### NEW: tests/run/from_into/from_on_primitive.krb

```kirby
struct Meters { pub var n: f64; }

impl From[Meters] for f64 {
  fun from(value: Meters): f64 = value.n;
}

fun main(): unit {
  @println(f64.from(Meters { n: 1.5 }));
}
```

###### Expected Outcome

Prints `1.5`.

##### NEW: tests/run/from_into/into_from_from.krb

```kirby
struct Meters { pub var n: f64; }
struct Seconds { pub var n: f64; }

impl From[f64] for Meters {
  pub fun from(value: f64): Self = Meters { n: value };
}

impl From[f64] for Seconds {
  pub fun from(value: f64): Self = Seconds { n: value };
}

fun length[T: Into[Meters]](value: T): f64 {
  let meters: Meters = value.into();
  meters.n
}

fun main(): unit {
  let distance: Meters = 2.5.into();
  let time: Seconds = 4.5.into();
  @println(distance.n);
  @println(time.n);
  @println(length(1.5));
  @println(length(distance));
}
```

###### Expected Outcome

Prints `2.5`, `4.5`, `1.5` and `2.5`.

##### NEW: tests/run/from_into/into_written_by_hand_over_from_errors.krb

`impl From[Feet] for Meters` and `impl Into[Meters] for Feet`.

###### Expected Outcome

Does not compile. The error names both impls.

##### NEW: tests/run/from_into/into_without_a_wanted_type_errors.krb

The `Meters` impl above, then `let x = 2.5.into();`.

###### Expected Outcome

Does not compile. The error lists the types `2.5` can turn into and shows the qualified call.

## Questions

### **Q:** How does a program get `Into` from `From`?

<!-- [Q-blanket-how]: #q-how-does-a-program-get-into-from-from -->

**Status:** Answered

With a real general impl in the standard library, built after monomorphization (2026-12-16).

The other option was a rule in the compiler: each `impl From[T] for U` also gives `T` an `Into[U]`. It would work without monomorphization, but it is a special case for two traits, and it gives no `Into` for a generic `From` such as `From[T] for Box[T]`.

### **Q:** Does `From` ship before the general impl?

<!-- [Q-ship-order]: #q-does-from-ship-before-the-general-impl -->

**Status:** Answered

Yes (2026-12-16). Parts 1 and 2 are built first. The cost is that Part 4 breaks some programs written in between, listed under [Impacts](#impacts).

### **Q:** Does a type convert into itself?

<!-- [Q-self-conversion]: #q-does-a-type-convert-into-itself -->

**Status:** Answered

Yes (2026-12-16), as in Rust, with `impl[T] From[T] for T`. A function bounded `Into[Meters]` accepts a `Meters`.

### **Q:** Who may write an impl for a bare type parameter?

<!-- [Q-who-writes-general]: #q-who-may-write-an-impl-for-a-bare-type-parameter -->

**Status:** Open

Such an impl applies to every type, so two of them for one trait nearly always clash. Options: (a) Only the standard library. (b) Also a program, for its own traits, as Rust allows.

(a) is the recommendation to start with. It does not stop (b) later.

### **Q:** May a program implement `From` or `Into` for a built-in type?

<!-- [Q-primitive-impls]: #q-may-a-program-implement-from-or-into-for-a-built-in-type -->

**Status:** Open

Options: (a) Yes, when the trait's argument is a type the program declares, as in `impl From[Meters] for f64`. (b) No, only the standard library, as for `Display`. A program then adds a method of its own, such as `meters.to_f64()`.

(a) is the recommendation, and Part 2 is written that way. The standard library does not know a program's types, so no impl of its own can clash.

### **Q:** What if another trait already has a method named `into` or `from`?

<!-- [Q-method-clash]: #q-what-if-another-trait-already-has-a-method-named-into-or-from -->

**Status:** Open

Every type gets `into` and `from` from the general impls. Today two traits that give one type the same instance method make each plain call an error, and two that give it the same static method are an error at the second impl. So a program's trait with a static `from` could not be implemented at all.

Options: (a) The general impls come last. A type's own method or a program's trait wins, and `Into::[Meters].into(value)` still reaches the general one. (b) Treat them like any other trait.

(a) is the recommendation.

### **Q:** Does the standard library convert between number kinds?

<!-- [Q-number-conversions]: #q-does-the-standard-library-convert-between-number-kinds -->

**Status:** Open

Rust has `From` for conversions that lose nothing, such as `i32` to `i64`. Kirby has `as` for numbers. Options: (a) Add none. (b) Add the ones that lose nothing, so a generic function can ask for `Into[i64]`. A number would then need several impls ([Repeated Trait Impls Proposal]).

(a) is the recommendation until a program needs it.

## Glossary

- **Changes**: the changes proposed in this document.
- **General impl**: an impl for a bare type parameter, such as `impl[T] From[T] for T`. Rust calls it a blanket impl.
- **Monomorphization**: compiling a separate copy of generic code for each set of types it is used with.
- **Static method**: a method with no `self`, called on the type, as in `Meters.from(2.0)`.
- **Bound**: the traits a type parameter must implement, as in `U: From[T]`.
- **Orphan rule**: the rule that decides which module may write an impl, so two modules cannot write the same one.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Associated Types Proposal]: ../associated-types/PROPOSAL.md
[Comparison Type Inference Proposal]: ../comparison-type-inference/PROPOSAL.md
[Generic Traits Proposal]: ../generic-traits/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Repeated Trait Impls Proposal]: ../repeated-trait-impls/PROPOSAL.md
[Try Operator Proposal]: ../try-operator/PROPOSAL.md
[Where Clauses Proposal]: ../where-clauses/PROPOSAL.md
[Q-iterator-is-iterable]: ../iterator-trait/PROPOSAL.md#q-is-an-iterator-itself-loopable

<!-- Questions -->

[Q-ship-order]: #q-does-from-ship-before-the-general-impl
[Q-self-conversion]: #q-does-a-type-convert-into-itself
[Q-who-writes-general]: #q-who-may-write-an-impl-for-a-bare-type-parameter
[Q-primitive-impls]: #q-may-a-program-implement-from-or-into-for-a-built-in-type
[Q-method-clash]: #q-what-if-another-trait-already-has-a-method-named-into-or-from
[Q-number-conversions]: #q-does-the-standard-library-convert-between-number-kinds
