---
status: Draft
category: feature
created: 2027-01-01
from_commit: 9bddd003
---

# Proposal: Compiled Modules

A module should be usable without its source. Today every module is compiled from source each time.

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

To use another project's code, `krb` needs its source files. A project can't be shared without
them, and its files are checked and compiled again for every program.

Kirby can write a compiled program to a file, but it holds no types (`src/compiled_unit.h`).
Two things are missing:

- **The interface of a module:** its public names, their types, and which types implement which
  traits. The type checker needs this ([Q-interface]).
- **The bodies of its generic code,** so that the compiler can make a copy for a new type
  ([Q-bodyform]).

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- What a compiled module holds.
- Checking and compiling a program against modules that have no source.

The following is intentionally left out of scope for this proposal:

- Finding and downloading projects. See the [Dependencies Proposal].
- Modules compiled from source. They are built ([Modules Proposal]).

### How It Works

**Waits for monomorphization** (Part 5 of the [Generic Types Proposal]), which decides what the
compiler needs from a generic function.

The rules of modules do not change:

- What a project ships is its `pub` names.
- The orphan rule is checked with only the project's own source and the interfaces of what it
  uses ([Modules: Q-coherence][Q-coherence]).
- A name is resolved in the file that wrote it, before any copy of generic code is made, and
  `pub` is checked there.

### Implementation Plan

#### Part 1: The interface

Write a module's public names, types and impls to a file, and let the type checker read them in place of source.

#### Part 2: Code without type parameters

Use a module whose public names are not generic. Its bytecode is already complete.

#### Part 3: Generic code

Ship the bodies, and make copies from them.

#### Part 4: Finding them

Where `krb` looks for compiled modules, and which command writes one.

## Impacts

### Existing Syntax Or Behavior

- Nothing changes for modules with source.

### Related Proposals

- [Modules Proposal] — Closed. This was its Part 8.
- [Generic Types Proposal] — Needs its Part 5, monomorphization. Its Part 6 describes compiled modules and the orphan rule.
- [Embedded Library Proposal] — Its `KRBC` file holds one compiled unit. The interface could go beside it.
- [Tooling Data Proposal] — Closed. Which debug information a compiled module carries.
- [Dependencies Proposal] — Left dependencies without their source to this proposal.
- [Debugger Proposal] — A module without its source can still hold lines and names.
- [Macros Proposal] — Shares [Q-reflect-shared].

### Testing Plan

#### E2E Tests

The projects go in `tests/fixtures/modules/`, and the tests in `tests/run/modules/`.

| Test | Expected outcome |
| --- | --- |
| `program_uses_a_compiled_module` | Runs without the module's source |
| `compiled_module_hides_private_names_error` | Same error as with source |
| `compiled_module_with_a_generic_function` | Runs with a struct of the program |
| `compiled_module_of_another_krb_version_error` | Names both versions |

## Questions

### **Q:** What does a module's interface hold, and in what format?

<!-- [Q-interface]: #q-what-does-a-modules-interface-hold-and-in-what-format -->

**Status:** Open

It has to hold enough for the type checker of the program that uses the module. Still to settle:

- whether it goes in the `KRBC` file beside the bytecode, or in a file of its own. `src/unit_bytes.c`
  writes that file, with a format version and the Kirby version, and `krb` refuses a file from
  another version ([Embedded Library Part 9]);
- how a program notices an interface that it can't read.

### **Q:** In what form does a module ship its generic bodies?

<!-- [Q-bodyform]: #q-in-what-form-does-a-module-ship-its-generic-bodies -->

**Status:** Open

- **(a) The checked syntax tree.** It is the simplest and exists already. It is larger, and ties the
  file format to the shape of the tree.
- **(b) A smaller form made from the tree.** More work, and it changes less between versions of the
  compiler.

Shipped code still needs to know where it came from, for errors and the debugger
([Tooling Data Proposal]).

### **Q:** How are a compiled module and its interface found?

<!-- [Q-find]: #q-how-are-a-compiled-module-and-its-interface-found -->

**Status:** Open

A module with source is found by its path in `src`. Without source, something has to say which file
holds `shop::math`.

### **Q:** How does this fit with compile-time reflection?

<!-- [Q-reflect-shared]: #q-how-does-this-fit-with-compile-time-reflection -->

**Status:** Open

An interface records the fields and types of a struct. Reflection, from the [Macros Proposal], needs
the same information.

## Glossary

- **Changes**: the changes proposed in this document.
- **Module interface**: what a compiled module says about itself: its public names, their types and impls.
- **CompiledUnit**: Kirby's compiled form of a program (`src/compiled_unit.h`): bytecode, constants and strings, with no types.
- **Monomorphization**: compiling generic code by making a separate copy for each set of types it is used with.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Embedded Library Proposal]: ../embedded-library/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Dependencies Proposal]: ../dependencies/PROPOSAL.md
[Debugger Proposal]: ../debugger/PROPOSAL.md
[Macros Proposal]: ../macros/PROPOSAL.md

<!-- Other links -->

[Q-coherence]: ../modules/PROPOSAL.md#q-what-is-the-coherence-rule-across-modules
[Embedded Library Part 9]: ../embedded-library/PROPOSAL.md#part-9-compiled-scripts-and-a-runtime-only-build

<!-- Questions -->

[Q-interface]: #q-what-does-a-modules-interface-hold-and-in-what-format
[Q-bodyform]: #q-in-what-form-does-a-module-ship-its-generic-bodies
[Q-reflect-shared]: #q-how-does-this-fit-with-compile-time-reflection
