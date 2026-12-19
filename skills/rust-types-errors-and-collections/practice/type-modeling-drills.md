# Practice Drills: Type Modeling (`struct` and `enum`)

> **Grounding Note (Inference):** The source course demonstrates compiler diagnostics (`E0277`, `E0308`, `E0004`) and the CXB Parcels codebase without standalone graded problem sets. The drills below are **inferred practice adaptations** grounded directly in the course's `Parcel`, tuple vs. struct, mutability, and `ParcelStatus` demonstrations.
>
> **Attempt First:** Complete every exercise and verify with `cargo check` before opening the separate after-attempt solutions and rubric (`practice/type-modeling-drills-solutions.md`).

---

## Exercise 1: Replace Loose Variables and a Tuple with `struct Parcel`
**Goal:** Eliminate positional ambiguity and enable whole-binding field updates.

1. Start from a loose tuple `(String, u32, String)` representing `(code, weight_grams, city)`.
2. Define a named `struct Parcel` with `code: String`, `weight_grams: u32`, and `city: String`, and add `#[derive(Debug, Clone, PartialEq)]`.
3. Create a binding `parcel` via `Parcel::new(...)` (without `mut`), try updating `parcel.weight_grams = 1500;`, observe the compiler error, and fix the binding mutability.

### Progressive Hints
- **Hint 1:** Remember Rust does not allow marking a single struct field `mut`.
- **Hint 2:** Declare `let mut parcel = ...` on the variable binding itself.

---

## Exercise 2: Compile-Time Variant Safety with `enum ParcelStatus`
**Goal:** Catch status typos at compile time instead of failing silently on strings.

1. Define `enum ParcelStatus` with `Received`, `Sorted`, `OutForDelivery { van: u8 }`, `Delivered`, and `Returned { reason: String }`.
2. Intentionally construct `ParcelStatus::Delivrred` and confirm `cargo check` rejects the typo before running.
3. Implement `is_final(&self) -> bool` on `ParcelStatus` without using a catch-all `_` arm.

### Progressive Hints
- **Hint 1:** Derive `#[derive(Debug, Clone, PartialEq)]` on `ParcelStatus` so it can be printed and compared.
- **Hint 2:** Match `{ .. }` on variants with fields (`OutForDelivery { .. }`, `Returned { .. }`) when `is_final` does not inspect the inner values.

---

## Success Criteria
- `cargo check` succeeds with zero errors and zero warnings.
- `Parcel` uses named fields instead of positional tuple elements, mutates via a `mut` binding, and supports `{:?}` and `==`.
- `ParcelStatus` names every variant explicitly in `is_final` without `_`.

## Retry Loop
1. Run `cargo check`.
2. Read the exact error code (`E0596`, `E0277`, or `E0412`/`E0599`) and compiler suggestion.
3. Fix one structural issue at a time and re-run `cargo check` until clean, then check `practice/type-modeling-drills-solutions.md`.
