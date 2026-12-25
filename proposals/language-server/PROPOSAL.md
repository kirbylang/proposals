---
status: Closed
category: tooling
created: 2026-10-25
from_commit: e812a39b
---

# Proposal: Language Server (`krb lsp`)

An editor can show errors as you type, show the type of a name on hover, and
jump to where a name was declared, if a program called a language server tells
it these things. Editors and language servers talk with the Language Server
Protocol (LSP): JSON messages over the server's stdin and stdout.

This proposal adds `krb lsp`, a small language server written in C inside
`krb`. It does not have a parser or checker of its own. On every change to a
file it runs Kirby's real parser, type checker, and compiler on the text, and
turns what they report into LSP messages. It gives diagnostics, hover, and go to
definition. All three are built. Any editor with an LSP client can use it: VS Code through the extension in
`vsc/`, and Neovim, Helix, and Zed by pointing them at the command.

What is built is listed in [What is built], and where the rest went is in the
[Outcome]. The title and the folder name were working titles.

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

Parts 1 to 5 are built and merged, and so is most of Part 6. Hover and go to
definition ([Part 4]) were built on the [Type Info Proposal]. What was left is in
the [Outcome].

| Part | What                                                       | Merged                             |
| ---- | ---------------------------------------------------------- | ---------------------------------- |
| 1    | `krb lsp`, the messages, `initialize`, `shutdown`, `exit` | kirbylang #305                     |
| —    | `SourceError`, the error record of [Part 3]                | kirbylang #304                     |
| —    | `FileSource`, how files are read                           | kirbylang #306                     |
| 2, 3 | Documents and diagnostics, with the project's libraries    | kirbylang #307, #308               |
| 3    | Finding the project from the file, `projectFindRoot`       | kirbylang #309                     |
| 5    | The VS Code client                                         | kirbylang #307                     |
| —    | `SourceFileSet`, one file id per source file               | kirbylang #310                     |
| —    | The type tables ([Type Info Proposal])                     | kirbylang #312                     |
| 4    | Hover and go to definition                                 | kirbylang #314                     |

### What Kirby has today

Checked at `from_commit` (see [Appendix A]):

- **`krb lsp [--stdio]`** is a language server in `src/lsp.c`. It keeps the text
  of the open documents, checks each one when it changes, and sends the errors
  as diagnostics. The JSON is read and written with cJSON 1.7.19 in
  `lib/cjson/`. The server's files are listed apart from the rest in
  `CMakeLists.txt` (`KIRBY_LSP_SOURCES`), and `krb-runtime` does not have them.
  Its capabilities are whole-text sync, hover and go to definition:

  ```c
  checkAllocation(cJSON_AddBoolToObject(sync, "openClose", true));
  checkAllocation(cJSON_AddNumberToObject(sync, "change", 1));
  checkAllocation(cJSON_AddBoolToObject(capabilities, "hoverProvider", true));
  checkAllocation(
      cJSON_AddBoolToObject(capabilities, "definitionProvider", true));
  ```

- **The VS Code extension** (`vsc/src/extension.ts`) starts it with
  `vscode-languageclient`, using the `kirby.executablePath` setting that "Run
  Kirby File" also uses. It has no hover provider of its own: hover text comes
  from the server ([Part 4]). Colors come from a TextMate grammar
  (`vsc/syntaxes/kirby.tmLanguage.json`).
- **Errors are records.** The parser, type checker, compiler and the top-level
  pass report through `src/source_error.c`. One error is one `SourceError`:

  ```c
  typedef struct {
    const char *path;     // NULL when the source has no name
    int startLine;        // 0-based, columns count bytes
    int startColumn;
    int endLine;          // just after the last byte
    int endColumn;
    const char *lexeme;   // the text the error is at, or NULL
    int lexemeLength;
    bool atEnd;           // the error is at the end of the input
    const char *message;
  } SourceError;
  ```

  `sourceErrorAtToken`, `sourceErrorAtSpan` and `sourceErrorWithoutPosition` build
  one. `sourceErrorSetSink(sink, data)` sends the records to a function instead
  of stderr, and `NULL` goes back to stderr. Unknown places are `NO_LINE` and
  `NO_COLUMN`. The pointers are valid only during the call, so a sink copies
  what it keeps. Runtime errors in `src/vm.c` are not source errors and are not
  part of this.
- **Checking a file never exits.** `checkProgram` in `src/check_program.c`
  compiles the stdlib, then the project's libraries, then the file, and throws
  the results away. It returns an error to the caller instead of exiting, and
  it keeps nothing between calls. `krb compile` uses it as well.
- **Files are read through a `FileSource`** (`src/file_source.h`): `read`,
  `exists` and a `data` pointer. `diskFileSource` reads the disk. The server
  gives the checker a source that answers from the open documents first and
  from the disk for any file that is not open.
- **The front end never writes to stdout.** No `printf`, `puts`, or
  `fprintf(stdout` in the scanner, parser, checker, compiler, or their helpers.
  The server also keeps its own copy of stdout for the messages and points the
  real stdout at stderr, so a stray print cannot break the stream.
- **Checking can be started again and again.** A session is
  `typchkSessionBegin()`, `compileSource` for the stdlib and for the program,
  then `compilerSessionEnd()` and `typchkSessionEnd()`. At the commit of
  [Appendix B], running that 2,000 times in one process gave the same result
  every time and the memory in use did not grow after the first 100 runs. One
  run, for a 3 KB test file and the stdlib, took about 0.55 ms.
- **A parse error hides every other error.** `compileSource` only calls the
  type checker when parsing had no error. The checker itself keeps going after
  an error and reports every one it finds.
- **The parser recovers at the next statement.** `synchronize` in
  `src/parser.c` skips to a statement boundary after an error, so two broken
  statements give two errors.

### What is missing

1. **Hover and go to definition need a file that parses.** While the file does
   not parse, the server shows the parse error and answers `null` to both. The
   [Error Recovery Proposal] changes that, and completion waits for it.
2. **A running check is not cancelled.** An edit that arrives during a check
   waits for it to end, and then every open document is checked again.
3. **No find references, document symbols or completion.** The type tables hold
   what the first two need. All three are in the [Code Navigation Proposal] and the
   [Completion Proposal].
4. **Support for other editors is not written down.** The server works with any
   client that speaks LSP, and the book has no page that shows how.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- `krb lsp`: a language server on stdin and stdout. Built.
- Opening, changing, and closing documents, with the whole text sent on each
  change. Built.
- Diagnostics: every parse, type, and compile error in the document, published
  after every change. Built.
- The project's libraries: a document is checked with them, and with the text
  the editor holds for any of them that are open. Built.
- Hover: the type of the expression or declaration under the cursor. Built.
- Go to definition: the declaration of the name under the cursor, in the same
  document, in a library of the project, or in the stdlib. Built.
- The VS Code extension starting `krb lsp`. Built.
- Tests in the existing snapshot runner. Built, with the limit in [Part 6].

The following is intentionally left out of scope for this proposal:

- **Completion.** It needs types while the code around the cursor does not
  parse ([Q-parse-errors]).
- **Find references, document symbols, rename, and formatting.** Find
  references and document symbols are cheap once the [Type Info Proposal]'s
  tables exist, and can come straight after this proposal. Rename needs more.
  Formatting is the [Formatter Proposal]: once it exists, the server answers
  `textDocument/formatting` by calling its `formatSource` on the open
  document's text.
- **Several files that import each other.** A file is checked on its own, after
  the stdlib, and after the project's libraries when it belongs to a project.
  Programs where files import files wait for the [Modules Proposal] and the
  [Projects Proposal].
- **Changes sent as edits instead of whole text.** The whole text is a few KB
  and is checked in a few milliseconds ([Appendix B]).
- **Checking only what changed.** Same reason.
- **Syntax colors.** The TextMate grammar stays. A Tree-sitter grammar is a
  separate idea.
- **Windows.** Windows is not supported by Kirby yet, so the server does not
  switch stdin and stdout to binary mode.
- **A server in another language.** If Kirby is ever rewritten in another
  language, its server would be written there, against the same tests.

### Implementation Plan

#### Part 1: Messages in and out

<!-- [Part 1]: #part-1-messages-in-and-out -->

Built. `src/lsp.c` and a `krb` command:

```c
{"lsp", cmdLsp}
```

`krb lsp` and `krb lsp --stdio` both start it, since the VS Code client adds
`--stdio`. It reads messages from stdin until stdin closes or the client sends
`exit`. Each message has a header and a body. The header holds
`Content-Length`, "the length of the content part in bytes", and the "header
and content part are separated by a '\r\n'" ([LSP 3.17]). Other headers are
ignored. Answers go to stdout the same way, and nothing else is ever written to
stdout.

The server answers:

| Message                | What the server does                                                    |
| ---------------------- | ----------------------------------------------------------------------- |
| `initialize`           | Answers with `textDocumentSync` and `serverInfo` with the name `krb`    |
| `initialized`          | Nothing                                                                 |
| `shutdown`             | Answers `null`, and refuses any later request                           |
| `exit`                 | Ends the server                                                         |
| Any other request      | An error, code `-32601`, "Method not found"                             |
| Any other notification | Nothing                                                                 |

The rules around those messages:

- A request before `initialize` gets "`code: -32002`" ([LSP 3.17]). A
  notification before it is dropped, except `exit`.
- A second `initialize`, and any request after `shutdown`, get `-32600`.
- Bad JSON gets `-32700` and the server carries on. A header that is broken, or
  a message that is cut off, ends the server with code 1. A message over 64 MiB
  is refused.
- The exit code is 0 only if `shutdown` came first, including when stdin just
  closes. Otherwise it is 1.
- `serverInfo` has no version, so the test snapshots do not change when the
  version does.

The function that does the work is `lspServeOn(in, out, fileSource)`. `krb`
calls it with stdin, a protected copy of stdout and `diskFileSource`. The tests
in `unit/lsp.c` call it with streams in memory and a folder that exists only in
memory.

#### Part 2: Documents

<!-- [Part 2]: #part-2-documents -->

Built, in `src/lsp_documents.c`. The server keeps every open document: its URI,
the path the URI names, its version and its text. `textDocument/didOpen` adds
one, or replaces the text of one that is already open. `didChange` replaces the
text, since the server asks for the whole text on each change in `initialize`. A
change that is a range, or has no text, is ignored. `didClose` removes the
document and clears its diagnostics. A notification about a document that is not
open, other than `didOpen`, is ignored.

A URI that is not a `file:` URI on this machine, such as `untitled:Untitled-1`,
is kept with the URI itself as its path, and is checked like any other.

**Open documents and the disk.** The checker reads every file through a
`FileSource`. The server gives it one that answers from the open documents
first, and from the disk for a file that is not open. So a library that is open
and not saved is checked with the text in the editor. A path is matched to an
open document by comparing the text, and when that fails, by asking whether both
paths name the same file on the disk. A document that is opened through a
symbolic link, or with `..` or `//` in its path, is still found.

#### Part 3: Diagnostics

<!-- [Part 3]: #part-3-diagnostics -->

Built.

**Errors as records.** `SourceError` ([What Kirby has today]) is the record.
`lspCollectErrors` in `src/lsp_collect_errors.c` sets a sink, runs the check,
and copies each record. With a sink set, nothing is written to stderr. Stderr is
not part of the protocol, and the errors reach the editor as diagnostics.

**One check per change.** After `didOpen` or `didChange` the server runs
`checkProgram` on the document, as a library file:

```c
checkProgram(fileSource, root, path, SOURCE_LIBRARY_FILE, false, &problem);
```

That is `krb compile`, run in memory. It runs the compiler too, and throws the
compiled unit away, because some errors only the compiler finds, such as
`Already declared in this scope.` and `Too many constants in one chunk.` A
library file is not required to have a `main`, so a document is not reported for
a missing one.

**Which project.** `projectFindRoot` in `src/project.c` looks for a
`kirby.project.toml` in the folder of the file and then in each folder above it,
and the nearest one is the project root. The server uses that root to find the
libraries, so it does not matter which folder the editor opened. When there is
none, it uses the editor's workspace folder, taken from `workspaceFolders[0]` or
else `rootUri`. `krb` searches upward from the file in the same way, and uses
the current folder where the server uses the workspace folder ([Q-root] in the
[Projects Proposal]).

**Which files get the libraries.** The libraries are loaded for the project's
`bin` file and for each file directly in its examples folder. They are
compared by path, and then by whether both paths name the same file, so a file
that is not saved yet still matches. Any other file is checked on its own.

**After every change, all open documents are checked again.** A document is
checked with the text of the others, such as the libraries of its project, so
editing a library can change the errors of the program that uses it. The
document that changed is checked first. This stays: every open document is
checked, not only the documents of the same project ([Q-recheck]).

**When the check runs.** The server checks after every change, and before it
reads the next message. A wait of 250 ms after the last edit is not built
([Q-debounce]). VS Code's client library already holds back changes for 250 ms
(`vscode-languageclient` 9.0.1, `client.js`, `_pendingChangeDelayer`). Other
editors have not been checked. A check that is running is not cancelled by a new
edit.

**Where an error is.** `SourceError` counts lines from 0 and columns in bytes.
LSP counts characters on a line in UTF-16 units ([Q-encoding]).
`lspTextRangeFromBytes` in `src/lsp_text_range.c` converts with the text of the
document:

- A column inside a character counts the whole character.
- A column past the end of the line gives the end of the line, and the line
  ending is not part of the line.
- A byte that is not valid UTF-8 counts as one unit.
- An error with no extent covers the character at its start, or the last
  character of the line when it starts at the end.
- An error with no place is the empty range at the top of the document.

**Errors in another file.** The checker reports an error in a library of the
project with that library's path. The server shows it on the document being
checked, with no place of its own, as `path:line:column: message`, for example
`src/till.krb:1:27: message` A problem that is not in the
source, such as a project file that is not valid TOML, is shown the same way,
with no place. A library's own errors are not shown on the library's document by
a check of another document, because that check and the library's own check
would overwrite each other. Libraries are loaded in order and loading stops at
the first one that fails, so only that library's errors are shown.

**Library files.** A library of the project is checked with the libraries
listed before it and compiled under its own prefix, the way the project's
programs are, in `krb compile` and the server alike. A library that uses a name
from a library listed after it gets "declared by a later file. List that file
first." The libraries after it are only read for the names they declare, so one
that does not parse does not stop the check, and its errors are not reported
there. The other files of the project stay checked on their own unless `-p` is
given.

**Publishing.** The server sends `textDocument/publishDiagnostics` with the
document's `uri`, its `version`, and every error for it, all with severity Error
and source `kirby`. A check with no errors sends an empty list, which clears the
old ones. `didClose` sends an empty list without a version.

**What the server shows while the file does not parse** is [Q-parse-errors].

#### Part 4: Hover and go to definition

<!-- [Part 4]: #part-4-hover-and-go-to-definition -->

Built, in `src/lsp_hover.c` and `src/lsp_definition.c`. Both read the
[Type Info Proposal]'s tables. `lspCheckWithInfo` (`src/lsp_check_info.c`) checks
the file as `lspCollectErrors` does, with the open documents and the project's
libraries, and calls a reader with the tables while the checker's session is
open, since the `Type` pointers in them are not valid afterwards. The server
keeps nothing between requests: every request checks the file again, so the
answer always matches the text the editor holds. The position is turned into a
byte offset with the document's text, as in [Part 3].

**Hover** (`textDocument/hover`) asks the tables what is at the offset
(`typeInfoFindAt`), which looks for, in order:

1. A declaration whose name contains the offset.
2. A use of a declaration that contains the offset.
3. The smallest expression or pattern that contains the offset.

The answer is a `kirby` code block in markdown, and a `range` that is the
declaration's name, the use, or the expression. When nothing is there, or the
file did not parse, or the document is not open, the answer is `null`. A
declaration and a use of it read the same:

| What is hovered                       | The text                                      |
| ------------------------------------- | --------------------------------------------- |
| A variable, parameter or pattern name | `price: i64`                                  |
| A function or a native                | `fun with_tax: fun (i64) => i64`, `fun @max: fun (f64, f64) => f64` |
| A struct, enum or trait               | `struct Counter`, `enum Option`, `trait Display` |
| A variant                             | `variant Shape::Dot`                          |
| A field                               | `field balance: i64`                          |
| A method                              | `method Counter::next: fun () => i64`         |
| A method of a built-in type           | `method string::len: fun () => i64`, `method [T]::len: ...`, `method [T; N]::reverse: ...`, `method (A, B)::to_string: ...` |
| A type alias                          | `type alias Tally = Counter`                  |
| A type parameter                      | `type parameter Item: Priced`, `const parameter N` |
| A built-in type                       | `builtin type i64`                            |
| Any other expression or pattern       | the type alone, such as `i64` or `(i64, i64)` |

The first word names the kind of declaration. A method of a list, array or tuple
impl names its owner as the impl writes it ([Type Info Proposal] Part 1,
`owner`). A native's type comes from its `native fun` declaration in
`stdlib/stdlib.krb`, which the tables record like any other function. The four
print natives, `@print`, `@println`, `@eprint` and `@eprintln`, have no
declaration and no entry of their own, so hover on one shows its description
alone (below).

**Descriptions.** The markdown files in `docs/hovers/` hold the text for a
native function (`@max.md`, without its signature, which the declaration
gives), for `Option` and `Result`, and for the keywords `as`, `break`, `const`,
`continue`, `enum`, `match`, `native` and `self`. `scripts/generate_hovers_c.sh`
builds them into `krb` the way `scripts/generate_stdlib_c.sh` builds the stdlib,
and `hoverDocFor` (`src/hover_docs.c`) finds one by name. The server finds the
word at the offset with the scanner, so a word inside a string or a comment has
no description. When the word has a description:

- and the tables found a declaration, a use or an expression with exactly the
  word's span, the answer is that text, a rule (`---`), and the description;
- otherwise the answer is the description alone, with the word as its range.
  This is what `match` and a print native show, since the nearest entry is the
  whole `match` or the block around the call.

`unit/hover_docs.c` fails when a native that `stdlib/stdlib.krb` declares has no
file, or a file names a native that does not exist.

**`self` and `Self`.** Hover on `self` shows `self: Till` and then the
description, and go to definition jumps to the `self` in the method's parameter
list. Hover on `Self` shows `struct Till` or `enum Shape` and then the
description, and go to definition jumps to the declaration. Both words are
described by `docs/hovers/self.md`. `Self` stands for no struct or enum in a
trait or in an impl for a built-in type, list, array or tuple. There hover shows
the description alone, and go to definition answers `null`. See
[Type Info Proposal] Part 4.

**Go to definition** (`textDocument/definition`) finds the use that contains the
offset (`typeInfoFindUsesAt`) and answers with the declaration's place. A
declaration is not a use of itself, so on one the answer is `null`. The answer is
a `Location`, a list of two when the name refers to two declarations, and `null`
when there is none:

- **In the checked file:** the range of the name, counted in the text of the
  document the editor holds.
- **In a library of the project:** the library's file, and a range in the text
  the editor holds for it, if it is open.
- **In the stdlib:** a copy of it that the server writes ([Q-stdlib-definition]).
- **Two declarations:** the `x` in `Point { x }` is a variable and a field, so
  the answer has both places.
- **A builtin type**, which no file declares, answers `null`, as do the four
  print natives.
- **A type alias** answers with the alias, not with the type behind it.

The tables, the position conversion and the check are the same for both
requests. A range from another file is converted to UTF-16 with that file's text.

#### Part 5: The VS Code extension

<!-- [Part 5]: #part-5-the-vs-code-extension -->

Built. `vsc/` has the `vscode-languageclient` package and starts
`<kirby.executablePath> lsp --stdio` with the workspace folder as its working
folder. The default of `kirby.executablePath` is `/usr/local/bin/krb`, and a
relative path is resolved against the workspace folder. The client handles
`file` and `untitled` documents with the language `kirby`. If the server cannot
start, the extension shows a message that names the setting. The extension had its own hover provider
for `vsc/hovers/*.md`. It was removed when the files moved into `krb`
([Q-native-hover]), so VS Code shows one hover.

Other editors are configured by their users to run `krb lsp` for `.krb` files.
A page in the book showing how for Neovim, Helix, and Zed, and what the VS Code
extension does, was planned and is not written ([Outcome]).

#### Part 6: Testing

<!-- [Part 6]: #part-6-testing -->

There are two kinds of test.

**Snapshot tests** in `tests/lsp/`. The snapshot runner sends a test's `.in` file
to stdin and compares stdout with `.out` (`tests/README.md`). A test is a
`NAME.jsonl` file with one JSON message on each line, and the files made from it:
`NAME.jsonl.in` (the messages with their headers), `NAME.jsonl.argv` (one line,
`lsp`), `.out`, `.err` and `.exit`, and an optional `.env`. Header lengths must match the body byte for
byte, which is easy to get wrong by hand, so `scripts/new-lsp-test.sh` writes the
`.in` file from the `.jsonl` file. Every test ends with `shutdown` and `exit`,
so the `.exit` snapshot checks that the server stops cleanly.

The `.in` file is fixed text, and the tests use a made up folder, such as
`file:///home/ana/shop`, so the output does not depend on the machine. The
server therefore finds no project file, no libraries and no other file on the
disk. What a document is checked against, and the effect of the project folder,
cannot be tested this way.

Hover and go to definition have 91 of these tests (`tests/lsp/hover_*` and
`definition_*`), each with one request in a small program that shows one kind of
declaration or use. A definition into a library, or one in the stdlib that
cannot be written, runs in `tests/fixtures/types_project` or with
`KRB_LSP_CACHE_DIR` set to `/dev/null/cache` in its `.env`. No test writes to the
user's real cache folder.

**Unit tests** in `unit/lsp.c`. These call `lspServeOn` with streams in memory
and a `FileSource` over a folder that exists only in memory, so a test can have a
project file, libraries and several open documents. They cover a program checked
with the libraries of its project, against the unsaved text of one, again when
one of them changes or closes, with the folder opened being the `bin` folder, a
folder around the project, or none, and with the nearest of two nested projects.
`unit/lsp_documents.c` covers the matching of paths through a symbolic link and
`..` on real folders, `unit/lsp_text_range.c` the conversion to UTF-16,
`unit/lsp_file_uri.c` the URIs, `unit/lsp_collect_errors.c` the collected errors
and `unit/project.c` `projectFindRoot`. `unit/lsp.c` also covers a definition in
a library and in the stdlib, with a cache folder of its own, and
`unit/lsp_stdlib_cache.c` covers where the cache file goes.

#### Part 7: Suggested order

<!-- [Part 7]: #part-7-suggested-order -->

1. `krb lsp` with `initialize`, `shutdown`, and `exit`, and the test script.
   Done.
2. Documents ([Part 2]). Done.
3. The error record and sink. Done, as `SourceError`.
4. Diagnostics ([Part 3]), with exact ranges from the spans of the
   [Tooling Data Proposal]. Done.
5. The VS Code client ([Part 5]). Done. At this point the server is useful.
6. Hover and go to definition ([Part 4]), once the [Type Info Proposal] had its
   tables. Done.
7. A library file checked with the libraries before it ([Part 3]). Done.
8. Waiting for a 250 ms pause after edits, then checking once ([Part 3],
   [Q-debounce]). Not built, and put off. The work is on the branch
   `lsp-on-change-delay`, which is not merged.
9. Checking only the documents of the same project. Not planned: every open
   document is checked ([Q-recheck]).
10. Native hover in one place ([Q-native-hover]). Done.
11. A tooling page in the book that covers the VS Code extension and the
    setup for Neovim, Helix and Zed ([Part 5]). Not written, and put off.
12. Closing the gaps in [Type Info Proposal] Part 9. Done (kirbylang #319),
    except the two that Part lists as open.
13. Find references and document symbols, which read the same tables. Moved to
    the [Code Navigation Proposal].
14. Completion. Moved to the [Completion Proposal].

## Impacts

### Existing Syntax Or Behavior

- **No language change.**
- **`krb`** has the `lsp` command.
- **The error functions** build a `SourceError` and report it through one
  function. With no sink set they write the same text to stderr as before, so no
  snapshot changed.
- **`compileSource`** moved out of `src/main.c` to `src/compile_source.c`, and
  `checkProgram` is in `src/check_program.c`, so the server and `krb compile`
  both call them.
- **`krb compile`** uses `checkProgram`, and a library file gets the libraries
  before it ([Part 3]).
- **cJSON** is in `lib/cjson/` ([Q-json]).
- **`vsc/`** has a dependency, `vscode-languageclient`.

### Related Proposals

- [Type Info Proposal] — the tables hover and go to definition read ([Part 4]).
  Not needed for diagnostics. Keeping going past a parse error is the
  [Error Recovery Proposal]. Until it is built, the server answers `null` on a
  broken file.
- [Tooling Data Proposal] — its spans give every error and every entry an exact
  range, and they are built. The server turns its byte columns into UTF-16
  positions ([Part 3]).
- [Embedded Library Proposal] — its Part 4 sends the error output through a
  hook. `SourceError` and its sink are that hook for source errors, and they are
  built. Its `FrontEnd` bundle (Part 2) would let the server keep a session per
  document, which it does not need today because it checks again on every request.
  That proposal is updated to say so.
- [Top-Level Declarations Proposal] — its pass over the top level reports its
  errors through `SourceError` as well. That proposal is updated to say so.
- [Debugger Proposal] — [Q-adapter] there asks whether the Debug Adapter
  Protocol, which is also JSON, should live in C inside `krb`. cJSON is in
  `lib/cjson/`, which makes that option cheaper. That proposal is updated to say
  so.
- [Modules Proposal] and [Projects Proposal] — checking a program of several
  files waits for them. The server looks for the project root with
  `projectFindRoot`, which walks up from the file. `krb` does the same
  ([Q-root] there). Those proposals are updated to say so.
- [Formatter Proposal] — adds `krb format` and `formatSource`, which this
  server can call for `textDocument/formatting`. Its VS Code provider runs
  `krb format --stdin` until then, and is removed once the server formats. Both
  proposals add a row to the `commands` table in `src/main.c`, and either can
  land first.
- [Mut Proposal] — hover on a name shows `mut [T]` where the type is `mut`.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

Server tests are `tests/lsp/NAME.jsonl` files ([Part 6]), run with the
snapshot runner. See `tests/README.md` in kirbylang. There are 137 of them: 46 for the messages, documents and diagnostics, and 91
for hover and go to definition. The first 46 cover the messages
(`initialize_then_shutdown`, `initialize_twice`, `request_before_initialize`,
`exit_without_shutdown`, `invalid_json`, and others), documents
(`a_document_opened_twice_is_closed_by_one_close`,
`a_change_of_an_unopened_document_publishes_nothing`), and diagnostics
(`diagnostics_for_a_type_error`, `diagnostics_for_a_syntax_error`,
`diagnostics_for_an_undefined_name`, `diagnostics_for_several_errors`,
`diagnostics_for_an_error_over_several_lines`, `diagnostics_count_utf16_units`,
`a_change_that_fixes_the_error_clears_the_diagnostics`,
`closing_a_document_clears_its_diagnostics`,
`a_change_checks_the_other_open_documents_too`). The 91 cover one request each:
`hover_on_a_variable_use_shows_its_declaration`,
`hover_on_a_method_call_names_its_type`,
`hover_on_a_string_method_shows_its_owner`,
`definition_of_a_method_call_is_the_method`,
`definition_of_a_library_declaration_is_the_library_file`,
`definition_of_a_shorthand_name_is_the_variable_and_the_field`,
`definition_on_a_declaration_is_null`, and the null answers for a document that
is not open and for a position past the end.

These are still to write.

##### NEW: tests/lsp/diagnostics_compiler_error.jsonl

After `initialize`, a `didOpen` of `file:///test.krb` with the text of
`tests/run/structs/struct_shadowed_by_struct.krb`:

```kirby
struct Struct {}
struct Struct {}
```

###### Expected Outcome

One diagnostic, `Already declared in this scope.`, on line 1, characters 7 to
13. Only the compiler reports this error (`src/compiler.c`), so it proves the
compiler runs.

##### NEW: tests/lsp/two_documents_hover.jsonl

Two documents opened, each with a different error, then a hover in the first.

###### Expected Outcome

Each document gets only its own diagnostic. The hover answer is right for the
first document after the second was checked, because each request checks the
document it asks about again ([Part 4]).

##### NEW: tests/lsp/hover_on_a_file_that_does_not_parse.jsonl

A `didOpen` with a file that has a parse error, then a hover on a name that is
declared before the error.

###### Expected Outcome

The parse error is published and the hover answers `null`. When the [Error Recovery
Proposal] is built, the answer is the name's type.

#### Unit Tests

For the wait after edits ([Part 3]), which is not built, with a delay the test
can set: several edits that are all waiting publish diagnostics once, for the
last text; a hover sent during the wait is answered before the diagnostics; a
waiting check runs before the answer to `shutdown`. The existing `tests/lsp/`
snapshots that send several edits are expected to change.

`unit/check_program.c` covers that a library file is checked with the libraries
before it and under its own prefix, that a name from a later library is one
error, that a later library that does not parse is not reported, and that a file
outside `libs` is checked on its own.

## Outcome

**Status:** Accepted

`krb lsp` with diagnostics, hover and go to definition, and the VS Code client,
are built (kirbylang #305, #307, #308, #309, #314).

Moved to other proposals:

- Find references, document symbols and rename are in the
  [Code Navigation Proposal].
- Completion and parameter hints are in the [Completion Proposal].
- Hover and go to definition on a file that does not parse are in the
  [Error Recovery Proposal].
- Formatting is the [Formatter Proposal].

Not built, and in no proposal:

- The 250 ms wait after edits ([Q-debounce]). It is put off. The work is on the
  branch `lsp-on-change-delay`.
- Cancelling a check that is running.
- The book page about editor setup. It is put off.

## Questions

### **Q:** Which JSON library?

<!-- [Q-json]: #q-which-json-library -->

**Status:** Answered

- **(a) A small, MIT licensed C library in `lib/`**, such as cJSON, kept the way
  `lib/toml-c` is. Well tested, and it handles escapes and Unicode, which LSP
  text is full of.
- **(b) Written for Kirby.** The server reads a few fixed shapes and writes a
  few more. Less code to carry, but string escapes and `\u` sequences are where
  hand-written JSON goes wrong.

The [Debugger Proposal] may want the same library ([Q-adapter] there), so the
choice should suit both.

#### Answer

(a). cJSON 1.7.19 is in `lib/cjson/`. `scripts/format-all.sh` skips `lib/`, and
the files that use it are listed with the server's in `KIRBY_LSP_SOURCES`, so it
is not in `krb-runtime`.

### **Q:** Which position encoding does the server use?

<!-- [Q-encoding]: #q-which-position-encoding-does-the-server-use -->

**Status:** Answered

LSP counts characters on a line in an encoding the client and server agree on
in `initialize`. "The only mandatory encoding is UTF-16", and since 3.17 a
server picks "one of the encodings offered by the client" ([LSP 3.17],
[lsp-types Position]). Kirby counts columns in bytes ([Tooling Data Proposal],
Part 1).

- **(a) Use `utf-8` when the client offers it, and convert to `utf-16`
  otherwise.** Bytes need no converting. The server holds the document text, so
  it can convert a byte column for any client.
- **(b) Always `utf-16`.** One way of doing it, and the conversion runs on every
  position.

#### Answer

(b). The server does not look at the encodings the client offers and does not
answer with `positionEncoding`, so every client gets UTF-16, which every client
supports. `lspTextRangeFromBytes` converts each position with the text of the
document ([Part 3]). The `utf-8` choice can be added later without changing
anything else, if an editor is found where the conversion costs too much.

### **Q:** What does the server show while the file does not parse?

<!-- [Q-parse-errors]: #q-what-does-the-server-show-while-the-file-does-not-parse -->

**Status:** Answered

While someone types, the file often does not parse for a moment. Today a parse
error means no type errors and no type tables at all.

- **(a) Parse errors only, and keep the last tables.** The parse errors are
  shown. Hover and go to definition keep answering from the last check that
  parsed, as long as the positions they answer still fall inside the document.
  Only small projects do this, and one of them records that no other server
  does.
- **(b) Parse errors only, and no hover.** The simplest, and the editor goes
  quiet at the moments it would help most.
- **(c) Resilient parse and check.** The parser keeps what it can and leaves
  holes, and the checker runs on the result, which is [Q-partial] in the [Type
  Info Proposal]. rust-analyzer and gopls work this way.

#### Answer

(c). The tables come from the file as it is, holes included, so hover and go to
definition work while the file is broken. This is the
[Error Recovery Proposal], which is not built. Until it is, both answer `null`
while the file does not parse.

### **Q:** Where do hovers for natives come from?

<!-- [Q-native-hover]: #q-where-do-hovers-for-natives-come-from -->

**Status:** Answered

The extension had 91 hand-written markdown files: 81 for natives, two for
`Option` and `Result`, and eight for keywords such as `as` and `match`. The
server knows each native's type from its `native fun` line in
`stdlib/stdlib.krb`. The four print natives have no declaration ([Type Info
Proposal]). Each native's file also started with a copy of its signature, which
can drift from the stdlib's. A keyword has no declaration, so only the
markdown can say what it is.

- **(a) Keep both.** The server shows the type and the extension shows the
  markdown.
- **(b) Move the markdown into `krb`.** One place, and every editor gets it. The
  files are built into the binary, as the stdlib is.
- **(c) The server reads `vsc/hovers/`.** It would depend on where the
  extension is installed, and an editor other than VS Code has no such folder.

#### Answer

(b). The files moved to `docs/hovers/` and are built into `krb`
(`scripts/generate_hovers_c.sh`). The signature was removed from each native's
file, since the server shows the declaration. The extension's own hover provider
was removed in the same change. How the server uses the text is in [Part 4].

### **Q:** Where does go to definition go for a stdlib declaration?

<!-- [Q-stdlib-definition]: #q-where-does-go-to-definition-go-for-a-stdlib-declaration -->

**Status:** Answered

The stdlib is built into `krb` as text (`scripts/generate_stdlib_c.sh`). An
installed `krb` may have no `stdlib.krb` file next to it.

- **(a) No answer.** Hover still works.
- **(b) Write the stdlib to a file** in a cache folder and answer with that
  file.
- **(c) A URI the server serves itself**, such as `kirby:stdlib.krb`. Needs the
  client to ask the server for the text, which not every client does.

#### Answer

(b). Built. The server writes the stdlib to a file in a cache folder, and the
file name includes the `krb` version (`stdlib-<version>.krb`), so two versions
never share one file. The folder is the first of these that is set:
`KRB_LSP_CACHE_DIR`, `$XDG_CACHE_HOME/kirby`, then `~/Library/Caches/kirby` on
macOS or `~/.cache/kirby` elsewhere. Missing folders are made, a file that
already holds the same text is left alone, and a file that holds other text is
replaced. If the file cannot be written, the answer is `null` and hover still
works. A stdlib
declaration is answered with that file and the span from the tables. The session's
table of source names ([Q-units] in the [Type Info Proposal]) names the stdlib so
the server knows a span is in it.

### **Q:** When does the server check after an edit?

<!-- [Q-debounce]: #q-when-does-the-server-check-after-an-edit -->

**Status:** Answered

clangd, gopls, SourceKit-LSP, Pyright and VS Code's TypeScript support drop or
cancel a check that a later edit replaces, and most also wait before checking.
Read on 2026-12-21, not run: [clangd][debounce-clangd],
[gopls][debounce-gopls], [SourceKit-LSP][debounce-sourcekit],
[Pyright][debounce-pyright], [VS Code][debounce-vscode].

- **After a short pause.** Fewer checks, and fewer errors for code that is still
  being typed (expected, not measured). Errors appear later.
- **As soon as no edit is waiting.** No delay.
- **The edited document at once, the others after a pause**, much as gopls does.

#### Answer

Not built. It was put off on 2026-12-23. The decisions below are what to build
if it is taken up again.

After a pause of 250 ms (2026-12-21), the value Pyright uses
(`_userActivityBackoffTimeInMs`).

The input is read on a thread of its own (2026-12-21), which is how clangd
([clangd][read-clangd]), rust-analyzer ([rust-analyzer][read-rust-analyzer]),
gopls ([gopls][read-gopls]) and SourceKit-LSP ([SourceKit-LSP][read-sourcekit])
keep reading apart from waiting. Pyright's Node library instead reads into its
own buffer on the one thread and uses a timer ([Node][read-node]). Read on
2026-12-21, not run. An own read buffer with `poll()` was the other choice for
Kirby. Turning off the buffering of `stdio` and adding `poll()` was also
considered, and none of the servers read does that.

### **Q:** Which documents are checked again after an edit?

<!-- [Q-recheck]: #q-which-documents-are-checked-again-after-an-edit -->

**Status:** Answered

- **Every document that loads the edited file**, including one in another
  project whose `libs` lists it. Pyright does this with its imports.
- **Every open document**, as today. rust-analyzer and VS Code's TypeScript
  support check every open file of the user's code.
- **The edited document, and all of them on save**, as clangd does.

#### Answer

Every open document (2026-12-21). This replaces the earlier plan to check only
the documents of the same project.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Language Server Protocol (LSP)**: The set of JSON messages editors use to
  ask a language server about code.
- **Language server**: A program that answers an editor's questions about code
  in one language.
- **Client**: The editor, or the part of an editor extension, that starts the
  language server and talks to it.
- **Request**: A message that expects an answer. It has an `id`.
- **Notification**: A message that expects no answer.
- **Diagnostic**: An error or warning shown in the editor, with the range of
  text it is about.
- **URI**: The name LSP uses for a document, such as `file:///home/a/main.krb`.
- **Position encoding**: How the characters on a line are counted: in bytes
  (`utf-8`) or in UTF-16 code units (`utf-16`).
- **Hover**: Information an editor shows when the pointer rests on code.
- **Go to definition**: Moving to the declaration of the name under the cursor.
- **Session**: Everything between `typchkSessionBegin()` and
  `typchkSessionEnd()`.
- **Project root**: The folder that holds a `kirby.project.toml`.
- **Library file**: A file of a project's `libs` list. It declares things and
  has no `main`.
- **File source**: What the checker reads files through, so the server can give
  it the text in the editor instead of the file on the disk.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[What is built]: #what-is-built
[What Kirby has today]: #what-kirby-has-today
[Questions]: #questions
[Outcome]: #outcome
[Related Proposals]: #related-proposals
[Appendix A]: #appendix-a--reproducing-the-claims
[Appendix B]: #appendix-b--measurements
[Part 1]: #part-1-messages-in-and-out
[Part 2]: #part-2-documents
[Part 3]: #part-3-diagnostics
[Part 4]: #part-4-hover-and-go-to-definition
[Part 5]: #part-5-the-vs-code-extension
[Part 6]: #part-6-testing
[Part 7]: #part-7-suggested-order

<!-- Questions -->

[Q-json]: #q-which-json-library
[Q-encoding]: #q-which-position-encoding-does-the-server-use
[Q-parse-errors]: #q-what-does-the-server-show-while-the-file-does-not-parse
[Q-native-hover]: #q-where-do-hovers-for-natives-come-from
[Q-stdlib-definition]: #q-where-does-go-to-definition-go-for-a-stdlib-declaration

<!-- Related proposals -->

[Error Recovery Proposal]: ../error-recovery/PROPOSAL.md
[Code Navigation Proposal]: ../code-navigation/PROPOSAL.md
[Completion Proposal]: ../completion/PROPOSAL.md
[Type Info Proposal]: ../type-info/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Macros Proposal]: ../macros/PROPOSAL.md
[Embedded Library Proposal]: ../embedded-library/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md
[Debugger Proposal]: ../debugger/PROPOSAL.md
[Modules Proposal]: ../modules/PROPOSAL.md
[Projects Proposal]: ../projects/PROPOSAL.md
[Formatter Proposal]: ../formatter/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md

<!-- Other proposals' questions -->

[Q-partial]: ../type-info/PROPOSAL.md#q-does-the-checker-keep-going-past-a-parse-error
[Q-units]: ../type-info/PROPOSAL.md#q-how-does-a-place-say-which-file-it-is-in
[Q-adapter]: ../debugger/PROPOSAL.md#q-where-does-the-debug-adapter-protocol-live
[Q-debounce]: #q-when-does-the-server-check-after-an-edit
[Q-recheck]: #q-which-documents-are-checked-again-after-an-edit
[Q-root]: ../projects/PROPOSAL.md#q-how-is-the-project-root-found

<!-- Outside references -->

[debounce-clangd]: https://github.com/llvm/llvm-project/blob/05e51c98/clang-tools-extra/clangd/TUScheduler.cpp#L1506-L1523
[debounce-gopls]: https://github.com/golang/tools/blob/28ded13a/gopls/internal/server/diagnostics.go#L225
[debounce-sourcekit]: https://github.com/swiftlang/sourcekit-lsp/blob/ec580f05/Sources/SwiftLanguageService/SwiftLanguageService.swift#L682
[debounce-pyright]: https://github.com/microsoft/pyright/blob/c952004f/packages/pyright-internal/src/analyzer/service.ts#L607
[debounce-vscode]: https://github.com/microsoft/vscode/blob/a604a259/extensions/typescript-language-features/src/tsServer/bufferSyncSupport.ts#L784

[read-clangd]: https://github.com/llvm/llvm-project/blob/64c41754/clang-tools-extra/clangd/TUScheduler.cpp#L825-L828
[read-rust-analyzer]: https://github.com/rust-lang/rust-analyzer/blob/f7b00e72/lib/lsp-server/src/stdio.rs#L32-L50
[read-gopls]: https://github.com/golang/tools/blob/28ded13a/internal/jsonrpc2/conn.go#L199-L207
[read-sourcekit]: https://github.com/swiftlang/swift-tools-protocols/blob/43cb31f7/Sources/LanguageServerProtocolTransport/JSONRPCConnection.swift#L327-L330
[read-node]: https://github.com/microsoft/vscode-languageserver-node/blob/8c3cad4a/jsonrpc/src/common/messageReader.ts#L214-L218

[LSP 3.17]: https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/
[lsp-types Position]: https://hackage-origin.haskell.org/package/lsp-types-2.1.0.0/docs/src/Language.LSP.Protocol.Internal.Types.Position.html

## Appendix A — Reproducing the claims

On a clean build at `from_commit` (`just build`), with the commands run in the
kirbylang folder:

**Source errors go through one place, and nothing else writes them.**

```shell
grep -ln 'sourceErrorAt\|sourceErrorWithout' src/*.c
# compiler.c parser.c source_error.c top_level.c typecheck.c
grep -n 'printErrorPosition\|appendErrorPosition' src/*.c
# error_position.c, source_error.c, and vm.c, which is the runtime error trace
# and not a compile error
grep -n 'fprintf(stderr' src/parser.c src/typecheck.c src/compiler.c \
  src/types.c src/definite_assignment.c src/resolved_impl_targets.c \
  src/top_level.c src/namespaces.c
# every line is an out of memory message
```

**The front end never writes to stdout.**

```shell
grep -n '\bprintf(\|puts(\|putchar(\|fprintf(stdout' src/parser.c \
  src/typecheck.c src/compiler.c src/scanner.c src/types.c \
  src/definite_assignment.c src/ast.c src/lexer.c src/token_stream.c \
  src/native_signatures.c src/resolved_impl_targets.c \
  src/top_level.c src/source_error.c src/namespaces.c
# nothing
```

**A parse error hides type errors, and the parser recovers per statement.**

```shell
printf 'let x: i64 = "one";\nlet y = ;\nlet z: bool = 3;\n' > /tmp/p.krb
./build/krb run /tmp/p.krb   # only the parse error on line 2
printf 'let a = ;\nlet b = 1;\nlet c = ;\n' > /tmp/q.krb
./build/krb run /tmp/q.krb   # errors on lines 1 and 3
```

**The extension.**

```shell
grep -n 'LanguageClient\|"lsp"' vsc/src/extension.ts
ls vsc/hovers | wc -l        # 91
```

**The server's files, and the tests.**

```shell
sed -n '/set(KIRBY_LSP_SOURCES/,/)/p' CMakeLists.txt
ls tests/lsp/*.jsonl | wc -l   # 46
```

## Appendix B — Measurements

One machine, so this shows the order of size and is not a benchmark. The table
was measured at commit `b41332d`, before the server existed. It measures the
front end alone, so it does not include reading files or the project's
libraries.

A throwaway C program, linked against `build/libkirby_core.a` and
`build/libkirby_runtime.a` with `build/generated/stdlib.c`, ran a whole session
in a loop:

```c
for (int i = 0; i < iters; i++) {
  typchkSessionBegin();
  bool okStd = check(KIRBY_STDLIB); // parse, typchkCheckProgram, compile
  bool ok = check(src);             // the same, then astFreeAll()
  compilerSessionEnd();
  typchkSessionEnd();
}
```

`check` is `compileSource` from `src/main.c` with the compiled unit freed at
the end.

| File                                                         | Size    | Runs  | Same result every run | Peak memory      | Time per run |
| ------------------------------------------------------------ | ------- | ----- | --------------------- | ---------------- | ------------ |
| `examples/fizzbuzz.krb`                                      | small   | 2,000 | yes                   | 2,388 KB from run 100 on | —     |
| `tests/run/generics/generic_function_identity.krb`           | small   | 2,000 | yes                   | 2,348 KB from run 100 on | —     |
| `tests/run/native_functions/native_fns.krb`                  | 3,191 B | 1,000 | yes                   | —                | 0.56 ms      |
| `tests/run/types/impl_target_name_survives_arena_growth.krb` | 2,791 B | 1,000 | yes                   | —                | 0.58 ms      |

Peak memory is the process's maximum resident size, read with `getrusage`
after run 1, run 100, and the last run. It rose by about 130 KB between run 1
and run 100 and not at all after that. The largest `.krb` file in the tests is
5,335 bytes, so these are the sizes Kirby programs have today. The check was
not run under AddressSanitizer.

The server checks every open document after each change ([Part 3]), so the time
per change grows with the number of open documents. On one machine, one change
took about 3 ms with one document open, about 16 ms with five, and about 67 ms
with twenty. Waiting for a pause in typing ([Q-debounce]) would mean a
burst of changes pays this once.
