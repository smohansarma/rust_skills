# Exercise 1: Fixing Unbounded Generic Comparison (`E0369`) [Inferred Practice Adaptation]

> **Source Grounding Note:** This practice drill is an **inferred** adaptation grounded in the Module 8 `largest<T>` compiler-diagnostic walkthrough for `E0369`. The source course demonstrates the error and fix directly rather than supplying standalone graded exercises.

## User Job
Diagnose `error[E0369]` on an unbounded generic function and apply the minimal trait bounds so it compiles for both `u32` weights and `usize` van loads.

## Drill Task
The following function in CXB Parcels' daily report fails `cargo check`:

```rust
fn largest<T>(items: &[T]) -> Option<T> {
    let mut best = *items.first()?;
    for &item in items {
        if item > best {
            best = item;
        }
    }
    Some(best)
}
```

1. Identify why `cargo check` reports `error[E0369]: binary operation '>' cannot be applied to type 'T'`.
2. Add the required trait bounds to `<T: ...>` so both `if item > best` and copying `*items.first()?` / `best = item` out of `&[T]` compile.
3. Verify the fixed signature accepts both `largest(&[1200u32, 3400u32])` and `largest(&[4usize, 9usize])`.

## Success Criteria
- `cargo check` succeeds with zero `E0369` or move errors, and both `largest(&[1200u32, 3400u32])` and `largest(&[4usize, 9usize])` compile cleanly.
- Only the minimal comparison and copy trait bounds needed for `>` and dereferencing/copying out of `&[T]` are added.
- You can explain the compile-time consequence (including the compiler error behavior) if someone later calls `largest(&parcels)`.

## Retry Loop
1. Attempt the signature fix locally or in a scratch crate and run `cargo check`.
2. If `cargo check` still rejects `*items.first()?` or `best = item`, inspect the diagnostic for the missing copy bound and retry.
3. Once your solution compiles (or after an explicit request to inspect the answer), compare against [Module 8 Drill Solutions](../solutions/01-module8-drills-solutions-and-rubric.md#exercise-1).
