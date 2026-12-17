---
status: Draft
category: feature
created: 2026-12-05
from_commit: ee4518c2
---

# Proposal: Generic Trait Methods

A method in an `impl` block can have its own type parameters today. A method signature in a `trait` block can not. This proposal is only about the trait side. This proposal lets a trait declare generic methods, checks an impl's method against them, and says how a call through a bound finds the type arguments.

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

A trait can not declare a method that has type parameters. Every example below was run against a build of `from_commit`.

```kirby
trait Sorting {
    fun sort[T: Ord](items: [T], direction: SortDirection): unit;
}
// [main.krb:2:13] Error at '[': Expect '(' after function name.
```

The message is the parser's. `functionTail` in `src/parser.c` reads `(` straight after the name of a trait method, because the trait body loop calls it directly:

```c
consume(p, TOKEN_FUN, "Expect method signature in trait body.");
consumeDeclarationIdentifier(p, "Expect method name.");
Token methodName = p->previous;

AstNode *method =
    functionTail(p, methodName, methodName.line, /*isMethod=*/true,
                 /*isLambda=*/false, BODY_NONE_TRAIT_METHOD);
```

A function and an `impl` method go through `namedFunction`, which reads `parseGenericParamList` first and then calls `functionTail`. So the same signature with a body is fine in an `impl`, and it is fine with bounds that forward to another generic method:

```kirby
enum SortDirection { Asc, Desc }

impl SortDirection {
    pub fun out_of_order[T: Ord](self, a: T, b: T): bool =
        if (self == Self::Asc) a > b else a < b;
}

struct Sorter {}

impl Sorter {
    pub fun sort[T: Ord](self, items: [T], d: SortDirection): unit {
        if (d.out_of_order(items[0], items[1])) { @println("swap"); }
    }
}
```

`Sorter {}.sort([3, 1], SortDirection::Asc)` prints `swap`, and so does `Sorter {}.sort([0.5, 1.5], SortDirection::Desc)`. The first call sorts `i64` and the second `f64`. The type checker infers `T` from the arguments and checks the `Ord` bound at the call.

So the generic method already works. What does not work is writing its signature down in a trait, which means that a generic method can not be promised by a trait, called through a bound, or swapped for another implementation. The example the issue came from is a sorting algorithm: `BubbleSort` and any other sort would implement `Sorting`.

That example's `sort` has no `self`, so it is a static method. A static method can not be called through a bound today (`S.sort(...)` is `Can't call a static method on type parameter 'S'.`), so with that signature the trait would be called as `BubbleSort.sort(...)`. A caller that takes any `S: Sorting` needs `fun sort[T: Ord](self, ...)`. Both forms are covered below.

Two related problems sit next to the parse error:

1. **The impl side compares only the shape of the type.** A method in `impl Trait for X` is compared to the trait's signature with `typesEqual` in `typchkCheckTraitImplMethod` (`src/typecheck.c`). Once traits can have generic methods this comparison has to know which parameters are the method's own.

   ```kirby
   trait Cmp { fun lt(self, a: i64): bool; }
   struct B {}
   impl Cmp for B { fun lt[T](self, a: i64): bool = true; }
   ```

   This is accepted today with no error, because `T` appears nowhere in the signature, so the two types look the same. A generic method that the trait did not ask for is a mismatch, and the impl check should say so.

2. **A generic trait method written in the impl alone reports a confusing mismatch.**

   ```kirby
   trait Sorting { fun sort(items: [i64]): unit; }
   struct B {}
   impl Sorting for B { fun sort[T: Ord](items: [T]): unit { } }
   // Error at 'sort': 'sort' doesn't match trait 'Sorting': expected fun ([i64]) => unit, got fun ([_]) => unit.
   ```

   The `_` stands for a parameter the message can not name.

## Proposed Changes

### Goals and Non Goals

What this proposal covers:

- A trait method signature with type parameters and bounds: `fun sort[T: Ord](items: [T]): unit;`
- Checking an impl's method against it, by position, so names may differ
- Calls through a trait bound (`S: Sorting`) and on a concrete type that implements the trait
- The errors for a wrong parameter count and wrong bounds
- What a generic method means for [Trait Types]

The following is intentionally left out of scope for this proposal:

- Type parameters on the trait itself (`trait Iterator[T]`). See the [Generic Traits Proposal]
- Calling a static trait method through a type parameter (`S.sort(...)`). That is the [Default In Place Proposal]'s question
- Writing type arguments at a call (`x.sort[i64](...)`). Even `id[i64](3)` is not accepted for a function today (`Can't write type arguments on a call.`, followed by where the type parameters come from)
- Making a copy of a generic method per type, which is [Generic Types Proposal] Part 5
- `Ord` for `string`. No `impl Ord for string` exists in `stdlib/stdlib.krb`, so `sort[T: Ord]` can only be called on numbers and `Date` until one does

### Implementation Plan

The parts are in the order they can be built. Each is its own patch.

#### Part 1: Parse the parameters

<!-- [Q1-parse]: #part-1-parse-the-parameters -->

The trait body loop reads the generic parameter list after the method name, using the same `parseGenericParamList` as `namedFunction`, and stores it in the `FunctionNode` fields that `impl` methods already use (`genericParams`, `genericBounds`, `genericIsConst`, `genericParamCount`).

```diff
     consumeDeclarationIdentifier(p, "Expect method name.");
-    Token methodName = p->previous;
-
-    AstNode *method =
-        functionTail(p, methodName, methodName.line, /*isMethod=*/true,
-                     /*isLambda=*/false, BODY_NONE_TRAIT_METHOD);
+    AstNode *method =
+        namedFunction(p, /*isMethod=*/true, BODY_NONE_TRAIT_METHOD);
     methodBuf[methodCount++] = &method->as.function;
```

This already exists as a code path, since `namedFunction` takes a `FunctionBodyKind`.

#### Part 2: The trait keeps the method's parameters

The type checker resolves a trait signature the way it resolves a generic function's signature in `typchkCheckFunctionDecl`: it enters the method's parameters, resolves the parameter and return types, and leaves. The trait's method type is then a function type that has generic parameters, the same kind of type an inherent generic method has.

- A bound on a method parameter must name a trait. `fun f[T: Missing]` reports the same error a function does today.
- Inside the trait there is no body, so nothing else is checked.

#### Part 3: An impl method matches by position

`typchkCheckTraitImplMethod` compares the impl method's type with the trait's. The comparison should:

1. Count first. If the counts differ, report that, instead of comparing types.
2. Rename the impl's parameters to the trait's by position, so `fun sort[U: Ord](items: [U])` matches `fun sort[T: Ord](items: [T])`.
3. Compare the bounds of each pair ([Q-bounds-match]).
4. Compare the rest with `typesEqual`.

```kirby
trait Sorting { fun sort[T: Ord](items: [T]): unit; }

struct Bubble {}
impl Sorting for Bubble {
    fun sort[U: Ord](items: [U]): unit { }
}
```

The errors, in the style of the existing one:

```
'sort' doesn't match trait 'Sorting': it takes 1 type parameter(s), but the trait's method takes 0.
'sort' doesn't match trait 'Sorting': 'U' needs Ord, but the trait's method needs Display.
```

This also fixes the two accepted or confusing cases in the Problem Statement. `fun lt[T](self, a: i64)` against `fun lt(self, a: i64)` is a count mismatch, and `fun sort[T: Ord](items: [T])` against `fun sort(items: [i64])` is a count mismatch too, instead of `got fun ([_]) => unit`.

#### Part 4: Calls

A call looks the method up on a struct, or on a type parameter through its bound, and fills the type arguments from the call's arguments. That is how an inherent generic method is called today, and a non generic trait method already works through a bound (`s.sort([1])` with `S: Sorting` runs). The generic version should need no new lookup, but nothing checks it until Part 2 exists.

```kirby
trait Sorting {
    fun sort[T: Ord](self, items: [T]): unit;
}

fun sort_all[S: Sorting](sorter: S, items: [i64]): unit {
    sorter.sort(items);
}
```

- `sorter.sort(items)` infers `T` as `i64` and checks `i64: Ord`.
- A trait method with no `self` is a static method, and `S.sort(...)` on a type parameter is still `Can't call a static method on type parameter 'S'.` It is called on a concrete type instead, `BubbleSort.sort(...)`.

At run time nothing changes. The VM finds a method by name on the receiver (`OP_INVOKE` in `src/vm.c`), and the compiler stores an impl's method under both its own name and the trait's qualified name (`OP_TRAIT_METHOD` in `src/compiler.c`). The type parameters are erased, so one compiled body serves every `T`. After monomorphization ([Generic Types Proposal] Part 5) a generic method needs a copy per type arguments, and the copy must still be found through the trait's name. That is [Q-mono].

## Impacts

### Existing Syntax Or Behavior

- `fun name[T](...)` in a trait body is a parse error today, so no valid program changes meaning.
- An `impl Trait for X` method that declares a type parameter the trait's method does not have is accepted today when the parameter is unused. It becomes an error. A program that does this has a method that is not what its trait asked for.
- An `impl` whose generic method's types differ from the trait only by the generic parameter keeps failing, with a clearer message.

### Related Proposals

- [Generic Types Proposal] — type parameters on functions and methods, and bounds, are built ([PR #169], [PR #176]). This adds the trait side. Part 5 must copy a generic method of a trait impl per type arguments ([Q-mono]).
- [Generic Traits Proposal] — a trait with its own parameters. A trait could have both `trait Source[T]` and `fun map[U](self, f: fun (T) => U)`, so the substitution of the trait's `T` and the method's `U` must work together. The same goes for an associated type, as in `fun map[U](self, f: fun (Self::Item) => U)` ([Associated Types Proposal]). Its Part 2 stores the trait's parameters, and a method's own parameters go beside them.
- [Trait Types Proposal] — a generic method decides whether a trait can be a type ([Q-trait-types]).
- [Iterator Trait Proposal] — `map`, `filter` and `fold` on an iterator are generic methods.
- [Collection Methods Proposal] — generic methods of lists such as `join` are written in an `impl`, which already works. A trait that declares them needs this.
- [Default In Place Proposal] — `T.default()` is a different gap, a static call on a type parameter.
- [Mut Proposal] — a trait signature such as `fun sort[T: Ord](items: [T], direction: SortDirection): unit;` sorts in place, so `items` would be `mut [T]`, and a trait and its impl have to agree on `mut` and `mut self`.

### Testing Plan

How do we know the implemented proposal works?

#### E2E Tests

The tests are `.argv` files; see `tests/README.md` in kirbylang. They go in `tests/run/generics/`.

##### NEW: tests/run/generics/trait_generic_method.krb

```kirby
enum SortDirection { Asc, Desc }

impl SortDirection {
    pub fun out_of_order[T: Ord](self, a: T, b: T): bool =
        if (self == Self::Asc) a > b else a < b;
}

trait Sorting {
    fun sort[T: Ord](items: [T], direction: SortDirection): unit;
}

struct BubbleSort {}

impl Sorting for BubbleSort {
    fun sort[T: Ord](items: [T], direction: SortDirection): unit {
        for (var end = items.len() - 1; end > 0; end = end - 1) {
            var swapped = false;

            for (var j = 0; j < end; j = j + 1) {
                if (direction.out_of_order(items[j], items[j + 1])) {
                    let tmp = items[j];

                    items[j] = items[j + 1];
                    items[j + 1] = tmp;
                    swapped = true;
                }
            }

            if (!swapped) {
                break;
            }
        }
    }
}

fun main(): unit {
    let ints = [3, 1, 2];
    let floats = [2.5, 0.5, 1.5];
    BubbleSort.sort(ints, SortDirection::Asc);
    BubbleSort.sort(floats, SortDirection::Desc);
    @println(ints);
    @println(floats);
}
```

###### Expected Outcome

Prints `[1, 2, 3]` and `[2.5, 1.5, 0.5]`. One method serves an `[i64]` and an `[f64]`. The trait method is static, as in the original example.

##### NEW: tests/run/generics/trait_generic_method_through_bound.krb

The same trait with `self` on `sort`, called as `sorter.sort(items)` from a function with `S: Sorting`, on an `[i64]` and an `[f64]`.

##### NEW: tests/run/generics/trait_generic_method_renamed_parameter.krb

The impl names the parameter `U` where the trait says `T`. It is accepted.

##### NEW: tests/run/generics/trait_generic_method_count_mismatch.krb

An impl method with no type parameters against a trait method with one, and the reverse (the `lt[T]` case in the Problem Statement). Each reports `it takes N type parameter(s), but the trait's method takes M.`

##### NEW: tests/run/generics/trait_generic_method_bound_mismatch.krb

An impl whose parameter has a different bound, or none, than the trait's. Reports the bound error from Part 3.

##### NEW: tests/run/generics/trait_generic_method_unknown_bound.krb

`fun f[T: Missing](x: T): unit;` in a trait body reports the same error as a function with that bound.

##### NEW: tests/run/generics/trait_generic_method_call_bound_not_met.krb

Calling `sorter.sort(["a", "b"])` through `S: Sorting` reports `string doesn't implement Ord, required by T.`

##### NEW: tests/run/errors/trait_method_generics_missing_bracket.krb

`fun sort[T: Ord(items: [T]): unit;` in a trait body reports `Expect ']' after generic parameters.` The message is the one `parseGenericParamList` gives a function today.

## Outcome

<!-- Appears only once the proposal is no longer Draft. -->

## Questions

### **Q-bounds-match:** Must an impl's bounds equal the trait's?

<!-- [Q-bounds-match]: #q-bounds-match-must-an-impls-bounds-equal-the-traits -->

**Status:** Open

A caller through the trait knows only the trait's bounds. If an impl asked for a stricter bound, a call that the trait allowed would fail inside the impl. If it asked for a looser one, nothing breaks, because every `T` the trait allows is accepted.

Options: (a) The bounds must be the same set. (b) The impl's bounds may be fewer than the trait's. (c) Same as (b), and the checker also allows the impl to drop a bound it does not use.

(a) is the recommendation. It is the simplest rule and the error message is plain. (b) can replace it later without breaking a program written under (a).

### **Q-trait-types:** Can a trait with a generic method be used as a type?

<!-- [Q-trait-types]: #q-trait-types-can-a-trait-with-a-generic-method-be-used-as-a-type -->

**Status:** Open

The [Trait Types Proposal] Part B stops a trait that uses `Self` anywhere but the receiver from being a type, because the compiler no longer knows what `Self` is. A generic method has a smaller version of the same problem. With type parameters erased, as today, `shape.map(f)` finds `map` by name and runs, so there is nothing at run time that stops it. After monomorphization each type argument has its own copy, and a call through a trait type does not know which copy to ask for.

Options: (a) A trait with a generic method can not be used as a type, with an error that names the method, like the `Self` rule. (b) It can, and the copies are chosen at run time. (c) It can, while the type parameters are erased, and the rule is added with monomorphization.

(a) is the recommendation. It matches the `Self` rule, and it keeps run time dispatch free of a lookup that depends on type arguments. It should be one rule in the Trait Types proposal's Part B: "uses `Self`, or has type parameters of its own."

### **Q-mono:** How does a generic method of a trait impl get copied per type?

<!-- [Q-mono]: #q-mono-how-does-a-generic-method-of-a-trait-impl-get-copied-per-type -->

**Status:** Open

Today `sort[T]` is one function under `sort` and `Sorting.sort`. After monomorphization the checker knows which `T`s a program uses, so it can make `sort` for `i64` and `sort` for `f64`. A call through `S: Sorting` is static once `S` is known, so the copy to call is known too.

Options: (a) Name each copy from the method's name and its type arguments, and store them under the trait's name the same way. (b) Keep one erased body for trait methods and copy only free functions. (b) is smaller, but a generic method that calls a method of `T` (as `join` calls `to_string`) needs the copy.

Leave this to the monomorphization design. The proposal only states that Part 3 produces the information that design needs: which parameters of the trait method are the method's own.

## Glossary

These are both technical and non-technical terms used throughout the proposal.

- **Changes**: Changes refer to the proposed changes in this document
- **Generic method**: A method with type parameters of its own, written after its name: `fun sort[T: Ord](...)`.
- **Type parameter**: A name that stands for a type the caller chooses, such as the `T` in `fun sort[T](items: [T])`.
- **Bound**: A promise that a type parameter implements a trait, written `T: Ord`.
- **Trait**: A list of methods a type promises to have.
- **Impl**: An `impl Trait for Type` block that gives the methods a trait lists.
- **Erased**: The type parameters are not in the compiled code. One body serves every type.
- **Monomorphization**: Making a copy of generic code for each type it is used with.

## Link References

<!-- Sections -->

[Links]: #link-references
[Glossary]: #glossary
[Questions]: #questions
[Related Proposals]: #related-proposals

<!-- Related proposals -->

[Generic Types Proposal]: ../generic-types/PROPOSAL.md
[Generic Traits Proposal]: ../generic-traits/PROPOSAL.md
[Associated Types Proposal]: ../associated-types/PROPOSAL.md
[Trait Types Proposal]: ../trait-types/PROPOSAL.md
[Trait Types]: ../trait-types/PROPOSAL.md
[Iterator Trait Proposal]: ../iterator-trait/PROPOSAL.md
[Collection Methods Proposal]: ../collection-methods/PROPOSAL.md
[Default In Place Proposal]: ../default-in-place/PROPOSAL.md
[Mut Proposal]: ../mut/PROPOSAL.md

<!-- Questions -->

[Q-bounds-match]: #q-bounds-match-must-an-impls-bounds-equal-the-traits
[Q-trait-types]: #q-trait-types-can-a-trait-with-a-generic-method-be-used-as-a-type
[Q-mono]: #q-mono-how-does-a-generic-method-of-a-trait-impl-get-copied-per-type

[PR #169]: https://github.com/kirbylang/kirbylang/pull/169
[PR #176]: https://github.com/kirbylang/kirbylang/pull/176
