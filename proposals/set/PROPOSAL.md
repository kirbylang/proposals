---
status: Draft
category: feature
created: 2026-12-05
from_commit: ee4518c2
---

# Proposal: Set

This proposal adds a set to Kirby: a collection that holds each value at most once and answers "is this value in it?" without looking at every item. `Set[string]` holds names, and a name is either in it or not. It is built from [Issue #74], which sketches a literal written between bars (`| 1, 2, 3 |`), a few natives, and a runtime error for adding a value twice. This proposal turns that sketch into a design, checks it against the implementation, and lists what has to be decided. A set is a map with no values, so most of the hard parts (where it lives, what can be an element, what order it walks in) are the [Map Proposal]'s. This proposal reuses those answers and only decides what is new: the literal, what `add` does for a value that is already there, and the operations between two sets.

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

Kirby has one collection that can hold many values, the list (`[T]`). To keep a group of values with no repeats, a program keeps a list and checks it before every push:

```kirby
fun unique(names: [string]): [string] {
    var seen: [string] = [];

    for (var i = 0; i < @list_len(names); i = i + 1) {
        if (!@list_contains(seen, names[i])) {
            @list_push(seen, names[i]);
        }
    }

    seen
}
```

This has three problems:

- `@list_contains` visits the items one by one, so the loop above gets slower as `seen` grows.
- Nothing stops a program from pushing a repeat. The rule "no repeats" lives in the programmer's head.
- A list of structs does not find an equal struct, even when the struct has `impl Eq`. This was checked against `from_commit`. With `struct Id { n: i64 }` and an `impl Eq for Id`, `a == b` is `true` for two `Id { n: 1 }` values, and `@list_contains([a], b)` is `false`. The list native compares by identity and never calls the program's `equals`. The [Collection Methods Proposal] answers this for lists ([Q-list-equality]) and a set has the same problem.

[Issue #74] is open and is labeled `needs-proposal`. It asks for:

- A literal between bars: `let set: Set[f64] = | 1, 2, 3 |;`. It says the syntax "is not decided and subject to change", and lists four delimiters it rejected: `[[1, 2, 3]]` (nested arrays), `[{1, 2, 3}]` and `{1, 2, 3}` (block expressions are harder to parse) and `<1, 2, 3>` (the operators `<` and `>`).
- An open question: is it worth reserving `|...|` just for sets, or would `Set.default()` be enough?
- A runtime error when a value is added twice: `@set_add(set, 2); // Runtime error: Set already contains the value `2``.
- New natives `@set_contains`, `@set_remove` and `@set_add`, "plus a number of functions like `@set_intersection(setA, setB)`".
- `@len(set)` should return the set's length.

Five things about the current implementation shape the design. Each was checked against a build of `from_commit`:

- **`|` is free, and `||` is not.** `scanner.c` has `case '|': return makeToken(scanner, match(scanner, '|') ? TOKEN_OR : TOKEN_ERROR);`. A lone `|` is an error token: `let x = 1 | 2;` gives `[main.krb:1:11] Error: | 2;`, and `let s = | 1, 2, 3 |;` gives `[main.krb:1:9] Error: | 1, 2, 3 |;`. Two bars next to each other are `TOKEN_OR`, so an empty literal written `||` is the `or` operator, and `let s = ||;` is `Expect expression.`. There is no bitwise or, so nothing else uses a single bar. Lambdas are written `fun (x) { ... }`, so they do not use bars either.
- **`@len` is gone.** The [CHANGELOG](https://github.com/kirbylang/kirbylang/blob/main/docs/CHANGELOG.md) says "Replace `@len` with `@str_len` and `@arr_len`", and `@println(@len([1, 2]));` is `Undefined variable '@len'.` today. Each type has its own length native (`@str_len`, `@arr_len`, `@list_len`), so a set has `@set_len`. The issue's `@len(set)` needs a different name.
- **`Set` is not a type yet.** A `let m: Set[i64]` annotation is `Unknown type.`. A program's own generic struct (`Box[T]`) works ([PR #169]), but no built-in type other than `[T]` and `[T; N]` takes type arguments. The [Map Proposal] has the same limit and the same options ([Q-where]).
- **A literal takes its item type from the expected type.** `let xs: [f64] = [1, 2, 3];` prints `[1, 2, 3]` and the items are `f64`. A set literal can do the same, which is why the issue's `let set: Set[f64] = | 1, 2, 3 |;` could work. With no annotation, whole numbers are `i64`, so `let s = | 1, 2, 3 |;` would be a `Set[i64]`.
- **The VM's hash table only has string keys.** `Table` in `src/hashtable.h` is keyed by `ObjString *`. It backs globals, struct fields and methods. The [Map Proposal] covers this, and a set uses whatever table or struct the map ends up with.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A `Set[T]` type
- How a set is created, and the natives or methods that add to it, remove from it and ask about it
- A literal for a set, if one is worth having ([Q-literal-syntax])
- What `add` and `remove` do when there is nothing to change ([Q-repeat])
- Operations between two sets: union, intersection, difference and the like
- Which types can be elements, and the order a set walks in, by reusing the [Map Proposal]'s answers
- Building the parts in an order where each can ship without the next

The following is intentionally left out of scope for this proposal:

- The storage, the `Hash` trait, and the rules for keys. They are the [Map Proposal]'s ([Q-where], [Q-key-types]).
- A set of sets. It needs `Hash` for a `Set`, which nothing here designs.
- Sets sorted by value
- Methods like `filter` and `map` on a set. See the [Collection Methods Proposal].
- A fixed size set
- Bitwise or. Kirby has none. Choosing `|` for the set literal makes adding it later harder ([Q-literal-syntax]).

### Part A: The type and its operations

```kirby
let names: Set[string] = Set.new();

names.add("alice");
names.add("bob");

@println(names.len());               // 2
@println(names.contains("carol"));   // false
```

- `Set[T]` is a type with one type parameter. It is compared by its parameter, like a list is compared by its item type.
- A set is a heap object, like a list. Assigning it to another variable shares it, and changes show through both.
- `Set.new()` creates an empty set. The element type comes from the annotation or the first use. Whether `Set.default()` (the issue's spelling, through the existing `Default` trait) is also offered is [Q-empty-set].
- Each value is in the set at most once. Two values are the same when they are `==`.
- The operations are in the table below. They follow the [Map Proposal]'s table. Whether the natives or the methods are the public face is the [Map Proposal]'s [Q-api-shape], and this proposal assumes the same answer.

| Operation            | Native                      | Method              | Signature         |
| -------------------- | --------------------------- | ------------------- | ----------------- |
| Add a value          | `@set_add(set, value)`      | `s.add(value)`      | `fun (T) => unit` |
| Remove a value       | `@set_remove(set, value)`   | `s.remove(value)`   | `fun (T) => unit` |
| Is the value in it   | `@set_contains(set, value)` | `s.contains(value)` | `fun (T) => bool` |
| How many values      | `@set_len(set)`             | `s.len()`           | `fun () => i64`   |
| Is it empty          | `@set_is_empty(set)`        | `s.is_empty()`      | `fun () => bool`  |
| All values, in order | `@set_to_list(set)`         | `s.to_list()`       | `fun () => [T]`   |

The first three and `@set_len` are the issue's. `@set_is_empty` copies `@list_is_empty`. `@set_to_list` is the way to walk a set until a `for` loop can ([Part F](#part-f-looping-over-a-set)), as `@map_keys` is for a map.

No operation returns an `Option`. `contains` answers yes or no, and `add` and `remove` do not give anything back (see [Q-repeat] for the alternative). A set therefore does not wait for the [Enums Proposal] Part C the way `Map` does ([Q-set-order]).

### Part B: What `add` and `remove` do when there is nothing to change

The issue says adding a value that is already in the set is a runtime error:

```kirby
let set: Set[f64] = | 1, 2, 3 |;

@set_add(set, 2); // Runtime error: Set already contains the value `2`
```

A runtime error stops the program. It is how an array reports an index past its end. A repeat is not usually a mistake, though. A program that collects the names it has seen adds the same name many times on purpose. With the error, every such program checks `contains` first, which is the loop in the Problem Statement again. The issue's literal has the same edge: `| 1, 2, 2 |` has a repeat in the literal itself, and the issue does not say what that does. See [Q-repeat].

### Part C: A literal

Following the issue:

```kirby
let primes: Set[i64] = | 2, 3, 5, 7 |;
```

The parser sees `|` at the start of an expression, parses expressions separated by commas, and stops at the next `|`. This needs no lookahead. A single bar has no meaning after an expression, since there is no infix `|` rule, so an element expression ends when it reaches a bar. `[TOKEN_LEFT_BRACKET] = {arrayLiteral, index_, PREC_CALL}` in `src/parser.c` is the shape of the rule: a prefix function that loops over `expression(p)` and `match(p, TOKEN_COMMA)`, then calls `consume` for the closing token.

The scanner makes one change. A lone `|` is `TOKEN_ERROR` today and would become a new token (named in [Part 2](#part-2-scanner-and-parser)). `||` stays `TOKEN_OR`.

Three costs of bars as delimiters:

- **An empty literal can not be written `||`.** The scanner reads it as `or`. It would need `| |` with a space, which is easy to misread. [Q-empty-set] suggests no empty literal.
- **Two bars in a row inside a literal are an `or`.** `| |1, 2|, |3| |` is a set of sets with spaces; written `||1, 2|, |3||` the scanner finds an `or` where the parser needs two separate bars. A set of sets is out of scope ([Goals and Non Goals](#goals-and-non-goals)), so this is only a warning for a later proposal.
- **A later bitwise or has to use another spelling**, or the parser has to tell a literal's bar from an operator's.

The other delimiters the issue lists are also still ruled out by what the parser does today. `{ 1, 2, 3 }` is `Expect ';' after expression.`, because `{` starts a block and the parser looks for `;` after the `1`. The [Map Proposal] wants `{ "a": 1 }` for a map literal ([Q-map-literal]), so using braces for sets as well would make the parser look further ahead to tell a block, a map and a set apart. Bars keep the three shapes apart on their first token.

The issue's own question is whether a literal is worth it ([Q-literal-syntax]).

### Part D: Operations between two sets

The issue asks for "a number of functions like `@set_intersection(setA, setB)`". These are the usual ones:

| Operation                    | Native                            | Method                      | Result         |
| ---------------------------- | --------------------------------- | --------------------------- | -------------- |
| Everything in either         | `@set_union(a, b)`                | `a.union(b)`                | A new `Set[T]` |
| Everything in both           | `@set_intersection(a, b)`         | `a.intersection(b)`         | A new `Set[T]` |
| In `a` but not in `b`        | `@set_difference(a, b)`           | `a.difference(b)`           | A new `Set[T]` |
| In one but not both          | `@set_symmetric_difference(a, b)` | `a.symmetric_difference(b)` | A new `Set[T]` |
| Is every value of `a` in `b` | `@set_is_subset(a, b)`            | `a.is_subset(b)`            | `bool`         |
| Is every value of `b` in `a` | `@set_is_superset(a, b)`          | `a.is_superset(b)`          | `bool`         |
| Do they share nothing        | `@set_is_disjoint(a, b)`          | `a.is_disjoint(b)`          | `bool`         |

Each one that returns a set makes a new set and does not change `a` or `b`. Both sets must have the same element type. Which of these ship first is [Q-operations].

### Part E: Elements, order and equality

- **Elements.** An element must be comparable and hashable, so the rule is the [Map Proposal]'s rule for keys ([Part C there](../map/PROPOSAL.md#part-c-keys)): `string`, `bool` and the number kinds, and later a struct or enum with `Eq` and `Hash`. `Set[T]` is `T: Hash`. This proposal does not define `Hash`.
  - The issue's example is `Set[f64]`, so floats matter. Checked against `from_commit`: `0.0 == -0.0` is `true`. Two floats that are `==` must give the same hash, so `0.0` and `-0.0` need one hash even though their bits differ. The [Map Proposal] raises `NaN` ([Q-key-types] there): it is not equal to itself, so a `NaN` in a set could never be found again.
- **Order.** A set walks its values in the order they were first added, as the [Map Proposal] proposes for maps ([Q-order] there). A repeat add keeps the value's place. Removing a value and adding it again puts it last. If the map's answer changes, so does this one ([Q-order]).
- **Equality.** `s == t` should be `true` when the two sets hold the same values, whatever order they were added in ([Q-equality]). Lists compare identity today (`[1] == [1]` is `false`), and the [Collection Methods Proposal] answers that lists will compare contents ([Q-list-equality]).

### Part F: Looping over a set

A `for` loop over a set is [For-Each Proposal] and [Iterator Trait Proposal] business. A set gives each value, one at a time, which is the same row a list has in the [Iterator Trait Proposal]'s table. Until loops land, `s.to_list()` gives a list to loop over.

### Implementation Plan

This plan is preliminary. It names the parts of the code that are expected to change so the size of the work is visible. Part 1 follows the [Map Proposal]'s [Q-where] answer, so it is written as two ways.

#### Part 1: Storage

Way 1, a runtime object in C (the [Map Proposal]'s Way 1):

- A new object kind, `ObjSet`, in `src/object.h`, next to `ObjString` and the list object. It keeps its values in insertion order with an index for finding one. It can use the same index the map object needs. A set is that index with no value beside each key.
- The garbage collector in `src/gc.c` visits the values. `@print`, `@println` and `@typeof` each get a case.
- Values that are `string`, `bool` or numbers are hashed and compared in C. Struct values need a way to run the program's `hash` and `equals` from a native. Nothing in `src/native.c` does that today, which is the [Map Proposal]'s Part 2. The failing `@list_contains` example in the Problem Statement is this same limit.

Way 2, a struct in the standard library (the [Map Proposal]'s Way 2):

- `struct Set[T: Hash]` and `impl Set[T]` in `stdlib/stdlib.krb`. If `Map` is written in Kirby it can hold the values as keys of a `Map[T, unit]`, so there are no natives and no GC code. Struct values come free, because the code calls `value.hash()` and `value.equals(other)` itself.
- A `string` or number works once `Hash` impls for them are written, as for `Map` ([Generic Types Proposal] 4.7).
- Printing a `Set` and a set literal still need the compiler's help (Parts 2 and 3).

#### Part 2: Scanner and parser

- A new token for a lone `|` in `src/token.h` and `src/scanner.c`. `TOKEN_OR` for `||` does not change.
- A rule for it in the `rules` table in `src/parser.c`, with a prefix function like `arrayLiteral` and no infix function.
- A new AST node for the literal, in `src/ast.h`. `book/src/reference/tokens.md` and `ast.md` get the new rows.

This part is only needed if [Q-literal-syntax] keeps a literal.

#### Part 3: Type checker

- `Set[T]` as a type, and the native signatures in the table above. With Way 2 it is a struct and is a type once declared. Type parameters and trait bounds are built ([Generic Types Proposal] Parts 3 and 4).
- A literal's elements are checked against the expected element type, as an array literal's are. With no annotation they must agree with the first element.
- An element type is checked against the rule in Part E.

#### Part 4: Compiler and VM

- With Way 1, an instruction to build a set from a literal's values, beside `OP_ARRAY` and `OP_LIST`, in `src/opcode.h` and `opcode.c`, and the natives in `src/native.c`.
- With Way 2, the literal compiles to `Set.new()` followed by an `add` for each value.

#### Part 5: Docs and tooling

- `docs/TYPES.md`, the changelog, `book/src/reference/builtin-functions.md` and `standard-library.md`, the VS Code grammar (the new bar token) and `docs/hovers/` pages for the natives.

## Impacts

### Existing Syntax Or Behavior

- A lone `|` is a scanner error today. A program can not use it, so a literal breaks nothing. A future bitwise or would have to share it ([Q-literal-syntax]).
- `Set` becomes a type name. A program with its own struct called `Set` would clash (nothing in this repository has one).
- Natives starting with `@set` are new. `@setenv` already exists, and none of the new names (`@set_add`, `@set_len`, ...) is the same as it.
- The `==` operator on two sets is new behavior for a new type ([Q-equality]).

### Related Proposals

- [Map Proposal] — the parent of this one. Its [Q-where], [Q-api-shape], [Q-key-types] and [Q-order] decide most of what a set does, and its `Hash` trait is the element bound. The Map proposal's out of scope line "`Set`. It is a map with no values and can follow once `Map` exists" is now this proposal. Its literal ([Q-map-literal]) starts with `{` and this one with `|`, so the parser can tell them apart on the first token.
- [Collection Methods Proposal] — `Set` was one of the types it left undesigned, and its [Q-scope-order] option (b) asks for a sketch of `Set` and `Map`. This proposal and the Map proposal are those sketches. Its [Q-list-equality] answer (contents, with `Eq`) is the rule [Q-equality] copies.
- [Generic Types Proposal] — `Set[T]` needs a type argument on a built-in type, or a struct in the standard library. A string or number element needs only a `Hash` impl for it ([4.7][gt-4.7]).
- [Default In Place Proposal] — `Default.default()` takes its type from the expected type, so a set with a `Default` impl can be made without writing `Set` ([Q-empty-set]).
- [Iterator Trait Proposal] — the table of what each type gives gets a row: a `Set[T]` gives each value.
- [For-Each Proposal] — the loop is how a program visits every value of a set.
- [Enums Proposal] — no operation here returns an `Option`, so a set does not need Part C, which is why [Q-set-order] is open.
- [Top-Level Declarations Proposal] — a set literal only builds data, so it would be a comptime value when its elements are.
- [Lists Proposal] — closed. `@list_is_empty`, `@list_contains` and the other list natives are what the set natives follow. `@set_to_list` returns a list.
- [Primitive Impls Proposal] — closed. It is why `impl[T] Set[T]` could hold methods for a built-in type, and the model for `Hash` impls.
- [Pattern Matching Proposal] and [Destructuring Proposal] — a set has no fixed shape and no order a program may rely on, so it has no pattern. Nothing changes there.
- [Mut Proposal] — `insert` and `remove` on a set would take `mut self`. Building a set in a loop needs a `mut` name.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

A test is an `.argv` file: the arguments for `krb`, one per line. The program it runs is the file of the same name without `.argv`, written `$file` in the arguments. Language tests go in `tests/run/` and run with `run` and `$file`. See `tests/README.md` in kirbylang.

##### NEW: tests/run/sets/set_add_contains.krb

```kirby
fun main(): unit {
    let names: Set[string] = Set.new();

    names.add("alice");
    names.add("bob");

    @println(names.len());
    @println(names.contains("bob"));
    @println(names.contains("carol"));
}
```

###### Expected Outcome

Prints `2`, `true`, `false`. A string element needs Way 1 or monomorphization ([Part E](#part-e-elements-order-and-equality)), so before that the test uses a struct element.

##### NEW: tests/run/sets/set_remove.krb

A set is filled with `1`, `2`, `3`. `2` is removed, and `contains(2)` and `len()` are printed.

###### Expected Outcome

Prints `false` and `2`.

##### NEW: tests/run/sets/set_literal.krb

```kirby
fun main(): unit {
    let primes: Set[i64] = | 2, 3, 5, 7 |;

    @println(primes.len());
    @println(primes.contains(5));
}
```

###### Expected Outcome

Prints `4` and `true`.

##### NEW: tests/run/sets/set_literal_float_elements.krb

```kirby
fun main(): unit {
    let set: Set[f64] = | 1, 2, 3 |;

    @println(set.len());
}
```

###### Expected Outcome

Prints `3`. The whole numbers take the type `f64` from the annotation, as in `let xs: [f64] = [1, 2, 3];`.

##### NEW: tests/run/sets/set_order.krb

A set is filled with `c`, `a`, `b`, then `a` is removed and added again.

###### Expected Outcome

`s.to_list()` is `["c", "b", "a"]`.

##### NEW: tests/run/sets/set_zero_and_negative_zero.krb

A `Set[f64]` is given `0.0` and then `-0.0`.

###### Expected Outcome

`len()` is `1`, because `0.0 == -0.0`.

##### NEW: tests/run/sets/set_union_intersection_difference.krb

Two sets, `| 1, 2, 3 |` and `| 2, 3, 4 |`, go through `union`, `intersection` and `difference`. The inputs are printed again afterwards.

###### Expected Outcome

The results are `[1, 2, 3, 4]`, `[2, 3]` and `[1]`. Both inputs are unchanged.

##### NEW: tests/run/sets/set_struct_element.krb

A `Set[Id]` where `Id` has `impl Eq` and `impl Hash`. Two `Id { n: 1 }` values are added, and an `Id { n: 5 }` once.

###### Expected Outcome

`len()` prints `2`. This is the case `@list_contains` gets wrong today.

##### NEW: tests/run/errors/set_add_repeat.krb

```kirby
fun main(): unit {
    let set: Set[i64] = | 1, 2, 3 |;

    set.add(2);
}
```

###### Expected Outcome

Depends on [Q-repeat]. With the issue's design, a runtime error: `Set already contains the value `2`.` and exit code `70`. With a no-op, the test is a normal run that prints nothing.

##### NEW: tests/run/errors/set_element_type_wrong.krb

A `Set[string]` is given a number.

###### Expected Outcome

Does not compile. The error says the element must be a `string`.

##### NEW: tests/run/errors/set_element_not_hashable.krb

A `Set[Point]` where `Point` has no `Hash` impl.

###### Expected Outcome

Does not compile. The error says `Point` needs `Hash`.

##### NEW: tests/run/errors/set_literal_missing_closing_bar.krb

`let s = | 1, 2;`

###### Expected Outcome

Does not compile. The error says it expects `|` after the set's values, in the style of `Expect ']' after array elements.`.

##### NEW: tests/run/errors/set_empty_literal_is_or.krb

`let s: Set[i64] = ||;`

###### Expected Outcome

Does not compile, with `Expect expression.`, the same as today, if [Q-empty-set] keeps no empty literal.

## Questions

### **Q:** Is `Set` built on `Map`, or is it its own type?

<!-- [Q-set-order]: #q-is-set-built-on-map-or-is-it-its-own-type -->

**Status:** Open

This is about build order and storage, not syntax. Options: (a) After the whole [Map Proposal]. Simplest to reason about, and it is what the [Roadmap] row says. Sets then wait for `Option[T]` even though nothing in a set uses it. (b) After the Map proposal's storage part only (its Parts 1 and 2: the object or struct, hashing and struct elements). No operation here returns an `Option`, so Set could ship while Map's `get` and `remove` wait for Part C of the [Enums Proposal]. It needs the Map proposal's parts to be shippable apart. (c) Its own storage with no `Map` underneath. A set object that only keeps values is a little smaller than a map's, and the work of hashing and struct elements is done twice.

(a) is the recommendation for now, since the [Roadmap] has a row per proposal and the Map proposal's parts are not rows yet. (b) is where it would be worth going once they are.

### **Q:** Is there a literal, and what does it look like?

<!-- [Q-literal-syntax]: #q-is-there-a-literal-and-what-does-it-look-like -->

**Status:** Open

The issue asks whether reserving `|...|` for sets is worth it, or whether `Set.default()` would be enough.

Options: (a) Bars, as in the issue: `| 1, 2, 3 |`. Short, and the parser needs no lookahead (Part C). The costs are above: no `||` for the empty set, an `or` where two bars meet, and a bar that a future bitwise or can not have. (b) Prefix the type: `Set { 1, 2, 3 }`. It matches how a struct initializer looks, and `{` after a name already means a struct initializer (`[TOKEN_LEFT_BRACE] = {blockExpr, struct_, PREC_CALL}`), so a set shape is one more case there: the first thing inside the braces is an expression and not `name:`. The type is written every time. (c) No literal. `Set.new()` and `add` calls, or `Set.from([1, 2, 3])` taking a list or array. Nothing new for the scanner. A set of five names takes six lines, or one with `from`. (d) Both (b)'s shape for the literal and `from` for lists.

The reasons to keep a literal: sets of fixed values are common in tests and in lookups such as "is this one of these names", and a list literal can be used that way today (`@list_contains(["a", "b"], x)`). The reasons not to: it takes a token that some later feature may want, and `Set.from([1, 2, 3])` costs one more call. (c) with `from` is the lowest risk and loses little. (b) is the next lowest. (a) is the issue's choice and works, with the three costs. This is the owner's call.

### **Q:** How is an empty set written?

<!-- [Q-empty-set]: #q-how-is-an-empty-set-written -->

**Status:** Open

`||` is `or`, so there is no bar spelling. Options: (a) `Set.new()`, the [Map Proposal]'s `Map.new()`. (b) `Set.default()`, through the `Default` trait, which exists (`trait Default { fun default(): Self; }`, and `f64.default()` works today). It is the issue's spelling. (c) Both: `new` is the method and `impl Default for Set` makes `default()` the same call.

(c) costs one line and means a set works anywhere something takes a `Default`. With the [Default In Place Proposal], `let s: Set[i64] = Default.default();` and `Set { .. }` also work when `Set` implements `Default`. (a) alone is enough if the Map proposal picks `new`. If a literal is kept, `| |` with a space should be an error, so that a stray gap is not an empty set.

### **Q:** What do `add` and `remove` do when there is nothing to change?

<!-- [Q-repeat]: #q-what-do-add-and-remove-do-when-there-is-nothing-to-change -->

**Status:** Open

The issue says `@set_add` of a value that is already there is a runtime error. It says nothing about `@set_remove` of a value that is not there, or a literal with a repeat (`| 1, 2, 2 |`).

Options for `add`: (a) A runtime error, as in the issue. It finds the mistake where the program made it, and it matches an array index out of range. It makes the common "collect each name I see" loop check `contains` first, which is the Problem Statement's loop. (b) Do nothing, and give back nothing. A repeat is the normal case in many programs. A mistake is invisible. (c) Return a `bool`: `true` if the value was new, `false` if it was there. Rust's `HashSet::insert` does this. A program that does not care ignores the value, and one that does can see it. It changes the signature to `fun (T) => bool`.

`remove` has the same three options and follows `add`, so the two stay alike.

For a literal with a repeat: (a) an error at compile time when both are constants, and a runtime error otherwise, or (b) the repeat is dropped. A literal is written by hand, so a repeat in it is likely to be a typo, which favors an error even if `add` does nothing.

(c) is the recommendation: it keeps the issue's information (the program can know) without stopping the program. If (a) stays, an error test is in the Testing Plan.

### **Q:** Which operations between sets ship first?

<!-- [Q-operations]: #q-which-operations-between-sets-ship-first -->

**Status:** Open

Part D lists seven. Options: (a) All seven. (b) `union`, `intersection` and `difference`, which are the ones that make a new set, and the three tests (`is_subset`, `is_superset`, `is_disjoint`) later. (c) Only what the issue names, `intersection`, and the rest as asked. Each operation is a few lines over `contains` and `add` in Kirby, so adding one later costs little.

An operation can also change the first set instead of making a new one (`a.add_all(b)`, `a.retain(b)`). Part D makes new sets, so a program never sees one set change under it by a call that looks like a read. (b) is the recommendation. The method names (`symmetric_difference`, `is_subset`) follow Rust's. They are written in camel case here because the list method is `is_empty`, but the standard library is not consistent: `index_of` and `to_lower` are snake case. Which style a multi word method uses is not decided by this proposal.

### **Q:** Does `==` on two sets compare their values?

<!-- [Q-equality]: #q-does--on-two-sets-compare-their-values -->

**Status:** Open

Options: (a) Yes, and the order does not matter: `| 1, 2 |` equals `| 2, 1 |`. This is what a set means, and it matches the [Collection Methods Proposal]'s answer for lists ([Q-list-equality]), which compares contents. It needs the elements' `Eq`. (b) Identity, as lists compare today. Two sets with the same values are not `==`. (c) No `==` on sets. A program uses `a.is_subset(b) && b.is_subset(a)`.

(a) is the recommendation. A set that is only equal to itself is of little use as a value.

### **Q:** What does a set print as?

<!-- [Q-display]: #q-what-does-a-set-print-as -->

**Status:** Open

A list prints as `[3, 1, 2]`. Options: (a) With the bars of the literal: `|3, 1, 2|`, if there is a literal ([Q-literal-syntax]). A program can paste the output back in. (b) `Set[3, 1, 2]` or `Set { 3, 1, 2 }`, which is the shape of a struct initializer and needs no literal. (c) Like a list: `[3, 1, 2]`, which is hard to tell from one.

Whichever is picked also decides what `to_string` gives, and what string interpolation shows. It follows [Q-literal-syntax].

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Set**: A collection that holds each value at most once.
- **Element**: A value held by a set.
- **Literal**: A value written directly in the program, such as `[1, 2, 3]` or `| 1, 2, 3 |`.
- **Union, intersection, difference**: The values in either of two sets, in both, and in the first but not the second.
- **Hash**: A whole number made from a value, used to find where it is kept without checking every item. See the [Map Proposal].
- **Insertion order**: The order values were first added.
- **Bound**: A rule on a type parameter, as in `T: Hash`, that says which traits a type must implement to fill it.
- **Heap object**: A value that lives in memory managed by Kirby's garbage collector, such as a string, list, or struct instance.
- **Native function**: A function written in C and built into the language. Its name starts with `@`.
- **Token**: The smallest piece the scanner cuts source text into, such as `||` or `[`.
- **Lookahead**: Reading ahead past the current token to decide what the parser is looking at.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Map Proposal]: ../map/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[gt-4.7]: ../generic-types/PROPOSAL.md#47-a-primitive-fills-a-bound
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
[For-Each Proposal]: ../for-each/PROPOSAL.md
[Enums Proposal]: ../enums/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Lists Proposal]: ../lists/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Roadmap]: ../../ROADMAP.md

<!-- Other proposals' questions -->

[Q-where]: ../map/PROPOSAL.md#q-is-the-map-a-runtime-object-in-c-or-a-struct-in-the-standard-library
[Q-api-shape]: ../map/PROPOSAL.md#q-are-the-operations-natives-or-methods
[Q-key-types]: ../map/PROPOSAL.md#q-which-types-can-be-keys
[Q-order]: ../map/PROPOSAL.md#q-what-order-are-entries-walked-in
[Q-map-literal]: ../map/PROPOSAL.md#q-what-does-the-map-literal-look-like
[Q-scope-order]: ../collection-methods/PROPOSAL.md#q-should-this-start-from-arrays-alone-or-wait-until-tuplessetmap-are-at-least-sketched
[Q-list-equality]: ../collection-methods/PROPOSAL.md#q-should--and-contains-on-lists-use-the-item-types-eq

<!-- External -->

[Issue #74]: https://github.com/kirbylang/kirbylang/issues/74
[PR #169]: https://github.com/kirbylang/kirbylang/pull/169

<!-- Questions -->

[Q-set-order]: #q-is-set-built-on-map-or-is-it-its-own-type
[Q-literal-syntax]: #q-is-there-a-literal-and-what-does-it-look-like
[Q-empty-set]: #q-how-is-an-empty-set-written
[Q-repeat]: #q-what-do-add-and-remove-do-when-there-is-nothing-to-change
[Q-operations]: #q-which-operations-between-sets-ship-first
[Q-equality]: #q-does--on-two-sets-compare-their-values
[Q-display]: #q-what-does-a-set-print-as
