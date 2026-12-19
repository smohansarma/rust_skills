# Reference: Release Profiles, Target Triples, and Boundary Limits

> **User job:** Look up `[profile.release]` directives, target triples, container runtime rules, `wasm32`/`#![no_std]`/`PyO3` capabilities, and Rust project-adoption decision rules.

---

## Quick Reference: Commands & `[profile.release]` Directives

### Profiling & Benchmarking Commands
| Task | Command / Setting | Notes |
| :--- | :--- | :--- |
| Release build (single member) | `cargo build --release -p parcel-server` | Always measure `--release`, never `dev`. |
| Monotonic section timing | `std::time::Instant::now()` / `.elapsed()` | Shows *how long*, not *where* time goes. |
| Sampling flame graphs | `cargo flamegraph --release` / `samply record` | Needs `debug = true` in `[profile.release]` for symbol names. |
| Statistical microbenchmarks | `cargo bench` (`criterion`) | Works on stable Rust (`criterion_group!`, `criterion_main!`). |
| Parallel iterators | `use rayon::prelude::*;` → `.par_iter()` | Measure; thread overhead can slow cheap work. |

### Root `[profile.release]` Settings
> **Placement rule:** Must go in **workspace root `Cargo.toml`**; Cargo ignores `[profile.*]` inside member crates (e.g., `parcel-server/Cargo.toml`).

| Directive | Effect | Trade-off / Warning |
| :--- | :--- | :--- |
| `opt-level = 3` | Maximum speed optimization | Already the default for `--release`. |
| `debug = true` | Keeps debug symbols in release binary | Needed for readable flame graph function names. |
| `lto = true` | Link-Time Optimization across all crates | Slower builds; often faster/smaller binary. |
| `codegen-units = 1` | Compiles each crate as one unit | Slower builds; better whole-crate optimization. |
| `strip = true` | Strips symbol names to shrink binary | Crash backtraces and flame graphs lose function names. |
| `panic = "abort"` | Skips stack unwinding; stops whole process | **Avoid on multi-task servers** like `parcel-server`. |

---

## Quick Reference: Target Triples & Cross-Target Capabilities

### Common Target Triples (`rustc -vV` shows host)
| Triple | Meaning | Linking / Runtime Notes |
| :--- | :--- | :--- |
| `x86_64-unknown-linux-gnu` | 64-bit Intel/AMD Linux (`glibc`) | Dynamic `glibc` link; newer build host can fail on older Linux. |
| `aarch64-apple-darwin` | Apple Silicon macOS | Typical developer host; needs `cross` or `cargo-zigbuild` to link Linux targets. |
| `x86_64-unknown-linux-musl` | 64-bit Intel/AMD Linux (`musl`) | Statically links `musl` by default; verify C crate builds and multi-thread allocator contention. |
| `wasm32-unknown-unknown` | 32-bit Browser WebAssembly | No vendor, no OS; sandboxed; needs `wasm-bindgen` / `wasm-pack` for JS glue. |
| `wasm32-wasip1`, `wasm32-wasip2` | Non-browser WASI | Standardized capability access to files/clocks; verify per-runtime support. |

### Target Environment Comparison (`core`, `alloc`, `std`, FFI)
| Target | Available Crates / Glue | Unavailable / Required |
| :--- | :--- | :--- |
| **Linux Container (`musl`)** | Full `std`, static `musl` (`FROM scratch` ~6 MB or `distroless`) | `scratch` lacks CA certs & tzdata; bind `0.0.0.0`, `docker run -p`, `USER 10001`, handle `SIGTERM`. |
| **Browser WASM** | `core`, `alloc`, pure `std`, `#[wasm_bindgen]` | No direct DOM access, no default threads, no `std::fs` or `TcpStream`; batch calls across JS↔WASM. |
| **Microcontroller (`#![no_std]`)** | `core` (`Option`, `Result`, `&[u8]`, `.iter()`, `core::fmt`) + optional `alloc` (`Vec`, `String`, `Box`) | No `println!`, no `HashMap`, no OS; requires custom panic handler + `embedded-hal` traits. |
| **Python (`PyO3` / `maturin`)** | `cdylib` (`parcels_py`), `#[pyfunction]`, `PyResult`, `#[pymodule]` over C ABI | Build with `maturin develop --release`; batch lists (`price_all`) instead of per-row FFI loops; can release GIL for pure-Rust work. |

---

## Decision Rules

1. **Performance triage rule:** Measure `--release` first → time outer phases with `Instant::now()` → capture a symbolized flame graph (`debug = true`) → replace $O(n)$ scans with indexed structures (`HashMap`) → tune root `[profile.release]` (`lto`, `codegen-units = 1`) → verify with `criterion` / `rayon`.
2. **Container base image rule:** Choose `FROM scratch` for pure static binaries needing minimum size (~6 MB) and zero shell/`apt`; choose `distroless` when outbound HTTPS CA certificates or timezone files are required.
3. **Cross-compile rule:** If host triple != target triple (`rustc -vV`), use `cross` or `cargo-zigbuild` (or build inside a Linux container stage) instead of expecting `rustup target add` to supply a target linker.
4. **FFI / WASM boundary rule:** Never put `for` loops over millions of records on the Python/JS side calling Rust per item; pass a collection (`price_all`) or substantial unit of work once across the boundary.
5. **Safe Rust vs. remaining risk rule:** Safe Rust eliminates use-after-free, double-free, data races, null references, and unchecked out-of-bounds reads—without GC—but still requires engineering controls for logic bugs, lock-ordering deadlocks, `Rc` cycles, release integer wraparound, panics, and `unsafe`/C code.
6. **Project adoption rule:** Choose Rust for busy servers, single-file CLIs, firmware, and Python/WASM hot paths; prefer Python/JS for throwaway scripts, notebook exploration, simple websites, or tight deadlines with zero Rust experience. Always start with a small, bounded, timeboxed trial with upfront metrics.
