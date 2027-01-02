---
status: Draft
category: epic
created: 2026-12-30
from_commit: 0db4d9c4
---

# Proposal: Dependencies

This proposal lets a project use the modules of another project. A project names
the projects it depends on in `kirby.project.toml`, and `krb` finds them.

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

A Kirby project can only use its own files and the standard library. Sharing code
between two projects means copying it.

The [Modules Proposal] names a module by its project first, such as
`logger::format`. That leaves room for `logger` to be another project, but not a
way to say where it is.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- Naming the projects a project depends on.
- Using a project from a folder on the same machine, and from a git repository.
- Building the same code on every machine.

The following is intentionally left out of scope for this proposal:

- **A registry,** a central site that projects are published to and searched on.
  [Q-sources] leaves room for one.
- **Dependencies without their source.** That is the [Compiled Modules Proposal],
  and waits for monomorphization.
- **Dependencies written in C.**
- **Running code when a project is fetched or built.** There are no install
  scripts. Go has the same rule, for security ([Go supply chain]).

### What it looks like

```toml
# kirby.project.toml
name = "shop"

[dependencies]
logger = { path = "../logger" }
money = { git = "https://example.com/money.git", tag = "v1.2.0" }
```

```kirby
// src/cart.krb
use logger::Logger;
use money::format;
```

The key, `logger`, has to be the `name` in that project's own `kirby.project.toml`.
The first part of a `use` path is then always a project's real name.

### Rules

- **Only listed projects can be used.** If `shop` uses `logger`, and `logger` uses
  `colors`, then `use colors::red;` in `shop` is an error until `shop` lists
  `colors` too. Otherwise a change inside `logger` could break `shop`.
- **Only `pub` names are visible,** as between any two modules.
- **A dependency's `bin` and `examples` are not used.** Only its
  `src` is, all of it, as for the program's own project ([Modules: Q-loaded][Q-loaded]).
- **Projects can't depend on each other in a circle.** Rust has the same rule: a
  cycle between two crates is `error: cyclic package dependency` (run with cargo). The
  error shows the whole chain, as Go and Cargo do.
  Modules inside one project can use each other ([Modules: Q-cycles][Q-cycles]).
- **The orphan rule keeps impls from clashing.** Two dependencies can never
  implement the same trait for the same type ([Modules: Q-coherence][Q-coherence]).
- **A program holds one version of each project** ([Q-versions]).

### Implementation Plan

#### Part 1: Dependencies in a folder

<!-- [Part 1]: #part-1-dependencies-in-a-folder -->

Read `[dependencies]`, and find each project by its `path`, which starts from the
folder of the project file it is written in. When a `use` path starts with a listed
name, look for the module in that project's `src`.

This needs no network, no versions and no new command, and it exercises every rule
above. It is useful alone, for several projects in one repository.

Errors to report: a folder that is missing or has no project file, a key that
differs from the project's `name`, a cycle, and two different folders for one name.

#### Part 2: Dependencies from git

<!-- [Part 2]: #part-2-dependencies-from-git -->

`git` with a `tag` or a `rev` (a commit). `krb fetch` downloads what is missing to
a cache folder shared by all projects ([Q-cache]). Other commands never use the
network. They stop with `Run 'krb fetch'.` when something is missing.

#### Part 3: The lock file

<!-- [Part 3]: #part-3-the-lock-file -->

A tag can be moved to another commit. `krb fetch` writes `kirby.lock`, with the
exact commit of every project, also the ones that dependencies bring in. Later
fetches use those commits. Cargo's lock file does this for git dependencies
([Cargo.lock]).

`krb fetch --update logger` reads the tag again and rewrites the entry.

#### Part 4: Commands that edit the list

<!-- [Part 4]: #part-4-commands-that-edit-the-list -->

`krb add` and `krb remove`. Only a convenience. The project file can be edited by
hand from Part 1 on.

## Impacts

### Existing Syntax Or Behavior

- **No language change.** `use` comes from the [Modules Proposal].
- `kirby.project.toml` gets a `[dependencies]` table.

### Related Proposals

- [Modules Proposal]: closed. Needed first, and built.
- [Project Visibility Proposal]: matters more once other projects can be used. Not needed by
  this proposal, but a project can't hide a shared helper from the projects that use it until
  it is built.
- [Re-Exports Proposal]: closed. Errors show where a type is declared. For a type of another
  project, Rust shows the shortest public path instead, as the declared one may go through
  a module that the reader can't use. To be decided here.
- [Projects Proposal]: the project file, and how the root is found.
- [Generic Types Proposal]: monomorphization is not needed, because dependencies
  are compiled from source.
- [Tooling Data Proposal]: closed. A path relative to the project root needs the
  project's name in front once a program has files from several.
- [Testing Proposal]: a dependency used only by tests is not covered here.

### Testing Plan

#### E2E Tests

Each runs in its own folder under `tests/fixtures/dependencies/`. Git tests use a
repository made in a temporary folder, so no test needs the network.

##### NEW: use_a_project_in_a_folder

`shop` depends on `logger` by `path`, and calls a `pub` function of it.

###### Expected Outcome

Runs, and prints what `logger` returns.

##### NEW: other tests

| Test                                         | Expected outcome                              |
| -------------------------------------------- | --------------------------------------------- |
| `use_a_project_that_is_not_listed_error`     | Says to add it to `[dependencies]`            |
| `use_a_dependency_of_a_dependency_error`     | The same error                                |
| `use_a_private_name_of_a_project_error`      | The private name error of modules             |
| `missing_folder_error`                       | Names the folder and the line                 |
| `name_differs_from_the_key_error`            | Shows both names                              |
| `projects_in_a_circle_error`                 | Shows the circle                              |
| `one_project_in_two_versions_error`          | Shows who asks for each version               |
| `two_projects_share_a_dependency`            | Runs. It is loaded once                       |
| `generic_struct_from_a_project`              | Runs with a type of the program               |
| `impl_for_a_type_of_another_project_error`   | The orphan rule error                         |
| `missing_git_project_error`                  | Says to run `krb fetch`                       |
| `moved_tag_keeps_the_locked_commit`          | The old commit is used                        |
| `build_a_program_with_a_dependency`          | The built program runs without the folder     |

## Questions

Everything here is a first draft, and nothing below is decided.

### **Q:** Where can a dependency come from?

<!-- [Q-sources]: #q-where-can-a-dependency-come-from -->

**Status:** Open

- **(a) A folder and git** (proposed). Git needs no server of ours. Go has no
  registry to upload to either ([Go supply chain]).
- **(b) A folder only.** Much less to build. People would clone by hand, or use git
  submodules.
- **(c) A registry too,** with `money = "1.2.0"`. The nicest to use, but someone has
  to run and moderate it. The text form stays free, so it can be added later.

### **Q:** What if two projects want different versions of a third?

<!-- [Q-versions]: #q-what-if-two-projects-want-different-versions-of-a-third -->

**Status:** Open

- **(a) An error** (proposed first). The program's own `[dependencies]` can list the
  project to choose one version for everybody.
- **(b) Take the newest of the versions asked for.** Go does this ([Go versions]).
  It needs versions that can be ordered, and a promise that newer ones stay
  compatible. (a) can become this later without breaking a program that works.
- **(c) Load both.** Cargo does this when the versions are not compatible. The same
  struct from each is then two different types, which gives confusing errors
  ([Cargo resolver]). `logger::Logger` would also mean two things, and Kirby's full
  names have no place for a version.

### **Q:** Is a lock file needed?

<!-- [Q-lock]: #q-is-a-lock-file-needed -->

**Status:** Open

- **(a) Yes** (proposed), as a separate `kirby.lock` that is committed.
- **(b) No, accept only `rev`.** A commit never changes, so nothing has to be
  locked. The project file is harder to read, and there is one file fewer.

Go needs no lock file to choose versions, but still keeps hashes in `go.sum` to
check that the contents have not changed.

### **Q:** Where are fetched projects kept?

<!-- [Q-cache]: #q-where-are-fetched-projects-kept -->

**Status:** Open

- **(a) One cache folder for the user** (proposed): `$XDG_CACHE_HOME/kirby`, else
  the user's cache folder. The language server already keeps its copy of the
  standard library there.
- **(b) A folder inside the project.** Easy to look at, and it can be committed. Each
  project holds its own copy.

### **Q:** How does `krb` talk to git?

<!-- [Q-git]: #q-how-does-krb-talk-to-git -->

**Status:** Open

- **(a) Run the `git` command** (proposed). Private repositories work with the
  user's own set-up. `git` has to be installed.
- **(b) Link a git library.** No `git` needed, and one large C dependency more.

The URL and tag come from a project file, which may be someone else's. They have to
be passed so that they can never be read as options of `git` or by a shell.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Project**: A folder with a `kirby.project.toml`.
- **Dependency**: A project whose modules another project uses.
- **Lock file**: A file that `krb` writes, with the exact commit of each dependency.
- **Orphan rule**: The rule that decides which project may write an impl.
- **Registry**: A central site that projects are published to.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Part 1]: #part-1-dependencies-in-a-folder
[Part 2]: #part-2-dependencies-from-git
[Part 3]: #part-3-the-lock-file
[Part 4]: #part-4-commands-that-edit-the-list

<!-- Questions -->

[Q-sources]: #q-where-can-a-dependency-come-from
[Q-versions]: #q-what-if-two-projects-want-different-versions-of-a-third
[Q-lock]: #q-is-a-lock-file-needed
[Q-cache]: #q-where-are-fetched-projects-kept
[Q-git]: #q-how-does-krb-talk-to-git

<!-- Related proposals -->

[Modules Proposal]: ../modules/PROPOSAL.md
[Compiled Modules Proposal]: ../compiled-modules/PROPOSAL.md
[Re-Exports Proposal]: ../re-exports/PROPOSAL.md
[Project Visibility Proposal]: ../project-visibility/PROPOSAL.md
[Projects Proposal]: ../projects/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Tooling Data Proposal]: ../tooling-support-data/PROPOSAL.md
[Testing Proposal]: ../testing/PROPOSAL.md
[Q-cycles]: ../modules/PROPOSAL.md#q-may-two-modules-use-each-other
[Q-loaded]: ../modules/PROPOSAL.md#q-are-files-that-no-use-line-leads-to-loaded
[Q-coherence]: ../modules/PROPOSAL.md#q-what-is-the-coherence-rule-across-modules

<!-- External -->

[Cargo.lock]: https://doc.rust-lang.org/cargo/guide/cargo-toml-vs-cargo-lock.html
[Cargo resolver]: https://doc.rust-lang.org/cargo/reference/resolver.html
[Go versions]: https://research.swtch.com/vgo-mvs
[Go supply chain]: https://go.dev/blog/supply-chain
