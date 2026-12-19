# Module 1 Synthesis & Toolchain Quick Reference

## Core Mental Model Recap

1. **Why Rust exists:** Manual memory management in languages like C causes crashes and security holes, while garbage collectors prevent most of those bugs at the cost of runtime CPU, pauses, and memory overhead. Rust enforces memory rules at **compile time** so programs stay both fast and safe.
2. **Compilation & terminal:** `rustc` compiles `.rs` source (`main.rs`) into a native executable (`main`) from the terminal. `pwd`, `ls`, and `cd` navigate folders; the shell locates bare commands via `PATH`; missing-file errors (`os error 2`) usually mean your terminal is in the wrong folder.
3. **`rustup`, releases, and editions:**
   - Rust is installed and updated via **`rustup`**.
   - Stable releases ship every **6 weeks**, with patch/fix releases in the third digit (e.g., `1.98` Sep 18 -> `1.99` Oct 30 -> `1.100` Dec 11 -> `1.100.1` fix release).
   - Pin team/CI compiler versions in `rust-toolchain.toml`:
     ```toml
     [toolchain]
     channel = "1.100.1"
     ```
   - **Editions** (new projects use `"2024"` in `Cargo.toml`) select language rules separately from the installed compiler version.

## Command Cheatsheet

| Task | Command |
| :--- | :--- |
| Check installed tools | `rustc --version` / `cargo --version` |
| Create a Cargo project | `cargo new <name>` |
| Fast syntax/type/borrow check | `cargo check` |
| Build and run (dev profile) | `cargo run` |
| Optimized build for shipping/benchmarks | `cargo build --release` |
| Explain a compiler error code | `rustc --explain E0308` |
| Check / change terminal directory | `pwd`, `ls`, `cd <dir>`, `cd ..` |
