---
status: Draft
category: feature
created: 2026-09-18
from_commit: 459ce07d
---

# Proposal: Methods on Built-in Collection Types

This proposal is less settled than most in this repository, and it stays
that way on purpose. The goal isn't `arr.filter(fn)` specifically — it's
figuring out what category lists and arrays (and tuples, and eventually `Set`,
and `Map`/`Dict`) belong to, and what methods they should have. Lists and
arrays already have a first set of methods, built with the same mechanism as
primitive types. Designing more before the open questions are answered would be
guessing. This document is
mostly [Questions] for that reason.

---

## How to read this document

### Living Document

This proposal is a living document while in Draft status. It's an ongoing
process to understand the changes being proposed and what impacts they will
have. That research is largely tracked in the form of [Questions].

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it is
defined in the [Glossary] below.

### Existing vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true
  for the current implementation.
- When the proposal text says Kirby "should" or "will" do something, that is
  after changes presented in this proposal.

### Code & Changes

- Any C code from the language's implementation will be displayed in `c`
  code blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

Lists `[T]` and fixed size arrays `[T; N]` have methods ([PR #178], [PR #184]).
The standard library writes them in Kirby. Most call a native. A method that
needs something of the items is written in Kirby, in an impl block that puts a
bound on the item type ([PR #265]):

```kirby
impl[T] [T] {
    pub fun len(self): i64 = @list_len(self);
}

impl[T: Display] Display for [T] {
    fun to_string(self): string = "[" + self.join(", ") + "]";
}

impl[T: Eq] [T] {
    // Whether an item equals `item`
    pub fun contains(self, item: T): bool = self.index_of(item) >= 0;

    // The index of the first item equal to `item`, or -1
    pub fun index_of(self, item: T): i64 {
        for (var i = 0; i < self.len(); i = i + 1) {
            if (self[i] == item) {
                return i;
            }
        }

        return -1;
    }
}
```

A call such as `xs.push(2)` is resolved at compile time from the static type of
`xs`, into a direct call of a function ([Primitive Impls Proposal]). The
virtual machine's `invoke()` is not involved. A call on a list whose item type
does not meet the block's bound is an error:
`Can't call 'join' on [Cell]: Cell doesn't implement Display, required by T.`

| Type     | Methods                                                                                                                                              |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `[T]`    | `len`, `is_empty`, `push`, `pop`, `insert`, `remove`, `clear`, `copy`, `reverse`, `slice`, `concat`, `filter`, `find`, `map`, `reduce`; `join` (needs `Display`), `contains` and `index_of` (need `Eq`) |
| `[T; N]` | `len`, `copy`, `reverse`, `slice`, `concat`, `to_list`; `join` (needs `Display`) and `contains` (needs `Eq`)                                          |

Both types implement `Display`, `Eq` and `Ord` when their items do:

- `Display` writes `[90, 85, 70]`, the same text `@println` writes, so a list
  can be interpolated and can fill a `T: Display` bound.
- `==` and `!=` compare the items in order with their `Eq`. `[1, 2] == [1, 2]`
  is `true`. An item type without `Eq` is `Can't use '==' on [Cell]: Cell doesn't
  implement Eq.`. A list and an array are never compared with each other.
- `<`, `>`, `<=`, `>=` and `cmp` compare the first items that differ, and a list
  that is the start of another is the lesser.
- A list fills a bound when its items do, however deeply nested, so `[[Cell]]`
  without `Display` is refused.

A program can implement a trait it declares for a list or an array, with bounds
on the item type, as in `impl[T: Display] Describe for [T]` ([PR #266]). It can
not add methods without a trait, and it can not implement a built-in trait. See
the [Primitive Impls Proposal].

A tuple of 1 to 8 items implements `Display`, `Eq` and `Ord` when its items do,
written in `stdlib/stdlib.krb` with one impl per size, as in `impl[A: Eq, B: Eq]
Eq for (A, B)`. So `[(1, 2), (3, 4)].contains((3, 4))` is `true`, and `(1, 9) <
(2, 0)` is `true`. A program can implement a trait it declares for a tuple of one
size, with the same rules as for a list ([PR #268], [Q-tuple-traits]).

What is left:

- `sort`, which needs `Ord`. Arrays also lack `map`, `filter`, `find`, `reduce`
  and `index_of`, which lists have.
- Tuples of 9 or more items have no impls, and no tuple has `Default`
  ([Q-tuple-traits]).
- `string` has no `Ord`, so a tuple or list holding a string can be compared
  with `==` but not with `<` ([Q-compare] in the [Strings Proposal]).
- `Default` for lists and arrays. A static method in a list impl can not be
  called yet ([Default In Place Proposal]).
- The print functions write a list themselves and call each item's `Display`.
  They do not call the list's own `Display`, because that would change the
  bytecode of every program that prints a list ([Print Through Display
  Proposal]).
- An enum with a variant that holds a list or an array has no `==`. The
  compiler's generated equality does not cover a list or an array, and the error
  says the list doesn't implement `Eq`, which has been wrong since [PR #265]
  ([Q-equality-list] in the [Enums Proposal]).
- Methods for `Set` and `Map`, which do not exist. `Map` is designed in the
  [Map Proposal] and `Set` in the [Set Proposal].

### Relationship to other proposals

- [Primitive Impls Proposal] designs the mechanism that lists and arrays use.
- [Generic Types Proposal] matters for `Map[K, V]` and `Set[T]`, which need
  generic type arguments. They work for structs a program declares
  (`Box[f64]`, [PR #169]), and no built-in type other than `[T]` and `[T; N]`
  takes them yet. See [Q-generics-order].
- [Map Proposal] designs `Map[K, V]`, with its operations written as methods (`m.get(key)`, `m.set(key, value)`), over natives or in Kirby, as lists do ([Q-api-shape]). Methods on a built-in collection do not wait for this proposal. It is the sketch of `Map`'s shape that option (b) of [Q-scope-order] asks for.
- [Set Proposal] designs `Set[T]`, with its operations written as methods the same way, and `==` and `contains` on a set follow the answer to [Q-list-equality] (contents, with the elements' `Eq`). It is the sketch of `Set`'s shape that option (b) of [Q-scope-order] asks for.
- [For-Each Proposal] adds `for (item in collection)`. Methods like `filter` and `map` on arrays would be built on the same iteration rule.
- [Ranges Proposal] adds `a..b`. `slice` could take a range ([Ranges Proposal Q-slicing]), and helpers such as `step_by` and `rev` on ranges belong with the other iterator helpers.
- [Tuples Proposal] designs the tuple type this proposal mentions. It writes
  the type `(f64, string)` ([Q-type-spelling]), and gives a tuple a fixed
  size and item types known at compile time, which bears on [Q-category].

## The Changes

Everything below is a candidate direction, not a decision — see
[Questions] for what's actually still open about each.

### Part 1 — Name the category

Introduce **collection type** as a term for this family — lists and arrays
and tuples today; `Set` and `Map`/`Dict` prospectively — distinct from
[Primitive Impls Proposal]'s "primitive type." Whether "collection type" is
even one coherent category, or actually two with different needs, is
[Q-category].

### Part 2 — The static mechanism (built for lists and arrays)

A list or array impl declares type parameters, and the checker matches them
against the receiver, so `[i64]` and `[string]` share one method body. Tuples
use the same mechanism with one impl per size ([Q-tuple-traits]). `Set` and
`Map` have no subtyping either, so it may fit them, but they would need generic
built-in types first.

### Part 3 — Generic methods

A method written in Kirby that needs something of the items, such as `join`
calling `to_string`, is generic code calling a method on a value that may be a
number or a string. That works, by a lookup when the call runs ([Generic Types
Proposal] 4.7), and `join`, `contains` and `index_of` are written this way
([PR #265]). Monomorphization ([Generic Types Proposal] Part 5) makes the call
direct. See [Q-generics-order].

### Part 4 — Explicitly out of scope

This proposal does not design tuples, `Set`, or `Map`/`Dict` themselves —
none of them exist yet. `Map` is designed in the [Map Proposal] and `Set` in the
[Set Proposal]. It only tries to scope the _mechanism_ question, so
that whichever of them get built later — and arrays, which already
exist — have somewhere to attach methods to.

## Questions

### **Q:** Is "collection type" one category, or two?

<!-- [Q-category]: #q-is-collection-type-one-category-or-two -->

**Status:** Open

Arrays, `Set`, and `Map`/`Dict` are all dynamically sized and mutable.
A tuple is fixed-size and its item types are
known at compile time (`(f64, string)` and `(f64, f64)` would be
different concrete types) — closer in shape to a primitive than to an
array. Lumping all four together as "collection types" may be grouping two
different problems under one name.

Options: (a) one category, one mechanism, accepting that it has to handle
both the fixed-shape and dynamically-sized cases; (b) two categories —
tuples follow [Primitive Impls Proposal]'s path since they're closed and
statically known, arrays/`Set`/`Map` follow whatever this proposal lands
on. (b) is more honest about the actual differences but means committing to
two mechanisms instead of one.

Arrays have a third shape in them: `[T]` is a growable list, and `[T; n]` is a
fixed size array with one item type (see the [Lists Proposal]). A fixed size array sits between the two groups: its size is fixed
like a tuple's, but every item has the same type, like a list's.

### **Q:** Do arrays actually fit the static/mangled mechanism?

<!-- [Q-static-fit]: #q-do-arrays-actually-fit-the-staticmangled-mechanism -->

**Status:** Answered

The question was whether one named function can serve a method on `[T]` for
every `T`.

#### Answer

Yes. [PR #178] built methods on `[T]` and `[T; N]` this way. Each method is
compiled once, and the checker substitutes the item type, and the array length,
at each call.

### **Q:** Are `TYPE_SYSTEM_RFC.md` and "Phase 4b" something to reconcile with first?

<!-- [Q-rfc]: #q-are-type_system_rfcmd-and-phase-4b-something-to-reconcile-with-first -->

**Status:** Answered

A code comment on an unmerged branch, `initial-primitive-traits`, referred to a
`TYPE_SYSTEM_RFC.md` that is in neither repository.

#### Answer

No. That branch was not the one that was built. [PR #178] built primitive,
list and array impls without it.

### **Q:** Does this wait on generics, or ship an untyped version first?

<!-- [Q-generics-order]: #q-does-this-wait-on-generics-or-ship-an-untyped-version-first -->

**Status:** Answered

Arrays are typed by their items: `[i64]` is an array of `i64`. The array
natives are typed through generic parameters in their signatures, which only
native signatures can use: `@list_push` is `fun ([T], T) => unit`. A lambda
passed to a generic native gets its parameter types from earlier arguments,
which is what a typed `filter` or `map` needs. So a native such as `@arr_map`
could be typed as `fun ([T], fun (T) => U) => [U]` today. User code can
declare generic functions and methods ([PR #169]), and a type parameter can
have trait bounds ([PR #176]), so a generic body can compare, add or call
the methods of its bound. A number or string could not fill a bounded
parameter when this was written, even though the standard library implements
traits for them ([PR #178]). It can now ([Generic Types Proposal] 4.7).

Options: (a) wait for trait bounds ([Generic Types Proposal], Part 4), so
collection methods can be written in Kirby and typed from the start; (b) ship them as
typed natives first, the way `@list_push` and `@list_contains` already work, and
turn them into methods later. (b) unblocks this sooner but means a second
pass later to move them; (a) avoids that second pass but is blocked on a
proposal with its own open questions.

#### Answer

(a): wait. Trait bounds are built, but a method such as `join` calls `to_string`
on each item, and for a number or string that is a call on a primitive inside
generic code. Primitives have their impls ([Primitive Impls Proposal]).
Generic code can call them once each copy of it knows its type, which is
monomorphization ([Generic Types Proposal] Part 5). The order is in the
[roadmap](../../ROADMAP.md): monomorphization is built before this proposal.

#### Update (2026-12-08)

The reason for waiting has gone. A call on a number or string in generic code now
works without monomorphization, by a lookup when the call runs ([Generic Types
Proposal] 4.7). The answer above chose (a) to avoid that lookup. Whether to keep
the order, or build the methods first and let monomorphization make their calls
direct later, is not decided.

#### Update (2026-12-13)

`index_of` returns `Option[i64]` and not `-1` for no match, and `contains` is `self.index_of(item).is_some()`. A `-1` is a number a program can use without checking, and `v[v.index_of(x) + 1]` prints a wrong item with no error. The code block above shows the method as it was built. The change, and `pop`, `get`, `first` and `last`, are in the [Result Proposal] (Parts B and E).

#### Update (2026-12-12)

The methods were built first. `join`, `contains` and `index_of` on lists and arrays
are written in Kirby and find the items' methods by the lookup when they run
([PR #265]). Monomorphization will make those calls direct. It is no longer a
reason to hold back the other methods on lists and arrays. The answer above, to
wait, is replaced by this for them. `Map` and `Set` need generic built-in types
first, so what they wait for is not decided here.

### **Q:** Should this start from arrays alone, or wait until tuples/`Set`/`Map` are at least sketched?

<!-- [Q-scope-order]: #q-should-this-start-from-arrays-alone-or-wait-until-tuplessetmap-are-at-least-sketched -->

**Status:** Open

Designing the mechanism against arrays alone risks shaping it around
arrays' particular quirks (no keys, single element type, index-based
access) in ways that don't generalize to `Map` (two type parameters, no
inherent ordering) or `Set` (no duplicate/indexing semantics at all).

Options: (a) design and ship for arrays now, adjust the mechanism later if
`Set`/`Map` don't fit it; (b) at least sketch `Set` and `Map`'s shape
(without fully designing them) before committing to a mechanism, so the
mechanism is checked against more than one case up front. (a) makes
progress now on the type that already exists; (b) costs more up front but
lowers the odds of a mechanism that has to be reworked for the second
collection type that uses it.

### **Q:** Can a list or array impl require something of its item type?

[Q-list-bounds]: #q-can-a-list-or-array-impl-require-something-of-its-item-type

**Status:** Answered

`impl[T: Eq] Eq for [T]` is the error `A list or array impl's parameters can't have bounds.`, and `impl Eq for [i64]` is rejected too. One impl covers every list, so `Eq`, `Ord` and `Display` for lists can not use the items' methods. Rust writes `impl<T: PartialEq> PartialEq for Vec<T>`, and Swift calls this [conditional conformance].

Options: (a) allow bounds on these parameters. (b) leave lists without these traits. (a) was of little use for `[i64]` or `[string]` while primitives could not fill bounds. They can now ([Generic Types Proposal] 4.7).

#### Answer

(a). Bounds will be allowed, built after monomorphization ([Generic Types Proposal] Part 5).

Update (2026-12-08): the reason given for the timing was that a list of numbers could not meet a bound. It can now, so the timing is open again, together with [Q-generics-order].

Update (2026-12-12): built in [PR #265], before monomorphization. The parameters of a
list or array impl, and of a trait impl for one, can have bounds
(`impl[T: Display] [T]`, `impl[T: Eq] Eq for [T]`). The impl records its
parameters. A list fills a bound when an impl exists and its item type meets
that impl's own bounds, checked through every level of nesting. A trait with a
supertrait needs the supertrait's impl for the same lists, so
`impl[T: Ord] Ord for [T]` is met by `impl[T: Eq] Eq for [T]`. A program can write
such impls for its own traits ([PR #266]), and an array impl may declare
`const N` there.

### **Q:** Should `==` and `contains` on lists use the item type's `Eq`?

[Q-list-equality]: #q-should--and-contains-on-lists-use-the-item-types-eq

**Status:** Answered

`==` on two lists or arrays compares identity, so `[1] == [1]` is `false`. `contains` compares items the same way, so a list of structs does not find an equal struct, even with `impl Eq`. Rust compares contents with the item's equality.

Options: (a) write `contains` and `equals` in Kirby under `impl[T: Eq]`, which needs [Q-list-bounds] and monomorphization, and decide whether `==` compares contents. (b) the C code calls the program's `equals`, which means a native calling Kirby code. (c) keep identity.

#### Answer

`==` and `contains` will compare contents, as in Rust, and item types without
`Eq` will be rejected. This is option (a), built after [Q-list-bounds].

Update (2026-12-12): built in [PR #265], and it changed what a program does:

- `[1, 2] == [1, 2]` is `true`. It was `false`.
- `contains` and `index_of` use the item's `Eq`, so a list of structs with
  `impl Eq` finds an equal struct.
- A list of items without `Eq` is an error in both: `Can't use '==' on [Cell]:
  Cell doesn't implement Eq.` and `Can't call 'contains' on [Cell]: Cell doesn't
  implement Eq, required by T.`
- `<`, `>`, `<=`, `>=` and `cmp` work the same way with `Ord`. (Update (2026-12-13): the [Ordering Proposal] makes `cmp` return an `Ordering`. A planned `sort_by` takes a `fun (T, T) => Ordering`.)
- A tuple that holds a list or an array can be compared.
- A list of tuples could not use `==`, `contains` or `index_of` until a tuple
  implemented `Eq` ([Q-tuple-traits]).

### **Q:** Should a tuple implement `Eq`, `Ord` and `Display`?

[Q-tuple-traits]: #q-should-a-tuple-implement-eq-ord-and-display

**Status:** Answered

A tuple implements no trait ([Tuples Proposal] [Q-printing]). `==` on two tuples
compares the items, and the compiler checks each item's `Eq` itself. Since lists
compare their items through `Eq` ([PR #265]), a list of tuples has no
`contains`, `index_of` or `==`:

```kirby
fun main(): unit {
    let points: [(i64, i64)] = [(1, 2), (3, 4)];
    @println(points.contains((3, 4)));
}
```

```
[line 3] Error at 'contains': Can't call 'contains' on [(i64, i64)]: (i64, i64) doesn't implement Eq, required by T.
```

Before [PR #265] this printed `false`, because two tuples that were written
separately are two objects. A tuple also can not fill a bound such as `T: Eq`,
and can not be interpolated.

Rust implements `Eq`, `Ord` and `Default` for tuples of up to 12 items, and no
`Display`. A tuple can not be the target of an `impl` in Kirby today
(`Expect struct or primitive type name after 'for'`).

Options: (a) the standard library writes the impls, one per size up to a limit.
That needs an impl target for a tuple, an owner name for each size, and a branch
in the VM, as for lists. (b) the compiler gives every tuple the trait when all
its items have it, as it does for `==` on a tuple and for the equality of an
enum. (c) keep tuples without traits and compare the items by hand.

#### Answer

The standard library writes the impls, one per size, in `stdlib/stdlib.krb`.
This is option (a). `Display`, `Eq` and `Ord` come first, and `Default` is left
out as it is for lists. The limit is 8 items. Rust's 12 has no recorded reason:
it came from a macro written in 2013 for getter methods, and the trait impls
were added to the same macro. Another size is one more impl block per trait, so
the limit can be raised without changing a program that compiles.

Update (2026-12-12): built in [PR #268]. What a program sees:

- An impl for a tuple has one type parameter for each item, in order: `impl[A:
  Eq, B: Eq] Eq for (A, B)`, and `impl[A: Eq] Eq for (A,)` for one item. The
  items have to be distinct parameters. A tuple that names a type, such as `(A,
  i64)`, repeats a parameter, or has more than 8 items is an error.
- Each size has its own owner name, `tuple1` to `tuple8`, and the VM picks it
  from the number of items of the tuple a method is called on.
- `(1, "a").to_string()` and `$"{pair}"` give `(1, a)`. A tuple can fill a
  `T: Display`, `T: Eq` or `T: Ord` bound, and be an item of a list or array
  that needs them. It was an error before.
- A tuple with an item that has no impl is an error that names the item: `Can't
  use '<' on (i64, Cell): Cell doesn't implement Ord.`
- `<`, `>`, `<=` and `>=` work on tuples. `==` on a tuple still compares the
  items in the compiler, and does not call the tuple's `Eq` impl.
- A program can implement a trait it declares for a tuple, as in `impl[A:
  Display, B: Display] Describe for (A, B)`, and can not add methods without a
  trait or implement a built-in trait, as for lists.
- The print functions write a tuple themselves, as they do a list, so their
  bytecode is unchanged.
- A tuple of 9 or more items has no methods. The error is `Can't access
  '.to_string' on a (...)`.

## Glossary

These are both technical and non technical terms used throughout the
proposal.

- **Changes**: Changes refer the proposed changes in this document
- **Collection type**: a term this proposal introduces for Kirby's
  built-in, dynamically-sized aggregate types — arrays (`[T]`) today, `Set` and
  `Map`/`Dict` prospectively. Distinct from a **primitive type**
  ([Primitive Impls Proposal]'s term for `unit`, `bool`, `string` and the number kinds: fixed
  shape, no fields, resolved statically) and from a user-defined **struct**.
  Whether tuples belong in this category or with primitives is
  [Q-category].
- **Bound**: a trait that a type parameter has to implement, `[T: Display]`.
- **Static/mangled resolution**: resolving a method call to a specific
  function at compile time, by rewriting (mangling) the call into a direct
  reference to a generated function name, rather than looking the method up
  in a runtime table. This is how [Primitive Impls Proposal] resolves calls
  like `x.to_string()` for `f64`.
- **Dynamic dispatch**: resolving a method call at runtime, by looking the
  method name up in the receiver's method table. This is how `invoke()`
  already resolves method calls on struct instances.
- **Receiver**: the value a method is called on — the `x` in `x.method()`.

**Related:** the [Mut Proposal] would make `push`, `pop`, `insert`, `remove` and `clear` take `mut self`, and `copy`, `reverse`, `slice` and `concat` return `mut [T]`. A method added here says which of the two it is.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Problem Statement]: #problem-statement

<!-- Proposals -->

[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Q-list-bounds]: #q-can-a-list-or-array-impl-require-something-of-its-item-type
[Q-list-equality]: #q-should--and-contains-on-lists-use-the-item-types-eq
[PR #178]: https://github.com/kirbylang/kirbylang/pull/178
[PR #184]: https://github.com/kirbylang/kirbylang/pull/184
[PR #265]: https://github.com/kirbylang/kirbylang/pull/265
[PR #266]: https://github.com/kirbylang/kirbylang/pull/266
[PR #268]: https://github.com/kirbylang/kirbylang/pull/268
[conditional conformance]: https://swift.org/blog/conditional-conformance/
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Tuples Proposal]: ../tuples/PROPOSAL.md
[Q-printing]: ../tuples/PROPOSAL.md#q-how-does-a-tuple-become-text
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
[Enums Proposal]: ../enums/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md
[Ordering Proposal]: ../ordering/PROPOSAL.md
[Strings Proposal]: ../strings/PROPOSAL.md
[Q-compare]: ../strings/PROPOSAL.md#q-is-string-ordering-an-operator-rule-or-an-ord-impl
[Print Through Display Proposal]: ../print-through-display/PROPOSAL.md
[Q-equality-list]: ../enums/PROPOSAL.md#q-should-a-variant-that-holds-a-list-or-an-array-be-comparable
[Map Proposal]: ../map/PROPOSAL.md
[Set Proposal]: ../set/PROPOSAL.md
[For-Each Proposal]: ../for-each/PROPOSAL.md
[Ranges Proposal]: ../ranges/PROPOSAL.md
[Ranges Proposal Q-slicing]: ../ranges/PROPOSAL.md#q-can-a-range-slice-a-list
[Lists Proposal]: ../lists/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md

<!-- External -->

[Issue #70]: https://github.com/kirbylang/kirbylang/issues/70

<!-- Other proposals' questions -->

[Q-type-spelling]: ../tuples/PROPOSAL.md#q-is-a-tuple-type-written-a-b-or-tuplea-b
[Q-api-shape]: ../map/PROPOSAL.md#q-are-the-operations-natives-or-methods

<!-- Questions -->

[Q-category]: #q-is-collection-type-one-category-or-two
[Q-static-fit]: #q-do-arrays-actually-fit-the-staticmangled-mechanism
[Q-rfc]: #q-are-type_system_rfcmd-and-phase-4b-something-to-reconcile-with-first
[Q-generics-order]: #q-does-this-wait-on-generics-or-ship-an-untyped-version-first
[Q-scope-order]: #q-should-this-start-from-arrays-alone-or-wait-until-tuplessetmap-are-at-least-sketched
[PR #169]: https://github.com/kirbylang/kirbylang/pull/169
[PR #176]: https://github.com/kirbylang/kirbylang/pull/176
