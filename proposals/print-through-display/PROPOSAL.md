---
status: Draft
category: feature
created: 2026-12-12
from_commit: 459ce07d
---

# Proposal: Print Through Display

The print functions write a list, an array or a tuple themselves: the type checker builds a plan, and the compiler writes the brackets, the commas and each item. They never call the `Display` impl that the standard library has for that list. Printing and interpolating a list use two different pieces of code that happen to give the same text. This proposal looks at making the print functions call the type's own `Display` impl, and whether that is worth doing.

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

A list has a `Display` impl in `stdlib/stdlib.krb`:

```kirby
impl[T: Display] Display for [T] {
    fun to_string(self): string = "[" + self.join(", ") + "]";
}
```

`$"{list}"` and `list.to_string()` use it. `@println(list)` does not. With the impl's text changed to `<1; 2>`, this prints (checked):

```kirby
let a: [i64] = [1, 2];
@println(a);            // [1, 2]
@println($"{a}");       // <1; 2>
@println(a.to_string()); // <1; 2>
```

Today both give `[1, 2]`, because the two pieces of code were written to match. A change to one has to be made to the other. The same holds for arrays and for tuples of one to eight items. The print path is `argUsesDisplay` in `src/typecheck.c`, which leaves lists, arrays and tuples out so that the compiled bytecode of every program that prints one stays the same.

## Proposed Changes

Remove that exclusion. `@println(list)` compiles to a call of the list's `to_string`, then prints the text, as a struct with a `Display` impl does.

### Goals and Non Goals

What this proposal covers:

- One place that says how a list, an array or a tuple is written.

The following is intentionally left out of scope for this proposal:

- What the print functions accept.
- Numbers, `string` and `bool`. They keep their built-in formatting ([Q-print-display] in the [Primitive Impls Proposal]).

### Implementation Plan

#### Part 1: Remove the exclusion

In the type checker's print handling, a list, an array and a tuple take the same path as any type that implements `Display`. Trying this on a copy of `main` gives (checked): The build works, and 72 of 7665 tests fail. Every one is a bytecode listing (`.err` file) that gains one line, `OP_INVOKE ... 'Display.to_string'`, before the print call. No test's output changes.

#### Part 2: Remove the plan

Once nothing uses it, the plan that writes a list item by item (`DisplayPlan`, `typchkDisplayPlan`, and the compiler code that reads it) has no work left for lists, arrays and tuples. Whether any of it stays depends on what else uses it, which has not been checked.

## Impacts

### Existing Syntax Or Behavior

- Program output does not change.
- The printed bytecode of any program that prints a list, array or tuple gains one `OP_INVOKE` line. 72 snapshots change.
- A print builds the whole text first and then writes it. The plan today writes pieces as it goes. The cost has not been measured.

### Related Proposals

- [Print Requires Display Proposal] — it removes the case this plan handles for an item with no `Display`. If it is built first, that part of the plan can go without this proposal.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

##### CHANGED: the 72 bytecode listings

Each listing gains one `OP_INVOKE` line. The list of files comes from running the suite after the change.

###### Expected Outcome

Only `.err` listings differ. Every `.out` file stays the same.

##### NEW: tests/run/display/print_list_uses_display_impl.krb

Prints a list, an array and a tuple, then prints the same values by `$"{value}"` and `.to_string()`.

###### Expected Outcome

The three forms give the same text, because they run the same code.

## Outcome

<!-- Appears only once the proposal is no longer Draft. -->

## Questions

### **Q-worth-it:** Is it worth changing, given that no output changes?

<!-- [Q-worth-it]: #q-worth-it-is-it-worth-changing-given-that-no-output-changes -->

**Status:** Open

The gain is that there is one place to change. The costs are 72 snapshots, an extra string built per print, and work on a part of the compiler that works. Options: (a) Do it. (b) Leave it, and write a test that fails if the two ever differ, which is cheaper and does not touch the compiler. (c) Do it only when `Display` for lists has to change for another reason.


## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Display plan**: What the type checker builds for a print of a list, an array or a tuple: the type's shape, so the compiler can write the brackets and each item.
- **Bytecode listing**: The text that `krb` can print for a program, one line per instruction. Test snapshots of it are the `.err` files.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Print Requires Display Proposal]: ../print-requires-display/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Q-print-display]: ../primitive-impls/PROPOSAL.md#q-should-printing-use-a-primitives-display-impl

<!-- Questions -->

[Q-worth-it]: #q-worth-it-is-it-worth-changing-given-that-no-output-changes
