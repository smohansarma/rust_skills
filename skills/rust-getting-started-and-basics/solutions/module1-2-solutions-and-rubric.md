# Modules 1–2 Solutions and Scored Rubric (After-Attempt)

> **Disclosure Notice:** Only consult this file after attempting `exercises/module1-2-practice-drills.md` (or when explicitly requesting the answer key). All exercises, solutions, and rubric weights are **generator-created (inferred)** adaptations grounded in the course's Modules 1–2 demonstrations.

---

## Solution 1: Triage `E0308` and `E0384`

- **Predicted errors:**
  1. `error[E0308]: mismatched types` on `let weight: u32 = "1250";` (`expected u32, found &str`).
  2. `error[E0384]: cannot assign twice to immutable variable 'weight'` on `weight = weight + 50;`.
- **Domain check on `price`:** If `rustc` saw `let price: f64 = 4;`, its `help:` would suggest `4.0`—which misses the `$4.50` intent and uses `f64` for money. Store `450` cents as `u32` and format with `/` and `%`.

```rust
fn main() {
    let mut weight: u32 = 1250;
    weight = weight + 50;
    let price_cents: u32 = 450;
    let dollars = price_cents / 100;
    let cents = price_cents % 100;
    println!("Weight: {} g, Price: ${dollars}.{cents:02}", weight);
}
```

*(Shadowing `let weight = weight + 50;` without `mut` is also valid.)*

---

## Solution 2: Overflow-Safe Counter & `try_from` Narrowing

```rust
fn main() {
    let count: u8 = 255;
    match count.checked_add(1) {
        Some(next) => println!("Next count: {next}"),
        None => println!("Shelf full at {count} (checked_add prevented overflow)"),
    }
    // Alternatively, count.saturating_add(1) clamps at 255.

    let batch: u16 = 300;
    match u8::try_from(batch) {
        Ok(small) => println!("Batch fits in u8: {small}"),
        Err(_) => println!("Batch {batch} exceeds u8 max (255); prevented truncation"),
    }
}
```

---

## Solution 3: Exhaustive `match` & Semicolon Fix

```rust
fn price_for(weight: u32) -> u32 {
    match weight {
        0..=999 => 450,
        1_000..=4_999 => 790,
        5_000..=19_999 => 1490,
        _ => 2900,
    }
}

fn double(n: u32) -> u32 {
    n * 2 // Removed trailing `;` so it returns u32 instead of unit ()
}
```

---

## Capstone Solution: CXB Parcels Front-Desk Pricing CLI

```rust
use std::io;

fn price_for(weight: u32) -> u32 {
    match weight {
        0..=999 => 450,
        1_000..=4_999 => 790,
        5_000..=19_999 => 1490,
        _ => 2900,
    }
}

fn format_cents(cents: u32) -> String {
    let dollars = cents / 100;
    let rem = cents % 100;
    format!("${dollars}.{rem:02}")
}

fn main() {
    let weight: u32 = loop {
        println!("Enter parcel weight in whole grams:");
        let mut input = String::new();
        io::stdin()
            .read_line(&mut input)
            .expect("Could not read input");

        match input.trim().parse() {
            Ok(grams) => break grams,
            Err(_) => println!("Invalid weight. Please enter a non-negative whole number."),
        }
    };

    let cents = price_for(weight);
    println!("Weight: {weight} g | Price: {}", format_cents(cents));
}
```

---

## Scored Rubric (100 Points Total — Inferred)

| Criterion | Points | Grounded Verification Check |
| :--- | :---: | :--- |
| **1. Clean Compilation & Diagnostic Literacy** | 20 | `cargo check` passes with 0 errors/warnings; `E0308`/`E0384` resolved without blindly accepting domain-wrong `help:` floats. |
| **2. Safe Domain Modeling (Whole Grams & Cents)** | 25 | Weight stored as `u32` grams; money stored as integer cents (`450`, `790`, etc.), never `f64`; formatted with `/` and `%` plus `:02` zero-padding. |
| **3. Overflow & Narrowing Safety** | 15 | Uses `checked_add`/`saturating_add` instead of relying on profile wraparound, and `u8::try_from` instead of lossy `as`. |
| **4. Exhaustive `match` & Function Contracts** | 20 | `price_for(weight: u32) -> u32` annotates types, uses inclusive `..=` ranges + `_` wildcard (no `E0004`), and omits trailing `;` on implicit return. |
| **5. Non-Panicking Input Retry Loop** | 20 | Uses `std::io`, `let mut input = String::new()`, `.trim().parse()`, and `loop` + `match` + `break` so `"1.2 kg"` and `"-5"` re-prompt cleanly instead of panicking. |
