# Shipping & Adoption Recap (`u-95-02`)

> **User job:** Review the Module 13 multi-target shipping and adoption rules connecting static `musl` containers, browser WASM, `#![no_std]`, batched `PyO3`, and bounded trials.

## Multi-Target Delivery Summary

1. **Static `musl` containers:** Compile `x86_64-unknown-linux-musl` (~9.8 MB binary shown in recap / ~6 MB minimal `FROM scratch` build), bind `0.0.0.0:8080`, run as non-root, and handle `SIGTERM`.
2. **Browser WASM & `#![no_std]`:** Share pure domain logic via `wasm32-unknown-unknown` (`wasm-bindgen` / `wasm-pack`) for the web calculator, and keep shared crates within `core` + `alloc` so `#![no_std]` firmware boundaries can reuse them.
3. **Batched `PyO3` over the C ABI:** Build `cdylib` modules with `maturin develop --release`, pass whole lists (`price_all`) across the boundary once instead of calling Rust per row, and release the GIL for pure-Rust work.
4. **Adoption evaluation:** Weigh what Rust removes, what it leaves behind, and what it costs—and validate adoption through small, measurable, timeboxed trials.
