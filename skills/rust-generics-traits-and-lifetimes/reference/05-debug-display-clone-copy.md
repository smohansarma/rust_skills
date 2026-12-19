# Reference: `Debug` vs. `Display` and `Clone` vs. `Copy`

## User Job
Select the right formatting trait (`Debug` vs. `Display`) and duplication trait (`Clone` vs. `Copy`) for any Rust type.

## Formatting Lookup
| Trait | Format Specifier | Audience | Derivable? | CXB Parcels Example |
| :--- | :--- | :--- | :--- | :--- |
| `Debug` | `{:?}` | Developers / logs | Yes (`#[derive(Debug)]`) | `ParcelError::TooHeavy(34500)` prints `TooHeavy(34500)` |
| `Display` | `{}` | End users / UI | **No** (manual `impl`) | Human-readable error message tailored by the author |

## Duplication Lookup
| Trait | Mechanism | Heap Fields (`String`, `Vec`) Allowed? | Supertrait Requirement |
| :--- | :--- | :--- | :--- |
| `Clone` | Explicit `.clone()` call | Yes (deeply duplicates heap buffers) | None |
| `Copy` | Implicit trivial byte copy on assignment/pass | **No** (`Parcel` cannot be `Copy` because of `String`) | **Requires `Clone`** |

## Decision Rules
- Derive `Debug` on virtually all types; implement `Display` manually for user-facing errors and domain values.
- Derive `Copy, Clone` on small inline-byte types (`u32`, `usize`, small `Copy`-only structs), and derive `Clone` alone on structs owning `String` or `Vec` fields like `Parcel`.
