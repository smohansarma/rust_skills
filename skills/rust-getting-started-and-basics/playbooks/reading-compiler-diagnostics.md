# Reading Rust Compiler Errors and Warnings (5-Step Triage)

## Learning Objectives

- Read a structured `rustc` / `cargo check` diagnostic top-to-bottom using the 5-step method.
- Explain why Rust refuses implicit string-to-number coercion on `let weight: u32 = "1200";` (`E0308`).
- Apply `rustc --explain <CODE>`, fix-first triage, `help:` domain verification, and warning discipline.

## Why Error-Reading Is a Core Skill

In Rust you spend more time reading compiler messages than in most languages because `rustc` catches mistakes before users ever see them. Treat every compiler error as a note from a thorough reviewer who inspected every line—read it slowly from top to bottom.

## Case Study: `E0308` Type Mismatch

Consider this `src/main.rs` snippet:

```rust
fn main() {
    let weight: u32 = "1200";
    println!("CXB-1042 {} g", weight);
}
```

`u32` specifies an unsigned whole number (`>= 0`), while anything wrapped in double quotes is text (`&str`). Running `cargo check` produces:

```text
error[E0308]: mismatched types
 --> src/main.rs:2:23
  |
2 |     let weight: u32 = "1200";
  |                 ---   ^^^^^^ expected `u32`, found `&str`
  |                 |
  |                 expected due to this
  |
For more information about this error, try `rustc --explain E0308`.
error: could not compile `cxb-parcels` (bin "cxb-parcels") due to 1 previous error
```

### Why Doesn't Rust Guess `"1200"` -> `1200`?

Implicit string-to-number guesses can hide silent bugs (for example, `"1,200"` becoming `1` or `"12.00"` truncating to `12`). Rust requires you to state your intent explicitly by removing quotes (`let weight: u32 = 1200;`) or parsing intentionally.

## Operational Playbook: The 5-Step Error Reading Sequence

1. **What kind:** Read the error headline and code (`error[E0308]: mismatched types`).
2. **Where:** Read the file, line, and column (`src/main.rs:2:23` — line 2, column 23).
3. **The spot:** Look at the `^^^^^^` carets (`expected 'u32', found '&str'`).
4. **Why:** Trace the secondary `---` annotation (`expected due to this` pointing back to `u32`).
5. **More info:** Run `rustc --explain E0308` to view a full explanation and minimal examples.

## Recovery & Triage Rules

1. **Fix the first error first:** When multiple compiler errors print at once, fix the top error and re-run `cargo check`—one root mistake frequently triggers cascading errors below it.
2. **Verify `help:` suggestions against domain intent:** Compiler `help:` hints know Rust's type rules, **not** your business intent. For example, on `let price: f64 = 12;`, `rustc` reports `E0308` (`expected 'f64', found integer`) and suggests `help: use a float literal` (`12.0`). If the parcel label actually meant `$12.50`, blindly accepting `12.0` introduces a pricing bug!
3. **Never ignore compiler warnings:** Unlike errors, warnings allow the build to succeed, but they flag suspicious code (such as unused variables) that often reveals a real bug.

## Retrieval & Transfer Check

- **Retrieval prompt:** List the five parts of a Rust compiler diagnostic in reading order, and explain what `---` (`expected due to this`) shows.
- **Transfer prompt:** `cargo check` prints 6 errors starting with `E0308` on line 4. Should you debug error #6 first, or fix error #1 and re-check? Why?
