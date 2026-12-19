# Rust Comments: Line (`//`), Block (`/* */`), and Doc Comments (`///`)

## Quick Reference

| Syntax | Kind | Purpose | Example from CXB Parcels |
| :--- | :--- | :--- | :--- |
| `// ...` | Single-line comment | Ignored by the compiler to end of line; explain **why** or what is planned (code already shows *what* happens) | `// Weight is added once the depot's scale is connected.` |
| `/* ... */` | Multi-line block comment | Delimited comment spanning multiple lines | `/* CXB Parcels label printer. Runs at the depot's front desk. */` |
| `/// ...` | Documentation comment | Describes public functions/items for callers; Cargo can render these into HTML documentation | `/// Makes a new parcel for one address.` above `pub fn new(code: &str, to: &str) -> Parcel` |

## Best Practice

Good comments explain **intent, constraints, or planned integration** (`// Weight is added once the depot's scale is connected.`), rather than restating the line of code literally. Use `///` directly above functions and items intended for callers so Cargo's doc tooling can surface them.

## Retrieval Check

- **Retrieval prompt:** What is the difference between `//`, `/* ... */`, and `///` in Rust, and what should a good `//` comment explain?
