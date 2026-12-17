---
status: Draft # Draft | Closed
category: feature # epic | feature | tooling | experimental. See ROADMAP.md
created: 2026-12-05
from_commit: ee4518c2 # Commit kirbylang at time of proposal creation/update.
---

# Proposal: Rest Binding

This proposal lets a list or array pattern give a name to the items that are left over: `let [a, ..rest] = abcdefgh;`. Today `..` can end a pattern, but it throws the leftover items away. With a name after it, `..rest` collects them into a new list or array.

```kirby
fun main(): unit {
    let abcdefgh: [string; 8] = ["a", "b", "c", "d", "e", "f", "g", "h"];

    let [a, ..rest] = abcdefgh;
    let [b, c, d, e, ..] = rest;

    @println($"{a} {b} {c} {d} {e}");   // a b c d e
}
```

The [Rest Position Proposal] is the other half of the request. It lets `..` stand at the start or in the middle of a pattern. The two do not depend on each other.

---

## How to read this document

### Living Document

This proposal is a living document while in Draft status. It's an ongoing process to understand the changes being proposed and what impacts they will have. That research is largely tracked in the form of [Questions].

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it is defined in the [Glossary] below.

### Existing vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true for the current implementation. Examples were run on the `from_commit`.
- When the proposal text says Kirby "should" or "will" do something, that is true after the changes presented in this proposal.

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

A pattern can take the first items of a list or array and ignore the rest ([Destructuring Proposal], section 4). It cannot keep the rest. The sketch above is a syntax error today:

```
[main.krb:4:15] Error at 'rest': A '..' has to be the last item of an array pattern.
```

The only way to get the leftover items is a second statement that slices the value. A slice of an array is a list, so the length that the array had in its type is lost:

```kirby
fun main(): unit {
    let abcdefgh: [string; 8] = ["a", "b", "c", "d", "e", "f", "g", "h"];

    let a = abcdefgh[0];
    let rest = abcdefgh.slice(1, 8);   // [string], not [string; 7]
    let [x, y, z] = rest;              // compiles. Stops the program when it runs:
}                                      // Expected a list with 3 items, got a list with 7 items.
```

The [Pattern Matching Proposal] needs this too. The natural way to take a list apart in a `match` is one item at a time, `[] => ..., [first, ..rest] => ...` ([Q-rest-position] there).

## Proposed Changes

A `..` at the end of a list or array pattern can be followed by a name, with no space needed: `[first, ..rest]`. The name is declared like any other name in the pattern, and holds a new list or array of the items that the other parts of the pattern did not take.

```kirby
fun main(): unit {
    let numbers: [i64] = [1, 2, 3, 4];
    let [first, ..others] = numbers;

    @println(first);    // 1
    @println(others);   // [2, 3, 4]
}
```

### Goals and Non Goals

What this proposal covers:

- `..name` as the last part of a list or array pattern, in `let` and `var`, inside functions and at the top level of a file.
- The type of the new value, for a list and for an array.
- `.._`, which means the same as `..`.

The following is intentionally left out of scope for this proposal:

- `..` at the start or in the middle of a pattern. That is the [Rest Position Proposal]. Until it is built, `..rest` has to be last, as `..` is today.
- A pattern after `..`, as in `[a, ..[b, c]]`. Only a name, or `_`, can follow.
- `..` in tuple and struct patterns ([Q-tuple-rest] in the [Rest Position Proposal]).
- `..` in a list or array literal, as in `[0, ..rest]` ([Q-spread-literal]).

### What the name holds

- **A list gives a list.** `[first, ..rest]` on a `[i64]` makes `rest` a `[i64]`.
- **An array gives an array that is shorter.** The length of an array is part of its type, and the type checker knows how many items the pattern names. `[a, ..rest]` on a `[string; 8]` makes `rest` a `[string; 7]`. If the pattern names every item, the rest is `[T; 0]`, which is an empty array. The reasons are in [Q-rest-type].
- **It is a new value.** The items are copied into it. A change to `rest`, such as `@list_push(rest, 5)`, does not change the list that was taken apart. This is also how `@list_slice` and `.slice` behave. It costs time in proportion to the number of items in the rest.
- **It follows `let` and `var`.** With `let`, `rest` cannot be assigned to. With `var` it can, to a value of the same type. For an array, that is an array of the same length.
- **It can be empty.** `let [a, b, ..rest] = [1, 2];` makes `rest` an empty array. A list of two items gives an empty list.
- **The length check does not change.** A pattern with `..` already means "at least this many items", counted from the named items only. The rest is not counted, because it can be empty. A value that is too short fails as it does today:

```
Expected an array with at least 3 items, got [i64; 2].
Expected a list with at least 2 items, got a list with 1 item.
```

- **An array whose length is a parameter** has no length that the checker can subtract from. This is only possible in the standard library. `..rest` on one is a compile error: `Can't take the rest of an array whose length is not known.` A bare `..` on it still works.

`..` followed by `_` is the same as `..` alone. The wildcard takes no value, so nothing is copied.

```kirby
fun main(): unit {
    let list: [i64] = [1, 2, 3];
    let [first, .._] = list;

    @println(first);   // 1
}
```

### Implementation Plan

#### Part 1: Parser and AST

- In `arrayPattern` in `src/parser.c`, after `..`, if the next token is an identifier, read it as the name of the rest. `_` is read as a wildcard, so it means no rest name. Anything else after `..` is as it is today: a `,` or `]`. The error `A '..' has to be the last item of an array pattern.` stays for anything that comes after the rest, with or without a name.
- `PatternArrayNode` in `src/ast.h` gets one new field. The name is a `NODE_PATTERN_NAME`, so `astPatternForEachName`, the definite assignment pass and the top level check find it with no change except to visit the field.

```diff
 typedef struct {
   AstNode **items;
   int count;
   // Ends with `..`, which takes any items that are left
   bool hasRest;
+  // The name after `..`, or NULL. A `NODE_PATTERN_NAME`
+  AstNode *rest;
   // Set by the type checker. True when the length of the value is only known
   // when the program runs, which is every list.
   bool checkLength;
 } PatternArrayNode;
```

- `printNode` in `src/ast.c` prints the rest with its name: `(pattern-array a ..rest)`.

#### Part 2: Type checker

- `typchkCheckArrayPattern` in `src/typecheck.c` declares the rest name after the items. For a list its type is the type of the value. For an array it is `typeArray(elementType, length - count)`. The existing length check has already made sure that `length >= count`.
- For an array with a length parameter the checker reports the error above, and declares the name without a type, as it does after any other pattern error.

#### Part 3: Compiler and VM

- One new instruction, `OP_GET_REST`, appended to the end of the table in `src/opcode.h` (56 on the `from_commit`). Its operand is the number of items to skip from the front, which is the number of named items. It pops a list or an array and pushes a new one of the same kind with the items from that position to the end. `opInfo` is `{true, 1, 0, -1, 0}`, the same as `OP_GET_FIXED_INDEX`.
- `compilePatternFrom` in `src/compiler.c` handles the rest name after the items, with the same call as every item, `compilePatternPart(pa->rest, slot, isMutable, OP_GET_REST, (uint8_t)pa->count, line)`. No part of `compilePatternPart` changes.
- In `src/vm.c` the new list or array is made while the source is still on the stack, so the garbage collector can not free it. `kirby-test` runs the collector on every allocation, so a mistake here shows up in the tests.
- The list is a list and the array is an array because the VM looks at the value, not at the type. The type checker has already made sure the two agree.

#### Part 4: Docs and tooling

- `docs/CHANGELOG.md`, and the destructuring section of `docs/TYPES.md` or the book.
- The VS Code grammar already scopes `..` and highlights names in patterns. It needs to show `rest` in `..rest` as a variable.

## Impacts

### Existing Syntax Or Behavior

- `..rest` was a parse error, so no valid program changes meaning.
- The tests `tests/parse/patterns/pattern_array_rest_name_errors.krb` and its `.out` and `.err` are the only existing test of that error. They become a test that parses.
- A pattern still has at most 255 items, and the rest name is not counted. It does use one local, so it counts toward the 255 locals of a function.

### Related Proposals

- [Destructuring Proposal] — Closed. This is the `..rest` of its [What Is Left] table. It changes nothing that is built: `..` alone means what it did.
- [Rest Position Proposal] — the other half of the request. It lets `..` go anywhere, and with it `..name`. `OP_GET_REST` gets a second operand there, the number of items to leave at the end.
- [Pattern Matching Proposal] — [Q-rest-position] asked for this, and this proposal answers the part about a name. `[] => ..., [first, ..rest] => ...` is then a way to take a list apart in an arm. An arm `[first, ..rest]` fits every list that has one item or more, so with `[]` it covers every list.
- [Lists Proposal] — Closed. Its natives that make a new value from an array, `@arr_slice` and `@arr_concat`, return a list "because the length of the result isn't a length the type system can work out". For `..rest` it is, because the pattern is written in the source, and the result is an array.
- [List Literals Proposal] — Draft. It makes a bare `[1, 2, 3]` a list. The examples here that rely on a bare literal being an array, such as `let [a, ..rest] = [1, 2, 3];` giving a `[i64; 2]`, then give a `[i64]`, and need `; _` to stay arrays.
- [Mut Proposal] — the rest is a new value that the original does not share, so a `mut` list that is taken apart does not make `rest` `mut`. That follows the recommended answer of [Mut Proposal Q-patterns].
- [Default In Place Proposal] — a struct literal can end with `..Default.default()`. There `..` and what follows it supply values. Here they take values. The two stand in an expression and in a pattern, so the parser never confuses them.
- [Ranges Proposal] — `..` between two expressions is a range. `..rest` in a pattern is read by `arrayPattern`, not by the expression parser, and a pattern and an expression are never in the same place.
- [Formatter Proposal] — `..rest` is written with no space between `..` and the name.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Language tests go in `tests/run/destructuring/` and the parser tests in `tests/parse/patterns/`. All use `run` or `parse` and `$file`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_array.krb

```kirby
fun main(): unit {
    let abcdefgh: [string; 8] = ["a", "b", "c", "d", "e", "f", "g", "h"];

    let [a, ..rest] = abcdefgh;
    let [b, c, d, e, ..] = rest;

    @println($"{a} {b} {c} {d} {e}");
}
```

###### Expected Outcome

Prints `a b c d e`. The second pattern is checked when the program is compiled, because `rest` is a `[string; 7]`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_list.krb

```kirby
fun main(): unit {
    let numbers: [i64] = [1, 2, 3, 4];
    let [first, ..others] = numbers;

    @println(first);
    @println(others);
}
```

###### Expected Outcome

Prints `1` and then `[2, 3, 4]`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_array_length_errors.krb

```kirby
fun main(): unit {
    let [a, ..rest] = [1, 2, 3];
    let [x, y, z] = rest;

    @println(z);
}
```

###### Expected Outcome

Does not compile. `rest` is a `[i64; 2]`, so the error is `Expected an array with 3 items, got [i64; 2].` Exit code 65.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_empty_array.krb

```kirby
fun main(): unit {
    let [a, b, ..rest] = [1, 2];

    @println(a + b);
    @println(rest);
}
```

###### Expected Outcome

Prints `3` and `[]`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_empty_list.krb

```kirby
fun main(): unit {
    let list: [i64] = [1];
    let [first, ..rest] = list;

    @println(first);
    @println(rest);
}
```

###### Expected Outcome

Prints `1` and `[]`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_list_too_short_errors.krb

```kirby
fun main(): unit {
    let list: [i64] = [1];
    let [a, b, ..rest] = list;

    @println("not reached");
}
```

###### Expected Outcome

The program stops with `Expected a list with at least 2 items, got a list with 1 item.` and exit code 70. The rest does not count toward the 2.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_array_too_short_errors.krb

```kirby
fun main(): unit {
    let [a, b, ..rest] = [1];
}
```

###### Expected Outcome

Does not compile: `Expected an array with at least 2 items, got [i64; 1].` Exit code 65.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_is_a_copy.krb

```kirby
fun main(): unit {
    let list: [i64] = [1, 2, 3];
    let [a, ..rest] = list;

    @list_push(rest, 4);

    @println(list);
    @println(rest);
}
```

###### Expected Outcome

Prints `[1, 2, 3]` and `[2, 3, 4]`. Adding to the rest does not change the list.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_var_assignable.krb

```kirby
fun main(): unit {
    let list: [i64] = [1, 2, 3];
    var [a, ..rest] = list;

    rest = [9];

    @println(rest);
}
```

###### Expected Outcome

Prints `[9]`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_let_immutable_errors.krb

```kirby
fun main(): unit {
    let list: [i64] = [1, 2, 3];
    let [a, ..rest] = list;

    rest = [9];
}
```

###### Expected Outcome

Does not compile. The error is the one `destructure_array_let_immutable_errors.krb` has for a name from a `let` pattern, now for `rest`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_nested.krb

```kirby
fun main(): unit {
    let rows: [[i64]] = [[1, 2, 3], [4, 5], [6]];
    let [[a, ..inner], ..outer] = rows;

    @println(a);
    @println(inner);
    @println(outer);
}
```

###### Expected Outcome

Prints `1`, `[2, 3]` and `[[4, 5], [6]]`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_top_level.krb

```kirby
let [a, ..rest] = [1, 2, 3, 4];

fun main(): unit {
    @println(a);
    @println(rest);
}
```

###### Expected Outcome

Prints `1` and `[2, 3, 4]`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_wildcard.krb

```kirby
fun main(): unit {
    let list: [i64] = [1, 2, 3];
    let [first, .._] = list;

    @println(first);
}
```

###### Expected Outcome

Prints `1`. The bytecode listing in the `.err` snapshot shows no `OP_GET_REST`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_name_twice_errors.krb

```kirby
fun main(): unit {
    let list: [i64] = [1, 2, 3];
    let [a, ..a] = list;
}
```

###### Expected Outcome

Does not compile: `Already declared in this scope.`, as for any name used twice in a pattern.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_in_tuple_errors.krb

```kirby
fun main(): unit {
    let (a, ..rest) = (1, 2);
}
```

###### Expected Outcome

Does not compile: `Expect a pattern.` at `..`, as for a bare `..` in a tuple pattern today.

##### CHANGED: tests/parse/patterns/pattern_array_rest_name_errors.krb

Renamed to `pattern_array_rest_name.krb`. The program, `let [a, ..rest] = values;`, is the same. It is no longer an error, so the other files change:

```diff
-(let (pattern-array a ..))
+(let (pattern-array a ..rest) values)
```

The `.err` file is empty and the exit code is 0.

###### Expected Outcome

The syntax tree shows the name after `..`.

##### NEW: tests/parse/patterns/pattern_array_rest_name_not_last_errors.krb

```kirby
let [..rest, a] = values;
```

###### Expected Outcome

`[./tests/parse/patterns/pattern_array_rest_name_not_last_errors.krb:1:14] Error at 'a': A '..' has to be the last item of an array pattern.` The rest name is read, and then the `,` and `a` are the error. This test is removed when the [Rest Position Proposal] is built.

##### NEW: tests/parse/patterns/pattern_array_rest_wildcard.krb

```kirby
let [a, .._] = values;
```

###### Expected Outcome

`(let (pattern-array a ..) values)`. The same as `[a, ..]`.

##### NEW: tests/parse/patterns/pattern_array_rest_pattern_errors.krb

```kirby
let [a, ..[b, c]] = values;
```

###### Expected Outcome

`[./tests/parse/patterns/pattern_array_rest_pattern_errors.krb:1:11] Error at '[': A '..' has to be the last item of an array pattern.` Only a name can follow `..`.

## Questions

### **Q-syntax:** How is the rest written?

<!-- [Q-syntax]: #q-syntax-how-is-the-rest-written -->

**Status:** Answered

Other languages that name the leftover items use different spellings: Rust writes `rest @ ..`, JavaScript writes `...rest`, Python writes `*rest`, and Elixir and Haskell take the first item off with `[head | tail]` and `head : tail`. Kirby already has a token `..` for the rest. A single `|` is a scanner error today, and `@` at the start of a word means a native function.

Options: (a) `..rest`, the `..` followed by the name. (b) `rest @ ..`, as in Rust. It keeps the `..` as a pattern of its own, but it needs `@` in patterns, which is a native function prefix at the start of a word (see [Pattern Matching Proposal], "Some pattern symbols are not tokens"). (c) `...rest` with a new three dot token. A second, longer token for the same idea.

#### Answer

(a), as in the request. No new token, and it reads as "the items from here on". It looks like the `..Default.default()` that a struct literal can end with ([Default In Place Proposal]), where a name or value also follows `..`.

### **Q-rest-type:** Is the rest of an array an array or a list?

<!-- [Q-rest-type]: #q-rest-type-is-the-rest-of-an-array-an-array-or-a-list -->

**Status:** Open

Options: (a) An array with the length worked out, `[T; n - k]`. A list stays a list. The type checker knows `n` and `k`, so this is one subtraction, and it is what Rust does for `[5, subarray @ ..]` on an array. The `let [b, c, d, e, ..] = rest;` of the sketch is then checked when the program is compiled, and `let [x, y, z] = rest;` is a compile error. (b) A list, as `@arr_slice` gives. The type is the same for a list and an array, so there is one rule. But every later pattern on `rest` is checked when the program runs, and the length the type had is gone.

The cost of (a) is the array whose length is a parameter, which has no number to subtract from. It is only the standard library, and the answer here is a compile error for `..rest` on it. (b) has no such case.

The lean is (a). A fixed size array is chosen when the length matters, and a pattern that throws that away is a surprise.

### **Q-spread-literal:** Should `..` also work in a list or array literal?

<!-- [Q-spread-literal]: #q-spread-literal-should--also-work-in-a-list-or-array-literal -->

**Status:** Open

The request calls `..` a spread operator, and a spread in the other direction is `[0, ..rest]`, which builds a new list from a name and more items. JavaScript writes it `[0, ...rest]` and Python writes `[0, *rest]`. It is not needed to take a value apart, and it is a new kind of expression, with questions of its own: what is the type of `[..a, ..b]` when both are arrays of different lengths, and does it copy. Today it is `Expect expression.` at the `..`.

Options: (a) Not in this proposal. Patterns only. (b) Add it to this proposal. (c) A proposal of its own, after this one. The two read the same way, `..x` means "the items of x", so (c) can follow without changing this one.

The lean is (c).

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the proposed changes in this document
- **Rest**: The `..` in a list or array pattern. It stands for all the items that the other parts of the pattern do not take.
- **Rest name**: The name after `..`, as in `rest` in `[first, ..rest]`. It holds the items the rest stands for.
- **Pattern**: A description of the shape of a value, written with names where the pieces should go. See the [Destructuring Proposal].
- **Array**: A fixed size sequence whose length is part of its type, `[T; 3]`.
- **List**: A sequence that can change length, `[T]`.
- **Wildcard**: The pattern `_`. It takes a value and does not name it.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[What Is Left]: ../destructuring/PROPOSAL.md#what-is-left
[Rest Position Proposal]: ../rest-position/PROPOSAL.md
[Q-tuple-rest]: ../rest-position/PROPOSAL.md#q-tuple-rest-can--go-in-a-tuple-pattern
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Q-rest-position]: ../pattern-matching/PROPOSAL.md#q-where-can--go-in-a-pattern-and-can-it-have-a-name
[Lists Proposal]: ../lists/PROPOSAL.md
[List Literals Proposal]: ../list-literals/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Mut Proposal Q-patterns]: ../mut/PROPOSAL.md#q-patterns-is-a-name-from-a-pattern-mut
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
[Ranges Proposal]: ../ranges/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md

<!-- Questions -->

[Q-syntax]: #q-syntax-how-is-the-rest-written
[Q-rest-type]: #q-rest-type-is-the-rest-of-an-array-an-array-or-a-list
[Q-spread-literal]: #q-spread-literal-should--also-work-in-a-list-or-array-literal
