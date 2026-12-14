---
status: Draft
category: feature
created: 2026-12-13
from_commit: 8fcbf73d
---

# Proposal: Ordering

This proposal replaces the `i64` that `Ord.cmp` returns with an enum, `Ordering`, that has three variants: `Less`, `Equal` and `Greater`. A number can hold any value, so `cmp` today has to say "the sign is what counts" and a program can get the sign wrong or overflow while computing it. An enum can say only three things.

---

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Ordering**: An enum with the variants `Less`, `Equal` and `Greater`. It is the answer to "how do these two values compare?"
- **`cmp`**: The one method of the `Ord` trait. `a.cmp(b)` says how `a` compares with `b`.
- **Operator trait**: A trait that an operator calls. `a < b` on a struct calls `a.cmp(b)` ([Operator traits table]).
- **Plain variant**: An enum variant that holds no values, such as `Ordering::Less`.

## How to read this document

### Living Document

This proposal is a living document while in Draft status. It's an ongoing process to understand the changes being proposed and what impacts they will have. That research is largely tracked in the form of [Questions].

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it is defined in the [Glossary] above.

### Existing vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true for the current implementation (kirbylang `8fcbf73d`).
- When the proposal text says Kirby "should" or "will" do something, that is true after changes presented in this proposal.

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

`Ord` is declared in `stdlib/stdlib.krb`:

```kirby
trait Ord: Eq {
    fun cmp(self, other: Self): i64;
}
```

The comment in `docs/TYPES.md` says "Negative when self comes first, zero when equal, positive when other comes first". That has three problems.

**1. A program can overflow while it compares.** The standard library's own `Date` and the example in `docs/TYPES.md` implement `cmp` by subtracting:

```kirby
impl Ord for Date {
    fun cmp(self, other: Self): i64 = self.timestamp - other.timestamp;
}
```

Subtraction of two `i64` values can overflow, and Kirby stops the program when it does. This program was run on `8fcbf73d`:

```kirby
struct Reading {
    pub value: i64;
}

impl Eq for Reading {
    fun equals(self, other: Self): bool = self.value == other.value;
}

impl Ord for Reading {
    fun cmp(self, other: Self): i64 = self.value - other.value;
}

fun main(): unit {
    let hot = Reading { value: 9223372036854775807 };
    let cold = Reading { value: -5 };
    @println(hot > cold);
}
```

It prints `Integer overflow: 9223372036854775807 - -5 doesn't fit in i64, which holds -9223372036854775808 to 9223372036854775807.` and stops, in `cmp`, for a comparison that has a plain answer.

**2. The type does not say what the answers are.** The primitives return `-1`, `0` or `1`. `Date` and the `Box` in `docs/TYPES.md` return any number (`-23` in the docs). Code that reads a `cmp` result has to compare it with `0`, as the compiler does:

```c
// `==` and `!=` call equals(). The ordering operators call cmp() and compare
// its result with 0.
static void compileTraitOperator(BinaryNode *b) {
```

and the standard library does for lists, arrays and tuples (`if (order != 0) { return order; }`). A reader can not tell from the type that `cmp` has three answers. A `match` on it can not be checked for covering them all.

**3. It blocks methods that read well.** `a.cmp(b).reverse()` for a descending sort, `a.cmp(b).then(c.cmp(d))` for "by name, then by age", and `a.cmp(b).is_lt()` need a type to hang them on. A bare `i64` can not have them: `impl i64` would put `reverse` on every number.

Other languages with an `Ord` trait return an enum: Rust's [`std::cmp::Ordering`], Swift's `ComparisonResult` and Haskell's `Ordering`.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- An `Ordering` enum in `stdlib/stdlib.krb`, with a few methods.
- `Ord.cmp` returns an `Ordering`.
- Every `Ord` impl in the standard library returns one, and the ordering operators on a struct, a generic parameter, a tuple, a list and an array still work.
- The documentation, tests and editor support that mention `cmp`.

The following is intentionally left out of scope for this proposal:

- `sort` and `sort_by`. They are in the [Collection Methods Proposal]. They would use `Ordering` and are easier to write with it.
- `min`, `max` and `clamp` on `Ord`. They can follow.
- A `PartialOrd` trait. Floats keep the order that [Primitive Impls Proposal] chose: `NaN` sorts below every number and level with `NaN`.
- Ordering for `string` and `bool` ([Q-compare] in the [Strings Proposal]). This proposal does not decide it.

### Implementation Plan

#### Part A: The `Ordering` enum

<!-- [Q-part-a]: #part-a-the-ordering-enum -->

`Ordering` is a plain enum with no type parameters, so it needs only what [Enums Proposal] Part A built. It goes at the end of `stdlib/stdlib.krb`, where `Option` and `Result` are, because a line added earlier moves every stack-trace line in the snapshots.

```kirby
enum Ordering {
    Less,
    Equal,
    Greater,
}
```

Its impls and methods were checked by writing them as an ordinary program on `8fcbf73d`. They run, including `==` and `!=` between two variants and `Display`:

```kirby
impl Display for Ordering {
    fun to_string(self): string = match (self) {
        Ordering::Less => "Less",
        Ordering::Equal => "Equal",
        Ordering::Greater => "Greater",
    };
}

impl Ordering {
    // Swaps `Less` and `Greater`
    pub fun reverse(self): Ordering = match (self) {
        Ordering::Less => Ordering::Greater,
        Ordering::Equal => Ordering::Equal,
        Ordering::Greater => Ordering::Less,
    };

    // `self`, unless it is `Equal`, and then `other`
    pub fun then(self, other: Ordering): Ordering = match (self) {
        Ordering::Equal => other,
        Ordering::Less => self,
        Ordering::Greater => self,
    };
}
```

A plain enum already works with `==`, `!=` and an `Eq` bound with no `impl Eq`, and an `impl Ord` for one is accepted with no `impl Eq` (all run on `8fcbf73d`), so `Ordering` needs only the `Display` above. It also gets `impl Ord for Ordering` with `Less` before `Equal` before `Greater`, and the methods in [Q-methods].

A plain variant is one shared object, so reading `Ordering::Less` allocates nothing (`stdlibVariant` returns `info->shared` for a variant with no values in `src/native.c`). Whether Kirby code that names `Ordering::Less` also reuses that object is not checked here: see [Q-cost].

#### Part B: `cmp` returns an `Ordering`

<!-- [Q-part-b]: #part-b-cmp-returns-an-ordering -->

```diff
 trait Ord: Eq {
-    fun cmp(self, other: Self): i64;
+    fun cmp(self, other: Self): Ordering;
 }
```

The table in `src/operator_traits.h` names the trait and the method (`{TOKEN_LESS, "Ord", "cmp", false}`), not the type, so it does not change. A unit test checks that every row matches `stdlib/stdlib.krb`.

A program that implements `Ord` with `i64` gets the ordinary mismatch error, for example `Expected Ordering, got i64.` The fix is one word per branch. `Reading` above becomes:

```kirby
impl Ord for Reading {
    fun cmp(self, other: Self): Ordering =
        if (self.value < other.value) Ordering::Less
        else if (self.value > other.value) Ordering::Greater
        else Ordering::Equal;
}
```

This can not overflow, and it no longer depends on a number that has no meaning but its sign.

#### Part C: The ordering operators

<!-- [Q-part-c]: #part-c-the-ordering-operators -->

`compileTraitOperator` pushes `0` after the call and compares. That has to change, because an `Ordering` is not a number. How is [Q-compare-compile].

Numbers compared directly, such as `1 < 2` or `a < b` with `a: f64`, do not call `cmp` and do not change. Only a struct, a type parameter, a tuple, a list and an array do. `NaN` is unchanged: direct comparisons with it are `false`, and `cmp` sorts it below every number.

#### Part D: Every `Ord` impl in the standard library

<!-- [Q-part-d]: #part-d-every-ord-impl-in-the-standard-library -->

`stdlib/stdlib.krb` has 22 `impl ... Ord for`: `Date`, `i8` to `i64`, `u8` to `u64`, `f32`, `f64`, `unit`, `[T]`, `[T; N]` and tuples of 1 to 8 items. Each returns an `Ordering`:

```diff
 impl Ord for i8 {
-    fun cmp(self, other: Self): i64 =
-        if (self < other) -1 else if (self > other) 1 else 0;
+    fun cmp(self, other: Self): Ordering =
+        if (self < other) Ordering::Less
+        else if (self > other) Ordering::Greater
+        else Ordering::Equal;
 }
```

`Date.cmp` is rewritten the same way, which also removes its overflow. The list, array and tuple impls change `if (order != 0)` to `if (order != Ordering::Equal)`.

`unit`'s `cmp` is `0` today and becomes `Ordering::Equal`.

#### Part E: Documentation, tests and editor support

<!-- [Q-part-e]: #part-e-documentation-tests-and-editor-support -->

- `docs/TYPES.md`: the `Ord` section and the operator table (`fun cmp(self, other: Self): i64`), and the line that says `cmp` returns `-1`, `0` or `1`.
- `docs/CHANGELOG.md`: a bullet saying `cmp` returns an `Ordering` and how to update an `Ord` impl.
- `book/src/`: the pages that show `cmp` or `Ord`, and a section for `Ordering`.
- `vsc/`: a snippet for `impl Ord`, if there is one.
- Tests: 43 test files call `.cmp(` (27 in `tests/run/primitive_methods`, 4 in `generics`, 3 each in `tuples` and `types`, 2 each in `lists` and `structs`, 1 each in `arrays` and `enums`), and 16 files define their own `fun cmp`. 32 lines in 12 files compare a result with a number, such as `a.cmp(b) == 1`. Those lines are rewritten to compare with `Ordering::Greater`, and the 16 user impls return variants. Snapshots that print `-1`, `0` or `1` will print `Less`, `Equal` or `Greater`. Re-record them with a narrow pattern and read each snapshot.

## Impacts

### Existing Syntax Or Behavior

- **A program that implements `Ord` stops compiling** until `cmp` returns an `Ordering`. Programs that only use `<`, `>`, `<=`, `>=` on numbers, or call `.cmp` and print the result, are affected only in what the printed result looks like. The changelog has precedent for breaking a signature once and making the fix mechanical (`@parse_number` became `@parse_int` and `@parse_float`).
- `a.cmp(b)` printed `-1`, `0` or `1` for numbers. It will print `Less`, `Equal` or `Greater`.
- A program that compares the result of `cmp` with a number (`a.cmp(b) < 0`) stops compiling. `a.cmp(b).is_lt()` and `a < b` replace it.
- The overflow in a subtraction-based `cmp` goes away for `Date`. A user's subtraction-based `cmp` is rejected by the type check, so the mistake can not be made again silently.

### Related Proposals

- [Enums Proposal]: `Ordering` is a plain enum, which is Part A and is built. `unit` having an `Ord` impl stays ([Q-unit-methods]); its `cmp` becomes `Equal`. `Option` and `Result` could later implement `Ord` through `Ordering`.
- [Primitive Impls Proposal] (Closed): gave every number kind `Ord`, and chose `NaN`'s place. This proposal keeps both and changes only the return type. Its text says `cmp` returns `-1`, `0` or `1`; a closed proposal is not edited.
- [Sized Number Types Proposal] (Closed): says "`Ord`'s `cmp` returns an `i64`". Not edited.
- [Generic Types Proposal]: says `cmp` returns an `i64` and that generic ordering goes through `cmp`. Both statements get an update note.
- [Collection Methods Proposal]: `<` and `cmp` on lists and tuples, and the planned `sort`. A `sort_by` takes a `fun (T, T) => Ordering`.
- [Strings Proposal]: `impl Ord for string` ([Q-compare]) would return an `Ordering`.
- [Ranges Proposal]: `contains` uses `cmp` and will compare with `Ordering` variants.
- [Generic Trait Methods Proposal]: a `sort[T: Ord]` example. It does not read a `cmp` result, so it does not change.
- [Result Proposal]: the same kind of change for failures. A failure that can be known in advance returns a `Result`, and a comparison that has three answers returns an `Ordering`.

### Testing Plan

Tests are snapshot tests under `tests/run/`. Each test has one idea and is written as a short program a person might write.

##### NEW: tests/run/ordering/ordering_prints_its_variant.krb

`@println(1.cmp(2))`, `@println(2.cmp(2))` and `@println(3.cmp(2))` print `Less`, `Equal` and `Greater`.

##### NEW: tests/run/ordering/ordering_reverse.krb

`reverse` swaps `Less` and `Greater` and leaves `Equal`.

##### NEW: tests/run/ordering/ordering_then_picks_the_second_when_equal.krb

Two people with the same last name are ordered by first name with `last.cmp(other_last).then(first.cmp(other_first))`.

##### NEW: tests/run/ordering/ordering_match_covers_every_variant.krb

A `match` on an `Ordering` that leaves out `Greater` is an error naming `Ordering::Greater`.

##### NEW: tests/run/ordering/user_ord_impl_returns_ordering.krb

The `Reading` struct above with the corrected `cmp`. `hot > cold` prints `true` and no longer overflows.

##### NEW: tests/run/errors/ord_impl_returns_i64.krb

An `Ord` impl whose `cmp` returns `i64` gives the type mismatch error.

##### NEW: tests/run/ordering/ordering_operators_on_struct_generic_tuple_list_array.krb

`<`, `<=`, `>` and `>=` each give the right answer for a struct, a function with `T: Ord`, a tuple, a list and an array, with the items equal, less and greater, and a list that is the start of another.

##### NEW: tests/run/ordering/ordering_nan_keeps_its_place.krb

`NaN.cmp(1.0)` is `Less`, `NaN.cmp(NaN)` is `Equal`, `1.0.cmp(NaN)` is `Greater`, and `NaN < 1.0` written directly is still `false`.

##### CHANGED: tests/run/primitive_methods/*, generics/*, tuples/*, types/*, lists/*, structs/*, arrays/*, enums/*

The 43 files that call `.cmp(` and the 16 that define `fun cmp` (some are in both). The source changes where it compares with a number or returns one, then the snapshots change from numbers to variant names. Each is read after `--update`.

##### Checks

`just verify` and `just test-with-memcheck`. The unit test that compares `src/operator_traits.h` with `stdlib/stdlib.krb` must still pass.

## Questions

### **Q:** How is `a < b` compiled once `cmp` returns an `Ordering`?

<!-- [Q-compare-compile]: #q-how-is-a--b-compiled-once-cmp-returns-an-ordering -->

**Status:** Open

Today `compileTraitOperator` calls `cmp`, pushes `0` and emits `OP_LESS`, `OP_GREATER`, or those followed by `OP_NOT`. Options: (a) Call a method of `Ordering` on the result, such as `is_lt`, with no new opcode. It reuses the method call the compiler already emits for operators, and an `Ordering` method is ordinary Kirby. (b) Add an opcode that tests the variant of an enum on top of the stack against a `Less`, `Equal` or `Greater` position. Faster and smaller, and a new opcode is a design decision. (c) Compare the result with `Ordering::Less` and `Ordering::Greater` as values, using `Eq`.

(a) is the recommendation, since it adds no opcode. It costs one more call for each comparison through `cmp`, which only generic code, structs, tuples, lists and arrays pay. How much is [Q-cost].

### **Q:** Which methods does `Ordering` have?

<!-- [Q-methods]: #q-which-methods-does-ordering-have -->

**Status:** Open

Rust's list is `reverse`, `then`, `then_with` and the tests `is_eq`, `is_ne`, `is_lt`, `is_gt`, `is_le`, `is_ge`. Options: (a) All of them. `is_lt` and the others are needed by [Q-compare-compile] (a). `then_with` takes a function so the second comparison runs only when needed: `fun (self, fn: fun () => Ordering): Ordering`. (b) Only `reverse`, `then` and the six tests. (c) Only what the operators need.

(a) is the recommendation. They are all one `match` each.

### **Q:** Does `cmp` change in place, or does `Ord` get a new method?

<!-- [Q-migration]: #q-does-cmp-change-in-place-or-does-ord-get-a-new-method -->

**Status:** Open

Options: (a) Change `cmp` in place. One name for one job, and every user `Ord` impl needs one edit. (b) Keep `cmp: i64` and add `compare: Ordering`. Nothing breaks, and the trait has two methods that mean the same, one of which has the problems above. (c) Change in place, and make the type error say what to do.

(a) is the recommendation. The changelog has precedent, and the break is a compile error that points at the line.

### **Q:** What does it cost?

<!-- [Q-cost]: #q-what-does-it-cost -->

**Status:** Open

Not measured. Reading a plain variant from a native allocates nothing, but whether Kirby code that writes `Ordering::Less` does is not checked. A comparison through `cmp` will do one more call under [Q-compare-compile] (a). Before choosing between (a) and (b) there, time a loop of a few million comparisons of a struct, as was done for the `Option` change, and report both.

### **Q:** Should `Ordering` implement `Default`?

<!-- [Q-default]: #q-should-ordering-implement-default -->

**Status:** Open

Rust does not implement it. Options: (a) No. There is no natural default. (b) `Equal`.

(a) is the recommendation.

### **Q:** Where does a plain enum get `Display` from?

<!-- [Q-derived-impls]: #q-where-does-a-plain-enum-get-display-from -->

**Status:** Open

A plain enum gets `==`, `!=`, an `Eq` bound and the `Eq` that `Ord` needs without writing anything, but `@println` is rejected with `Can't print C. An enum needs to implement Display to be printed.` Part A writes `Display` by hand for `Ordering`. Options: (a) Write it by hand for this one enum. (b) Wait for a way to derive it, which is a separate proposal and would help every plain enum.

(a) is the recommendation, since the enum is in the standard library and has three variants.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Operator traits table]: #part-b-cmp-returns-an-ordering

<!-- Questions -->

[Q-compare-compile]: #q-how-is-a--b-compiled-once-cmp-returns-an-ordering
[Q-methods]: #q-which-methods-does-ordering-have
[Q-migration]: #q-does-cmp-change-in-place-or-does-ord-get-a-new-method
[Q-cost]: #q-what-does-it-cost
[Q-default]: #q-should-ordering-implement-default
[Q-derived-impls]: #q-where-does-a-plain-enum-get-display-from
[Q-compare]: ../strings/PROPOSAL.md#q-is-string-ordering-an-operator-rule-or-an-ord-impl
[Q-unit-methods]: ../enums/PROPOSAL.md#q-what-should-units-trait-methods-return

<!-- Related proposals -->

[Enums Proposal]: ../enums/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Sized Number Types Proposal]: ../sized-number-types/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Strings Proposal]: ../strings/PROPOSAL.md
[Ranges Proposal]: ../ranges/PROPOSAL.md
[Generic Trait Methods Proposal]: ../generic-trait-methods/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md

<!-- External -->

[`std::cmp::Ordering`]: https://doc.rust-lang.org/std/cmp/enum.Ordering.html
