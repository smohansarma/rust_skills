# Playbook: Cross-Target Core and `PyO3`

> **User job:** Share one pure-Rust core crate (`parcels-core`) across browser WebAssembly (`wasm-bindgen` / `wasm-pack`), `#![no_std]` microcontroller boundaries (`core` + `alloc`), and batched Python extensions (`PyO3` + `maturin`).

## When to Use
Use this playbook whenever business rules (such as parcel pricing or tracking-code parsing) must run identically in servers, browsers, embedded devices, or Python notebooks without duplicated implementations.

---

## Operational Playbook

### Step 1: Isolate Pure Domain Logic in `parcels-core`
1. Keep domain modules (`pricing`, `tracking_code::parse`) free of `std::fs`, `TcpStream`, threads, and clocks so they compile unchanged for `wasm32-unknown-unknown`.
2. When targeting `#![no_std]` hardware as well, restrict shared modules to **`core` and `alloc`** (`Option`, `Result`, slices, iterators, `core::fmt`, plus `Vec`/`String`/`Box` when an allocator is present), leaving `println!` and `HashMap` in OS-hosted crates.

### Step 2: Export Browser WASM via `parcels-web` (`wasm-bindgen` + `wasm-pack`)
1. Add a thin wrapper crate (`parcels-web`) targeting `wasm32-unknown-unknown` with `#[wasm_bindgen]` functions calling `parcels-core`.
2. Build `.wasm` + JS glue using `wasm-pack`.
3. In browser JS (`app.js`), `await init()` once before calling exported functions (`price_for(999)`).
4. Batch meaningful work per JS↔WASM call rather than making thousands of tiny calls across the boundary, and update the DOM from JS rather than inside WASM.
5. If targeting non-browser WASM needing files or clocks, evaluate `wasm32-wasip1` / `wasm32-wasip2` and verify runtime support for each capability first.

### Step 3: Export Python Extension via `parcels-py` (`PyO3` + `maturin`)
1. Add a workspace crate (`parcels-py`) with `[lib] name = "parcels_py"` and `crate-type = ["cdylib"]` depending on `pyo3 = "0.23"` and `parcels-core`.
2. Expose `#[pyfunction]` wrappers returning `PyResult<T>` (mapping validation errors to `ValueError`) and register them in `#[pymodule]`.
3. For large datasets (e.g., 20M CSV rows), write a **batched** `#[pyfunction]` (`price_all`) taking a `Vec` and returning a `Vec` (with failing index/item reporting) so Python crosses the C ABI once and Rust executes the loop.
4. For long pure-Rust CPU sections in multi-threaded Python apps, release the CPython GIL when not touching Python objects.
5. Compile into the active `.venv` with **`maturin develop --release`** (or build distributable wheels with `maturin build --release`).

---

## Expected State
- One Rust source of truth (`parcels-core`) serves the server, browser (`pricing.wasm`, returning `450 ¢` for `999 g`), `#![no_std]`-compatible shared rules, and Python (`import parcels_py`).
- Python rejects negative numbers with `OverflowError`, wrong types with `TypeError`, and domain violations with `ValueError`, while processing batched arrays in a single FFI crossing.

---

## Validation
- Verify browser `price_for(999)` matches Rust desk output (`450` cents) after `await init()`.
- Verify `parcels-core` compiles under `wasm32-unknown-unknown` and without OS `std::fs`/`std::net` dependencies.
- Verify `maturin develop --release` (with `--release`!) succeeds in `.venv`, `import parcels_py` catches invalid weights via `try`/`except ValueError`, `-5` raises `OverflowError`, strings raise `TypeError`, and `price_all` beats per-row Python loops.

---

## Recovery
- **Browser WASM fails at runtime on file/network calls or tries to mutate DOM directly:** Move I/O and DOM updates into JS (or check WASI runtime support for non-browser workloads) and keep WASM functions pure.
- **`PyO3` benchmark is barely faster than pure Python:** Confirm you built with `maturin develop --release` (not dev) and move the row loop inside a batched Rust function (`price_all`) instead of calling Rust per row from Python.
- **`#![no_std]` build fails on `println!`, `HashMap`, or missing panic handler:** Move `std`-only logging/maps out of the shared crate, add `alloc` where `Vec`/`String`/`Box` are needed, and define a target panic handler and `embedded-hal` integration in the firmware crate.
