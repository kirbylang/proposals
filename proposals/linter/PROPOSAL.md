---
status: Draft
category: tooling
created: 2026-12-05
from_commit: ee4518c2
---

# Proposal: Linter

A tool that reports code that is legal but probably not what the writer wanted.
The first check is a `var` that is never given a new value. It should be a
`let`. The second is a comma after `..`, which is not needed.

A linter is not the formatter. The formatter changes how code looks and never
changes what it means. A linter points at code and says why, and leaves the
choice to the writer. The owner asked for this check and said it may be
unrelated to the formatter.

The title and the folder name are working titles.

---

## How to read this document

### Living Document

This proposal is a living document while in Draft status. It's an ongoing
process to understand the changes being proposed and what impacts they will
have. That research is largely tracked in the form of [Questions].

### Linking

[Links] in this document are defined as link references.

### Terminology

Technical terms are kept to a minimum. Where a term is unavoidable, it is
defined in the [Glossary] below.

### Existing Vs Proposed Behaviors

- When the proposal text says Kirby "does" or "has" something, that is true
  for the current implementation.
- When the proposal text says Kirby "should" or "will" do something, that is
  true after changes presented in this proposal.

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code
  blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

### What Kirby has today

- **No warnings.** Every message the compiler prints is an error and stops the
  program. A program that is legal but suspicious runs without a word.
- **`let` and `var` are both legal everywhere.** `let` forbids giving the name a
  new value. `var` allows it. Nothing says a `var` that is never given a new
  value should have been a `let`.
- **`let` only locks the name.** The value behind it can still change: a field
  can be set, `@list_push` works, and `xs[0] = x` works on a `let`. So "never
  reassigned" is about the name, and the check does not need to look at those.
- **`let` needs a value.** `let x: i64;` is an error, and `var x: i64;`
  followed by one assignment is legal. A `var` declared with no value must not
  be reported, because `let` could not replace it.
- **There is no compound assignment.** `n += 1` does not exist. Giving a name a
  new value is always `n = ...`, which is a `NODE_ASSIGN` in the AST.

```kirby
fun main(): unit {
    var greeting = "hi";      // never assigned again: should be `let`
    var count = 0;
    count = count + 1;        // assigned: stays `var`
    @println(greeting);
    @println(count);
}
```

### What is missing

1. **A place for checks that are not errors.** The compiler has no way to say
   "this is legal, but look at it".
2. **A check that `let` is used.** Without one, `var` becomes the habit and the
   difference between the two keywords stops meaning anything to the reader.

## Proposed Changes

### Goals and Non Goals

- A `krb lint` command that reads files and prints rules that were broken, with
  the file, line and the rule's name ([The command]).
- Two rules to start: `var-never-reassigned` ([The first rule]) and
  `comma-after-rest` ([The second rule]).
- A third rule: `unused-use` ([The third rule]).
- A level for each rule, set in `kirby.project.toml` ([Q-level]).
- A way to turn a rule off ([Q-off]).

The following is intentionally left out of scope for this proposal:

- **Changing code.** No automatic fix in the first version ([Q-fix]).
- **Style.** Layout is the [Formatter Proposal]. Names are the [Style Guide
  Proposal], and a rule that checks them is a later rule ([Q-names]).
- **More rules.** Unused variables, unused functions and the like are not
  proposed. They would be separate rules once this one works. Code that can
  never run is another: a statement after a call to a function that returns
  `never` (`@panic`, `@exit` or one of the program's own) compiles with no
  message ([Never Type Proposal]).
- **Making a warning an error in the compiler.** The compiler stays as it is.

### The command

<!-- [The command]: #the-command -->

```shell
krb lint file.krb
krb lint dir/
```

- Prints one line per finding: `file.krb:2: 'greeting' is never assigned again.
  Use 'let'. [var-never-reassigned]`.
- Exits `0` when there is nothing to report and `1` when there is. A file that
  does not compile is reported as an error, as `krb run` does, and the linter
  does not run on it.
- It reads the AST after the type checker, so it sees the same program the
  compiler sees.

### The first rule

<!-- [The first rule]: #the-first-rule -->

**`var-never-reassigned`.** A name declared with `var` and an initial value is
reported when nothing in its scope gives it a new value.

- **Counts as a new value:** `name = ...`, anywhere the name can be seen,
  including inside a closure that captures it.
- **Does not count:** setting a field (`p.x = 1`), setting an index
  (`xs[0] = 1`), calling a method or a native on it (`@list_push(xs, 1)`).
  Those leave the name alone, and `let` allows them.
- **Not reported:** a `var` with no initial value, since `let` needs one.
- **Patterns:** `var (a, b) = pair;` reports the names that are never
  reassigned. Whether one `var` can be split into a `let` for some names and a
  `var` for others is [Q-patterns].
- **Top level `var`:** a top level `var` is reported the same way, when no
  function assigns it.
- **Struct fields:** `pub var count: i64;` in a struct is not a binding, and is
  not reported. Whether a field that is never set should be `let` is not
  proposed ([Q-fields]).
- **Loop heads:** `for (var i = 0; ...; i = i + 1)` is assigned in the head, so
  it is not reported.

### The second rule

<!-- [The second rule]: #the-second-rule -->

**`comma-after-rest`.** A comma after a final `..` is reported. Nothing can
follow `..`, so the comma does nothing. The program still compiles and runs
([Trailing Commas Proposal]).

```kirby
let [first, ..,] = names;      // reported
let [first, ..] = names;       // not reported
let [.., last,] = names;       // not reported: the comma follows `last`
```

The finding reads `file.krb:1: A comma after '..' is not needed.
[comma-after-rest]`. The first line above runs today. The third needs the
[Rest Position Proposal]. Once the [Default In Place Proposal] is built, the rule
also covers `Point { x: 1, .., }` and `Point { ..Default.default(), }`.

### The third rule

<!-- [The third rule]: #the-third-rule -->

**`unused-use`.** The `use` lines of the [Modules Proposal] are built. A name from a `use` line that the
file never uses is reported. Its level is `warn` unless the project sets another.

```kirby
use shop::cart;                      // reported: nothing starts with `cart::`
use shop::money::{Money, format};    // reports `format` only

fun main(): unit {
    @println(Money.new(250).get_cents());
}
```

The finding reads `file.krb:1: 'cart' is not used. [unused-use]`.

Every path in code starts with a name from a `use` line or one the file declares. A
local that hides the name is not a use of it. Removing the line never drops an `impl`,
because all of `src` is loaded ([Modules: Q-loaded][Q-loaded]).

A `pub use` is never reported, as its names are for other files ([Re-Exports Proposal]).

**A trait needs the type checker.** Its `use` line is also used by a call of one of its
methods ([Modules: Q-trait-use][Q-trait-use]):

```kirby
use shop::labels::Label;   // used, though the name is not written again

fun main(): unit { @println(5.label()); }
```

So this one file is not enough to know. The rule runs after type checking, with `src`
loaded, and the checker records which trait each call found.

### Implementation Plan

#### Part 1: A pass that finds assignments

Walk the typed AST once. For each binding, record whether any `NODE_ASSIGN`
targets it. The type checker already resolves a name to its declaration, so the
pass does not do name lookup again. A `NODE_VARIABLE` that is the target of
`NODE_ASSIGN` counts, and `NODE_SET` and `NODE_INDEX_SET` do not.

#### Part 2: The command and the output

Add `lint` to the `commands` table in `src/main.c` and a function that returns a
list of findings. The same function can later feed the language server's
diagnostics.

#### Part 3: The rule's tests

Snapshot tests, one idea each: reported, assigned once, assigned in a closure,
assigned only in one branch, set a field, push to a list, no initial value, a
loop counter, a top level `var`.

#### Part 4: The comma after `..`

The AST does not record a trailing comma. The array pattern node, and the struct
literal node once it can hold `..`, need a flag that says a comma followed `..`.
Only the linter reads it, and the formatter's tree comparison ignores it. Tests:
an array pattern with the comma, and without it.

## Impacts

### Existing Syntax Or Behavior

None. The compiler and the language do not change. `krb lint` is a new command.

### Related Proposals

- [Formatter Proposal] — separate tool. The formatter never changes `var` to
  `let`, because that is not a layout change.
- [Style Guide Proposal] — says when to prefer `let`. This proposal is how the
  guide is checked.
- [Trailing Commas Proposal] — Closed. It lets a comma follow `..`, which the
  second rule reports.
- [Default In Place Proposal] and [Rest Position Proposal] — their forms of `..`
  are covered by the second rule.
- [Modules Proposal] — the third rule needs `use` lines.
- [Mut Proposal] — a `mut` argument can change the value behind a name but does
  not give the name a new value, so it does not count as an assignment.
- [Language Server Proposal] — its diagnostics could show findings in the
  editor ([Q-editor-lint]).
- [Projects Proposal] — rules could be set in `kirby.project.toml` ([Q-off]).

### Testing Plan

Parts 3 and 4 list the tests. They are `krb lint` snapshots under `tests/lint/`.

## Questions

### **Q-level:** Can a project choose how serious a rule is?

<!-- [Q-level]: #q-level-can-a-project-choose-how-serious-a-rule-is -->

**Status:** Partly answered

#### Answer

2026-12-30: `unused-use` can be configured, and is a warning by default.

Proposed for the rest:

- The same three levels for every rule, with `warn` as the default:

  ```toml
  [lint]
  unused-use = "warn"
  ```

- The names `off`, `warn` and `error`, as in ESLint. Rust's lints use `allow`, `warn`
  and `deny`.
- `krb lint` exits `1` only for a finding of an `error` rule. [The command] says it
  does for any finding, which was written before there were levels. A project that
  wants its checks to fail sets the rule to `error`.

### **Q-off:** How is a rule turned off?

<!-- [Q-off]: #q-off-how-is-a-rule-turned-off -->

**Status:** Open

- **(a) A comment on the line before:** `// lint-allow: var-never-reassigned`.
  Needs the scanner to keep comments, which the [Formatter Proposal] adds.
- **(b) A list in `kirby.project.toml`.** Applies to the whole project. The levels
  of [Q-level] give this.
- **(c) Both.**

### **Q-patterns:** What happens when only some names in a `var` pattern change?

<!-- [Q-patterns]: #q-patterns-what-happens-when-only-some-names-in-a-var-pattern-change -->

**Status:** Open

`var (a, b) = pair;` where only `b` is assigned later. `let` and `var` cannot be
mixed in one pattern today. Options: report nothing, report that `a` could be
`let` and say it needs a split, or leave patterns out of the first version.

### **Q-fields:** Should a field that is never set be `let`?

<!-- [Q-fields]: #q-fields-should-a-field-that-is-never-set-be-let -->

**Status:** Open, not in the first version

### **Q-fix:** Should the linter fix what it finds?

<!-- [Q-fix]: #q-fix-should-the-linter-fix-what-it-finds -->

**Status:** Open

Changing `var` to `let` is a change of one word and is safe by the rule itself.
It can be added as `krb lint --fix` once the check is trusted.

### **Q-names:** Should a rule check names?

<!-- [Q-names]: #q-names-should-a-rule-check-names -->

**Status:** Open

The [Style Guide Proposal] sets the casing. A rule that reports `fun firstItem()`
would reuse the same check the unit tests use for native names.

### **Q-editor-lint:** Do findings show in the editor?

<!-- [Q-editor-lint]: #q-editor-lint-do-findings-show-in-the-editor -->

**Status:** Open, depends on the [Language Server Proposal].

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Linter**: A tool that points out code that is legal but probably a mistake
  or against the style guide.
- **Binding**: A name declared with `let` or `var` and the value it holds.
- **Reassigned**: Given a new value with `name = value`.
- **Finding**: One thing the linter reports.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[The command]: #the-command
[The first rule]: #the-first-rule
[The second rule]: #the-second-rule
[The third rule]: #the-third-rule

<!-- Questions -->

[Q-off]: #q-off-how-is-a-rule-turned-off
[Q-patterns]: #q-patterns-what-happens-when-only-some-names-in-a-var-pattern-change
[Q-fields]: #q-fields-should-a-field-that-is-never-set-be-let
[Q-fix]: #q-fix-should-the-linter-fix-what-it-finds
[Q-names]: #q-names-should-a-rule-check-names
[Q-editor-lint]: #q-editor-lint-do-findings-show-in-the-editor

[Q-level]: #q-level-can-a-project-choose-how-serious-a-rule-is
[Q-loaded]: ../modules/PROPOSAL.md#q-are-files-that-no-use-line-leads-to-loaded
[Q-trait-use]: ../modules/PROPOSAL.md#q-does-calling-a-traits-method-need-a-use-of-the-trait

<!-- Proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Re-Exports Proposal]: ../re-exports/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Never Type Proposal]: ../never-type/PROPOSAL.md
[Style Guide Proposal]: ../style-guide/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Projects Proposal]: ../projects/PROPOSAL.md
[Trailing Commas Proposal]: ../trailing-commas/PROPOSAL.md
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
[Rest Position Proposal]: ../rest-position/PROPOSAL.md
