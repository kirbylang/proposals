---
status: Draft
category: feature
created: 2026-12-16
from_commit: 83b9d9d2
---

# Proposal: Combined Type Arguments

When several values must have one type, and each says only part of it, the checker should put the parts together.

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

`Result::Ok(1)` says what `T` is, and `Result::Err("lost")` says what `E` is. Together they say the whole type, but none of these compile:

```kirby
let readings = [Result::Ok(1), Result::Err("lost")];
let reading = if (ready) { Result::Ok(1) } else { Result::Err("lost") };
let first = pick(Result::Ok(1), Result::Err("lost"));
```

```
Error at 'Ok': Can't tell the type arguments of 'Result'. Give the variable a type, such as 'Result[i64, i64]'.
```

The suggestion is wrong: the second argument is `string`, not `i64`.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A list, the branches of an `if`, the arms of a `match` and the arguments of a generic call combine the type arguments their values give
- A suggestion in the error that uses the types the checker does know

The following is intentionally left out of scope for this proposal:

- A tuple. Its items have independent types.
- Using a later line of a function to work out the type of an earlier one

### Implementation Plan

This plan is preliminary.

#### Part 1: Keep what a value knows

Today a variant either has all its type arguments or reports an error. The checker needs a way to hold a partly known type while it looks at the other values. The functions involved are `typchkInferHinted`, `typchkIsBareVariant`, `typchkEndsInBareVariant` and `typchkCheckGenericCall` in `src/typecheck.c`.

#### Part 2: Combine

Merge the known arguments of every value in the group. Two different types for one argument are the usual mismatch error.

#### Part 3: The message

Suggest only the known types, and mark the unknown ones.

#### Part 4: Docs

`docs/TYPES.md` and `docs/CHANGELOG.md`.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning. Some programs that are errors today compile.

### Related Proposals

- [Enums Proposal] — Closed. A variant with no values already takes its type from the other items ([PR #282]). This proposal extends that to partly known types.
- [Comparison Type Inference Proposal] — The same kind of gap across `==`.
- [Never Type Proposal] — Closed. An argument that nothing fills stays unknown, and is not `never`.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Each test is a program with an `.argv` file, as `tests/README.md` in kirbylang describes.

##### NEW: tests/run/enums/result/list_of_ok_and_err.krb

```kirby
fun main(): unit {
  let readings = [Result::Ok(1), Result::Err("lost")];
  @println(readings[1]);
}
```

###### Expected Outcome

Prints `Err(lost)`.

##### NEW: tests/run/errors/enum_type_argument_not_given.krb

```kirby
fun main(): unit {
  let readings = [Result::Ok(1), Result::Ok(2)];
}
```

###### Expected Outcome

Does not compile. Nothing says what `E` is, and the suggestion names `i64` for `T` only.

## Questions

### **Q:** How is an unknown type written in the suggestion?

<!-- [Q-unknown-hint]: #q-how-is-an-unknown-type-written-in-the-suggestion -->

**Status:** Open

Options: (a) `Result[i64, _]`, though `_` is not a type a program can write. (b) `Result[i64, E]`, using the parameter's name. (c) Words: `'Result' also needs its error type`.

## Glossary

- **Changes**: the changes proposed in this document.
- **Type argument**: the type written in brackets, such as `i64` in `Option[i64]`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Enums Proposal]: ../enums/PROPOSAL.md
[Never Type Proposal]: ../never-type/PROPOSAL.md
[Comparison Type Inference Proposal]: ../comparison-type-inference/PROPOSAL.md

<!-- Questions and external links -->

[PR #282]: https://github.com/kirbylang/kirbylang/pull/282
