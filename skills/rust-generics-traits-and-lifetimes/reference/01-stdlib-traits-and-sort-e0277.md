# Reference: Core Standard Library Trait Map and `Vec::sort` (`E0277`)

## User Job
Look up which standard library traits appear on almost every Rust type and resolve `error[E0277]` when calling `Vec::sort`.

## Quick Reference: Common Standard Library Traits
In CXB Parcels, a small set of standard traits unlocks almost all day-to-day capabilities (`TrackingCode` derives five standard traits; `ParcelError` implements `Display` and `From` manually):

| Trait | Capability Unlocked | Typical Derivation / Implementation |
| :--- | :--- | :--- |
| `Debug` | `{:?}` developer formatting | `#[derive(Debug)]` |
| `Display` | `{}` human-facing formatting | Manual `impl Display` |
| `Clone` | Explicit `.clone()` deep copy | `#[derive(Clone)]` |
| `Copy` | Implicit bitwise stack copy | `#[derive(Copy, Clone)]` (inline bytes only) |
| `PartialEq` / `Eq` | `==` / `!=` and total reflexivity | `#[derive(PartialEq, Eq)]` |
| `Hash` | Hashing for `HashMap` / `HashSet` keys | `#[derive(Hash, PartialEq, Eq)]` |
| `PartialOrd` / `Ord` | `<`, `>` and total ordering for `.sort()` | `#[derive(PartialOrd, Ord, PartialEq, Eq)]` |
| `Default` | Default values (`..Default::default()`, `mem::take`) | `#[derive(Default)]` or manual `impl Default` |
| `From` / `Into` | Explicit infallible type conversion | Implement `From`; get `Into` free |
| `Drop` | Scope-exit cleanup | Automatic except external resources |

## Decision Rule: Resolving `Vec::sort` `E0277`
- **Symptom:** Calling `codes.sort()` on `Vec<TrackingCode>` fails `cargo check` with `error[E0277]`.
- **Cause:** `Vec::sort` requires total ordering (`Ord`), not merely `PartialOrd`.
- **Fix:** Add `PartialOrd, Ord` (alongside `PartialEq, Eq`) to `#[derive(...)]` on `TrackingCode`—or implement `Ord` manually if field order differs from desired sort order.
