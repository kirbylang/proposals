---
status: Draft
category: feature
created: 2026-12-05
from_commit: 4521dbb0
---

# Proposal: Iterator Trait

This proposal lets a type written in Kirby be used in a `for (item in value)` loop by implementing a trait. It takes over Part C of the [For-Each Proposal], which only sketched the traits, and designs them: what they are, how the loop uses them, and what the standard library implements them for. It is the proposal for GitHub issue #233, "Iterator trait".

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

A loop over a collection is [designed][For-Each Proposal] for arrays first, and the compiler can write the counter for an array itself. A type written in Kirby has no such shortcut. A program that defines its own collection, or a value that makes items one at a time (a counter, a file's lines, a tree walk), has no way to say "this can be looped over".

Three things are missing today, and the first two are other proposals:

- **The loop.** `for (x in y)` is a syntax error. The [For-Each Proposal] adds it for arrays.
- **A trait with an associated type.** The traits in `stdlib/stdlib.krb` (`Display`, `Eq`, `Ord`, `Default`, `Add` and the other operators) have no type parameters and no associated types. Traits with parameters are built ([Generic Traits Proposal] Parts 1 to 4). `Iterator` has an associated type, `Item`, which is the [Associated Types Proposal]. `trait Source { type Item; }` is a syntax error today.
- **`Option[T]`.** A step-by-step source has to say "no more items". The [Enums Proposal] Part C added `Option[T]` for this.

Without the trait, the only loopable things are the ones the compiler knows by name. Every new collection (the [Map Proposal], the strings in the [String Encoding Proposal], a user's own list type) would need its own case in the compiler.

This is the shape a program could write once the parts above exist:

```kirby
struct Countdown { pub var left: i64; }

impl Iterator for Countdown {
  type Item = i64;

  pub fun next(self): Option[i64] {
    if (self.left == 0) { return Option::None; }

    self.left = self.left - 1;
    return Option::Some(self.left + 1);
  }
}

for (n in Countdown { left: 3 }) {
  @println(n);   // 3, 2, 1
}
```

None of this is valid today.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- The `Iterator` trait, with an associated type `Item` and one method, `next`
- Whether a second trait, `Iterable`, is needed ([Q-two-traits])
- How `for (x in value)` uses the traits
- Implementations of the traits for the standard library's collections
- What happens when the loop is over a value that has no implementation

The following is intentionally left out of scope for this proposal:

- The `for (x in array)` loop for arrays, which is [For-Each Proposal] Part A, and the loop over a range, which is the [Ranges Proposal]. This proposal does not change them.
- Helper methods on iterators such as `map`, `filter`, `zip` and `enumerate`. They belong to the [Collection Methods Proposal], which can build them on this trait.
- Giving the traits to arrays. Arrays keep the compiler's own loop ([Q-array-impl] asks whether that could change).
- Lazy chains of iterators and an `into_iter` that takes the collection apart.

### Part A: The traits

```kirby
trait Iterator {
  type Item;
  fun next(self): Option[Self::Item];
}

trait Iterable {
  type Item;
  type Iter: Iterator[Item = Self::Item];
  fun iter(self): Self::Iter;
}
```

`Iterator` uses an associated type and not a parameter (decided 2026-12-12; [Q-item-or-parameter]). A type has one `Item`, so a type has one `Iterator` impl, and `for (x in X)` has one item type. The `Iterable` trait is a sketch. Its `type Iter: Iterator[Item = Self::Item];` is a bound on an associated type, which the [Associated Types Proposal] allows ([Q-item-bounds], decided 2026-12-12).

- `next` gives the next item as `Some(item)`, or `None` when there are no more. After it has given `None`, calling it again is allowed and should keep giving `None` ([Q-after-end]).
- `next` changes the value it is called on, since the iterator has to remember where it is. In Kirby a struct's fields can be assigned in a method (see `tests/run/set_property_struct.krb`), so a struct with a position field works.
- `Iterable` is for a collection that can start a walk. A walk is a separate value, so two walks of one collection do not share a position. `iter` is called once at the start of a loop.
- Both traits need the [Associated Types Proposal]. A type implements `Iterator` once, so a second `impl Iterator for X` is the existing "already implements" error ([Q-one-impl]).

The return type of `iter` is a sketch ([Q-iter-type]).

Whether the two traits are needed or one will do is [Q-two-traits].

### Part B: How the loop uses them

For a value `v` that is not an array, `for (x in v) body` means:

```kirby
// what the compiler writes, in Kirby terms
let it = v.iter();
while (true) {
  match (it.next()) {
    Option::None => break,
    Option::Some(x) => body,
  }
}
```

- `v` is evaluated once.
- `iter()` is called once, and `next()` once for each pass.
- `break` and `continue` mean what they do in any other loop. `continue` goes to the next `next()` call.
- The binding `x` has the `Item` of `v`'s `Iterable` impl, with the same `var` rule as [For-Each Proposal Q-binding].
- A type that has no `Iterable` impl is a compile error that names the type and the trait: `Can't loop over a value of type Counter. Counter doesn't implement Iterable.` ([Q-error-wording]).

The loop is not written in source this way. It compiles to the same hidden locals the array loop uses ([For-Each Proposal] Part 3), with one more for the iterator, and no new instruction is expected.

Arrays are checked first. If the collection is an array, the array loop from the [For-Each Proposal] is used and neither trait is called. The recommended answer in the [Ranges Proposal] ([Ranges Proposal Q-loop]) is that a `Range[T]` is the same: the compiler loops over it itself, and the standard library also gives it `Iterable` so a function that takes any `Iterable[Item = T]` accepts a range.

### Part C: Standard library implementations

These go in `stdlib/stdlib.krb`, as the existing trait impls for primitives do ([Primitive Impls Proposal]):

| Type            | Gives                                     | Decided by                                         |
| --------------- | ----------------------------------------- | -------------------------------------------------- |
| `[T]` (a list)  | each item                                 | [Q-list-iterator]                                  |
| `[T; n]`        | each item (the compiler's loop is faster) | [Q-array-impl]                                     |
| `string`        | what [Q-string-iteration] decides         | [For-Each Proposal Q-string-iteration]             |
| `Map[K, V]`     | `(K, V)` pairs                            | the [Map Proposal]                                 |
| `Set[T]`        | each value                                | the [Set Proposal]                                 |
| a range `a..b`  | each number in the range                  | [Ranges Proposal Q-loop]                           |

Every row waits on the proposal named in it. The list impl is the first and the only one that needs nothing else.

An `Iterator` is itself loopable if it implements `Iterable` by returning itself ([Q-iterator-is-iterable]). The standard library should not have to write that out for each iterator.

### Implementation Plan

This plan is preliminary. It depends on the order in [ROADMAP.md](../../ROADMAP.md): generic traits (L3), associated types (L3a), enums Part C (L4), For-Each Part A and Ranges (L6) come first.

#### Part 1: The traits in the standard library

- Add `Iterator` and `Iterable` to `stdlib/stdlib.krb`, next to `Display` and the others. Needs a trait with an associated type ([Associated Types Proposal] Parts 1 to 3, with bounds on one) and `Option[T]` ([Enums Proposal] Part C).
- Whether the names are in scope without an import is the same question as for the traits already there.

#### Part 2: Type checker

- In a for-each loop, if the collection is not an array, look for an `Iterable` impl on its type. The binding gets its `Item`.
- The error for a type with no impl, per [Q-error-wording].
- A user's impl of the trait is checked like any trait impl: `next` must have the signature in the trait, with `Self::Item` replaced by the impl's `Item`.

#### Part 3: Compiler

- The loop compiles to a call of `iter`, then a call of `next` on each pass, then a test for `None`. The test is the same one `match` uses on an enum variant ([Pattern Matching Proposal]), so this part waits for it, or tests the variant tag directly.
- One more hidden local holds the iterator.

#### Part 4: Standard library impls

- The list impl first, as the proof that the loop works through the traits. The others follow as their proposals land.

#### Part 5: Docs and tooling

- `docs/TYPES.md`, `docs/CHANGELOG.md`, the book page for flow control, and a snippet in the VS Code extension.

## Impacts

### Existing Syntax Or Behavior

- No valid program changes meaning. The traits are new names, so a program that already has its own `Iterator` or `Iterable` would clash with the standard library one ([Q-name-clash]).
- `for (x in y)` was a syntax error, and the [For-Each Proposal] already changes that.

### Related Proposals

- [For-Each Proposal] — gives the loop. Part C of it moves here.
- [Ranges Proposal] — gives `a..b` and the `Range[T]` type, and asks whether the loop over one needs these traits ([Ranges Proposal Q-loop]).
- [Associated Types Proposal] — needed to declare `Iterator` with `type Item`, and `Iterable` with its `Item` and `Iter`. The first user of an associated type. Its bounds on an associated type ([Q-item-bounds]) are what `Iterable` uses.
- [Generic Traits Proposal] — built. `Iterator` does not use it, since each type has one item type. It is the reason a type with a parameter, such as `From[f64]`, can have several impls, and `Iterator` does not.
- [From and Into Proposal] — designs an impl for a bare type parameter ([Q-iterator-is-iterable]).
- [Generic Trait Methods Proposal] — `map`, `filter` and `fold` declared on a trait have type parameters of their own (`fun map[U](self, f: fun (Self::Item) => U)`), which a trait method can not have yet.
- [Enums Proposal] — needed for `Option[T]`, the type `next` returns.
- [Pattern Matching Proposal] — the loop's test for `None` is the same test as a `match` arm.
- [Collection Methods Proposal] — methods like `map` and `filter` can be written once on `Iterator`. Whether to wait for them is [Q-methods-here].
- [Primitive Impls Proposal] — the list and string impls are standard library impls of the kind it built.
- [Trait Types Proposal] — a function that takes any `Iterable[Item = i64]` is a trait type, and so is `Iterator[Item = T]` as the return type of `iter` ([Q-iter-type]). A trait with an associated type used as a type has to say what the type is.
- [Map Proposal], [Set Proposal] and [String Encoding Proposal] — give the item types for those rows.
- [Tooling Data Proposal] and [Debugger Proposal] — the iterator is a hidden local, with no name.
- [Mut Proposal] — a list iterator that reads the length on each `next` call, as [For-Each Proposal Q-mutation] describes, only matters if the list can change during the loop. A read only loop over the list ([Mut Proposal Q-for-each]) removes that case for the common loop.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

A test is an `.argv` file: the arguments for `krb`, one per line. The program it runs is the file of the same name without `.argv`, written `$file` in the arguments. Language tests go in `tests/run/`. See `tests/README.md` in kirbylang.

##### NEW: tests/run/iterators/for_each_user_iterator.krb

```kirby
struct Countdown { pub var left: i64; }

impl Iterator for Countdown {
  type Item = i64;

  pub fun next(self): Option[i64] {
    if (self.left == 0) { return Option::None; }

    self.left = self.left - 1;
    return Option::Some(self.left + 1);
  }
}

impl Iterable for Countdown {
  type Item = i64;
  type Iter = Countdown;

  pub fun iter(self): Countdown = self;
}

fun main(): unit {
  for (n in Countdown { left: 3 }) {
    @println(n);
  }
}
```

###### Expected Outcome

Prints `3`, `2`, `1`. (This test needs [Q-two-traits] and [Q-iterator-is-iterable] answered. It is written for two traits.)

##### NEW: tests/run/iterators/for_each_iterable_collection.krb

A struct that holds a list and implements `Iterable` (with `type Item = string;`) by returning a separate iterator struct with its own position. Two loops over the same value, one inside the other, print all pairs, which shows that each loop has its own position.

###### Expected Outcome

Prints the four pairs of a two by two walk.

##### NEW: tests/run/iterators/for_each_break_continue.krb

A user iterator over `1..5` is looped with a `continue` on `2` and a `break` on `4`.

###### Expected Outcome

Prints `1`, then `3`.

##### NEW: tests/run/iterators/for_each_list.krb

```kirby
let names: [string] = ["a", "b"];

for (name in names) {
  @println(name);
}
```

###### Expected Outcome

Prints `a`, `b`, going through `Iterable` for a list ([Q-list-iterator]).

##### NEW: tests/run/iterators/next_after_end.krb

Calls `next()` twice after the end of a user iterator and prints each result.

###### Expected Outcome

Follows [Q-after-end]. Under the recommended answer it prints `None` both times.

##### NEW: tests/run/errors/for_each_not_iterable_struct.krb

```kirby
struct Point { pub var x: f64; }

fun main(): unit {
  for (p in Point { x: 1 }) {
    @println(p);
  }
}
```

###### Expected Outcome

Does not compile. The error names `Point` and the trait, as [Q-error-wording] decides.

##### NEW: tests/run/errors/iterator_implemented_twice.krb

`impl Iterator for Countdown` written twice, the second with `type Item = string;`.

###### Expected Outcome

A compile error, `'Countdown' already implements 'Iterator'.`, as for any trait with no parameters. A loop over a type never has two item types.

##### NEW: tests/run/errors/iterator_next_wrong_return.krb

An `impl Iterator` with `type Item = i64;` whose `next` returns `i64` instead of `Option[i64]`.

###### Expected Outcome

Does not compile. The error is the existing one for a trait method whose signature does not match.

## Questions

### **Q:** One trait or two?

<!-- [Q-two-traits]: #q-one-trait-or-two -->

**Status:** Open

The [For-Each Proposal] sketched two. Options: (a) Two traits, `Iterator` and `Iterable`, as in Part A. A collection and its walk are separate values, so a list can be looped many times at once. More to write: a collection needs a second struct for its position. (b) One trait, `Iterator`, and the loop calls `next` on the value itself. A type can only be walked once at a time, since it holds its own place, and a loop over a list would have to change the list or copy it. Least to write. (c) One trait, `Iterable`, with a `next` method on the type itself. Same limits as (b) under another name, and is what the [For-Each Proposal] listed as its option (b).

(a) is the recommendation. It is the only one where looping over a collection does not change the collection. It is the cost of a small second struct, and [Q-iterator-is-iterable] removes that cost for types that are only a walk.

### **Q:** What does `iter` return?

<!-- [Q-iter-type]: #q-what-does-iter-return -->

**Status:** Open

Each collection has its own iterator struct, and `Iterable` has to name it somehow. Options:

- An associated type with a bound, `type Iter: Iterator[Item = Self::Item];` and `fun iter(self): Self::Iter;`, as Part A sketches. Each impl picks its walk, and generic code can call `next` on it. It needs a bound on an associated type ([Q-item-bounds]). Rust does this: `trait IntoIterator { type Item; type IntoIter: Iterator<Item = Self::Item>; ... }` (checked with rustc 1.97.0: `trait Many { type Item; type Walker: Walk<Item = Self::Item>; fn walker(&self) -> Self::Walker; }` and a function `fn count<M: Many>(m: &M)` compile).
- A trait used as a type, `fun iter(self): Iterator[Item = T];`. The shortest to write. It needs the [Trait Types Proposal], with a trait that has an associated type allowed as a type.
- A second parameter on the trait, `trait Iterable[T, I: Iterator[Item = T]] { fun iter(self): I; }`. It needs no associated type on `Iterable`, but every function over `Iterable` has to name the iterator type too: in Rust, `fn count<T, W: Walk<T>, M: Many<T, W>>(m: &M)` against `fn count<M: Many>(m: &M)`.

The recommendation is the first. It does not wait for the [Trait Types Proposal], and the functions that use `Iterable` stay short. It needs a bound on an associated type, which [Q-item-bounds] allows.

### **Q:** Is an iterator itself loopable?

<!-- [Q-iterator-is-iterable]: #q-is-an-iterator-itself-loopable -->

**Status:** Open

With two traits, `for (x in countdown)` works only if `Countdown` also implements `Iterable`, as in the first test above, by returning `self`. Options: (a) Write it out for every iterator. Nothing special in the compiler. (b) A blanket impl in the standard library, `impl[I: Iterator] Iterable for I { type Item = I::Item; type Iter = I; pub fun iter(self): I = self; }`. An impl for a type parameter is not built. The [From and Into Proposal] designs one, and it waits for monomorphization. It does not cover the associated types this impl sets ([Associated Types Proposal] has a test for it). With a trait parameter the same impl is not possible when the trait has no parameter of its own (Rust `error[E0207]`); with an associated type it is. It also overlaps with a user's own `impl Iterable for Countdown`, so a type could not have both. (c) The loop accepts either: it uses `Iterable` if the type has it, and `Iterator` if not.

(b) is the best fit and (a) is the way to start. (c) puts a second rule in the compiler for what a blanket impl would do in the library.

### **Q:** What does `next` give after the end?

<!-- [Q-after-end]: #q-what-does-next-give-after-the-end -->

**Status:** Open

Options: (a) `None` every time. Easy to rely on, and the type has to remember it is done. (b) Whatever the type likes. The loop never calls `next` after the first `None`, so only a program that calls it by hand sees the difference. (c) A runtime error.

(a) is the recommendation, written in the docs as a rule for implementors. The loop is safe under all three.

### **Q:** Is the item type an associated type or a parameter?

<!-- [Q-item-or-parameter]: #q-is-the-item-type-an-associated-type-or-a-parameter -->

**Status:** Answered

Rust's `Iterator` has `type Item`, and a type with two impls is `error[E0119]: conflicting implementations of trait Iterator for type C` (checked with rustc 1.97.0). Java's `Iterable<T>` is a parameter, and a class cannot implement `Iterable<Integer>` and `Iterable<String>` (`error: repeated interface`). With a parameter, a function over any iterator needs two type parameters, a blanket impl `impl[I: Iterator] Iterable for I` is not possible (Rust `error[E0207]`), and a type can implement `Iterator[i64]` and `Iterator[string]` together, which makes `for (x in X)` ambiguous. The [Associated Types Proposal] has the details.

#### Answer

An associated type: `trait Iterator { type Item; ... }`. Decided 2026-12-12. A type has one `Iterator` impl and one `Item`, so a loop never has an ambiguous item type. This replaces the question "Can one type implement `Iterator` for more than one item type?", which only a parameter raises.

### **Q:** Can one type implement `Iterator` for more than one item type?

<!-- [Q-one-impl]: #q-can-one-type-implement-iterator-for-more-than-one-item-type -->

**Status:** Answered

No. `Iterator` has no parameter, so a second `impl Iterator for X` is the error that any trait without parameters gives today (`tests/run/generic_traits/trait_implemented_with_same_arguments_twice_errors.krb` is the case with parameters). It follows from [Q-item-or-parameter].

### **Q:** How does a list iterator read the list?

<!-- [Q-list-iterator]: #q-how-does-a-list-iterator-read-the-list -->

**Status:** Open

A list can change while it is read ([For-Each Proposal Q-mutation]). A list iterator that reads the length on each `next` call matches the answer to that question under its recommendation. A list iterator that copies the list is safe and costs a copy. The answer here should be the same as there.

### **Q:** Should arrays use the traits too?

<!-- [Q-array-impl]: #q-should-arrays-use-the-traits-too -->

**Status:** Open

Options: (a) No. Arrays keep the compiler's counter loop. Faster, and does not need `Option` for the most common case. (b) Yes, and the compiler's loop is an optimization that gives the same answer. Then an array can be passed where an `Iterable` is wanted.

(a) is the recommendation to start. (b) is needed later if a function should take "anything loopable" and be called with an array ([Trait Types Proposal]).

### **Q:** What is the error for a type that is not loopable?

<!-- [Q-error-wording]: #q-what-is-the-error-for-a-type-that-is-not-loopable -->

**Status:** Open

The [For-Each Proposal] has `Can't loop over a value of type f64.` for arrays. For a type with no impl, the message could end there, or add the missing trait. The second helps a user who wrote a struct and forgot the `impl`. Recommended: `Can't loop over a value of type Point. Point doesn't implement Iterable.`

### **Q:** Do the names clash with a program's own?

<!-- [Q-name-clash]: #q-do-the-names-clash-with-a-programs-own -->

**Status:** Open

`Iterator` and `Iterable` are plain names. A program that already declares a struct or trait with one of them would clash with the standard library, as it would for `Display` today. The same rule as the existing traits should apply. Whether that rule is "an error" or "the program's name wins" is not settled in the code this proposal was checked against.

### **Q:** Do the iterator helper methods belong here?

<!-- [Q-methods-here]: #q-do-the-iterator-helper-methods-belong-here -->

**Status:** Open

Options: (a) No. This proposal only makes things loopable, and the [Collection Methods Proposal] adds `map`, `filter` and the rest. (b) A small set here: `count` and `collect` into a list. The first things people ask for once they have an iterator.

(a) is the recommendation. Methods on a trait with default bodies need more than the [Generic Traits Proposal] asks for.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Iterator**: Something that gives the items of a collection one at a time and remembers where it is.
- **Iterable**: Something that can start a walk over its items. A list is iterable, and the walk it starts is an iterator.
- **Trait**: A named set of methods a type promises to have.
- **Associated type**: A type a trait names and each impl picks, like `Item` in `Iterator`.
- **Hidden local**: A variable the compiler makes for itself that the program can not name.
- **`Option[T]`**: A value that is either `Some(item)` or `None`.
- **Blanket impl**: One impl that covers every type that meets a condition.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[For-Each Proposal]: ../for-each/PROPOSAL.md
[Generic Traits Proposal]: ../generic-traits/PROPOSAL.md
[Associated Types Proposal]: ../associated-types/PROPOSAL.md
[Generic Trait Methods Proposal]: ../generic-trait-methods/PROPOSAL.md
[Q-item-bounds]: ../associated-types/PROPOSAL.md#q-can-an-associated-type-have-a-bound-or-a-default
[Enums Proposal]: ../enums/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Map Proposal]: ../map/PROPOSAL.md
[From and Into Proposal]: ../from-into/PROPOSAL.md
[Set Proposal]: ../set/PROPOSAL.md
[String Encoding Proposal]: ../string-encoding/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Debugger Proposal]: ../debugger/PROPOSAL.md

<!-- Other proposals' questions -->

[For-Each Proposal Q-binding]: ../for-each/PROPOSAL.md#q-can-the-loop-variable-be-assigned-to-and-can-it-have-a-type
[For-Each Proposal Q-mutation]: ../for-each/PROPOSAL.md#q-what-if-the-body-changes-the-array
[For-Each Proposal Q-string-iteration]: ../for-each/PROPOSAL.md#q-what-does-a-for-loop-over-a-string-give
[Ranges Proposal]: ../ranges/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Q-spelling]: ../trait-types/PROPOSAL.md#q-how-is-a-trait-written-where-a-type-is-expected
[Mut Proposal Q-for-each]: ../mut/PROPOSAL.md#q-for-each-does-a-for-loop-take-its-list-mut-or-read-only
[Ranges Proposal Q-loop]: ../ranges/PROPOSAL.md#q-does-the-loop-need-a-trait
[Q-string-iteration]: ../for-each/PROPOSAL.md#q-what-does-a-for-loop-over-a-string-give

<!-- Questions -->

[Q-iter-type]: #q-what-does-iter-return
[Q-two-traits]: #q-one-trait-or-two
[Q-iterator-is-iterable]: #q-is-an-iterator-itself-loopable
[Q-after-end]: #q-what-does-next-give-after-the-end
[Q-one-impl]: #q-can-one-type-implement-iterator-for-more-than-one-item-type
[Q-item-or-parameter]: #q-is-the-item-type-an-associated-type-or-a-parameter
[Q-list-iterator]: #q-how-does-a-list-iterator-read-the-list
[Q-array-impl]: #q-should-arrays-use-the-traits-too
[Q-error-wording]: #q-what-is-the-error-for-a-type-that-is-not-loopable
[Q-name-clash]: #q-do-the-names-clash-with-a-programs-own
[Q-methods-here]: #q-do-the-iterator-helper-methods-belong-here
