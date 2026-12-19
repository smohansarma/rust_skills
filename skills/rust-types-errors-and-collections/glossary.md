# Glossary: Rust Structs, Enums, Errors, Collections, and Iterators

- **Associated Function:** A function inside an `impl` block without a `self` parameter, called with `Type::name(...)` (e.g., `Parcel::new(...)`, `TrackingCode::parse(...)`).
- **Closure:** An anonymous function written with `|...|` parameters that can capture variables from its enclosing scope as `Fn` (immutable borrow), `FnMut` (mutable borrow), or `FnOnce` (moved/consumed), or force ownership transfer with `move ||`.
- **Destructuring:** Pattern syntax that checks a struct or enum variant and binds its inner fields into local variables (e.g., `ParcelStatus::OutForDelivery { van }`).
- **Discriminant Tag:** Hidden numeric tag stored inside an `enum` value alongside space for its largest variant to identify which variant is active.
- **Enum (`enum`):** A custom type defining a fixed set of mutually exclusive variants (`EnumName::Variant`), optionally carrying unit, tuple-like, or struct-like data.
- **Iterator:** A lazy value stream yielding `Option<Item>` via `.next()` (`Some(item)` or `None` when exhausted), driven by terminal consumers such as `sum`, `count`, `collect`, `fold`, or `for`.
- **Match Guard:** An `if` condition placed after a pattern in a `match` arm (`Variant { van } if *van > 5`) to refine matching; not analyzed by Rust for exhaustiveness.
- **Newtype Pattern:** Wrapping a single inner type in a tuple struct (`pub struct TrackingCode(String);`) with a private inner field to enforce domain validity and prevent argument swaps at zero runtime overhead.
- **`Option<T>`:** Standard library enum (`Some(T)` / `None`) representing a value that may be absent without `null` references.
- **`Result<T, E>`:** Standard library enum (`Ok(T)` / `Err(E)`) returned as a value for fallible operations that must explain why they failed.
- **Struct (`struct`):** A custom type grouping typed named fields (e.g., `Parcel { code, weight_grams, city, status }`) constructed with `StructName { field: value, ... }` and accessed with dot syntax.
- **Turbofish (`::<>`):** Explicit generic type syntax (e.g., `.collect::<Vec<&Parcel>>()`) telling `collect` which target collection to construct.
