---
status: Draft
category: feature
created: 2026-12-12
from_commit: 459ce07d
---

# Proposal: Array Length Value

An impl for an array declares its length as `const N`, as in `impl[T, const N] [T; N]`. `N` can be used in types. Using it as a value in the body compiles and then fails when the program runs. This proposal decides what `N` is in a method body: a number equal to the length, or an error with a clear message.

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

`const N` is part of the impl's parameters ([Primitive Impls Proposal] section 4). A body can use it as a type, as in `other: [T; M]`. A body that uses it as a value passes the type checker and fails at run time (checked on `main`):

```kirby
trait Size {
    fun size(self): i64;
}

impl[T, const N] Size for [T; N] {
    fun size(self): i64 {
        return N;
    }
}

fun main(): unit {
    let a: [i64; 3] = [1, 2, 3];
    @println(a.size());
}
```

```
Undefined variable 'N'.
[main.krb:7:16] in size()
[main.krb:13:16] in main()
```

The error comes from the virtual machine, not the compiler, so it only shows when the method is called. The same number is available when the method has a `self`:

```kirby
fun size(self): i64 {
    return self.len();   // 3
}
```

So the first thing missing is an error at compile time. The second is whether `N` should work as a value at all, which only matters for a method with no `self`. Such a method has no array to ask. `fun zeros(): Self` for an array is the example, and a static method in an array impl can not be called today ([Q-list-lookup] in the [Default In Place Proposal]).

## Proposed Changes

Decided by [Q-value-or-error]. Whichever way it goes, using `N` in a body stops being a run-time error.

### Goals and Non Goals

What this proposal covers:

- What `N` means in the body of an array impl, and the error when it can't be used.

The following is intentionally left out of scope for this proposal:

- A repeat literal such as `[0; 100]`, which would be the main use of `N` as a value ([Q-repeat] in the [List Literals Proposal]).
- Calling a static method on an array type ([Q-list-lookup]).
- A program writing `const N` on a plain function. That is already an error: `A program can declare 'const' parameters only on an impl for a list or array.`

### Implementation Plan

#### Part 1: The error

A variable name in an array impl body that matches a `const` parameter is reported by the type checker. The message depends on [Q-value-or-error].

#### Part 2: The value, if chosen

For a method with `self`, `N` compiles to the length of `self`. For a method without `self`, the length would have to come from the type at the call. That is a second part, and it waits on [Q-static-n].

## Impacts

### Existing Syntax Or Behavior

- A program that uses `N` as a value fails when it runs today. It can not be relied on, so no working program changes.
- Only the standard library writes `const N` ([Primitive Impls Proposal]), so the change is visible to a program only through its own impls for arrays ([PR #266]).

### Related Proposals

- [Primitive Impls Proposal] — Closed. It introduced `const N` in an impl.
- [Default In Place Proposal] — `Default` for an array needs `N` without a `self`, and a way to call a static method on an array type.
- [List Literals Proposal] — a repeat literal would take a length, which `N` could supply.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

##### NEW: tests/run/primitive_methods/array_impl_length_value.krb

The program above, with `N` read in a method that has `self`.

###### Expected Outcome

Decided by [Q-value-or-error]: `3`, or a compile error that names `N` and points to `self.len()`.

## Outcome

<!-- Appears only once the proposal is no longer Draft. -->

## Questions

### **Q-value-or-error:** Is `N` a number in the body, or an error?

<!-- [Q-value-or-error]: #q-value-or-error-is-n-a-number-in-the-body-or-an-error -->

**Status:** Open

Options: (a) `N` is an `i64` equal to the array's length, the same value as `self.len()`. A program can write either. (b) `N` is a type-level name only. Using it as a value is a compile error such as `'N' is an array length, not a value. Use self.len().` One way to get the number, and a smaller change. (c) Leave it a run-time error.

(c) keeps an error that comes late and says nothing useful.

### **Q-static-n:** Does `N` work in a method with no `self`?

<!-- [Q-static-n]: #q-static-n-does-n-work-in-a-method-with-no-self -->

**Status:** Open

Only matters if (a) above. A method such as `fun zeros(): Self` needs the length from the type the caller expects, so the checker has to pass it on at the call. Options: (a) `N` only in methods with `self`. (b) `N` in static methods too, once they can be called and the length is known at the call.


## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Array length parameter**: `const N` after `impl`. It stands for the length of the array the impl is for.
- **Static method**: A method with no `self` receiver, such as `fun zeros(): Self`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
[Q-list-lookup]: ../default-in-place/PROPOSAL.md#q-list-lookup-how-does-the-checker-find-default-for-a-list
[List Literals Proposal]: ../list-literals/PROPOSAL.md
[Q-repeat]: ../list-literals/PROPOSAL.md#q-repeat-should-there-be-a-repeat-literal-such-as-0-100
[PR #266]: https://github.com/kirbylang/kirbylang/pull/266

<!-- Questions -->

[Q-value-or-error]: #q-value-or-error-is-n-a-number-in-the-body-or-an-error
[Q-static-n]: #q-static-n-does-n-work-in-a-method-with-no-self
