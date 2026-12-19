# Playbook 2: Conditional Zero-Copy Normalization with `Cow<'_, str>`

## User Job
Implement string normalization or transformation functions that avoid heap allocation on the fast path while still returning owned `String` values when modification is required.

## When to Use
Use this playbook when a function inspects `&str` input and returns text unchanged in the common case, allocating only when normalization or rewriting is needed (such as `normalized_city`).

## Procedure
1. **Import `std::borrow::Cow` and annotate the output lifetime with `'_`:**
   ```rust
   use std::borrow::Cow;

   pub fn normalized_city(city: &str) -> Cow<'_, str> {
       let name = city.trim();
       if !name.chars().any(char::is_lowercase) {
           Cow::Borrowed(name)
       } else {
           Cow::Owned(name.to_uppercase())
       }
   }
   ```
2. **Consume `Cow<'_, str>` ergonomically at call sites:**
   - For read-only inspection or printing, use the `Cow` directly as `&str` via `Deref` coercion.
   - When an owned `String` is needed, call `.into_owned()` (moves `Cow::Owned` directly; clones only when `Cow::Borrowed`).

## Expected State
- Already-uppercase inputs (`"NEW YORK"`) return `Cow::Borrowed` pointing into the trimmed input slice with zero heap allocation.
- Inputs containing lowercase characters (`"New York"`) return `Cow::Owned(String)`.
- Runtime input determines whether allocation occurs.

## Validation
- Run `cargo check` to confirm the `'_` lifetime properly ties `Cow<'_, str>` to `city: &str`.
- Run `cargo test` checking both fast-path (already uppercase) and normalized-path outputs, plus `matches!(normalized_city("NEW YORK"), Cow::Borrowed(_))` if verifying allocation avoidance.

## Recovery
- If `cargo check` reports missing lifetime (`E0106`) when adding more `&str` parameters, replace `'_` with an explicit `'a` tied to the specific input slice that `Cow::Borrowed` borrows from.
- If a caller tries to store `Cow<'_, str>` past the input string's scope (`E0597`), call `.into_owned()` to convert it into an independent `String`.
