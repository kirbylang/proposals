---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Non-Stopping Functions

Some functions stop the program on a bad position, a bad number or an empty list. This proposal gives each one a sibling that returns an `Option` or a `Result` instead, so a program can ask first. It was Part E of the [Result Proposal].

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

A position can come from a user and a number can come from a file, so a program can not always know in advance that a call is safe. Today it has to check by hand, or stop.

| Stops the program today                              | Message                                                            |
| ---------------------------------------------------- | ------------------------------------------------------------------ |
| `v[i]` with `i` past the end                         | `Array index out of bounds.`                                       |
| `v.remove(i)`, `v.insert(i, x)` with a bad position  | `index -1 out of bounds. list length: 3`                           |
| `slice` on a list, an array or a string              | `function @str_slice expects argument 3 to be between 0 and 3 but got 9.` |
| `a + 1` past the largest `i64`                       | `Integer overflow: 9223372036854775807 + 1 doesn't fit in i64, ...` |
| `a / 0`, `a % 0`                                     | `function / expects argument 1 to be a non-zero number but got 0.` |
| `@sqrt(-1.0)`                                        | `function @sqrt expects argument 1 to be a non-negative number but got -1.` |
| `@pow(0.0, -1.0)`                                    | `function @pow can't raise 0 to a negative power (-1).`            |

The messages were printed by a build of `from_commit`. When the bad value is written in the source, such as `v[3]` on an array of one item, the compiler reports it before the program runs.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A sibling that does not stop the program, for each function in the table above
- `first` and `last` on lists
- What `@stdin` and `@prompt` do with input that is too long

The following is intentionally left out of scope for this proposal:

- Changing what the existing functions do
- `@assert`, `@panic` and `@exit`. Stopping is their job.
- The `?` operator. See the [Try Operator Proposal].

### Implementation Plan

This plan is preliminary.

#### Part 1: Names and results

A sibling that returns a `Result` starts with `try_`, as Rust's `try_from` does. A sibling that returns an `Option` has a plain name, such as `get` or `checked_add`.

Each keeps its name and its behavior. Each gets a sibling:

| Function                            | Sibling                                                                                   | Returns                                       |
| ----------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------- |
| `v[i]`                              | `v.get(i)`                                                                                | `Option[T]`                                   |
| (none)                              | `v.first()`, `v.last()`                                                                   | `Option[T]`                                   |
| `v.remove(i)`                       | `v.try_remove(i)`                                                                         | `Result[T, string]`                           |
| `v.insert(i, x)`                    | `v.try_insert(i, x)`                                                                      | `Result[unit, string]`                        |
| `slice` on a list or an array       | `try_slice(start, end)`                                                                   | `Result[[T], string]`                         |
| `slice` on a string                 | `try_slice(start, end)`                                                                   | `Result[string, string]`                      |
| `+` `-` `*` `/` `%` on a number kind | `checked_add`, `checked_sub`, `checked_mul`, `checked_div`, `checked_mod` ([Q-checked-names]) | `Option[T]` for that number kind              |
| `@sqrt`, `@pow`                     | `@try_sqrt`, `@try_pow`                                                                   | `Result[f64, string]`                         |

The `Err` holds the message the stopping function would have printed. Calling the stopping function is the same as calling its sibling and then `expect`. A cast `x as u8` that is out of range has the same shape (`u8::try_from(x)`), but it needs a conversion trait that does not exist, so it is left out.

Not given a sibling, because the caller controls the argument and checks it with one comparison: `@rand_between` with the minimum above the maximum, `@str_repeat` with a negative count, and a `@str_replace` result that is too large. This can change if programs turn out to need them.

`"héllo".slice(0, 2)` returns half of the `é` and prints `h�` today (run on `8fcbf73d`). `try_slice` has the same question as `slice`, and it is the [String Encoding Proposal]'s ([Q-boundary]), not this one's.

#### Part 2: Lists and arrays

- `get`, `first`, `last`, `try_remove`, `try_insert` and `try_slice`, written in Kirby in `stdlib/stdlib.krb` where a position can be checked first.

#### Part 3: Numbers

- The checked operators and `@try_sqrt`, `@try_pow`. An operator sibling needs C code that reports overflow without stopping, next to the code in `src/number_ops.c`.

#### Part 4: Input

- What [Q-input-limit] decides, in `src/native.c`.

#### Part 5: Docs and tooling

- The book, `docs/CHANGELOG.md` and the pages in `docs/hovers/`.

## Impacts

### Existing Syntax Or Behavior

- The existing functions keep their names and behavior.
- A program that declares a method of the same name in its own impl may clash with a new standard library method.

### Related Proposals

- [Result Proposal] — Closed. Set the rule for what returns a `Result`: a failure that depends on the outside world changes the function, and a mistake in the program gets a sibling.
- [Strings Proposal] — `@str_from_bytes` and `@str_from_code` return a `Result` there.
- [String Encoding Proposal] — `try_slice` on a string has the same question as `slice` about a position inside a character ([Q-boundary]).
- [Collection Methods Proposal] — Methods on lists and arrays.
- [Try Operator Proposal] — Makes a `Result` shorter to pass on. Neither proposal needs the other.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/lists/list_get.krb

```kirby
fun main(): unit {
  let temperatures: [i64] = [12, 15, 9];
  @println(temperatures.get(1));
  @println(temperatures.get(10));
}
```

###### Expected Outcome

Prints `Some(15)`, then `None`.

##### NEW: tests/run/lists/list_try_remove_bad_position.krb

```kirby
fun main(): unit {
  let queue: [string] = ["ana", "bo"];
  @println(queue.try_remove(5));
}
```

###### Expected Outcome

Prints an `Err` with the message `remove` would have stopped with. The list is unchanged.

##### NEW: tests/run/numbers/checked_add_overflow.krb

```kirby
fun main(): unit {
  let largest = 9223372036854775807;
  @println(largest.checked_add(1));
}
```

###### Expected Outcome

Prints `None`.

## Questions

### **Q:** What do `@stdin` and `@prompt` do when the input is too long?

<!-- [Q-input-limit]: #q-what-do-stdin-and-prompt-do-when-the-input-is-too-long -->

**Status:** Open

Both read at most `MAX_INPUT_BYTES`. Past that, `@stdin` prints `stdin() exceeded maximum length.` and `@prompt` prints `input() exceeded maximum length.` and stops the program (checked in `src/native.c`). The input comes from outside the program, so Part A puts it in Part B. But `@prompt` already returns an `Option[string]` for end of input, and a `Result[Option[string], string]` is awkward to write for a case this rare. Options: (a) `@stdin(): Result[string, string]` and `@prompt(message): Result[Option[string], string]`. Every reader unwraps. (b) Keep both as they are, and add `@try_stdin` and `@try_prompt` that return the `Result`, as Part E does. (c) Leave them. A limit that big is a resource limit and not a result of the program's logic.

(b) is the recommendation. The common call stays short.

### **Q:** What are the number operator siblings called?

<!-- [Q-checked-names]: #q-what-are-the-number-operator-siblings-called -->

**Status:** Open

Part A names a sibling by what it returns: `try_` for a `Result` and a plain name for an `Option`. A number operator sibling returns an `Option` (the only failure is "no answer"), so it has a plain name. Options: (a) `checked_add`, as Rust has it. (b) `add_checked`, which sorts next to `add`. (c) Return a `Result` and call it `try_add`, so the message says which operation overflowed.

(a) is the recommendation. A reader coming from Rust knows it.

## Glossary

- **Changes**: the changes proposed in this document.
- **Sibling**: a second function that does the same job and reports failure in its result.
- **Option**: an enum with two variants, `Some(value)` and `None`.
- **Result**: an enum with two variants, `Ok(value)` and `Err(error)`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Result Proposal]: ../result/PROPOSAL.md
[Strings Proposal]: ../strings/PROPOSAL.md
[String Encoding Proposal]: ../string-encoding/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Try Operator Proposal]: ../try-operator/PROPOSAL.md

<!-- Questions and external links -->

[Q-input-limit]: #q-what-do-stdin-and-prompt-do-when-the-input-is-too-long
[Q-checked-names]: #q-what-are-the-number-operator-siblings-called
[Q-boundary]: ../string-encoding/PROPOSAL.md#q-should-a-position-inside-a-character-be-an-error-or-round-to-the-nearest-start
