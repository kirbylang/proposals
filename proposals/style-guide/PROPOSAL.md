---
status: Draft
category: tooling
created: 2026-12-05
from_commit: ee4518c2
---

# Proposal: Style Guide

One written standard for how Kirby code looks: what names are spelled like, and
how code is laid out. The names follow Rust's casing rules. The layout rules
are the ones the [Formatter Proposal] will print.

Most of this proposal records choices the owner has already made, so the
formatter and every later proposal can use them. The choices that are still
open are listed in [Questions], and the ones deliberately left out for now are
named in [Goals and Non Goals].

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

### Existing vs Proposed Behaviors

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

Checked at `from_commit` (see [Appendix A]). The counts that mention "after the
rename series" were taken after the four patches in [Part 1] were applied to
that commit.

- **No written standard.** `AGENTS.md` said only "Match the file" for Kirby code
  and described functions in tests as `camelCase`. No proposal sets a rule for
  names or layout.
- **Names disagreed.** Of the 82 native functions, 53 had a capital letter in
  the name (`@strConcat`, `@parseInt`) and none had an underscore. The standard
  library had `toString`, `isEmpty` and `toList` next to `index_of`,
  `floor_div` and `get_year`. Tests and examples held 60 distinct camelCase
  names (`firstItem`, `makePair`) and many snake_case ones.
- **Types already agree.** Every `struct`, `trait` and `enum` in the tests
  starts with a capital letter, apart from tests that name a type in lower case
  on purpose to test shadowing.
- **Layout disagrees.** Across the 1,982 `.krb` files (17,417 lines) in
  `tests/`, `stdlib/`, `examples/` and `example_project/`, after the rename
  series:

  | What                                          | Count |
  | --------------------------------------------- | ----- |
  | Files whose first indented line uses 4 spaces | 612   |
  | Files whose first indented line uses 2 spaces | 269   |
  | Files using 1 or 5 spaces                     | 2     |
  | Lines longer than 80 / longer than 100        | 101 / 41 |

- **A number suffix can be written with a capital.** The scanner accepts `12u8`
  and `12U8`, `1.5f32` and `1.5F32`. It lowercases only the first letter of the
  suffix (`numberSuffixLength` in `src/scanner.c`, and the same step in
  `src/parser.c`), so the capital form is `U8`, `I64`, `F32`. One file uses a
  capital suffix and 128 use lower case.
- **`let` is not the same as a constant item.** `const` exists only for an
  array length parameter, such as `impl[T, const N]`, and only the standard
  library can use it. A top level `let` with a comptime value is the nearest
  thing to a constant.

### What is missing

1. **A place to look.** A new function, a new native or a new proposal has no
   rule to follow, so each one picks its own spelling.
2. **A target for the formatter.** A formatter needs one answer for every layout
   question, and it needs to know which answers can be changed.
3. **A reason to rename.** Without a standard, a rename of the native functions
   has no stated goal, and the next native added could go back to camelCase.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- The casing of every kind of name ([Naming]).
- The layout rules for indentation, braces, spaces and blank lines ([Layout]).
- How a number suffix is written ([Number suffixes]).
- A record of what the owner has decided and when ([Decisions]).
- The baseline rename that makes the existing code follow the naming rules
  ([Part 1]).

The following is intentionally left out of scope for this proposal:

- **Line width.** Not decided. [Q-width] stays open and the formatter cannot
  decide when to break a list until it is answered.
- **Short blocks on one line.** Not decided. [Q-one-line] stays open.
- **Trailing commas.** The owner wants them, and they need a language change
  first. That is the [Trailing Commas Proposal].
- **Names of C code.** This is a guide to Kirby code and to native function
  names only.
- **Words inside names.** Whether a getter is `get_year` or `year`, and which
  words start a conversion, is [Q-word-choice].
- **Checking names with a tool.** Unit tests check native and standard library
  names today. Checking user code is for the [Linter Proposal] and is not
  decided there.

### Decisions

The owner's answers, with the date they were given. Only what the owner chose is
recorded here. Everything else is in [Questions].

| Date       | Decision                                                                                                   |
| ---------- | ---------------------------------------------------------------------------------------------------------- |
| 2026-12-05 | Identifiers, functions and methods are `snake_case`, and so are native functions (`@str_concat`)           |
| 2026-12-05 | Existing Kirby code is not canon for style                                                                 |
| 2026-12-05 | The rest of the naming follows Rust's casing: `PascalCase` for types, traits and enum variants            |
| 2026-12-05 | The old names are removed with no aliases, in a hard rename                                                |
| 2026-12-05 | The `get_` prefix on getters is kept for now ([Q-word-choice])                                             |
| 2026-12-05 | One level of indent is 4 spaces                                                                            |
| 2026-12-05 | `{` goes at the end of the line that opens the block                                                       |
| 2026-12-05 | Line width is left out for now ([Q-width])                                                                 |
| 2026-12-05 | Short blocks on one line are left out for now ([Q-one-line])                                               |
| 2026-12-05 | Trailing commas are wanted. A proposal comes first, to see what they affect ([Trailing Commas Proposal])   |
| 2026-12-05 | The formatter has settings ([Formatter Proposal], Part 10)                                                 |
| 2026-12-05 | A number suffix is formatted in lower case by default. The capital form stays valid and can be chosen by a setting. The repo's tests are exempt |
| 2026-12-05 | A check for a `var` that is never reassigned is wanted ([Linter Proposal])                                 |

### Naming

<!-- [Naming]: #naming -->

The casing follows [Rust's API guidelines][rust-naming], which the owner chose
as the closest to what Kirby wants.

| Kind of name                                   | Casing                 | Example                                  |
| ---------------------------------------------- | ---------------------- | ---------------------------------------- |
| Functions and methods                          | `snake_case`           | `fun parse_int(text: string)`            |
| Native functions                               | `snake_case` after `@` | `@str_concat`, `@read_file_to_string`    |
| Variables, parameters and fields               | `snake_case`           | `let seconds_per_day = 86400;`           |
| Files                                          | `snake_case`           | `string_builder.krb`                     |
| Types and traits                               | `PascalCase`           | `Point`, `Display`                       |
| Enum variants                                  | `PascalCase`           | `Color::Red`                             |
| Type parameters and `const` length parameters  | One or a few capitals  | `T`, `U`, `N`                            |
| Constants                                      | Open, see [Q-constants] |                                         |

Other rules:

- **An acronym or a contraction counts as one word.** In `PascalCase` it is
  `Uuid`, not `UUID`. In `snake_case` it is lower case, as in `parse_uuid`. This
  is Rust's rule. No Kirby name has an acronym today.
- **A digit joins the word before it.** `@rand01` and `f64` are one word each.
- **A name is spelled the same wherever it appears.** A native function's name in
  `src/native.c`, in `stdlib/stdlib.krb`, in a test, in the book and in a VS Code
  hover is the same text.
- **The language does not check this.** Writing `fun firstItem()` is not an
  error. Native names and standard library `fun` names are checked by unit tests
  ([Part 3]).

### Layout

<!-- [Layout]: #layout -->

These are the rules the [Formatter Proposal] prints. Each one has either been
chosen by the owner or is a spacing rule that the existing code already follows
everywhere (see [Appendix A]).

**Lines and indentation**

- One statement or declaration per line.
- Each block, struct, `impl` and `trait` body is indented one level, and one
  level is **4 spaces**. No tabs.
- No spaces at the end of a line. The file ends with exactly one newline.
- The `#!` line, if any, stays the first line, as written.

**Braces**

- `{` goes at the end of the line that opens it, after one space: `fun f() {`,
  `if (a) {`, `struct Point {`.
- `}` goes on its own line, at the indent of the line that opened it. An `else`
  goes on the same line: `} else {`, `} else if (b) {`.
- An empty body is `{}`: `struct Struct {}`, `Self {}`.
- Whether a block with only a value, such as `{ a + b }`, can stay on one line
  is not decided ([Q-one-line]).

**Spaces**

| Where                                                                | Written as                                |
| -------------------------------------------------------------------- | ----------------------------------------- |
| Around a binary operator, `=`, `=>`, `as`, `&&`, `\|\|`, `??`, `\|>` | `a + b`, `x = 1`, `1 as u8`, `a \|> f(_)` |
| After `,` and after `:`; none before                                 | `f(a, b)`, `a: f64`                       |
| After `if`, `while`, `for` and a lambda's `fun`                      | `if (a)`, `fun (a: f64): f64 { a }`       |
| None after a function's name or a call's callee                      | `fun add(`, `add(1, 2)`                   |
| None inside `( )` and `[ ]`                                          | `(a + b)`, `[1, 2]`, `Box[T]`             |
| One inside the braces of a struct literal                            | `Point { x: 1, y: 2 }`                    |
| None after a unary operator                                          | `-a`, `!done`                             |
| In a `for` head, after each `;`                                      | `for (var i = 0; i < 3; i = i + 1)`       |
| In an array type                                                     | `[T; 2]`                                  |

**Blank lines**

- A run of blank lines between two statements becomes one blank line.
- A blank line where none was written is never added.
- Blank lines at the start or end of a block are removed.

**Lists**

A list is the arguments of a call, the parameters of a function, the items of
an array or tuple, the fields of a struct literal, or the type arguments in
`[ ]`.

- When a list is written over several lines, each item goes on its own line, one
  level deeper, and the closing bracket goes on its own line at the opening
  line's indent. A list is never aligned to its opening bracket.
- A list that is written over several lines ends with a comma, once the
  [Trailing Commas Proposal] lands. Until it does, no comma follows the last
  item, because the parser does not accept one.
- The comma in a one item tuple, `(1,)`, always stays, on one line or many.
- When a list is broken, and what is done with a line that is still too long,
  depend on the width ([Q-width]). They are not decided.

```kirby
print_all(
    some_function_with_a_long_name(first_argument, second_argument),
    another_function_with_a_long_name(third, fourth),
);
```

The example shows the trailing comma, which does not run yet.

### Number suffixes

<!-- [Number suffixes]: #number-suffixes -->

A number literal can end with the name of a number kind: `12u8`, `1.5f32`,
`7i64`. The language accepts the first letter of the suffix in lower or upper
case, so `12U8` is the same number.

- The formatter writes the suffix in **lower case** by default, so `12U8` becomes
  `12u8`. The rest of the literal is printed exactly as written, so `1.50` stays
  `1.50`.
- The language keeps accepting the capital form. Nothing is removed from the
  scanner.
- A setting chooses the other spelling, or keeps what was written
  ([Formatter Proposal], Part 10).
- The repo's own `tests/` are exempt, because some of them are about how the
  scanner reads a suffix and have to keep `12U8`.
- Recasing the suffix does not change the program. The formatter's check
  compares a number by its kind and value, and both spellings give the same
  kind.

Changing a suffix is a formatting change, so `krb format --check` reports a file
that holds `12U8`. No separate lint is needed.

### Implementation Plan

#### Part 1: The baseline rename

<!-- [Part 1]: #part-1-the-baseline-rename -->

Before the formatter exists, the existing code is brought in line with
[Naming]. This is delivered to `kirbylang` as four patches, applied in this
order, each built and tested on its own:

| Patch | What it does                                                                                                                          |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | 53 native functions get snake_case names. A unit test checks every registered native name. The old names are removed                   |
| 2     | `toString`, `isEmpty` and `toList` become `to_string`, `is_empty` and `to_list`, including `Display`'s method. A unit test checks stdlib `fun` names |
| 3     | The other 62 names in tests, examples, the book and unit test sources. 2 example files and 35 test files are renamed to match         |
| 4     | `AGENTS.md` and two skills describe the rules                                                                                          |

The getter names such as `get_year` are not changed ([Q-word-choice]).

#### Part 2: The formatter prints the layout

<!-- [Part 2]: #part-2-the-formatter-prints-the-layout -->

The [Formatter Proposal] turns [Layout] and [Number suffixes] into code. It is
the only tool that changes layout. This proposal does not add code.

#### Part 3: Checking names

<!-- [Part 3]: #part-3-checking-names -->

Two unit tests keep the baseline from drifting:

- `unit/native_signatures.c` fails if a registered native name is not `@`
  followed by lower case words joined by single underscores.
- `unit/stdlib.c` fails if a `fun` name in `stdlib/stdlib.krb` has a capital
  letter after a lower case letter or a digit.

Names in user code are not checked by the compiler. A tool that checks them would
be a rule in the [Linter Proposal], and no rule is proposed there yet.

## Impacts

### Existing Syntax Or Behavior

- **No language change.** The rename patches change names in the implementation
  and its tests, not the syntax.
- **Breaking for programs outside this repo.** A program that calls
  `@strConcat` or `n.toString()` stops compiling. This was chosen ([Decisions]).
- **`AGENTS.md`** gets a "Kirby Conventions" section.

### Related Proposals

- [Formatter Proposal] — prints [Layout] and [Number suffixes]. Its style rules
  moved here. It keeps the machinery, the settings and the comments.
- [Trailing Commas Proposal] — the language change behind the trailing comma
  rule in [Layout].
- [Linter Proposal] — the place for a check on user names, and for the check for
  a `var` that is never reassigned.
- [Mut Proposal] — if `mut` is built, its spacing needs a row in [Layout].
- [Strings Proposal], [String Encoding Proposal], [Collection Methods
  Proposal], [Result Proposal], [Set Proposal] and others — their code samples
  still use the old camelCase names. They are renamed in a follow up patch.
  Closed proposals keep the names that were current when they were written.
- [Language Server Proposal] — its VS Code hovers and snippets use the renamed
  natives.

### Testing Plan

The rules in this proposal are tested through the proposals that enforce them.
The two unit tests in [Part 3] already exist in the rename patches. The layout
rules are tested by the formatter's `tests/format/` snapshots, and the number
suffix rule by the tests listed in the [Formatter Proposal].

## Questions

### **Q-width:** How long can a line be?

<!-- [Q-width]: #q-width-how-long-can-a-line-be -->

**Status:** Open, left out for now

Over the 1,982 files, 101 of 17,417 lines are longer than 80 characters and 41
are longer than 100. Options:

- **(a) 80**, the width the C code is formatted to.
- **(b) 100**, which Rust's style guide uses and which breaks fewer of the
  lines written today ([Rust style guide][rust-style]).
- **(c) 120.**
- **(d) No width.** A list stays on one line if it was written on one line and
  stays broken if it was written broken. The output then depends on the input.
  The formatter would need no number.

The formatter cannot break a long list until this is answered, so its first
version can print a list as it was written.

### **Q-one-line:** When does a block stay on one line?

<!-- [Q-one-line]: #q-one-line-when-does-a-block-stay-on-one-line -->

**Status:** Open, left out for now

Many blocks are written on one line, such as `fun add(a: f64, b: f64): f64 { a +
b }` or a lambda `fun (n: f64): f64 { -n }`. Options:

- **(a) Keep it on one line if it was written on one line, has no statements,
  and fits.** Nobody's short functions are stretched to three lines. The output
  depends a little on the input.
- **(b) Put it on one line whenever it has no statements and fits.** One answer
  for every input. A function written on three lines is pulled onto one.
- **(c) Always break a block with something in it.** The simplest rule, and the
  most lines.

Options (a) and (b) need a width, so this depends on [Q-width].

### **Q-constants:** What is a constant, and how is it spelled?

<!-- [Q-constants]: #q-constants-what-is-a-constant-and-how-is-it-spelled -->

**Status:** Open

Rust spells constants `UPPER_SNAKE_CASE`. Kirby has no `const` item. A top level
`let` with a comptime value ([Top-Level Declarations Proposal]) is the closest
thing:

```kirby
let MAX_ITEMS = 10;   // (a) the constant looks different from a variable
let max_items = 10;   // (b) one rule for every name that holds a value
```

- **(a) A top level `let` is `UPPER_SNAKE_CASE`.** A reader can tell a fixed
  value from a variable at a glance, as in Rust. A top level `var` is a global
  that changes and would stay `snake_case`.
- **(b) Everything that holds a value is `snake_case`.** One case fewer, and a
  `let` can move from the top level into a function without a rename.

### **Q-word-choice:** Which words start a getter or a conversion?

<!-- [Q-word-choice]: #q-word-choice-which-words-start-a-getter-or-a-conversion -->

**Status:** Open. The owner chose to keep `get_` for now

Rust's API guidelines say a getter is named after the field, with no `get_`:
`first()`, not `get_first()`, and that a conversion starts with `to_`, `as_` or
`into_` ([Rust naming][rust-naming]). The standard library's date type has
`get_year`, `get_month` and `get_hour`, and `to_string` is now `Display`'s
method.

- **(a) Keep `get_` and the other names as they are.** Chosen for now.
- **(b) Follow Rust: `date.year()`.** Shorter. A field and a method with the same
  name may clash, which has not been checked.
- **(c) Follow Rust for conversions only**: `to_` for a conversion that makes a
  new value, and `is_` for a test that returns `bool`.

This changes names and meanings, not only spelling, so it is not part of the
baseline rename.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Style guide**: The written rules for how code is named and laid out.
- **`snake_case`**: Lower case words joined by single underscores:
  `str_concat`.
- **`PascalCase`**: Words joined with each one starting with a capital letter and
  no underscores: `RightAngle`.
- **`UPPER_SNAKE_CASE`**: Capital letters and underscores: `MAX_ITEMS`.
- **Native function**: A function written in C and called from Kirby with a
  leading `@`, such as `@println`.
- **Number suffix**: The letters at the end of a number literal that give its
  kind, as in `12u8`.
- **Hard rename**: A rename that removes the old name, with no alias that keeps
  it working.
- **Comptime value**: A value fixed by the source text, defined in the
  [Top-Level Declarations Proposal].
- **Width**: The longest a line may be before a list on it is broken.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Decisions]: #decisions
[Goals and Non Goals]: #goals-and-non-goals
[Naming]: #naming
[Layout]: #layout
[Number suffixes]: #number-suffixes
[Appendix A]: #appendix-a--reproducing-the-baseline-claims
[Part 1]: #part-1-the-baseline-rename
[Part 2]: #part-2-the-formatter-prints-the-layout
[Part 3]: #part-3-checking-names

<!-- Questions -->

[Q-width]: #q-width-how-long-can-a-line-be
[Q-one-line]: #q-one-line-when-does-a-block-stay-on-one-line
[Q-constants]: #q-constants-what-is-a-constant-and-how-is-it-spelled
[Q-word-choice]: #q-word-choice-which-words-start-a-getter-or-a-conversion

<!-- Proposals -->

[Formatter Proposal]: ../formatter/PROPOSAL.md
[Trailing Commas Proposal]: ../trailing-commas/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Strings Proposal]: ../strings/PROPOSAL.md
[String Encoding Proposal]: ../string-encoding/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Result Proposal]: ../result/PROPOSAL.md
[Set Proposal]: ../set/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md

<!-- Outside links -->

[rust-naming]: https://rust-lang.github.io/api-guidelines/naming.html
[rust-style]: https://doc.rust-lang.org/style-guide

## Appendix A — Reproducing the baseline claims

Run in `kirbylang` at `from_commit`. The counts in "after the rename series" were
taken with the four patches of [Part 1] applied.

**Native names.**

```shell
grep -oE '\{"@[A-Za-z0-9_]+"' src/native.c | wc -l               # 82
grep -oE '\{"@[a-z0-9]*[A-Z][A-Za-z0-9]*"' src/native.c | wc -l  # 53 at from_commit, 0 after
```

**Layout counts.**

```shell
F=$(find tests stdlib examples example_project -name '*.krb')
echo "$F" | wc -l                                                   # 1982
cat $F | wc -l                                                      # 17417
for f in $F; do grep -m1 -oE '^ +' $f | awk '{print length}'; done | sort | uniq -c
cat $F | awk 'length>80{a++} length>100{b++} END{print a, b}'      # 101 41
```

**Number suffixes are accepted in either case.**

```shell
cat > /tmp/a.krb <<'EOF'
fun main(): unit {
    @println(12U8 == 12u8);
    @println(1.5F32);
}
EOF
./build/debug/kirby-test run /tmp/a.krb    # true, 1.5
grep -lE '\b[0-9][0-9.]*[UIF][0-9]+\b' $F | wc -l   # 1
grep -lE '\b[0-9][0-9.]*[uif][0-9]+\b' $F | wc -l   # 128
```

**`const` is only for array lengths, and a top level `let` is a constant.**

```shell
printf 'const MAX = 10;\n' > /tmp/b.krb && ./build/debug/kirby-test run /tmp/b.krb
# Error at 'const': Expect expression.
printf 'let MAX = 10;\nfun main(): unit { @println(MAX); }\n' > /tmp/c.krb
./build/debug/kirby-test run /tmp/c.krb   # 10
```
