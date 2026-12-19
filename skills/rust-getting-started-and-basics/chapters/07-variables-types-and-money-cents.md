# Variables, Immutability, Compound Types, and Safe Numeric/Money Modeling

## Learning Objectives

- Declare variables with `let`, explain default immutability (`E0384`), and distinguish **`mut`** from **shadowing** and **`const`**.
- Use primitive (`bool`, `char`) and compound (**tuple**, **array**) types and explain Rust's compile-time and runtime array bounds checks.
- Select appropriate signed (`i*`), unsigned (`u*`), `usize`, and `f64` types, and explain why **weights use whole grams (`u32`)** and **money uses whole cents (never `f64`)**.

## Variables, Type Inference, Immutability, Shadowing, and `const`

### `let` Bindings & Type Inference

`let` binds a name to a value (`let weight = 1200;` for a front-desk scale reading `1200 g`). When you omit the type annotation, Rust uses **type inference** at compile time—for `let weight = 1200;`, `rustc` infers `i32` (seen in `rust-analyzer` as `let weight: i32 = 1200;`).

### Immutability by Default (`mut` and `E0384`)

Every Rust variable is **immutable** by default unless you write `mut` after `let`. Reassigning an immutable variable triggers `error[E0384]`:

```rust
fn main() {
    let weight = 1200;
    weight = 1350; // error[E0384]: cannot assign twice to immutable variable `weight`
}
```

Default immutability makes long functions easier to read: you can trust most bindings keep their initial value, and only `mut` bindings can change.

### Shadowing vs. `mut`

**Shadowing** reuses an existing name with a fresh `let` binding (`let weight = weight + 50;`), creating a brand-new variable that hides the previous one from that point forward. Unlike `mut`, shadowing can **change the variable's type**—ideal when converting text input into a number:

```rust
let weight = "1250"; // &str
let weight: u32 = weight.parse().unwrap();
```

### Constants (`const`)

`const` declares a value that can never change (for example, a maximum parcel weight of `30_000` g). Rules for `const`:
- Must **always** include an explicit type annotation (unlike `let`).
- Uses `UPPERCASE` names by convention.
- Numeric literals can include `_` digit separators (`30_000`), which Rust ignores when compiling. *(Note: exact `const` code line was between sampled visual frames; the rules above are directly verified from narration.)*

## Primitives and Compound Types

| Type | Definition / Syntax | Example |
| :--- | :--- | :--- |
| `bool` | Holds `true` or `false` | `let fragile: bool = false;` |
| `char` | Single Unicode character in single quotes (any language or emoji) | `'A'`, `'ü'`, `'📦'` |
| **Tuple** `(T1, T2, ...)` | Fixed number of values that may have **different** types; read by `.0`/`.1` or destructured in `let` | `let parcel: (i32, bool) = (1250, true);` |
| **Array** `[T; N]` | Fixed number of values that must **all share the same type**; zero-indexed (`shelf[0]`..`shelf[2]`) | `let shelf: [u32; 3] = [1250, 800, 2100];` |

### Array Bounds Safety

Indexing past the end of an array is prevented in Rust:
- A **constant** out-of-bounds index is caught at **compile time**.
- A **dynamic** out-of-bounds index (such as `let slot = scan_slot(); // returns 3` on `shelf: [u32; 3]`, then `shelf[slot]`) triggers a clean **runtime panic** (`index out of bounds` reporting the length and index), preventing C-style silent out-of-bounds memory reads.

## Numbers: Families, `usize`, Weights, and Money

Every number in Rust has a static type that determines its **memory footprint** and **valid value range**:

- **Unsigned (`u*`):** `u8`, `u16`, `u32`, `u64`, `u128` — non-negative whole numbers only (`u8`: `0..=255`; `u32`: `0` up to ~4 billion).
- **Signed (`i*`):** `i8`, `i16`, `i32`, `i64`, `i128` — whole numbers that can be negative or positive.
- **Default integer type:** When context does not constrain an integer literal, Rust defaults to **`i32`**.
- **`usize`:** Matches the computer's pointer/architecture width (`64` bits on most systems); used for collection lengths and index positions (e.g., `length: 5`, `position: 2` on a 5-slot parcel shelf `0..4`).
- **`f64`:** Default floating-point type for numbers with decimal points.

### Domain Modeling Rules: Scaled Whole Units Over Floats

1. **Weights in whole grams (`u32`):** Because parcel weights are never negative and never reach 4 billion grams, store `weight: u32` as whole grams (`1250` g) rather than `1.25` kg as `f64`.
2. **Money warning (`f64` is buggy for money):** Floating-point numbers like `f64` cannot represent most decimal fractions accurately—`0.1 + 0.2` produces `0.30000000000000004`, creating real financial bugs.
3. **Store money as whole cents:** Represent prices as whole cents in an integer (`let price: u32 = 450;` for `$4.50`), and format as dollars only when displaying!

## Common Misconceptions

- **Misconception:** *"`let mut x = "1250"; x = x.parse().unwrap();` works because `x` is mutable."*
  **Correction:** `mut` lets you change a variable's *value*, not its *type*. Use **shadowing** (`let x: u32 = ...`) to change types.
- **Misconception:** *"Using `f64` for prices is standard because prices have two decimal places."*
  **Correction:** Binary floats introduce representation error (`0.1 + 0.2 != 0.3`). Store prices in whole cents (`u32`) instead.

## Retrieval & Transfer Check

- **Retrieval prompt:** Why does `let weight = 1200; weight = 1350;` fail with `E0384`, and how do tuples differ from arrays?
- **Transfer prompt:** Design the Rust bindings for a parcel shelf holding 3 parcel weights in grams and one `$7.90` price tag. Which types should you pick and why?
