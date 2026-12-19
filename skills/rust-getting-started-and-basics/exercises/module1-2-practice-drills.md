# Modules 1–2 Practice Drills & Front-Desk CLI Capstone

> **Provenance Note (Inferred / Generator-Created):** The video course demonstrates compiler errors, panics, and CXB Parcels CLI workflows directly, without standalone graded exercises. The drills, progressive hints, and capstone below are **generator-created adaptations** grounded strictly in Modules 1–2 concepts. Complete your attempt before opening `solutions/module1-2-solutions-and-rubric.md`.

## Retry Loop Workflow

Follow this loop for every drill and the capstone:

1. Write or edit your code in a Cargo project (`cargo new drill_project`).
2. Run `cargo check`.
3. If errors appear, fix **only the first error** using the 5-step diagnostic method (kind/code, `file:line:col`, `^^^^^^`, `---` why, `rustc --explain <CODE>`), verify `help:` suggestions against your domain intent, and re-run `cargo check`.
4. Run `cargo run` to test both valid and invalid inputs.
5. If stuck, reveal **one hint tier at a time** below before checking `solutions/module1-2-solutions-and-rubric.md`.

---

## Drill 1: Triage `E0308` and `E0384` Compiler Diagnostics

**Goal:** Given the broken snippet below, predict both compiler errors before running `cargo check`, then fix them cleanly without breaking domain intent (`1250` g updated by `+50` g, price `$4.50`).

```rust
fn main() {
    let weight: u32 = "1250";
    weight = weight + 50;
    let price: f64 = 4; // meant $4.50
    println!("Weight: {} g, Price: {}", weight, price);
}
```

### Success Criteria
- `cargo check` passes with zero errors and zero warnings.
- Output uses whole grams (`1300 g`) and whole cents (`450` formatted as `$4.50`) rather than accepting a wrong float literal like `4.0`.

### Progressive Hints
- **Hint 1:** Notice why `"1250"` fails (`&str` vs `u32`, `E0308`) and why `weight = ...` fails without `mut` or shadowing (`E0384`).
- **Hint 2:** Revisit how Modules 1–2 store money safely without `f64` (`u32` whole cents) and format dollars/cents with `/` and `%`.

---

## Drill 2: Overflow-Safe Counter & Explicit Narrowing Check

**Goal:** A depot shelf counter starts at `let count: u8 = 255;`.
1. Demonstrate why `count + 1` behaves differently under `cargo run` (`dev`) vs `cargo build --release`.
2. Rewrite the increment using an explicit overflow method that prevents silent wraparound and prints whether the shelf is full or incremented.
3. Convert a `u16` batch size (`let batch: u16 = 300;`) to `u8` safely so `300` is rejected rather than silently truncated to `44`.

### Success Criteria
- No silent `as` truncation (`300u16 as u8`).
- Overflow and narrowing failures are handled or surfaced explicitly rather than silently wrapping to `0` or `44`.

### Progressive Hints
- **Hint 1:** Compare `checked_add`, `saturating_add`, and `wrapping_add`; recall `checked_add` returns `Option<u8>` (`Some(v)` / `None`) while `saturating_add` clamps at `255`.
- **Hint 2:** Use `u8::try_from(batch)` (which returns `Result`) instead of `batch as u8`, and `match` on `Ok`/`Err`.

---

## Drill 3: Exhaustive `match` Tiers & Function Return Semicolon (`E0308`)

**Goal:** Write `fn price_for(weight: u32) -> u32` using Lecture 10's price-band table (`0..=999 => 450`, `1_000..=4_999 => 790`, `5_000..=19_999 => 1490`, `20_000+ => 2900`), and fix the classic trailing-semicolon bug in `fn double(n: u32) -> u32 { n * 2; }`.

### Success Criteria
- `match` covers every `u32` value without `E0004`.
- `price_for(2_400)` returns `790` and `double(21)` returns `42`.

### Progressive Hints
- **Hint 1:** In `match`, use inclusive ranges `start..=end` and end with `_ => 2900` so `u32` is exhaustive.
- **Hint 2:** Check whether the last line inside `price_for` or `double` has a semicolon `;` turning the return value into `()`.

---

## Capstone: CXB Parcels Front-Desk Pricing CLI

**Goal:** Combine Modules 1–2 into a complete interactive CLI (`cargo new cxb_desk_cli`) that:
1. Prompts the depot clerk for a parcel weight in grams inside a `loop`.
2. Reads stdin using `std::io`, trims whitespace, and parses to `u32` with `match`—re-prompting cleanly on typos like `"1.2 kg"` or `"-5"` instead of panicking with `InvalidDigit`.
3. Computes the parcel price in whole cents via `price_for(weight)` and prints the formatted dollar total (`$dollars.cents`, e.g., `$7.90` for `2400` g).
4. Formats a multi-line parcel receipt using a helper function (preferring `fn` over a custom `macro_rules!`, while demonstrating `{:02}` zero-padding).

### Capstone Success Criteria
- Compiles cleanly (`cargo check`) with zero warnings.
- Typing `abc`, `-5`, or `1.2 kg` prints a retry prompt and keeps running without panicking.
- Typing `2400` (with surrounding spaces or newline) breaks out of the loop and prints `$7.90` (or `$4.50` for `500` g, `$4.05` if testing `405` cents zero-padding).
- Only after completing your attempt, verify your work against `solutions/module1-2-solutions-and-rubric.md`.
