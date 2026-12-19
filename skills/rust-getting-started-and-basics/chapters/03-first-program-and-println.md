# Your First Rust Program: `.rs` Files, `fn main()`, and `println!`

## Learning Objectives

- Identify the `.rs` source extension and explain the role of `fn main()` as the entry point of every Rust executable.
- Distinguish `println!` (a macro, marked by `!`) from ordinary functions at a beginner level.

## Anatomy of `main.rs`

Rust source code is plain text saved in `.rs` files (such as `main.rs`). Every runnable Rust program begins executing inside the `main` function—a named block of code declared with `fn main()`:

```rust
fn main() {
    println!("CxB Parcels CXB-1042");
}
```

When compiled and executed, this prints:

```text
CXB Parcels CXB-1042
```

## Why `println!` Ends with `!`

- `println!` prints a line of text to the terminal.
- The trailing `!` tells you it is a **macro** (code that writes more code for you at compile time), not an ordinary function.
- At this stage you can treat `println!("...");` as your standard print command; Chapter 10 explains why `println!` is a macro and how `macro_rules!` works.

## Retrieval & Transfer Check

- **Retrieval prompt:** What file extension do Rust source files use, where does execution always start, and what does the `!` on `println!` signify?
- **Transfer prompt:** Write a minimal `main.rs` that prints `"CXB-1042 Emma Carter 2.4 kg"` using the entry point and print macro introduced here.
