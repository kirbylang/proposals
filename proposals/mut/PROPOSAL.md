---
status: Draft # Draft | Closed
category: experimental # epic | feature | tooling | experimental. See ROADMAP.md
created: 2026-12-05
from_commit: ee4518c2 # Commit kirbylang at time of proposal creation/update.
---

# Proposal: Mut

A way to say, in the code, that a function changes a value. `mut` goes in three places: on a type (`let numbers: mut [u8]`, `list: mut [T]`), on an argument (`push(mut numbers, 4)`), and before `self` in a method (`fun push(mut self, ...)`). The type checker then refuses any change to a value that was not handed over as `mut`. Nothing changes at run time.

This is not Rust's `mut`. In Rust `mut` marks a binding that can be reassigned or borrowed for writing. In Kirby `let` and `var` already say whether a name can be reassigned. `mut` says something else: whether the value behind the name can be changed by this code.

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

Everything below was run against the commit in `from_commit`.

**A `let` list can be changed.** `let` stops the name from being pointed at another value. It does not stop the value from changing:

```kirby
fun main(): unit {
    let numbers: [u8] = [1, 2, 3];
    push(numbers, 4);
    @println(numbers);
}

fun push[T](list: [T], item: T): unit {
    list.push(item);
}
```

```text
[1, 2, 3, 4]
```

**A function's signature does not say that it changes its arguments.** Nothing in `fun push[T](list: [T], item: T): unit` or in the call `push(numbers, 4)` tells a reader that `numbers` is different afterwards. The reader has to open the body. The same is true of a struct:

```kirby
struct Box {
    pub var value: i64;
}

fun bump(b: Box): unit {
    b.value = b.value + 1;
}

fun main(): unit {
    let b = Box { value: 1 };
    b.value = 5;
    bump(b);
    @println(b.value);
}
```

```text
6
```

`let b` is immutable and `bump(b)` looks like a read, but `b.value` went from 5 to 6.

**Two names can share one value, and either can change it.**

```kirby
fun main(): unit {
    let xs: [i64] = [1, 2, 3];
    let ys = xs;
    ys.push(4);
    @println(xs);
}
```

```text
[1, 2, 3, 4]
```

**Items of a list can be assigned through a `let`.** `let xs: [i64] = [1, 2, 3]; xs[0] = 9;` runs and `xs` prints `[9, 2, 3]`. The [Tuples Proposal] records the same fact ([Q-mutability-tuples]).

**A method that changes `self` looks like one that reads it.** In `stdlib/stdlib.krb` both are written `self`:

```kirby
pub fun len(self): i64 = @list_len(self);
pub fun push(self, item: T): unit = @list_push(self, item);
```

**`mut` is free to use today.** It is not a keyword. `let mut = 1; @println(mut);` runs and prints `1`. No `.krb` file in `tests/`, `stdlib/`, `examples/`, `example_project/` or `lib/` uses `mut` as a name.

Only five list natives change a list in place: `@list_push`, `@list_pop`, `@list_insert`, `@list_remove` and `@list_clear`. `@list_reverse` makes a new list and leaves the old one alone, as do `@list_slice`, `@list_concat` and `@list_copy`.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A type can be written `mut T`. A value of type `mut T` can be changed through that name. A value of type `T` can not.
- An argument for a `mut` parameter is written `mut name`, so the call shows which values the callee can change.
- A method can take `mut self`. Calling it needs a `mut` receiver.
- Every way of changing a value is checked: list natives and methods, item assignment, struct field assignment, `mut self` methods and `mut` arguments.
- The check is made by the type checker. `mut` leaves no trace in the bytecode.
- The standard library marks its five changing list natives and methods.

The following is intentionally left out of scope for this proposal:

- Stopping two names from changing one value at once. `mut` is a permission, not a borrow check ([Q-aliasing]).
- Changing a number, `bool` or `string` through a parameter, as in `fun grow(n: mut i64)` ([Q-primitives]).
- Assigning to a parameter. `fun f(x: i64): i64 { x = 2; return x; }` compiles and runs today, and `mut` does not change it. A parameter is a name, and `mut` is about the value.
- Run time checks. A program the type checker accepts never needs one.

### The Rules

In the examples below, "the request" is the shape this proposal started from:

```kirby
let numbers: mut [u8] = [1, 2, 3];

push(mut numbers, 4);

fun push[T](list: mut [T], item: T): unit {
    list.push(item);
}
```

`let` and `var` keep their meaning. `mut` is a second, separate choice:

| Written               | The name can be reassigned | The value can be changed |
| --------------------- | -------------------------- | ------------------------ |
| `let xs: [i64]`       | no                         | no                       |
| `let xs: mut [i64]`   | no                         | yes                      |
| `var xs: [i64]`       | yes                        | no                       |
| `var xs: mut [i64]`   | yes                        | yes                      |

1. **A value is changed only through a `mut` name.** Changing means: calling `push`, `pop`, `insert`, `remove` or `clear`, assigning an item (`xs[0] = 9`), assigning a `var` field (`b.value = 1`), calling a method that takes `mut self`, and passing the value as a `mut` argument. Each one is a compile error through a name whose type is not `mut`.

2. **An argument for a `mut` parameter is written `mut name`.** `push(mut numbers, 4)` is the only form that fills `list: mut [T]`. `push(numbers, 4)` is an error even when `numbers` is `mut`, so the call always shows what may change. `mut name` is an error when `name` is not `mut`.

3. **A `mut` value fills a plain parameter with no marker.** `fun total(list: [u8]): u8` accepts `numbers` whether `numbers` is `[u8]` or `mut [u8]`. Inside `total` the value is read only. This is one way only: a plain `[u8]` never fills a `mut [u8]` parameter.

4. **A new value can start a `mut` name with no marker.** A list literal, a struct literal, and a call whose return type is `mut T` make a value that nothing else holds yet. `let numbers: mut [u8] = [1, 2, 3];` needs no marker. A name or a field read is not new, so `let ys: mut [i64] = xs;` needs `mut xs` ([Q-aliasing]).

5. **A method call needs a `mut` receiver when the method takes `mut self`.** `numbers.push(4)` is checked against `fun push(mut self, item: T)`. The call site has no marker ([Q-method-marker]).

6. **Inside a function, a parameter is as mutable as its type says.** `list: mut [T]` can be pushed to, and `list: [T]` can not. A closure sees a captured name with the type it was declared with.

7. **Fields are reached through their owner.** A `mut` struct lets its `var` fields be assigned and its list fields be changed. A struct that is not `mut` lets neither ([Q-field-depth]).

8. **`mut` is part of a type.** `fun (mut [i64]) => unit` and `fun ([i64]) => unit` are different types ([Q-function-types]). A trait method and its impl write `mut self` the same way.

### What It Looks Like

The request, run against the proposed rules:

```kirby
fun main(): unit {
    let numbers: mut [u8] = [1, 2, 3];
    push(mut numbers, 4);
    @println(numbers);
}

fun push[T](list: mut [T], item: T): unit {
    list.push(item);
}
```

```text
[1, 2, 3, 4]
```

A missing marker. The proposed message names the fix:

```kirby
fun main(): unit {
    let numbers: mut [u8] = [1, 2, 3];
    push(numbers, 4);
}
```

```text
[main.krb:3:10] Error at 'numbers': Argument 1 of 'push' can be changed. Write 'mut numbers'.
```

A value that was never `mut`:

```kirby
fun main(): unit {
    let numbers: [u8] = [1, 2, 3];
    push(mut numbers, 4);
}
```

```text
[main.krb:3:14] Error at 'numbers': Can't pass 'numbers' as 'mut'. Its type is [u8], not 'mut [u8]'.
```

A callee that changes what it was given only to read:

```kirby
fun last[T](list: [T]): T {
    return list.pop();
}
```

```text
[main.krb:2:17] Error at 'pop': 'pop' changes its list, but 'list' is [T], not 'mut [T]'.
```

A struct and a method:

```kirby
struct Counter {
    var n: i64;
}

impl Counter {
    pub fun new(): Self = Self { n: 0 };
    pub fun inc(mut self): unit { self.n = self.n + 1; }
    pub fun get(self): i64 = self.n;
}

fun main(): unit {
    let c: mut Counter = Counter.new();
    c.inc();
    @println(c.get());
}
```

```text
1
```

Without `: mut Counter`, `c.inc()` is `Error at 'inc': 'inc' changes its receiver, but 'c' is Counter, not 'mut Counter'.`

### Implementation Plan

Each part leaves the test suite passing. The parts are ordered so a program that does not use `mut` runs the same until Part 4.

#### Part 1: The keyword and the syntax

<!-- [Q1-syntax]: #part-1-the-keyword-and-the-syntax -->

`mut` becomes a keyword next to `var` and `const` in `src/scanner.c`:

```c
return checkKeyword(scanner, 1, 2, "ar", TOKEN_VAR);
```

Three places in `src/parser.c` accept it:

- `parseType()` accepts `mut` before a type, and builds a new type node that wraps the type after it.
- The parameter loop accepts `mut self` where it checks `check(p, TOKEN_SELF)` today.
- Argument parsing accepts `mut` before an expression and builds a marker node around it.

No part of the type checker uses the nodes yet, so the parser tests are the only tests that change. `kirby-test parse` shows the new nodes.

#### Part 2: `mut` in types

<!-- [Q2-types]: #part-2-mut-in-types -->

`src/types.h` has a `TypeKind` for each kind of type and a `Type` struct with a union of per kind data. A new kind, `TYPE_MUT`, holds the type it wraps. One rule then covers rule 3: `mut T` is accepted where `T` is expected, and `T` is not accepted where `mut T` is. Printing a type writes `mut [u8]` in error messages.

`mut` on a number, `bool`, `string` or `unit` is an error in this part ([Q-primitives]).

#### Part 3: Checking every way of changing

<!-- [Q3-checks]: #part-3-checking-every-way-of-changing -->

The type checker reports each of these when the value's type is not `mut`: item assignment, field assignment, a call to a method taking `mut self`, and a `mut` argument or `mut` marker (rules 1, 2, 4 and 5). Rules 6 to 8 follow from the type, since a parameter, a captured name and a function type all carry the wrapped type.

The standard library is not marked yet, so the list natives still accept any list. This part is done when item and field assignment, user written `mut self` methods and `mut` parameters are all checked.

#### Part 4: Marking the standard library

<!-- [Q4-stdlib]: #part-4-marking-the-standard-library -->

In `stdlib/stdlib.krb` the five natives and their methods change:

```diff
-native fun @list_push[T](list: [T], item: T): unit;
+native fun @list_push[T](list: mut [T], item: T): unit;
```

```diff
-    pub fun push(self, item: T): unit = @list_push(self, item);
+    pub fun push(mut self, item: T): unit = @list_push(mut self, item);
```

`@list_pop`, `@list_insert`, `@list_remove` and `@list_clear` change the same way. The methods that make a new list (`copy`, `reverse`, `slice`, `concat`) return `mut [T]`, since nothing else holds the result ([Q-fresh-returns]).

From here a program that pushes to a list it did not mark `mut` stops compiling. A search of `tests/`, `stdlib/`, `examples/`, `example_project/` and `lib/` for `.push(`, `.pop(`, `.insert(`, `.remove(`, `.clear(`, `.reverse(` and the `@list` natives matches 81 `.krb` files. Not every match changes a list (`reverse` makes a new one), so the real number is lower and the first step of this part is to count it.

#### Part 5: Migrating the tests, examples and docs

<!-- [Q5-migrate]: #part-5-migrating-the-tests-examples-and-docs -->

Each test that fails gets `mut` added where the checker says. Snapshots whose output does not change stay as they are. `docs/TYPES.md` gets a section on `mut`, and the VS Code grammar in `vsc/` gets the keyword. `docs/CHANGELOG.md` gets a breaking change entry.

## Impacts

### Existing Syntax Or Behavior

- **`mut` is reserved.** `let mut = 1;` stops compiling ([Q-keyword]).
- **Every program that changes a list or a struct through a name needs `mut`.** This is the point of the proposal and it is also its cost. A call such as `xs.push(1)` on `let xs: [i64] = [];` is an error after Part 4.
- **An unannotated literal is never `mut`** under the recommended answer to [Q-inference]. `let xs = [1, 2, 3]; xs.push(4);` is an error and needs `let xs: mut [i64] = [1, 2, 3];`. The [List Literals Proposal] relies on this example in its tests.
- **Struct field `var` stays.** `var` still decides whether a field can be assigned. `mut` decides whether the owner can be written through. A field assignment needs both.
- **Tuple items still can not be assigned** ([Q-mutability-tuples]). A list inside a tuple can be pushed to only when the tuple is `mut`.
- **Run time is untouched.** The bytecode, the opcodes and `OP_FIELD`'s mutable flag are the same. `OP_FIELD` keeps checking `var` at run time.

### Related Proposals

- [Tuples Proposal] — its answer to [Q-mutability-tuples] says "Rust allows it on a `mut` binding, and Kirby has no `mut`". If this proposal is accepted that sentence needs an edit, and the answer there that a list inside a tuple "can still be pushed to" becomes "only through a `mut` tuple".
- [Tuple Structs Proposal] — [Q-immutability] says a list in an immutable field can be pushed to. Under [Q-field-depth] that holds only when the struct is `mut`.
- [Collection Methods Proposal] — its method tables list `push`, `pop`, `insert`, `remove` and `clear`. Those become `mut self`, and `map`, `filter` and the other methods it adds say which of the two they are.
- [Lists Proposal] and [List Literals Proposal] — the examples `let xs = [1, 2, 3]; @list_push(xs, 4);` and the tests built on them need an annotation. [Q-inference] decides whether a literal can be `mut` with no annotation.
- [For-Each Proposal] and [Iterator Trait Proposal] — [Q-mutation] there asks what happens when a loop body changes the array. With `mut`, a body can only change a list that was passed in as `mut`. A loop could take the list read only and make the question go away ([Q-for-each]).
- [Map Proposal] and [Set Proposal] — `insert` and `remove` on them are `mut self`, as for a list.
- [Generic Trait Methods Proposal] — a trait method signature such as `fun sort[T: Ord](items: [T], direction: SortDirection): unit;` sorts in place, so `items` would be `mut [T]`. A trait and its impl must agree on `mut`.
- [Generic Types Proposal] — `mut [T]` is a type with a type argument, so substitution has to see through `TYPE_MUT`. `mut T` where `T` is a bare type parameter is [Q-type-param].
- [Default In Place Proposal] — `Default.default()` and `Point { .. }` make new values, so they can start a `mut` name with no marker (rule 4). Its examples that call `xs.push(1)` need `mut`.
- [Destructuring Proposal] and [Pattern Matching Proposal] — a pattern binds names with the types of the parts. Whether a name taken from a `mut` value is `mut` is not decided here ([Q-patterns]).
- [Rest Binding Proposal] — `..rest` makes a new list or array, not a view of the one taken apart, so a name from it is never an alias of a `mut` value. That fits the recommended answer to [Q-patterns].
- [Primitive Impls Proposal] — impls on lists are where `mut self` is first used. A trait method's `self` has to say `mut` the same way in the trait and in the impl.
- [Formatter Proposal] — prints `mut` with one space after it. [Language Server Proposal] and [Type Info Proposal] — hover shows `mut [T]`.
- [Lua Transpiler Proposal] — `mut` is erased before code generation, so the generated Lua does not change.
- [Embedded Library Proposal] — a program that calls the natives from C is not checked. The natives still change a list however the program was written.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

A test is an `.argv` file: the arguments for `krb`, one per line. The program it
runs is the file of the same name without `.argv`, written `$file` in the
arguments. Language tests go in `tests/run/` and run with `run` and `$file`;
tests of other commands have their own folders, such as `tests/exec/`. A
program without an `.argv` file is not a test. See `tests/README.md` in
kirbylang.

The messages shown in the tests below are proposed. They are not final.

##### NEW: tests/run/mut/mut_argument_changes_list.krb

The request. Prints `[1, 2, 3, 4]`.

```kirby
fun main(): unit {
    let numbers: mut [u8] = [1, 2, 3];
    push(mut numbers, 4);
    @println(numbers);
}

fun push[T](list: mut [T], item: T): unit {
    list.push(item);
}
```

###### Expected Outcome

Exit code 0 and `[1, 2, 3, 4]` on standard output.

##### NEW: tests/run/mut/mut_argument_missing_marker_errors.krb

```kirby
fun main(): unit {
    let numbers: mut [u8] = [1, 2, 3];
    push(numbers, 4);
}

fun push[T](list: mut [T], item: T): unit {
    list.push(item);
}
```

###### Expected Outcome

Compile error `Argument 1 of 'push' can be changed. Write 'mut numbers'.` on line 3.

##### NEW: tests/run/mut/mut_argument_not_mut_errors.krb

```kirby
fun main(): unit {
    let numbers: [u8] = [1, 2, 3];
    push(mut numbers, 4);
}

fun push[T](list: mut [T], item: T): unit {
    list.push(item);
}
```

###### Expected Outcome

Compile error `Can't pass 'numbers' as 'mut'. Its type is [u8], not 'mut [u8]'.` on line 3.

##### NEW: tests/run/mut/mut_read_only_parameter_errors.krb

```kirby
fun last[T](list: [T]): T {
    return list.pop();
}

fun main(): unit {
    let numbers: mut [u8] = [1, 2, 3];
    @println(last(numbers));
}
```

###### Expected Outcome

Compile error `'pop' changes its list, but 'list' is [T], not 'mut [T]'.` on line 2. Nothing runs.

##### NEW: tests/run/mut/mut_value_fills_plain_parameter.krb

```kirby
fun total(list: [u8]): u8 {
    var sum: u8 = 0;
    for (var i = 0; i < list.len(); i = i + 1) {
        sum = sum + list[i];
    }
    return sum;
}

fun main(): unit {
    let numbers: mut [u8] = [1, 2, 3];
    @println(total(numbers));
}
```

###### Expected Outcome

Exit code 0 and `6`. A `mut` value needs no marker for a read only parameter.

##### NEW: tests/run/mut/mut_method_on_read_only_errors.krb

```kirby
fun main(): unit {
    let xs: [i64] = [1, 2];
    xs.push(3);
}
```

###### Expected Outcome

Compile error `'push' changes its receiver, but 'xs' is [i64], not 'mut [i64]'.` on line 3.

##### NEW: tests/run/mut/mut_item_assign_read_only_errors.krb

```kirby
fun main(): unit {
    let xs: [i64] = [1, 2];
    xs[0] = 9;
}
```

###### Expected Outcome

Compile error `Can't assign to an item of 'xs'. It is [i64], not 'mut [i64]'.` on line 3.

##### NEW: tests/run/mut/mut_struct_field_assign.krb

```kirby
struct Box {
    pub var value: i64;
}

fun bump(b: mut Box): unit {
    b.value = b.value + 1;
}

fun main(): unit {
    let b: mut Box = Box { value: 5 };
    bump(mut b);
    @println(b.value);
}
```

###### Expected Outcome

Exit code 0 and `6`. The same program with `b: Box` in `bump` is a compile error on the assignment.

##### NEW: tests/run/mut/mut_self_method.krb

The `Counter` program from [What It Looks Like].

###### Expected Outcome

Exit code 0 and `1`. With `let c = Counter.new();` and no annotation, a compile error on `c.inc()`.

##### NEW: tests/run/mut/mut_alias_needs_marker_errors.krb

```kirby
fun main(): unit {
    let xs: mut [i64] = [1, 2, 3];
    let ys: mut [i64] = xs;
}
```

###### Expected Outcome

Compile error `Can't share 'xs' as 'mut' without a marker. Write 'mut xs'.` on line 3. `let ys: mut [i64] = mut xs;` compiles, and `ys.push(4)` then changes `xs` too.

##### NEW: tests/run/mut/mut_closure_captures_type.krb

```kirby
fun main(): unit {
    let xs: mut [i64] = [1];
    let add = fun (n: i64): unit { xs.push(n); };
    add(2);
    @println(xs);
}
```

###### Expected Outcome

Exit code 0 and `[1, 2]`. With `xs: [i64]`, a compile error on `xs.push(n)`.

##### NEW: tests/run/mut/mut_on_number_errors.krb

```kirby
fun grow(n: mut i64): unit {
    n = n + 1;
}
```

###### Expected Outcome

Compile error `'mut' can't be used on i64. Only a list, array or struct can be changed through a parameter.` on line 1.

##### NEW: tests/run/mut/mut_is_a_keyword_errors.krb

```kirby
fun main(): unit {
    let mut = 1;
}
```

###### Expected Outcome

Compile error `Expect variable name.` or a message of its own on line 2. The `let mut = 1;` program runs today.

##### CHANGED: tests/run/primitive_methods/list_method_wrong_item_errors.krb

```diff
 fun main(): unit {
-    let xs: [i64] = [1, 2];
+    let xs: mut [i64] = [1, 2];
     xs.push("three");
 }
```

###### Expected Outcome

The output is the same, `[./tests/run/primitive_methods/list_method_wrong_item_errors.krb:3:13] Error: Expected i64, got string.`, because the list is `mut` and the wrong item is the only error left. Tests that push to a list with no annotation or with a plain `[T]` get the same change, found by running the suite after Part 4.

## Questions

### **Q-inference:** Is an unannotated list ever `mut`?

<!-- [Q-inference]: #q-inference-is-an-unannotated-list-ever-mut -->

**Status:** Open

`let xs = [1, 2, 3];` has no annotation to put `mut` in. Today it is a fixed array and `xs.push(3)` is already an error for that reason (`Can't access '.push' on a [i64; 2].`). Under the [List Literals Proposal] it becomes a list.

Options: (a) An unannotated `let` is never `mut`. The user writes `let xs: mut [i64] = [1, 2, 3];`. One rule, and nothing becomes `mut` by accident. More typing, and every `let xs = [];` that is later pushed to needs an annotation. (b) A new value (rule 4) gives a `mut` name when there is no annotation. `let xs = [1, 2, 3];` is `mut [i64]`. Short, and it hides which names can change. (c) A second spelling, `let mut xs = [1, 2, 3];`, that puts `mut` on the name. It is shorter, but it is a second place to write `mut`, and a parameter still needs the type form.

(a) is the recommendation. It follows the request and keeps `mut` visible every time a value can change.

### **Q-method-marker:** Does a method call write `mut` on the receiver?

<!-- [Q-method-marker]: #q-method-marker-does-a-method-call-write-mut-on-the-receiver -->

**Status:** Open

An argument is marked (`push(mut numbers, 4)`). A receiver is the first argument of a method, so it could be marked too.

Options: (a) No marker. `numbers.push(4)` is checked against `mut self` and the receiver's type. Reads like every other method call. (b) `(mut numbers).push(4)` or `mut numbers.push(4)`. Every changing call is marked. Awkward to read and write, and it marks the most common call in the language. (c) Only a free function call is marked, and a method call has a marker only when the receiver is a name that is not already `mut`. Complex.

(a) is the recommendation. `push` is the verb, and the method's signature already says `mut self`.

### **Q-field-depth:** Does `mut` reach into a struct's fields?

<!-- [Q-field-depth]: #q-field-depth-does-mut-reach-into-a-structs-fields -->

**Status:** Open

`struct Inventory { items: [string]; }` holds a list. Can a `mut Inventory` push to `items`? Today a list in an immutable field can be pushed to ([Q-immutability]).

Options: (a) `mut` is inherited. A `mut Inventory` lets every field be written through, whatever the field's own type says. The struct that is not `mut` lets none. Simple. A struct that holds a shared list can not say "this list is read only even for me". (b) A field declares it, `items: mut [string];`, and a `mut` owner is not enough on its own. Precise, and every field that is meant to change needs `mut` written. (c) Both, where an owner needs `mut` and a field needs `var` or `mut`.

(a) is the recommendation. It matches rule 7 and keeps the second `mut` out of struct declarations.

### **Q-primitives:** Can `mut` go on a number, `bool` or `string`?

<!-- [Q-primitives]: #q-primitives-can-mut-go-on-a-number-bool-or-string -->

**Status:** Open

`fun grow(n: i64): unit { n = n + 1; }` called as `grow(n)` leaves the caller's `var n` at 1 today. A number is copied into the call.

Options: (a) `mut` on these types is an error. `mut` only means "this value can be changed", and a number can not be changed, only replaced. (b) `grow(mut n)` makes `n` a reference, so the call can assign the caller's variable. Useful for out values. It is a second meaning for `mut`, and a new kind of value in the virtual machine. (c) (a) now, (b) as its own proposal.

(c) is the recommendation. The compile error in [mut_on_number_errors] leaves room for (b).

### **Q-aliasing:** Does `mut` stop two names changing one value?

<!-- [Q-aliasing]: #q-aliasing-does-mut-stop-two-names-changing-one-value -->

**Status:** Open

```kirby
let xs: mut [i64] = [1, 2, 3];
let ys: mut [i64] = mut xs;
ys.push(4);
@println(xs);
```

The value behind `xs` and `ys` is one list. This prints `[1, 2, 3, 4]`.

Options: (a) Allow it, with the marker. `mut xs` reads as "this name can now change that value". No ownership rules to learn. Two names can still change one value, which is how Kirby works today. (b) Allow it with no marker. `let ys: mut [i64] = xs;` compiles. Least to write, and the sharing is hidden again. (c) Refuse it, with borrow rules like Rust's. Stops the surprise, and it is a large new feature that this proposal does not try to be.

(a) is the recommendation. [Rule 4](#the-rules) is written this way.

### **Q-fresh-returns:** Which functions return `mut`?

<!-- [Q-fresh-returns]: #q-fresh-returns-which-functions-return-mut -->

**Status:** Open

`xs.copy()`, `xs.reverse()`, `xs.slice(a, b)` and `xs.concat(ys)` each make a new list that nothing else holds. A user function such as `fun make_list(): [i64]` can make one too.

Options: (a) A function that makes a new value says so with `mut` in its return type, and the standard library does that for the four. `let ys: mut [i64] = xs.copy();` works. (b) Nothing returns `mut`, and the user copies again to get a changeable list. No new rules, and an extra copy. (c) The checker works out which returns are new. Little to write, and the signature no longer says it.

(a) is the recommendation. Returning an existing `mut` name, as in `fun first(xs: mut [i64]): mut [i64] = xs;`, needs the marker `mut xs` for the same reason as [Q-aliasing].

### **Q-type-param:** Can `mut` wrap a bare type parameter?

<!-- [Q-type-param]: #q-type-param-can-mut-wrap-a-bare-type-parameter -->

**Status:** Open

`fun f[T](x: mut [T])` is fine. `fun f[T](x: mut T)` is the question, because `T` may be filled with a number, and [Q-primitives] makes `mut i64` an error.

Options: (a) An error in the first version. A generic function that changes its argument says what it is, `mut [T]` or `mut Box[T]`. (b) Allowed, and checked when `T` is filled. With monomorphization ([Generic Types Proposal] Part 5) a call with `i64` fails at the call. Errors would point into the generic body or at the call, and that is hard to read.

(a) is the recommendation.

### **Q-function-types:** When can one function type fill another?

<!-- [Q-function-types]: #q-function-types-when-can-one-function-type-fill-another -->

**Status:** Open

A function that only reads its list, `fun ([i64]) => unit`, could stand in for one that is allowed to change it, `fun (mut [i64]) => unit`, because it needs less. The other way is not safe.

Options: (a) The types must match exactly. Simple, and a read only function can not be passed to something that expects a changing one. (b) A function that takes `T` can fill a type that takes `mut T`. Same direction as rule 3, and a rule to explain.

(a) is the recommendation, and (b) can be added without breaking a program.

### **Q-keyword:** Is `mut` reserved everywhere?

<!-- [Q-keyword]: #q-keyword-is-mut-reserved-everywhere -->

**Status:** Open

`let mut = 1;` works today and nothing in the repository uses it.

Options: (a) `mut` is a keyword, like `var`. (b) `mut` is a keyword only where a type, an argument or a parameter list can start with it, so `let mut = 1;` still works. More work in the parser, and `mut mut` is legal.

(a) is the recommendation, and the cost is one error message.

### **Q-patterns:** Is a name from a pattern `mut`?

<!-- [Q-patterns]: #q-patterns-is-a-name-from-a-pattern-mut -->

**Status:** Open

`let Inventory { items } = inv;` binds `items` to the list inside `inv`. If `inv` is `mut`, can `items.push(1)` run?

Options: (a) No. A name from a pattern is never `mut`, and `let Inventory { items: mut items } = mut inv;` is a follow up. (b) Yes, when the value matched is `mut`. Convenient, and the sharing is hidden ([Q-aliasing]).

(a) is the recommendation, and it can be loosened later.

### **Q-for-each:** Does a `for` loop take its list `mut` or read only?

<!-- [Q-for-each]: #q-for-each-does-a-for-loop-take-its-list-mut-or-read-only -->

**Status:** Open

The [For-Each Proposal] asks what happens when a loop body changes the list it loops over ([Q-mutation]).

Options: (a) The loop reads the list as `[T]`, so the body can not change it through the name that is looped over. A body that pushes to it is a compile error, and no run time rule is needed. Another name for the same list can still change it ([Q-aliasing]). (b) The loop has no rule. Whatever [Q-mutation] decides applies.

(a) is the recommendation if this proposal is built, because it answers [Q-mutation] for the common case.

### **Q-opt-in:** Can an experimental proposal change every program?

<!-- [Q-opt-in]: #q-opt-in-can-an-experimental-proposal-change-every-program -->

**Status:** Open

The [ROADMAP](../../ROADMAP.md#categories) says an `experimental` proposal has effects that stay inside it. This one does not: after Part 4 every program that changes a list needs `mut`, and a proposal that something else needs can not be `experimental`. Once the standard library uses `mut`, the whole language needs it.

Options: (a) Keep it `experimental` and build Parts 1 to 3 only. `mut` can be written and is checked, and the standard library is not marked, so a program that does not use `mut` runs the same. Part 4 and Part 5 wait for the move to `feature`. (b) Move it to `feature` now. It is honest about the effect, and it puts the proposal on the roadmap's order of work. (c) Add a switch, such as a line in `kirby.project.toml`, that turns the checks on. Programs opt in one at a time. A second way for the language to behave.

(a) is the recommendation, and it matches how the Implementation Plan is split.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Change a value**: Make the value different, such as adding an item to a list or assigning a `var` field. Assigning a new value to a `var` name is not a change of the old value.
- **Read only**: A name whose type is not `mut`. The value behind it can be read and passed to other read only parameters, and can not be changed through it.
- **Marker**: The word `mut` written before an argument, as in `push(mut numbers, 4)`.
- **New value**: A value that nothing else holds yet, such as a list literal, a struct literal, or the result of a function that returns `mut T`.
- **Alias**: A second name for a value that is already named. A `let ys = xs;` makes `ys` an alias for the list behind `xs`.
- **Borrow check**: The rules in Rust that stop two names changing one value at once. This proposal does not add them.
- **Type checker**: The step that reads the program and reports type errors before it runs.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals
[What It Looks Like]: #what-it-looks-like

<!-- Questions -->

[Q-inference]: #q-inference-is-an-unannotated-list-ever-mut
[Q-method-marker]: #q-method-marker-does-a-method-call-write-mut-on-the-receiver
[Q-field-depth]: #q-field-depth-does-mut-reach-into-a-structs-fields
[Q-primitives]: #q-primitives-can-mut-go-on-a-number-bool-or-string
[Q-aliasing]: #q-aliasing-does-mut-stop-two-names-changing-one-value
[Q-fresh-returns]: #q-fresh-returns-which-functions-return-mut
[Q-type-param]: #q-type-param-can-mut-wrap-a-bare-type-parameter
[Q-function-types]: #q-function-types-when-can-one-function-type-fill-another
[Q-keyword]: #q-keyword-is-mut-reserved-everywhere
[Q-patterns]: #q-patterns-is-a-name-from-a-pattern-mut
[Q-for-each]: #q-for-each-does-a-for-loop-take-its-list-mut-or-read-only
[Q-opt-in]: #q-opt-in-can-an-experimental-proposal-change-every-program
[mut_on_number_errors]: #new-testsrunmutmut_on_number_errorskrb

<!-- Questions in other proposals -->

[Q-mutability-tuples]: ../tuples/PROPOSAL.md#q-can-an-item-of-a-tuple-be-assigned-to
[Q-immutability]: ../tuple-structs/PROPOSAL.md#q-should-fields-be-immutable-by-default
[Q-mutation]: ../for-each/PROPOSAL.md#q-what-if-the-body-changes-the-array

<!-- Related proposals -->

[Tuples Proposal]: ../tuples/PROPOSAL.md
[Tuple Structs Proposal]: ../tuple-structs/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Lists Proposal]: ../lists/PROPOSAL.md
[List Literals Proposal]: ../list-literals/PROPOSAL.md
[For-Each Proposal]: ../for-each/PROPOSAL.md
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
[Map Proposal]: ../map/PROPOSAL.md
[Set Proposal]: ../set/PROPOSAL.md
[Generic Trait Methods Proposal]: ../generic-trait-methods/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md
[Rest Binding Proposal]: ../rest-binding/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Type Info Proposal]: ../type-info/PROPOSAL.md
[Lua Transpiler Proposal]: ../lua-transpiler/PROPOSAL.md
[Embedded Library Proposal]: ../embedded-library/PROPOSAL.md
