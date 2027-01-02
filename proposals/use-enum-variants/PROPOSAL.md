---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Use Enum Variants

A `use` line should be able to bring in the variants of an enum, so that `Circle(2)` can be written for `Shape::Circle(2)`.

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

A variant always needs the name of its enum:

```kirby
// src/shapes.krb
pub enum Shape { Circle(i64), Square }
```

```kirby
// bin/main.krb
use shop::shapes::Shape::Circle;
```

```
[bin/main.krb:1:19] Error at 'Shape': 'Shape' is not in src/shapes.krb, and there is no file src/shapes/Shape.krb.
```

The message is also wrong: `Shape` is in that file.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `use shop::shapes::Shape::Circle;` and `use shop::shapes::Shape::{Circle, Square};`.
- Building a value with the short name.

The following is intentionally left out of scope for this proposal:

- `*` for all variants. See the [Prelude Wildcard Proposal] for where `*` is allowed.
- Leaving out the enum's name without a `use` line.

### Implementation Plan

#### Part 1: Looking up names

`resolveUsePath()` in `src/modules.c`, and `moduleOfUse()` which reports its errors, look for a
module at each part of the path. The last one can be an enum. A `Binding` then holds the enum and
the variant.

#### Part 2: Values

`Circle(2)` and `Square` become the same tree as `Shape::Circle(2)` and `Shape::Square`.

#### Part 3: Errors

The wrong message above can be fixed alone: say that `Shape` is an enum, and that its variants
are written `Shape::Circle`.

#### Part 4: Language server

Completion offers the variants after `Shape::` in a `use` line.

## Impacts

### Existing Syntax Or Behavior

- Programs that compile today keep their meaning.

### Related Proposals

- [Modules Proposal] — Closed.
- [Enums Proposal] — Closed. Left using a variant without its enum's name to modules.
- [Pattern Matching Proposal] — Closed. Decided that a pattern writes the enum's name ([Q-variant-patterns]).

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `use_a_variant` | Runs, with and without a value |
| `use_variants_with_braces_and_as` | Runs |
| `use_a_variant_that_is_missing_error` | Says that the enum has no such variant |
| `use_a_variant_with_the_name_of_a_function_error` | Error at the declaration |

## Questions

### **Q:** Can the short name be used in a pattern?

<!-- [Q-variant-patterns]: #q-can-the-short-name-be-used-in-a-pattern -->

**Status:** Open

```kirby
match (shape) {
    Circle(radius) => radius,
    Square => 0,
}
```

`Square` alone is a pattern today. It matches anything and names the value, which is why the
[Pattern Matching Proposal] kept the enum's name in patterns.

- **(a) Yes, when a `use` line brings in the variant.** Rust does this. Without the line, or with
  a typing mistake, `Square` matches everything.
- **(b) Only with values,** as in `Circle(radius)`, which can't be a name.
- **(c) No.** Patterns always write `Shape::Square`.

## Glossary

- **Changes**: the changes proposed in this document.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Enums Proposal]: ../enums/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Prelude Wildcard Proposal]: ../prelude-wildcard/PROPOSAL.md

<!-- Questions -->

[Q-variant-patterns]: #q-can-the-short-name-be-used-in-a-pattern
