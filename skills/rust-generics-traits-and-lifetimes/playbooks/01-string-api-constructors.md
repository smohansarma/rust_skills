# Playbook 1: Designing Text Parameters and Constructors (`Parcel::new`)

## User Job
Choose and implement the right text parameter type for Rust functions and constructors (`&str`, `impl Into<String>`, or `impl AsRef<str>`) without forcing unnecessary allocations or conversions on callers.

## When to Use
Use this operational playbook whenever adding or refactoring a function or struct constructor in a Rust library (`parcels-core`) that accepts text (`city`, `code`, `label`).

## Procedure
1. **Classify the ownership need of the parameter:**
   - **Read-only text (`&str`):** If the function only inspects, trims, or formats standard text without storing an owned `String`, take `&str`.
   - **Stored owned text (`impl Into<String>`):** If a constructor like `Parcel::new` stores an owned `String` field, take `impl Into<String>` and convert inside via `.into()`.
   - **Read-only text across custom domain newtypes (`impl AsRef<str>`):** If callers pass `&str`, `String`, or domain wrappers like `TrackingCode` (`impl AsRef<str>`), take `impl AsRef<str>` and borrow via `.as_ref()`.
2. **Implement the constructor signature (`Parcel::new`):**
   ```rust
   impl Parcel {
       pub fn new(code: TrackingCode, weight_grams: u32, city: impl Into<String>) -> Self {
           Self {
               code,
               weight_grams,
               city: city.into(),
           }
       }
   }
   ```
3. **Avoid forcing callers into bad trade-offs:**
   - Do not take `city: String` (forces `"New York".to_string()` on literal callers).
   - Do not take `city: &str` when storing an owned field (forces `form.city()` callers who already own a `String` to allocate a second copy).

## Expected State
- Callers passing `"New York"` allocate once inside `city.into()`.
- Callers passing an owned `String` move it into `Parcel` with zero extra copies.
- Read-only helpers stay concise with `&str` (or `impl AsRef<str>` when accepting `TrackingCode` directly).

## Validation
- Compile workspace targets with `cargo check`.
- Exercise both literal (`"New York"`) and owned `String` arguments in unit tests via `cargo test`.

## Recovery
- If a caller passes a custom newtype (`TrackingCode`) to an `&str` parameter and hits `E0308`, either pass `code.as_str()` or widen the parameter to `impl AsRef<str>` (never add `Deref<Target = str>` to `TrackingCode`).
- If `impl Into<String>` creates type inference ambiguity on `{integer}` or generic calls, check that the argument actually implements `Into<String>` (such as `&str` or `String`).
