---
status: Draft
category: feature
created: 2026-12-12
from_commit: 459ce07d
---

# Proposal: Print Requires Display

`@print`, `@println`, `@eprint` and `@eprintln` take any value. A struct with no `Display` prints as `Plain instance`, and a function prints as `<fn main>`. An enum without `Display` is already a compile error ([Enums Proposal] [Q-print]). This proposal makes the same rule cover every value: a program can only print a type that implements `Display`. The branch `require-display-to-print` builds it. It is not merged, and it no longer applies to `main`.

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

Printing a value that has no `Display` gives text that says nothing about the value. This is what `main` does today (checked):

```kirby
struct Plain {}

fun main(): unit {
    @println(Plain {});   // Plain instance
    @println(main);       // <fn main>
}
```

A program that forgets `impl Display` compiles and runs. The mistake shows up as odd output. An enum is different: `@println` of an enum with no `Display` is `Can't print Colors. An enum needs to implement Display to be printed.` ([Q-print] in the [Enums Proposal]). Structs, functions and type parameters have no such check, so two kinds of user type follow two rules.

## Proposed Changes

The first argument of a print function must have a type that implements `Display`. A list or array is accepted when its items are, at any depth. These are the errors the branch gives, as its test snapshot records them (the first, second and fifth were also run):

```
Can't print Plain, as it doesn't implement Display.
Can't print T, as it doesn't implement Display.
Can't print [T], as T doesn't implement Display.
Can't print [[Plain]], as Plain doesn't implement Display.
Can't print fun () => unit, as it doesn't implement Display.
```

A number, `string`, `bool` and `unit` implement `Display`, so printing them is unchanged.

### Goals and Non Goals

What this proposal covers:

- One rule for what `@print`, `@println`, `@eprint` and `@eprintln` accept.
- The error text, and where the rule does not reach.

The following is intentionally left out of scope for this proposal:

- How a list or tuple is written once it is accepted. See the standard library's `Display` impls.
- A way to print a value that has no `Display`, see [Q-debug-print].

### Implementation Plan

#### Part 1: The check

The branch adds the check to the type checker's call handling in `src/typecheck.c` (67 lines added, 29 removed), next to the enum check that already exists. A value whose type the checker does not know, such as the result of `@argv`, is not checked. Neither is a print function stored first:

```kirby
struct Plain {}

fun main(): unit {
    let print = @println;
    print(Plain {});   // Plain instance, no error (checked on the branch)
}
```

See [Q-unchecked].

#### Part 2: Bring the branch up to date

The branch is based on `6083c710` (Simple Enums). Merging `main` into it conflicts in 13 files: `book/src/basics.md`, `book/src/reference/builtin-functions.md`, `src/typecheck.c`, `vsc/hovers/@print.md`, `@println.md`, `@eprint.md`, `@eprintln.md`, and six test snapshots. The branch also predates tuples and the `Display` impls for lists and arrays, so the check has to be written again for those. Tuples of one to eight items implement `Display` now, and a tuple of nine or more does not ([Q-big-tuples]).

## Impacts

### Existing Syntax Or Behavior

- **Breaking.** A program that prints a struct, a function, or a type parameter with no `Display` bound stops compiling. The fix is an `impl Display`.
- Programs that print only numbers, strings, `bool`, enums that already need `Display`, and lists of those, are unchanged.
- The tests that print a struct without `Display` change. The branch changes 17 existing tests, among them `print_uses_display`, `print_lists`, `native_fns`, `struct_self` and `enum_many_variants`.
- Docs: `book/src/basics.md`, `book/src/reference/builtin-functions.md`, `docs/TYPES.md`, `docs/CHANGELOG.md`, and the four `docs/hovers` pages for the print functions.

### Related Proposals

- [Enums Proposal] — [Q-print] decided the rule for enums. This proposal is the same rule for every type.
- [Print Through Display Proposal] — the code that writes a list, array or tuple has a case for an item with no `Display`, which prints as before. With this rule that case can't happen.
- [Primitive Impls Proposal] — numbers, `string`, `bool` and `unit` implement `Display`, and printing them keeps its built-in formatting ([Q-print-display] there), so this rule does not change them.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

##### NEW: tests/run/display/print_requires_display_errors.krb

The branch has this test. It prints a struct, a function, a type parameter, and a list, a nested list and an array of items with no `Display`, and checks the seven error lines.

###### Expected Outcome

Each print is a compile error with the text above, and the program does not run.

##### CHANGED: tests that print a struct without `Display`

The branch changes 17 existing tests. A struct that was printed gets an `impl Display`, and an expected error or listing changes where the message does.

###### Expected Outcome

Same output as before, with the struct's own `Display` text where the test printed `Plain instance`.

##### NEW: a tuple of nine items

###### Expected Outcome

Decided by [Q-big-tuples].

## Outcome

<!-- Appears only once the proposal is no longer Draft. -->

## Questions

### **Q-require-display:** Should printing a value with no `Display` be an error?

<!-- [Q-require-display]: #q-require-display-should-printing-a-value-with-no-display-be-an-error -->

**Status:** Open

Options: (a) An error for every type, as the branch does and as enums already are. A forgotten `impl Display` is caught when the program is compiled. It breaks every program that prints such a value. (b) Keep the fallback text. Nothing breaks, and a struct is still easy to print while debugging, but the output says only the type's name, and enums and structs follow different rules.

(a) is what the branch builds.

### **Q-debug-print:** How does a program look at a value that has no `Display`?

<!-- [Q-debug-print]: #q-debug-print-how-does-a-program-look-at-a-value-that-has-no-display -->

**Status:** Open

With (a) above, `@println(point)` is an error until `Point` has a `Display` impl. Options: (a) Write the impl. (b) A separate native for looking at any value, such as `@dbg`. (c) Nothing, since `@typeof` and field reads still work.

### **Q-unchecked:** Should a value the checker can't see through still be checked?

<!-- [Q-unchecked]: #q-unchecked-should-a-value-the-checker-cant-see-through-still-be-checked -->

**Status:** Open

The check runs only where the checker sees `@println(value)` and knows the type. `let print = @println; print(Plain {});` and a value of unknown type still print `Plain instance`. The branch's docs say so. Options: (a) Leave it. (b) Check the call when the function stored in `print` is known to be a print function. (c) Make the print functions themselves reject a value with no `Display` at run time.

### **Q-big-tuples:** What happens to a tuple of nine or more items?

<!-- [Q-big-tuples]: #q-big-tuples-what-happens-to-a-tuple-of-nine-or-more-items -->

**Status:** Open

It has no `Display` impl, and `@println((1, 2, 3, 4, 5, 6, 7, 8, 9))` prints it today (checked). With the rule, it is an error. Options: (a) An error, as for any type with no `Display`. The limit is the same as for the other tuple traits ([Q-tuple-traits] in the [Collection Methods Proposal]). (b) Print tuples of any size, as a special case. (c) Raise the limit.


## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Display**: The built-in trait `trait Display { fun to_string(self): string; }`.
- **Print functions**: `@print`, `@println`, `@eprint` and `@eprintln`.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Enums Proposal]: ../enums/PROPOSAL.md
[Q-print]: ../enums/PROPOSAL.md#q-how-does-an-enum-value-print
[Print Through Display Proposal]: ../print-through-display/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Q-print-display]: ../primitive-impls/PROPOSAL.md#q-should-printing-use-a-primitives-display-impl
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Q-tuple-traits]: ../collection-methods/PROPOSAL.md#q-should-a-tuple-implement-eq-ord-and-display

<!-- Questions -->

[Q-require-display]: #q-require-display-should-printing-a-value-with-no-display-be-an-error
[Q-debug-print]: #q-debug-print-how-does-a-program-look-at-a-value-that-has-no-display
[Q-unchecked]: #q-unchecked-should-a-value-the-checker-cant-see-through-still-be-checked
[Q-big-tuples]: #q-big-tuples-what-happens-to-a-tuple-of-nine-or-more-items
