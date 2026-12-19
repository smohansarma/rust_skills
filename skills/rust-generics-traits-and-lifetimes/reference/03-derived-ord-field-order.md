# Reference: Derived `Ord` Field Evaluation Order

## User Job
Predict the exact sorting behavior of `#[derive(PartialOrd, Ord)]` on multi-field and newtype structs without writing a manual `Ord` implementation.

## Evaluation Rule
`#[derive(Ord)]` compares struct fields **sequentially in the exact order they are declared** in the struct definition:
1. Compare field 1; if not equal, return that ordering immediately.
2. Only if field 1 is equal, move to field 2, and so on.

## CXB Parcels Examples
- **Multi-field struct (`ShelfSpot`):**
  With fields declared as `{ aisle, shelf, bin }`:
  - `(aisle: 4, shelf: 2, bin: 9)` vs. `(aisle: 4, shelf: 7, bin: 1)`:
    `aisle` ties (`4 == 4`), then `shelf` decides (`2 < 7`), so `(4, 2, 9)` sorts before `(4, 7, 1)` without inspecting `bin`.
- **Single-field newtype (`TrackingCode`):**
  `TrackingCode` wraps a single text field formatted as `CXB-` + five digits (e.g., `CXB-01042-NY`, `CXB-48213-NY`). Because zero-padded fixed-width digits align lexicographical order with numeric order, derived `Ord` matches numeric tracking order.

## Decision Rule
Put the most significant sort key first in the struct declaration if relying on `#[derive(Ord)]`; otherwise implement `Ord` manually.
