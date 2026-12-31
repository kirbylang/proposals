---
status: Draft
category: epic
created: 2026-09-18
from_commit: 0db4d9c4
---

# Proposal: Modules

A module is one `.krb` file, or a `module` block inside one, with its own names. Other
modules reach those names
with a `use` line, and only the ones marked `pub`. A module's name comes from its
project's name and the file's place in the project, such as `shop::cart`.

The work is in two stages:

1. **Source modules** ([Part 1] to [Part 7]). Every module is compiled from its
   source each time. This needs nothing that is not built.
2. **Compiled modules** ([Part 8]). A module is shipped without its source. This
   waits for monomorphization.

The first stage is built. [What is built](#what-is-built) says where it differs from
the plan.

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

- When the proposal text says Kirby "does" or "has" something, that is true for
  the current implementation.
- When the proposal text says Kirby "should" or "will" do something, that is
  after changes presented in this proposal.

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code
  blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

Checked at `0db4d9c4`.

A project shares code between files with `libs` in `kirby.project.toml`:

```toml
libs = [
  "src/money.krb",
  ["logger", "src/logger.krb"],
]
```

This was a stopgap. Its limits:

- Every file has to be listed, and each file sees only the ones listed before it.
  Two files that use each other are an error: `'report::title' is declared by a
  later file. List that file first.`
- Nothing can be hidden. `pub fun` is an error at the top level, and every
  top-level name is visible to every later file.
- A file doesn't say what it uses. That is only in the project file.
- Names without a prefix share one set of names, also with the standard library.
  A program that declares `struct Date` gets `Already declared in this scope.`
- Private fields can be read from another file, by adding an `impl`:

  ```kirby
  // src/shapes.krb, with the prefix "shapes"
  struct Vault { code: i64; }

  // bin/main.krb
  impl shapes::Vault { pub fun peek(self): i64 = self.code; }
  ```

  This prints the private `code`. A trait impl can do the same.

### Why source modules do not wait for monomorphization

Generic code is compiled once today, and works for every type. A generic struct
and a function with a bound, declared in one library file and used with a struct
from another file, run and build today. Monomorphization changes how the
compiler produces that code, not how files find each other's names.

Only [Part 8] waits. To copy a generic function for a new type, the compiler needs
the function's body. A module compiled from source always has it. A module shipped
without its source has to carry it ([Q-bodyform]).

## What is built

[Part 1] to [Part 7]: source modules, `pub`, `krb check`, the `std` modules, modules in
the language server, and the end of `libs` ([PR #348], [PR #349], [PR #350]). The
problem statement above describes Kirby before them.

Where it differs from the plan, or settles what the plan left open:

- **The standard library is one file.** `stdlib/stdlib.krb` holds a `pub module` block
  for each module of [Part 6]. The names are the same as with one file each, and
  `krb` still carries one source.
- **A private method belongs to the module of the `impl` that has it,** and a private
  field to the module of its type. So an `impl` in another file can call a private
  helper that it declares itself. Rust does the same.
- **A private field with the name of a method** can be used in its module, but
  `value.name` means the method there, except in an `impl` of the type. So a getter
  can have the name of its field. In Rust `value.name()` is always the method and
  `value.name` is always the field.
- **A program's own `Option`, `Eq` or other [Q-prelude] name** is shown as
  `self::Option` in errors and by a running program, to tell it from the standard one.
- **`pub` on a variable** is checked against the type that is written. A type that is
  worked out from the value is not checked yet.
- **[Part 5] has no exception for a type in the trait's arguments.** The standard
  library has no trait with arguments, so nothing can reach that rule. It is needed by
  the [From and Into Proposal].
- **Renaming a file does not change `use` lines.** That is Part 2 of the [Rename Files
  and Prefixes Proposal].

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Naming modules, using one from another, and hiding names.
- Which files may write an `impl`.
- Splitting the standard library into modules.
- Removing `libs`.
- Later, modules shipped without their source.

The following is intentionally left out of scope for this proposal:

- **Using another project.** That is the [Dependencies Proposal]. The names here
  leave room for it.
- **Several files in one module.**

### What a program looks like

```toml
# kirby.project.toml
name = "shop"
```

```kirby
// src/money.krb, the module shop::money
pub struct Money { cents: i64; }

impl Money {
    pub fun new(cents: i64): Self = Money { cents: cents };
    pub fun get_cents(self): i64 = self.cents;
}

pub fun format(money: Money): string = $"{symbol()}{money.get_cents()}";

// Only this file can use it
fun symbol(): string = "$";
```

```kirby
// bin/main.krb
use shop::money;
use shop::money::{Money, format};

fun main(): unit {
    @println(format(Money.new(250)));
    @println(money::format(Money.new(100)));
}
```

### How others build it

Read in the compilers' own source: Go `7e6bb52` (`types2`), Gleam `b4591ec`
(`compiler-core`) and Rust `b0e6c14` (`rustc_resolve`).

| | Go | Gleam | Rust | Here |
| --- | --- | --- | --- | --- |
| What is checked as one group | a package, all its files | one module | a crate, all its modules | a project, every file in its `src` |
| A module in memory | `Package` with a `Scope` | `ModuleInterface`, with tables of types and values | `ModuleData`, with a table of names | `Module`, with a table of names |
| What a name refers to | an `Object`, which holds its `Package` | the pair of module and name | a `Decl`, which holds its `parent_module` | a `Decl`, which holds its `Module` |
| An imported name | an entry in the file's scope | an entry in the module's own tables | an entry in the module's own table, marked as an import | as in Rust |
| Where names are looked up | while checking types | while checking types | in a pass before types | in a pass before types |
| Visibility | a capital letter | `Publicity`: `Public`, `Private`, `Internal` | `Visibility`: `Public`, `Restricted(module)` | `Visibility`: public, private |
| Names that need no import | `Universe`, the outermost scope | the module `gleam` | a prelude module, looked up after the file's own names | as in Rust |
| Two modules that use each other | error, with the chain of imports | error, with the chain | allowed inside a crate | as in Rust |
| A public function with a private type | not looked into | error (`PrivateTypeLeak`) | warning | error |
| An import that is not used | error | warning | warning | [Q-unused-use] |

What this proposal takes from them:

- **A name is never rewritten.** All three keep the name as it was written, and
  record what it refers to. Kirby's prefixes do the opposite: `renameTo`
  (`src/namespaces.c`) replaces the text `Logger` with `logger::Logger`, and
  `Token.addedLength` then has to undo that for error positions. [Part 1] replaces
  it.
- **Names in a separate pass,** as in Rust. Kirby has that pass already
  (`namespacesApply`).
- **Declarations first, bodies last.** Go collects the declarations of every file
  of a package, then types, then function bodies. `typchkCheckUnit` has the same
  order for one file.
- **One pass over the `use` lines is enough.** Rust repeats its pass until nothing
  changes. Without `*`, macros that make declarations, and `pub use`, one pass finds
  everything. `pub use` would need a second look here.

### Rules monomorphization needs

These hold from the first stage, so that nothing has to be redone:

- **A name is resolved in the file that wrote it,** to its declaration, before any
  copy of the code is made. A copy keeps the same declarations.
- **`pub` is checked in the file that wrote the code.** A copy of a generic
  function made for another file can still call its own file's private helpers.
- **A type implements a trait at most once in a program** ([Q-coherence]), so
  every copy picks the same impl.
- **The syntax trees of all files stay in memory until the program is compiled.**
  Today `compileSourceWithInfo` frees each file's tree before it reads the next
  one. [Part 3] changes that for its own reasons.

### Implementation Plan

#### Part 1: Module names

<!-- [Part 1]: #part-1-module-names -->

In the compiler, a module and a declaration are two records:

```c
typedef enum { VISIBILITY_PRIVATE, VISIBILITY_PUBLIC } Visibility;

// A top-level declaration
typedef struct {
  struct Module *module; // the module that declares it
  Token name;            // as it is written
  Visibility visibility;
  Span span;
} Decl;

// A name in a module: its own declaration, or one from a `use` line
typedef struct {
  Decl *decl;
  UseNode *use; // NULL for the module's own
  bool used;
} ModuleName;

typedef struct Module {
  struct Module *parent; // the module a `module` block is in, or NULL
  const char *path;      // "shop::money"
  int fileId;
  ModuleName *names; // looked up by name
  int nameCount;
} Module;
```

The pass over names sets the `Decl` on each place that uses a top-level name. A name
is looked up among the locals, then the module's names, then the prelude. The type
checker and the compiler read the `Decl` and not the text. The full name,
`shop::money::format`, is only put together for the program that runs, which finds
globals by name, and for error messages.

Two structs or enums are the same type when they have the same `Decl`, and the same
goes for traits. Today `typesEqual` (`src/types.c`) compares names, which works only
because prefixes are part of the name. Gleam compares the module and the name.

`kirby.project.toml` gets a `name`. It is the first part of every module's name in
the project. The folder with this file is what Gleam and Rust call a package, and Go
a module.

| File                      | Module                      |
| ------------------------- | --------------------------- |
| `src/cart.krb`            | `shop::cart`                |
| `src/cart/discount.krb`   | `shop::cart::discount`      |
| `src/lib.krb`             | `shop` ([Q-root-file])      |
| `bin/main.krb`            | none. Nothing can use it    |
| `examples/checkout.krb`   | none. Nothing can use it    |
| `tests/cart.krb`          | none. Nothing can use it    |

- The folder `src` is not part of the name.
- `src/cart.krb` and `src/cart/discount.krb` can both exist. The folder needs no
  file of its own.
- There is no `mod` line, as Rust has. A file is a module because of where it is,
  as in Gleam.
- Each folder and file name under `src` has to match `[a-z][a-z0-9_]*`, as in Gleam,
  and can't be a reserved word. Any other name is an error.
- `std` can't be a project's name.
- A project with a `src` folder and no `name` is an error when something in it is
  used. `krb init` writes the name of the folder.

A file belongs to the nearest project at or above its folder, whichever folder
`krb` runs in. When there is none, it belongs to the project of the current folder,
as `krb` finds projects today ([Projects: Q-root][Q-root]). With no project there
either, the file still runs, and can use only `std`.

#### Modules inside a file

<!-- [Modules inside a file]: #modules-inside-a-file -->

A `module` block is a module of its own, inside the one it is written in:

```kirby
// src/cart.krb, the module shop::cart
pub module discount {
    pub struct Coupon { pub percent: i64; }

    pub fun apply(total: i64, coupon: Coupon): i64 = total - total * coupon.percent / 100;
}

pub fun half_price(total: i64): i64 = discount::apply(total, discount::Coupon { percent: 50 });
```

```kirby
// bin/main.krb
use shop::cart::discount::{Coupon, apply};
```

- Its name is the outer module's name and its own: `shop::cart::discount`.
- It holds what a file can hold: `use` lines first, then declarations, and other
  `module` blocks. It can only be at the top level of a file or of another block. Rust
  also allows one inside a function.
- It is private unless marked `pub`, like any declaration. To use a name in it from
  another file, every `module` on the way has to be `pub`. A module that is a file is
  always visible.
- The outer module reaches it by its name, with no `use` line. It sees only what is
  `pub` in it.
- The block can use the private names and private fields of the modules around it,
  as in Rust. It writes those names with `super` ([Q-outer-names]):

  ```kirby
  fun round(cents: i64): i64 = cents;

  module discount {
      pub fun half(cents: i64): i64 = super::round(cents / 2);
  }
  ```

- `super` is the module around the block, and `self` is the module the code is in. Both
  can start a path in code or in a `use` line, such as `use super::{Money, round};` and
  `use self::discount::apply;`. `super` can be repeated: `super::super::round` goes up two
  blocks ([Q-super-twice]). Going up past the top of the file is an error.
- `super` works only inside a `module` block, so it never leaves the file. Rust also
  allows it at the top of a file, where it is the file above.
- A `module` block in `bin`, `examples`, `tests` or a file with no project works too.
  Only the same file can reach it, since the file has no module name.
- A `main` in it is an ordinary function.
- Two modules with one name are an error, also a block `discount` in `src/cart.krb`
  beside a file `src/cart/discount.krb`. Rust never looks at that file. Here all of
  `src` is loaded ([Q-loaded]), so both would exist.
- A type and a module can't share a name. In Rust that is error E0428.

`module`, `super` and `use` become reserved words. No Kirby file in the repo uses
`module` or `super` as a name. Rust's shorter `mod` would not work here: `Mod` is the
trait behind `%`, and its method is `mod`, as in `a.mod(b)`. Rust reserves `mod` and
calls that method `rem`.

#### Part 2: `pub` on a top-level declaration

<!-- [Part 2]: #part-2-pub-on-a-top-level-declaration -->

`pub` can be written in front of `fun`, `struct`, `enum`, `trait`, `type`, `let`,
`var` and `module`. Without it, the name is private to its module and the `module` blocks
inside that ([Q-public]).

- The variants of a `pub` enum, and the methods of a `pub` trait, are public.
- Fields and methods keep their own `pub`, as today.
- A `pub` declaration can't mention a private type of its file in its signature,
  since no other file could write that type:

  ```kirby
  struct Receipt { pub total: i64; }

  // Error: 'Receipt' is private, but 'print_receipt' is 'pub'.
  pub fun print_receipt(receipt: Receipt): unit { @println(receipt.total); }
  ```

#### Part 3: `use`

<!-- [Part 3]: #part-3-use -->

```kirby
use shop::cart;                      // cart::Cart, cart::total
use shop::money::Money;              // Money
use shop::money::{Money, format};    // Money, format
use shop::cart as basket;            // basket::Cart
use shop::money::{format as show};   // show
```

- `use` becomes a reserved word. The lines go at the top of the file, before any
  declaration.
- The path is the full name, starting at a project's name or `std`, or starts with
  `self` or `super` ([Modules inside a file]). Nothing means "the folder above", so
  moving a file never changes the `use` lines inside it.
- A path in code starts with a name from a `use` line, a module the file declares,
  `self` or `super`. `shop::cart::total()` with
  no `use shop::cart;` is an error that says which line to add. All the files a
  file needs are then listed at its top.
- A `use` of a name the file also declares, or of one name twice, is an error.
- A trait's methods can be called without a `use` of the trait, as today.

When a `use` line of the file `krb` is given names the project, `krb` loads every
`.krb` file under the project's `src`, sorted by path so that errors come in the same
order everywhere ([Q-loaded]). A mistake in any of them is an error, also in a file
that nothing uses. A file that names only `std`, or has no `use` line, loads nothing
from `src`.

| Command                                           | Reads                                    |
| ------------------------------------------------- | ---------------------------------------- |
| `run`, `example`, `compile`, `build`, `types`     | the file, and all of `src` if it uses the project |
| the language server                               | the same, for each open file             |
| `check`                                           | every file in `src`, `bin`, `examples` and `tests` |
| `exec`, `repl`                                    | `std` only                               |
| `lex`, `parse`                                    | the one file. No names are looked up     |

`krb check` is new. It reports every mistake in `src`, `bin` and `examples` and runs
nothing. The files in `bin` and `examples` are programs, so each is checked on its own,
with `src`. It leaves out `tests`, as a test can have a mistake on purpose. Cargo's
`check` leaves out tests too, unless it gets `--tests`. Programs are not modules, and
two of them can each have a `main`. Gleam and Cargo have a command of that name.

All loaded files of a project are parsed first, then their declarations are
registered, then their bodies are checked. The order files are found in does not
matter, and two modules of a project can use each other ([Q-cycles]).

#### Part 4: Visibility and private fields

<!-- [Part 4]: #part-4-visibility-and-private-fields -->

- Using a private name from another module is an error that names the module it is
  private to.
- A private field or method can be used by any code in the module that declares it, and
  in the `module` blocks inside it: functions, other types' methods and top-level
  values too. Code in another module can't use it, also not in an `impl` of the type
  ([Q-private-fields]):

  ```kirby
  // src/report.krb
  use shop::money::Money;

  impl Money {
      // Error: 'cents' is private to src/money.krb.
      pub fun double(self): i64 = self.cents * 2;
  }
  ```

#### Part 5: Who may write an `impl`

<!-- [Part 5]: #part-5-who-may-write-an-impl -->

[Q-coherence]. The checks are:

- `impl Trait for Type`: the project declares the trait, the type, or a type in
  the trait's arguments.
- `impl Type`: the project declares the type.

With no dependencies there are two projects, the program's and `std`, so this
mostly restates what is an error today.

#### Part 6: The standard library as modules

<!-- [Part 6]: #part-6-the-standard-library-as-modules -->

`stdlib/stdlib.krb` is split into modules under `std`. The split below is a
starting point:

| Module         | Holds                                                     |
| -------------- | --------------------------------------------------------- |
| `std::option`  | `Option`                                                  |
| `std::result`  | `Result`                                                  |
| `std::ops`     | `Add`, `Sub`, `Mul`, `Div`, `Mod`, `Neg`                  |
| `std::cmp`     | `Eq`, `Ord`                                               |
| `std::display` | `Display`                                                 |
| `std::default` | `Default`                                                 |
| `std::date`    | `Date`                                                    |
| `std::list`    | methods and impls of lists and arrays, `ReducerFn`        |

`Option`, `Result` and every trait above need no `use` line ([Q-prelude]). The rest
do, such as `use std::date::Date;`. A program may declare any of those
names itself, and its own then wins in that file. The other files still see the
standard one. As in Rust, they are the names of one module, `std::prelude`, that is
looked in last.

Native functions stay global and keep their `@` ([Prefixed Native Functions
Proposal]).

The impls of `std` are always loaded, whether or not a file uses the module they
are in, so `1.add(2)` and `[1, 2].join(", ")` need no `use`.

#### Part 7: Remove `libs`

<!-- [Part 7]: #part-7-remove-libs -->

`libs` in the project file is an error that says to move the files under `src` and
add `use` lines. The `-p` option goes too, since a file's `use` lines say what to
load. `src/project_libs.c` and most of `src/namespaces.c` are deleted.

This is the last part of the first stage, so `libs` works until modules replace
all of it. Rules that exist only for `libs` can go earlier when they are in the way,
such as the one that a file can't use a file listed after it. The tests of `libs` that
cover names, generics and traits across files become tests of modules.

The language server moves in the same step: it checks an open file with the
modules it uses. Renaming a file or folder should also change `use` lines, which is
not built ([Rename Files and Prefixes Proposal]).

#### Part 8: Compiled modules

<!-- [Part 8]: #part-8-compiled-modules -->

**Waits for monomorphization** (Part 5 of the [Generic Types Proposal]).

Kirby can write a compiled program to a file, but it holds no types
(`src/compiled_unit.h`). To use a module without its source, two things are
missing:

- **Its interface:** the public names, their types, and which types implement
  which traits. The type checker needs this ([Q-interface]).
- **The bodies of its generic code,** so that the compiler can make a copy for a
  new type ([Q-bodyform]).

The rules of the first stage do not change. What a project ships is its `pub`
names, and [Q-coherence] is checked with only the project's own source and the
interfaces of what it uses.

## Impacts

### Existing Syntax Or Behavior

- **Breaking:** `use`, `module` and `super` are reserved words.
- **Breaking:** `libs` and `-p` are removed. Files move under `src`, get `use`
  lines, and mark shared names `pub`.
- **Breaking:** `Date` and `ReducerFn` need a `use` line.
- **Breaking:** an `impl` in another file can no longer read private fields.
- Code outside the `impl` blocks of a type can use its private fields and methods, when
  it is in the same module. That was an error.
- A program in one file that uses only [Q-prelude] names keeps working.

### Related Proposals

- [Dependencies Proposal]: using another project. Depends on this.
- [Projects Proposal]: the project file and the root folder. This adds `name`.
- [Generic Types Proposal]: [Part 8] needs its Part 5. Its Part 6 describes
  compiled modules and the orphan rule, and is updated to match.
- [Tooling Data Proposal]: closed. Each file has one id for a whole session, so a
  module needs nothing new. A path relative to the project root ([Q-paths]) also
  gives a module's name. What debug information a compiled module carries is
  [Q-strip] there.
- [Type Info Proposal]: closed. For go to definition to reach into a compiled
  module, its interface has to hold the place of each public declaration.
- [Top-Level Declarations Proposal]: closed. A file holds only declarations, so
  loading one runs nothing, and only the entry file's `main` runs.
- [Rename Files and Prefixes Proposal]: renaming a prefix goes away with prefixes.
  Renaming a file also changes `use` lines.
- [Completion Extras Proposal]: a suggestion from a file that is not loaded can
  add the `use` line.
- [Linter Proposal]: reports a `use` that is not used.
- [Formatter Proposal]: removes it.
- [Scripts Proposal]: a script can't be a module.
- [Embedded Library Proposal]: whether a host function can belong to a module is
  [Q-host-names]. Its file format is the start of [Q-interface].
- [Macros Proposal]: shares [Q-reflect-shared].
- [From and Into Proposal]: `impl From[Meters] for f64` is allowed by
  [Q-coherence].

### Testing Plan

#### E2E Tests

Each runs in its own project under `tests/fixtures/modules/`.

##### NEW: use_a_module

The `shop` program above.

###### Expected Outcome

Prints `$250` and `$100`.

##### NEW: other tests

| Test                                           | Expected outcome                                        |
| ---------------------------------------------- | ------------------------------------------------------- |
| `use_a_module_in_a_folder`                     | `shop::cart::discount` is `src/cart/discount.krb`       |
| `folder_and_file_with_the_same_name`           | `shop::cart` and `shop::cart::discount` both load       |
| `use_a_missing_module_error`                   | Names the path it looked for                            |
| `use_a_private_function_error`                 | Says which file it is private to                        |
| `private_type_in_a_public_signature_error`     | Error at the type                                       |
| `path_without_use_error`                       | Says which `use` line to add                            |
| `use_a_name_twice_error`                       | Error at the second line                                |
| `use_after_a_declaration_error`                | Error at `use`                                          |
| `used_name_is_also_declared_error`             | Error at the declaration                                |
| `generic_function_calls_a_private_helper`      | Runs. The caller can't call the helper itself           |
| `generic_struct_with_a_type_of_the_program`    | Runs                                                    |
| `same_name_in_two_modules`                     | Runs, with both used as `cart::total` and `tax::total`  |
| `private_field_read_by_an_impl_in_another_file_error` | Error at the field                                |
| `struct_private_members_in_the_same_module`    | Runs, for a function and for the `impl` of another type |
| `private_method_of_a_block_called_by_the_outer_module_error` | Error at the method                       |
| `trait_impl_in_a_third_file`                   | Runs                                                    |
| `impl_of_a_standard_trait_for_a_standard_type_error` | Error at the trait                                |
| `program_declares_its_own_date`                | Runs                                                    |
| `modules_that_use_each_other`                  | Runs, for functions and for types that hold each other  |
| `use_with_as`                                  | Two modules that both end in `cart` are used in one file |
| `file_outside_a_project_uses_std`              | Runs                                                    |
| `file_outside_a_project_uses_a_module_error`   | Says that no project was found                          |
| `file_with_no_project_above_uses_the_current_one` | Runs                                                 |
| `project_of_the_file_wins_over_the_current_one` | The file's own project is used                         |
| `project_without_a_name_error`                 | Says to add `name`                                      |
| `libs_is_removed_error`                        | Says what to do instead                                 |
| `mistake_in_a_file_nothing_uses_error`         | `krb run` reports it                                    |
| `impl_in_a_file_nothing_uses`                  | Runs, and the `impl` is found                           |
| `program_without_use_ignores_src`              | Runs, with a mistake in `src`                           |
| `invalid_file_name_in_src_error`               | Names the file                                          |
| `check_reads_bin_and_examples`                 | `krb check` reports a mistake in each, none in `tests`  |
| `module_block_used_from_its_own_file`             | Runs, with no `use` line                                |
| `module_block_used_from_another_file`             | Runs                                                    |
| `private_module_block_used_from_another_file_error` | Error at the module's name                            |
| `private_name_in_a_module_block_error`            | The outer module can't use it                           |
| `module_block_uses_a_private_name_around_it`      | Runs, written as [Q-outer-names] is answered            |
| `module_block_reads_a_private_field_of_the_outer_module` | Runs                                             |
| `module_block_in_a_module_block`                     | Runs                                                    |
| `module_block_in_a_program`                       | Runs in a file with no project                          |
| `module_block_in_a_function_error`                | Error at `module`                                          |
| `module_block_and_file_with_one_name_error`       | Names both places                                       |
| `super_names_the_module_around_the_block`      | Runs, for a function, a type and a private name         |
| `super_twice_reaches_two_blocks_up`            | Runs                                                    |
| `super_past_the_top_of_the_file_error`         | Error at the `super` that is one too many               |
| `use_super_with_braces`                        | Runs                                                    |
| `super_in_a_file_outside_any_block_error`      | Says that `super` needs a `module` block                |
| `use_self_brings_in_a_name_of_a_block`         | Runs in a file with no project                          |
| `self_path_in_a_method`                        | `self::name` and `self.name` both work                  |
| `outer_name_without_super_error`               | Says to write `super::`                                 |
| `build_a_program_with_modules`                 | The built program runs without the sources              |

## Questions

### **Q:** Is a module named by its file path or by a namespace?

<!-- [Q-naming]: #q-is-a-module-named-by-its-file-path-or-by-a-namespace -->

**Status:** Answered

- **(a) By file path.** A module is a file, named by where it is.
- **(b) By namespace.** A module has a name of its own, and could be several
  files.

#### Answer

2026-12-30: (a), written with `::`, as Rust does. The project's name comes first,
so a module called `logger` at the front of a path is the project `logger`. Paths
that go up from the current file, such as JavaScript's `../..`, are not wanted.

Several files sharing a prefix was a way to imitate modules, and is dropped.

### **Q:** How does a `module` block use the names around it?

<!-- [Q-outer-names]: #q-how-does-a-module-block-use-the-names-around-it -->

**Status:** Answered

- **(a) Directly.** A name is looked up in the block, then in each module around it. C#
  does this for a namespace inside a namespace ([C# names]).
- **(b) Only through a `use` line with the full name.** A file in `bin` has no name to
  write, so a block there could not use anything around it.
- **(c) `super::round`,** as in Rust, where using `round` alone is error E0425 (run).

#### Answer

2026-12-30: (c), with `super` and `self`. What [Q-naming] rules out is a file path that
goes up, such as `../..`.

### **Q:** Can `super` be repeated?

<!-- [Q-super-twice]: #q-can-super-be-repeated -->

**Status:** Answered

It matters only for a block inside a block. Rust allows `super::super::round` (run).

- **(a) Yes.** In a file of `bin`, the inner block has no other way to name what is at
  the top of the file.
- **(b) No, one level only.** Paths stay short, and the outer block has to pass the
  name on.

#### Answer

2026-12-30: (a). How deep to go is left to the developer.

### **Q:** Do source modules wait for compiled modules?

<!-- [Q-stages]: #q-do-source-modules-wait-for-compiled-modules -->

**Status:** Answered

#### Answer

2026-12-30: no. Source modules come first. Compiled modules wait for
monomorphization.

### **Q:** How are modules named, resolved, and assembled?

<!-- [Q-assembly]: #q-how-are-modules-named-resolved-and-assembled -->

**Status:** Partly answered

#### Answer

2026-12-30:

- A file names what it uses with a `use` line ([Part 3]).
- `libs` is removed.
- Finding other projects, and their versions, is in the [Dependencies Proposal].

Still open, for [Part 8]: how a compiled module and its interface are found.

### **Q:** Which declarations carry `pub`, and what are the defaults?

<!-- [Q-public]: #q-which-declarations-carry-pub-and-what-are-the-defaults -->

**Status:** Answered

#### Answer

2026-12-30: everything is private unless marked `pub`.

### **Q:** What is the coherence rule across modules?

<!-- [Q-coherence]: #q-what-is-the-coherence-rule-across-modules -->

**Status:** Answered

Two projects could implement the same trait for the same type. A program using both
would have no way to choose.

#### Answer

2026-12-30: Rust's orphan rule. An `impl Trait for Type` is allowed only in the
project that declares the trait, the type, or a type in the trait's arguments.

Rust checks this for each crate, not each module ([Rust implementations]). Checked
with rustc 1.100.1:

| Written in                                                       | Result          |
| ---------------------------------------------------------------- | --------------- |
| `impl Area for Tile` in a third file of the crate                | allowed         |
| `impl Tile` in another file of the crate                         | allowed         |
| `impl Display for Vec<i32>`, both from the standard library      | error E0117     |
| `impl Vec<i32>`                                                  | error E0116     |
| `impl From<Mine> for f64`                                        | allowed         |

A Kirby project is what a crate is in Rust, so the rule is per project. Inside a
project any file may write the impl, and writing it twice is an error, as today.

To implement someone else's trait for someone else's type, wrap the type in a
struct of your own.

### **Q:** May an `impl` in another file reach private fields?

<!-- [Q-private-fields]: #q-may-an-impl-in-another-file-reach-private-fields -->

**Status:** Answered

It can today. The orphan rule does not stop it inside a project. Rust has a second
rule for this: a private field can be read only in the module that declares the
type, or one nested in it. An `impl Tile` in another file is allowed, but
`self.side` inside it is error E0616 (checked with rustc 1.100.1).

- **(a) The field stays private**. An `impl` in another file is allowed,
  and can use only `pub` fields and methods. Kirby would still not let code
  outside an `impl` of the type read a private field, even in the same file.
  Swift's `private` is like this ([SE-0169]).
- **(d) Rust's rule.** Private means private to the module: any code in the module
  that declares the type can use the field, and no other code can. Go has the same
  rule for a package.
- **(b) `impl Type` only in the file that declares it.** Simple, but a trait impl
  in another file has the same problem and still needs (a).
- **(c) As today.** Private then means little inside a project.

#### Answer

2026-12-30: (d). `pub` then means one thing everywhere: a function, a type, a field and
a method without it are all private to their module. (a) was built first.

### **Q:** May two modules use each other?

<!-- [Q-cycles]: #q-may-two-modules-use-each-other -->

**Status:** Answered

What others do. Each result was run, unless it says otherwise:

| Language                | Inside one project                                            | Between projects            |
| ----------------------- | ------------------------------------------------------------- | --------------------------- |
| Rust 1.100.1            | Allowed, for functions and for types that hold each other     | Error: `cyclic package dependency` |
| JavaScript (Node 22)    | Allowed. Top-level values that need each other stop the program: `Cannot access 'A' before initialization` | not tested |
| TypeScript 7.1.2        | Allowed. Top-level values that need each other are not reported when they have a type annotation | not tested |
| Go                      | Not allowed between packages: `import cycle not allowed` ([Go import cycles]) | not tested |

The JavaScript problem can't happen in Kirby. A top-level `let` or `var` holds a
comptime value and can't read another file's, so there is no order to get wrong.

- **(a) Allowed inside a project, an error between projects**. It is
  Rust's rule. Files can be split by topic without moving code to break a cycle.
  Two functions in one file can call each other today, so splitting that file
  keeps working. The cost is that a project is checked as a whole.
- **(b) Never allowed.** Each file can be checked alone, in order. Two types that
  mention each other then have to be in one file.

#### Answer

2026-12-30: (a), Rust's rule: allowed inside a project, an error between projects.

### **Q:** Which file is the project's own module?

<!-- [Q-root-file]: #q-which-file-is-the-projects-own-module -->

**Status:** Answered

A project called `logger` wants `use logger::Logger;`, not
`use logger::logger::Logger;`.

- **(a) `src/lib.krb` is the module `logger`**. Kirby already gives that
  file a meaning, and so does Rust. `lib` can then not be a module name at the top
  of `src`.
- **(b) `src/logger.krb`,** the file named like the project. Nothing special about
  `lib`, but renaming the project renames a file.
- **(c) None.** Every name has at least two parts before it.

#### Answer

2026-12-30: (a), `src/lib.krb`.

### **Q:** Which names need no `use` line?

<!-- [Q-prelude]: #q-which-names-need-no-use-line -->

**Status:** Answered

- **(a) What the language itself uses**: `Option`, `Result`, and the
  traits behind operators, `==`, `<`, printing and default values. `Date` needs
  `use std::date::Date;`.
- **(b) Everything in `std`,** as today. Nothing breaks, and each new name in `std`
  is in every file.
- **(c) Nothing.** Almost every file then starts with `use std::option::Option;`.

#### Answer

2026-12-30: (a). `Date` moves to `std::date`. It was put in the standard library to
try structs out, and nothing in the language depends on it.

### **Q:** Which other forms does `use` have?

<!-- [Q-use-forms]: #q-which-other-forms-does-use-have -->

**Status:** Partly answered

- **`use shop::cart as basket;`** Two modules can end with the same name, and
  nothing else lets a file use both.
- **`use shop::cart::*;`** A name's origin is no longer in the file, and a new name
  in `cart` can break the file.
- **`pub use shop::cart::Cart;`** It lets a project offer `shop::Cart` and keep its
  files free to move.

#### Answer

2026-12-30: `as` is added, and `*` is left out.

Still open: `pub use`. It is proposed for later, with the [Dependencies Proposal].

### **Q:** What happens to a `use` that is not used?

<!-- [Q-unused-use]: #q-what-happens-to-a-use-that-is-not-used -->

**Status:** Answered

- **(a) A rule of the [Linter Proposal].** The compiler has no warnings, only errors.
- **(b) An error,** as in Go. Files stay tidy, but commenting out one line can stop
  a program.

#### Answer

2026-12-30: (a). The rule can be configured, and is a warning by default. The
[Formatter Proposal] removes the line. The compiler says nothing.

### **Q:** Are files that no `use` line leads to loaded?

<!-- [Q-loaded]: #q-are-files-that-no-use-line-leads-to-loaded -->

**Status:** Answered

Loading only what `use` lines lead to can lose an `impl`.
[Q-coherence] allows one in a third file, which declares neither the trait nor the
type:

```kirby
// src/report.krb
use shop::shapes::Area;
use shop::tile::Tile;

impl Area for Tile { fun area(self): f64 = self.side * self.side; }
```

A program that uses only `shapes` and `tile` never loads `report`, and
`tile.area()` is the error `Tile has no field or method 'area'`. Adding
`use shop::report;` fixes it, but nothing in the file names `report`, so the linter
would report the line and the formatter would remove it, which breaks the program.
Today's `libs` behave this way when the file with the `impl` is left out (run).

- **(a) Load all of a project's `src`,** once a `use` line names the
  project. Every `impl` is then always there, and removing an unused `use` can never
  change a program. Gleam compiles every file in `src`, Go every file of a package.
  In Rust the same program works, because the `impl` is part of the crate (run with
  rustc 1.100.1). The cost: a mistake in any file of `src` stops `krb run`.
- **(b) Load only what is used, and allow an `impl` only in the file of its trait or
  its type.** Whoever has both has the `impl` too. Stricter than the rule chosen in
  [Q-coherence].
- **(c) Load only what is used, and never call such a `use` unused.** The linter and
  the formatter then have to read the other file to know, and forgetting the line
  gives an error that does not name the cause.

#### Answer

2026-12-30: (a). `krb check` also reads `bin` and `examples`.

### **Q:** Can a name be shared inside a project but hidden from others?

<!-- [Q-pub-project]: #q-can-a-name-be-shared-inside-a-project-but-hidden-from-others -->

**Status:** Open. Can wait for the [Dependencies Proposal].

A helper used by two files of a project has to be `pub`, and is then visible to
every project that uses this one. Rust has `pub(crate)` for it. Until other
projects can be used, there is no difference.

### **Q:** What exactly does a module interface contain, and in what format?

<!-- [Q-interface]: #q-what-exactly-does-a-module-interface-contain-and-in-what-format -->

**Status:** Open

The interface must carry enough for both a consumer's checker (type shapes and
signatures) and a consumer's compiler (generic bodies).

Options and sub-questions: what serialization format (an extension of
`CompiledUnit`, a separate side-file, or both); how it is versioned so a
consumer can detect an incompatible producer; whether the interface is a
separate artifact from the bytecode or embedded alongside it. This is the
central open question of [Part 8]. The [Embedded Library Proposal] proposes the container for a bare
unit ([Embedded Lbrary Part 9]), and that container exists now: `src/unit_bytes.c`
(kirbylang #118) writes a `CompiledUnit` as the magic `KRBC`, a format version,
the Kirby version and the unit, and a unit made by another Kirby version is
refused. So a bare unit already has an answer to the versioning question; the
interface would need its own.

### **Q:** In what form does a module ship its generic bodies?

<!-- [Q-bodyform]: #q-in-what-form-does-a-module-ship-its-generic-bodies -->

**Status:** Open

Monomorphizing a module's generic against a new type needs the generic's body
to travel with the module.

Options: (a) ship the checked AST directly; (b) design a smaller, stable
intermediate representation derived from it. The AST is simplest and already
exists but is larger and ties the on-disk format to the AST's shape; a dedicated
intermediate form is more work but more stable across compiler versions. This
interacts with how `CompiledUnit` (which stores no types today) is extended, and
with the [Tooling Data Proposal] (generated/shipped syntax still needs origins).

### **Q:** Can a declaration take a built-in type's name?

<!-- [Q-builtin-names]: #q-can-a-declaration-take-a-built-in-types-name -->

**Status:** Answered

A struct, trait or type alias can not be named like a built-in type today:
`struct i64 {}`, `trait i64 {}` and `type i64 = string;` are errors. Rust allows
all three, the new meaning takes over the name, and the original is still
reachable by a path such as `std::primitive::i64` ([Rust preludes]).

Names from the standard library clash in a related way. A program can declare
`trait Date`, and `Date.from_parts(...)` is then the error `Trait 'Date' has no
method 'from_parts'.` Rust does not allow a struct and a trait to share a name
([E0428]).

#### Answer

Follow Rust once modules exist, so that a built-in type has a path to reach it
by. Until then a built-in name is rejected for structs, traits and type aliases
([Primitive Impls Proposal]). A type parameter can take such a name. The
`trait Date` clash is solved by [Part 6].

### **Q:** How do modules interact with compile-time reflection?

<!-- [Q-reflect-shared]: #q-how-do-modules-interact-with-compile-time-reflection -->

**Status:** Open

A module's public interface records a struct's fields and types; compile-time
reflection (from the macro proposal) needs the same information.

Options: (a) one body of data with two readers — the interface serializes it,
reflection exposes it; (b) two separate mechanisms. (a) avoids duplication but
couples the module and macro designs. This question is shared with the macro
proposal.

## Glossary

These are both technical and non technical terms used throughout the proposal.

- **Changes**: Changes refer the proposed changes in this document
- **Module**: One `.krb` file under a project's `src` folder, or a `module` block, and
  the names it declares.
- **Project**: A folder with a `kirby.project.toml`. What Rust calls a crate.
- **Prelude**: The names every file has without a `use` line.
- **Visibility**: Whether a declaration can be used from other files.
- **Full name**: A name with its project and module in front, such as
  `shop::cart::Cart`.
- **Module Interface**: What a compiled module says about itself: its public
  names, their types and impls, and the bodies of its generic code.
- **CompiledUnit**: Kirby's compiled form of a program (`src/compiled_unit.h`):
  bytecode, constants, upvalues, and strings, with no type information.
- **Monomorphization**: Compiling generic code by making a separate copy for each
  set of types it is used with. See the [Generic Types Proposal].
- **Coherence**: The rule that a trait is implemented for a type only once.
- **Orphan rule**: The rule that decides which project may write an impl.

## Link References

[Rename Files and Prefixes Proposal]: ../rename-files-and-prefixes/PROPOSAL.md
[Completion Extras Proposal]: ../completion-extras/PROPOSAL.md

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

[Part 1]: #part-1-module-names
[Part 2]: #part-2-pub-on-a-top-level-declaration
[Part 3]: #part-3-use
[Part 4]: #part-4-visibility-and-private-fields
[Part 5]: #part-5-who-may-write-an-impl
[Part 6]: #part-6-the-standard-library-as-modules
[Part 7]: #part-7-remove-libs
[Part 8]: #part-8-compiled-modules

<!-- Proposals -->

[Dependencies Proposal]: ../dependencies/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[From and Into Proposal]: ../from-into/PROPOSAL.md
[Macros Proposal]: ../macros/PROPOSAL.md
[Scripts Proposal]: ../scripts/PROPOSAL.md
[Linter Proposal]: ../linter/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Prefixed Native Functions Proposal]: ../prefixed-native-functions/PROPOSAL.md

[Debugger Proposal]: ../debugger/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Projects Proposal]: ../projects/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Embedded Library Proposal]: ../embedded-library/PROPOSAL.md
[Type Info Proposal]: ../type-info/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Primitive Impls Proposal]: ../primitive-impls/PROPOSAL.md
[Rust preludes]: https://doc.rust-lang.org/reference/names/preludes.html
[Rust implementations]: https://doc.rust-lang.org/reference/items/implementations.html
[Go import cycles]: https://dolthub.com/blog/2025-03-14-go-import-cycle-strategies
[C# names]: https://learn.microsoft.com/dotnet/csharp/language-reference/language-specification/basic-concepts
[E0428]: https://doc.rust-lang.org/error_codes/E0428.html

<!-- Other proposals' questions -->

[Q-files]: ../tooling-support-data/PROPOSAL.md#q-how-are-multiple-source-files-identified
[Q-paths]: ../tooling-support-data/PROPOSAL.md#q-what-form-does-the-recorded-source-path-take
[Q-strip]: ../tooling-support-data/PROPOSAL.md#q-is-tooling-data-always-recorded
[Q-root]: ../projects/PROPOSAL.md#q-how-is-the-project-root-found
[Q-host-names]: ../embedded-library/PROPOSAL.md#q-what-names-may-host-functions-have
[Embedded Lbrary Part 9]: ../embedded-library/PROPOSAL.md#part-9-compiled-scripts-and-a-runtime-only-build

<!-- Questions -->

[Q-interface]: #q-what-exactly-does-a-module-interface-contain-and-in-what-format
[Q-bodyform]: #q-in-what-form-does-a-module-ship-its-generic-bodies
[Q-naming]: #q-is-a-module-named-by-its-file-path-or-by-a-namespace
[Q-coherence]: #q-what-is-the-coherence-rule-across-modules
[Q-public]: #q-which-declarations-carry-pub-and-what-are-the-defaults
[Q-assembly]: #q-how-are-modules-named-resolved-and-assembled
[Q-reflect-shared]: #q-how-do-modules-interact-with-compile-time-reflection
[Modules inside a file]: #modules-inside-a-file
[Q-outer-names]: #q-how-does-a-module-block-use-the-names-around-it
[Q-super-twice]: #q-can-super-be-repeated
[Q-stages]: #q-do-source-modules-wait-for-compiled-modules
[Q-private-fields]: #q-may-an-impl-in-another-file-reach-private-fields
[Q-cycles]: #q-may-two-modules-use-each-other
[Q-root-file]: #q-which-file-is-the-projects-own-module
[Q-prelude]: #q-which-names-need-no-use-line
[Q-unused-use]: #q-what-happens-to-a-use-that-is-not-used
[Q-loaded]: #q-are-files-that-no-use-line-leads-to-loaded
[Q-use-forms]: #q-which-other-forms-does-use-have
[PR #348]: https://github.com/kirbylang/kirbylang/pull/348
[PR #349]: https://github.com/kirbylang/kirbylang/pull/349
[PR #350]: https://github.com/kirbylang/kirbylang/pull/350
[SE-0169]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0169-improve-interaction-between-private-declarations-and-extensions.md
[Q-pub-project]: #q-can-a-name-be-shared-inside-a-project-but-hidden-from-others
