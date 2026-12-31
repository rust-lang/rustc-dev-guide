# Precise capturing with `use<..>` for opaque types

A `use<..>` bound lists the generic parameters an opaque type captures.
It was added in [RFC 3617] as the opt-out from the edition 2024 rules ([RFC 3498]) that make return-position `impl Trait` capture every lifetime in scope.
Without it a returned iterator would keep every borrowed argument of the function borrowed while the iterator is in use.

The [Reference] says which parameters an opaque captures and what a `use<..>` list may contain.
In this chapter we discuss how rustc implements those rules: what capturing does to an opaque's generics and variance, where the list is checked and which pass emits which error.

[RFC 3617]: https://rust-lang.github.io/rfcs/3617-precise-capturing.html
[RFC 3498]: https://rust-lang.github.io/rfcs/3498-lifetime-capture-rules-2024.html
[Reference]: https://doc.rust-lang.org/reference/types/impl-trait.html#capturing

## Running example: a type parameter in function scope

Start with this function and its opaque type:

```rust
fn type_param<T>() -> impl Sized + use<T> {}
```

The function declares `T` and the `use<T>` list captures it, so this opaque's generic list contains `T` and calling the function with a concrete type like `u32` means the returned opaque carries `T = u32` in its signature.

Now remove `T` from the list:

```rust
fn type_param_empty<T>() -> impl Sized + use<> {}
//~^ ERROR `impl Trait` must mention all type parameters in scope in `use<...>`
```

The opaque tries to capture no parameters even though `T` is in scope, but the compiler rejects this because every type parameter must be named when you write a `use<..>` bound.

An opaque's generics are its parent's generics followed by its own parameters.
For return-position `impl Trait` the parent is the function so leaving a parameter out of `use<..>` does not remove it from the opaque's generics.
A lifetime parameter from outside the opaque that is named inside it or added by the capture-all default is also duplicated into a new lifetime parameter of the opaque as the RPITIT chapter's [aside on opaque lifetime duplication](./return-position-impl-trait-in-trait.md#aside-opaque-lifetime-duplication) explains.
A lifetime that reaches the opaque only through `Self` or `T::Assoc` is captured as the parent's original and gets no duplicate.

What capturing changes is variance.
The `'a: 'a` bounds below force `'a` to be early-bound.
The comments show the output of `#![rustc_dump_variances_of_opaques]` (with `#![feature(rustc_attrs)]`), where `*` is bivariant and `o` is invariant:

```rust
fn early<'a: 'a, T>() -> impl Sized + use<T> {}               // ['a: *, T: o]
fn early_captured<'a: 'a, T>() -> impl Sized + use<'a, T> {}  // ['a: *, T: o, 'a: o]
fn late<'a>(_: &'a ()) -> impl Sized + use<> {}               // []
```

In `early`, the uncaptured `'a` is still there inherited from the function but it is bivariant.
In `early_captured` the inherited `'a` is bivariant and the duplicate at the end is invariant.
A late-bound lifetime is never part of the function's generics so in `late` the uncaptured `'a` is absent.

Because an uncaptured early-bound lifetime is bivariant it does not affect the opaque's type:

```rust
fn f<'x: 'x>() -> impl Eq + use<> {}

fn test<'a, 'b>() -> bool {
    f::<'a>() == f::<'b>()
}
```

This compiles.
With `use<'x>` it fails with "lifetime may not live long enough" because the two calls now return different types.

## The capture-all default

An opaque's default is to capture all in-scope lifetimes, but this rule has exceptions.
Read the function [`opaque_captures_all_in_scope_lifetimes`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_hir_analysis/src/collect/resolve_bound_vars.rs) in the compiler source to understand the four cases.

If the opaque carries a `use<..>` bound, capture-all is immediately false and the default capture logic is disabled entirely.

Async functions and type aliases (TAITs) always capture all in-scope lifetimes by default.
Edition 2024 and later make all opaques capture everything by default.
Before edition 2024, return-position impl Trait outside of a trait or trait impl captures only the lifetimes its bounds mention, directly or through `Self` or `T::Assoc`.
Return-position impl Trait inside a trait or trait impl captures all in-scope lifetimes.
Methods of an inherent impl follow the first rule same as free functions.

## What `use<..>` actually does

`use<..>` does not filter a complete set of lifetimes down to a smaller set.
Instead, it changes the source of the set entirely.

When capture-all is true, the compiler walks outward through the scope hierarchy via `visit_opaque_ty` in [`rustc_hir_analysis/src/collect/resolve_bound_vars.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_hir_analysis/src/collect/resolve_bound_vars.rs), finding every lifetime in the parent context and remapping it into the opaque's parameter list while respecting scope boundaries.
It then reverses the map so the order matches the opaque's final generics.

When `use<..>` is present the walk never happens.
Instead, the opaque's capture map starts empty and a lifetime parameter from outside the opaque is added to it when it is named in the `use<..>` list or in the bounds.
So `impl Into<&'a ()> + use<>` still captures `'a`, and `check_opaque_precise_captures` then rejects it because `'a` is not in the list.
A lifetime bound inside the opaque is not added, so `impl for<'a> Fn(&'a ()) + use<>` compiles.
`visit_precise_capturing_arg` in `resolve_bound_vars.rs` handles the entries of the list, and `resolve_lifetime_ref` in the same file adds lifetimes to the map for both the list and the bounds.
The result lands in the `opaque_captured_lifetimes` query, also in `resolve_bound_vars.rs`.

The query `rendered_precise_capturing_args` in [`rustc_hir_analysis/src/collect.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_hir_analysis/src/collect.rs) turns the written `use<..>` list back into printable symbols.
Rustdoc uses it to print the bound.
The borrow checker only asks whether a list exists, and skips its edition 2024 capture note when there is one.
For return-position impl Trait in a trait (RPITIT), this query forwards the def id to the underlying opaque.

## The compilation pipeline

Parsing happens in [`rustc_parse/src/parser/ty.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_parse/src/parser/ty.rs).
The AST node is [`GenericBound::Use`](https://doc.rust-lang.org/nightly/nightly-rustc/rustc_ast/ast/enum.GenericBound.html) in [`rustc_ast/src/ast.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_ast/src/ast.rs).
The argument variants are `PreciseCapturingArg` in the same file.

Resolution is the heaviest stage.
[`rustc_resolve/src/late.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_resolve/src/late.rs) introduces `PathSource::PreciseCapturingArg(Namespace)`.
Its `visit_precise_capturing_arg` skips lifetimes and looks every other argument up in `TypeNS` first and falls back to `ValueNS`, because an entry may name a type parameter or a const parameter.
E0799 and E0800 come from `PathSource::error_code`, which gives every path source one code for a name that resolved to the wrong kind and one for a name that did not resolve.
`PreciseCaptureSelfAlias`, described under [Validation](#validation), uses E0799 too.

Some uses are rejected before HIR analysis.
The parser refuses a parenthesized `(use<..>)`.
`NoPreciseCapturesOnApit` in [`rustc_ast_lowering/src/lib.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_ast_lowering/src/lib.rs) refuses `use<..>` on argument-position impl Trait.
[`rustc_ast_passes/src/ast_validation.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_ast_passes/src/ast_validation.rs) refuses two `use<..>` bounds on one `impl Trait`.
It also refuses `use<..>` outside `impl Trait`, such as on a type parameter, a supertrait, an associated type or a `dyn` type, with `PreciseCapturingNotAllowedHere`.
A FIXME there notes that the check for two bounds would have to cover positions such as GATs if `use<..>` were ever allowed in them.

Lowering proper is `lower_precise_capturing_args` in [`rustc_ast_lowering/src/lib.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_ast_lowering/src/lib.rs).
It produces [`hir::GenericBound::Use`](https://doc.rust-lang.org/nightly/nightly-rustc/rustc_hir/hir/enum.GenericBound.html) over [`PreciseCapturingArgKind`](https://doc.rust-lang.org/nightly/nightly-rustc/rustc_hir/hir/enum.PreciseCapturingArgKind.html), both defined in [`rustc_hir/src/hir.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_hir/src/hir.rs).

## Validation

Most validation of a `use<..>` bound happens in `check_opaque_precise_captures` in [`rustc_hir_analysis/src/check/check.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_hir_analysis/src/check/check.rs).
It checks that every type and const parameter is mentioned and that every captured lifetime is mentioned.
It also checks that lifetimes come first and that no name is repeated.
Finally it asserts that each listed parameter is invariant.

Every error the validator can emit is defined in [`rustc_hir_analysis/src/diagnostics/precise_captures.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_hir_analysis/src/diagnostics/precise_captures.rs).

The same file defines `BadPreciseCapture` and `PreciseCaptureSelfAlias`, which `visit_precise_capturing_arg` in `resolve_bound_vars.rs` emits earlier.
Parsing, name resolution, AST lowering and AST validation reject a few more cases, as [the compilation pipeline](#the-compilation-pipeline) describes.

Every type parameter must be captured when you write a `use<..>` bound, or you get `ParamNotCaptured` from the compiler.

Every const parameter must be captured.

When the opaque is inside a trait, every lifetime declared on the trait itself is captured implicitly and must be listed, or `LifetimeImplicitlyCaptured` fires.
The lifetimes of the method are not captured implicitly once there is a `use<..>` list, so `fn late(&self) -> impl Sized + use<Self>` compiles in a trait.

Every other captured lifetime must be listed too, or `LifetimeNotCaptured` fires.
Both `LifetimeImplicitlyCaptured` and `LifetimeNotCaptured` print the same error line.
`LifetimeImplicitlyCaptured` points at the whole opaque and labels the trait's lifetime.
`LifetimeNotCaptured` points at the lifetime in the bounds when it is named there.

`Self` on a trait's opaque must be captured because when an opaque appears in a trait method, `Self` is in scope as an implicit parameter, and `SelfTyNotCaptured` fires if you omit it from `use<..>`.

```rust
trait Trait {
    fn method(&self) -> impl Sized + use<> {}
    //~^ ERROR `impl Trait` must mention the `Self` type of the trait
}
```

`Self` cannot be captured in an impl, because there it is a type alias and not a parameter, and `PreciseCaptureSelfAlias` fires (error E0799) if you try.

```rust
struct Wrapper;

impl Wrapper {
    fn method() -> impl Sized + use<Self> {}
    //~^ ERROR `Self` can't be captured in `use<...>` precise captures list, since it is an alias
}
```

In a trait you must capture `Self`.
In an impl you cannot, whether the impl is generic or not.

Lifetimes must precede type and const parameters, enforced by `LifetimesMustBeFirst`.
Types and consts may come in any order relative to each other, so `use<N, T>` and `use<'a, N, T, M, U>` both compile.

No name may appear twice, enforced by `DuplicatePreciseCapture`.
The check compares names, so `fn a<'a>(x: &'a ()) -> impl Sized + use<'a, '_>` compiles although both entries are the same lifetime.

`'static` is not allowed and `BadPreciseCapture` rejects it.
`'_` follows the usual elision rules for return types, so it is accepted in `fn f(x: &()) -> impl Sized + use<'_> { x }` (see `tests/ui/impl-trait/precise-capturing/elided.rs`).
In a method with `&self` it means the lifetime of `&self`.
When elision finds no lifetime or cannot choose between several, name resolution reports E0106 before this check runs.

## Variance records what was captured

The validator reads the opaque's variances, which `variance_of_opaque` in [`rustc_hir_analysis/src/variance/mod.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_hir_analysis/src/variance/mod.rs) computes.
It starts with every parameter invariant and then sets each lifetime of the parent to bivariant.
The opaque's own parameters, the duplicates, stay invariant.
A parent lifetime that the opaque's bounds reach directly becomes invariant again.
Inside a trait, the trait's own lifetimes are never set to bivariant, which is why a `use<..>` on an RPITIT must list them.

So for lifetimes, variance is how `check_opaque_precise_captures` tells captured from uncaptured.
It asserts that every listed parameter is invariant, and it reports an unlisted lifetime only when that lifetime is invariant.

## Shadowed lifetimes in validation

An opaque gets its own fresh lifetime parameters that shadow the parent's.
`map_opaque_lifetime_to_parent_lifetime` in [`rustc_middle/src/ty/context.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_middle/src/ty/context.rs) maps one of these duplicates back to the parent's original by searching the opaque's `opaque_captured_lifetimes`, and it continues through nested opaques until it reaches a lifetime of the item.
`check_opaque_precise_captures` uses it to build the `shadowed_captures` set and to point `LifetimeNotCaptured` at the original lifetime.

`shadowed_captures` holds the parent's originals of the lifetimes listed in `use<..>`, and the validator skips them.
An original can still be invariant, because a lifetime can reach the opaque through `Self` or `T::Assoc` projection syntax instead of being named directly.
In `impl<'a> W<'a>`, a method returning `impl Into<Self> + use<'a>` has the variances `['a: o, 'a: o]`, and without the skip the parent's `'a` would be reported as not captured.
See PR #115659 for that history.

## RPITIT and trait lifetimes

Return-position impl Trait in a trait (RPITIT) captures all in-scope lifetimes by default on every edition.
With a `use<..>` bound the lifetimes declared on the trait are still captured, because `variance_of_opaque` keeps them invariant.
That is why you must list them.
The lifetimes of the method can be left out unless the bounds name them.

An RPITIT is lowered as a real `hir::OpaqueTy` and `check_opaque_precise_captures` validates it like any other opaque.
The compiler also synthesizes an associated type for each RPITIT in the trait and in every impl as the RPITIT chapter's [Lowering to synthetic associated types](./return-position-impl-trait-in-trait.md#lowering-to-synthetic-associated-types) describes.
Those associated types have no source of their own so their HIR node is [`hir::Node::Synthetic`](https://doc.rust-lang.org/nightly/nightly-rustc/rustc_hir/hir/enum.Node.html).
`rendered_precise_capturing_args` forwards from the trait's associated type to the opaque.

The opaque in an impl is also compared with the one in the trait.
Capturing more lifetimes than the trait allows is an error from [`rustc_hir_analysis/src/check/compare_impl_item.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_hir_analysis/src/check/compare_impl_item.rs):

```rust
trait Foo {
    fn bar(&mut self) -> impl Sized + use<Self>;
}

impl Foo for () {
    fn bar(&mut self) -> impl Sized + use<'_> {}
    //~^ ERROR return type captures more lifetimes than trait definition
}
```

Capturing fewer lifetimes than the trait is allowed, but the `refining_impl_trait` lint group reports it.

## Hidden type region inference errors

Precise capturing rules are also enforced by region inference in the borrow checker, which requires that the hidden type only names lifetimes the opaque captures.

This produces error E0700: "hidden type for `impl Trait` captures lifetime that does not appear in bounds."

```rust
fn b<'a>(x: &'a ()) -> impl Sized + use<> { x }
//~^ ERROR hidden type for `impl Sized` captures lifetime that does not appear in bounds
```

The hidden type `&'a ()` names `'a`, but the opaque does not capture `'a`.
The message says "bounds", but the check is on captures.
This differs from the validation error "captures lifetime parameter but it is not mentioned in use<...> precise captures list" because region inference discovers the hidden type after type checking the function body, while the validator fires during HIR analysis and region inference fires during borrow checking.

The two errors cover different cases.
A lifetime that the bounds capture but `use<..>` does not list gets the validator's error, and a lifetime that only the hidden type names gets E0700.

See [Opaque types region inference restrictions](./borrow-check/opaque-types-region-inference-restrictions.md) for the full set of region inference rules on opaques.

## Edition 2024 and the migration lint

Edition 2024 changes the default by making all opaques capture all in-scope lifetimes, which breaks code written for earlier editions that relied on narrower capture.

The transition is handled by `IMPL_TRAIT_OVERCAPTURES`, an allow-by-default lint in the `rust-2024-compatibility` group, defined in [`rustc_lint/src/impl_trait_overcaptures.rs`](https://github.com/rust-lang/rust/blob/master/compiler/rustc_lint/src/impl_trait_overcaptures.rs), with a worked borrow-checker example in its documentation.
The tests `overcaptures-2024.rs` and `overcaptures-2024-machine-applicable.rs` show the lint in action, and their `.fixed` files show the recommended fix: add an explicit `use<..>` bound to preserve the old behavior.
`overcaptures-2024-but-fine.rs` shows a case where the lint does not fire.
`migration-note.rs` covers the note the borrow checker adds when an edition 2024 capture causes a borrow error.

## Examples from the test suite

For a type parameter that is not captured, the error names the missing parameter:

```rust
fn type_param<T>() -> impl Sized + use<> {}
//~^ ERROR `impl Trait` must mention all type parameters in scope
```

For a trait's opaque that does not capture `Self`:

```rust
trait Foo {
    fn bar() -> impl Sized + use<>;
    //~^ ERROR `impl Trait` must mention the `Self` type of the trait
}
```

For a lifetime that appears in the bounds but is not captured:

```rust
fn lifetime_in_bounds<'a>(x: &'a ()) -> impl Into<&'a ()> + use<> { x }
//~^ ERROR `impl Trait` captures lifetime parameter, but it is not mentioned in `use<...>` precise captures list
```

For a lifetime that appears in the hidden type but not in the bounds:

```rust
fn lifetime_in_hidden<'a>(x: &'a ()) -> impl Sized + use<> { x }
//~^ ERROR hidden type for `impl Sized` captures lifetime that does not appear in bounds
```

For an opaque in inherent impl that tries to capture `Self`:

```rust
struct Wrapper;

impl Wrapper {
    fn method() -> impl Sized + use<Self> {}
    //~^ ERROR `Self` can't be captured in `use<...>` precise captures list, since it is an alias
}
```

For lifetime ordering violations:

```rust
fn method<'a, T>() -> impl Sized + use<T, 'a> {}
//~^ ERROR lifetime parameter `'a` must be listed before non-lifetime parameters
```

See `tests/ui/impl-trait/precise-capturing/` for the full test suite.
