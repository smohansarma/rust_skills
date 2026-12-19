# Chapter 8: Conversions (`From`/`Into`), `Deref`, `AsRef`, and `Cow<'_, str>`

## User Job
Design ergonomic Rust APIs that avoid unnecessary allocations using `From`/`Into`, understand `Deref` coercion (and when not to implement `Deref`), accept borrowed or owned inputs via `AsRef<str>` / `impl Into<String>`, and use `Cow<'_, str>` for conditional allocation.

## Learning Objectives
- Implement `From` so Rust supplies the blanket `Into` conversion automatically.
- Explain `Deref` (`Target` types for `String`, `Vec<T>`, `Box<T>`) and multi-step deref coercion in arguments and method calls.
- Explain why domain newtypes like `TrackingCode` should expose `.as_str()` rather than implementing `Deref<Target = str>`.
- Choose accurately between `&str`, `impl Into<String>`, `impl AsRef<str>`, and `Cow<'_, str>`.

## `From` and `Into`
`From` and `Into` convert between types. Implementing `From<ParseIntError> for ParcelError` automatically grants `ParseIntError` a `.into()` method returning `ParcelError` via the standard library's blanket implementation. **Standard idiom:** Always implement `From` manually and let Rust provide `Into`.

## `Deref` and Deref Coercion
A type implements `Deref` to declare its underlying `Target` type:
- `String` (`ptr`, `len`, `cap`) has `type Target = str;`
- `Vec<T>` has `type Target = [T];`
- `Box<T>` has `type Target = T;`

**Deref coercion** automatically converts references across one or more `Deref` steps:
- `&String` -> `&str` (so `print_label(code: &str)` accepts `&code` where `code: String`).
- `&Vec<Parcel>` -> `&[Parcel]` (so `total_weight(&[Parcel])` accepts `&parcels`).
- `&Box<Parcel>` -> `&Parcel` (so `print_weight(&Parcel)` accepts `&boxed_parcel`).

Method calls follow the same rule—calling `.trim()` on a `String` works because Rust derefs `String` to `str`, where `trim` is defined.

## Warning: Do Not Implement `Deref` on Domain Newtypes
`Deref` is designed for pointer-like smart pointers (`String`, `Vec`, `Box`). Do **not** implement `Deref<Target = str>` on a domain type such as `TrackingCode` just to avoid writing `.as_str()`: doing so leaks every `str` method onto `&TrackingCode` and obscures what `TrackingCode` represents. Keep an explicit `.as_str()` method instead.

## `AsRef<T>` for Owned and Borrowed Inputs
Deref coercion only applies to references (`&TrackingCode` -> `&str` if `Deref` existed), not owned values. `AsRef<T>` lets functions accept **both references and owned values** by lending them as `&T`:

```rust
impl AsRef<str> for TrackingCode {
    fn as_ref(&self) -> &str {
        &self.0
    }
}

fn in_new_york(code: impl AsRef<str>) -> bool {
    code.as_ref().ends_with("-NY")
}
```

`in_new_york` accepts `&str`, `String`, `&String`, `TrackingCode`, and `&TrackingCode`.

## Constructors Taking `impl Into<String>` (`Parcel::new`)
When a constructor must **store an owned `String`**, neither `String` nor `&str` is optimal for all callers:
- Taking `city: String` forces callers holding `"New York"` literals to write `.to_string()`.
- Taking `city: &str` forces callers who already own a `String` (such as `form.city()`) to pay for an unnecessary copy.

Taking `city: impl Into<String>` and calling `city.into()` lets string literals allocate once while owned `String` values move in with **zero copies**.

## Parameter Selection Guide
- Take **`&str`** when only reading text.
- Take **`impl Into<String>`** when storing owned text.
- Take **`impl AsRef<str>`** when reading text and also accepting custom domain types like `TrackingCode`.

## `Cow<'_, str>` (Clone on Write)
When a function might return a slice unchanged or allocate a modified string depending on runtime content, return `Cow<'_, str>` (`Cow::Borrowed(&str)` or `Cow::Owned(String)`):

```rust
use std::borrow::Cow;

fn normalized_city(city: &str) -> Cow<'_, str> {
    let name = city.trim();
    if !name.chars().any(char::is_lowercase) {
        Cow::Borrowed(name)
    } else {
        Cow::Owned(name.to_uppercase())
    }
}
```

The `'_` lifetime ties the borrowed variant to `city`. Callers treat `Cow<'_, str>` just like `&str` via `Deref`, and calling `.into_owned()` yields a `String`—allocating only if the runtime value was `Cow::Borrowed`.

## Common Misconceptions
- **Misconception:** `Into` should be implemented directly when converting custom errors.  
  **Correction:** Implement `From<Source> for Target`; Rust gives `Into` for free.
- **Misconception:** `Cow<'_, str>` always avoids allocation.  
  **Correction:** Runtime input determines whether `Cow::Borrowed` (zero allocation) or `Cow::Owned` (allocates) is returned.

## Retrieval & Transfer Prompts
- **Retrieval:** Why does `Parcel::new(city: impl Into<String>)` outperform both `city: String` and `city: &str` across mixed callers, and why should `TrackingCode` prefer `.as_str()` and `AsRef<str>` over `Deref<Target = str>`?
- **Transfer:** Suppose `trim_prefix(code: &str) -> Cow<'_, str>` strips `"CXB-"` if present or returns a `String` with `"CXB-"` prepended if missing. Which variant (`Borrowed` vs. `Owned`) is returned in each branch?
