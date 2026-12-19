# Module 4 Type-Safety Recap

Module 4 transformed a parcel from loose variables into self-validating, compiler-checked domain types:

1. **Structs and `impl` Methods:** `Parcel` bundles `code`, `weight_grams`, `city`, and `status` with `&self` (read), `&mut self` (mutate), `self` (consume), and `Parcel::new` returning `Self`.
2. **Compiler Attributes:** `#[derive(Debug, Clone, PartialEq)]` generates formatting, cloning, and equality without manual boilerplate.
3. **`ParcelStatus` Enum and Exhaustive `match`:** Variant payloads (`OutForDelivery { van: u8 }`, `Returned { reason: String }`) make invalid field combinations unrepresentable, while `match` (with destructuring, guards, `@` bindings, `if let`, `let else`) enforces exhaustive handling (`E0004`) whenever a variant such as `Lost` is added.
4. **Validated Newtypes:** `pub struct TrackingCode(String);` inside `mod tracking` keeps field `0` private (`E0603`), enforces format rules once in `TrackingCode::parse`, catches swapped `String` arguments (`E0308`), and makes downstream methods like `depot(&self)` panic-free.

**Bridge to Module 5:** `TrackingCode::parse` and `Parcel::advance_to` already return `Result`. Module 5 unpacks `Option<T>` and `Result<T, E>` in depth, replaces verbose chained `match` blocks with `?`, and introduces structured error enums (`ParcelError`).
