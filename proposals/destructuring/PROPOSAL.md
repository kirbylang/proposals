---
status: Closed
category: feature
created: 2026-09-20
from_commit: ee4518c2
---

# Proposal: Destructuring

Kirby has destructuring: a `let` or `var` can take a value apart with a pattern, so one statement declares several variables. Patterns exist for structs, tuples, lists and arrays. They nest, and `_` skips a value.

```kirby
struct Point {
    pub x: i64;
    pub y: i64;
}

fun main(): unit {
    let Point { x, y } = Point { x: 1, y: 2 };   // struct pattern
    let (a, b) = (3, 4);                         // tuple pattern
    let list: [i64] = [5, 6, 7];
    let [first, second, ..] = list;              // list or array pattern

    @println(x + y + a + b + first + second);    // 21
}
```

It was built in four pull requests: [PR #218] (struct patterns), [PR #219] (tuple patterns), [PR #220] (patterns at the top level) and [PR #222] (list and array patterns, `..` and `_`). Field shorthand in struct literals came first, in commit `9cf3253e`. The sections below describe what was built. Work that is left belongs to other proposals ([What Is Left]).

---

## How to read this document

### Living Document

This proposal is Closed. It records what was built and why.

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it is defined in the [Glossary] below.

### Existing vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true for the current implementation. Examples were run on the `from_commit`.
- When the proposal text says Kirby "will" do something, another proposal plans it.
- The [Questions] are kept as they were asked, so they describe Kirby from before [PR #218].

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

Before [PR #218], a `let` or `var` declaration introduced exactly one name. Reading several fields or items out of a value took one statement each:

```kirby
struct Box {
    pub var value: f64;
}

fun main(): unit {
    let box = Box { value: 123 };
    let value = box.value;

    let values = [1, 2, 3];
    let a = values[0];
    let b = values[1];
    let c = values[2];
}
```

[Issue #86] proposed taking the value apart in one declaration. The patterns it sketched did not parse:

```
let Box { value } = box;    // Error at 'Box': 'let' binding requires an initializer.
let [a, b, c] = values;     // Error at '[': Expect variable name.
```

The pattern syntax also had to serve the [Pattern Matching Proposal], which reuses it in `match` arms.

## What Is Built

### 1. Where patterns can appear

A pattern can be used in place of the name in a `let` or `var`, inside functions and at the top level of a file. A pattern has no type annotation and needs an initializer.

- `let` makes every name in the pattern immutable. `var` makes every name assignable.
- The initializer is evaluated once, and it cannot see the names the pattern declares.
- A name that is already declared in the scope is the usual `Already declared in this scope.` error, and so is a name used twice in one pattern. `_` is the exception ([section 5](#5-ignoring-a-value-with-_)).
- Patterns nest: a struct pattern can hold a tuple pattern, and so on.

```kirby
struct Order {
    pub id: i64;
    pub item: (string, [i64; 2]);
}

fun main(): unit {
    let Order { id: _, item: (name, [_, quantity]) } = Order { id: 1, item: ("pen", [2, 3]) };

    @println(name);     // pen
    @println(quantity); // 3
}
```

### 2. Struct patterns

`Name { field, other: pattern }`. The name must be the struct of the value. It works with `Self`, with type aliases, and with generic structs, whose fields get their types from the value.

- `field` on its own is shorthand for `field: field`.
- `Box { value: v }` names the variable `v` instead. A field can hold any other pattern.
- Every field has to be listed. A missing one is the error `The pattern for P doesn't list the field 'y'.`
- Reading a private field follows the same rules as `point.x`: it is a compile error outside the struct's `impl` (kirbylang [PR #320]). A private field taken by `_` is still read, so it is checked the same way.
- A pattern can't destructure an enum: `'E' is an enum, so a pattern can't destructure it.`

Shorthand also works in struct literals, so a pattern and the literal it takes apart look the same:

```kirby
struct Point {
    pub x: f64;
    pub y: f64;
}

fun main(): unit {
    let x: f64 = 1;
    let y: f64 = 2;
    let point = Point { x, y };

    let Point { x: a, y: b } = point;
    @println(a + b); // 3
}
```

### 3. Tuple patterns

`(a, b)` declares one variable per item. The pattern needs at least one item and exactly as many items as the tuple, so `(a,)` is the pattern for a tuple of one item and `()` is not a pattern. A tuple of another size is the type error `Expected a tuple with 2 items, got (i64, i64, i64).`

```kirby
fun main(): unit {
    let (low, high) = (2, 9);
    let (name, (x, y)) = ("point", (3, 4));

    @println(high - low); // 7
}
```

### 4. List and array patterns

`[a, b]` takes a list or an array. The pattern needs exactly that many items. `[]` matches a list or array with no items.

A pattern that ends with `..` takes any list or array with at least that many items, as in `[a, b, ..]`. `..` has to be the last item and it can't have a name. `[..]` matches any list or array. `..` is not allowed in tuple and struct patterns.

What happens when the length is wrong depends on whether the length is part of the type ([Lists Proposal]):

| Value                             | Pattern of the wrong length | Reported   |
| --------------------------------- | --------------------------- | ---------- |
| array, `[i64; 3]`                 | compile error               | type check |
| list, `[i64]`                     | the program stops, exit 70  | run time   |
| array whose length is a parameter | the program stops, exit 70  | run time   |

```
Expected an array with 3 items, got [i64; 2].
Expected an array with at least 3 items, got [i64; 2].
Expected a list with 3 items, got a list with 2 items.
Expected a list with at least 2 items, got a list with 1 item.
```

The length check runs before any name is read, so a pattern that does not fit leaves nothing half declared. Only the standard library can have an array with a length parameter today.

`[1, 2, 3]` with no expected type is an array. A list needs an expected type, as in `let list: [i64] = [1, 2, 3];`.

### 5. Ignoring a value with `_`

Inside a pattern, `_` takes a value without declaring a variable. It can appear any number of times in one pattern, in every kind of pattern and at every depth.

```kirby
struct Point {
    pub x: i64;
    pub y: i64;
}

fun main(): unit {
    let Point { x, y: _ } = Point { x: 4, y: 5 };
    let (_, label, _) = (1, "total", 3);
    let [_, last] = [10, 20];

    @println(x);     // 4
    @println(label); // total
    @println(last);  // 20
}
```

- A struct pattern still has to list every field, so an unused field is written `field: _`. A bare `_` among the fields, as in `Point { x, _ }`, is a field called `_`, which doesn't exist.
- A list pattern with `_` still checks the length.
- `_` doesn't declare anything, so `@println(_)` after `let (_, b) = pair;` is an undefined variable.
- Everywhere else `_` stays an ordinary name. `let _ = 5;` and `var _ = 3;` declare a variable called `_`, and a function parameter called `_` is a parameter.

### 6. At the top level of a file

A pattern at the top level declares a global for each name. Its value has to be a comptime value, like any top-level `let` or `var` ([Top-Level Declarations Proposal]): `A top-level 'let' can only be assigned a comptime value.` The names of a `let` pattern count as comptime `let`s for later declarations, and the names of a `var` pattern do not. A name called `main` is rejected.

```kirby
struct Pair {
    pub first: i64;
    pub second: i64;
}

let (a, b) = (1, 2);
let sum = a + b;
let Pair { first, second } = Pair { first: sum, second: a };

fun main(): unit {
    @println(sum); // 3
}
```

A top-level list pattern of the wrong length fails while the file loads, the same kind of failure as `1 / 0` there.

### 7. Limits

- A function has at most 255 locals. Each pattern also uses one hidden local for the value it takes apart, and each nested pattern uses one more. So 85 two-name patterns fit in one function and the 86th is an error, and a tuple or list pattern of 254 names fits and 255 is an error. A `_` takes no local.
- A pattern has at most 255 items. With `..` the count is only the named items.

### 8. How it works

- **Scanner.** `..` is the new token `TOKEN_DOT_DOT`. A single `.` is still `TOKEN_DOT`.
- **AST.** `NODE_PATTERN_DECL` holds the pattern, the initializer and whether it is `var`. The pattern is one of `NODE_PATTERN_NAME`, `NODE_PATTERN_STRUCT`, `NODE_PATTERN_TUPLE`, `NODE_PATTERN_ARRAY` or `NODE_PATTERN_WILDCARD`. `astPatternForEachName` visits every name in a pattern, which definite assignment and the top-level check use.
- **Parser.** `varDeclaration` in `src/parser.c` looks at the token after `let` or `var`. A `(` or `[` starts a pattern, and an identifier followed by `{` starts a struct pattern. A `{` after an identifier is also how a struct literal starts, but a pattern is only read straight after `let` or `var`.
- **Type checker.** `typchkCheckPatternDecl` infers the initializer and `typchkCheckPattern` declares each name with the type of its part. After an error the names are declared without a type, so one mistake does not cause more errors where they are used. For a list or array pattern the checker sets `checkLength` on the node when the length is only known at run time.
- **Compiler.** The initializer is evaluated once and kept in a hidden local, a local with an empty name. Each name is then read with `OP_GET_LOCAL` followed by `OP_GET_PROPERTY`, `OP_GET_TUPLE_ITEM` or `OP_GET_FIXED_INDEX`. A nested pattern gets its own hidden local. At the top level the values sit on the stack, each name becomes a global with `OP_DEFINE_GLOBAL`, and the temporaries are popped.
- **Instructions.** Three are new, appended to the end of the table: `OP_ASSERT_LENGTH` (53), `OP_GET_FIXED_INDEX` (54) and `OP_ASSERT_MIN_LENGTH` (55). They were named `OP_CHECK_LENGTH` and `OP_CHECK_MIN_LENGTH` when this was built, and were renamed when `match` added the `OP_TEST_*` pair ([Q-pattern-names]). The two asserts share one case in `src/vm.c`. The check is skipped for `[..]`.

```c
// src/ast.h
typedef struct {
  AstNode **items;
  int count;
  // Ends with `..`, which takes any items that are left
  bool hasRest;
  // Set by the type checker. True when the length of the value is only known
  // when the program runs, which is every list.
  bool checkLength;
} PatternArrayNode;
```

The VS Code grammar highlights the fields of struct patterns and literals as properties, the names in a pattern as variables, and `_` and `..` as their own scopes.

## What Is Left

| Work                                                                    | Where it belongs                                               |
| ----------------------------------------------------------------------- | -------------------------------------------------------------- |
| Tuple struct patterns, `let Value(v) = x;`                              | [Tuple Structs Proposal]                                       |
| `match`, and patterns that can fail: literals, enum variants            | [Pattern Matching Proposal]                                    |
| What `let` does with a pattern that can fail                            | [Pattern Matching Proposal] ([Q-refutable])                    |
| The names of the array pattern node and its instructions                | [Pattern Matching Proposal] ([Q-pattern-names])                |
| `..` at the start or in the middle, `[first, .., last]`                 | [Rest Position Proposal]                                       |
| A name for the rest, `[first, ..rest]`                                  | [Rest Binding Proposal]                                        |
| A pattern in a `for` loop head, `for ((key, value) in map)`             | [For-Each Proposal] ([Q-pattern])                              |
| `if let` and `let ... else`                                             | [Pattern Matching Proposal]                                    |

No proposal plans a pattern in a function or lambda parameter, like `fun f(Box { value }: Box)`, a pattern that assigns to variables that already exist, like `[a, b] = [b, a]`, or `..` in tuple and struct patterns ([Q-tuple-rest]).

## Impacts

### Existing Syntax Or Behavior

- `let Name {` and `let [` were compile errors, so no valid program changed meaning.
- Struct literals accept field shorthand. `Box { value }` was an error, `Expect ':' after field name.`
- `_` means "skip" only inside patterns. It was an ordinary name in a pattern before [PR #222], where it declared a variable called `_` and a second one was an `Already declared in this scope.` error. No program in the repository depended on that.

### Related Proposals

- [Lists Proposal] — a fixed size array `[T; n]` has its length in its type, so its pattern of the wrong length is a compile error. A list `[T]` keeps the run time check.
- [List Literals Proposal] — Draft. It makes a bare literal a list, so the sentence "`[1, 2, 3]` with no expected type is an array" stops being true. An array is then the literal that ends with `; _`. A pattern of the wrong length on a bare literal, such as `let [a, b, c] = [1, 2];`, is a run time error instead of a compile error. Both stay as they are in this proposal until that one is built.
- [Tuples Proposal] — tuple patterns are built.
- [Tuple Structs Proposal] — tuple struct patterns are not built. They need tuple structs and the same machinery, and they are now part of that proposal.
- [Pattern Matching Proposal] — depends on this proposal. It reuses the pattern nodes, and the placeholder `_` is already one of them (`NODE_PATTERN_WILDCARD`). It adds patterns that can fail, and is built: the compiler works out which patterns can fail, a `let` of an enum variant or a literal is a compile error and a `let` of a list is unchanged ([Q-refutable]), the array pattern node keeps its name and the length instructions are `OP_ASSERT_*` and `OP_TEST_*` ([Q-pattern-names]). Where `..` can go is [Q-rest-position].
- [Rest Binding Proposal] and [Rest Position Proposal] — the work in the [What Is Left] table for `..rest` and for `..` at the start or in the middle. Both are Draft. Neither changes what is built here.
- [Enums Proposal] — an enum variant can not be taken apart by `let`, because the value might be a different variant. That is done with `match`.
- [For-Each Proposal] — a pattern that cannot fail could replace the name in a loop head, as in `for ((key, value) in map)` ([Q-pattern]). The loop would use the pattern nodes and the hidden local built here.
- [Ranges Proposal] — uses the same `..` token between two expressions, as in `0..3`. In a pattern `..` still only means "and the rest", and the parser tells the two apart by where it is.
- [Map Proposal] — a map's entries are pairs of key and value, which a tuple pattern takes apart.
- [Tooling Data Proposal] — records the names of local variables and the range of code each is alive for. A pattern declares several names from one statement, plus hidden locals that have an empty name. A search of the headers found no table of local names, so the hidden locals probably appear nowhere a tool would read today. When that proposal is built, it should skip locals with an empty name.
- [Debugger Proposal] — its variables view lists locals, so the hidden locals should not appear there.
- [Top-Level Declarations Proposal] — a pattern at the top level follows its comptime rules ([section 6](#6-at-the-top-level-of-a-file)). Its error has a line and no token to point at.
- [Mut Proposal] — whether a name bound by a pattern is `mut` when the value matched is `mut` is [Mut Proposal Q-patterns]. The recommended answer is no. `let` and `var` keep their meaning.

### Testing Plan

The tests are in the language repository:

- `tests/run/destructuring/` has 193 programs. Names follow `destructure_<thing>[_<case>][_errors]`: `destructure_struct_*`, `destructure_tuple_*`, `destructure_array_*` (which cover lists and arrays), `destructure_top_level_*` and `destructure_wildcard_*`.
- `tests/parse/patterns/` has 65 programs that print the syntax tree, such as `(let (pattern-struct Point (field x x)) point)`, `(pattern-tuple a b)` and `(pattern-array a b ..)`.
- `tests/run/structs/struct_init_shorthand*.krb` has 6 programs for field shorthand in struct literals.

Each error message above has a test. The bytecode listing in the `.err` snapshot of a successful program shows the instructions each pattern compiles to.

## Questions

### **Q:** Should struct patterns allow field shorthand when struct literals do not?

<!-- [Q-shorthand]: #q-should-struct-patterns-allow-field-shorthand-when-struct-literals-do-not -->

**Status:** Answered

The sketch writes `let Box { value } = box;`, which uses shorthand: `value` means `value: value`. Building the same struct today needs `Box { value: value }`, because `Box { value }` reports `Expect ':' after field name.`

Options: (a) Allow shorthand in patterns only, as sketched. A pattern and the literal it takes apart then look different. (b) Allow shorthand in both. Struct literal shorthand is useful on its own, and would be its own small proposal. (c) Require `value: value` in patterns until (b) exists, which is repetitive.

#### Answer

(b). A pattern and the literal it takes apart look the same: `Box { value }` builds a struct from a variable called `value` and takes one apart into a variable called `value`. Shorthand in struct literals was built first, in commit `9cf3253e`, so the pattern syntax had no exception to explain.

### **Q:** How is a field bound to a different name?

<!-- [Q-rename]: #q-how-is-a-field-bound-to-a-different-name -->

**Status:** Answered

The sketch has no way to name a variable differently from its field, which matters when the field name is already taken. Options: (a) `let Box { value: v } = box;`, which mirrors a struct literal `Box { value: 123 }` where the position after the colon is now a pattern. This is also the form nested patterns would use, like `let Outer { inner: Box { value } } = outer;`. (b) Some other keyword, like `value as v`. (a) needs no new keyword and matches the literal.

#### Answer

(a). `Box { value: v }` names the variable `v`, and the position after the colon holds any pattern, which is how patterns nest.

### **Q:** Must a pattern list every field and every item?

<!-- [Q-partial]: #q-must-a-pattern-list-every-field-and-every-item -->

**Status:** Answered

Options: (a) Yes, always. A struct pattern names every field and an array pattern gives every item. This is strict but easy to explain. (b) Struct patterns may leave fields out, and array patterns may take the first few items. Convenient, but a struct pattern that quietly ignores a field that is added later is easy to miss. (c) Everything must be listed unless the pattern ends with a marker for "and the rest", such as `..`. This is the Rust approach. `..` is not a token in Kirby today (a single `.` is), so this needs a scanner change.

Only the struct case is in the sketch, where the struct has one field.

#### Answer

(a) for structs and tuples, and (c) for lists and arrays. A struct pattern lists every field and a tuple pattern has every item. A field that isn't needed is written `field: _`, so a field added to the struct later is still an error in every pattern that takes it apart.

A list or array pattern has exactly that many items unless it ends with `..`, which means "at least that many". `..` is a new token, `TOKEN_DOT_DOT`. It has to be last and can't have a name. Taking only the start of a collection whose length is not fixed is the common case, so `..` is allowed there and nowhere else. Where `..` could go next is [Q-rest-position].

### **Q:** What happens when an array pattern does not fit?

<!-- [Q-array-mismatch]: #q-what-happens-when-an-array-pattern-does-not-fit -->

**Status:** Answered

The length of an array is not in its type, so the checker cannot see a mismatch. The sketch ends with an error and a TODO for its message. Two separate points:

- **Which lengths fit.** Options: (a) The array must have exactly as many items as the pattern. `[a, b]` fails on a three item array. (b) The array must have at least as many items. Extra items are ignored, which quietly drops data.
- **Whether `let` should accept a pattern that can fail at all.** Options: (a) Yes, with a run time error, as sketched. The error could reuse the existing `Array index out of bounds.` or be its own message that names the expected and actual lengths. (b) No. `let` only accepts patterns that always fit, so array patterns would only be usable in `match`, where a failed pattern just tries the next arm. (c) Allow it and add a way to say what to do on failure, like `let [a, b] = values else { ... }`.

(a) with exact length is the smallest change. (b) and (c) are the choices to reach for if run time errors from `let` are not wanted.

#### Answer

Exact length, and "at least" when the pattern ends with `..` ([Q-partial]). The [Lists Proposal] split the type in two, which made the first point depend on the type:

- An array `[T; n]` has its length in its type, so a pattern of the wrong length is a compile error: `Expected an array with 3 items, got [i64; 2].`
- A list `[T]` has no length in its type. A plain `let` accepts the pattern and stops the program when the length is wrong, exit code 70: `Expected a list with 3 items, got a list with 2 items.` An array whose length is a parameter is checked the same way.

The message names the expected and the actual length, so it does not reuse `Array index out of bounds.`

This answers the second point for lists and arrays only, with (a). Whether other patterns that can fail, such as enum variants and literals, are accepted by a plain `let` is not decided here. It is [Q-refutable] in the [Pattern Matching Proposal]. That question is answered: an enum variant or a literal in a plain `let` is a compile error, and a list stays as above. `if let` and `let ... else` are left for a later proposal.

### **Q:** Is the underscore a placeholder in patterns?

<!-- [Q-wildcard]: #q-is-the-underscore-a-placeholder-in-patterns -->

**Status:** Answered

An item that is not needed, like the second in `let [a, _, c] = values;`, needs a name that says "ignore this". `_` is the usual choice. But `_` is a valid variable name in Kirby today (`var _ = 3; @println(_);` prints `3`, and no `.krb` file in the repository uses it as a name).

Options: (a) Reserve `_` so it can never be a variable name. Simple, but it breaks any program that uses `_`. (b) `_` only means "ignore" inside patterns, and stays a normal name elsewhere. Nothing breaks, but `let _ = 1;` then means something different in each place. (c) No placeholder. Every item gets a real name, and repeated names are an "already declared" error.

The [Pattern Matching Proposal] needs the same answer for a catch-all arm.

#### Answer

(b). `_` takes a value without naming it only inside a pattern, as the node `NODE_PATTERN_WILDCARD`. It can repeat in one pattern. Everywhere else it is an ordinary name, so no program changes meaning: `let _ = 5;` still declares a variable, and a function parameter called `_` still works, since a parameter is not a pattern. The [Pattern Matching Proposal] can use the same node for a catch-all arm.

The cost named in the question is real: `let _ = 1;` and `let (_, b) = pair;` treat `_` differently. It was accepted because (a) breaks programs and (c) makes unused values awkward.

### **Q:** Where does a type annotation go?

<!-- [Q-annotation]: #q-where-does-a-type-annotation-go -->

**Status:** Answered

A declaration can have a type annotation after the name, like `let count: f64 = 1;`. With a pattern there are several names, and no single name to put it after. Options: (a) After the whole pattern, describing the initializer's type, like `let [a, b]: [i64] = values;`. (b) Not allowed on patterns. The types come from the initializer, and each name can be checked when it is used.

#### Answer

(b). `let (a, b): (i64, i64) = pair;` is the parse error `A pattern can't have a type.` The types come from the initializer. A list is the one case that needs an annotation, because `[1, 2, 3]` is an array. It goes on a variable first: `let list: [i64] = [1, 2, 3]; let [a, b, c] = list;`.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the changes this proposal made
- **Destructuring**: Taking a value apart into its pieces and giving each piece a name, in one step.
- **Pattern**: A description of the shape of a value, written with names where the pieces should go. `Box { value }`, `(a, b)` and `[a, b, ..]` are patterns.
- **Struct pattern**: A pattern that takes a struct apart by field.
- **Tuple pattern**: A pattern that takes a tuple apart by position.
- **List or array pattern**: A pattern in square brackets that takes a list or an array apart by position.
- **Wildcard**: The pattern `_`. It takes a value and does not name it.
- **Rest**: The `..` that ends a list or array pattern. It stands for all the items that are left.
- **Shorthand**: Writing `value` to mean `value: value`.
- **Initializer**: The expression after `=` in a declaration.
- **Hidden local**: A local the compiler creates to hold the initializer while its pieces are read. It has an empty name, so a program can't refer to it.
- **Can fail**: A pattern can fail if some values of the right type do not fit it. A list pattern can fail because lists have different lengths.
- **Comptime value**: A value that can be worked out before the program runs. A top-level `let` needs one.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[What Is Left]: #what-is-left

<!-- Related proposals -->

[Lists Proposal]: ../lists/PROPOSAL.md
[List Literals Proposal]: ../list-literals/PROPOSAL.md
[Tuples Proposal]: ../tuples/PROPOSAL.md
[Tuple Structs Proposal]: ../tuple-structs/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Rest Binding Proposal]: ../rest-binding/PROPOSAL.md
[Rest Position Proposal]: ../rest-position/PROPOSAL.md
[Q-tuple-rest]: ../rest-position/PROPOSAL.md#q-tuple-rest-can--go-in-a-tuple-pattern
[Q-refutable]: ../pattern-matching/PROPOSAL.md#q-what-does-let-do-with-a-pattern-that-can-fail
[Q-pattern-names]: ../pattern-matching/PROPOSAL.md#q-what-are-the-pattern-node-and-instruction-names-once-patterns-can-fail
[Q-rest-position]: ../pattern-matching/PROPOSAL.md#q-where-can--go-in-a-pattern-and-can-it-have-a-name
[Enums Proposal]: ../enums/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Debugger Proposal]: ../debugger/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[For-Each Proposal]: ../for-each/PROPOSAL.md
[Q-pattern]: ../for-each/PROPOSAL.md#q-can-a-pattern-replace-the-name
[Map Proposal]: ../map/PROPOSAL.md
[Ranges Proposal]: ../ranges/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Mut Proposal Q-patterns]: ../mut/PROPOSAL.md#q-patterns-is-a-name-from-a-pattern-mut

<!-- External -->

[Issue #86]: https://github.com/kirbylang/kirbylang/issues/86
[PR #218]: https://github.com/kirbylang/kirbylang/pull/218
[PR #219]: https://github.com/kirbylang/kirbylang/pull/219
[PR #220]: https://github.com/kirbylang/kirbylang/pull/220
[PR #222]: https://github.com/kirbylang/kirbylang/pull/222

<!-- Questions -->

[Q-shorthand]: #q-should-struct-patterns-allow-field-shorthand-when-struct-literals-do-not
[Q-rename]: #q-how-is-a-field-bound-to-a-different-name
[Q-partial]: #q-must-a-pattern-list-every-field-and-every-item
[Q-array-mismatch]: #q-what-happens-when-an-array-pattern-does-not-fit
[Q-wildcard]: #q-is-the-underscore-a-placeholder-in-patterns
[Q-annotation]: #q-where-does-a-type-annotation-go
[PR #320]: https://github.com/kirbylang/kirbylang/pull/320
