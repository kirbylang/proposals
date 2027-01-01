---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Static Trait Calls

There should be a way to say which trait a static method comes from, so that two traits can both give a type a static method of one name.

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

Two traits can give a type an *instance* method of one name, and `Label.label(value)` picks one.
A static method has no value to pass, so there is no way to write which one is meant:

```kirby
trait Empty { fun create(): i64; }
trait Sample { fun create(): i64; }

impl Empty for i64 { fun create(): i64 = 0; }
impl Sample for i64 { fun create(): i64 = 7; }
```

```
[main.krb:5:27] Error at 'create': 'create' is already provided to 'i64' by another trait.
```

It is an error even when no file uses both traits. Writing the trait does not help:
`Empty.create()` is `'create' is a static method of 'Empty'. Call it on a type instead.`

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Syntax that names the type and the trait of a static method.
- Letting two traits give a type a static method of one name.

The following is intentionally left out of scope for this proposal:

- Calling a static method on a type parameter, as in `T.create()`. It is an error today, and needs monomorphization ([Generic Types Proposal]).

### How It Works

`i64.create()` keeps working when only one trait in scope has the method. With two, it is an
error that shows how to write each. Rust does the same (E0034, run with rustc 1.100.1), and
writes `<i64 as Empty>::create()`.

### Implementation Plan

#### Part 1: Parser

The syntax that [Q-static-syntax] settles on.

#### Part 2: Type checker

Drop the two "already provided" errors in `src/typecheck.c`. `typchkFindStaticMember()` reports
two traits that are both in scope.

#### Part 3: Compiler

Each trait method is already stored under its trait's name, such as `Empty.create`. A call that
names the trait uses that name (`GetNode.viaTrait`).

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Modules Proposal] — Closed. Calling a trait's method needs a `use` line for the trait.
- [Associated Types Proposal] — Has the same need: Rust's long form `<T as A>::Item`.
- [Generic Types Proposal] — `T.create()` on a type parameter.
- [Primitive Impls Proposal] — Closed. Allowed two traits with an instance method of one name.

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `static_methods_of_one_name_in_two_traits` | Each is called through its trait |
| `static_method_in_two_traits_plain_call_error` | Shows how to write both |
| `static_method_named_with_a_trait_the_type_lacks_error` | Error at the trait |

## Questions

### **Q:** How is it written?

<!-- [Q-static-syntax]: #q-how-is-it-written -->

**Status:** Open

- **(a) `Empty.create[i64]()`.** It starts with the trait, as `Label.label(value)` does. The
  brackets look like type arguments of the method.
- **(b) `(i64 as Empty).create()`.** Close to Rust. `as` also converts numbers, as in `5 as f64`.
- **(c) `i64.Empty.create()`.** Short, and reads as a path.

### **Q:** Can one trait have a static method and another an instance method of that name?

<!-- [Q-static-instance]: #q-can-one-trait-have-a-static-method-and-another-an-instance-method-of-that-name -->

**Status:** Open

It is an error today when some code could use both traits, as one name can't be both when the
program runs.

- **(a) Allow it too.** `value.create()` and `i64.create()` then differ.
- **(b) Keep the error.**

## Glossary

- **Changes**: the changes proposed in this document.
- **Static method**: a method without `self`, called on a type.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Associated Types Proposal]: ../associated-types/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md

<!-- Questions -->

[Q-static-syntax]: #q-how-is-it-written
