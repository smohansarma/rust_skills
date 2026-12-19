# Exercises: Performance Engineering and Multi-Target Shipping

> **User job:** Practice diagnosing `--release` bottlenecks, configuring workspace profiles, packaging static `musl` containers, targeting WASM/`#![no_std]`/`PyO3`, and evaluating Rust adoption trade-offs before checking solutions.

> **Grounding Note (Inference):** Module 13 demonstrates these commands, diagnostics, and architectures as worked examples rather than standalone graded labs. The exercises, progressive hints, capstone, and retry loop below are **author-synthesized practice tasks** grounded directly in those source demonstrations.

---

## Retry Loop & How to Use This Practice Set

1. **Attempt first:** Write down your diagnosis, configuration, or Rust/Dockerfile fix before viewing any solutions.
2. **Use progressive hints only if stuck:** Check **Hint 1** (diagnostic focus) before **Hint 2** (target pattern).
3. **Compare and retry (`after-attempt`):** Check your attempt against [Solutions & Scored Rubric](../solutions/performance-and-multi-target.md) **only after attempting** (or if you explicitly ask to skip ahead), then re-attempt any missed task until every success criterion passes.

---

## Exercise 1: Profiling `daily-report` Without Guessing
**Task:** A teammate runs `cargo run -p report` on 40,000 parcels and 300,000 scans (`128.4 s`), adds `Instant::now()` timers, and immediately proposes setting `panic = "abort"` and `strip = true` inside `report/Cargo.toml` before rewriting the code in `unsafe`.
1. Identify **four** distinct errors in the teammate's plan.
2. Outline the exact measurement and data-structure fix sequence that drops `daily-report` under 1 second.

- **Success criteria:** Catches `dev` vs. `--release`, `Instant` ("how long" vs. "where"), ignored member-crate `[profile.release]`, `strip = true` erasing flame graph symbols (and `panic = "abort"` hazard for servers), and specifies symbolized flame graph (`debug = true`) + `HashMap<&str, &Parcel>` lookup.
- **Hint 1:** Check build mode, profile placement in a Cargo workspace, and what flame graphs need to show function names.
- **Hint 2:** Root `Cargo.toml` `[profile.release] debug = true` → `cargo flamegraph --release` → replace `Iterator::find` with `HashMap`.

---

## Exercise 2: `criterion` & `rayon` Verification
**Task:** You replace `.iter()` with `.par_iter()` (`use rayon::prelude::*;`) on a small vector of 50 parcel weights, and you also write a `criterion` benchmark `pricing/benches/price.rs` for `price_for(2.4, 3)`.
1. Why might `.par_iter()` run *slower* than `.iter()` here?
2. Given `cargo bench` output `change: [-12.4% -11.6% -10.8%] (p = 0.00 < 0.05)`, what does this tell you compared to a single `Instant::elapsed()` print?

- **Success criteria:** Explains thread spawn/coordination overhead on small/cheap work and explains how `criterion` separates statistically significant speedups (`p < 0.05`, confidence interval) from measurement noise on stable Rust.
- **Hint 1:** Threads are not free to start and coordinate.
- **Hint 2:** Contrast a single noisy timing sample against `criterion`'s repeated sampling and `p < 0.05` change interval.

---

## Exercise 3: Hardening a `parcel-server` Container Build
**Task:** Spot **five** bugs in this Mac-hosted deployment setup for `parcel-server` (which calls an external HTTPS webhook, persists `/data/parcels.json`, and binds port `8080`):
1. Developer runs `rustup target add x86_64-unknown-linux-musl && cargo build --release --target x86_64-unknown-linux-musl` on an `aarch64-apple-darwin` Mac and hits `ld: unknown option: --as-needed`.
2. `Dockerfile` uses `FROM scratch`, omits `USER`, binds `127.0.0.1:8080`, relies solely on `EXPOSE 8080`, and `main.rs` only awaits `tokio::signal::ctrl_c()`.

- **Success criteria:** Diagnoses missing Linux cross-linker (`cross` / `cargo-zigbuild` / container build), `scratch` missing HTTPS CA certs (`distroless`), root container / missing `--chown=10001` on `/data`, `127.0.0.1` loopback trap vs. `0.0.0.0`, `EXPOSE` vs. `docker run -p`, and `SIGTERM` missed by `ctrl_c()`.
- **Hint 1:** Separate build-time linker issues from runtime container issues (TLS certs, user permissions, network interface, port publishing, and `docker stop` signal).
- **Hint 2:** Use `distroless` for CA certs, `USER 10001` + `--chown=10001` + `VOLUME /data`, `0.0.0.0`, `docker run -p`, and `SIGTERM` handling.

---

## Exercise 4: One Core Across WASM, `#![no_std]`, and `PyO3`
**Task:** You want `parcels-core` to power a browser quote widget, a `#![no_std]` handheld scanner boundary, and a Python audit notebook (`20M` rows).
1. Why did a separate `prices.js` fail on `999 g`, and which four limits apply once you compile `parcels-core` to `wasm32-unknown-unknown` via `wasm-bindgen`?
2. Which crates/features does `#![no_std]` keep vs. drop, and how do `alloc` and `embedded-hal` fit in?
3. A Python notebook imports `parcels_py` (built via `maturin develop`) and runs `[parcels_py.price_for(w) for w in weights]` over 20M rows, seeing minimal speedup. What **two** fixes resolve this? What exceptions does `PyO3` raise for `-5`, `"abc"`, and an over-limit weight?

- **Success criteria:** Explains JS off-by-one (`< 999` vs. `0..=999`), all 4 WASM limits (no DOM, no default threads, no files/sockets, boundary cost), `core` vs. `alloc` + panic handler + `embedded-hal`, `maturin develop --release` + batched `price_all(Vec<u32>)`, and `OverflowError` / `TypeError` / `ValueError`.
- **Hint 1:** Think about boundary crossings in both WASM and `PyO3`, plus `--release` in `maturin`.
- **Hint 2:** Batch the 20M-row loop inside Rust (`price_all`), and distinguish `core` (`Option`/`Result`/slices) from `alloc` (`Vec`/`String`/`Box`).

---

## Capstone: Multi-Target Delivery & Adoption Proposal for *CxB Route Planner*
**Task:** Your 6-developer team is planning *CxB Route planner* (supporting 40 drivers), alongside an existing Python analytics notebook and a browser dispatch tool.
1. Decide which components (if any) belong in Rust vs. Python/JS, referencing at least three bug classes Rust removes, three failure modes Rust *leaves behind*, and three engineering costs.
2. Specify how you would run an incremental trial instead of a big-bang rewrite, and how a single `core`+`alloc` library crate could feed both the Linux container service (`musl` + `SIGTERM`) and Python (`PyO3` batched API) without duplicating logic.

- **Success criteria:** Weighs removes vs. leaves (including release-mode integer wraparound, deadlocks, `unsafe`/C) vs. costs; proposes a timeboxed, metric-driven bounded trial; integrates workspace `core`/`alloc` sharing, `musl` container rules, and batched `PyO3` C ABI reuse.
- **Hint 1:** Structure your proposal around *what Rust removes*, *what it leaves*, *what it costs*, and *bounded trial metrics*.
- **Hint 2:** Keep the notebook in Python calling a batched `PyO3` crate, ship any Rust routing service as a static `musl` non-root container handling `SIGTERM`, and define measurable latency/reliability criteria before writing code.
