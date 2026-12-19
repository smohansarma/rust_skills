# Chapter 5: Default Methods, `where` Clauses, `impl Trait`, and the Orphan Rule (`E0117`)

## User Job
Add default and overridden trait methods, combine multi-trait bounds cleanly with `+` and `where`, choose between `<T: Trait>` and `impl Trait`, and place `impl` blocks in the right crate to satisfy the orphan rule (`E0117`).

## Learning Objectives
- Provide default method bodies in a trait and override them selectively in `impl` blocks.
- Write trait-bound functions (`<T: Label>`), combine multiple bounds with `+`, and move crowded bounds into a `where` clause.
- Distinguish parameter-position `impl Trait` (`&impl Label`) from return-position `-> impl Iterator<Item = &TrackingCode>`.
- Resolve `error[E0117]` (the orphan rule) across workspace crates (`parcels-core` vs. `parcels-cli`).

## Default Methods and Overriding
A trait can supply a default method built on top of its required methods:

```rust
pub trait Label {
    fn label_text(&self) -> String;

    fn print_label(&self) {
        for line in self.label_text().lines() {
            println!("| {line}");
        }
    }
}
```

Both `Parcel` and `Pallet` inherit `print_label` automatically without extra code. Any type needing custom formatting can define its own `fn print_label(&self)` inside its `impl Label for Type` block, overriding the default.

## Trait-Bound Functions, `+`, and `where` Clauses
Functions bounded by a custom trait can invoke any method guaranteed by that trait:

```rust
fn print_all<T: Label>(items: &[T]) {
    for item in items {
        item.print_label();
    }
}
```

Calling `print_all(&parcels)` or `print_all(&pallets)` compiles, whereas calling `print_all(&codes)` with `&[TrackingCode]` fails `cargo check` with `error[E0277]` (`TrackingCode: Label` is not satisfied).

Combine multiple capabilities with `+`:

```rust
fn print_and_log<T: Label + Debug>(items: &[T]) {
    for item in items {
        item.print_label();
        eprintln!("{item:?}");
    }
}
```

When multiple type parameters crowd the angle brackets, move bounds into a `where` clause after the parameter list with identical semantics:

```rust
fn print_pair<A, B>(first: &A, second: &B)
where
    A: Label + Debug,
    B: Label + Debug,
{
    first.print_label();
    second.print_label();
}
```

## `impl Trait` in Parameter vs. Return Position
- **Parameter position:** `fn print_one(item: &impl Label)` is anonymous generic shorthand equivalent to `<T: Label>(item: &T)` when you do not need to name `T` elsewhere in the signature.
- **Return position:** `fn heavy_codes(parcels: &[Parcel]) -> impl Iterator<Item = &TrackingCode>` returns an opaque concrete iterator chain (`.iter().filter(...).map(...)`) without forcing callers to spell out deeply nested adapter types.

## The Orphan Rule (`E0117`)
Each crate in a Cargo workspace is checked independently. Attempting `impl Display for Parcel` inside `parcels-cli/src/main.rs` fails with `error[E0117]`:
- `Display` is defined in `std` (external).
- `Parcel` is defined in `parcels-core` (external to `parcels-cli`).

Because neither the trait nor the type is local to `parcels-cli`, Rust rejects the `impl` to prevent two crates from defining conflicting implementations for the same `(Trait, Type)` pair. **Fix:** Move `impl Display for Parcel` into `parcels-core` next to `Parcel`.

## Transition to Standard Library Traits
Alongside custom traits like `Label`, Rust's standard library defines common traits—including `From`, `Debug`, `Into`, `Add`, `Read`, `Copy`, `Eq`, `Hash`, `Clone`, `Ord`, `Display`, `Iterator`, `Deref`, `Drop`, `Write`, `Index`, `AsRef`, `Error`, `PartialEq`, `Neg`, `Borrow`, `Default`, `Extend`, `Fn`, and `Sub`—with `Debug`, `Clone`, `Display`, `PartialEq`, and `Default` appearing on nearly every Rust type.

## Common Misconceptions
- **Misconception:** `-> impl Iterator` returns a dynamically dispatched trait object.  
  **Correction:** Return-position `impl Trait` still returns a single concrete, statically known type—its exact nested adapter type is simply kept opaque to callers.
- **Misconception:** Any binary crate in a workspace can implement `std::fmt::Display` for a library struct in `parcels-core`.  
  **Correction:** Workspace crates are distinct crates; `E0117` requires either the trait or the type to belong to the crate containing the `impl`.

## Retrieval & Transfer Prompts
- **Retrieval:** Why does `impl Display for Parcel` fail inside `parcels-cli/src/main.rs` with `E0117`, and what global guarantee does the orphan rule protect?
- **Transfer:** Rewrite `fn summarize<A: Label + Display, B: Label + Debug>(a: &A, b: &B)` using a `where` clause, and explain how parameter-position `&impl Label` differs from return-position `-> impl Iterator<Item = &TrackingCode>`.
