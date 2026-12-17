---
status: Draft # Draft | Closed
category: feature # epic | feature | tooling | experimental. See ROADMAP.md
created: 2026-12-05
from_commit: ee4518c2 # Commit kirbylang at time of proposal creation/update.
---

# Proposal: Rest Position

This proposal lets `..` stand anywhere in a list or array pattern, not only at the end. `[first, .., last]` takes the first item and the last item and ignores what is between them.

```kirby
fun main(): unit {
    let abcdefgh: [string; 8] = ["a", "b", "c", "d", "e", "f", "g", "h"];

    let [first, .., last] = abcdefgh;

    @println($"{first} and {last}");   // a and h
}
```

It is half of one request. The other half is the [Rest Binding Proposal], which gives a name to the items that `..` stands for. The two do not depend on each other, and the last section of [Proposed Changes](#proposed-changes) says what they do together.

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

A list or array pattern can only end with `..`. The sketch above, and the other places `..` could go, are parse errors today:

```
let [first, .., last] = abcdefgh;   // Error at 'last': A '..' has to be the last item of an array pattern.
let [.., last] = abcdefgh;          // Error at 'last': A '..' has to be the last item of an array pattern.
let [a, .., b, ..] = abcdefgh;      // Error at 'b': A '..' has to be the last item of an array pattern.
```

To read the last item the program has to count, either with a number it has to know (`abcdefgh[7]`) or, for a list, with its length (`list[list.len() - 1]`). The pattern has no way to say "the last one", even though "the first one" is `[first, ..]`.

The [Destructuring Proposal] left this open ([Q-rest-position] in the [Pattern Matching Proposal]). The reason given there is a real one: an item at the start is at a fixed position, and an item at the end is at a position that depends on the length. For an array the length is in its type. For a list it is only known when the program runs, so reading from the end needs an instruction that counts from the end.

## Proposed Changes

`..` can be anywhere in a list or array pattern, once. The parts before it are matched from the start of the value, and the parts after it are matched from the end.

```kirby
fun main(): unit {
    let numbers: [i64] = [1, 2, 3, 4, 5, 6];

    let [.., y, z] = numbers;          // the last two
    let [a, b, .., c] = numbers;       // the first two and the last one
    let [_, .., _] = numbers;          // needs at least 2 items, takes nothing

    @println(y + z);                   // 11
    @println(a + b + c);               // 9
}
```

### Goals and Non Goals

What this proposal covers:

- `..` at the start, in the middle, or at the end of a list or array pattern, once.
- The length rule, for arrays and lists.
- What `..name` means in each position, once the [Rest Binding Proposal] is built.

The following is intentionally left out of scope for this proposal:

- `..` in tuple and struct patterns ([Q-tuple-rest]).
- A name for the rest. That is the [Rest Binding Proposal].
- Anything about where `..` can go outside a pattern.

### The rules

- **One `..` per pattern.** A second one is a parse error: `A pattern can only have one '..'.`, reported at the second `..`. The count of items on each side would not be known otherwise.
- **The length rule is the one `..` already has, counted over all the named items.** `[a, .., b]` needs at least 2 items, because `a` and `b` can not be the same item. `[a, .., b]` on an array of two items fits, and the `..` stands for nothing. A value that is too short fails as it does today, an array when the program is compiled and a list when it runs:

```
Expected an array with at least 2 items, got [i64; 1].
Expected a list with at least 2 items, got a list with 1 item.
```

- **Names are declared in the order they are written**, so `[a, .., b]` declares `a` and then `b`. The length check runs first, before any name is read, as it does now.
- **`[..]`, `[a, ..]` and `[a, b, ..]` are unchanged.**
- **A trailing comma is still allowed** after the last item, whether it is `..` or not: `[.., last,]`. Kirby allows one wherever commas separate items ([Trailing Commas Proposal]). A comma after a final `..` is not needed, and the [Linter Proposal] will warn about it ([Q-rest-comma] there).
- **`_` works as it does elsewhere.** `[_, .., _]` takes no value, and still checks the length.

With the [Rest Binding Proposal], a name can follow `..` anywhere, and it holds the items between the parts before and after:

```kirby
fun main(): unit {
    let numbers: [i64] = [1, 2, 3, 4];

    let [first, ..middle, last] = numbers;
    let [..init, end] = numbers;

    @println(middle);   // [2, 3]
    @println(init);     // [1, 2, 3]
}
```

For an array `[T; n]` with `k` named items the rest is `[T; n - k]`, wherever the `..` is.

### Implementation Plan

#### Part 1: Parser and AST

- `arrayPattern` in `src/parser.c` stops treating `..` as the end of the pattern. It reads it as a part of the list, remembers where it was, and carries on. A second `..` is the error above. The error `A '..' has to be the last item of an array pattern.` is removed.
- `PatternArrayNode` keeps `items` in the order they are written, without the `..`, and records where the `..` was:

```diff
 typedef struct {
   AstNode **items;
   int count;
-  // Ends with `..`, which takes any items that are left
+  // Has a `..`, which takes any items that are left
   bool hasRest;
+  // The number of items written before `..`. Equal to `count` when `..` is last.
+  int restIndex;
   // Set by the type checker. True when the length of the value is only known
   // when the program runs, which is every list.
   bool checkLength;
 } PatternArrayNode;
```

- `printNode` in `src/ast.c` prints `..` between the items where it was written, so `[a, .., b]` prints `(pattern-array a .. b)`.

#### Part 2: Type checker

- None for the length check. It compares `count`, which is the number of named items on both sides, and that is what it should compare. Each item is checked against the item type of the value, as now.
- With the [Rest Binding Proposal], the type of the rest is `[T; n - count]` for an array, wherever the `..` is.

#### Part 3: Compiler and VM

- One new instruction, `OP_GET_FIXED_INDEX_FROM_END`, appended to the end of the table in `src/opcode.h`. Its operand is how many items from the end to read, so 1 is the last item. It is like `OP_GET_FIXED_INDEX`, which pops a list or array and pushes the item at a given index, with the index counted from the end. `opInfo` is `{true, 1, 0, -1, 0}`, the same as `OP_GET_FIXED_INDEX`.
- `compilePatternFrom` in `src/compiler.c` reads item `i` of `count` items like this. An item before the `..` (`i < restIndex`) uses `OP_GET_FIXED_INDEX` with operand `i`. An item after it uses `OP_GET_FIXED_INDEX_FROM_END` with operand `count - i`. For `[first, .., last]`, `first` is `i = 0` with operand 0, and `last` is `i = 1` with operand `1`. For `[.., y, z]`, `y` has operand 2 and `z` operand 1.
- The length check is the one that exists. `OP_ASSERT_MIN_LENGTH` takes `count`, and is emitted when `hasRest` is set, as now.
- The coverage check of `match` (`src/match_check.c`, `MATCH_PATTERN_LIST`) reads a list pattern as items from the front, followed by a rest. A pattern with items after the `..` has to put those items at the end of a list of each length, in `specializeRow`, and a pattern's smallest length is its items before and after the `..` together. Without that the arms `[]`, `[x]` and `[first, .., last]` would not be seen to cover every list.
- A list and an array both use the new instruction. For an array the type checker knows the length, so the compiler could turn it into a plain index. It does not. One path is less to test, and an index counted from the front would not fit in the instruction's one byte for an array of more than 255 items.
- With the [Rest Binding Proposal], `OP_GET_REST` gets a second operand, the number of items to leave at the end, which is `count - restIndex`. The first operand is `restIndex`, not `count`. The rest name is declared where the `..` was written. `compilePatternPart` needs a variant that takes two operand bytes.

#### Part 4: Docs and tooling

- `docs/TYPES.md` says `..` has to be last. It is changed, and so is `docs/CHANGELOG.md`.
- The VS Code grammar already scopes `..`. It needs no change.
- The [Formatter Proposal] prints `..` like any other item in a pattern, with a space after each comma.

## Impacts

### Existing Syntax Or Behavior

- `..` anywhere but last was a parse error, so no valid program changes meaning.
- Three existing parse tests assert the old errors. They are in the Testing Plan below.
- `docs/TYPES.md` and `docs/CHANGELOG.md` say `..` has to be the last item.

### Related Proposals

- [Destructuring Proposal] — Closed. Its [What Is Left] table has this row. `..` at the end means what it did.
- [Rest Binding Proposal] — the other half. With both built, `[first, ..middle, last]` works. If that one is built first, `OP_GET_REST` has one operand and this proposal adds the second, and its test `pattern_array_rest_name_not_last_errors.krb` is removed here. If this one is built first, the instruction has both operands from the start.
- [Pattern Matching Proposal] — [Q-rest-position] asked for this. In `match`, an arm `[first, .., last]` fits any list of two items or more, and `[x]` covers the one item case, so the arms `[]`, `[x]` and `[first, .., last]` cover every list.
- [Tuple Structs Proposal] — its patterns say `..` is not allowed, "as in tuple and struct patterns". That stays true unless [Q-tuple-rest] is answered yes.
- [Lists Proposal] — Closed. A list `[T]` has no length in its type, so a pattern with `..` on a list always needs the run time check, as it does today.
- [Ranges Proposal] — `..` between two expressions is a range. A pattern and an expression are never in the same place, so `[a, .., b]` is not read as a range.
- [Formatter Proposal] — see Part 4.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Language tests go in `tests/run/destructuring/` and the parser tests in `tests/parse/patterns/`. All use `run` or `parse` and `$file`.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_array.krb

```kirby
fun main(): unit {
    let abcdefgh: [string; 8] = ["a", "b", "c", "d", "e", "f", "g", "h"];

    let [first, .., last] = abcdefgh;

    @println($"{first} and {last}");
}
```

###### Expected Outcome

Prints `a and h`.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_list.krb

```kirby
fun main(): unit {
    let numbers: [i64] = [1, 2, 3, 4];
    let [first, .., last] = numbers;

    @println(first);
    @println(last);
}
```

###### Expected Outcome

Prints `1` and `4`. The bytecode listing shows `OP_ASSERT_MIN_LENGTH 2`, then `OP_GET_FIXED_INDEX 0` and `OP_GET_FIXED_INDEX_FROM_END 1`.

##### NEW: tests/run/destructuring/destructure_array_rest_first.krb

```kirby
fun main(): unit {
    let numbers: [i64] = [1, 2, 3];
    let [.., last] = numbers;

    @println(last);
}
```

###### Expected Outcome

Prints `3`.

##### NEW: tests/run/destructuring/destructure_array_rest_last_two.krb

```kirby
fun main(): unit {
    let numbers: [i64] = [1, 2, 3, 4];
    let [.., y, z] = numbers;

    @println(y);
    @println(z);
}
```

###### Expected Outcome

Prints `3` and `4`. `y` is read with `OP_GET_FIXED_INDEX_FROM_END 2` and `z` with `OP_GET_FIXED_INDEX_FROM_END 1`.

##### NEW: tests/run/destructuring/destructure_array_rest_both_sides.krb

```kirby
fun main(): unit {
    let numbers = [1, 2, 3, 4, 5, 6];
    let [a, b, .., y, z] = numbers;

    @println($"{a} {b} {y} {z}");
}
```

###### Expected Outcome

Prints `1 2 5 6`. `numbers` is an array of 6 items, so the pattern is checked when the program is compiled.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_exact_fit.krb

```kirby
fun main(): unit {
    let [a, .., b] = [1, 2];

    @println(a);
    @println(b);
}
```

###### Expected Outcome

Prints `1` and `2`. The `..` stands for no items.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_one_item_errors.krb

```kirby
fun main(): unit {
    let list: [i64] = [1];
    let [a, .., b] = list;

    @println("not reached");
}
```

###### Expected Outcome

The program stops with `Expected a list with at least 2 items, got a list with 1 item.` and exit code 70. One item can not be both `a` and `b`.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_array_too_short_errors.krb

```kirby
fun main(): unit {
    let [a, .., b] = [1];
}
```

###### Expected Outcome

Does not compile: `Expected an array with at least 2 items, got [i64; 1].` Exit code 65.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_wildcards.krb

```kirby
fun main(): unit {
    let list: [i64] = [1, 2, 3];
    let [_, .., last] = list;

    @println(last);
}
```

###### Expected Outcome

Prints `3`.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_nested.krb

```kirby
fun main(): unit {
    let rows: [[i64]] = [[1, 2, 3], [4, 5], [6, 7, 8, 9]];
    let [[a, .., b], .., [c, .., d]] = rows;

    @println($"{a} {b} {c} {d}");
}
```

###### Expected Outcome

Prints `1 3 6 9`.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_var_assignable.krb

```kirby
fun main(): unit {
    let list: [i64] = [1, 2, 3];
    var [.., last] = list;

    last = 10;

    @println(last);
    @println(list[2]);
}
```

###### Expected Outcome

Prints `10` and `3`. Taking the item apart does not change the list.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_top_level.krb

```kirby
let [first, .., last] = [1, 2, 3, 4];

fun main(): unit {
    @println(first + last);
}
```

###### Expected Outcome

Prints `5`.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_long_list.krb

```kirby
fun main(): unit {
    let list: [i64] = [];
    var i = 0;

    while (i < 300) {
        @list_push(list, i);
        i = i + 1;
    }

    let [first, .., last] = list;

    @println(first);
    @println(last);
}
```

###### Expected Outcome

Prints `0` and `299`. The list is longer than the one byte an operand has, so this fails if an index counted from the front were used.

##### NEW: tests/run/destructuring/destructure_array_rest_middle_in_tuple_errors.krb

```kirby
fun main(): unit {
    let (a, .., b) = (1, 2, 3);
}
```

###### Expected Outcome

Does not compile: `Expect a pattern.` at `..`, as today ([Q-tuple-rest]).

##### NEW: tests/run/destructuring/destructure_array_rest_binding_middle.krb

Needs the [Rest Binding Proposal].

```kirby
fun main(): unit {
    let numbers: [i64] = [1, 2, 3, 4];

    let [first, ..middle, last] = numbers;
    let [..init, end] = numbers;

    @println($"{first} {last} {end}");
    @println(middle);
    @println(init);
}
```

###### Expected Outcome

Prints `1 4 4`, `[2, 3]` and `[1, 2, 3]`.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_middle_array.krb

Needs the [Rest Binding Proposal].

```kirby
fun main(): unit {
    let [a, ..middle, z] = [1, 2, 3, 4];
    let [p, q] = middle;

    @println(p + q);
}
```

###### Expected Outcome

Prints `5`. `middle` is a `[i64; 2]`, so the second pattern is checked when the program is compiled.

##### NEW: tests/run/destructuring/destructure_array_rest_binding_middle_empty.krb

Needs the [Rest Binding Proposal].

```kirby
fun main(): unit {
    let [a, ..middle, b] = [1, 2];

    @println(middle);
}
```

###### Expected Outcome

Prints `[]`.

##### CHANGED: tests/parse/patterns/pattern_array_rest_first_errors.krb

Renamed to `pattern_array_rest_first.krb`. The program, `let [.., a] = values;`, is the same. It parses now:

```diff
-(let (pattern-array ..))
+(let (pattern-array .. a) values)
```

The `.err` file is empty and the exit code is 0.

##### CHANGED: tests/parse/patterns/pattern_array_rest_not_last_errors.krb

Renamed to `pattern_array_rest_middle.krb`. The program, `let [a, .., b] = values;`, is the same:

```diff
-(let (pattern-array a ..))
+(let (pattern-array a .. b) values)
```

The `.err` file is empty and the exit code is 0.

##### CHANGED: tests/parse/patterns/pattern_array_rest_twice_errors.krb

The program, `let [a, .., ..] = values;`, is the same. The error is a different one, at the same place:

```diff
-[./tests/parse/patterns/pattern_array_rest_twice_errors.krb:1:13] Error at '..': A '..' has to be the last item of an array pattern.
+[./tests/parse/patterns/pattern_array_rest_twice_errors.krb:1:13] Error at '..': A pattern can only have one '..'.
```

##### NEW: tests/parse/patterns/pattern_array_rest_twice_apart_errors.krb

```kirby
let [a, .., b, ..] = values;
```

###### Expected Outcome

`[./tests/parse/patterns/pattern_array_rest_twice_apart_errors.krb:1:16] Error at '..': A pattern can only have one '..'.` at the second `..`.

##### NEW: tests/parse/patterns/pattern_array_rest_middle_trailing_comma.krb

```kirby
let [a, .., b,] = values;
```

###### Expected Outcome

`(let (pattern-array a .. b) values)`.

##### NEW: tests/parse/patterns/pattern_array_rest_middle_nested.krb

```kirby
var [[a, .., b], .., c] = values;
```

###### Expected Outcome

`(var (pattern-array (pattern-array a .. b) .. c) values)`.

## Questions

### **Q-tuple-rest:** Can `..` go in a tuple pattern?

<!-- [Q-tuple-rest]: #q-tuple-rest-can--go-in-a-tuple-pattern -->

**Status:** Open

The request is about list and array patterns, and a tuple or struct pattern stays as the [Destructuring Proposal] built it: every item or field is listed. Rust allows `(first, .., last)` for a tuple. For a tuple the size is in the type, so no check and no new instruction are needed: the compiler turns each position after the `..` into an index with `OP_GET_TUPLE_ITEM`. It is the parser and the type checker that would change.

A struct is a different case. `Point { x, .. }`, meaning "ignore the other fields", was left out on purpose by [Q-partial] in the [Destructuring Proposal]: a field added to the struct later is still an error in every pattern that takes it apart, so none is missed. That reason does not apply to a tuple, whose size can not change without changing its type.

Options: (a) No. Tuples and structs stay as they are. (b) Tuples, but not structs. (c) Both.

A variant pattern, `Shape::Color(red, ..)` or `Shape::Rect { width, .. }`, was built with every value listed, as a tuple or struct pattern is, so whatever answers this question for those answers it for a variant too ([PR #254]).

The lean is (a) for this proposal, and (b) as a small proposal later if tuples with many items turn up. The answer changes one sentence in the [Tuple Structs Proposal], whose patterns would follow tuple patterns.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

<!-- The glossary should be towards the bottom of the document -->

- **Changes**: Changes refer to the proposed changes in this document
- **Rest**: The `..` in a list or array pattern. It stands for all the items that the other parts of the pattern do not take.
- **Pattern**: A description of the shape of a value, written with names where the pieces should go. See the [Destructuring Proposal].
- **Array**: A fixed size sequence whose length is part of its type, `[T; 3]`.
- **List**: A sequence that can change length, `[T]`.
- **Wildcard**: The pattern `_`. It takes a value and does not name it.
- **Counted from the end**: A position written as "this many items before the end", where 1 is the last item.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[What Is Left]: ../destructuring/PROPOSAL.md#what-is-left
[Q-partial]: ../destructuring/PROPOSAL.md#q-must-a-pattern-list-every-field-and-every-item
[Rest Binding Proposal]: ../rest-binding/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Q-rest-position]: ../pattern-matching/PROPOSAL.md#q-where-can--go-in-a-pattern-and-can-it-have-a-name
[Tuple Structs Proposal]: ../tuple-structs/PROPOSAL.md
[Lists Proposal]: ../lists/PROPOSAL.md
[Ranges Proposal]: ../ranges/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Trailing Commas Proposal]: ../trailing-commas/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Q-rest-comma]: ../trailing-commas/PROPOSAL.md#q-rest-comma-should-a-comma-after--be-allowed-anywhere

<!-- Questions -->

[Q-tuple-rest]: #q-tuple-rest-can--go-in-a-tuple-pattern

<!-- External -->

[PR #254]: https://github.com/kirbylang/kirbylang/pull/254
