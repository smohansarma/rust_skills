# Integer Overflow Behavior and Explicit Numeric Conversions (`as` vs. `try_from`)

## Learning Objectives

- Define **integer overflow** and contrast `dev` mode (panic) versus `--release` mode (silent wraparound).
- Choose among `checked_add`, `saturating_add`, and `wrapping_add` to make overflow handling explicit.
- Explain why Rust forbids mixing integer widths implicitly (`u64 + u32`) and decide when `as` is safe versus when `try_from` is required.

## Integer Overflow: `dev` Panics vs. `release` Wraparound

**Integer overflow** happens when a calculation produces a value larger than the target integer type can hold. For example, counting parcels in a `u8` (8 bits, range `0..=255`): when parcel #256 arrives, `256` needs a 9th bit (`1 00000000`) that does not fit in `u8`.

Rust's default behavior differs sharply by build profile:

| Build Profile | Default Overflow Behavior | Consequence |
| :--- | :--- | :--- |
| **`dev`** (`cargo run` / `cargo build`) | **Panics** (`attempt to add with overflow`) | Immediately halts with a runtime error |
| **`release`** (`cargo build --release`) | **Silently wraps around** (`255 + 1` -> `0`, like a trip odometer) | Subtle, hard-to-find data bugs in production |

## Making Overflow Behavior Explicit

Instead of relying on profile-dependent defaults, call explicit overflow methods (`let count: u8 = 255;`):

| Method | Behavior on Overflow (`255u8` + `1`) | Use When |
| :--- | :--- | :--- |
| `count.checked_add(1)` | Returns `Option<u8>` (`None` on overflow) | You want to detect and handle overflow *(handling `None` is covered in Module 5)* |
| `count.saturating_add(1)` | Clamps at the type maximum (`255`) | Capping at a ceiling is safe |
| `count.wrapping_add(1)` | Intentionally wraps around (`0`) | Modular wraparound is explicitly desired |

## No Implicit Numeric Coercion

Rust **never** implicitly converts or mixes distinct numeric types in arithmetic. Adding `u64` and `u32` is a compile-time error:

```rust
let weight: u32 = 1250;
let total: u64 = 5000;
let sum = total + weight; // Compile error: mismatched types
```

## Explicit Conversions: `as` vs. `try_from`

| Tool | Behavior | Decision Rule |
| :--- | :--- | :--- |
| **`as`** (e.g., `weight as u64`, `big as u8`) | Always succeeds; **silently truncates** extra upper bits when narrowing | **Only use `as` when the value is guaranteed to fit** (such as widening `u32 as u64`, or `200u16 as u8 == 200`). |
| **`try_from`** | Fallible conversion; returns an error if the value overflows the target type | **Prefer `try_from` whenever fit is not guaranteed.** |

### Critical Warning: Silent Narrowing with `as`

```rust
let big: u16 = 300;
let small = big as u8; // Truncates upper bits -> prints 44!
```

Running `cargo run` prints `44` with zero compiler error or runtime panic.

## Common Misconceptions

- **Misconception:** *"Rust always catches integer overflow with a panic."*
  **Correction:** Only `dev` builds panic on overflow by default; `--release` builds wrap silently unless you use `checked_*` / `saturating_*` / `wrapping_*`.
- **Misconception:** *"`big as u8` raises a runtime error if `big` is larger than `255`."*
  **Correction:** `as` never fails—it silently discards upper bits (`300u16 as u8 == 44`). Use `try_from` when overflow must be detected.

## Retrieval & Transfer Check

- **Retrieval prompt:** What happens when `255u8 + 1` runs under `cargo run` versus `cargo build --release`, and what do `checked_add`, `saturating_add`, and `wrapping_add` each return?
- **Transfer prompt:** You need to add a `u32` parcel weight to a `u64` daily manifest total, and separately convert a `u16` batch count to `u8` when values might exceed `255`. Which conversion (`as` or `try_from`) fits each step?
