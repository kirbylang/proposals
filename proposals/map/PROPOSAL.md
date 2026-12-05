---
status: Draft
category: feature
created: 2026-10-24
from_commit: ee4518c2
---

# Proposal: Map

This proposal adds a map to Kirby: a collection that stores values under keys and finds one by its key without looking at the rest. `Map[string, f64]` holds numbers by name. It is built from [Issue #70], which sketches a brace literal, a few natives, and a `Hash` trait for keys. This proposal turns that sketch into a design, lists what has to be decided, and orders the work so the parts that need no other proposal can ship first. It was checked against the implementation again after tuples, destructuring and the standard library's list methods landed. A hash map written in Kirby, using a `Hash` trait, already runs for struct keys, which changes where the map can live ([Q-where]).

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

Kirby has one collection, the array. To find something in an array by name, a program keeps two arrays side by side and loops through the first:

```kirby
let keys: [string] = ["a", "b", "c"];
let values: [f64] = [1, 2, 3];

fun lookup(key: string): f64 {
  for (var i = 0; i < @list_len(keys); i = i + 1) {
    if (keys[i] == key) {
      return values[i];
    }
  }

  0
}
```

Every lookup visits the keys one by one, and nothing keeps the two arrays the same length. Data keyed by name is common: the members of a JSON object, a word count, a table of settings, a cache. Without a map each of those is a hand-written search.

[Issue #70] is open, has no assignee, and is labeled `needs-proposal`. It asks for:

- A map literal in braces, with a type annotation like `Map[string, f64]`
- Natives `@map_get`, `@map_set`, `@map_remove` and `@map_contains`
- Keys that are not limited to built-in types, using a new `Hash` trait with a `hash` method

It says the syntax "is not set in stone" and raises two questions: the parser can not tell `{}` is a map until it reaches a `:`, and the type may be called `Map` or `Dict`.

The [Collection Methods Proposal] mentions `Map`/`Dict` but states that it "does not design tuples, `Set`, or `Map`/`Dict` themselves." No other proposal does.

A hash map written in Kirby, with buckets of entries and a `Hash` trait, was tried against `from_commit` and printed the right count for struct keys (`Id { n: 1 }` set twice and `Id { n: 5 }` once gave `2`). Two limits showed up. A primitive key fails: `i64 implements Hash, but a primitive can't be used with a bound yet, required by Map.` The [Generic Types Proposal] removes that limit in Part 5 (monomorphization). And an `impl` on a generic struct takes its parameters from the struct (`impl Map[K, V]`, not `impl[K: Hash, V] Map[K, V]`).

Four things about the current implementation shape the design. Each was verified against a build of `from_commit`:

- **The VM's table only has string keys.** `Table` in `src/hashtable.h` is built from entries of `ObjString *key` and a `Value`. It backs globals, struct fields and methods. It can not be reused for keys that are numbers or structs without changing.
- **`{` already has two meanings.** The parse rule table has `[TOKEN_LEFT_BRACE] = {blockExpr, struct_, PREC_CALL}`: a `{` that starts an expression is a block, and a `{` after a name starts a struct initializer. `let e = {};` prints `nil` (an empty block) and `{ 1 }` gives `1`. `{ "a": 1 };` is a parse error today: `Expect ';' after expression.`
- **Generic arguments work for structs a program declares, not for built-in types.** `struct Box[T]` and `Box[string]` work ([PR #169]), but `Map` is not declared yet, so `let m: Map[string, i64] = nil;` fails with `Unknown type.` Native signatures can use a placeholder (`native fun @list_push[T](list: [T], item: T): unit;` in `stdlib/stdlib.krb`), so a native that takes a map has a signature to follow.
- **The standard library already wraps natives in methods written in Kirby.** `impl[T] [T]` in `stdlib/stdlib.krb` has `pub fun push(self, item: T): unit = @list_push(self, item);` and also `filter`, `map` and `reduce`, which are plain Kirby loops that call a function value. So a method on a built-in collection is possible today, and Kirby code can do work that a C native would otherwise have to call back for.
- **`Option` does not exist yet.** `let o: Option[i64] = nil;` fails with `Unknown type.` `??` works on `nil` (`nil ?? 2` is `2`). The signatures below that return `Option[V]` depend on the [Enums Proposal] Part C, as the [Roadmap] already says.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A `Map[K, V]` type
- How a map is created and read, and the natives or methods that work on it
- Which types can be keys, and how a key is compared and hashed
- The order a map's entries are walked in
- Building the parts in an order where each can ship without the next

The following is intentionally left out of scope for this proposal:

- `Set`. It is a map with no values, and the [Set Proposal] designs it on top of this one.
- Maps sorted by key
- Methods like `filter` and `map` on a map. See the [Collection Methods Proposal].
- Merging, copying and comparing whole maps
- A fixed size map

### Part A: The type and its operations

```kirby
let ages: Map[string, i64] = Map.new();

ages.set("alice", 30);
ages.set("bob", 25);

@println(ages.len());                 // 2
@println(ages.contains("carol"));     // false
```

- `Map[K, V]` is a type with two type parameters. It is compared by its parameters, like an array is compared by its item type. The name `Map` is [Q-name].
- A map is a heap object, like an array. Assigning it to another variable shares it, and changes show through both.
- `Map.new()` creates an empty map. The element types come from the annotation or the first use.
- The operations are in the table below. Lists give each one a method that calls a native (`ages.len()` calls `@list_len`). The same shape is proposed here, and whether the natives or the methods are the public face is [Q-api-shape]. If the map is written in Kirby ([Q-where]) there are no natives under the methods.

| Operation               | Native                      | Method              | Signature              |
| ----------------------- | --------------------------- | ------------------- | ---------------------- |
| Add or replace an entry | `@map_set(map, key, value)` | `m.set(key, value)` | `fun (K, V) => unit`   |
| Read an entry           | `@map_get(map, key)`        | `m.get(key)`        | `fun (K) => Option[V]` |
| Remove an entry         | `@map_remove(map, key)`     | `m.remove(key)`     | `fun (K) => Option[V]` |
| Is there an entry       | `@map_contains(map, key)`   | `m.contains(key)`   | `fun (K) => bool`      |
| How many entries        | `@map_len(map)`             | `m.len()`           | `fun () => i64`        |
| All keys, in order      | `@map_keys(map)`            | `m.keys()`          | `fun () => [K]`        |
| All values, in order    | `@map_values(map)`          | `m.values()`        | `fun () => [V]`        |

`get` and `remove` return an `Option[V]` because a missing key is a normal answer. `Option` is not built (see the Problem Statement), so these two wait for it. The other operations do not. `m[key]` as a shorthand is [Q-index-syntax].

### Part B: A literal

Following the issue:

```kirby
let ages: Map[string, i64] = { "alice": 30, "bob": 25 };
```

The parser sees `{`, parses an expression, and finds `:` instead of `;` or `}`. That is enough to know it is a map, since a block never has a bare `:` after its first expression. An empty `{}` is already an empty block and stays one. See [Q-literal-syntax] and [Q-empty-map].

### Part C: Keys

A key must be comparable and hashable. A key type should be one of:

- `string`, `bool` and the number kinds. The VM hashes these itself.
- A struct or enum that implements `Eq` (already built in) and a new `Hash` trait.

```kirby
trait Hash: Eq {
  fun hash(self): i64;
}
```

`Hash: Eq` uses the same supertrait form as `trait Ord: Eq` in `stdlib/stdlib.krb`, so a type that is hashable is also comparable, and a map can call `equals` on two keys with the same hash. The standard library would add `impl Hash for` each of `string`, `bool` and the number kinds, as it does for `Eq`. A bound on a primitive is not accepted by the checker yet, so those impls can not be used as a map's key bound until monomorphization lands.

The issue writes `hash` as returning an `f64`. Whole numbers default to `i64` now (CHANGELOG), and a hash is a whole number, so this proposal writes `i64`. Two keys that are `equals` must give the same hash. This is a rule a program must follow, not something the checker can verify.

A float key has an edge case: `NaN` is not equal to itself. See [Q-key-types].

### Part D: Order

A map should walk its entries in the order they were first added. Replacing the value of an existing key keeps its place. Removing a key and adding it again puts it last. See [Q-order].

### Part E: Looping over a map

A `for` loop over a map is [For-Each Proposal] and [Iterator Trait Proposal] business: a map yields `(K, V)` pairs. Tuples and tuple patterns are built, so `let (key, value) = pair;` works today, and a loop head that takes a pattern is [For-Each Proposal] [Q-pattern]. Until loops land, `m.keys()` gives a list to loop over.

### Implementation Plan

This plan is preliminary. It names the parts of the code that are expected to change so the size of the work is visible.

The first step depends on [Q-where]. The two ways to build it are below.

#### Part 1: Where the map is stored

Way 1, a runtime object in C:

- A new object kind, `ObjMap`, in `src/object.h`, next to `ObjString` and the list object. It stores its entries in insertion order (see [Q-order]) with an index for finding a key.
- The index needs a hash table keyed by a `Value`, not an `ObjString *`. The existing `Table` is not changed, because globals and fields rely on it. A second table type in `src/hashtable.c` or a new file is expected.
- The garbage collector in `src/gc.c` visits keys and values. `@print`, `@println` and `@typeof` each get a case.
- Keys that are `string`, `bool` or numbers are hashed and compared in C. Struct keys are Part 2.

Way 2, a struct in the standard library:

- `struct Map[K: Hash, V]` and `impl Map[K, V]` in `stdlib/stdlib.krb`, with a list of buckets and entries, as in the trial described in the Problem Statement. It needs no new object kind, no GC code and no natives. Struct keys, ordering and `Eq` on keys all come from Kirby code.
- It is slower than a table in C, because every step is a bytecode instruction.
- It can not take a `string` or number key until a bound on a primitive is accepted (monomorphization), so it waits for that.
- Printing a `Map` and the map literal still need the compiler's help (Parts 3 and 4).

#### Part 2: Struct keys

- With Way 2 this part needs nothing more: the map calls `key.hash()` and `key.equals(other)` itself.
- With Way 1, hashing a struct key means running the key's Kirby `hash` method from inside a native. A native in C receives its arguments and returns a value, and `interpretFunction`/`interpret` in `src/vm.h` start a run from outside. Nothing in `src/native.c` calls back into Kirby code today, so a native that does it is new ground.
- There is a precedent for avoiding it. A comment in `src/native.c` says a value whose type implements `Display` "arrives already converted: the compiler calls its to_string() first" (`emitDisplayToString` in `src/compiler.c`). The compiler could do the same for a map call with a struct key: call `key.hash()` itself and pass the number to the native as an extra argument. Comparing two struct keys with `Eq` has the same problem and the same answer is less clear, since the native needs to call `equals` on each candidate. The methods in Way 1 are a place to do it: `pub fun set(self, key: K, value: V)` can call `key.hash()` in Kirby and then a native, the way `pub fun filter` already calls a function value.
- This is the hardest part of Way 1 and is why [Q-key-types] suggests leaving struct keys for later.

#### Part 3: Type checker

- `Map[K, V]` as a type. With Way 1, and the native signatures above. With Way 2 it is a struct and is a type already once declared. Depends on the [Enums Proposal] (`Option`) for `get` and `remove`. Type parameters and trait bounds are built ([Generic Types Proposal], Parts 3 and 4).
- A key type is checked against the rule in Part C.

#### Part 4: Parser

- The map literal rule from Part B, in `blockExpr` or its caller in `src/parser.c`. Parse an expression, then look at the next token.

#### Part 5: Docs and tooling

- `docs/TYPES.md`, the changelog, VS Code grammar and hover for the natives.

## Impacts

### Existing Syntax Or Behavior

- `{ expression: expression }` is a parse error today (`Expect ';' after expression.`) and becomes a map. A block never has that shape.
- `Map` becomes a type name. A program with a struct called `Map` would clash (nothing in this repository has one).
- Natives starting with `@map` are new.

### Related Proposals

- [Lists Proposal] — closed. The list natives this proposal copies the style of are `@list_push` and `@list_len`, renamed from `@arrPush` and `@arrLen`. The `@map*` names do not change.
- [Generic Types Proposal] — `Map[K, V]` needs generic arguments on a built-in type, or a struct in the standard library (Way 2 of Part 1). Type parameters (Part 3) and trait bounds (Part 4) are built ([PR #169], [PR #176]). A string or number key waits for monomorphization (Part 5), which lifts the limit on bounds with primitives.
- [Generic Traits Proposal] — `Hash` is a plain trait and needs nothing from it. A generic `Hash` impl on a generic type (a hashable `(K, V)` pair) would.
- [Enums Proposal] — `get` and `remove` return an `Option[V]`, which is Part C there.
- [Primitive Impls Proposal] — closed. It is why `impl[T] [T]` can hold methods for a built-in collection, and the model for `Hash` impls on `string`, `bool` and numbers.
- [Set Proposal] — a set is a map with no values. It reuses this proposal's storage ([Q-where]), keys ([Q-key-types]), order ([Q-order]) and the `Hash` trait, so those answers decide it too. Its literal `| 1, 2, 3 |` starts with a different token than a map's `{`.
- [Collection Methods Proposal] — whether the operations are methods ([Q-api-shape]), and its question about whether to wait for `Set` and `Map` ([Q-scope-order]). This proposal is the sketch of `Map`'s shape that its option (b) asks for.
- [For-Each Proposal] and [Iterator Trait Proposal] — looping over a map gives key and value pairs, as the table in the iterator proposal says.
- [Tuples Proposal] and [Destructuring Proposal] — both closed. A pair of key and value is a tuple, and `let (key, value) = pair;` works today. A loop head that takes the pattern is [For-Each Proposal] [Q-pattern].
- [Pattern Matching Proposal] — matching on the result of `@map_get`.
- [Result Proposal] — none of the map operations fail for outside reasons, so nothing here returns a `Result`.
- [Trait Types Proposal] — a map of `string` to a trait type (`Map[string, Shape]`) is how an open set of values is stored by name.
- [Top-Level Declarations Proposal] — a map literal builds data, and would count as a comptime value when its keys and values do.
- [Mut Proposal] — `insert` and `remove` on a map would take `mut self`, as `push` does on a list. Methods such as `get` stay `self`.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

A test is an `.argv` file: the arguments for `krb`, one per line. The program it runs is the file of the same name without `.argv`, written `$file` in the arguments. Language tests go in `tests/run/` and run with `run` and `$file`. See `tests/README.md` in kirbylang.

##### NEW: tests/run/maps/map_set_get.krb

```kirby
let ages: Map[string, i64] = Map.new();

ages.set("alice", 30);
ages.set("bob", 25);
ages.set("alice", 31);

@println(ages.len());
@println(ages.get("alice") ?? 0);
@println(ages.get("carol") ?? 0);
@println(ages.contains("bob"));
```

###### Expected Outcome

Prints `2`, `31`, `0`, `true`. The two `get` lines need `Option`. Before it exists, the test leaves them out. The written form of the call follows [Q-api-shape].

##### NEW: tests/run/maps/map_order.krb

A map is filled with keys `c`, `a`, `b`, then `a` is removed and added again.

###### Expected Outcome

`m.keys()` gives `["c", "b", "a"]`.

##### NEW: tests/run/maps/map_literal.krb

```kirby
let m: Map[string, i64] = { "x": 1, "y": 2 };

@println(@map_len(m));
```

###### Expected Outcome

Prints `2`.

##### NEW: tests/run/errors/map_key_type_wrong.krb

A `Map[string, i64]` is set with a number key.

###### Expected Outcome

Does not compile. The error says the key must be a `string`.

##### NEW: tests/run/maps/map_struct_key.krb

A `Map[Id, string]` where `Id` has `impl Eq` and `impl Hash`. Two `Id { n: 1 }` values are set, and an `Id { n: 5 }` once.

###### Expected Outcome

`m.len()` prints `2`.

##### NEW: tests/run/errors/map_key_not_hashable.krb

A `Map[Point, i64]` where `Point` has no `Hash` impl.

###### Expected Outcome

Does not compile. The error says `Point` needs `Hash`.

## Questions

### **Q:** Is the map a runtime object in C or a struct in the standard library?

<!-- [Q-where]: #q-is-the-map-a-runtime-object-in-c-or-a-struct-in-the-standard-library -->

**Status:** Open

Options: (a) A runtime object in C (Way 1 of Part 1). Fast, and a `string` key can ship before generics are finished. Struct keys need a way to run Kirby code from a native, or the compiler's help (Part 2). (b) A struct in the standard library written in Kirby (Way 2). It needs no C, no new GC code and handles struct keys with no extra work, and a trial of it ran. It is slower, and it can not take a `string` or number key until monomorphization lifts the bound limit. (c) Both: a C object for `string` and number keys, and a Kirby struct for struct keys. Two types behind one name is harder to explain and test.

The issue sketches natives, which points at (a). The trial points at (b) being much less work for the hardest part (struct keys). (b) is a tentative recommendation, since speed is the cost and nothing here measures it. A benchmark of the trial against a C table would settle that.

### **Q:** Is the type called `Map` or `Dict`?

<!-- [Q-name]: #q-is-the-type-called-map-or-dict -->

**Status:** Open

Both are used in other languages. Rust, Java and Go call it a map; Python calls it a dict. Kirby's other names are Rust-like (`struct`, `impl`, `trait`, `Option`, `Result`), and the [Collection Methods Proposal] uses `Map`/`Dict` for both. This proposal writes `Map` throughout. The name is easy to change.

### **Q:** Are the operations natives or methods?

<!-- [Q-api-shape]: #q-are-the-operations-natives-or-methods -->

**Status:** Open

Options: (a) Natives only, as in the issue (`@map_get(m, k)`). (b) Methods only (`m.get(k)`). Reads better and chains. Methods on a built-in collection are built: `impl[T] [T]` has `push`, `filter`, `map` and `reduce`. (c) Methods as the public face, with natives under them when the map is in C. This is what lists do now: `pub fun push(self, item: T): unit = @list_push(self, item);`.

This answer changed from the first draft, which assumed methods had to wait for the [Collection Methods Proposal]. They no longer need to. (c) is the recommendation: it matches lists. If [Q-where] picks a Kirby struct, the natives disappear and the answer is (b). The issue's `@map*` names would then not be added.

### **Q:** Is there an index syntax?

<!-- [Q-index-syntax]: #q-is-there-an-index-syntax -->

**Status:** Open

`m[key]` is how arrays are read and written. Options: (a) None. `@map_get` and `@map_set` only. (b) `m[key] = value` sets, and `m[key]` reads and returns an `Option[V]`. (c) `m[key]` returns `V` and stops the program if the key is missing, as an array does for an index out of bounds.

(b) gives a short form without a hidden stop. (c) is what an array reader would expect, and a missing key in a map is not a mistake in the way a bad array index is.

### **Q:** What does the map literal look like?

<!-- [Q-literal-syntax]: #q-what-does-the-map-literal-look-like -->

**Status:** Open

Options: (a) Braces with colons, as the issue shows: `{ "a": 1 }`. Familiar from JSON. The parser must look past the first expression to tell it from a block. (b) Prefix the braces with the type: `Map { "a": 1 }`. It matches struct initializers and needs no lookahead, and the type is spelled out each time. (c) No literal; `Map.new()` and sets.

(a) is the issue's choice and is parseable (Part B). (b) is the lowest risk.

### **Q:** How is an empty map written?

<!-- [Q-empty-map]: #q-how-is-an-empty-map-written -->

**Status:** Open

`{}` is an empty block, which evaluates to `nil`. Options: (a) `Map.new()`. Nothing is overloaded. (b) `{:}`, as some languages do. A new token pair and easy to misread. (c) Treat `{}` as a map where a map is expected by the annotation. Context dependent, and `let e = {};` would mean different things with and without an annotation.

(a) is the recommendation, and works for any literal choice. It reads as `Map.new()` only if a static method can be called on `Map`; with Way 2 of [Q-where] that is an ordinary static method on a struct.

### **Q:** Which types can be keys?

<!-- [Q-key-types]: #q-which-types-can-be-keys -->

**Status:** Open

Options: (a) `string` only. The existing `Table` could back it nearly as is. Covers JSON objects and many uses. (b) `string`, `bool` and the number kinds. The VM hashes them. (c) Also structs and enums that implement `Hash`. With a C object this needs a native to call into Kirby code (Part 2). With a struct in Kirby it comes free ([Q-where]), and it is the primitive keys that have to wait.

A float key has a trap: `NaN` is not equal to itself, so a `NaN` key could never be found again. Options within (b): reject `f64` and `f32` keys, or treat `NaN` as one key.

With a C object, (a) is the earliest to build, and (b) the next. (c) is where the issue ends up, and is the largest piece. Which is easiest flips with [Q-where].

### **Q:** What order are entries walked in?

<!-- [Q-order]: #q-what-order-are-entries-walked-in -->

**Status:** Open

Options: (a) The order they were added, as Part D says. Programs print and compare the same way every run, and a JSON round trip keeps the order. Costs an extra array of entries beside the index. (b) Unspecified. Faster and smaller, and a program can see a different order after an entry is removed. (c) Sorted by key. Needs `Ord` on keys, and is a different data structure.

(a) is the recommendation.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Map** (or dictionary): A collection that holds values by key.
- **Key**: The value used to find an entry in a map.
- **Hash**: A whole number made from a value, used to find where a key is kept without checking every entry.
- **Hash table**: The structure that stores entries by hash. `Table` in `src/hashtable.h` is the one the VM uses today.
- **Insertion order**: The order entries were first added.
- **Bucket**: A small list of entries that share one hash, used by a map written in Kirby to hold keys that collide.
- **Bound**: A rule on a type parameter, as in `K: Hash`, that says which traits a type must implement to fill it.
- **Heap object**: A value that lives in memory managed by Kirby's garbage collector, such as a string, array, or struct instance.
- **Native function**: A function written in C and built into the language. Its name starts with `@`.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Generic Traits Proposal]: ../generic-traits/PROPOSAL.md
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Roadmap]: ../../ROADMAP.md
[Enums Proposal]: ../enums/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Set Proposal]: ../set/PROPOSAL.md
[Lists Proposal]: ../lists/PROPOSAL.md
[For-Each Proposal]: ../for-each/PROPOSAL.md
[Tuples Proposal]: ../tuples/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md

<!-- Other proposals' questions -->

[Q-pattern]: ../for-each/PROPOSAL.md#q-can-a-pattern-replace-the-name
[Q-scope-order]: ../collection-methods/PROPOSAL.md#q-should-this-start-from-arrays-alone-or-wait-until-tuplessetmap-are-at-least-sketched

<!-- External -->

[Issue #70]: https://github.com/kirbylang/kirbylang/issues/70

<!-- Questions -->

[Q-where]: #q-is-the-map-a-runtime-object-in-c-or-a-struct-in-the-standard-library
[Q-name]: #q-is-the-type-called-map-or-dict
[Q-api-shape]: #q-are-the-operations-natives-or-methods
[Q-index-syntax]: #q-is-there-an-index-syntax
[Q-literal-syntax]: #q-what-does-the-map-literal-look-like
[Q-empty-map]: #q-how-is-an-empty-map-written
[Q-key-types]: #q-which-types-can-be-keys
[Q-order]: #q-what-order-are-entries-walked-in
[PR #169]: https://github.com/kirbylang/kirbylang/pull/169
[PR #176]: https://github.com/kirbylang/kirbylang/pull/176
