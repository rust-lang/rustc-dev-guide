# Loan liveness

A *loan* represents a particular borrow of a place. Borrowck enforces that a loan is not
invalidated while in scope (i.e. while a loan is live).

Consider this variant of [NLL problem case #3][case3].

```rust
fn get_or_insert(v: &mut Vec<u32>) -> &mut u32 {
    if let Some(x) = (&mut *v).first_mut() {
        return x;
    }
    v.push(0);
    v.first_mut().unwrap()
}
```

Returning `x` requires the region of the first borrow to outlive the return lifetime. After
[constraint propagation](region-inference/constraint-propagation.md), that region includes
the call to `push`. Using the region alone to determine the scope of the loan therefore gives a
borrow error.

Polonius Alpha also tracks *where* the loan flows into other regions.

* On the `Some` branch, assigning `x` to the return place lets the loan flow into the return region.
* On the `None` branch, no live region contains the first loan by the time we borrow `*v` for `push`.
  The second borrow is allowed.

## How loans propagate

[`PoloniusContext::compute_loan_liveness`][polonius] computes reachability in a
[graph of localized constraints][graph]. Each node is a pair `(R, P)` of a region and a point in
the MIR. (Which importantly implies effectively a region at one point in the program does not
automatically imply something about a region at a separate point in the program.) For each loan we
start at the region and point where the borrow is issued.

| Constraint | Edge | When it applies |
| --- | --- | --- |
| Outlives | `(R1, P) -> (R2, P)` | `R1: R2` holds at `P` |
| Liveness | `(R, P) -> (R, Q)` | `R` is live at an adjacent point `Q` |

For liveness edges, covariant regions propagate forwards in the control-flow graph,
contravariant regions propagate backwards, and invariant region propagate in both directions.

A loan is **live at `P`** if the traversal reaches some `(R, P)` where `R` is live at `P`.

## Loans in scope

1. [`PoloniusOutOfScopePrecomputer`][dataflow] walks forward from the borrow,
   stopping on each path at the first point where the loan is no longer live.
2. The [`Borrows` dataflow analysis](../mir/dataflow.md) adds loans when issued
   and removes them at the points found above.
   It also kills loans when the borrowed place is overwritten.
3. The borrow checker checks each access for conflicts with the loans in scope.

See [Debugging loan liveness](debugging.md#debugging-loan-liveness) to trace a loan in a MIR dump.

[case3]: https://github.com/rust-lang/rust/blob/main/tests/ui/nll/polonius/nll-problem-case-3-issue-21906.rs
[polonius]: https://github.com/rust-lang/rust/blob/main/compiler/rustc_borrowck/src/polonius/mod.rs
[graph]: https://github.com/rust-lang/rust/blob/main/compiler/rustc_borrowck/src/polonius/constraints.rs
[dataflow]: https://github.com/rust-lang/rust/blob/main/compiler/rustc_borrowck/src/dataflow.rs
