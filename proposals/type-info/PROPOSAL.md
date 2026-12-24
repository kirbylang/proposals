---
status: Draft
category: epic
created: 2026-10-25
from_commit: e812a39b
---

# Proposal: Type And Definition Information For Tools

The type checker works out the type of every expression and which declaration
every name refers to. It uses those facts to find errors and then throws them
away. An editor needs exactly those facts: hover shows a type, go to definition
follows a name to its declaration, and find references lists every name that
points at one declaration.

This proposal has the checker write those facts into tables that a caller can
ask for. The tables are kept next to the AST, not inside it, and they record
places as [spans][Span] from the [Tooling Data Proposal], not as pointers to
nodes. A caller that does not ask for the tables gets exactly what it gets
today. The first reader is the [Language Server Proposal].

Patterns get their own table, because a pattern has a type that is not an
expression's type. The tables also have to work while the code does not parse,
since that is most of the time in an editor, so the parser and checker learn to
keep going past a parse error ([Part 8]).

Parts 1 to 7 are built and merged ([What is built]). The parser and checker
keeping going past a parse error ([Part 8]) is not built. [Part 9] lists the
gaps in what is recorded, most of which are closed. The
choices that are still open are listed as [Questions].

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
  true after changes presented in this proposal.

### Code & Changes

- Any C code from the language's implementation will be displayed in `c` code
  blocks.
- Any Kirby code will be displayed in `kirby` code blocks.
- Any code changes (C or Kirby) will be displayed as `diff` blocks.

## Problem Statement

### What is built

Parts 1 to 7 are built. The checker fills the four tables, `krb types` prints
them, and the language server reads them for hover and go to definition
([Language Server Proposal] Part 4). Part 8 is not built, and [Part 9] lists what
the tables still miss.

| What                                                                 | Merged         |
| -------------------------------------------------------------------- | -------------- |
| One file id per source file, `SourceFileSet` ([Q-units])             | kirbylang #310 |
| The tables, expression types, and the first declarations and uses     | kirbylang #312 |
| Every other kind of declaration and use, the stdlib and the project's libraries, `krb types`, and the server's use of them | kirbylang #314 |
| Most of the gaps in [Part 9]                                        | kirbylang #319 |

Where the code differs from the text of the Parts below, the Part says "As
built". The main differences:

- A parent is an `InfoRef`, a table and an index, not a plain index
  ([Q-parent-target]).
- Each table has an index by span, so finding an entry at a place is not a
  scan ([Part 1]).
- The caller owns the `SourceFileSet` and passes it to every `compileSource`
  call, so the table of source names is not global state ([Part 2]).
- A caller reads the tables in a callback while the checker's session is open
  ([Part 2]).
- `krb types` prints the stdlib's and the libraries' entries only as the target
  of a use ([Part 5]).

### What Kirby had before the tables

Checked at `e59a7af7`, the commit before the tables were written, which is where
[Appendix A] runs. Everything in this list was true then, and the Parts below
change it (see [Appendix A]):

- **Types are worked out and returned, never stored.** Every expression's type
  comes back from one function, `typchkInfer` in `src/typecheck.c`, as a
  `Type *`. The caller compares it with what it expected and drops it. An
  `AstNode` (`src/ast.h`) has a `kind`, a `span`, and its payload. It has no
  place for a type.
- **Six kinds of expression are typed without `typchkInfer`.**
  `typchkCheckInto` handles a lambda, an array literal with an expected type, a
  tuple literal with an expected type (`typchkCheckTuple`), a generic function
  used as a value, and a generic struct initializer with an expected type
  itself, and only falls through to `typchkInfer` for the rest:

  ```c
  if (node->kind == NODE_FUNCTION && node->as.function.isLambda)
    return typchkCheckOrInferLambda(env, node, expected) != NULL;

  if (node->kind == NODE_ARRAY && expected != NULL) {
  ```

  The sixth is the callee of a call by name, such as the `id` in `id(1)`.
  `typchkInferCall` looks the name up itself:

  ```c
  if (c->callee->kind == NODE_VARIABLE) {
    Token *name = &c->callee->as.variable.name;
    Type *calleeType = typchkTypeEnvLookup(env, *name);
  ```

- **`@print`, `@println`, `@eprint` and `@eprintln` have no type.** They take
  any value, so `isPrintNative` in `src/typecheck.c` handles them as a special
  case. `typchkInferCall` checks the arguments and returns `NULL`, so a call to
  them has no type. `let v = @println(1);` compiles, and `v` has no type either.
- **Every other native is a declaration with a span.** The natives are
  `native fun @name(...)` lines in `stdlib/stdlib.krb` and are checked like any
  function declaration. `src/native_signatures.c` now only holds argument
  constraints. So a go to definition on `@abs` has a real place to go to.

- **A name is looked up by its text, and the binding forgets where it was
  declared.** The checker's environment holds names and types only:

  ```c
  typedef struct {
    InternedName name;
    Type *type;
  } TypeEnvBinding;
  ```

  Struct fields and methods are kept the same way, as a `TypeMember` with a name,
  a type and a trait (`src/types.h`). Nothing records which declaration a use of
  a name found. `TypeEnvBinding` is private to `src/typecheck.c`.

- **The checker's memory outlives each AST, not the other way round.** `krb run`
  starts one checker session (`typchkSessionBegin`), then compiles the stdlib
  (checked by `typchkCheckStdlib`) and the program, each with `compileSource` in
  `src/compile_source.c`. Every `compileSource` ends with `astFreeAll()`. The
  environment and every `Type` stay until `typchkSessionEnd()` frees them with
  `typesFreeAll()`. So a `Type *` is safe to keep for the whole session, and a
  pointer to a stdlib `AstNode` is not safe once the program starts compiling.
  The language server's entry point is `checkProgram` in `src/check_program.c`.
- **A generic body is checked once.** `fun id[T](x: T): T` is checked one time
  with `T` as an unknown type, however many times it is called ([Generic Types
  Proposal] 3.3, and [Appendix A]). Monomorphization, when it lands, runs after
  checking ([Generic Types Proposal] 5.3), so it does not change what the checker
  sees.
- **The checker keeps going after a type error.** A file with three type errors
  in two functions reports all three. Any parse error stops the checker from
  running at all, because `compileSource` only calls `typchkCheckProgram` when
  parsing had no error.
- **The parser keeps going after a parse error, but loses text.** `synchronize`
  in `src/parser.c` skips ahead to the next statement. For
  `let b = a +` followed by `let c = 3;` on the next line, the parser keeps `let
  b` with a hole for the missing operand, and `let c = 3;` is gone, so a checker
  that ran on the rest would report a `c` that does not exist.
- **A pattern is not an expression.** Patterns in `match`, `let` destructuring
  and parameters bind names and name variants, and have types, but they do not go
  through `typchkInfer`.
- **A type can already be printed.** `typeToString` (`src/types.c`) returns the
  type as Kirby writes it, such as `Box[i64]` or `fun (i64) => Date`. Error
  messages use it.
- **Every node has a span.** Every `AstNode` has a `span` (`src/span.h`): file
  id, byte offsets, and 0-based start and end line and column, where a column
  counts bytes. The parser sets the file id to 0 everywhere. The [Tooling Data
  Proposal] leaves out "a symbol index for go to definition and find
  references", which is what this proposal adds.
- **Spans of expressions do not collide.** Over every `.krb` file under `tests/`
  (2,999 files, 85,480 nodes), no two expressions share a span. Some wrappers
  share one with their child: a variant pattern with its variant, a literal
  pattern with its literal, and an expression statement with its expression when
  the `;` is missing. Those are patterns and statements, not expressions.

### What is missing

1. **No record of types.** A tool cannot ask "what is the type of the
   expression at line 4, column 9?"
2. **No record of definitions.** A tool cannot ask "which declaration does this
   `x` refer to?" or "where is everything that refers to this `let x`?"
3. **No safe way to keep either across files.** A pointer into the stdlib's AST
   is freed before the program is checked, and the stdlib is where `Date` lives.
4. **No record of patterns.** A tool cannot ask what type a pattern matches or
   which name a pattern introduces.
5. **Nothing survives a parse error.** An editor that loses every type while the
   code is briefly invalid is much less useful.

### How other languages do it

- **Go** (`go/types`) leaves the AST alone. The caller passes an `Info` struct
  to the checker. `Types` "maps expressions to their types", `Defs` "maps
  identifiers to the objects they define" and `Uses` "maps identifiers to the
  objects they denote". `Check` "populates each of the non-nil maps", so a
  caller that asks for nothing pays nothing. In `Types`, "Invalid expressions
  are omitted" ([go/types api.go], [go/types package]).
- **TypeScript** answers on request: `getTypeAtLocation` and
  `getSymbolAtLocation` take a node from a program's checker
  ([TypeScript checker API]).
- **rust-analyzer** chose not to store meaning in the tree: "syntax tree is a
  value type", and it "doesn't store semantic info" because "using the tree as a
  store for semantic info is convenient in traditional compilers, but doesn't
  work nicely in the IDE" ([rust-analyzer architecture]).

Kirby's checker is closest to Go's. It checks a whole program in one call and
then stops, and its data is plain C structs. This proposal follows Go for the
tables themselves. Patterns, parent links, and parse errors are not in Go, so
they follow other implementations:

- **Patterns have types.** rust-analyzer answers `type_of_expr`, `type_of_pat`
  and `type_of_binding` separately, and keeps `variant_resolutions` for the
  variants a pattern names. rustc keeps one table of node types that holds both
  expressions and patterns. Go has no patterns. The variable a type switch clause
  introduces goes in its `Implicits` map ([go/types package]).
- **Parent links are stored per node.** rustc stores the parent's index next to
  each node (`ParentedNode`). rust-analyzer's tree has none, and its
  `SyntaxNode` layer adds them. Go has none, and tools keep a stack while
  walking, or search by position (`PathEnclosingInterval`).
- **A broken file still gets an answer.** rust-analyzer's parser always produces
  a tree, and the checker gives a missing expression an error type
  (`Expr::Missing => self.err_ty()`). gopls keeps the tree `go/parser` returns
  for an invalid file, with the broken parts as bad nodes ([rust-analyzer
  syntax], [gopls parsego], [go/parser]).
- **A file has one id for the whole session.** Go's `token.Pos` is unique across
  a `FileSet` through non-overlapping ranges per file. rust-analyzer's `FileId`
  is one `u32` for its whole virtual file system.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A table of expression types: for each expression the checker accepts, its
  span and its type.
- A table of patterns: for each pattern, its span and the type it matches.
- A table of declarations: for each declared name, its span, the span of the
  whole declaration, what kind of thing it declares, and its type. A name a
  pattern binds is a declaration.
- A table of uses: for each name that refers to a declaration, its span and
  which declaration it found. A variant named in a pattern is a use.
- A parent index on every row, so a tool can walk from a place outward.
- Tables that cover every file in one checker session, including the stdlib, so a
  use in the program can point at a declaration in the stdlib.
- A parser and checker that keep going past a parse error, so the tables exist
  while the code does not parse.
- No change for any caller that does not ask: no extra memory, no change in
  errors, no snapshot updates.
- A `krb` command that prints the tables, so they can be tested with the
  existing snapshot tests.

The following is intentionally left out of scope for this proposal:

- **The language server itself.** That is the [Language Server Proposal].
- **Completion.** Completion after `p.` needs the type of `p` while the code
  around it does not parse. [Part 8] makes that possible, and completion itself
  is separate work.
- **Types in the compiled output.** `CompiledUnit` stores no types, and that
  stays with the [Modules Proposal]'s interface.
- **The compiler reading the tables.** `src/compiler.c` does not include
  `types.h` and works out nothing from types today. Nothing here changes that.
- **How a program finds other files.** Which files exist and how they are named
  wait for the [Modules Proposal]. The tables only need each file to have an id
  ([Q-units]).
- **Macros.** A span in generated syntax carries an origin ([Macros
  Proposal] Part 8). A tool reading these tables follows it. Nothing here needs
  macros to exist.

### Implementation Plan

#### Part 1: The tables

<!-- [Part 1]: #part-1-the-tables -->

Built. A new header, `src/type_info.h`:

```c
typedef enum {
  DEF_VARIABLE,   // let, var, and a name a pattern binds
  DEF_PARAMETER,
  DEF_FUNCTION,   // fun and native fun
  DEF_STRUCT,
  DEF_ENUM,
  DEF_VARIANT,
  DEF_FIELD,
  DEF_METHOD,
  DEF_TRAIT,
  DEF_TYPE_ALIAS,
  DEF_GENERIC_PARAM,
  DEF_BUILTIN,    // A builtin type. It is declared in no file.
} DefKind;

typedef enum { INFO_EXPR, INFO_PAT, INFO_DEF, INFO_USE } InfoTable;

// An entry of one of the tables
typedef struct {
  InfoTable table;
  int index;      // Position in the table, or -1 for no entry
} InfoRef;

typedef struct {
  Span span;      // The whole expression
  Type *type;     // NULL when the checker found no type
  InfoRef parent; // The enclosing entry, or none
} InfoExpr;

typedef struct {
  Span span;      // The whole pattern
  Type *type;     // The type the pattern matches
  InfoRef parent;
} InfoPat;

typedef struct {
  Span nameSpan;  // The declared name only, such as the `x` in `let x = 1;`
  Span wholeSpan; // The whole declaration, such as all of `let x = 1;`
  bool hasPlace;  // False for DEF_BUILTIN
  DefKind kind;
  InternedName name;
  Type *type;
  InfoRef parent;
  // For a method of a list, array or tuple impl: the type the impl is for as it
  // is written, such as `[T]`. NULL for any other declaration.
  const char *owner;
} InfoDef;

typedef struct {
  Span span;      // The name as written at the use
  int def;        // Index into defs
  InfoRef parent;
} InfoUse;

typedef struct {
  InfoExpr *exprs;  int exprCount;  int exprCapacity;  SpanIndex exprIndex;
  InfoPat *pats;    int patCount;   int patCapacity;   SpanIndex patIndex;
  InfoDef *defs;    int defCount;   int defCapacity;   SpanIndex defIndex;
  InfoUse *uses;    int useCount;   int useCapacity;   SpanIndex useIndex;

  // The entry in `defs` plus one of each builtin type's declaration
  int builtinDefs[BUILTIN_TYPE_COUNT];
} TypeInfo;

void typeInfoInit(TypeInfo *info);
void typeInfoFree(TypeInfo *info);
```

The functions a reader uses:

```c
// What is at a byte offset of a file, in this order: a declaration whose name
// holds the offset, a use that holds it, the smallest expression or pattern that
// holds it. An entry with no type is skipped.
InfoRef typeInfoFindAt(const TypeInfo *info, int fileId, int offset);

// Every use with the span of the first use that holds the offset. A name that
// refers to two declarations, such as the `x` in `Point { x }`, gives two.
int typeInfoFindUsesAt(const TypeInfo *info, int fileId, int offset, int *uses,
                       int max);
```

As built:

- **Each table has an index by span.** `SpanIndex` finds the entry that has a
  given span and key. Uses are keyed by their span and the declaration they
  refer to, so one span can hold two uses. The other tables use key 0. Adding an
  entry with a span and key that exist already returns the old entry (an
  expression or pattern is left as it is, a declaration or use is replaced).
- **A parent is an `InfoRef`.** It names an entry of any table ([Q-parent-target]).
- **Builtin types.** `typeInfoBuiltinDef` adds one placeless `DEF_BUILTIN` for
  each builtin type, the first time it is used. They are `unit`, `never`, `bool`,
  `string`, and each number kind. Builtin traits do not exist: a trait such as
  `Display` is declared in the stdlib and has a place there.
- **`owner`** is set on the methods of impls for lists, arrays and tuples, whose
  hover shows `method [T]::len`. A method of `string` or a number has the builtin
  type as its parent instead.

Some rules that follow from what the checker does today:

- **A place is a span.** Every source file of a run gets one id, unique for the
  whole run, and spans carry it ([Q-units]). The ids are given in the order the
  files are checked: the stdlib first, then the project's libraries, then the
  file. The caller owns a `SourceFileSet`, a list of source names where a file's
  id is its position, and passes it to every `compileSource` call, so a reader
  turns a span into a name. The parser takes the id as an argument
  (`parse(source, fileId, ...)`). Lines and columns in a span start at 0, and a
  column counts bytes.
- **A declaration records two spans.** `nameSpan` is what go to definition lands
  on and what rename would change. `wholeSpan` is what an outline shows as the
  symbol's range. The name always lies inside the whole.
- **A use points at a declaration by index.** The declarations of every file in
  the session are in one table, so a use in the program can point at the
  stdlib's `Date` without a pointer into a freed AST.
- **An expression with no type keeps its row.** The checker reserves the row when
  it enters a node and fills it when it leaves, so children can name their
  parent's index. When `typchkInfer` returns `NULL` the row stays with a `NULL`
  type, and readers skip it, as Go leaves out invalid expressions. That covers an
  expression with an error, and a call to `@print`, `@println`, `@eprint` or
  `@eprintln`. A declaration whose type is not known still gets an `InfoDef`,
  with a `NULL` type.
- **A pattern has a type of its own.** In `match opt { Some(n) => n, None => 0 }`
  the pattern `Some(n)` has the type of `opt`, and `n` is a `DEF_VARIABLE` with
  the type inside `Some`. The `Some` in the pattern is a use of the variant. A
  pattern is a different thing from an expression: a literal pattern shares its
  span with its literal, and a variant pattern shares its span with its variant,
  so putting both in one table would give two rows the same place.
- **A generic body records its own parameters.** Inside
  `fun id[T](x: T): T { x }` the `x` has type `T`. At the call `id(1)` the call
  expression has type `i64`, and the callee `id` has the signature the call
  filled in, `fun (i64) => i64`. The checker already writes that type when a
  generic function is used where a function type is expected:
  `let c: fun (i64) => bool = id;` reports
  `Expected fun (i64) => bool, got fun (i64) => i64.`
- **A member of a generic instance points at the declaration.** For
  `Box[i64]`, a use of `value` points at the field declared in `struct Box[T]`.
  This is how the checker already finds members: "An instance holds no members
  of its own" (`src/types.h`).
- **Types are borrowed.** `type` in each row points into the checker's memory,
  and is valid until `typchkSessionEnd()`. A reader that wants a type later keeps
  its `typeToString` text, which is also in that memory, or copies it. A
  declaration index in a `Type` is valid for one `TypeInfo` only, so two tables
  must not be passed to two checks of one session.
- **The stdlib and the project's libraries are recorded too.**
  `typchkCheckStdlibWithInfo` and `projectLibsCompileWithInfo` take the same
  tables as the program ([Q-stdlib]), so a use of `@abs` or `Date` points at a
  real declaration in the stdlib, and a use of a library's name points into that
  library's file.

**Cost.** Only when asked. Worked out, not measured: an `InfoExpr` is 48 bytes (a
28 byte span, 4 bytes of padding, an 8 byte pointer, and a 4 byte index, rounded
up to a multiple of 8). The tests average one node for every 8 bytes of source
([Tooling Data Proposal] Appendix B), and at most every node is an expression, so
a 100 KB program would use at most about 600 KB for this table while the session
lasts. A caller that passes no `TypeInfo` uses none.

#### Part 2: Asking the checker for them

<!-- [Part 2]: #part-2-asking-the-checker-for-them -->

Built. `typchkCheckProgram` keeps its form. A second function takes the tables:

```diff
 bool typchkCheckProgram(AstNode **program, int count);
+// Like typchkCheckProgram. Also records types, declarations and uses in
+// `info`, which must stay alive until typchkSessionEnd().
+bool typchkCheckProgramWithInfo(AstNode **program, int count, TypeInfo *info);
```

`typchkCheckProgram` calls it with `NULL`. The `TypeInfo *` sits on the
`TypeEnv` while checking, and every recording helper does nothing when it is
`NULL`. The calls in `src/compile_source.c` and in `unit/` that do not ask for
tables do not change.

Each layer above the checker has a `WithInfo` twin that passes the tables down:

| Function                        | File                  | What it adds                                  |
| ------------------------------- | --------------------- | --------------------------------------------- |
| `typchkCheckStdlibWithInfo`     | `src/typecheck.c`     | Records the stdlib                            |
| `compileSourceWithInfo`         | `src/compile_source.c`| Records the program it compiles               |
| `projectLibsCompileWithInfo`    | `src/project_libs.c`  | Records the project's libraries               |
| `checkProgramWithInfo`          | `src/check_program.c` | The whole check, and the reader below         |

`checkProgramWithInfo` takes a reader, because the checker's `Type` pointers are
only valid while its session is open, and `checkProgram` closes the session
before it returns:

```c
typedef void (*CheckedInfoReader)(const TypeInfo *info, int fileId,
                                  const SourceFileSet *files, void *context);
```

The reader is called once, after the file is compiled and before the session
ends, whether or not the file has errors. `fileId` is the id of the checked file
in the spans. `files` names every file of the run, so a reader turns any span's
`fileId` into the stdlib, a library, or the file. The `Type` pointers and `files`
are not valid after the reader returns. The language server's `lspHover` and
`lspDefinition` each check the file again and read the tables in such a reader
(`src/lsp_check_info.c`).

Nothing is kept in a global: the `SourceFileSet` and the `TypeInfo` are passed as
arguments, so the [Embedded Library Proposal]'s `FrontEnd` bundle does not need
to hold them.

#### Part 3: Recording expression types

<!-- [Part 3]: #part-3-recording-expression-types -->

`typchkInfer` becomes a wrapper. The current switch moves into a function of its
own, and the wrapper records what comes back:

```diff
-Type *typchkInfer(TypeEnv *env, AstNode *node) {
+static Type *typchkInferInner(TypeEnv *env, AstNode *node);
+
+Type *typchkInfer(TypeEnv *env, AstNode *node) {
+  int row = typchkEnterExpr(env, node);
+  Type *type = typchkInferInner(env, node);
+  typchkLeaveExpr(env, row, type);
+  return type;
+}
+
+static Type *typchkInferInner(TypeEnv *env, AstNode *node) {
   switch (node->kind) {
```

The five paths in `typchkCheckInto` that do not reach `typchkInfer` record the
type they checked against: the lambda's type from `typchkCheckOrInferLambda`,
and the expected type for the array literal, the tuple literal, the generic
function value, and the generic struct initializer, when they succeed.
`typchkInferCall` records the callee of a call by name: the type it looked up,
or for a generic function the signature with the call's type arguments filled
in.

Built, with `typchkInfer` as the wrapper above (`typchkEnterExpr`,
`typchkLeaveExpr`, `typchkInferInner`).

A unit test makes sure nothing is missed (`unit/type_info.c`). It walks the AST
of the stdlib and of one program that uses most kinds of expression and pattern.
Each must have an entry with its span. The exception is a name that stands for a
type, as `Priced` does in `Priced.price(tea)`.

#### Part 4: Recording declarations and uses

<!-- [Part 4]: #part-4-recording-declarations-and-uses -->

**Declarations.** Every place that adds a name to the environment adds an
`InfoDef` first, and keeps its index:

```diff
 typedef struct {
   InternedName name;
   Type *type;
+  int def; // Index into TypeInfo.defs, or -1 when no TypeInfo was asked for
 } TypeEnvBinding;
```

`TypeMember` gets the same field, so a struct's fields and methods, and a
trait's methods, remember their declarations. The struct and trait parts of a
`Type` get one too, for the struct or trait itself. A generic parameter's
binding (`_genericParams`) is a `TypeEnvBinding` already.

The natives are `native fun` declarations in `stdlib/stdlib.krb`, so they are
`DEF_FUNCTION` rows with a place like any other function. `@print`, `@println`,
`@eprint` and `@eprintln` are the exception: they are special-cased and have no
declaration, so a use of them records nothing. Builtin types and traits that no
file declares get `DEF_BUILTIN` with no place. Enums and their variants get
`DEF_ENUM` and `DEF_VARIANT`.

**Patterns.** Every pattern node gets a row in `pats` with the type it matches.
A name a pattern binds, in `match`, in `let` destructuring, or in a parameter, is
a `DEF_VARIABLE` whose `nameSpan` is the name and whose `wholeSpan` is the
pattern part that binds it. A variant a pattern names is a use of the variant's
declaration.

**Uses.** Every place that finds a name records a use with the declaration it
found:

| Use                                | Found by                                     |
| ---------------------------------- | -------------------------------------------- |
| A variable, parameter, or function | `typchkLookupVariableType`                   |
| A function called by name          | `typchkTypeEnvLookup` and `typchkTypeEnvLookupFunction` in `typchkInferCall` |
| A struct name in an initializer    | `typchkStructInitDeclaration`                |
| A field or method after `.`        | the member lookup in `typchkInferGet` and friends |
| A type name in an annotation       | `typchkResolveType` and the `typchkTypeEnvLookup*` functions |
| A trait in `impl Trait for X`      | `typchkTypeEnvLookupTrait`                   |
| A variant in a pattern or an expression | the variant lookups in the pattern checker and `typchkInfer` |

A declaration is not also recorded as a use of itself. A name that is not found
records nothing, because the error already says so.

Built. As built, beyond the table above:

- **A type alias is its own declaration, and a use of it points at the alias.**
  A use of `Tally` in `let visits: Tally = ...` points at `type Tally = Counter`,
  not at `Counter`, as Go's `go/types` records the identifier before it looks at
  what kind of object it found. The target inside the alias is a use of
  `Counter`.
- **`Self` is a use of the struct or enum it stands for,** wherever it is
  written: as a type, before `{` or `::`, before the `.` of a static call, in a
  pattern and in an impl's trait arguments. In a trait and in an impl for a
  built-in type, list, array or tuple it records nothing.
- **Generic parameters are declarations.** `T` in `fun id[T]` is a
  `DEF_GENERIC_PARAM`, and each `T` written afterwards is a use of it. Their
  parent is the struct, enum, trait or alias that owns them, and none for a
  function's or an impl's. A generic parameter hides an alias of the same name.
- **A name that stands for two declarations has two uses.** The `x` in
  `Point { x }` is a use of the variable and a use of the field, with one span.
  In a pattern, `Point { x }` declares a variable and is a use of the field.
- **A pattern is the parent of the names inside it.** A name a pattern binds has
  the pattern as its parent, and a pattern inside a pattern has the outer one.
- **A method of a built-in type is a declaration.** The stdlib's
  `impl string`, `impl[T] [T]`, `impl[T, const N] [T; N]` and the number and
  tuple impls are recorded, so `"abc".len()`, `5.to_string()` and
  `i64.default()` are uses of a stdlib method. The `T` and `N` in an impl's
  target, and the length in `[T; N]`, are uses of the impl's parameters.
- **A builtin type written in an annotation, or before the `.` of a static call,
  is a use of its `DEF_BUILTIN`.**
- **A trait method call is a use of the trait's method** when the value's type is
  a type parameter with a bound, and a use of the impl's method when the type is
  concrete.
- **The stdlib's `native fun` lines are real declarations**, so `@max` and the
  other natives that have one point at the stdlib. `@print`, `@println`,
  `@eprint` and `@eprintln` still have none.
- **`self` in a method's parameter list is a parameter,** and each later `self`
  is a use of it, also inside a closure. A method with no body, such as a
  trait's signature, records none.

#### Part 5: Printing the tables

<!-- [Part 5]: #part-5-printing-the-tables -->

Built, as `krb types FILE` ([Q-command]). `krb` has `lex` and `parse` to print
the tokens and the AST, and this prints the tables for one file. Its output is
shaped like rust-analyzer's `check_infer` test helper, which prints one line per
range: the range, the source text between quotes, and the type
([rust-analyzer testing]). Kirby adds what the tables hold that rust-analyzer's
helper does not show:

```kirby
fun id[T](x: T): T { x }

fun main(): unit { let n = id(1); @println(n); }
```

```
0:4-0:6 'id' def function whole 0:0-0:24 : fun (T) => T
0:7-0:8 'T' def generic parameter whole 0:7-0:8 : T
0:10-0:11 'x' def parameter whole 0:10-0:14 : T
0:13-0:14 'T' use 0:7-0:8
0:17-0:18 'T' use 0:7-0:8
0:19-0:24 '{ x }' expr : T
0:21-0:22 'x' expr : T
0:21-0:22 'x' use 0:10-0:11
2:4-2:8 'main' def function whole 2:0-2:48 : fun () => unit
2:12-2:16 'unit' use builtin
2:17-2:48 '{ let ...(n); }' expr : unit
2:23-2:24 'n' def variable whole 2:19-2:33 : i64
2:27-2:29 'id' expr : fun (i64) => i64
2:27-2:29 'id' use 0:4-0:6
2:27-2:32 'id(1)' expr : i64
2:30-2:31 '1' expr : i64
2:43-2:44 'n' expr : i64
2:43-2:44 'n' use 2:23-2:24
```

Reading a line: the first part is where the text is, as line:column to
line:column, counted from 0. The quoted text is what is there. Then comes what
the tables say about it:

- `expr : TYPE` is an entry of `exprs`.
- `pat : TYPE` is an entry of `pats`. `pat` is only the label of the table, as
  `expr`, `def` and `use` are, and not a kind of hover.
- `def KIND whole RANGE : TYPE` is a declaration. The first range is the name.
  `whole` is the range of the whole declaration. `KIND` is `variable`,
  `parameter`, `function`, `struct`, `enum`, `variant`, `field`, `method`,
  `trait`, `type alias`, `generic parameter` or `builtin`.
- `use RANGE` is a use. The range is the name span of the declaration it found.
  When that declaration is in another file, the file goes before the range:
  `stdlib:` for the stdlib, as in `use stdlib:254:12-254:15`, or the library's
  path, as in `use src/shop.krb:0:7-0:11`. A use of a builtin type prints
  `use builtin`.

The call `@println(n)` has no line, only its argument `n` does, because
`@println` has no type and no declaration ([Part 4]).

The quoted text is shortened to 15 bytes: when the text is longer, its first and
last bytes are printed around `...`, never cutting a multi-byte character, and a
newline prints as a space. Only the program's own entries are printed, so the
stdlib's and the libraries' entries show up only as the target of a use. Entries
are sorted by where they start, then by where they end, so a shorter range comes
before a longer one that starts at the same place. Entries with the same start
and end keep the order of the tables: `expr`, `pat`, `def`, `use`. A row with no
type is skipped. `krb types` needs a `fun main(): unit` in the file, as `krb
compile` does for a program, so a test of a declaration alone has an empty one.

#### Part 6: Testing

<!-- [Part 6]: #part-6-testing -->

The same TDD loop as the rest of the repository: one failing test, then the
change. Each test checks one idea, in a small realistic program.

Built:

- **Snapshot tests** of the command in [Part 5], in `tests/types/` (101 tests),
  one per kind of declaration and use ([Testing Plan]). The ones that need a
  project run in `tests/fixtures/types_project`, which has a library of its own.
- **Table tests** in `unit/type_info.c`: adding an entry twice, the index,
  `typeInfoFindAt` and `typeInfoFindUsesAt`, and which entry is the parent of
  which.
- **Entries of the stdlib's impls for built-in types** in `unit/check_program.c`.
  No program can write those impls, and `krb types` prints only the program, so a
  probe reads the tables through a `CheckedInfoReader` and looks at the stdlib's
  own entries.
- **Nothing changes without the tables.** `just test` passes with no snapshot
  updates at every step.

- **Every expression and pattern has a row.** The unit test described in
  [Part 3].

Not built:

- **Every use points at a declaration with the same name.** The unit test of
  [Part 3] would check it for every use.
- **Every parent is an enclosing row.** The unit test of [Part 3] would check that a row's
  span lies inside its parent's ([Q-parent-target]).
- **Broken files.** Snapshot tests with a parse error in the middle, one per
  recovery rule in [Part 8].

#### Part 7: Suggested order

<!-- [Part 7]: #part-7-suggested-order -->

1. File ids for the whole session ([Q-units]): the parser takes the id, and the
   session keeps the table of names.
2. The `TypeInfo` type and `typchkCheckProgramWithInfo`, recording nothing.
3. Expression types ([Part 3]), and the print command with only `expr` lines.
4. Local variables and parameters as declarations and uses.
5. Functions, structs, enums, variants, fields, and methods.
6. Patterns, and the names and variants they bind and use.
7. Traits, type aliases, generic parameters, and builtins.
8. The stdlib's own rows ([Q-stdlib]).
9. A parser and checker that keep going past a parse error ([Part 8]). It was
   to come before hover shipped, because hover on a file that is mid-edit depends
   on it. Hover shipped without it: on a file that does not parse, the server
   shows the parse error and no hover. It is not built.

Steps 1 to 8 are built. Steps 3 to 8 needed spans, which exist. Step 9 is
[Part 8], and it is what completion in the language server waits for.

#### Part 8: Keeping going past a parse error

<!-- [Part 8]: #part-8-keeping-going-past-a-parse-error -->

Not built. While someone types, the file is usually not valid. Today one parse
error means no tables at all ([Q-partial]). The parser and checker change so
they have something to say anyway:

- **The parser keeps what it can.** It already stops a broken statement and goes
  on to the next one (`synchronize` in `src/parser.c`), and keeps a partial node
  with a hole where the missing piece was. Today a declaration that follows a
  broken one on the following line can be lost with it. The change is that a
  declaration that is not part of the broken text is kept.
- **A hole has no type.** The checker gives a hole no type, as rust-analyzer
  gives a missing expression an error type, and does not report an error for it.
  A use of a name whose declaration was lost reports nothing either, because the
  error would not be real.
- **Errors are the same as today.** The parse error is reported once. Type
  errors from text that parsed are reported as they are today.

#### Part 9: Gaps in what is recorded

<!-- [Part 9]: #part-9-gaps-in-what-is-recorded -->

These are the places where the tables said less than they should. kirbylang #319
closed most of them.

| # | Gap                                                              | Now |
| - | ---------------------------------------------------------------- | --- |
| 1 | No test that every expression node has an entry                  | Closed. The unit test of [Part 3] |
| 2 | A number the checker rejects has no entry                        | Names inside a rejected value, or in a call with the wrong number of arguments, are now recorded. A rejected bare literal, such as `let age: u8 = 300;`, still has no entry, on purpose |
| 3 | A declaration or use with no type is not printed or found        | Closed. Go to definition works on it |
| 4 | An expression checked twice can restore the wrong parent         | Closed |
| 5 | Several impls of one generic trait record the first match by name | Closed. The method that was picked is recorded |
| 6 | Hover between statements shows the type of the block             | Open. No design is decided |
| 7 | The `krb types` help line says it prints only types              | Closed |
| 8 | A generated span can share a macro call's span                   | Open. The key must include the origin once [Q-origin] in the [Macros Proposal] is decided |
| 9 | A function's generic parameters have no parent                   | Closed |

The same change also added entries for an `if` used as a statement, for the
number under a minus sign, and for a tuple or `[]` passed to a generic function.

Two places are still not recorded. A name inside a struct literal of an unknown
struct, or inside an unknown field, has no use. `Trait.method(value)` records the
trait's method, although [Part 4] says a concrete type records the impl's method.

### Existing Syntax Or Behavior

- **No language change.** No syntax, errors, opcodes, or output change.
- **`typchkInfer`** becomes a wrapper around the current switch.
- **`TypeEnvBinding` and `TypeMember`** gain a declaration index. The struct and
  trait parts of `Type` gain one too. `TypeEnvBinding` is 16 bytes today (an 8
  byte `InternedName` and a pointer), and padding makes it 24. `TypeMember`
  already has a `trait` field and is 24 bytes, and the index would make it 32.
  Worked out, not measured.
- **The parser** takes a file id instead of setting 0 ([Q-units]). That is
  built. Keeping declarations after a broken statement ([Part 8]) is not.
- **`krb`** gains one command, `krb types` ([Q-command]).
- **Snapshots.** None change.

### Related Proposals

- [Tooling Data Proposal] — depends on it. Every place in the tables is a span
  from its Parts 1 and 2. Its first version leaves out "a symbol index for go to
  definition and find references", and this proposal is that index. [Q-units]
  here answers [Q-files] there: one id per file, unique for the whole session.
  That proposal is updated to point here and to record the answer.
- [Language Server Proposal] — the first reader. Hover reads `exprs`, `pats`
  and `defs`, and go to definition reads `uses`. Both are built. Find references
  would read `uses` too and is not built. Go to definition into the stdlib opens a
  cache file the server writes ([Q-stdlib-definition] there).
- [Generic Types Proposal] — a generic body is checked once with its parameters
  unknown (3.3), so its entries show `T`. Monomorphization runs after checking
  (5.3) and does not add entries. That proposal's Part 8 is updated to point
  here.
- [Trait Types Proposal] — its Part 4 asks for hover and completion data that
  list a trait's methods. Hover is this proposal. Completion is left out here.
  That proposal is updated to point here.
- [Modules Proposal] — a declaration in another module has a file id once the
  session has loaded that file. How modules are named is [Q-naming] there. The
  module interface would need a span for each public declaration for go to
  definition to reach into a module. That proposal is updated to say so.
- [Embedded Library Proposal] — the table of source names and the `TypeInfo *`
  are passed as arguments, so its `FrontEnd` bundle (Part 2) does not have to
  hold them. That proposal is updated to say so.
- [Macros Proposal] — a span in generated syntax carries an origin. The tables
  store spans as they are, and tools follow the origin.
- [Mut Proposal] — a `mut` type is a type of its own, so the type records have to say it.
- [Pattern Matching Proposal] and [Destructuring Proposal] — their patterns are
  what the `pats` table covers, and the names they bind are declarations.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Built: 96 snapshot tests in `tests/types/`, each one idea in a small program. A
test is a `.krb` file and an `.argv` file with the arguments for `krb`, one per
line, where the program is written `$file`. A test that needs a project runs in
`tests/fixtures/types_project`, whose `.env` file changes into it. See
`tests/README.md` in kirbylang. By area:

- **Locals and parameters:** `locals_and_parameters`,
  `match_arm_name_is_a_variable`, `tuple_destructuring_names_are_variables`,
  `array_destructuring_name_is_a_variable`, `lambdas_and_assignment`.
- **Structs, enums and traits:** `struct_and_fields_are_declarations`,
  `method_is_a_declaration_inside_its_struct`, `enum_and_variants_are_declarations`,
  `variant_values_are_declarations`, `trait_and_its_methods_are_declarations`,
  `supertrait_is_a_use_of_the_trait`, and the uses of each.
- **Type aliases, generic parameters and builtin types:** the `type_alias_*`,
  `generic_*`, `type_parameter_*` and `*_built_in_*` tests.
- **Patterns:** `option_pattern_name_is_a_variable`,
  `nested_tuple_pattern_has_a_type_for_each_part`,
  `struct_pattern_names_the_struct_and_its_fields`,
  `literal_pattern_in_a_match_has_the_type_of_the_value`.
- **The stdlib:** `stdlib_enum_in_an_annotation_is_a_use`,
  `stdlib_trait_in_a_bound_is_a_use`, and a method call on each kind of built-in
  type (`string_`, `list_`, `array_`, `tuple_`, `number_trait_`).
- **Libraries:** `library_struct_in_an_annotation`, `library_function_call`,
  `library_field_read`, `library_trait_in_an_impl` and
  `library_type_with_its_prefix_is_one_use`, run in the fixture project.
- **Errors:** `type_error_has_no_entry`,
  `struct_pattern_that_does_not_fit_its_value_still_has_a_type` and
  `tuple_pattern_with_the_wrong_length_still_has_a_type`. The type error is
  printed as it is today, the exit code is 65, and the entries before and after
  it are still there.

The program in [Part 5] shows the output of one of them.

##### NEW: tests/types/parse_error_keeps_later_declarations.krb

Not built, since it needs [Part 8].

```kirby
let price = 1;
let total = price +
let discount = 3;
let net = discount;
```

###### Expected Outcome

The parse error is printed once. `price` and `net` have `def` lines. The
`discount` in `let net = discount;` is a use that points at `let discount`, and
no error says `discount` is undefined. `total` has a `def` line with no type.

## Questions

### **Q:** Are the tables separate from the AST, or fields on each node?

<!-- [Q-shape]: #q-are-the-tables-separate-from-the-ast-or-fields-on-each-node -->

**Status:** Answered

- **(a) Tables next to the AST.** Places are spans and indexes. They survive
  `astFreeAll()`, cover every file in a session, and cost nothing when no one
  asks.
- **(b) Fields on `AstNode`**: a `Type *type` and a `AstNode *decl`. The
  simplest to write, and a reader gets the type straight from the node. A node
  grows by 16 bytes for every caller. A `decl` that points into the stdlib is
  freed before the program is checked, so a use of `Date` would hold a bad
  pointer. It also makes nodes hold meaning, which rust-analyzer chose against.
- **(c) Answer on request, as TypeScript does.** The checker would need its
  scopes again after it finished, and Kirby's checker pops a scope when it
  leaves one. It would need a second way to walk the program.

#### Answer

(a). Tables next to the AST, keyed by span.

### **Q:** How does a place say which file it is in?

<!-- [Q-units]: #q-how-does-a-place-say-which-unit-it-is-in -->

**Status:** Answered

A span's `fileId` is 0 for everything today, because the parser sets it
(`src/parser.c`). The stdlib and the program would both be file 0.

- **(a) The order the unit was checked in the session.** 0 is the stdlib, 1 is
  the program, and each REPL line is the next one. A place is a unit and a span.
- **(b) A file id unique in the whole session.** This is option (b) of [Q-files]
  in the [Tooling Data Proposal]. The `unit` goes away and the span alone is
  enough.
- **(c) The source name on each place.** An interned string, so 8 bytes each.

#### Answer

(b). Built. Each source file gets one id, unique for the whole run, and one table
for the run, the caller's `SourceFileSet`, turns an id into a source name. Go does this with non-overlapping
position ranges per file, and rust-analyzer with one `FileId` for its whole file
system. It also answers [Q-files] in the [Tooling Data Proposal].

### **Q:** What is the print command called, and what does it print?

<!-- [Q-command]: #q-what-is-the-print-command-called-and-what-does-it-print -->

**Status:** Answered

`krb lex FILE` and `krb parse FILE` exist. The name used in this proposal is
`krb types FILE`. Other options: `krb info FILE`, `krb check --info FILE`, or
`krb parse --types FILE`. `info` matches the name of the tables and covers
declarations and uses as well as types. `types` matches most of what is printed.

The shape of an `expr` line follows rust-analyzer's `check_infer`: range, quoted
source text, type. The owner finds that easier to read than a line that starts
with a word. The `def`, `use` and `pat` lines are new, because no tool in the
research prints them, so their exact words were open. Should the command print
the stdlib's entries too, behind an option?

#### Answer

`krb types FILE`, printing what [Part 5] shows. The words are `def`, `use`, `pat`
and `expr`, a use in another file names the file (`stdlib:` or the library's
path), and a builtin type is `use builtin`. It prints the program's own entries
only, and has no option for the stdlib's. A test that needs to see the stdlib's
entries reads the tables through a `CheckedInfoReader` instead ([Part 6]). The
help line says "Print the types, declarations and uses in a file".

### **Q:** Does the checker keep going past a parse error?

<!-- [Q-partial]: #q-does-the-checker-keep-going-past-a-parse-error -->

**Status:** Answered

Today any parse error means there are no tables at all. While someone types, the
code is often not valid for a moment, and an editor that loses every type for
that moment is less useful.

- **(a) No.** A reader keeps the tables from the last check that worked. This is
  rare in the implementations researched: it appears only in small projects.
- **(b) Check the statements that parsed.** The parser already recovers at the
  next statement. Errors that only exist because a declaration is missing would
  need to be kept out, or a user sees errors that are not real.
- **(c) Resilient parsing and checking.** The parser always produces a tree, with
  holes where text is missing, and the checker treats a hole as unknown. This is
  what rust-analyzer does (`Expr::Missing => self.err_ty()`), and what `go/parser`
  and gopls do with a broken file.

#### Answer

(c). The parser keeps later declarations and leaves holes, and the checker treats
a hole as unknown and reports nothing for it ([Part 8]). It was to be built after the
tables and before hover shipped, and hover shipped first, so it is not built. The [Language Server Proposal] asks the same
question from the other side ([Q-parse-errors] there).

### **Q:** Do patterns get types?

<!-- [Q-patterns]: #q-do-patterns-get-types -->

**Status:** Answered

A pattern has a type, binds names, and names variants, but it is not an
expression, and some patterns share a span with the expression inside them.

- **(a) A table of their own.** `pats` holds each pattern and its type. A name a
  pattern binds is a declaration, and a variant it names is a use.
- **(b) Put patterns in `exprs`.** rustc keeps one table for both. Two rows would
  share a span for a literal pattern and its literal.
- **(c) Leave patterns out.** Hover and go to definition would not work on a
  `match` arm or on a destructured name.

#### Answer

(a). rust-analyzer also answers expression and pattern types separately.

### **Q:** Do rows have parent links?

<!-- [Q-parent]: #q-do-rows-have-parent-links -->

**Status:** Answered

A tool that has a row often wants the one around it: the function a variable is
in, or the call an argument belongs to. Options: derive it from the spans, build
a map when it is first asked for (clang's `ParentMapContext`), or store a parent
next to each node (rustc's `ParentedNode`). Go has none and tools keep a stack.

#### Answer

Store a parent index on every row, as rustc does. What a parent index points at
is [Q-parent-target].

### **Q:** What does a parent index point at?

<!-- [Q-parent-target]: #q-what-does-a-parent-index-point-at -->

**Status:** Answered

Each table has its own rows, so a row's parent can be in the same table or in
another one.

- **(a) The nearest enclosing row of the same table.** A declaration's parent is
  the declaration around it, such as a method's struct or a local's function. An
  expression's parent is the expression around it. Simple, but a pattern's or a
  use's parent says nothing about the expression it sits in.
- **(b) An index into `exprs` for patterns and uses, into `defs` for
  declarations.** A use or a pattern then says which expression it is in.
- **(c) A reference to an entry of any table.** A parent is a table and an index
  (`InfoRef`), so a pattern can be the parent of the names it binds.

#### Answer

(c), which widens (b). One cursor on the checker names the parent while it
walks, saved and restored around each node, as rustc's `with_parent` does.

### **Q:** Do the tables cover the stdlib?

<!-- [Q-stdlib]: #q-do-the-tables-cover-the-stdlib -->

**Status:** Answered

The stdlib is checked by `typchkCheckStdlib` before the program. Natives, `Date`,
`Option` and `Result` are declared there, so a use in the program can only point
at them if the stdlib's declarations are in the tables.

- **(a) All four tables for the stdlib.** The same code path records it. Worked
  out, not measured: the stdlib is 42,546 bytes, about 5,300 nodes at one per 8
  bytes, about 250 KB at 48 bytes a row, only when asked.
- **(b) Declarations only.** Less memory, and enough for go to definition. Hover
  on a stdlib name still works because the use has a declaration with a type.

#### Answer

(a). All four tables, in the same `TypeInfo` as the program, through
`typchkCheckStdlibWithInfo`. The project's libraries are recorded the same way.

The stdlib file itself is written to a cache file so go to definition has
something to open. That is the language server's part ([Q-stdlib-definition] in the
[Language Server Proposal]).

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **AST**: The tree the parser builds from source text (`AstNode` in
  `src/ast.h`).
- **Span**: Where a piece of syntax is in the source, as defined by the
  [Tooling Data Proposal].
- **Declaration**: The place where a name is introduced, such as `let x`,
  `fun f`, a parameter, or a struct field.
- **Use**: A place where a name refers to a declaration.
- **File id**: A number given to each source file in a session: the stdlib, the
  program, and each REPL line.
- **Session**: Everything between `typchkSessionBegin()` and
  `typchkSessionEnd()`. Its files share one checker environment.
- **Pattern**: The left side of a `match` arm, a destructuring `let`, or a
  parameter, which names the shape of a value and binds names.
- **Hole**: The place in a tree where text was missing, because the code did not
  parse.
- **Hover**: An editor feature that shows information, such as a type, when the
  pointer rests on some code.
- **Go to definition**: An editor feature that moves to the declaration of the
  name under the cursor.
- **Find references**: An editor feature that lists every use of a declaration.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals
[Testing Plan]: #testing-plan
[Appendix A]: #appendix-a--reproducing-the-baseline-claims
[Part 1]: #part-1-the-tables
[Part 2]: #part-2-asking-the-checker-for-them
[Part 3]: #part-3-recording-expression-types
[Part 4]: #part-4-recording-declarations-and-uses
[Part 5]: #part-5-printing-the-tables
[Part 6]: #part-6-testing
[Part 7]: #part-7-suggested-order
[Part 8]: #part-8-keeping-going-past-a-parse-error
[Part 9]: #part-9-gaps-in-what-is-recorded
[What is built]: #what-is-built

<!-- Questions -->

[Q-shape]: #q-are-the-tables-separate-from-the-ast-or-fields-on-each-node
[Q-units]: #q-how-does-a-place-say-which-unit-it-is-in
[Q-command]: #q-what-is-the-print-command-called-and-what-does-it-print
[Q-partial]: #q-does-the-checker-keep-going-past-a-parse-error
[Q-patterns]: #q-do-patterns-get-types
[Q-parent]: #q-do-rows-have-parent-links
[Q-parent-target]: #q-what-does-a-parent-index-point-at
[Q-stdlib]: #q-do-the-tables-cover-the-stdlib

<!-- Related proposals -->

[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Span]: ../tooling-support-data/PROPOSAL.md#part-1--the-span
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Modules Proposal]: ../modules/PROPOSAL.md
[Embedded Library Proposal]: ../embedded-library/PROPOSAL.md
[Macros Proposal]: ../macros/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Destructuring Proposal]: ../destructuring/PROPOSAL.md

<!-- Other proposals' questions -->

[Q-files]: ../tooling-support-data/PROPOSAL.md#q-how-are-multiple-source-files-identified
[Q-naming]: ../modules/PROPOSAL.md#q-is-a-module-named-by-its-file-path-or-by-a-namespace
[Q-parse-errors]: ../language-server/PROPOSAL.md#q-what-does-the-server-show-while-the-file-does-not-parse
[Q-stdlib-definition]: ../language-server/PROPOSAL.md#q-where-does-go-to-definition-go-for-a-stdlib-declaration
[Q-origin]: ../macros/PROPOSAL.md#q-how-is-origin-chained-through-nested-macro-expansion

<!-- Outside references -->

[go/types api.go]: https://go.googlesource.com/go/+/refs/tags/go1.5.1/src/go/types/api.go
[go/types package]: https://pkg.go.dev/go/types@go1.26.6
[TypeScript checker API]: https://tessl.io/registry/tessl/npm-typescript/5.9.0/files/docs/type-checker.md
[rust-analyzer architecture]: https://git.peppe.rs/languages/rust-analyzer/plain/docs/dev/architecture.md
[rust-analyzer syntax]: https://github.com/rust-lang/rust-analyzer/blob/642572e08c39b7108e9dba45edfad95cb8966a0c/docs/book/src/contributing/syntax.md
[rust-analyzer testing]: https://rust-analyzer.github.io/book/contributing/testing.html
[gopls parsego]: https://go.googlesource.com/tools/+/2debfbeabeb17bde7da3503ad2e35aee2918ee3d/gopls/internal/cache/parsego/parse.go
[go/parser]: https://pkg.go.dev/go/parser

## Appendix A — Reproducing the baseline claims

On a clean build at `e59a7af7`, the commit before the tables were written
(`just build`). These claims describe that commit. At `from_commit` the tables
exist, `typchkInfer` is a wrapper, and bindings remember their declarations:

**Types are not stored on nodes.**

```shell
sed -n '/^struct AstNode {/,/^};/p' src/ast.h   # kind, line, and the union
grep -n "^Type \*typchkInfer(" src/typecheck.c  # the one place types come from
```

**Six kinds of expression skip `typchkInfer`.** Read `typchkCheckInto` in
`src/typecheck.c`. The lambda, array, tuple (`typchkCheckTuple`), generic
function value, and generic struct initializer cases return before the
`typchkInfer` call at its end. In
`typchkInferCall`, a callee that is a name is looked up with
`typchkTypeEnvLookup`.

**`@println` has no type.**

```shell
grep -n "isPrintNative" src/typecheck.c            # the special case
./build/krb exec 'let v = @println(1); let w: bool = v;'   # prints 1, exit 0
```

**The checker's spelling of types.**

```shell
./build/krb exec 'fun id[T](x: T): T { x } let c: fun (i64) => bool = id;'
# Expected fun (i64) => bool, got fun (i64) => i64.
./build/krb exec 'fun id[T](x: T): T { let q: bool = x; x }'
# Expected bool, got type parameter T.
```

**The compiler does not use types.**

```shell
grep -n '#include "types.h"' src/compiler.c    # nothing
```

**A generic body is checked once, and the checker keeps going.**

```shell
cat > /tmp/g.krb <<'EOF'
fun id[T](x: T): T {
  let y: i64 = "s";
  x
}

fun main(): unit {
  @println(id(1));
  @println(id("a"));
  @println(id(true));
}
EOF
./build/krb run /tmp/g.krb   # one error, on line 2. Exit 65.

cat > /tmp/t.krb <<'EOF'
fun a(): i64 {
  let x: i64 = "one";
  let y: string = 2;
  x
}

fun b(): string {
  let z: bool = 3;
  "b"
}

fun main(): unit {}
EOF
./build/krb run /tmp/t.krb   # three errors: lines 2, 3 and 8
```

**A parse error stops the checker.**

```shell
printf 'let x: i64 = "one";\nlet y = ;\nlet z: bool = 3;\n\nfun main(): unit {}\n' > /tmp/p.krb
./build/krb run /tmp/p.krb   # only "[/tmp/p.krb:2:9] Error at ';': Expect expression."
```

**The session outlives each AST.** Read `sessionBegin` in `src/main.c` and
`compileSource` in `src/compile_source.c`: one `typchkSessionBegin()`, then
`compileSource` for the stdlib (checked by `typchkCheckStdlib`) and for the
program, each ending in `astFreeAll()`, then `typchkSessionEnd()` in
`sessionEnd`.
