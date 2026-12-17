---
status: Draft
category: feature
created: 2026-12-05
from_commit: ee4518c2
---

# Proposal: List Literals By Default

A literal such as `[1, 2, 3]` is a fixed size array today, and a program has to write a type to get a list. This proposal turns that around. A bare literal is a **list**, and a fixed size array is written with a marker at the end of the literal: `[1, 2, 3; _]`.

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

Kirby has two sequence types: a list `[T]` that can grow, and an array `[T; n]` whose length is part of its type ([Lists Proposal]). A literal is written the same for both, and the type checker picks one. With no type expected, it picks an array ([Q-literal-default]). Everything below was run against the commit in `from_commit`.

**The common type needs an annotation.** A list is what most programs want, and it is the one that has to be asked for:

```kirby
fun main(): unit {
    let xs = [1, 2, 3];
    @list_push(xs, 4);
}
```

```text
[main.krb:3:16] Error: Expected [_], got [i64; 3].
```

The fix is `let xs: [i64] = [1, 2, 3];`. The error shows `[_]` for the expected type, and says nothing about why the literal is not a list.

**The length sticks to the variable.** The length is part of the type, so a variable that holds a literal can only hold literals of the same length:

```kirby
var xs = [1, 2];
xs = [3, 4, 5];
```

```text
[main.krb:3:10] Error: Expected [i64; 2], got an array literal with 3 items. 'xs' is [i64; 2].
```

**Two literals of different lengths are different types.** These fail for the same reason:

```kirby
let c = true;
let l = if (c) { [1, 2] } else { [3] };
// Error: if/else branches must produce the same type, got [i64; 2] and [i64; 1].

let rows = [[1, 2], [3]];
// Error: Expected [i64; 2], got an array literal with 1 item.
```

Languages split on which type a bare literal gets. In Python, JavaScript and Swift it is the growable one. In Rust and Zig it is the fixed size one, and a growable one has to be asked for (`vec![1, 2, 3]` in Rust). Kirby today is in the second group, but a list has no short form at all. It needs a type written out. Languages that make the bare literal fixed size still have a short way to say "a fixed size array whose length is the number of items": Zig writes `[_]u8{ 1, 2, 3 }` and Go writes `[...]int{1, 2, 3}`. The marker in this proposal is that short form, and it moves the bare literal to the growable type.

## Proposed Changes

A literal with items and no expected type is a list. A literal that ends with `; _` is an array whose length is its item count:

```kirby
// Before
let numbers = [1, 2, 3, 4];                         // Array: [i64; 4]
let fruits: [string] = ["apple", "banana", "cherry"]; // List: [string]

// After
let numbers = [1, 2, 3, 4; _];                      // Array: [i64; 4]
let fruits = ["apple", "banana", "cherry"];         // List: [string]
```

The type that a literal gets, after this proposal:

| Written | Expected type | Type of the literal |
| --- | --- | --- |
| `[1, 2, 3]` | none | `[i64]`, a list |
| `[1, 2, 3; _]` | none | `[i64; 3]`, an array |
| `[1, 2, 3]` | `[i64]` | a list (no change) |
| `[1, 2, 3]` | `[i64; 3]` | an array, and the count has to match (no change, [Q-expected-array]) |
| `[1, 2, 3; _]` | `[i64; 3]` | an array, and the count has to match |
| `[1, 2, 3; _]` | `[i64]` | a type error |
| `[]` | none | a type error: the item type is not known (no change) |
| `[]` | `[i64]` or `[i64; 0]` | a list, or an array (no change) |

The `_` stands for the length, which the checker fills in. It is the same `_` that error messages already print for a length that is not filled in yet, such as `Expected [_; _], got [i64].`

### Goals and Non Goals

What this proposal covers:

- A bare literal with items and no expected type is a list.
- `; _` after the items of a literal makes it an array.
- The same literal still takes its type from an expected type, as it does today.
- A literal given to an array native, such as `@arr_len([1, 2, 3])`, keeps working.
- Moving the existing tests, docs and examples to the new rule.

The following is intentionally left out of scope for this proposal:

- A number after the `;`, such as `[1, 2, 3; 3]` ([Q-explicit-length]), and a repeat literal such as `[0; 100]` ([Q-repeat]).
- `_` as a length in a type, such as `let a: [i64; _] = [1, 2, 3];` ([Q-type-underscore]).
- Any change to the list and array types, their natives, their methods or their run time objects.
- How a literal that spans several lines is laid out ([Q-layout]).

### Implementation Plan

The two parts are separate changes. Part 1 adds syntax and breaks nothing. Part 2 changes the default and is the breaking one.

#### Part 1: Parse the marker

<!-- [Q1-parse]: #part-1-parse-the-marker -->

Today a literal reads its items and then `]`. In `src/parser.c`, `arrayLiteral` ends with:

```c
  consume(p, TOKEN_RIGHT_BRACKET, "Expect ']' after array elements.");
```

A `;` there is the error `Expect ']' after array elements.`, and the `_` after it is a second error. A sketch of the change, just before that line:

```diff
+  bool writtenAsArray = false;
+
+  if (and.count > 0 && match(p, TOKEN_SEMICOLON)) {
+    // `_` is an ordinary name outside a pattern, so it is read by its text
+    if (check(p, TOKEN_IDENTIFIER) && tokenTextEquals(&p->current, "_"))
+      advance(p);
+    else
+      error_at_current(p, "Expect '_' after ';' in an array literal.");
+    writtenAsArray = true;
+  }
+
   consume(p, TOKEN_RIGHT_BRACKET, "Expect ']' after array elements.");
```

The literal's node, `ArrayNode` in `src/ast.h`, gets a flag next to `isFixedSize`. `isFixedSize` is set by the type checker and says what the literal turned out to be. The new flag is set by the parser and says what the program wrote:

```diff
   int count;
+  /**
+   * Set by the parser when the literal ends with `; _`.
+   */
+  bool writtenAsArray;
   /**
    * Set by the type checker when the literal makes a fixed size array rather
    * than a list.
    */
   bool isFixedSize;
```

The literal needs at least one item, so `[; _]` is not parsed as a marker ([Q-empty-array]). Anything but `_` after the `;` is a parse error, including a number ([Q-explicit-length]).

Before Part 2, a literal with no expected type is already an array, so `; _` changes nothing yet. In the type checker, a literal that is written as an array and has an expected list type is a type error, and the rest is as it is today. This part can land first and shows that the syntax is right before anything is broken.

#### Part 2: A bare literal is a list

<!-- [Q2-default]: #part-2-a-bare-literal-is-a-list -->

The default is set in one function. `typchkInferArray` in `src/typecheck.c` checks a literal that has no expected type, and it ends the way an array does:

```c
  a->isFixedSize = true;
  ...
  return typeArray(elementType, a->count);
```

Both lines change to follow the flag from Part 1:

```diff
-  a->isFixedSize = true;
+  a->isFixedSize = a->writtenAsArray;
   ...
-  return typeArray(elementType, a->count);
+  return a->writtenAsArray ? typeArray(elementType, a->count)
+                           : typeList(elementType);
```

The compiler needs no change. `compileExpr` already emits `OP_ARRAY` or `OP_LIST` from `isFixedSize`:

```c
    emitBytes(arr->isFixedSize ? OP_ARRAY : OP_LIST, (uint8_t)arr->count);
```

One more place has to change, and a quick prototype of only the two lines above shows it. A literal given to a generic native goes through a different path, which infers the literal first. Today it already turns an inferred array into a list when the parameter is a list:

```c
  // A literal given where a list is expected is a list, as with a
  // parameter that has no generic parameters in it.
  if (arg->kind == NODE_ARRAY && param->kind == TYPE_LIST &&
      actual->kind == TYPE_ARRAY) {
    arg->as.array.isFixedSize = false;
    actual = typeList(actual->as.array.elementType);
  }
```

It needs the matching rule the other way, so that `@arr_len([1, 2, 3])` still works and gives `3`. Without it, the prototype reports `Expected [_; _], got [i64].` for that call:

```diff
+  // A literal given where an array is expected is an array
+  if (arg->kind == NODE_ARRAY && param->kind == TYPE_ARRAY &&
+      actual->kind == TYPE_LIST) {
+    arg->as.array.isFixedSize = true;
+    actual = typeArray(actual->as.list.elementType, arg->as.array.count);
+  }
```

A literal that has an expected type is not changed. `typchkCheckInto` already makes it a list or an array from the expected type, which covers annotations, function arguments, return values, struct fields and assignments.

What a program sees afterwards:

- `let xs = [1, 2, 3]; @list_push(xs, 4);` works, and `@typeof(xs)` is `"list"`.
- `var xs = [1, 2]; xs = [3, 4, 5];` works, and so do `if` branches and nested literals of different lengths.
- A variable that holds an array literal needs `; _` for the array natives: `let a = [1, 2, 3; _]; @arr_len(a);`.
- `let [a, b, c] = [1, 2];` is a run time error, `Expected a list with 3 items, got a list with 2 items.`, exit code 70. It is a compile error today. Write `[1, 2; _]` to keep the compile time check.
- An index that is a literal and is past the end of a bare literal, as in `let a = [1]; @println(a[5]);`, is the run time error `Array index out of bounds.` It is the compile error `Index 5 is out of range for [i64; 1].` today.

#### Part 3: Move the tests, docs and examples

<!-- [Q3-migrate]: #part-3-move-the-tests-docs-and-examples -->

Part 2 breaks programs that held a literal in a variable and then used an array native, an array pattern with a length known at compile time, or an index known at compile time. The fix in each is `; _`, which is what a program that wants an array writes:

```diff
 fun main(): unit {
-    let a = [1, 2, 3];
+    let a = [1, 2, 3; _];
     @println(@arr_len(a));
 }
```

A prototype of Part 2 (the two lines above, and nothing else) was run on the whole test suite. 113 of the 1,976 test programs failed, which is 163 snapshot comparisons out of 5,928. The standard library and the programs in `examples/` were not affected. The failures by folder, most to fewest: `tests/run/native_functions`, `tests/run/destructuring`, `tests/run/lists`, `tests/run/primitive_methods`, `tests/run/arrays`, then `tuples`, `strings`, `generics`, `literals`, `block_expressions`, `top_level` and `let`. Two kinds of change are worth knowing about:

- Snapshots that show the bytecode listing change `OP_ARRAY` to `OP_LIST`, such as `tests/run/arrays/fixed_array_gc.krb`. Those programs get `; _` to keep testing arrays.
- Tests of a wrong length lose their error, because two lists of different lengths are the same type. In `tests/run/arrays/array_literal_item_mismatch.krb`, `let i = [[1], [1, 2]];` no longer reports `Expected [i64; 1], got an array literal with 2 items.` These tests get `; _` too.

The docs that describe the old rule change with it: `docs/TYPES.md` ("Arrays", which says "A literal such as `[1, 2, 3]` is an array of that many items, unless its type is asked for" and has the table of `let a = [1, 2, 3]; // [i64; 3]`), `book/src/reference/builtin-functions.md` (the `@arr_copy` example, `let a = [1, 2, 3];`), and a new entry in `docs/CHANGELOG.md`.

## Impacts

### Existing Syntax Or Behavior

- **Breaking: an unannotated literal with items is a list.** `let a = [1, 2, 3]; @arr_len(a);` reports `Expected [T; N], got [i64].` The fix is `[1, 2, 3; _]`. A literal given straight to an array native, or to an annotated place, is unchanged.
- **Breaking: a length that was checked at compile time is checked at run time.** A pattern with the wrong length, and a literal index past the end, on a bare literal. Writing `; _` keeps both checks at compile time.
- `@typeof([1, 2])` is `"list"`. It is `"array"` for a literal that ends with `; _`.
- No existing program uses `;` inside a literal, because it is a parse error today, so the new syntax can't change what a working program means.
- Annotations such as `let fruits: [string] = [...]` stay valid and become unneeded.
- Part 2 reverses the answer to [Q-literal-default] in the [Lists Proposal], which chose an array for an unannotated literal. The rest of that proposal stays as it is.

### Related Proposals

- [Lists Proposal] — Closed. Its answer to [Q-literal-default] and the rule in its Part 4 ("With no expected type, a literal with items is an array") are what this proposal reverses. Its [Q-repeat-lists] left `[0; 100]` out of the first version, and it is still not decided ([Q-repeat] here).
- [Destructuring Proposal] — Closed. It says "`[1, 2, 3]` with no expected type is an array. A list needs an expected type" and that a list is "the one case that needs an annotation". After Part 2 it is the array that needs the marker. A pattern on a bare literal has its length checked at run time.
- [Rest Binding Proposal] — `let [a, ..rest] = [1, 2, 3];` gives an array rest today, and a list rest once a bare literal is a list. Its examples that rely on an array need `; _` after this proposal.
- [Pattern Matching Proposal] — its test `match_list_pattern_picks_by_length` writes `let values: [i64] = [1, 2];` "because `[1, 2]` on its own is an array `[i64; 2]`, whose length the checker knows, so there the `_` arm could never be reached" (which is now a compile error, `This arm can never run, ...`). After Part 2 the annotation is not needed to get a list, and `[1, 2; _]` is the way to write the array case. It names `NODE_ARRAY` as a literal that "becomes a list or an array depending on the expected type" ([Q-pattern-names]). The marker is a third thing that decides.
- [For-Each Proposal] — its tests loop over literals (`for (n in [1, 2, 3, 4, 5])`) and push to a list that was written as `let items = [1, 2];`. The push test does not type check today (`@list_push` rejects an array), and works after Part 2. The loops have to work over a list, and over an array written with `; _`.
- [Formatter Proposal] — a literal ends with `; _` inside the brackets, so the formatter needs a rule for a literal that is broken over lines, and for a comma before the `;` ([Q-layout]).
- [Collection Methods Proposal] — a method called on a literal, `[1, 2, 3].len()`, is a list method after Part 2, and an array method with `; _`.
- [Top-Level Declarations Proposal] — its table says an array literal is comptime when every element is. That holds for both forms, so the row is unchanged. A top level `let names = ["a", "b"];` is a list after Part 2.
- [Embedded Library Proposal] and [Lua Transpiler Proposal] — each has an example that expects `let a = [1]; ... a[5]` to be a run time error. That is a compile error today, and it is a run time error after Part 2, so the examples become right without a change.
- [Mut Proposal] — `let xs = [1, 2, 3]; @list_push(xs, 4);` would need an annotation, `let xs: mut [i64] = [1, 2, 3];`, unless an unannotated literal can be `mut` ([Mut Proposal Q-inference]).

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases. A test is an `.argv` file: the arguments for `krb`, one per line. The program it runs is the file of the same name without `.argv`, written `$file` in the arguments. See `tests/README.md` in kirbylang.

##### NEW: tests/run/arrays/array_literal_underscore_length.krb

```kirby
fun main(): unit {
    let a = [1, 2, 3; _];

    @println(@typeof(a));
    @println(@arr_len(a));
    @println(a[2]);
}
```

###### Expected Outcome

Prints `array`, `3` and `3`. It works from Part 1 on.

##### NEW: tests/run/lists/list_literal_without_annotation.krb

```kirby
fun main(): unit {
    let xs = [1, 2, 3];
    @list_push(xs, 4);

    @println(@typeof(xs));
    @println(xs);
}
```

###### Expected Outcome

Prints `list` and `[1, 2, 3, 4]`. Part 2.

##### NEW: tests/run/lists/list_literal_reassign_longer.krb

```kirby
fun main(): unit {
    var xs = [1, 2];
    xs = [3, 4, 5];

    @println(xs);
}
```

###### Expected Outcome

Prints `[3, 4, 5]`. It is the type error `Expected [i64; 2], got an array literal with 3 items. 'xs' is [i64; 2].` today.

##### NEW: tests/run/lists/list_literal_if_branches_and_nested.krb

```kirby
fun main(): unit {
    let c = true;
    let a = if (c) { [1, 2] } else { [3] };
    let rows = [[1, 2], [3]];

    @println(a);
    @println(rows);
}
```

###### Expected Outcome

Prints `[1, 2]` and `[[1, 2], [3]]`.

##### NEW: tests/run/arrays/array_literal_to_array_native.krb

```kirby
fun main(): unit {
    @println(@arr_len([1, 2, 3]));
}
```

###### Expected Outcome

Prints `3`. A bare literal given to an array parameter is an array.

##### NEW: tests/run/arrays/array_literal_underscore_where_list_expected_errors.krb

```kirby
fun main(): unit {
    let xs: [i64] = [1, 2, 3; _];
}
```

###### Expected Outcome

Does not compile. The error says a list `[i64]` was expected and `[i64; 3]` was found. Exit code 65.

##### NEW: tests/run/arrays/array_literal_underscore_parse_errors.krb

A parse error stops the file, so each case is its own test: `[1, 2, 3; 3]` (a number instead of `_`, [Q-explicit-length]), `[1, 2, 3; x]` (another name), `[1, 2, 3;]` (nothing after the `;`) and `[; _]` (no items, [Q-empty-array]).

###### Expected Outcome

Each does not compile and reports a parse error at the token after the `;`, or at the `;` for `[; _]`. Exit code 65.

##### NEW: tests/run/destructuring/destructure_list_literal_wrong_length_errors.krb

```kirby
fun main(): unit {
    let [a, b, c] = [1, 2];
}
```

###### Expected Outcome

A run time error, `Expected a list with 3 items, got a list with 2 items.` Exit code 70. A second test with `[1, 2; _]` is the compile error `Expected an array with 3 items, got [i64; 2].`

##### CHANGED: the tests that held a literal in a variable

About 113 tests need `; _`, listed in Part 3. The expected output is unchanged for most. A test that shows a bytecode listing keeps `OP_ARRAY` by writing `; _`.

```diff
-let a = [1, 2, 3];
+let a = [1, 2, 3; _];
```

###### Expected Outcome

The same output as before for every changed test. Only a test that printed a literal's old type in an error message, or that no longer has an error to print, needs new snapshots.

## Questions

### **Q-marker:** What marks a literal as an array?

<!-- [Q-marker]: #q-marker-what-marks-a-literal-as-an-array -->

**Status:** Answered

The array type is written `[T; n]`, so a literal could end with the same `; n` part. Options: (a) `; _` at the end of the items, as in `[1, 2, 3; _]`. It looks like the type, and `_` already prints as the length that is not filled in. (b) A word before the literal, such as `array [1, 2, 3]`. (c) Keep the array as the default, as it is today.

#### Answer

(a), `[1, 2, 3; _]`, as the change was requested. Zig and Go also mark an inferred length with a symbol in the length position.

### **Q-expected-array:** Does a bare literal still make an array where an array is expected?

<!-- [Q-expected-array]: #q-expected-array-does-a-bare-literal-still-make-an-array-where-an-array-is-expected -->

**Status:** Open

With `let a: [i64; 3] = [1, 2, 3];` the type already says it is an array. Options: (a) The bare literal is accepted, and the count has to match, as today. A function that takes `[i64; 2]` is called as `f([5, 6])`. (b) The literal has to say `; _` as well, `let a: [i64; 3] = [1, 2, 3; _];`. It is stricter and the literal always says what it is, but the marker repeats what the annotation says, and every call of a function with an array parameter has to write it.

Recommendation: (a). The expected type already decides a literal's type today, and both the list case and the array case work from it. (b) would add `; _` to a lot of programs where it carries no news. The rule in Part 2 keeps (a) and needs no extra case.

### **Q-explicit-length:** Should a number be allowed after the semicolon?

<!-- [Q-explicit-length]: #q-explicit-length-should-a-number-be-allowed-after-the-semicolon -->

**Status:** Open

The type takes a number, `[i64; 3]`. A literal could too. Options: (a) Only `_`. The length is always the item count, and a number would repeat it. (b) A number that has to equal the item count, `[1, 2, 3; 3]`, which is a check and nothing else. (c) A number that is a repeat count, so `[0; 100]` has 100 zeros, as in Rust.

Recommendation: (a). (b) adds a way to write a mistake and nothing else. (c) is a different feature ([Q-repeat]), and it would make `[0; 3]` mean three zeros, where (b) would make it an error. Choosing (b) now would take (c)'s spelling.

### **Q-repeat:** Should there be a repeat literal such as `[0; 100]`?

<!-- [Q-repeat]: #q-repeat-should-there-be-a-repeat-literal-such-as-0-100 -->

**Status:** Open

The [Lists Proposal] left it out of the first version, and it is not built. A literal limit of 255 items stops a program from writing a large array by hand. If it is added later, `[0; 100]` is the natural spelling and its meaning would sit beside `[0, 0, 0; _]`. Whether it makes a list or an array is open too. It does not block this proposal, and answering [Q-explicit-length] with (a) leaves the spelling free.

### **Q-type-underscore:** Should an underscore be allowed as a length in a type?

<!-- [Q-type-underscore]: #q-type-underscore-should-an-underscore-be-allowed-as-a-length-in-a-type -->

**Status:** Open

`let a: [i64; _] = [1, 2, 3];` takes the length from the literal, like the marker does. Today `[i64; _]` is the parse error `Array length must be a whole number, as in '[i64; 3]'.` Options: (a) Leave it an error. The literal says it is an array and the length follows. (b) Allow it in a variable's type, and fill the length in from the initializer. (c) Allow it wherever a type is written, including parameters. That needs generics for lengths and is not this proposal.

Recommendation: (a) for now. (b) is an addition that can follow, and does not change the literal.

### **Q-empty-array:** Is there an empty array literal?

<!-- [Q-empty-array]: #q-empty-array-is-there-an-empty-array-literal -->

**Status:** Open

An empty literal has no item type to learn, so `[]` already needs a type: `let xs: [i64; 0] = [];` makes an empty array. Options: (a) `[; _]` is not valid, and an empty array is written with a type as today. (b) `[; _]` is valid, but still needs an expected type, so it adds nothing.

Recommendation: (a). It falls out of Part 1, since a marker needs an item before it.

### **Q-layout:** How is an array literal laid out over several lines?

<!-- [Q-layout]: #q-layout-how-is-an-array-literal-laid-out-over-several-lines -->

**Status:** Open

The `; _` has to be inside the brackets, so a literal broken over lines has to put it somewhere: after the last item on its line (`"cherry"; _`), or on a line of its own. The formatter's own decision about a comma after the last item ([Q-trailing] in the [Formatter Proposal]) decides whether `3,; _` could ever be written. Where `; _` goes is a style question, left to the [Formatter Proposal] and to what the first programs look like. Whether the parser takes `3,; _` is decided here, and was moved from [Q-marker] in the [Trailing Commas Proposal]: Kirby accepts `[1, 2, 3,]`, and the options are (a) no comma before the marker, `3; _`, because the marker is not an item, or (b) a comma is allowed there too, `3,; _`.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document.
- **List**: An ordered group of values of one type whose length can change. Written `[T]`.
- **Array**: An ordered group of values of one type whose length is part of the type and cannot change. Written `[T; n]`.
- **Literal**: A value written directly in the program, such as `[1, 2, 3]`.
- **Bare literal**: A list or array literal with no `; _` marker.
- **Marker**: The `; _` at the end of the items of a literal. It makes the literal an array.
- **Expected type**: The type that the place a value is used in asks for, such as a variable's annotation, a parameter or a return type.
- **Compile error**: A mistake found before the program runs.
- **Run time error**: A mistake found while the program runs.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Lists Proposal]: ../lists/PROPOSAL.md
[Q-literal-default]: ../lists/PROPOSAL.md#q-literal-default-should-a-literal-with-no-annotation-be-a-list
[Q-repeat-lists]: ../lists/PROPOSAL.md#q-repeat-should-there-be-a-repeat-literal-such-as-0-100
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Rest Binding Proposal]: ../rest-binding/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Q-pattern-names]: ../pattern-matching/PROPOSAL.md#q-what-are-the-pattern-node-and-instruction-names-once-patterns-can-fail
[For-Each Proposal]: ../for-each/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Trailing Commas Proposal]: ../trailing-commas/PROPOSAL.md
[Q-marker]: ../trailing-commas/PROPOSAL.md#q-marker-where-does-a-comma-go-before-the-_-marker
[Q-trailing]: ../formatter/PROPOSAL.md#q-should-lists-broken-over-lines-end-with-a-comma
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Embedded Library Proposal]: ../embedded-library/PROPOSAL.md
[Lua Transpiler Proposal]: ../lua-transpiler/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Mut Proposal Q-inference]: ../mut/PROPOSAL.md#q-inference-is-an-unannotated-list-ever-mut

<!-- Questions -->

[Q-marker]: #q-marker-what-marks-a-literal-as-an-array
[Q-expected-array]: #q-expected-array-does-a-bare-literal-still-make-an-array-where-an-array-is-expected
[Q-explicit-length]: #q-explicit-length-should-a-number-be-allowed-after-the-semicolon
[Q-repeat]: #q-repeat-should-there-be-a-repeat-literal-such-as-0-100
[Q-type-underscore]: #q-type-underscore-should-an-underscore-be-allowed-as-a-length-in-a-type
[Q-empty-array]: #q-empty-array-is-there-an-empty-array-literal
[Q-layout]: #q-layout-how-is-an-array-literal-laid-out-over-several-lines
