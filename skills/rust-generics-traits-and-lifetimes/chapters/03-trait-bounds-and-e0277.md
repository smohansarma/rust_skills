# Chapter 3: Trait Bounds and Compile-Time Checking (`E0369`, `E0277`)

## User Job
Constrain generic type parameters with trait bounds so operations inside generic functions compile (`E0369`) and unsupported caller types are rejected at compile time (`E0277`).

## Learning Objectives
- Diagnose `error[E0369]` on an unbounded generic comparison (`if item > best`).
- Define what a trait and trait bound represent in Rust's type system.
- Apply `PartialOrd + Copy` bounds on `largest<T>` and explain why both bounds are needed.
- Interpret `error[E0277]` at a generic call site (`largest(&parcels)`).

## Unbounded Generic Error (`E0369`)
When you write `fn largest<T>(items: &[T]) -> Option<T>` and compare elements with `if item > best`, `cargo check` rejects it:

```text
error[E0369]: binary operation `>` cannot be applied to type `T`
```

Because `T` could be any type—including `Parcel`, which has no single obvious ordering—Rust refuses to assume `T` supports `>`. Unlike dynamically typed languages or C++ templates that defer checking until instantiation, Rust verifies generic bodies upfront against their declared bounds.

## Traits and Trait Bounds
A **trait** is a named set of abilities a type can have. A **trait bound** restricts `T` to types that implement the required trait(s), giving the compiler permission to invoke those operations inside the generic body.

## Solving `largest` with `PartialOrd + Copy`
The `E0369` compiler help suggests `std::cmp::PartialOrd`, which enables `<` and `>` comparisons. However, `PartialOrd` alone is not enough if the body copies values out of the borrowed slice `&[T]`:

```rust
fn largest<T: PartialOrd + Copy>(items: &[T]) -> Option<T> {
    let mut best = *items.first()?;
    for &item in items {
        if item > best {
            best = item;
        }
    }
    Some(best)
}
```

- `PartialOrd` allows `item > best`.
- `Copy` allows `*items.first()?` and `best = item` to copy `T` out of `&[T]` without moving out of borrowed memory.

With `PartialOrd + Copy`, `largest` compiles and serves both `&[u32]` weights and `&[usize]` van loads.

## Call-Site Bound Checking (`E0277`)
Trait bounds are enforced at compile time at **every call site**. If you pass a slice of `Parcel` values to `largest(&parcels)`, `cargo check` fails immediately:

```text
error[E0277]: can't compare `Parcel` with `Parcel`
no implementation for `Parcel > Parcel`
```

Unsupported types are caught during compilation rather than failing unexpectedly at runtime.

## Common Misconceptions
- **Misconception:** If `largest` is only called with `u32` and `usize` right now, the compiler will infer that `>` works.  
  **Correction:** Rust type-checks the generic definition itself against its signature bounds—`>` still fails with `E0369` unless `PartialOrd` is explicitly declared.
- **Misconception:** `PartialOrd` alone lets `largest<T>(items: &[T]) -> Option<T>` return `T` by value.  
  **Correction:** Dereferencing `*items.first()?` out of a shared slice requires `Copy` (unless you return `&T` or clone via `Clone`).

## Retrieval & Transfer Prompts
- **Retrieval:** Which two distinct compiler errors (`E0369` vs. `E0277`) occur when (a) using `>` inside an unbounded generic function and (b) calling `largest<T: PartialOrd + Copy>` with `&[Parcel]`?
- **Transfer:** If you change `largest` to return `Option<&T>` (borrowing from the slice) instead of `Option<T>`, which of the two bounds (`PartialOrd` or `Copy`) is no longer required?
