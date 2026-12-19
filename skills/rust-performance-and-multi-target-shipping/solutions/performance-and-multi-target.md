# Solutions & Scored Rubric: Performance Engineering and Multi-Target Shipping

> **Disclosure policy (`after-attempt`):** Review these solutions and rubric **only after attempting** the tasks in [Exercises](../exercises/performance-and-multi-target.md) or explicitly requesting answers.

> **Grounding Note (Inference):** Answers below are grounded in Module 13's verified demonstrations, CLI outputs, Dockerfiles, and diagrams; the 12-point scored rubric is an **author-synthesized assessment aid** derived from those source outcomes.

---

## Solutions

### Exercise 1: Profiling `daily-report` Without Guessing
1. **Four errors in the teammate's plan:**
   - **Measuring `dev` instead of `--release`:** `cargo run` uses an unoptimized `dev` profile (`128.4 s` vs. `15.21 s` in `--release`).
   - **Member-crate profile ignored:** `[profile.release]` in `report/Cargo.toml` is ignored by Cargo; profiles must live in the **workspace root `Cargo.toml`**.
   - **Counterproductive profile flags:** `strip = true` strips symbol names needed by flame graphs and crash backtraces; `panic = "abort"` should not be used on multi-task servers like `parcel-server` because one panicking task stops the entire process without unwinding.
   - **Wrong tool / premature `unsafe`:** `Instant::now()` only tells *how long* a phase took, not *where* time went, and jumping to `unsafe` misses the algorithmic bottleneck.
2. **Correct diagnostic and fix sequence:**
   - Build and time in `--release` (`cargo build --release`).
   - Enable `debug = true` under root `[profile.release]` and run `cargo flamegraph --release` or `samply record`.
   - Identify `Iterator::find` called 300,000 times scanning 40,000 parcels, and build a `HashMap<&str, &Parcel>` index once (`parcels.iter().map(|p| (p.code.as_str(), p)).collect()`), dropping runtime below `1 s`.

---

### Exercise 2: `criterion` & `rayon` Verification
1. **Why `.par_iter()` can be slower on 50 items:** Spawning and coordinating worker threads carries fixed overhead; on small collections or cheap per-item work, that coordination cost exceeds the parallel compute savings.
2. **Why `criterion` beats a single `Instant` print:** `cargo bench` runs the function many times on stable Rust and reports a confidence interval (`[412.31 ns 415.02 ns 417.90 ns]`) plus a statistical change test (`change: [-12.4% -11.6% -10.8%] (p = 0.00 < 0.05)`), separating real speedups from run-to-run noise.

---

### Exercise 3: Hardening a `parcel-server` Container Build
1. **Cross-linker failure on macOS (`ld: unknown option: --as-needed`):** `rustup target add` installs `rust-std`, not a Linux linker. Build using **`cross`**, **`cargo-zigbuild`**, or inside a Linux Docker `rust:1.92` builder stage (`musl-tools` + `x86_64-unknown-linux-musl`).
2. **Five container/runtime bugs and fixes:**
   - **Missing TLS CA certs:** `FROM scratch` omits HTTPS root certificates and timezone data; switch stage 2 to **`distroless`**.
   - **Running as root:** Add `--chown=10001` for `/data`, `USER 10001`, `ENV` paths (`PARCELS_FILE`, `SCANS_LOG`, `PORT=8080`), and `VOLUME /data`.
   - **Loopback trap:** Bind **`0.0.0.0`**, not `127.0.0.1` (`localhost`), so external traffic reaches the container.
   - **Unpublished port:** `EXPOSE 8080` is documentation only; publish with **`docker run -p 8080:8080`**.
   - **Missed `SIGTERM`:** `docker stop` sends `SIGTERM` (not `SIGINT`/`ctrl_c()`). Handle **`SIGTERM`** alongside `ctrl_c()` so `parcel-server` shuts down cleanly instead of being killed after Docker's timeout.

---

### Exercise 4: One Core Across WASM, `#![no_std]`, and `PyO3`
1. **Browser WASM:**
   - `prices.js` used `if (grams < 999)` instead of `0..=999`, quoting `790` cents instead of `450`.
   - Four `wasm32-unknown-unknown` limits: (a) no direct DOM access (must call JS via `wasm-bindgen` glue), (b) no threads by default, (c) no `std::fs` or `TcpStream` (runtime failure), (d) per-call JS↔WASM boundary overhead (batch meaningful work).
2. **`#![no_std]` firmware boundary:**
   - `core` keeps `Option`, `Result`, slices (`&[u8]`), `.iter()`, `core::fmt`, and compile-time ownership/borrowing.
   - Drops `println!`, `HashMap`, and default heap; configuring a chip allocator restores `Vec`, `String`, and `Box` via `alloc`. Must also provide a custom panic handler and use `embedded-hal` traits for hardware pins/buttons.
3. **`PyO3` performance and border checks:**
   - **Two fixes:** (a) Build with **`maturin develop --release`** (avoid dev build), and (b) add a batched `#[pyfunction]` (`price_all` taking `Vec` and returning `Vec` with failing item reporting) so Python crosses the C ABI once and Rust runs the 20M-row loop.
   - **Border exceptions:** `-5` → `OverflowError`; `"abc"` → `TypeError`; over-limit weight (`PyResult`) → `ValueError`.

---

### Capstone: Multi-Target Delivery & Adoption Proposal for *CxB Route Planner*
- **Removes (no GC):** use-after-free, double-free, data races at compile time, null references (`Option` replaces null), unchecked out-of-bounds `Vec` reads, ignored `Result` warnings.
- **Leaves behind:** logic bugs, lock-ordering deadlocks, `Rc` cycles, release-mode integer wraparound (care required on money/weight math), panics, and `unsafe`/C bugs (Android Nov 2025 showed ~1,000× fewer memory safety vulnerabilities than C/C++, yet `Krabby AVIF` still had a pre-release `unsafe` buffer overflow).
- **Costs:** borrow-checker learning curve, slower builds (especially `lto = true`), smaller hiring pool, thinner data-science/desktop-GUI ecosystems.
- **Architecture & Trial:** Keep analytics notebooks in Python calling a batched `PyO3` extension (`price_all`, releasing the GIL for pure-Rust work); share `core`+`alloc` routing/pricing logic with any browser WASM widget (`wasm-bindgen`) and Linux service (`x86_64-unknown-linux-musl` static non-root `distroless`/`scratch` container binding `0.0.0.0` and handling `SIGTERM`). Scope a bounded few-week trial on one well-defined component with pre-declared measurable criteria (latency, memory, error rate) before expanding.

---

## Scored Rubric (12 Points Total — Inferred Assessment Guide)

| Criterion | 2 Points (Full) | 1 Point (Partial) | 0 Points |
| :--- | :--- | :--- | :--- |
| **1. Measurement & Profiling Order** | Verifies `--release` first, pairs `Instant` with symbolized flame graphs (`debug = true`), fixes data structure (`HashMap`) before tuning flags. | Identifies `--release` or `HashMap` but omits flame graph symbolization or workspace root placement. | Tunes flags or rewrites `unsafe` from `dev` timings. |
| **2. Profile, `criterion`, & `rayon` Trade-offs** | Explains root `Cargo.toml` placement, `lto`/`codegen-units`, `strip` symbol loss, server `panic` unwinding, `criterion` `p < 0.05`, and `rayon` overhead. | Covers `lto`/`criterion` but misses `panic = "abort"` server risk or `rayon` coordination cost. | Applies `panic = "abort"`/`strip` blindly or skips measurement. |
| **3. Static `musl` & Container Operations** | Covers `musl` static linking + caveats, `cross`/`cargo-zigbuild`, `scratch` vs. `distroless`, `USER 10001`, `0.0.0.0`, `docker run -p`, and `SIGTERM`. | Builds `musl` multi-stage image but misses `SIGTERM`, `0.0.0.0`, non-root permissions, or CA cert needs. | Ships dynamic `glibc` binary or root `localhost`-bound container. |
| **4. WASM & `#![no_std]` Boundaries** | States all 4 WASM limits, WASI contrast, and `#![no_std]` (`core` vs. `alloc`, panic handler, `embedded-hal`). | Covers WASM or `no_std` individually without the shared `core`+`alloc` boundary. | Assumes `std::fs`/threads work in browser WASM or `println!`/`HashMap` work in `core`. |
| **5. `PyO3` Batching & Border Safety** | Specifies `cdylib`, `maturin develop --release`, batched `price_all`, GIL release, C ABI, and `OverflowError`/`TypeError`/`ValueError`. | Sets up `PyO3`/`maturin` but keeps per-row Python loop or omits `--release`/border errors. | Rewrites entire Python workflow or ignores FFI crossing overhead. |
| **6. Adoption Evaluation & Bounded Trial** | Balances bugs removed vs. 6 remaining failure modes vs. costs, project fit, and a timeboxed trial with upfront metrics. | Lists Rust pros/cons without remaining failure modes or bounded trial design. | Recommends big-bang rewrite or claims Rust eliminates all bugs. |
