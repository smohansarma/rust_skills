# Reference: `From` and `Into` Type Conversions

## User Job
Follow Rust's standard conversion idiom when writing error conversions and type adapters.

## Quick Reference
- `From<T>` and `Into<U>` are reciprocal conversion traits in `std::convert`.
- **Blanket rule:** Implementing `From<A> for B` automatically provides `impl Into<B> for A` via the standard library.

## CXB Parcels Pattern
Implementing `From<ParseIntError> for ParcelError`:
- Allows a `ParseIntError` value to call `.into()` and convert directly into `ParcelError`.
- Enables `?` propagation in functions returning `Result<_, ParcelError>`.

## Decision Rule
Always implement **`From`** manually and rely on the blanket **`Into`** implementation—never implement `Into` manually when `From` is possible, and accept `impl Into<T>` in generic caller parameters (such as `Parcel::new`) when callers hold either source or target types.
