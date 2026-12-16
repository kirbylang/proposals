---
status: Draft
category: feature
created: 2026-10-24
from_commit: d9279e4
---

# Proposal: Error Handling with Result

This proposal gives Kirby programs a way to deal with failure without stopping. Today every error ends the program. This proposal uses `Result[T, E]`, an enum that is either `Ok(value)` or `Err(error)`, for operations that can fail because of something outside the program, such as text that is not a number or a file that is not there. It adds a `?` operator that passes an error up to the caller in one character. The enum itself is sketched in the [Enums Proposal]. This proposal is about how it is used.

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

A failure in Kirby stops the program. Each of these was verified against a build of `from_commit`:

```kirby
@println(@parse_int("12x"));
// function @parse_int expects argument 1 to be a whole number but got "12x".
// [line 1] in script          (exit code 70)

@println(@read_file_to_string("/nonexistent"));
// File does not exist: '/nonexistent'   (exit code 70)

@println(@getenv("NOPE_NOT_SET"));
// Environment variable not found: 'NOPE_NOT_SET'   (exit code 70)
```

In C each of these natives reports the error and exits, the same way `strSliceNative` does:

```c
runtimeError(vm, "function @str_slice expects argument 2 to be less than or "
                 "equal to argument 3.");
exit(EXIT_CODE_RUNTIME_ERR);
```

There is nothing a program can do to ask "is this a number?" first, except to check every character itself. A parser or a program that reads user input can not report "line 3: expected a comma" and carry on. `@panic(message)` and `@assert(condition, message)` are the only error tools, and both stop the program.

A program can build its own result with a struct. This works today:

```kirby
struct R { pub var ok: bool; pub var value: string; pub var error: string; }
fun f(): R { R { ok: false, value: "", error: "bad" } }
@println(f().error);
```

It needs a new struct for each value type, and nothing makes the caller look at `ok` before reading `value`. `Result[T, E]` is sketched in [Issue #39] and in the [Enums Proposal] (Part C, with `Ok` and `Err` as variants) and named by the [Generic Types Proposal] (10.9). No proposal says which natives return one, how an error travels up through several calls, or what the error is.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A rule for which failures are a `Result` and which stop the program
- Which natives return a `Result` or an `Option`
- A sibling that returns a `Result` or an `Option` for each function that stops the program on a bad position, a bad number or an empty list (Part E)
- A `?` operator that returns an `Err` to the caller early
- What the error type is for natives and for user code

The following is intentionally left out of scope for this proposal:

- Defining `Result`, `Option` and enum syntax. See the [Enums Proposal].
- Generic type syntax. See the [Generic Types Proposal].
- Exceptions: a `throw` and a `catch` that cross function calls without the signature showing it
- Recovering from `@panic`, `@assert`, array bounds errors, integer overflow and stack overflow
- Stack traces for errors
- Converting one error type to another, beyond what [Q-try-mismatch] decides

### Part A: One rule for what is a `Result`

A failure should be a `Result` when the program can not know in advance that it will happen, because it depends on the outside world: text typed by a user, the contents of a file, whether a file exists, a variable in the environment, bytes that must be valid text. A failure should stop the program when it is a mistake in the program itself: a position past the end of a string, an index outside an array, an integer that overflows, a failed `@assert`.

This is the rule Rust uses, and it keeps `Result` out of every array read.

Update (2026-12-13): "a mistake in the program" is not by itself a reason to give a program no way to ask first. A position can come from a user and a number can come from a file, so the program can not always know in advance. Rust offers both forms for each of these: `v[i]` and `v.get(i)`, `a + b` and `a.checked_add(b)`, `x as u8` and `u8::try_from(x)`. So there are two tiers:

- A failure that depends on the outside world changes the function in place to return a `Result` or an `Option` (Part B).
- A failure that is a mistake in the program keeps its function, which stops the program, and gets a sibling that does not stop (Part E). `@assert`, `@panic` and `@exit` have no sibling, because stopping is their job.

The names follow what the sibling returns. A sibling that returns a `Result` starts with `try_`, as Rust's `try_from` does. A sibling that returns an `Option` has a plain name: `get`, `first`, `last`, `pop`, `index_of`.

### Part B: Natives that can fail

Under the rule, these natives change. Signatures are written in the style of `src/native_signatures.c`:

| Native                              | Today                          | Proposed                                       |
| ----------------------------------- | ------------------------------ | ---------------------------------------------- |
| `@parse_int`                        | `fun (string) => i64`          | `fun (string) => Result[i64, string]`          |
| `@parse_float`                      | `fun (string) => f64`          | `fun (string) => Result[f64, string]`          |
| `@read_file_to_string`              | `fun (string) => string`       | `fun (string) => Result[string, string]`       |
| `@write_string_to_file`             | `fun (string, string) => unit` | `fun (string, string) => Result[unit, string]` |
| `@getenv`                           | `fun (string) => string`       | `fun (string) => Option[string]`               |
| `@setenv`                           | `fun (string, string) => unit` | `fun (string, string) => Result[unit, string]` |
| `@str_index_of`                     | `fun (string, string) => i64`  | `fun (string, string) => Option[i64]`          |
| `@list_index_of`                    | `fun ([T], T) => i64`          | `fun ([T], T) => Option[i64]`                  |
| `@list_pop`                         | `fun ([T]) => T`               | `fun ([T]) => Option[T]`                       |
| `@str_from_bytes`, `@str_from_code` | see the [Strings Proposal]     | `Result[string, string]`                       |

- `Err` holds the message the native prints today, so no information is lost. What type that is, for natives and for user code, is [Q-error-type]. This table assumes `string`. `@parse_int("12x")` gives `Err("expected a whole number but got \"12x\"")`.
- `@getenv` returns an `Option` because a missing variable is a normal answer and not an error.
- `@argv`, `@prompt` and `@stdin` are already waiting for `Option[T]` (`docs/TYPES.md`) and are covered by the [Enums Proposal]. An input that is too long is [Q-input-limit].
- `@str_index_of`, `@list_index_of` and the `index_of` method on lists return `Option[i64]`. They return `-1` for no match today, which is a number that nothing makes a program check. Run on `8fcbf73d`, `v[v.index_of(99) + 1]` on `[10, 20, 30]` prints `10` and no error, because `-1 + 1` is a valid position. `-1` also reaches `slice` and `remove`, which stop the program with a message about `-1`. Nothing in the repository's tests, examples or book uses the result as anything but a printed value, and `contains` is the only caller (`self.index_of(item) >= 0`, which becomes `is_some()`). `list.find` already returns an `Option[T]`. A prototype of `@str_index_of` returning an `Option[i64]` cost about 25 to 40 ns more per call in 2,000,000 calls on a release build, which was about 0.07s in a loop that took 0.2s, and about 0.03s of that is the name lookup that [Q-option-home] already plans to remove.
- `@list_pop` and the `pop` method return `Option[T]`, as Rust's `Vec::pop` does. An empty list is a normal state for a program that uses a list as a stack, and it stops the program today (`Cannot pop empty list.`).

How this change reaches existing programs is [Q-native-migration].

Update (2026-12-14): all nine natives in the table above are built, with the signatures shown, and so are the `pop` and `index_of` list methods. `Err` holds `string` text built in one C function (`resultErr` in `src/native.c`), so changing the error type later is one place. The text is `expected a whole number but got "12x"` for the parse natives, and `cannot read 'path': No such file or directory`, `cannot write 'path': ...` and `cannot set environment variable 'NAME': Invalid argument` for the others, with the reason from the operating system. Three things beyond the table: reading a folder, or a file of 2 GB or more, is an `Err`; `@write_string_to_file` now closes the file and reports a failed write or close, where it never closed it; and `@read_file_to_string` allocates through the collector's allocator, where it used `malloc`. A call to `@str_index_of` or `@list_index_of` through a generic native used as a value, such as `let find = @list_index_of;`, has no single type (`typchkInferVariable`), so `@println(find(xs, 1))` prints `Option::Some` and not `Some(1)`. Give the result a type, as in `let found: Option[i64] = find(xs, 1);`.

### Part C: The `?` operator

`?` after an expression of type `Result[T, E]` gives the `T` when it is `Ok`, and returns the `Err` from the function it is in when it is not:

```kirby
fun read_number(path: string): Result[i64, string] {
  let text = @read_file_to_string(path)?;
  let number = @parse_int(@str_trim(text))?;

  Ok(number * 2)
}
```

This means the same as:

```kirby
fun read_number(path: string): Result[i64, string] {
  let text = match (@read_file_to_string(path)) {
    Ok(value) => value,
    Err(error) => return Err(error),
  };
  ...
}
```

- The function that contains `?` must return a `Result` with the same error type `E` ([Q-try-mismatch]). Anything else is a compile error that names both types.
- `?` has the same precedence as a call or a property read, so `a.b()?.c()?` reads left to right.
- In a lambda, `?` returns from the lambda.
- The scanner today makes a lone `?` an error token (`case '?'` in `src/scanner.c` returns `TOKEN_ERROR` unless a second `?` follows). `??` is the nullish operator and stays as it is. Two `?` in a row always read as `??`, so `f()??` needs a space to try twice.
- `?` at the top level of a script, outside any function, is [Q-try-top-level].
- Whether `?` also works on `Option` is [Q-try-option]. Whether it is a postfix `?` or a `try` word is [Q-try-syntax].
- The samples write `Ok(value)` and `Err(error)` without the enum name for readability. A pattern always writes the name ([Q-bare-variants] is answered). The [Enums Proposal] writes a variant in full, as `Result::Ok(value)` ([Q-variant-access]), and whether patterns can drop the enum name is [Q-bare-variants].

### Part D: Taking a `Result` apart

`match` ([Pattern Matching Proposal]) is the main way. A few methods that do not need a pattern should be offered once enums and generic methods allow them:

- `isOk()`, `isErr()`
- `unwrapOr(default)`, which gives the `default` for an `Err`
- `unwrap()`, which stops the program with the error text for an `Err`

As built ([PR #279]), checked on `c7a95039`: the methods are written in snake case, as `is_ok`, `is_err`, `unwrap` and `unwrap_err`. `unwrap` stops with `Trying to unwrap Result::Err`, not with the error text. `unwrap_or` is not built on `Result`, and `Result` has no `Display` or `Eq` impl, so it can't be printed or compared with `==`. `Option` has `unwrap_or`.

Update (2026-12-14): built. `Result` has `expect`, `expect_err`, `unwrap_or`, `unwrap_or_else`, `map` and `map_err`, and implements `Display` and `Eq`. `E` has to implement `Display` (`enum Result[T, E: Display]`), so `unwrap` and `expect` can print the error: `Trying to unwrap Result::Err: expected a whole number but got "12x"`. An inherent `impl` on a generic enum takes its bounds from the enum, so `E: Display` can't be asked of only some methods.

Update (2026-12-13): `Result` also gets `expect(message)`, which stops with `message` for an `Err`, as `Option` has. It is how a call site that used to stop the program keeps doing so, and a test can say why the call should not fail: `@parse_int(text).expect("the quantity is a whole number")`. `unwrap()` is the shorter form for a script that does not care. `expect_err(message)` is its pair for an `Ok`.

`unwrap()` is how a script that does not care about failure can still use the new signatures in one word. The exact spelling depends on how generic `impl` blocks are written in the [Generic Types Proposal].

### Part E: Functions that stop the program, and their siblings

Each of these stops the program today. Each was run on `8fcbf73d`, and each message is the one the stopping function prints:

| Stops the program today                              | Message                                                            |
| ---------------------------------------------------- | ------------------------------------------------------------------ |
| `v[10]` on a list of 3                               | `Array index out of bounds.`                                       |
| `v.remove(i)`, `v.insert(i, x)` with a bad position  | `index -1 out of bounds. list length: 3`                           |
| `slice` on a list, an array or a string              | `function @str_slice expects argument 3 to be between 0 and 5 but got -1.` |
| `a + 1` past the largest `i64`                       | `Integer overflow: 9223372036854775807 + 1 doesn't fit in i64, ...` |
| `a / 0`, `a % 0`                                     | `function / expects argument 1 to be a non-zero number but got 0.` |
| `@sqrt(-1.0)`                                        | `function @sqrt expects argument 1 to be a non-negative number but got -1.` |
| `@pow(0.0, -1.0)`                                    | `function @pow can't raise 0 to a negative power (-1).`            |

Each keeps its name and its behavior. Each gets a sibling:

| Function                            | Sibling                                                                                   | Returns                                       |
| ----------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------- |
| `v[i]`                              | `v.get(i)`                                                                                | `Option[T]`                                   |
| (none)                              | `v.first()`, `v.last()`                                                                   | `Option[T]`                                   |
| `v.remove(i)`                       | `v.try_remove(i)`                                                                         | `Result[T, string]`                           |
| `v.insert(i, x)`                    | `v.try_insert(i, x)`                                                                      | `Result[unit, string]`                        |
| `slice` on a list or an array       | `try_slice(start, end)`                                                                   | `Result[[T], string]`                         |
| `slice` on a string                 | `try_slice(start, end)`                                                                   | `Result[string, string]`                      |
| `+` `-` `*` `/` `%` on a number kind | `checked_add`, `checked_sub`, `checked_mul`, `checked_div`, `checked_mod` ([Q-checked-names]) | `Option[T]` for that number kind              |
| `@sqrt`, `@pow`                     | `@try_sqrt`, `@try_pow`                                                                   | `Result[f64, string]`                         |

The `Err` holds the message the stopping function would have printed. Calling the stopping function is the same as calling its sibling and then `expect`. A cast `x as u8` that is out of range has the same shape (`u8::try_from(x)`), but it needs a conversion trait that does not exist, so it is left out.

Not given a sibling, because the caller controls the argument and checks it with one comparison: `@rand_between` with the minimum above the maximum, `@str_repeat` with a negative count, and a `@str_replace` result that is too large. This can change if programs turn out to need them.

`"héllo".slice(0, 2)` returns half of the `é` and prints `h�` today (run on `8fcbf73d`). `try_slice` has the same question as `slice`, and it is the [String Encoding Proposal]'s ([Q-boundary]), not this one's.

### Implementation Plan

This plan is preliminary. It names the parts of the code that are expected to change so the size of the work is visible. It depends on enums, generics and pattern matching.

#### Part 1: Natives create a `Result`

- A native in C needs to build an `Ok` or an `Err`. `Option` and `Result` are enums declared in `stdlib.krb` ([Q-option-home]), so C needs a way to build a value of a Kirby declared enum. That way is built for `Option` as `stdlibVariant` in `src/native.c`, which finds the enum by name on its first use and keeps it in `vm.stdlibEnums` as a root of the collector ([Q-option-home]). `resultOk` and `resultErr` build the two `Result` variants the same way. This Part is built.
- Native signatures (`src/native_signatures.c`) are parsed from text such as `fun (string) => i64`. They parse `Result[i64, string]` and `Option[T]` already; `unit/native_signatures.c` checks the nine types.

#### Part 2: Scanner and parser

- A `TOKEN_QUESTION` for a lone `?`, in `src/scanner.c`.
- A postfix rule for it in the parse rule table in `src/parser.c`, next to the other postfix rules, and a new AST node.

#### Part 3: Type checker

- `?` is checked against the type of its operand and the return type of the enclosing function.
- The enclosing function is already tracked for `return`, so the same state gives the expected return type.

#### Part 4: Compiler

- `?` compiles as a hidden temporary, a test of the variant, and a `return` of the `Err` on one path. This is the same shape as a `match` arm in the [Pattern Matching Proposal] (Part 4 of its plan), so it should reuse that work.

#### Part 5: Docs and tooling

- `docs/TYPES.md`, `docs/CHANGELOG.md`, and `?` in the VS Code grammar.
- The `examples/` programs that call the changed natives, including `cat.krb` and `env.krb`.

## Impacts

### Existing Syntax Or Behavior

- The natives in Part B change their result type. A program that uses one directly as a value stops compiling until it handles the `Result`. See [Q-native-migration].
- A lone `?` was a scanner error and becomes an operator. `??` is unchanged.
- Programs that expect a missing file or a bad number to stop the program with exit code 70 will now receive an `Err` and continue.

### Related Proposals

- [Enums Proposal] — defines `Result[T, E]` and `Option[T]`. Natives need a way for C to create them, which is chosen with the first native that returns one ([Q-option-home]) and uses `Option` for `@getenv`. Variant order (`Err` before `Ok` in the sketch) only matters to a program if the enum has numbers ([Q-discriminants]).
- [Never Type Proposal] — Closed. `never` is built. It is the error type of a result that cannot fail, `Result[i64, never]`, and the type of `?` leaving the function. How a `match` on such a result is covered is open, in the Enums proposal ([Q-never-match]). A shorthand `T ! E` for `Result[T, E]` was mentioned by the owner as a possible later addition and is not decided.
- [Generic Types Proposal] — `Result[T, E]` needs generic enums. 10.9 there covers enum types in substitution.
- [Pattern Matching Proposal] — the way to take a `Result` apart, and the model for how `?` compiles.
- [Strings Proposal] — `@str_from_bytes` and `@str_from_code` return a `Result`. The [String Encoding Proposal] ([Q-invalid-input]) asks the same question about reading invalid text.
- [Trait Types Proposal] — an error that any struct can implement is a use of a trait type ([Q-error-type]).
- [Unimplemented Proposal] — `???` and `unwrap()` both stop the program with a message.
- [Top-Level Declarations Proposal] — puts a script's statements in `main`, which `?` at the top level depends on ([Q-try-top-level]).

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The E2E syntax tests should cover all valid and invalid parser/compiler/runtime error cases.

A test is an `.argv` file: the arguments for `krb`, one per line. The program it runs is the file of the same name without `.argv`, written `$file` in the arguments. Language tests go in `tests/run/` and run with `run` and `$file`. See `tests/README.md` in kirbylang.

##### NEW: tests/run/result/parse_int_ok_and_err.krb

```kirby
fun show(r: Result[i64, string]): string {
  match (r) {
    Ok(n) => $"ok {n}",
    Err(e) => $"err {e}",
  }
}

@println(show(@parse_int("42")));
@println(show(@parse_int("12x")));
```

###### Expected Outcome

Prints `ok 42`, then `err` followed by the message for `"12x"`. The program exits with code 0.

##### NEW: tests/run/result/try_operator.krb

```kirby
fun twice(s: string): Result[i64, string] {
  let n = @parse_int(s)?;

  Ok(n * 2)
}
```

The program calls `twice("21")` and `twice("x")` and prints both.

###### Expected Outcome

Prints `Ok(42)` for the first call and an `Err` for the second. Nothing after the failing `?` in `twice` runs.

##### NEW: tests/run/errors/try_operator_outside_result_function.krb

```kirby
fun f(s: string): i64 {
  @parse_int(s)?
}
```

###### Expected Outcome

Does not compile. The error says `?` needs a function that returns a `Result`, and names the function's return type.

##### NEW: tests/run/errors/try_operator_error_type_mismatch.krb

A function returning `Result[i64, string]` uses `?` on a `Result[i64, ParseError]`.

###### Expected Outcome

Does not compile. The error names both error types ([Q-try-mismatch]).

##### NEW: tests/run/result/unwrap_err_stops.krb

A call to `unwrap()` on an `Err`.

###### Expected Outcome

The program stops with exit code 70 and prints the error text.

## Questions

### **Q:** What is the error type?

<!-- [Q-error-type]: #q-what-is-the-error-type -->

**Status:** Open

Natives need a fixed answer, because C code builds the value. User code needs a choice.

Options: (a) `string`. The native error text goes in as it is, and a program can print it. Simple, and a program can not tell kinds of error apart except by comparing text. (b) A user struct for user code and `string` for natives. Natives stay simple and user code can be precise. (c) A built-in `Error` trait with a `message()` method, and `Result[T, Error]` where any struct that implements it can be the error. This needs [Trait Types Proposal]. (d) A built-in `Error` struct with a message and a kind.

(a) for natives and (b) for user code is the smallest start. (c) is the likely end if trait types land. The heading of this question is linked from the [Trait Types Proposal].

### **Q:** Do the natives change in place, or get new names?

<!-- [Q-native-migration]: #q-do-the-natives-change-in-place-or-get-new-names -->

**Status:** Answered

Options: (a) Change the signatures in place. One name per job, and every call site must be updated. The changelog has precedent for this kind of change: `@parse_number` was replaced by `@parse_int` and `@parse_float`, and `@len` by `@str_len` and `@arr_len`. (b) Add new names, such as `@try_parse_int`, and keep the old ones. Nothing breaks, and the language keeps two names for each job, one of which stops the program. (c) Change in place and add `unwrap()` so the old behavior is one word away.

(c) is the recommendation. It takes the break once and gives a short migration.

#### Answer

(c), with `expect` as well as `unwrap` (Part D). A call site that used to stop the program on failure now ends in `unwrap()` or `expect(message)`. In a test, `expect` is used with a message that says why the call should not fail, when that shows what the test is about. A test is written as the code a person would write, not as a call whose result is thrown away. This is for the natives in Part B, which change in place. The functions in Part E keep their names.

### **Q:** Is it `expr?` or `try expr`?

<!-- [Q-try-syntax]: #q-is-it-expr-or-try-expr -->

**Status:** Open

Options: (a) A postfix `?`, as Rust has it. It chains left to right (`a()?.b()?`), and costs one character. (b) A prefix `try` keyword, as Swift and Zig have it. It is easier to see, and a chain needs brackets. (c) No operator, and use `match` every time.

The scanner already treats a lone `?` as an error, so (a) needs no change to what existing programs mean. (b) reserves a word that is a valid variable name today.

### **Q:** Must the error types match?

<!-- [Q-try-mismatch]: #q-must-the-error-types-match -->

**Status:** Open

Options: (a) They must be the same type. Easy to check and to read, and a function that calls two things with different error types must convert one by hand with `match`. (b) The error is converted automatically if the caller's error type can be built from the callee's (Rust's `From`). Convenient, and needs a trait for it and generics.

(a) is the recommendation. It does not stop (b) later.

### **Q:** Does the early return operator work on `Option` too?

<!-- [Q-try-option]: #q-does-the-early-return-operator-work-on-option-too -->

**Status:** Open

`expr?` on an `Option[T]` would give the `T` for `Some` and return `None` from a function that returns an `Option`. Options: (a) Yes. The same character for the same idea. (b) No, `Result` only. Simpler, and `match` or `??` covers `Option`.

`??` would already cover a default for an `Option` ([Q-option-nil] in the [Enums Proposal]). (a) is the recommendation.

### **Q:** What does the early return operator do at the top level of a script?

<!-- [Q-try-top-level]: #q-what-does-the-early-return-operator-do-at-the-top-level-of-a-script -->

**Status:** Open

A script's statements are not in a function that returns a `Result`. Options: (a) A compile error, as in Part C. (b) The script ends with the error text and exit code 70, the same as an uncaught failure does today. (c) Same as (b), but only in a `main` function, which is where a script's statements now live ([Top-Level Declarations Proposal]).

(b) matches what failures do today, and makes a short script easy to write. (a) is the safest start.

### **Q:** What do `@stdin` and `@prompt` do when the input is too long?

<!-- [Q-input-limit]: #q-what-do-stdin-and-prompt-do-when-the-input-is-too-long -->

**Status:** Open

Both read at most `MAX_INPUT_BYTES`. Past that, `@stdin` prints `stdin() exceeded maximum length.` and `@prompt` prints `input() exceeded maximum length.` and stops the program (checked in `src/native.c`). The input comes from outside the program, so Part A puts it in Part B. But `@prompt` already returns an `Option[string]` for end of input, and a `Result[Option[string], string]` is awkward to write for a case this rare. Options: (a) `@stdin(): Result[string, string]` and `@prompt(message): Result[Option[string], string]`. Every reader unwraps. (b) Keep both as they are, and add `@try_stdin` and `@try_prompt` that return the `Result`, as Part E does. (c) Leave them. A limit that big is a resource limit and not a result of the program's logic.

(b) is the recommendation. The common call stays short.

### **Q:** What are the number operator siblings called?

<!-- [Q-checked-names]: #q-what-are-the-number-operator-siblings-called -->

**Status:** Open

Part A names a sibling by what it returns: `try_` for a `Result` and a plain name for an `Option`. A number operator sibling returns an `Option` (the only failure is "no answer"), so it has a plain name. Options: (a) `checked_add`, as Rust has it. (b) `add_checked`, which sorts next to `add`. (c) Return a `Result` and call it `try_add`, so the message says which operation overflowed.

(a) is the recommendation. A reader coming from Rust knows it.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Result**: An enum with two variants: `Ok(value)` for success and `Err(error)` for failure.
- **Option**: An enum with two variants: `Some(value)` and `None`.
- **Early return**: Leaving a function before its last statement with a value.
- **Native function**: A function written in C and built into the language. Its name starts with `@`.
- **Panic**: Stopping the program with a message because of a mistake in the program.

## Link References

<!-- Link references are preferred for all types of links -->

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Enums Proposal]: ../enums/PROPOSAL.md
[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Pattern Matching Proposal]: ../pattern-matching/PROPOSAL.md
[Strings Proposal]: ../strings/PROPOSAL.md
[String Encoding Proposal]: ../string-encoding/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Unimplemented Proposal]: ../unimplemented/PROPOSAL.md
[Never Type Proposal]: ../never-type/PROPOSAL.md
[Top-Level Declarations Proposal]: ../top-level-declarations/PROPOSAL.md

<!-- Other proposals' questions -->

[Q-variant-access]: ../enums/PROPOSAL.md#q-how-is-a-variant-written-and-what-else-shares-its-name
[Q-bare-variants]: ../pattern-matching/PROPOSAL.md#q-are-variant-names-written-in-full-in-patterns
[Q-option-home]: ../enums/PROPOSAL.md#q-where-do-option-and-result-live
[Q-option-nil]: ../enums/PROPOSAL.md#q-how-does-optiont-relate-to-nil
[Q-discriminants]: ../enums/PROPOSAL.md#q-can-a-program-see-or-set-the-number-of-a-variant
[Q-invalid-input]: ../string-encoding/PROPOSAL.md#q-where-is-invalid-utf-8-rejected-and-how

<!-- External -->

[PR #279]: https://github.com/kirbylang/kirbylang/pull/279

[Issue #39]: https://github.com/kirbylang/kirbylang/issues/39

<!-- Questions -->

[Q-error-type]: #q-what-is-the-error-type
[Q-native-migration]: #q-do-the-natives-change-in-place-or-get-new-names
[Q-input-limit]: #q-what-do-stdin-and-prompt-do-when-the-input-is-too-long
[Q-checked-names]: #q-what-are-the-number-operator-siblings-called
[Q-boundary]: ../string-encoding/PROPOSAL.md#q-should-a-position-inside-a-character-be-an-error-or-round-to-the-nearest-start
[Q-try-syntax]: #q-is-it-expr-or-try-expr
[Q-try-mismatch]: #q-must-the-error-types-match
[Q-try-option]: #q-does-the-early-return-operator-work-on-option-too
[Q-try-top-level]: #q-what-does-the-early-return-operator-do-at-the-top-level-of-a-script
