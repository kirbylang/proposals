# Roadmap

This is a high level view of the proposals and how they relate to each other.

## Epics

| Stage | Proposal                                                                                   | Needs                                                             | Status      | Notes                                                                                                                |
| ----- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------- |
| 1     | [Top-Level Declarations]                                                                   |                                                                   | Done        | [PR #173]                                                                                                            |
| 1     | [Tooling Data]: [Part 1: the span][td-1], [Part 2: a span on every node][td-2]             |                                                                   | Done        | [PR #291], [PR #295]                                                                                                 |
| 1     | [Tooling Data]: [Part 4: instruction origins][td-4] to [Part 7: what reaches the VM][td-7] |                                                                   | Done        | [PR #292], [PR #293], [PR #294], [PR #296], [PR #297], [PR #298]. Source names, lines, columns, local variable names |
| 1     | [Generic Types]: [Part 3: type parameters][gt-3]                                           |                                                                   | Done        | [PR #169], [PR #170]                                                                                                 |
| 1     | [Projects]                                                                                 |                                                                   | Done        | [PR #350]. Built with source modules, which add `name` ([module naming][Q-naming])                                   |
| 2     | [Generic Types]: [Part 4: trait bounds][gt-4]                                              | generic-types: type parameters                                    | Done        | [PR #176]                                                                                                            |
| 2     | [Macros], with [spans that survive generation][mc-8]                                       | tooling-data: spans                                               | Ready       | Macros need origins on spans. Builds on the comptime values of top-level-declarations ([Q-comptime])                 |
| 2     | [Type Info]                                                                                | tooling-data: spans                                               | Done        | [PR #310], [PR #312], [PR #314], [PR #319]. Keeping going past a parse error moved to [Error Recovery]                                                                                                                                                                |
| 3     | [Generic Types]: [4.7: a primitive fills a bound][gt-4.7]                                  | generic-types: trait bounds; primitive-impls                      | Done        | [PR #262]. A number, string, bool, unit, list or array with an impl fills a bound. Generic code finds the method by name when it runs. [PR #265] gives lists and arrays `Display`, `Eq` and `Ord` |
| 3     | [Generic Types]: [Part 5: monomorphization][gt-5]                                          | generic-types: type parameters, trait bounds; tooling-data: spans | Ready       | Each specialized copy keeps its source spans. Calls on primitives in generic code become direct ([4.7][gt-4.7])      |
| 2     | [Modules]: [source modules][mo-1]                                                          | top-level-declarations                                            | Done        | [PR #348], [PR #349], [PR #350]. `use`, `pub`, `module` blocks, `std` modules and `krb check`. Replaced `libs`       |
| 3     | [Dependencies]                                                                             | modules: source modules                                           | Ready       | Using another project, from a folder or git                                                                          |

## Features

| Stage | Proposal                                                                  | Needs                                                                                                    | Status      | Notes                                                                                                                                                |
| ----- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | [Tuples]                                                                  |                                                                                                          | Done        | [PR #205]                                                                                                                                            |
| 1     | [Enums]: [Part A: plain variants][en-a]                                   |                                                                                                          | Done        | [PR #202]                                                                                                                                            |
| 1     | [Destructuring]: [struct patterns][de-struct], [array patterns][de-array] |                                                                                                          | Done        | [PR #218], [PR #220], [PR #222]                                                                                                                      |
| 1     | [For-Each]: [Part A: arrays][fe-a]                                        |                                                                                                          | Ready       |                                                                                                                                                      |
| 1     | [String Encoding]                                                         |                                                                                                          | Ready       |                                                                                                                                                      |
| 1     | [Primitive Impls]: calls on values whose type is known                    |                                                                                                          | Done        | [PR #178]. Standard library impls only                                                                                                               |
| 1     | [Primitive Impls]: impls written by programs                              |                                                                                                          | Done        | [PR #192]. A program's own traits. [PR #266] adds lists and arrays                                                                                   |
| 1     | [Trait Types]                                                             |                                                                                                          | Ready       |                                                                                                                                                      |
| 1     | [Unimplemented]                                                           |                                                                                                          | Ready       | Typed `never` ([Never Type] is built), so it fits any type and ends a path                                                                           |
| 1     | [Never Type]                                                              |                                                                                                          | Done        | [PR #253]. `???` gets the type when [Unimplemented] is built. A `match` on a generic enum of `never` is [Never Variant Match]                        |
| 1     | [Trailing Commas]                                                         |                                                                                                          | Done        | [PR #261]                                                                                                                                            |
| 1     | [Pipeline]                                                                |                                                                                                          | Ready       | `a \|> f(_)`. Parser, type check and compiler only, no new opcodes. Design [questions are open][Q-pipe-precedence]                                   |
| 1     | [List Literals]                                                           |                                                                                                          | Ready       | A bare `[1, 2, 3]` is a list. `[1, 2, 3; _]` is a fixed size array. Breaks programs that use array natives on a bare literal                         |
| 1     | [Default In Place]                                                        |                                                                                                          | Ready       | `Default.default()` takes its type from where it is used. `Point { .. }` fills the rest of a struct from its `Default` impl. `[T]` gets a `Default`  |
| 2     | [Rest Binding]                                                            | destructuring: array patterns                                                                            | Ready       | `let [a, ..rest] = xs;`. A list gives a list, an array `[T; n]` gives `[T; n - k]`. [Open question][Q-rest-type]                                     |
| 2     | [Rest Position]                                                           | destructuring: array patterns                                                                            | Ready       | `let [first, .., last] = xs;`. One new instruction, counted from the end. Tuples: [open][Q-tuple-rest]                                               |
| 2     | [Tuple Structs]                                                           | tuples                                                                                                   | Ready       | Includes its patterns, `let Value(v) = x;`                                                                                                           |
| 2     | [Ordering]                                                                | enums: plain variants                                                                                    | Ready       | `cmp` returns `Ordering::Less`, `Equal` or `Greater` and not an `i64`. Every `Ord` impl and 43 test files change. Draft                              |
| 2     | [Pattern Matching]                                                        | destructuring: struct and array patterns; enums: plain variants                                          | Done        | [PR #251]. Patterns for the values in a variant came with Enums Part B ([PR #254])                                                                   |
| 2     | [Strings]                                                                 | string-encoding                                                                                          | Not started |                                                                                                                                                      |
| 2     | [Destructuring]: [tuple patterns][de-tuple]                               | tuples                                                                                                   | Done        | [PR #219]                                                                                                                                            |
| 2     | [Collection Methods]                                                      | primitive-impls                                                                                          | In progress | [PR #265]: `join`, `contains` and `index_of`, `Display`, `Eq` and `Ord` on lists and arrays, built before monomorphization ([Q-generics-order]). [PR #268]: `Display`, `Eq` and `Ord` on tuples of up to 8 items ([Q-tuple-traits]). Left: `sort`, array `map` and `filter`, `Map` and `Set` methods |
| 2     | [Array Length Value]                                                      | primitive-impls                                                                                          | Ready       | Using `N` as a value in an array impl compiles and then fails when the program runs                                                                  |
| 2     | [Print Requires Display]                                                  | primitive-impls                                                                                          | Ready       | Printing a type with no `Display` is an error. An old branch builds it and has to be rewritten                                                       |
| 2     | [Print Through Display]                                                   | primitive-impls                                                                                          | Ready       | Lists, arrays and tuples print by calling their `Display` impl                                                                                       |
| 2     | [Scripts]                                                                 | top-level-declarations                                                                                   | Ready       | One name and one set of rules for REPL, `exec` and script file code                                                                                  |
| 3     | [Generic Traits]                                                          | generic-types: type parameters, trait bounds                                                             | Done        | Parts 1 to 4: traits with their own type parameters, impls on generic types and several impls of one trait ([PR #270], [PR #271], [PR #272])         |
| 3     | [Generic Trait Methods]                                                   | generic-types: type parameters, trait bounds                                                             | Ready       | Trait method signatures with type parameters, such as `fun sort[T: Ord](items: [T]): unit;`. Works in an `impl` today                                |
| 3     | [Error Recovery]                                                          | type-info                                                                                                | Done        | A broken file gets type errors, hover and go to definition. [PR #322], [PR #323], [PR #324], [PR #325], [PR #326]                                                        |
| 3     | [Folder Lib Files]                                                        | modules: source modules                                                                                  | Ready       | `src/math/lib.krb` is `shop::math`. Breaks a module called `lib` |
| 3     | [Module Constants]                                                        | modules: source modules                                                                                  | Ready       | A top-level `let` that uses one from another module |
| 3     | [Names Through Super]                                                     | modules: source modules                                                                                  | Ready       | `super::Tea` when the file has `use shop::tea::Tea;` |
| 3     | [Nested Use Lists]                                                        | modules: source modules                                                                                  | Ready       | `use shop::{math::{add, sub}, cart};` |
| 3     | [Parent File Names]                                                       | modules: source modules                                                                                  | Ready       | `src/math/trig.krb` sees the private names of `src/math.krb` |
| 3     | [Paths Without Use]                                                       | modules: source modules                                                                                  | Ready       | `shop::math::add(1, 2)` with no `use` line |
| 3     | [Prelude Wildcard]                                                        | modules: source modules                                                                                  | Ready       | `use shop::prelude::*;`, and no other `*` |
| 3     | [Project Visibility]                                                      | modules: source modules                                                                                  | Ready       | `pub` inside the project only. Best before projects are shared |
| 3     | [Re-Exports]                                                              | modules: source modules                                                                                  | Done        | `pub use shop::money::Money;`. [PR #367] |
| 3     | [Static Trait Calls]                                                      | modules: source modules                                                                                  | Ready       | Which trait a static method is from. Syntax is [open][Q-static-syntax] |
| 3     | [Use Enum Variants]                                                       | modules: source modules                                                                                  | Ready       | `use shop::shapes::Shape::Circle;`. Patterns are [open][Q-variant-patterns] |
| 3     | [Use In Blocks]                                                           | modules: source modules                                                                                  | Ready       | A `use` line in a function or block |
| 3     | [Use Self]                                                                | modules: source modules                                                                                  | Ready       | `use shop::math::{self, add};` |
| 3     | [Ranges]                                                                  | for-each: arrays; generic-types: type parameters, trait bounds                                           | Not started | `a..b`, `a..=b`, `Range[T]`. `Display` and `Eq` for it wait for [generic-traits][Generic Traits]                                                     |
| 3     | [Enums]: [Part B: variants that carry values][en-b]                       | pattern-matching                                                                                         | Done        | [PR #254]                                                                                                                                            |
| 3     | [Match Guards]                                                            | pattern-matching                                                                                         | Ready       | `n if (n < 0) => ...`. No new token. A guarded arm does not count toward handling every case                                                         |
| 3     | [Match Alternatives]                                                      | pattern-matching                                                                                         | Ready       | `1                                                                                                                                                   |
| 3     | [Binding Patterns]                                                        | pattern-matching                                                                                         | Ready       | A name for the whole value. Syntax is [open][Q-binding-syntax]: `@` clashes with natives                                                             |
| 4     | [Compiled Modules]                                                        | generic-types: monomorphization; modules: source modules                                                 | Not started | A module without its source. Must ship generic bodies ([body form][Q-bodyform]) |
| 4     | [Associated Types]                                                        | generic-traits                                                                                           | Ready       | `type Item;` in a trait, `type Item = i64;` in an impl, `I::Item`, and `Source[Item = i64]` in a bound. Draft                                        |
| 4     | [Generic Supertraits]                                                     | generic-traits                                                                                           | Ready       | `trait Numbered: Source[i64]`                                                                                                                        |
| 4     | [Trait Parameter Bounds]                                                  | generic-traits                                                                                           | Ready       | `trait Report[T: Display]`                                                                                                                           |
| 4     | [Repeated Trait Impls]                                                    | generic-traits; primitive-impls                                                                          | Ready       | Several impls of one generic trait for numbers, strings, lists, arrays and tuples                                                                    |
| 4     | [From and Into]: [Parts 1 and 2: the traits][fi-1]                        | generic-traits                                                                                           | Ready       | `From[T]` and `Into[T]` in the standard library, and several `From` impls on one type. `Into` is written by hand. Draft                              |
| 4     | [Enums]: [Part C: type parameters][en-c]                                  | enums: variants that carry values; **generic-types: type parameters**                                    | Done        | [PR #275], [PR #276], [PR #277], [PR #279], [PR #280], [PR #281], [PR #282], [PR #290]: generic enums, `Option[T]`, `Result[T, E]`, `??` on an `Option`, and `nil` removed |
| 4     | [Range Patterns]                                                          | pattern-matching; ranges                                                                                 | Not started | `0..13 => ...`. Whole numbers only, with the ends written                                                                                            |
| 4     | [Collection Variant Equality]                                             | enums: variants that carry values                                                                        | Ready       | `==` on a variant that holds a list or an array                                                                                                      |
| 5     | [From and Into]: [Parts 3 and 4: the general impls][fi-3]                 | from-into: the traits; generic-types: monomorphization; repeated-trait-impls                             | Not started | `impl[T, U: From[T]] Into[U] for T`, and every type converts into itself                                                                             |
| 5     | [Result]                                                                  | enums: type parameters; pattern-matching                                                                 | Done        | [PR #279], [PR #284], [PR #285]: `Result[T, E]`, its methods and the natives that return an `Option` or a `Result`. The `?` operator and the functions that do not stop the program have their own rows |
| 5     | [Map]                                                                     | enums: type parameters                                                                                   | Ready       | `get` and `remove` return `Option[V]`. Written in Kirby ([where][Q-map-where]). String and number keys need only `Hash` impls ([4.7][gt-4.7])        |
| 5     | [Iterator Trait] (was [For-Each]: [Part C][fe-c])                         | for-each: arrays; ranges; enums: type parameters; **generic-types: type parameters**; **generic-traits**; associated-types | Not started | `Iterator`, `Iterable`                                                                                                                               |
| 5     | [Option Equality]                                                         | enums: type parameters                                                                                   | Ready       | `impl Eq for Option[T]`                                                                                                                              |
| 5     | [Comparison Type Inference]                                               | enums: type parameters                                                                                   | Ready       | `reading == Result::Ok(1)`                                                                                                                           |
| 5     | [Combined Type Arguments]                                                 | enums: type parameters                                                                                   | Ready       | `[Result::Ok(1), Result::Err("lost")]`                                                                                                               |
| 5     | [Never Variant Match]                                                     | enums: type parameters                                                                                   | Ready       | Whether a `match` names a variant that holds `never`                                                                                                 |
| 5     | [Native Enum Arguments]                                                   | enums: type parameters                                                                                   | Ready       | A native that takes an `Option` or a `Result`. No native needs it yet                                                                                |
| 6     | [Set]                                                                     | map                                                                                                      | Not started | A map with no values. Uses no `Option`, so it could follow Map's storage ([Q-set-order]). Literal: [open][Q-set-literal]                             |
| 6     | [Try Operator]                                                            | result                                                                                                   | Ready       | `?`, and the open question of the error type                                                                                                         |
| 6     | [Non-Stopping Functions]                                                  | result                                                                                                   | Ready       | `get`, `try_slice`, `checked_add` and the like                                                                                                       |

**Bold** marks an epic.

## Current focus

The order the implementation is following now, in three tracks. Each step has
its own patches. A step moves to Done in the tables above when its last patch
lands. The tracks are independent apart from the needs shown, so work can go on
in any of them.

**Language.** Associated types, then loops and collections.

| Step | Proposal                                     | Needs   |
| ---- | -------------------------------------------- | ------- |
| L3a  | [Associated Types]                           |         |
| L6   | [For-Each]: [Part A: arrays][fe-a], [Ranges] |         |
| L7   | [Map], [Iterator Trait]                      | L3a, L6 |
| L8   | [Set]                                        | L7 ([Map]) |

**Tooling.** Editor support (IntelliSense) is the primary goal. Linting,
formatting and debugging come next, all at the same level.

Next are symbol search, file and alias renames, and completion extras. Diagnostics, hover, go to
definition, document symbols, find references, rename, completion, parameter hints and
refactorings are built.

| Step | Proposal                         | Covers                                              | Needs |
| ---- | -------------------------------- | --------------------------------------------------- | ----- |
| T3   | [Project Symbol Search]          | Jump to a declaration by name                       |       |
| T4   | [Rename Files and Prefixes]      | Update `use` lines when a file is renamed           |       |
| T4   | [Rename Aliases]                 | Rename an `as` name in every file that uses it      |       |
| T5   | [Completion Extras]              | Order, templates and names not loaded               |       |

Nothing has to be built before any of these, so they can be built in any order.

Then linting, formatting and debugging, in any order. Whether spans on the AST
are enough for the formatter, or a concrete syntax tree is needed, is not
covered by a proposal yet. Settle it before T8.

| Step | Proposal                                                          | Needs |
| ---- | ----------------------------------------------------------------- | ----- |
| T6   | [Linter]: the `var-never-reassigned` and `comma-after-rest` rules |       |
| T6a  | [Linter]: the `unused-use` rule, [Formatter]: remove unused `use` lines | T6, T8     |
| T7   | [Formatter]: [Part 1: comments][fm-1], [Part 5: the check][fm-5]  |       |
| T8   | [Formatter]: [Part 3: the style][fm-3] onwards                    | T7    |
| T9   | [Debugger]                                                        |       |

**Modules.** Modules compiled from source are built. Modules
shipped without their source need monomorphization, because they must ship generic
bodies ([body form][Q-bodyform]). [Dependencies] are compiled from source, so they
do not wait for it either. Collection Methods do not wait for it. The
standard library writes list and array methods in Kirby and the VM finds them by
name at run time ([4.7][gt-4.7], [PR #265], [Q-generics-order]).
Monomorphization will make those calls direct.

| Step | Proposal                                          | Needs                                                         |
| ---- | ------------------------------------------------- | ------------------------------------------------------------- |
| M1   | [Generic Types]: [Part 5: monomorphization][gt-5] |                                                               |
| M2   | [Collection Methods]                              | L7 if methods go through `Iterator`                          |
| M4   | [Dependencies]                                    |                                                               |
| M5   | [Compiled Modules]                                | M1                                                            |

Not in a track, and can be built any time their needs are done:
[Tuple Structs], [Rest Binding], [Rest Position], [List Literals],
[Default In Place], [Pipeline], [Generic Trait Methods], [String Encoding],
[Array Length Value], [Print Requires Display], [Print Through Display],
[Trait Types], [Ordering], [Strings] (after [String Encoding]), [Scripts],
[Unimplemented], [Where Clauses], [Match Guards], [Match Alternatives], [Binding Patterns], [Range Patterns], [Mut],
[Try Operator], [Non-Stopping Functions], [Option Equality],
[Comparison Type Inference], [Combined Type Arguments], [Never Variant Match],
[Collection Variant Equality], [Native Enum Arguments], [Generic Supertraits],
[Trait Parameter Bounds], [Repeated Trait Impls], [Use In Blocks], [Use Self],
[Nested Use Lists], [Use Enum Variants], [Paths Without Use], [Folder Lib Files],
[Prelude Wildcard], [Project Visibility], [Parent File Names], [Names Through Super],
[Module Constants], [Static Trait Calls] and [From and Into]'s first two parts. [Macros], with [spans that survive generation][mc-8], is not in a
track either. It has the same concrete syntax tree question as the formatter.
The dispatch question for tuples and tuple structs
([Q-category]) waited on Primitive Impls, which is done.

## Tooling

| Proposal                                                                                                      | Needs                                                        | Status      | Notes                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ----------- | --------------------------------------------------------------------------------------------------------------------- |
| [Embedded Library]: [Part 9: compiled scripts][el-9]                                                          |                                                              | In progress | The `KRBC` format and `krb build` are built (kirbylang #118). `.krbc` files, `krb compile -o`, `krbLoadBytes` are not |
| [Embedded Library]: [Part 1: runtime without the compiler][el-1] to [Part 8: public header and library][el-8] |                                                              | Ready       |                                                                                                                       |
| [Language Server]: [Part 1: messages][ls-1] to [Part 3: diagnostics][ls-3], [Part 5: VS Code][ls-5]           |                                                              | Done        | [PR #305], [PR #307], [PR #308], [PR #309]. A library file is checked with the libraries listed before it |
| [Language Server]: [Part 4: hover and go to definition][ls-4]                                                 | **type-info**                                                | Done        | [PR #310], [PR #312], [PR #314]. Hover and go to definition work in the checked file, the project's libraries and the stdlib. They work while the file does not parse ([Error Recovery]) |
| [Code Navigation]                                                                                             | **type-info**                                                | Done        | Document symbols, find references and rename. [PR #335], [PR #336], [PR #337], [PR #338], [PR #340], [PR #341], [PR #342]|
| [Completion]                                                                                                  | **error-recovery**                                           | Done        | Completion and parameter hints, in `krb lsp`. Calls of the ten natives that had no signature, and function bodies whose signature has a type error, are now type checked. [PR #343], [PR #344], [PR #345] |
| [Project Symbol Search]                                                                                       | **code-navigation**                                          | Ready       | `workspace/symbol` |
| [Rename Aliases]                                                                                              | **code-navigation**, **re-exports**                          | Ready       | Renaming an `as` name in every file that uses it |
| [Rename Files and Prefixes]                                                                                   | **code-navigation**                                          | Ready       | The `use` lines and the paths in `kirby.project.toml`              |
| [Refactorings]                                                                                                | **completion**: saved scopes                                 | Done        | [PR #346]. Extract a variable, function or method, and fill in struct fields and match arms, in `krb lsp` |
| [Completion Extras]                                                                                           | **completion**                                               | Ready       | Order and templates from types, and names from files that are not loaded |
| [Lua Transpiler]                                                                                              |                                                              | Ready       |                                                                                                                       |
| [Debugger]                                                                                                    | **tooling-data: instruction origins to what reaches the VM** | Ready       |                                                                                                                       |
| [Testing]                                                                                                     | **top-level-declarations**                                   | Ready       | Easier after embedded-library                                                                                         |
| [Formatter]: [Part 1: comments][fm-1] and [Part 5: the check][fm-5]                                           |                                                              | Ready       | Comment collection and `astEqual`                                                                                     |
| [Formatter]: [Part 3: the style][fm-3] onwards                                                                | **tooling-data: spans**                                      | Ready       | Literal text and blank lines come from spans. `textDocument/formatting` now that `krb lsp` exists                |
| [Linter]                                                                                                      |                                                              | Ready       | A `lint` command, with two rules to start                                                                             |
| [Style Guide]: [Part 1: the baseline rename][sg-1] and [Part 3: checking names][sg-3]                         |                                                              | Done        | [PR #245]. Part 2, printing the layout, is built by the formatter                                                     |

## Experimental

| Stage | Proposal | Needs | Status      | Notes                                                                                                                      |
| ----- | -------- | ----- | ----------- | -------------------------------------------------------------------------------------------------------------------------- |
| 1     | [Mut]    |       | Ready       | `mut [T]`, `push(mut xs, 1)`, `mut self`. Parts 1 to 3 only add the check. Part 4 marks the standard library and breaks programs |
| 3     | [Where Clauses] | generic-types: trait bounds | Ready       | `where` after a signature. Needs a reserved word                                                                           |

## Progress

| Proposal                 | Category | Status      |
| ------------------------ | -------- | ----------- |
| [Generic Types]          | epic     | Partial     |
| [Dependencies]           | epic     | Not started |
| [Macros]                 | epic     | Not started |
| [Modules]                | epic     | Done        |
| [Projects]               | epic     | Partial     |
| [Tooling Data]           | epic     | Done        |
| [Top-Level Declarations] | epic     | Done        |
| [Type Info]              | epic     | Done        |
| [Array Length Value]     | feature  | Not started |
| [Binding Patterns]       | feature  | Not started |
| [Collection Methods]     | feature  | In progress |
| [Default In Place]       | feature  | Not started |
| [Destructuring]          | feature  | Done        |
| [Enums]                  | feature  | Done        |
| [Error Recovery]         | feature  | Done        |
| [For-Each]               | feature  | Not started |
| [From and Into]          | feature  | Not started |
| [Iterator Trait]         | feature  | Not started |
| [Generic Traits]         | feature  | Done        |
| [Generic Trait Methods]  | feature  | Not started |
| [Associated Types]       | feature  | Not started |
| [List Literals]          | feature  | Not started |
| [Map]                    | feature  | Not started |
| [Match Alternatives]     | feature  | Not started |
| [Match Guards]           | feature  | Not started |
| [Never Type]             | feature  | Done        |
| [Ordering]               | feature  | Not started |
| [Pattern Matching]       | feature  | Done        |
| [Pipeline]               | feature  | Not started |
| [Primitive Impls]        | feature  | Done        |
| [Print Requires Display] | feature  | Not started |
| [Print Through Display]  | feature  | Not started |
| [Range Patterns]         | feature  | Not started |
| [Ranges]                 | feature  | Not started |
| [Rest Binding]           | feature  | Not started |
| [Rest Position]          | feature  | Not started |
| [Result]                 | feature  | Done        |
| [Scripts]                | feature  | Not started |
| [Set]                    | feature  | Not started |
| [String Encoding]        | feature  | Not started |
| [Strings]                | feature  | Not started |
| [Trailing Commas]        | feature  | Done        |
| [Trait Types]            | feature  | Not started |
| [Tuple Structs]          | feature  | Not started |
| [Tuples]                 | feature  | Done        |
| [Unimplemented]          | feature  | Not started |
| [Collection Variant Equality] | feature  | Not started |
| [Combined Type Arguments] | feature  | Not started |
| [Comparison Type Inference] | feature  | Not started |
| [Generic Supertraits]    | feature  | Not started |
| [Native Enum Arguments]  | feature  | Not started |
| [Never Variant Match]    | feature  | Not started |
| [Non-Stopping Functions] | feature  | Not started |
| [Option Equality]        | feature  | Not started |
| [Repeated Trait Impls]   | feature  | Not started |
| [Trait Parameter Bounds] | feature  | Not started |
| [Try Operator]           | feature  | Not started |
| [Compiled Modules]       | feature  | Not started |
| [Folder Lib Files]       | feature  | Not started |
| [Module Constants]       | feature  | Not started |
| [Names Through Super]    | feature  | Not started |
| [Nested Use Lists]       | feature  | Not started |
| [Parent File Names]      | feature  | Not started |
| [Paths Without Use]      | feature  | Not started |
| [Prelude Wildcard]       | feature  | Not started |
| [Project Visibility]     | feature  | Not started |
| [Re-Exports]             | feature  | Done        |
| [Static Trait Calls]     | feature  | Not started |
| [Use Enum Variants]      | feature  | Not started |
| [Use In Blocks]          | feature  | Not started |
| [Use Self]               | feature  | Not started |
| [Code Navigation]        | tooling  | Done        |
| [Completion]             | tooling  | Done        |
| [Completion Extras]      | tooling  | Ready       |
| [Project Symbol Search]  | tooling  | Ready       |
| [Refactorings]           | tooling  | Done        |
| [Rename Aliases]         | tooling  | Ready       |
| [Rename Files and Prefixes] | tooling  | Ready       |
| [Debugger]               | tooling  | Not started |
| [Embedded Library]       | tooling  | In progress |
| [Formatter]              | tooling  | Not started |
| [Language Server]        | tooling  | Done        |
| [Linter]                 | tooling  | Not started |
| [Lua Transpiler]         | tooling  | Not started |
| [Style Guide]            | tooling  | Partial     |
| [Testing]                | tooling  | Not started |
| [Mut]                    | experimental | Not started |
| [Where Clauses]          | experimental | Not started |

## Critical paths

- **Epics:** generic-types: type parameters → trait bounds → monomorphization. Three stages,
  and compiled-modules, a feature, comes after them.
- **Modules:** top-level-declarations (built) → source modules (built) → dependencies. It
  does not wait on monomorphization.
- **Standard library methods:** primitive-impls (built) and monomorphization
  (M1) → collection-methods. A generic method that calls `to_string` on an
  item works for numbers and strings ([4.7][gt-4.7]) by a run-time lookup, and
  collection-methods did not wait for M1 ([PR #265], [Q-generics-order]).
  Monomorphization makes the calls direct.
- **Generic traits:** generic-types: type parameters, trait bounds →
  generic-traits → associated-types → iterator-trait (`Iterator`). It is a
  third path. It does not wait on monomorphization or modules.
- **Features:** destructuring: struct and array patterns → pattern-matching →
  enums: variants that carry values → enums: type parameters → result, map,
  for-each: everything else. Set follows map. Six stages. Joins the epics at
  generic-types: type parameters.

## Unsettled order

Answering these can move a row between stages.

- [Collection Methods: lists alone, or after a `Map`/`Set` sketch?][Q-scope-order]
- [Set: after all of Map, or after Map's storage part?][Q-set-order]
- [Iterator Trait: what does `iter` return?][Q-iter-type] A trait type would make it need [Trait Types].
- Debugger and testing: `krb test` support goes in whichever lands second.

## Not in any proposal

Known work and bugs that no proposal covers. Nothing here has been rejected.

- **A wait of 250 ms after an edit** in the language server. Put off. The work is
  on the kirbylang branch `lsp-on-change-delay`, which is not merged.
- **Cancelling a check** that a later edit replaces.
- **A book page about editor setup.** Put off.
- **A path to a built-in type,** such as Rust's `std::primitive::i64`, so that a program can
  declare a type called `i64`. Decided in [Modules][Q-builtin-names].
- **A `pub` variable with a private type that nobody wrote.** `pub let first = Order { n: 1 };`
  compiles when `Order` is private. With the type written, it is an error.

## Closed

Closed before this roadmap existed: [Additional Native Functions],
[Prefixed Native Functions], [String Interpolation], [Sized Number Types],
[Lists].

## Categories

Each proposal has a `category` in its frontmatter.

| Category       | Meaning                                                            | May need                  | Needed by                       |
| -------------- | ------------------------------------------------------------------ | ------------------------- | ------------------------------- |
| `epic`         | Rare. A massive idea that is split into smaller feature proposals. | epics                     | anything                        |
| `feature`      | Any other change to the language or toolchain.                     | epics, features           | features, tooling, experimental |
| `tooling`      | Standalone tools around the language.                              | anything but experimental | nothing                         |
| `experimental` | Exploring an idea. Its effects stay inside it.                     | anything but experimental | nothing                         |

A proposal that something else needs can't be `experimental`. If one becomes
needed, it moves to another category first.

## Status

Rows in the stage tables:

| Status      | Meaning                          |
| ----------- | -------------------------------- |
| Not started | Something it needs isn't Done    |
| Ready       | Everything it needs is Done      |
| In progress | Being built                      |
| Done        | Built. Links to the PR or commit |

Proposals, in [Progress]:

| Status      | Meaning                                                                                                                |
| ----------- | ---------------------------------------------------------------------------------------------------------------------- |
| Not started | No row is In progress or Done                                                                                          |
| In progress | A row is In progress, none is Done                                                                                     |
| Partial     | Some rows are Done, not all                                                                                            |
| Done        | The proposal is `Closed`. This can come long after its last row, since proposals keep changing as other proposals need |

Rows are never removed. A Done row stays where it is.

Work that a later proposal causes in a Done row belongs to the later
proposal. For example, if generic types is Done before tuples, teaching the
[substitution helper][gt-3.6] about tuple types is part of the tuples
proposal, and generic types doesn't reopen.

## Link References

<!-- Sections -->

[Progress]: #progress

<!-- Proposals -->

[Collection Variant Equality]: ./proposals/collection-variant-equality/PROPOSAL.md
[Combined Type Arguments]: ./proposals/combined-type-arguments/PROPOSAL.md
[Comparison Type Inference]: ./proposals/comparison-type-inference/PROPOSAL.md
[Generic Supertraits]: ./proposals/generic-supertraits/PROPOSAL.md
[Native Enum Arguments]: ./proposals/native-enum-arguments/PROPOSAL.md
[Never Variant Match]: ./proposals/never-variant-match/PROPOSAL.md
[Non-Stopping Functions]: ./proposals/non-stopping-functions/PROPOSAL.md
[Option Equality]: ./proposals/option-equality/PROPOSAL.md
[Repeated Trait Impls]: ./proposals/repeated-trait-impls/PROPOSAL.md
[Trait Parameter Bounds]: ./proposals/trait-parameter-bounds/PROPOSAL.md
[Try Operator]: ./proposals/try-operator/PROPOSAL.md
[Additional Native Functions]: ./proposals/additional-native-functions/PROPOSAL.md
[Associated Types]: ./proposals/associated-types/PROPOSAL.md
[Collection Methods]: ./proposals/collection-methods/PROPOSAL.md
[Debugger]: ./proposals/debugger/PROPOSAL.md
[Array Length Value]: ./proposals/array-length-value/PROPOSAL.md
[Default In Place]: ./proposals/default-in-place/PROPOSAL.md
[Destructuring]: ./proposals/destructuring/PROPOSAL.md
[Embedded Library]: ./proposals/embedded-library/PROPOSAL.md
[Enums]: ./proposals/enums/PROPOSAL.md
[Code Navigation]: ./proposals/code-navigation/PROPOSAL.md
[Completion]: ./proposals/completion/PROPOSAL.md
[Completion Extras]: ./proposals/completion-extras/PROPOSAL.md
[Project Symbol Search]: ./proposals/project-symbol-search/PROPOSAL.md
[Refactorings]: ./proposals/refactorings/PROPOSAL.md
[Rename Aliases]: ./proposals/rename-aliases/PROPOSAL.md
[Rename Files and Prefixes]: ./proposals/rename-files-and-prefixes/PROPOSAL.md
[Error Recovery]: ./proposals/error-recovery/PROPOSAL.md
[For-Each]: ./proposals/for-each/PROPOSAL.md
[Iterator Trait]: ./proposals/iterator-trait/PROPOSAL.md
[Formatter]: ./proposals/formatter/PROPOSAL.md
[Linter]: ./proposals/linter/PROPOSAL.md
[Style Guide]: ./proposals/style-guide/PROPOSAL.md
[Trailing Commas]: ./proposals/trailing-commas/PROPOSAL.md
[From and Into]: ./proposals/from-into/PROPOSAL.md
[Generic Traits]: ./proposals/generic-traits/PROPOSAL.md
[Generic Trait Methods]: ./proposals/generic-trait-methods/PROPOSAL.md
[Generic Types]: ./proposals/generic-types/PROPOSAL.md
[Language Server]: ./proposals/language-server/PROPOSAL.md
[List Literals]: ./proposals/list-literals/PROPOSAL.md
[Lists]: ./proposals/lists/PROPOSAL.md
[Scripts]: ./proposals/scripts/PROPOSAL.md
[Lua Transpiler]: ./proposals/lua-transpiler/PROPOSAL.md
[Macros]: ./proposals/macros/PROPOSAL.md
[Map]: ./proposals/map/PROPOSAL.md
[Mut]: ./proposals/mut/PROPOSAL.md
[Where Clauses]: ./proposals/where-clauses/PROPOSAL.md
[Q-map-where]: ./proposals/map/PROPOSAL.md#q-is-the-map-a-runtime-object-in-c-or-a-struct-in-the-standard-library
[Modules]: ./proposals/modules/PROPOSAL.md
[Compiled Modules]: ./proposals/compiled-modules/PROPOSAL.md
[Folder Lib Files]: ./proposals/folder-lib-files/PROPOSAL.md
[Module Constants]: ./proposals/module-constants/PROPOSAL.md
[Names Through Super]: ./proposals/names-through-super/PROPOSAL.md
[Nested Use Lists]: ./proposals/nested-use-lists/PROPOSAL.md
[Parent File Names]: ./proposals/parent-file-names/PROPOSAL.md
[Paths Without Use]: ./proposals/paths-without-use/PROPOSAL.md
[Prelude Wildcard]: ./proposals/prelude-wildcard/PROPOSAL.md
[Project Visibility]: ./proposals/project-visibility/PROPOSAL.md
[Re-Exports]: ./proposals/re-exports/PROPOSAL.md
[Static Trait Calls]: ./proposals/static-trait-calls/PROPOSAL.md
[Use Enum Variants]: ./proposals/use-enum-variants/PROPOSAL.md
[Use In Blocks]: ./proposals/use-in-blocks/PROPOSAL.md
[Use Self]: ./proposals/use-self/PROPOSAL.md
[Dependencies]: ./proposals/dependencies/PROPOSAL.md
[mo-1]: ./proposals/modules/PROPOSAL.md#part-1-module-names
[Pattern Matching]: ./proposals/pattern-matching/PROPOSAL.md
[Match Guards]: ./proposals/match-guards/PROPOSAL.md
[Never Type]: ./proposals/never-type/PROPOSAL.md
[Ordering]: ./proposals/ordering/PROPOSAL.md
[Match Alternatives]: ./proposals/match-alternatives/PROPOSAL.md
[Binding Patterns]: ./proposals/binding-patterns/PROPOSAL.md
[Q-binding-syntax]: ./proposals/binding-patterns/PROPOSAL.md#q-binding-syntax-how-is-a-name-written-for-the-whole-value
[Range Patterns]: ./proposals/range-patterns/PROPOSAL.md
[Pipeline]: ./proposals/pipeline/PROPOSAL.md
[Q-pipe-precedence]: ./proposals/pipeline/PROPOSAL.md#q-where-does--sit-in-the-precedence-table
[Prefixed Native Functions]: ./proposals/prefixed-native-functions/PROPOSAL.md
[Primitive Impls]: ./proposals/primitive-impls/PROPOSAL.md
[Print Requires Display]: ./proposals/print-requires-display/PROPOSAL.md
[Print Through Display]: ./proposals/print-through-display/PROPOSAL.md
[Projects]: ./proposals/projects/PROPOSAL.md
[Ranges]: ./proposals/ranges/PROPOSAL.md
[Rest Binding]: ./proposals/rest-binding/PROPOSAL.md
[Rest Position]: ./proposals/rest-position/PROPOSAL.md
[Q-rest-type]: ./proposals/rest-binding/PROPOSAL.md#q-rest-type-is-the-rest-of-an-array-an-array-or-a-list
[Q-tuple-rest]: ./proposals/rest-position/PROPOSAL.md#q-tuple-rest-can--go-in-a-tuple-pattern
[Result]: ./proposals/result/PROPOSAL.md
[Set]: ./proposals/set/PROPOSAL.md
[Sized Number Types]: ./proposals/sized-number-types/PROPOSAL.md
[String Encoding]: ./proposals/string-encoding/PROPOSAL.md
[String Interpolation]: ./proposals/string-interpolation/PROPOSAL.md
[Strings]: ./proposals/strings/PROPOSAL.md
[Testing]: ./proposals/testing/PROPOSAL.md
[Tooling Data]: ./proposals/tooling-support-data/PROPOSAL.md
[Top-Level Declarations]: ./proposals/top-level-declarations/PROPOSAL.md
[Trait Types]: ./proposals/trait-types/PROPOSAL.md
[Tuple Structs]: ./proposals/tuple-structs/PROPOSAL.md
[Tuples]: ./proposals/tuples/PROPOSAL.md
[Type Info]: ./proposals/type-info/PROPOSAL.md
[Unimplemented]: ./proposals/unimplemented/PROPOSAL.md

<!-- Parts of proposals -->

[gt-3]: ./proposals/generic-types/PROPOSAL.md#part-3--generic-type-parameters
[gt-3.6]: ./proposals/generic-types/PROPOSAL.md#36-a-single-substitution-helper-used-everywhere
[PR #169]: https://github.com/kirbylang/kirbylang/pull/169
[PR #170]: https://github.com/kirbylang/kirbylang/pull/170
[PR #173]: https://github.com/kirbylang/kirbylang/pull/173
[PR #176]: https://github.com/kirbylang/kirbylang/pull/176
[PR #178]: https://github.com/kirbylang/kirbylang/pull/178
[PR #192]: https://github.com/kirbylang/kirbylang/pull/192
[PR #202]: https://github.com/kirbylang/kirbylang/pull/202
[PR #205]: https://github.com/kirbylang/kirbylang/pull/205
[PR #218]: https://github.com/kirbylang/kirbylang/pull/218
[PR #219]: https://github.com/kirbylang/kirbylang/pull/219
[PR #220]: https://github.com/kirbylang/kirbylang/pull/220
[PR #222]: https://github.com/kirbylang/kirbylang/pull/222
[PR #251]: https://github.com/kirbylang/kirbylang/pull/251
[PR #253]: https://github.com/kirbylang/kirbylang/pull/253
[PR #254]: https://github.com/kirbylang/kirbylang/pull/254
[PR #322]: https://github.com/kirbylang/kirbylang/pull/322
[PR #323]: https://github.com/kirbylang/kirbylang/pull/323
[PR #324]: https://github.com/kirbylang/kirbylang/pull/324
[PR #325]: https://github.com/kirbylang/kirbylang/pull/325
[PR #326]: https://github.com/kirbylang/kirbylang/pull/326
[PR #335]: https://github.com/kirbylang/kirbylang/pull/335
[PR #336]: https://github.com/kirbylang/kirbylang/pull/336
[PR #337]: https://github.com/kirbylang/kirbylang/pull/337
[PR #338]: https://github.com/kirbylang/kirbylang/pull/338
[PR #340]: https://github.com/kirbylang/kirbylang/pull/340
[PR #341]: https://github.com/kirbylang/kirbylang/pull/341
[PR #342]: https://github.com/kirbylang/kirbylang/pull/342
[PR #343]: https://github.com/kirbylang/kirbylang/pull/343
[PR #344]: https://github.com/kirbylang/kirbylang/pull/344
[PR #345]: https://github.com/kirbylang/kirbylang/pull/345
[PR #346]: https://github.com/kirbylang/kirbylang/pull/346
[PR #348]: https://github.com/kirbylang/kirbylang/pull/348
[PR #349]: https://github.com/kirbylang/kirbylang/pull/349
[PR #350]: https://github.com/kirbylang/kirbylang/pull/350
[PR #367]: https://github.com/kirbylang/kirbylang/pull/367
[PR #319]: https://github.com/kirbylang/kirbylang/pull/319
[PR #245]: https://github.com/kirbylang/kirbylang/pull/245
[PR #261]: https://github.com/kirbylang/kirbylang/pull/261
[PR #262]: https://github.com/kirbylang/kirbylang/pull/262
[PR #265]: https://github.com/kirbylang/kirbylang/pull/265
[PR #266]: https://github.com/kirbylang/kirbylang/pull/266
[PR #268]: https://github.com/kirbylang/kirbylang/pull/268
[PR #270]: https://github.com/kirbylang/kirbylang/pull/270
[PR #271]: https://github.com/kirbylang/kirbylang/pull/271
[PR #272]: https://github.com/kirbylang/kirbylang/pull/272
[PR #275]: https://github.com/kirbylang/kirbylang/pull/275
[PR #276]: https://github.com/kirbylang/kirbylang/pull/276
[PR #277]: https://github.com/kirbylang/kirbylang/pull/277
[PR #279]: https://github.com/kirbylang/kirbylang/pull/279
[PR #280]: https://github.com/kirbylang/kirbylang/pull/280
[PR #281]: https://github.com/kirbylang/kirbylang/pull/281
[PR #282]: https://github.com/kirbylang/kirbylang/pull/282
[PR #284]: https://github.com/kirbylang/kirbylang/pull/284
[PR #291]: https://github.com/kirbylang/kirbylang/pull/291
[PR #292]: https://github.com/kirbylang/kirbylang/pull/292
[PR #293]: https://github.com/kirbylang/kirbylang/pull/293
[PR #294]: https://github.com/kirbylang/kirbylang/pull/294
[PR #295]: https://github.com/kirbylang/kirbylang/pull/295
[PR #296]: https://github.com/kirbylang/kirbylang/pull/296
[PR #297]: https://github.com/kirbylang/kirbylang/pull/297
[PR #298]: https://github.com/kirbylang/kirbylang/pull/298
[PR #305]: https://github.com/kirbylang/kirbylang/pull/305
[PR #307]: https://github.com/kirbylang/kirbylang/pull/307
[PR #308]: https://github.com/kirbylang/kirbylang/pull/308
[PR #309]: https://github.com/kirbylang/kirbylang/pull/309
[PR #310]: https://github.com/kirbylang/kirbylang/pull/310
[PR #312]: https://github.com/kirbylang/kirbylang/pull/312
[PR #314]: https://github.com/kirbylang/kirbylang/pull/314
[gt-4]: ./proposals/generic-types/PROPOSAL.md#part-4--trait-bounds
[gt-4.7]: ./proposals/generic-types/PROPOSAL.md#47-a-primitive-fills-a-bound
[gt-5]: ./proposals/generic-types/PROPOSAL.md#part-5--monomorphization
[td-1]: ./proposals/tooling-support-data/PROPOSAL.md#part-1--the-span
[td-2]: ./proposals/tooling-support-data/PROPOSAL.md#part-2--a-span-on-every-ast-node
[td-4]: ./proposals/tooling-support-data/PROPOSAL.md#part-4--where-an-instruction-came-from
[td-7]: ./proposals/tooling-support-data/PROPOSAL.md#part-7--what-reaches-the-running-vm
[mc-8]: ./proposals/macros/PROPOSAL.md#part-8--spans-that-survive-generation
[en-a]: ./proposals/enums/PROPOSAL.md#part-a-enums-with-plain-variants
[en-b]: ./proposals/enums/PROPOSAL.md#part-b-variants-that-carry-values
[en-c]: ./proposals/enums/PROPOSAL.md#part-c-enums-with-type-parameters
[fi-1]: ./proposals/from-into/PROPOSAL.md#part-1-several-impls-with-a-static-method
[fi-3]: ./proposals/from-into/PROPOSAL.md#part-3-an-impl-for-a-bare-type-parameter
[fe-a]: ./proposals/for-each/PROPOSAL.md#part-a-arrays
[fe-c]: ./proposals/for-each/PROPOSAL.md#part-c-one-rule-for-everything-else
[de-struct]: ./proposals/destructuring/PROPOSAL.md#2-struct-patterns
[de-array]: ./proposals/destructuring/PROPOSAL.md#4-list-and-array-patterns
[de-tuple]: ./proposals/destructuring/PROPOSAL.md#3-tuple-patterns
[el-1]: ./proposals/embedded-library/PROPOSAL.md#part-1-the-runtime-links-without-the-compiler
[el-8]: ./proposals/embedded-library/PROPOSAL.md#part-8-a-public-header-and-a-library-that-is-easy-to-link
[el-9]: ./proposals/embedded-library/PROPOSAL.md#part-9-compiled-scripts-and-a-runtime-only-build
[sg-1]: ./proposals/style-guide/PROPOSAL.md#part-1-the-baseline-rename
[sg-3]: ./proposals/style-guide/PROPOSAL.md#part-3-checking-names
[el-4]: ./proposals/embedded-library/PROPOSAL.md#part-4-everything-kirby-says-goes-through-a-hook
[ls-1]: ./proposals/language-server/PROPOSAL.md#part-1-messages-in-and-out
[ls-3]: ./proposals/language-server/PROPOSAL.md#part-3-diagnostics
[ls-4]: ./proposals/language-server/PROPOSAL.md#part-4-hover-and-go-to-definition
[ls-5]: ./proposals/language-server/PROPOSAL.md#part-5-the-vs-code-extension
[fm-1]: ./proposals/formatter/PROPOSAL.md#part-1-the-scanner-can-keep-comments
[fm-3]: ./proposals/formatter/PROPOSAL.md#part-3-the-style
[fm-5]: ./proposals/formatter/PROPOSAL.md#part-5-the-check

<!-- Questions in proposals -->

[Q-iter-type]: ./proposals/iterator-trait/PROPOSAL.md#q-what-does-iter-return
[Q-generics-order]: ./proposals/collection-methods/PROPOSAL.md#q-does-this-wait-on-generics-or-ship-an-untyped-version-first
[Q-tuple-traits]: ./proposals/collection-methods/PROPOSAL.md#q-should-a-tuple-implement-eq-ord-and-display
[Q-set-order]: ./proposals/set/PROPOSAL.md#q-is-set-built-on-map-or-is-it-its-own-type
[Q-set-literal]: ./proposals/set/PROPOSAL.md#q-is-there-a-literal-and-what-does-it-look-like
[Q-scope-order]: ./proposals/collection-methods/PROPOSAL.md#q-should-this-start-from-arrays-alone-or-wait-until-tuplessetmap-are-at-least-sketched
[Q-category]: ./proposals/collection-methods/PROPOSAL.md#q-is-collection-type-one-category-or-two
[Q-builtin-names]: ./proposals/modules/PROPOSAL.md#q-can-a-declaration-take-a-built-in-types-name
[Q-static-syntax]: ./proposals/static-trait-calls/PROPOSAL.md#q-how-is-it-written
[Q-variant-patterns]: ./proposals/use-enum-variants/PROPOSAL.md#q-can-the-short-name-be-used-in-a-pattern
[Q-bodyform]: ./proposals/compiled-modules/PROPOSAL.md#q-in-what-form-does-a-module-ship-its-generic-bodies
[Q-naming]: ./proposals/modules/PROPOSAL.md#q-is-a-module-named-by-its-file-path-or-by-a-namespace
[Q-comptime]: ./proposals/top-level-declarations/PROPOSAL.md#q-how-much-is-a-comptime-value
