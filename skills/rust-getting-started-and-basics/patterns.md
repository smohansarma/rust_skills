# Formatting Whole Cents with Integer Division (`/`) and Remainder (`%`)

## The Pattern

When monetary amounts are stored safely as whole cents in an integer (avoiding `f64` rounding bugs), convert cents to dollars and cents only for display using integer division (`/`) and the modulo remainder operator (`%`).

## How Integer `/` and `%` Work in Rust

- **Integer division (`/`):** Dividing two integers yields an integer quotient with any remainder truncated (`7 / 2 == 3`, not `3.5`).
- **Remainder (`%`):** Computes the leftover remainder (`7 % 2 == 1`).

## CXB Parcels Example

```rust
let price: u32 = 450; // 450 cents ($4.50)
let dollars = price / 100; // 4
let cents = price % 100;   // 50
println!("${dollars}.{cents:02}"); // prints "$4.50"
```

Using `:02` ensures single-digit cent remainders (such as `5` cents in `405`) render with a leading zero (`$4.05`) instead of `$4.5`.

## Retrieval Check

- **Retrieval prompt:** What do `405 / 100` and `405 % 100` evaluate to in Rust, and why is `:02` needed when printing `${dollars}.{cents:02}`?
