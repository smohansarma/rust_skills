# Chapter 6: Python Extensions with `PyO3` and the C ABI

> **User job:** Expose shared Rust functions (`parcels-core`) to Python notebooks via `PyO3` and `maturin` without rewriting Python workflows, avoiding per-item FFI loop overhead, and preserving one source of truth across CLI, web, and data audits.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Structure a `PyO3` workspace crate (`parcels-py`) with `crate-type = ["cdylib"]`, `#[pyfunction]`, `PyResult`, and `#[pymodule]`.
2. Build and install the extension into a Python `.venv` with `maturin develop --release` and explain `PyO3` boundary type checks (`OverflowError`, `TypeError`, `ValueError`).
3. Eliminate FFI crossing overhead by batching lists (`price_all`) in Rust instead of calling Rust per row inside a Python loop.
4. Explain how `PyO3` interacts with the CPython GIL (releasing it for pure-Rust work and supporting free-threaded Python) and why CPython extensions rely on the C ABI.

---

## 1. The Data Team's 51-Minute Python Audit (`u-93-01`)

Every month, CXB Parcels' data team runs `recheck.ipynb` (`Python 3.12`) to audit **~20,000,000 parcel records** in `charges_nov.csv` via `records.itertuples()`. Running an independent Python copy of the pricing bands takes **`51min 48s`**—and risks drifting from the Rust rules.

Rather than rewriting the data team's notebooks in Rust, we package the Rust pricing rules as a native Python module.

---

## 2. Exposing Rust to Python with `PyO3` (`u-93-02`)

Add a workspace member crate `parcels-py` configured as a C dynamic library (`cdylib`, loaded at runtime by Python) depending on `pyo3 = "0.23"` and `parcels-core`:

```toml
[lib]
name = "parcels_py"
crate-type = ["cdylib"]
```

In `parcels-py/src/lib.rs`:

```rust
use pyo3::prelude::*;

#[pyfunction]
fn check_weight(grams: u32) -> PyResult<u32> {
    // returns PyValueError on out-of-limit weights
    ...
}

#[pyfunction]
fn price_for(grams: u32) -> PyResult<u32> {
    let g = check_weight(grams)?;
    Ok(parcels_core::pricing::price_for(g))
}

#[pymodule]
fn parcels_py(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(check_weight, m)?)?;
    m.add_function(wrap_pyfunction!(price_for, m)?)?;
    Ok(())
}
```

- `#[pyfunction]` marks functions callable from Python.
- Returning `PyResult<u32>` maps Rust validation failures (such as weights over the limit) to a Python `ValueError` catchable with ordinary `try` / `except`.
- `#[pymodule]` defines the Python import name (`import parcels_py`) and lists its exports.

---

## 3. Building with `maturin` and Border Type Safety (`u-93-03`)

Use **`maturin`** to compile and install `parcels-py` into the active Python virtual environment (`.venv`) alongside `pandas` and `numpy`:

```bash
maturin develop --release
```

- **Remember `--release`:** Just like `cargo build`, omitting `--release` installs an unoptimized `dev` extension and distorts benchmarks.
- **Distribution:** Build a standard Python wheel (`maturin build --release`) when sharing the package outside the dev environment.
- **Automatic border checks:** At the Python→Rust boundary, `PyO3` validates types before Rust code executes:
  - Passing `-5` for a `u32` parameter raises Python `OverflowError`.
  - Passing a string raises Python `TypeError`.
  - Passing a weight exceeding domain rules raises `ValueError` via `PyResult`.

---

## 4. Batching Beats Per-Row FFI Calls (`u-93-04`)

A classic mistake is keeping the `for` loop in Python and calling `parcels_py.price_for(w)` once per row across 20 million records. Every iteration pays Python-to-Rust boundary crossing overhead while Python still executes the loop—yielding very little speedup.

**The fix:** Expose a **batched function** (`price_all`) that accepts a `Vec` of weights and returns a `Vec` of prices (reporting which item failed if any weight is over the limit). Python passes the list across the boundary **once**, Rust runs the loop at native speed, and one list comes back.

---

## 5. The GIL and the C ABI (`u-93-05`, `u-93-06`)

- **CPython GIL (`u-93-05`):** Standard CPython enforces the Global Interpreter Lock (one thread executing Python bytecode at a time). During long pure-Rust work that does not touch Python objects, `PyO3` allows releasing the GIL (`py.allow_threads(...)`) so other Python threads can run concurrently. `PyO3` also supports newer free-threaded Python builds compiled without the GIL.
- **Under the hood — the C ABI (`u-93-06`):** Standard CPython is written in C and loads extension modules over the **C ABI** (the calling and value-passing contract introduced in Module 12 that C, Go, Ruby, Java, Swift, and C# also share). `PyO3` compiles a `cdylib` conforming to that contract so the **depot desk CLI**, **website WASM**, and **Python audit notebook** all execute one Rust pricing rule.

---

## Common Misconceptions

- **Misconception:** "Calling a `PyO3` `#[pyfunction]` inside a 20-million-row Python `for` loop gives native Rust speed."
  **Correction:** Calling across the Python–Rust FFI boundary 20 million times keeps the loop in Python and pays boundary overhead on every item; pass the whole batch (`price_all`) once so Rust runs the loop.
- **Misconception:** "`maturin develop` builds an optimized extension automatically."
  **Correction:** Without `--release`, `maturin develop` compiles an unoptimized dev build.
- **Misconception:** "Because `PyO3` runs inside Python, invalid inputs like `-5` or `"abc"` cause undefined behavior in Rust."
  **Correction:** `PyO3` checks argument types at the boundary before entering Rust, raising `OverflowError` on `-5` (for `u32`) and `TypeError` on strings.

---

## Practice Prompts

### Retrieval
1. Why must `parcels-py/Cargo.toml` specify `crate-type = ["cdylib"]`, and what happens in Python when a `#[pyfunction]` returning `PyResult<u32>` returns `Err`?
2. Compare what Python receives when passing `-5`, `"abc"`, or an over-limit positive integer to `price_for(grams: u32) -> PyResult<u32>`.
3. Why does `price_all(weights: Vec<u32>)` outperform calling `price_for(w)` inside a Python `for` loop?

### Transfer
- A data engineer wraps a Rust string-normalization function with `PyO3` and runs it over a 10M-row Pandas DataFrame using `[norm(s) for s in df["code"]]`, reporting only a tiny speedup over pure Python. Diagnose the two most likely causes from this chapter and specify the exact fix.
