# Chapter 7: `Default`, Struct Update Syntax, and `std::mem::take` / `replace`

## User Job
Implement `Default` safely for configuration structs (`ReportOptions`), customize fields concisely with `..Default::default()`, and move values out of `&mut` references without hitting `E0507`.

## Learning Objectives
- Decide when to implement `Default` manually instead of deriving zero-values.
- Construct options using struct update syntax (`..Default::default()`).
- Extract or swap fields behind `&mut` references using `std::mem::take` and `std::mem::replace` to avoid `E0507`.
- Contrast `Default` + struct update syntax on small option structs with the builder pattern on large validated structs.

## Manual `Default` for Domain Invariants
Consider `ReportOptions`:

```rust
pub struct ReportOptions {
    pub city: Option<String>,
    pub include_returned: bool,
    pub top: usize,
}
```

Deriving `Default` produces `(None, false, 0)`. Because a daily report showing `top: 0` parcels is useless, implement `Default` manually so domain invariants hold:

```rust
impl Default for ReportOptions {
    fn default() -> Self {
        Self {
            city: None,
            include_returned: false,
            top: 3,
        }
    }
}
```

## Struct Update Syntax (`..Default::default()`)
Callers override only the fields they care about while filling all remaining fields from `Default`:

```rust
let options = ReportOptions {
    top: 5,
    ..Default::default()
};
daily_report(&options);
```

## Moving Out of `&mut` References (`E0507`, `mem::take`, `mem::replace`)
You cannot move an owned field directly out of a `&mut` reference (`options.city`), because doing so would leave the struct partially uninitialized—Rust rejects it with `error[E0507]`.

Two standard helpers in `std::mem` solve this without requiring `Clone`:
- **`std::mem::take(&mut field)`** moves the current value out and leaves `Default::default()` in its place:
  ```rust
  fn city_filter(options: &mut ReportOptions) -> Option<String> {
      std::mem::take(&mut options.city)
  }
  ```
  If `options.city` held `Some("New York".into())`, `city_filter` returns `Some("New York")` and leaves `None` in `options.city`.
- **`std::mem::replace(&mut field, new_value)`** swaps in a chosen replacement value (such as a new parcel status) and returns the previous value (e.g., for logging).

## `Default` vs. Builder Pattern
Large option structs that require multi-field validation often use a builder pattern so `.build()?` can enforce invariants:

```rust
let options = ReportOptions::builder()
    .city("New York")
    .include_returned(true)
    .top(5)
    .build()?;
```

Small, valid-by-default option structs like `ReportOptions` are better served by `Default` and `..Default::default()` without builder boilerplate.

## Common Misconceptions
- **Misconception:** `#[derive(Default)]` is always safe when every field implements `Default`.  
  **Correction:** Zero-values like `top: 0` may violate domain invariants even when they type-check.
- **Misconception:** Extracting an `Option<String>` from `&mut ReportOptions` requires `.clone()`.  
  **Correction:** `std::mem::take(&mut options.city)` moves the `String` allocation with zero copies by replacing the slot with `None`.

## Retrieval & Transfer Prompts
- **Retrieval:** Why does `ReportOptions` implement `Default` manually instead of deriving it, and how does `std::mem::take` avoid `E0507`?
- **Transfer:** Write a method that transitions `parcel.status` to `new_status: ParcelStatus` via `&mut self` and returns the previous `ParcelStatus` for audit logging without requiring `Clone`.
