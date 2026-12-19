# Control Flow (`if`, `match`, Loops), Functions, and Output Formatting

## Learning Objectives

- Use `if` as a value-returning expression with strictly `bool` conditions and matching branch types (`E0308`).
- Write exhaustive `match` expressions with inclusive range patterns (`..=`) and understand `E0004`.
- Choose appropriately between `loop` (with `break <value>`), `while`, and `for` (`..` vs `..=` and direct array iteration).
- Define functions with explicit parameter/return types, implicit returns, and avoid the trailing-semicolon unit `()` pitfall (`E0308`), then format output with `{}` (`Display`) vs `{:?}` (`Debug`).

## Conditionals: `if` and `match`

### `if` Requires `bool` and Is an Expression

- **Strict `bool` condition:** Unlike Python or JavaScript, numbers are **not** truthy in Rust (`if weight` is a compile error). You must write an explicit boolean comparison such as `if weight > 20_000 { label.push_str(" HEAVY"); }`.
- **`if` returns a value:** When each branch ends with an expression without a trailing semicolon, `if` evaluates to that value:
  ```rust
  let handling = if weight > 20_000 { "HEAVY" } else { "STANDARD" };
  ```
- **Matching branch types (`E0308`):** Both branches of an `if` expression must return the same type. Returning text from `if` and a number from `else` triggers `E0308: if and else have incompatible types`.

### `match` Expressions, Inclusive Ranges, and Exhaustiveness (`E0004`)

When choosing among more than two cases, `match` compares a value from top to bottom against pattern-code **arms** (`pattern => result`) and runs the first matching arm:

```rust
let weight: u32 = 2_400;
let cents = match weight {
    0..=999 => 450,
    1_000..=4_999 => 790,
    5_000..=19_999 => 1490,
    _ => 2900,
};
```

![match inclusive range price bands](../assets/vis-08-match-price-bands-range.png)

- **Inclusive ranges (`start..=end`):** Include both endpoints (`0..=999`, `1_000..=4_999`), making price-band boundaries clean and gap-free.
- **Exhaustiveness (`E0004`):** `match` must cover every possible value of the matched type. Because `u32` spans `0` to `4_294_967_295`, omitting the catch-all wildcard arm `_` triggers `error[E0004]` (*non-exhaustive patterns*), with the compiler reporting which values remain uncovered. *(In Module 4, exhaustiveness checking becomes a core safety tool when matching parcel-status enums.)*

> **Note on course slide examples:** Illustrative pricing constants vary slightly across lectures while demonstrating identical Rust semantics: Lecture 10 uses `1_000..=4_999 => 790` (`$7.90`), Lecture 11's simplified `price_for` uses `0..=2000 => 450` (`$4.50` for `1200` g), and Lecture 12's terminal shows `$4.20` for `1200` g.

## Loops: `loop`, `while`, and `for`

| Loop | Best Used When | Key Feature / Caveat |
| :--- | :--- | :--- |
| **`loop`** | Iteration count is unknown upfront; you want to break with a computed value | `break <value>` returns a value from the `loop` expression:<br>`let free = loop { if shelf[slot].is_empty() { break slot } slot += 1; };`<br>*(Caveat: this index loop assumes a free slot exists and would panic out of bounds if full; Module 6 covers safer collection/iterator patterns.)* |
| **`while`** | Repeating while a boolean condition stays true | Useful e.g. loading parcels into a delivery van while remaining weight capacity allows |
| **`for`** | Iterating over ranges or fixed/known collections (**most common Rust loop**) | `1..=3` is inclusive (`1, 2, 3`); `0..3` is exclusive (`0, 1, 2`, matching 3-element array indices). Iterating directly over an array (`for code in shelf { println!("{}", code); }`) prevents out-of-bounds reads because it stops at the last item. |

## Functions (`fn`) and the Trailing Semicolon Pitfall

Functions package reusable code under a `snake_case` name with explicit parameter and return types (`-> ReturnType`):

```rust
fn price_for(weight: u32) -> u32 {
    match weight {
        0..=2000 => 450,
        _ => 820,
    }
}
```

Key rules:
1. **Explicit boundary types:** Rust infers types *inside* functions, **never** at function signatures—every parameter and return type must be annotated so the signature acts as a clear contract.
2. **Implicit return vs. `return`:** The final expression in a function body is returned automatically without `return`; use `return` only for early exits.
3. **Trailing semicolon `E0308` pitfall:** Ending the final line with `;` turns an expression into a statement returning **unit `()`** (no value):
   ```rust
   fn double(n: u32) -> u32 {
       n * 2; // E0308: expected `u32`, found `()`
   }
   ```
   Removing `;` (`n * 2`) returns `42` for `double(21)`.

## Formatting Output: `Display` (`{}`) vs. `Debug` (`{:?}`)

- **Named placeholders & zero-padding:** `println!("Price: ${dollars}.{rest:02}");` prints `5` cents as `05` (`$4.50` for `450` cents).
- **`{}` (`Display`) vs. `{:?}` (`Debug`):** Plain `{}` uses user-facing `Display` formatting; `{:?}` uses developer-facing `Debug` formatting. Tuples (`let parcel = (1200, true);`) and arrays lack a single user-facing `Display` representation, so `println!("{parcel}");` is rejected by the compiler—use `{:?}` (`println!("{parcel:?}");`) to inspect them during development.

## Common Misconceptions

- **Misconception:** *"Adding a semicolon at the end of the last line of a function is just style."*
  **Correction:** In Rust, omitting `;` returns the expression's value; adding `;` turns it into a statement returning `()` and triggers `E0308`.
- **Misconception:** *"`0..3` includes `3`."*
  **Correction:** `0..3` is exclusive (`0, 1, 2`); write `0..=3` or `1..=3` when you want the upper bound included.

## Retrieval & Transfer Check

- **Retrieval prompt:** Why does `fn double(n: u32) -> u32 { n * 2; }` fail with `E0308`, and why does `println!("{parcel}");` fail on `let parcel = (1200, true);`?
- **Transfer prompt:** Write a `match` expression returning `"Small"`, `"Medium"`, or `"Large"` for parcel weights (`0..=999`, `1_000..=4_999`, and everything larger) without triggering `E0004`.
