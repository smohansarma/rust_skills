# Chapter 6: Standard Library Trait Taxonomy

## User Job
Select, derive, and implement Rust's core standard library traits (`Debug`, `Display`, `Clone`, `Copy`, `PartialEq`, `Eq`, `Hash`, `PartialOrd`, `Ord`, `Drop`) accurately for domain types.

## Learning Objectives
- Distinguish developer-facing `Debug` (`{:?}`) from human-facing `Display` (`{}`).
- Contrast explicit `Clone` with bitwise `Copy` (and explain why `Parcel` cannot be `Copy`).
- Explain `PartialEq` vs. `Eq` (`f64` `NaN != NaN`), `Hash + Eq` for `HashMap` keys, and `PartialOrd` vs. `Ord` (`Vec::sort` `E0277`).
- Predict how `#[derive(Ord)]` orders multi-field structs (`ShelfSpot`) and know when manual `Drop` is needed.

## Core Standard Library Traits Overview
A small set of standard library traits appears on nearly every Rust type, each unlocking one specific capability. In CXB Parcels, `TrackingCode` derives five standard traits while `ParcelError` implements `Display` and `From` manually.

## `Debug` vs. `Display`
- **`Debug` (`{:?}`):** Formats developer-oriented diagnostic output (e.g., `println!("{error:?}");` printing `TooHeavy(34500)`). Can be derived with `#[derive(Debug)]`.
- **`Display` (`{}`):** Formats human-facing output (e.g., `println!("{error}");`). Cannot be derived because only the author knows what end users should read—it must be implemented manually.

## `Clone` vs. `Copy`
- **`Clone`:** Provides an explicit `.clone()` method for a full copy (including heap allocations like `String`).
- **`Copy`:** Marks types that can be duplicated trivially by copying stack bytes (such as `u32`) and requires `Clone` as a supertrait. `Parcel` cannot implement `Copy` because its `String` field owns a heap allocation rather than inline bytes alone.

## `PartialEq`, `Eq`, and `Hash`
- **`PartialEq`:** Enables `==` and `!=` comparisons.
- **`Eq`:** Adds the reflexivity promise that *every* value equals itself. `f64` implements `PartialEq` but **cannot** implement `Eq` because IEEE floating-point `NaN != NaN`.
- **`Hash`:** Turns a value into a hash number. `HashMap<K, V>` requires keys to implement both `Hash` and `Eq` so equal keys always hash consistently.

## `PartialOrd`, `Ord`, and `Vec::sort` (`E0277`)
- **`PartialOrd`:** Enables `<`, `<=`, `>`, `>=` (partial ordering).
- **`Ord`:** Promises a total order where any two values can be ordered.
- Calling `.sort()` on `Vec<TrackingCode>` fails `cargo check` with `error[E0277]` until `PartialOrd` and `Ord` are added to `#[derive(...)]`.
- **Derived field order:** `#[derive(Ord)]` compares struct fields sequentially in declaration order. For `ShelfSpot { aisle, shelf, bin }`, `(aisle: 4, shelf: 2, bin: 9)` sorts before `(aisle: 4, shelf: 7, bin: 1)` because `aisle` ties and `shelf` breaks the tie. For `TrackingCode`, its single text field with `CXB-` + five-digit formatting makes lexicographical text order match numeric order.

## `Drop`
`Drop` is Rust's cleanup trait whose `drop(&mut self)` method runs automatically when a value goes out of scope. Normal memory fields (`String`, `Vec`) clean themselves up through their own `Drop` implementations; manual `Drop` is rarely written except when wrapping an external non-memory resource such as a printer connection.

## Common Misconceptions
- **Misconception:** Any struct that derives `Clone` can also derive `Copy`.  
  **Correction:** `Copy` is restricted to types whose fields are all `Copy`; owning a `String` or `Vec` makes a type non-`Copy`.
- **Misconception:** `f64` can be used directly as a `HashMap` key or sorted with `Vec::sort`.  
  **Correction:** Because `NaN != NaN`, `f64` lacks both `Eq` and `Ord`.

## Retrieval & Transfer Prompts
- **Retrieval:** Why does `#[derive(Debug)]` exist while `Display` cannot be derived, and why does `Vec<TrackingCode>::sort()` fail with `E0277` until `PartialOrd` and `Ord` are derived?
- **Transfer:** If `ShelfSpot` is declared as `{ bin: u8, aisle: u8, shelf: u8 }`, how does `#[derive(Ord)]` sort `(bin: 9, aisle: 4, shelf: 2)` vs. `(bin: 1, aisle: 4, shelf: 7)`?
