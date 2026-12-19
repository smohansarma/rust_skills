# Learning Path: Rust Profiling, Release Tuning, Containers, WASM, `no_std`, and `PyO3`

> **User job:** Take a working Rust workspace (`cxb-parcels`) to production—measure bottlenecks before optimizing, tune `[profile.release]`, ship minimal static `musl` containers, share core rules across WebAssembly, `#![no_std]`, and Python (`PyO3`), and evaluate when Rust fits a new project.

## Module 13 Roadmap (`u-s4-01`)

This Skill covers **Module 13** of the *CXB Parcels* curriculum:
1. **Profiling & Release Tuning:** Verify `--release` performance, time sections with `Instant::now()`, locate hotspots with flame graphs (`cargo flamegraph`, `samply`), fix algorithmic bottlenecks (`HashMap` lookup), tune root `[profile.release]` (`lto`, `codegen-units`, `strip`, `panic`), microbenchmark with `criterion`, and parallelize safely with `rayon`.
2. **Static Binaries & Containers:** Build single workspace binaries (`cargo build --release -p parcel-server`), avoid Linux `glibc` mismatch via static `x86_64-unknown-linux-musl` linking, resolve cross-compilation linker errors (`cross`, `cargo-zigbuild`), and package ~6 MB `FROM scratch` (or `distroless`) containers running as non-root `USER 10001` on `0.0.0.0:8080` with `SIGTERM` handling.
3. **One Core, Multiple Targets (`WASM`, `#![no_std]`, `PyO3`):** Compile shared `parcels-core` pricing and tracking rules to browser WebAssembly (`wasm32-unknown-unknown`, `wasm-bindgen`, `wasm-pack`) and WASI, understand `#![no_std]` (`core`, `alloc`, panic handlers, `embedded-hal`), and expose batched Python APIs via `PyO3` (`cdylib`, `maturin`) over the C ABI.
4. **Adoption Criteria & Course Synthesis:** Evaluate what safe Rust removes, what failure modes remain, what adoption costs, which project shapes fit Rust, how to run a timeboxed trial, and how Modules 4–13 fit together in `cxb-parcels`.

---

## Choose Your Study Path

### 1. Recommended (Default): Measure, Tune, Ship Multi-Target, and Evaluate (`thematic-measure-ship-evaluate`)
Follows four cohesive capability pillars—closing the performance workflow with its recap before packaging static `musl` containers, grouping browser WASM / `#![no_std]` / `PyO3` reuse with the shipping recap, and concluding with adoption trade-offs, synthesis, and next steps:
1. [Chapter 1: Measuring, Profiling, and Algorithmic Hotspots](chapters/01-profiling-and-hotspots.md)
2. [Chapter 2: Release Profile Tuning (`[profile.release]`)](chapters/02-release-profile-tuning.md)
3. [Chapter 3: Microbenchmarking with `criterion` and Parallelizing with `rayon`](chapters/03-criterion-and-rayon.md)
4. [Performance Workflow Recap](reference/performance-workflow-recap.md)
5. [Playbook: Profiling and Release Tuning](playbooks/profiling-and-release-tuning.md)
6. [Chapter 4: Static `musl` Binaries and Minimal Containers](chapters/04-static-musl-and-containers.md)
7. [Playbook: Static `musl` Containers](playbooks/static-musl-containers.md)
8. [Chapter 5: Browser WASM, WASI, and `#![no_std]` Firmware](chapters/05-wasm-wasi-and-no-std.md)
9. [Chapter 6: Python Extensions with `PyO3` and the C ABI](chapters/06-python-bindings-with-pyo3.md)
10. [Shipping & Adoption Recap](reference/shipping-and-adoption-recap.md)
11. [Playbook: Cross-Target Core and `PyO3`](playbooks/cross-target-core-and-pyo3.md)
12. [Chapter 7: Rust Adoption Criteria and Bounded Trials](chapters/07-rust-adoption-criteria.md)
13. [Playbook: Timeboxed Rust Adoption Trial](playbooks/rust-adoption-trial.md)
14. [Chapter 8: End-to-End `cxb-parcels` Architecture Synthesis](chapters/08-cxb-parcels-synthesis.md)
15. [Post-Course Next Steps](reference/post-course-next-steps.md)
16. [Reference: Release Profiles, Target Triples, and Boundary Limits](reference/release-targets-and-limits.md)
17. [Exercises: Performance Engineering and Multi-Target Shipping](exercises/performance-and-multi-target.md)

### 2. Source-Faithful Lecture Sequence (`source-faithful-module13-lectures`)
Follows the original Module 13 lectures in exact chronological order, placing both Module 13 recaps (`performance-workflow-recap`, `shipping-and-adoption-recap`) after Chapter 7 before end-of-course synthesis and next steps.

### 3. Application-First: Package Targets, Then Profile (`application-first-ship-then-optimize`)
Starts with [Chapter 8 (`cxb-parcels` Synthesis)](chapters/08-cxb-parcels-synthesis.md), ships static `musl` containers ([Chapter 4](chapters/04-static-musl-and-containers.md)), browser WASM / `#![no_std]` ([Chapter 5](chapters/05-wasm-wasi-and-no-std.md)), and `PyO3` ([Chapter 6](chapters/06-python-bindings-with-pyo3.md)) first, then profiles bottlenecks ([Chapters 1, 3, 2](chapters/01-profiling-and-hotspots.md)) before evaluating Rust adoption ([Chapter 7](chapters/07-rust-adoption-criteria.md)).

---

## Learning Objectives & Prompts

- **Retrieval:** What are the four pillars of Module 13, and what must you verify *before* rewriting slow Rust code or benchmarking a `PyO3` wheel?
- **Transfer:** If your team maintains one Rust domain crate that must run inside a Docker container, a browser calculator, and a Python audit notebook, which workspace boundaries and measurement steps apply?
