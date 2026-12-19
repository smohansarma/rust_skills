# How Rust Macros Work (`println!`, `vec!`, `format!`, `macro_rules!`) vs. Functions

## Learning Objectives

- Explain why `println!` must be a macro rather than an ordinary function.
- Identify two other common standard-library macros (`vec!`, `format!`) and read a simple `macro_rules!` definition.
- Apply the decision rule for choosing regular functions over custom macros.

## Why `println!` Is a Macro

Ordinary Rust functions take a **fixed number of arguments** with **fixed parameter types**. `println!` is a macro (marked by `!`) because it:

1. Accepts **arbitrary argument counts and types**, and
2. Expands at compile time into ordinary Rust code while **verifying that every `{}` placeholder matches the supplied arguments** before the program runs.

## Common Standard-Library Macros

- **`vec!`** — creates growable lists (covered in detail in Module 6):
  ```rust
  let weights = vec![1200, 800, 3100];
  ```
- **`format!`** — returns formatted text as a `String` instead of printing to the terminal:
  ```rust
  let text = format!("${dollars}.{rest:02}");
  ```

## How Declarative Macros (`macro_rules!`) Look

Declarative macros are defined with `macro_rules!`, matching expression placeholders (`$var:expr`) and repetitions (`$(...),*`):

```rust
macro_rules! label {
    ($($line:expr),*) => {
        $( println!("| {}", $line); )*
    };
}

label!("CXB-1042", "Emma Carter", "$4.50");
```

At compile time, `label!(...)` expands into three `println!("| {}", ...)` calls.

## Decision Rule: Prefer Functions Over Custom Macros

**Prefer normal functions over custom `macro_rules!` whenever a function can do the job.** Functions are easier to read, enforce clear type signatures, and produce clearer compiler errors. Reserve custom macros for the rare cases ordinary functions cannot express (such as variadic compile-time checked arguments).

## Retrieval & Transfer Check

- **Retrieval prompt:** Give two reasons `println!` cannot be written as an ordinary Rust function, and explain what `format!` returns compared to `println!`.
- **Transfer prompt:** A teammate wants to write a `macro_rules!` macro to compute parcel pricing for a single `u32` weight. Why should you recommend a normal `fn` instead?
