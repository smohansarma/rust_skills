# Chapter 2: Generic Structs, Standard Containers, and Type Aliases

## User Job
Store arbitrary types in reusable structs (`Shelf<T>`), recognize standard library generic types (`Option<T>`, `Result<T, E>`), and shorten complex generic signatures with `type` aliases.

## Learning Objectives
- Define a generic struct (`struct Shelf<T>`) and its `impl<T> Shelf<T>` block without unnecessary trait bounds.
- Recognize `Option<T>`, `Result<T, E>`, `Vec<T>`, and `HashMap<K, V>` as ordinary generic enums and structs.
- Create `type` aliases (`type ParcelResult<T> = Result<T, ParcelError>;`) and understand that aliases are transparent synonyms, not distinct types.

## Generic Structs and `impl<T>` Syntax
In Module 5, a depot shelf held a fixed `[Option<u32>; 4]`. Using generics, `Shelf<T>` can store either `Parcel` values or `Pallet` values:

```rust
struct Shelf<T> {
    slots: Vec<Option<T>>,
}

impl<T> Shelf<T> {
    fn put(&mut self, slot: usize, item: T) {
        self.slots[slot] = Some(item);
    }

    fn take(&mut self, slot: usize) -> Option<T> {
        self.slots[slot].take()
    }
}
```

Notice the two `<T>` positions in `impl<T> Shelf<T>`:
- The first `<T>` right after `impl` **declares** the generic type parameter for the implementation block.
- The second `<T>` in `Shelf<T>` **uses** that type parameter to identify the target struct.

Because `put` and `take` only move and store `T` without comparing, printing, or cloning it, `Shelf<T>` requires **no trait bounds** at all.

## Standard Library Generic Types
Generic definitions are not special compiler magic—the standard library builds its core types with the exact same syntax:
- `core::option`: `pub enum Option<T> { None, Some(T) }` (one type parameter).
- `Result<T, E>`: two type parameters—`T` for the success payload and `E` for the error type.
- Collections such as `Vec<Parcel>` and `HashMap<TrackingCode, Parcel>`.

## Type Aliases
Long generic types can clutter function signatures. A `type` alias assigns a shorter synonym:

```rust
type ParcelResult<T> = Result<T, ParcelError>;
type CheckedParcels = HashMap<TrackingCode, Result<Parcel, ParcelError>>;
```

This mirrors `std::io::Result<T>`, which fixes the error type to `io::Error`. Because an alias is **only a second name for the same underlying type**, the compiler treats `ParcelResult<Parcel>` and `Result<Parcel, ParcelError>` as completely interchangeable—no conversion is needed or possible between them.

## Common Misconceptions
- **Misconception:** `type ParcelResult<T> = Result<T, ParcelError>;` creates a brand-new wrapper type that hides `Result` methods.  
  **Correction:** A `type` alias is purely a synonym. Unlike a newtype `struct TrackingCode(String)`, it creates no type boundary and inherits every method and trait of the underlying type.
- **Misconception:** Generic structs always need trait bounds in `impl<T>`.  
  **Correction:** Containers that only store, move, or take `T` (`Shelf<T>`) need zero bounds; add bounds only when a method performs operations on `T`.

## Retrieval & Transfer Prompts
- **Retrieval:** In `impl<T> Shelf<T>`, what role does each `<T>` play, and why does `Shelf<T>::take` compile without trait bounds?
- **Transfer:** Define a `type` alias `PalletResult<T>` fixing a `Result` error type to `PalletError`, and explain whether a function returning `Result<Pallet, PalletError>` matches `PalletResult<Pallet>`.
