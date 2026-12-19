# Chapter 1: Generic Functions and Type Parameters

## User Job
Eliminate duplicated function logic across concrete numeric or domain types by parameterizing functions over a generic type `<T>`.

## Learning Objectives
- Recognize when identical function bodies differing only in element type (`u32` vs. `usize`) signal a need for generics.
- Declare and read a generic function signature `fn largest<T>(items: &[T]) -> Option<T>`.
- Understand the Module 8 roadmap connecting generics, traits, standard traits, method calls/conversions, dispatch, and lifetimes.

## Module 8 Roadmap
Module 8 focuses on writing code once so it works safely across many types:
1. **Generics** for functions (`largest<T>`) and structs (`Shelf<T>`).
2. **Custom traits** (`Label`) describing shared capabilities across distinct types like `Parcel` and `Pallet`.
3. **Standard library traits** (`Debug`, `Display`, `Clone`, `Copy`, `PartialEq`/`Eq`, `Hash`, `PartialOrd`/`Ord`, `Drop`, `Default`, `From`/`Into`) plus `Deref`, `AsRef`, and `Cow` for flexible text handling.
4. **Static vs. dynamic dispatch** (`<T: Label>` monomorphization vs. `Box<dyn Label>` vtables).
5. **Lifetime annotations** (`'a`, `'_`, `'static`) for zero-copy log parsing (`ScanLine<'a>`).

## The Duplicate Functions Problem
In the CXB Parcels daily report, you need both:
- The heaviest parcel weight (`u32`).
- The largest van load count (`usize`, Rust's type for counts and indexes).

Writing two separate functions—`largest_weight(items: &[u32]) -> Option<u32>` and `largest_load(items: &[usize]) -> Option<usize>`—duplicates the exact same scan-and-compare algorithm. Any bug fix or edge-case change must be applied twice.

## Generic Function Syntax
Just as a function parameterizes over runtime *values*, a generic function parameterizes over *types*. Conventionally, the type parameter is named `T` and declared inside angle brackets immediately after the function name:

```rust
fn largest<T>(items: &[T]) -> Option<T> {
    // `T` stands for whatever concrete type the caller supplies (`u32`, `usize`, etc.).
    todo!()
}
```

At this stage, `<T>` is **unbounded**: the caller can pass any slice `&[T]`, so inside the function body Rust does not yet allow type-specific operations such as `>` unless you constrain `T` with a trait bound (covered in Chapter 3).

## Common Misconceptions
- **Misconception:** Naming the parameter `T` carries special compiler meaning.  
  **Correction:** `T` is only a convention (short for "type"); any valid identifier works, though single uppercase letters like `T`, `K`, `V`, and `E` are idiomatic.
- **Misconception:** An unbounded `<T>` automatically supports comparison operators like `>`.  
  **Correction:** Rust checks generic bodies against the declared bounds, not against a specific caller's type—using `>` on an unbounded `T` fails `cargo check` with `E0369`.

## Retrieval & Transfer Prompts
- **Retrieval:** Why does keeping separate `largest_weight(&[u32])` and `largest_load(&[usize])` functions create maintenance risk, and where in the function signature is `<T>` declared?
- **Transfer:** Suppose CXB Parcels also needs the maximum delivery timestamp in `&[u64]`. What single generic signature replaces all three concrete functions before adding trait bounds?
