---
status: Draft
category: feature
created: 2026-12-17
from_commit: 61f78e46
---

# Proposal: Scripts

Kirby runs code that is not a program in two places: the REPL (`krb repl`) and
`krb exec`. The [Top-Level Declarations Proposal] calls that code a _snippet_,
and in the implementation it is `SOURCE_SNIPPET`, one more kind of source beside
the entry file, the library file and the stdlib. This proposal gives the idea a
proper name, a **script**, and makes it a full kind of source: code typed in the
REPL, code given to `krb exec`, and a script in a file are all scripts. It
writes down what a script is and how it differs from a program's files.

Today the rules for REPL and `exec` code are scattered across `src/main.c` and
the tests, and a file cannot be a script at all.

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

A `.krb` file holds only declarations and needs a `fun main(): unit`. The REPL
and `krb exec` are exempt. They take statements, need no `main`, and do not
limit what an initializer may hold ([Q-snippets] in the Top-Level Declarations
Proposal).

That exemption is written as a gap in the file rules, not as a thing of its
own:

- The code calls it a **snippet** and sets it apart with one test,
  `kind != SOURCE_SNIPPET`, that turns the top-level check off:

  ```c
  if (!hadError && kind != SOURCE_SNIPPET) {
    topLevelOk = topLevelCheck(ast, count, kind == SOURCE_ENTRY_FILE);
  }
  ```

- "Snippet" is also the word the [Embedded Library Proposal] uses for what a
  host passes to `krbEval`. A host's code is not a fragment of something
  larger. It is a unit of its own that runs top to bottom.
- Nothing says whether a script can use a name that is declared later, whether
  a `main` in a script is called, or whether a script could ever be loaded as a
  library. The answers exist in the code, and a reader has to run it to find
  them.
- Other changes need the answers. The [Language Server Proposal] checks one
  document at a time and has to know which rules apply to it. A rule that
  covers undefined names has to say what it does in the REPL.
- There is no way to keep a script in a file. A script longer than a line has to
  be written inside a string for `krb exec`.

## Proposed Changes

A **script** is code that runs from its first line to its last: top-level
declarations mixed with statements. Code typed into the REPL, code given to
`krb exec`, and a script file are all scripts, and they follow the same rules.
A script file is a new thing: today a file with a statement in it is an error
([Q-file-as-script]).

A script is not the body of an implicit `main`. Its functions, structs, enums,
traits, impls and type aliases are top-level declarations, as in a file. That
is why a script can declare a `struct`, which a function body cannot
([Q-implicit-main]).

### What a script is

|                                           | Entry file                    | Library file | Script (REPL, `exec`, script file) |
| ----------------------------------------- | ----------------------------- | ------------ | ---------------------------------- |
| Statements at the top level               | no                            | no           | yes                                |
| Needs `fun main(): unit`                  | yes                           | no           | no                                 |
| Kirby calls `main`                        | yes                           | no           | no                                 |
| Initializer of a top-level `let` or `var` | a value known at compile time | the same     | any expression                     |
| Declarations used before their line       | yes                           | yes          | yes                                |
| Can be loaded by another file             | no                            | yes          | no                                 |

The Entry file and Library file columns, and the Script column for the REPL and
`krb exec`, are how Kirby behaves today, checked on `61f78e46`. A script file
follows the Script column once it exists. For the REPL and `krb exec`:

```kirby
fun main(): unit { @println("main ran"); }
@println("script ran");
```

`krb exec` prints `script ran` and never calls `main`
(`tests/exec/exec_main_is_not_called.krb`). `let n = @print("x");` runs in a
script and is refused in a file. A statement in a file is the error
`Only declarations can appear at the top level of a file.`, and `return;` in a
script is `Can't return from top-level code.`

A script cannot be loaded by another file, because loading would run its
statements. A library file can only hold declarations, so loading one never
runs anything. That is the reason for the top-level rule, and a script is
the code it leaves out. It is also why a script file cannot be used as a module
([Modules Proposal]).

### Undefined names

A script follows the same rule as a file for a name that nothing declares: it is
a compile error. A function can use a name that is declared anywhere in the
same script, because functions are hoisted ([Q-hoisting]).

In the REPL, each line is one script run in the same session, so a function
can use names from its own line and from lines already accepted. It cannot use
a name that a later line will declare. The REPL has no special rule for this.
Later input does not exist yet.

### Goals and Non Goals

What this proposal covers:

- The word **script** in the code, the docs and the other proposals, in place
  of **snippet**.
- Running a script that is kept in a file.
- One place in `compileSource` where the rules of each kind of source are
  written, in place of tests of `kind` spread through it.
- The questions in this document, each answered or left open on purpose.

The following is intentionally left out of scope for this proposal:

- Changing what the REPL and `krb exec` accept. Every row in the table above is
  today's behavior for them.
- The rule for undefined names itself. It is a change of its own and the
  [Language Server Proposal] depends on it.

### Implementation Plan

#### Part 1: Call it a script

<!-- [Q1-call-it-a-script]: #part-1-call-it-a-script -->

Rename `SOURCE_SNIPPET` to `SOURCE_SCRIPT` and change the comment above
`SourceKind` to say what a script is. Change "snippet" to "script" in
`book/src/cli.md` and `book/src/programs.md`. Nothing else changes, so no test
changes.

This part is small and should be built together with Part 2, so that the new
name comes with something that uses it.

#### Part 2: Write the rules in one place

<!-- [Q2-write-the-rules-in-one-place]: #part-2-write-the-rules-in-one-place -->

`compileSource` asks what kind of source it has at four places:

```c
AstNode **ast = kind == SOURCE_STDLIB
                    ? parseStdlib(source, &count, &hadError, &end)
                    : parse(source, &count, &hadError, &end);
...
if (!hadError && kind != SOURCE_STDLIB && !namespacesApply(...))
...
if (!hadError && kind != SOURCE_SCRIPT) {
  topLevelOk = topLevelCheck(ast, count, kind == SOURCE_ENTRY_FILE);
}
...
bool checked = kind == SOURCE_STDLIB ? typchkCheckStdlib(ast, count)
                                     : typchkCheckProgram(ast, count);
```

Each test is correct, and none of them says what a kind _is_. Part 2 gathers them
into one description per kind, which `compileSource` reads. What that
description holds is [Q-source-kinds].

The [Language Server Proposal] needs the same description to choose rules
for an open document, so it should be built on this part.

#### Part 3: Run a script file

<!-- [Q3-run-a-script-file]: #part-3-run-a-script-file -->

A file that is a script is compiled with the script rules and run from its
first line to its last. How Kirby knows a file is a script is
[Q-script-marker], so this part waits for that answer. Its tests are new:
a script file with statements and no `main` runs, a script file with a `main`
does not call it, and a script file named by a `use` line ([Modules Proposal]) is
an error.

## Impacts

### Existing Syntax Or Behavior

None. Every behavior in this proposal is how Kirby works today. The change is
in the names and in where the rules are written.

Parts 1 and 2 change no behavior. Part 3 adds script files, which are new. A
file with a statement in it and no marker is still an error. If [Q-rejected-line]
is answered with a change, that change is described there.

### Related Proposals

- [Top-Level Declarations Proposal] — Closed. It defines the file rules and
  uses the word "snippet" for the code in this proposal ([Q-snippets]). This
  proposal replaces that word. The Top-Level Declarations Proposal is not edited
  because it is Closed. When this is accepted, its [Q-snippets] answer is read
  as being about scripts.
- [Embedded Library Proposal] — `krbEval` "takes a snippet". It would take a
  script. A host's script is a script in every sense above, and the table says
  how it differs from `krbLoad`'s file.
- [Language Server Proposal] — checks a document by its kind of source. An
  editor never opens the REPL, but it does open script files. Today the server
  checks every document as a library file. The server gets
  only the document's text and path, so it has to be able to tell a script from
  a file from them. A command line flag is not visible there, and a first line
  or a file extension is ([Q-script-marker]). It needs Part 2.
- [Modules Proposal] — a script has side effects when it runs, so it cannot be
  a module and cannot be imported. That is the same reason files hold only
  declarations.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Parts 1 and 2 change no behavior. The tests that show it are already there and
must pass without a change to any `.err`, `.out` or `.exit` file.

##### Existing: tests/exec/ and tests/repl/

`tests/exec/exec_main_is_not_called.krb` shows that `main` in a script is not
called. `tests/exec/exec_not_comptime_initializer.krb` shows that a script's
initializer is not limited to compile-time values (`var length =
@str_len("abc");`). `tests/repl/` shows that
state carries from one line to the next.

###### Expected Outcome

No snapshot changes.

##### Existing: tests/run/top_level/statements.krb

Statements in a file are refused, and the file does not become a script:

```kirby
fun greet(): unit {}

@println("hello");
greet();
```

###### Expected Outcome

No snapshot changes. Exit code 65 and `Only declarations can appear at the top
level of a file.` for each statement.

## Questions

### **Q:** Is a script the body of an implicit `main`?

<!-- [Q-implicit-main]: #q-is-a-script-the-body-of-an-implicit-main -->

**Status:** Answered

Early Node wrapped a file in a function, so the file's code was a function
body. If a script worked that way, a `struct`, an `enum`, a `trait`, an `impl`
or a `type` could not be declared in one, because Kirby allows those only at
the top level. A local function could not be called before its line.

#### Answer

No. A script is top-level declarations plus statements, the same declarations a
file has. Because a script is not a function, `return` has no meaning at its top
level, and the error `Can't return from top-level code.` stays as it is.

### **Q:** Are functions in a script available before their line?

<!-- [Q-hoisting]: #q-are-functions-in-a-script-available-before-their-line -->

**Status:** Answered

In a file, a function can be used above its declaration. Scripts do the same
today. That allows two things people write:

```kirby
var total = 0;
add(5);
add(7);
@println(total);

fun add(amount: i64): unit {
    total = total + amount;
}
```

This prints `12`. The calls come first and the helper is below, so the file
reads top-down. Two functions that call each other need it too.

It also allows a mistake, a call that runs before a variable the function
reads has been set up:

```kirby
report();
let rate = 2;

fun report(): unit { @println(rate); }
```

This fails when it runs with `Undefined variable 'rate'.` Node gives
`undefined` for the same code. The options were:

- **(a) Keep hoisting.** The mistake is a runtime error with a message that names
  the variable.
- **(b) Do not hoist in scripts.** The mistake becomes a compile error, and so
  does `add(5);` above `fun add`, which is the common layout.
- **(c) Keep hoisting and refuse a call above a variable the function reads.**
  This catches the mistake only for a direct call. A call through a second
  function would get through, so the rule would be hard to explain.

#### Answer

(a). The mistake is rare and obvious when it happens, and neither (b) nor (c) is
worth what it costs.

### **Q:** What should the code call this?

<!-- [Q-name]: #q-what-should-the-code-call-this -->

**Status:** Answered

"Snippet" says the code is a piece of something else. A script is a whole unit
that runs from its first line to its last, and it is what a host hands to
`krbEval`.

#### Answer

Script. `SOURCE_SNIPPET` becomes `SOURCE_SCRIPT`.

### **Q:** Can a file be a script?

<!-- [Q-file-as-script]: #q-can-a-file-be-a-script -->

**Status:** Answered

Today a file with a statement is an error, and `krb run` of a file with no `main`
is an error:

```
[script.krb:3:1] Error: Only declarations can appear at the top level of a file.
Error: No 'main' function. Running a file needs 'fun main(): unit'.
```

The only scripts today are the ones written on the command line. To run a
script that is longer than a line, a person has to put it in a string.

#### Answer

Yes. A script is a kind of source, not a command line feature. Code typed in
the REPL, code given to `krb exec`, and a file that is a script are all
scripts. How Kirby knows a file is one is [Q-script-marker].

### **Q:** How does Kirby know a file is a script?

<!-- [Q-script-marker]: #q-how-does-kirby-know-a-file-is-a-script -->

**Status:** Open

A file that is a script has to be told apart from a file that is meant to be a
program or a library, so that a mistake in a program is still reported.
Options:

- **(a) A flag.** `krb run --script file.krb`. Nothing in the file changes. An
  editor does not run the command, so the language server cannot see it, and
  would report a statement as an error in a script.
- **(b) A first line.** A line at the top of the file says it is a script. The
  language server can read it from the text. The form of the line, and whether it
  can double as the line that makes a file runnable on its own, are open.
- **(c) A file extension.** A script file is named differently from a `.krb`
  file. The language server and `krb` see it from the name. Editors would need
  to know the new extension.
- **(d) No `main`.** A file with statements and no `main` is a script. This
  needs nothing written, but a program that loses its `main` is no longer
  reported. It runs its statements, or does nothing if it has none.

(d) is the one that breaks an error Kirby gives today. Which of (a) to (c) is
best depends on what the language server needs and on what a person typing a
script expects. The proposal does not choose yet.

### **Q:** What does a REPL line that fails leave behind?

<!-- [Q-rejected-line]: #q-what-does-a-repl-line-that-fails-leave-behind -->

**Status:** Open

A function on a line that fails to compile can still be called on the next
line:

```
> fun broken(): unit { nope(); }
[<repl>:1:22] Error at 'nope': Undefined variable 'nope'.
> broken();
Undefined variable 'broken'.
Runtime Error!
```

The second line should be a compile error, because `broken` was never created.
It compiles, so Kirby still knows the name after a line that was refused. The
name tracker in `src/namespaces.c` is not the only place that remembers it.
Forgetting the names there did not change the result in a trial, so the type
checker's own record of declared functions is the likely other place. Its
exact place has not been found.

The fix is for a refused line to leave the session as it was. It probably
touches the type checker, and it is its own change.

### **Q:** What does `compileSource` read to know the rules?

<!-- [Q-source-kinds]: #q-what-does-compilesource-read-to-know-the-rules -->

**Status:** Open

Today it reads `kind`, a value that says where the code came from, and each
place that needs a rule asks about the kind. Options:

- **(a) Keep the kind and put the rules in one function** that takes the kind and
  returns them. A new kind adds one case, and nothing else asks about the kind.
- **(b) Pass the rules.** Each caller gives `compileSource` a description such as:

  ```c
  typedef struct {
    bool isStdlib;       // the stdlib parser and type checker
    bool allowStatements;
    bool requireMain;
  } CompileRules;
  ```

  `compileSource` does not know who called it. The language server builds the
  rules for a document without inventing a kind.

(b) is a bigger change and removes the need for a kind of code at all. (a) is
smaller and still removes the tests spread through the function. This should be
decided once the shape of the language server's call is known.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Script**: Code that runs from its first line to its last, made of top-level declarations and statements. It needs no `main`. The REPL, `krb exec` and a script file all run scripts
- **Script file**: A file that is a script. It is kept in a file, can hold statements, and cannot be loaded by another file
- **File**: A `.krb` file that is a program or a library. It holds only declarations. The entry file has a `main` that Kirby calls, and a library file is loaded for what it declares
- **Snippet**: The earlier name for a script, used in the Top-Level Declarations Proposal and in the code before this proposal
- **Hoisting**: Using a function above the line that declares it
- **REPL**: The program started by `krb repl`, which reads one line at a time, runs it, and keeps what it declared for the next line

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions

<!-- Questions -->

[Q-implicit-main]: #q-is-a-script-the-body-of-an-implicit-main
[Q-hoisting]: #q-are-functions-in-a-script-available-before-their-line
[Q-name]: #q-what-should-the-code-call-this
[Q-file-as-script]: #q-can-a-file-be-a-script
[Q-script-marker]: #q-how-does-kirby-know-a-file-is-a-script
[Q-rejected-line]: #q-what-does-a-repl-line-that-fails-leave-behind
[Q-source-kinds]: #q-what-does-compilesource-read-to-know-the-rules

<!-- Related proposals -->

[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Q-snippets]: ../top-level-declarations/PROPOSAL.md#q-are-the-repl-and-code-snippets-exempt
[Embedded Library Proposal]: ../embedded-library/PROPOSAL.md
[Language Server Proposal]: ../language-server/PROPOSAL.md
[Modules Proposal]: ../modules/PROPOSAL.md
