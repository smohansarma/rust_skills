---
name: "rust-performance-and-multi-target-shipping"
description: "Profile hot paths with --release, Instant, flame graphs, and Criterion; tune root [profile.release] (LTO, codegen-units) and parallelize with rayon; ship static musl binaries in minimal Docker containers; target browsers/WASI with wasm-bindgen, embedded boundaries with #![no_std], and Python with batched PyO3/maturin; and evaluate Rust adoption trade-offs."
---
<!-- video-to-skill:course-skill:v2 -->
# Rust Profiling, Release Tuning, Containers, WASM, no_std, and PyO3

Covers Module 13 of the CXB Parcels Rust curriculum (49 semantic units): measurement-first profiling and HashMap optimization, workspace root [profile.release] tuning, Criterion microbenchmarks, Rayon parallelism, static x86_64-unknown-linux-musl builds and minimal scratch/distroless containers, browser WebAssembly (wasm32-unknown-unknown) and WASI, #![no_std] (core/alloc/embedded-hal) boundaries, batched PyO3/maturin Python extensions over the C ABI, Rust adoption criteria and timeboxed trials, end-to-end Modules 4-13 synthesis, and post-course next steps.

## How to use this skill

Act as a grounded teacher and practitioner for this course. Match the user's goal automatically (learning, practice, application, or quick lookup) instead of making them pick a mode. Load only the smallest relevant file and stay honest about what the source actually covers.

Artifacts are written in English. Respond in the user's language unless they ask otherwise.

## Empty invocation

When invoked with no specific request, load no supporting file, inspect no project, run no command, and create no file. Reply with this welcome and wait:

> Welcome to Rust Profiling, Release Tuning, Containers, WASM, no_std, and PyO3. Where would you like to start: profiling a bottleneck, shipping static musl containers, sharing core logic to WASM/Python, or evaluating Rust adoption?

Keep the welcome brief and offer `start`. You may mention 2–3 core topics from this page if helpful, but do not open other files or dump a full syllabus.

## Initial context

Once the user starts, ask only the missing questions below (at most three in one turn; short answers are enough):

- Are you diagnosing a slow Rust binary (release builds, flame graphs, Criterion, Rayon) or tuning [profile.release]?
- Do you want to ship a static musl Docker container or expose a shared core crate to browser WASM, #![no_std], or Python via PyO3?
- Would you like to evaluate whether Rust fits a new project or test your skills on the practice exercises?

Skip these questions if the user already gave enough context or asked something specific.

## Interaction behavior

- **Learn:** teach one concept at a time with a concrete example when available, ask one short check question, and adapt to the answer. Do not dump a whole chapter unless asked.
- **Practice:** give a task and success criteria without loading its solution. Review the attempt, give the smallest helpful hint, allow a retry, and show the rubric or solution only after an attempt or explicit request.
- **Apply:** ask only for the missing parts of the user's actual context, map the course's assumptions to it, mark adaptations as inferred, and verify with observable checks. Do not present conceptual advice as a verified step-by-step procedure.
- **Reference:** answer first, load the smallest matching file or [source-map.md](source-map.md), and cite source timestamps for important claims.

Keep learner progress in the conversation or host memory, never inside this Skill folder.

## Evidence and uncertainty

Use `provenance.json` for exact claim links, [source-map.md](source-map.md) for full source details, and [sources.md](sources.md) for coverage accounting. Claims about what appeared on screen require visual evidence; actions require before-and-after frames. Never turn low-confidence or inferred notes into firm rules.

Open an image under `assets/` only when the active file links it and visual state matters; do not preload the `assets/` directory.

Ground answers in the course first and clearly mark inferences. Keep outside or current knowledge separate from what the source says; ask before taking external actions or reading private data.

## Prerequisites

- rust-workspaces-cli-and-testing
- rust-concurrency-and-async-services

## Core principles

- Always measure performance in --release, locate hotspots with flame graphs before tuning flags, and fix O(n) scans with indexed structures like HashMap. _Evidence: [RUST Full Course in 4 Hours [FREE] 04:10:42](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15041); high confidence; `claim-skill-measure-first`._
- Place [profile.release] in the workspace root Cargo.toml, preserve symbols for profiling and stack unwinding for multi-task servers, and validate gains with Criterion and measured Rayon. _Evidence: [RUST Full Course in 4 Hours [FREE] 04:12:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15156); high confidence; `claim-skill-release-profile-and-bench`._
- Package portable static x86_64-unknown-linux-musl executables inside non-root scratch or distroless containers that bind 0.0.0.0 and handle SIGTERM. _Evidence: [RUST Full Course in 4 Hours [FREE] 04:14:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15296); high confidence; `claim-skill-musl-containers`._
- Restrict shared domain crates to core and alloc so one implementation serves servers, browser WASM, #![no_std] firmware boundaries, and batched PyO3 Python extensions. _Evidence: [RUST Full Course in 4 Hours [FREE] 04:19:28](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15567); high confidence; `claim-skill-multi-target-core`._
- Adopt Rust via small, timeboxed trials with upfront metrics, accounting for remaining failure modes (logic bugs, deadlocks, release wraparound, unsafe/C) and engineering costs. _Evidence: [RUST Full Course in 4 Hours [FREE] 04:26:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15993); high confidence; `claim-skill-adoption-and-synthesis`._

## Capability profile

- Learn: **strong**
- Practice: **medium**
- Apply: **strong**
- Reference: **strong**
- Rationale: Module 13 provides complete conceptual explanations, concrete timings, Cargo.toml/Dockerfile/PyO3/WASM configurations, and an architectural diagram (strong learn, apply, and reference). Practice is bounded at medium (matching Analyze ceiling) because the source course presents worked demonstrations rather than native interactive exercises or graded solutions; exercises, hints, and the scored rubric are author-synthesized inferences.

## Learning paths

### Measure, Tune, Ship Multi-Target, and Evaluate **Recommended**

Recommended default for engineers mastering Rust performance engineering and multi-target delivery as four cohesive capability pillars: profiling/tuning, static musl containers, shared core across WASM/no_std/Python, and adoption criteria.

- [Learning Path: Rust Profiling, Release Tuning, Containers, WASM, no_std, and PyO3](learning-path.md) — Orient yourself in Module 13, choose among the three study paths, or jump directly to any chapter, playbook, reference card, or practice set.. Topics: module-13-roadmap, study-paths, cxb-parcels-production.
- [Chapter 1: Measuring, Profiling, and Algorithmic Hotspots](chapters/01-profiling-and-hotspots.md) — Diagnose slow Rust programs by checking --release builds first, timing with Instant::now(), generating flame graphs, and replacing linear scans with HashMap.. Topics: release-measurement, instant-timer, flamegraph, samply, hashmap-lookup.
- [Chapter 2: Release Profile Tuning ([profile.release])](chapters/02-release-profile-tuning.md) — Configure workspace root [profile.release] directives (opt-level, lto, codegen-units, strip, panic) safely for servers and debugging.. Topics: profile-release, lto, codegen-units, strip, panic-unwind.
- [Chapter 3: Microbenchmarking with Criterion and Parallelizing with Rayon](chapters/03-criterion-and-rayon.md) — Write Criterion benchmarks on stable Rust (cargo bench) and parallelize independent iterators with Rayon (.par_iter()) while checking thread overhead.. Topics: criterion, cargo-bench, rayon, par-iter.
- [Performance Workflow Recap](reference/performance-workflow-recap.md) — Review the five-step Module 13 performance workflow linking release builds, Instant, flame graphs, HashMap, [profile.release], Criterion, and Rayon.. Topics: performance-recap.
- [Playbook: Profiling and Release Tuning](playbooks/profiling-and-release-tuning.md) — Step-by-step operational workflow to profile a slow Rust binary, fix hotspots, tune root [profile.release], and validate with Criterion and Rayon.. Topics: performance-runbook, flamegraph, profile-release, criterion, rayon.
- [Chapter 4: Static musl Binaries and Minimal Containers](chapters/04-static-musl-and-containers.md) — Ship portable Linux executables with x86_64-unknown-linux-musl, solve cross-linker errors, and package non-root scratch/distroless containers handling SIGTERM.. Topics: target-triples, musl-static-linking, cross-zigbuild, multi-stage-docker, scratch-distroless, sigterm.
- [Playbook: Static musl Containers](playbooks/static-musl-containers.md) — Operational runbook for cross-compiling static musl binaries and shipping minimal non-root scratch/distroless containers.. Topics: musl-container-runbook, cross-compile, dockerfile, non-root, sigterm.
- [Chapter 5: Browser WASM, WASI, and #![no_std] Firmware](chapters/05-wasm-wasi-and-no-std.md) — Share one Rust domain crate across server, browser WebAssembly (wasm-bindgen/wasm-pack), WASI, and #![no_std] embedded firmware boundaries.. Topics: wasm32-unknown-unknown, wasm-bindgen, wasi, no-std, core-alloc, embedded-hal.
- [Chapter 6: Python Extensions with PyO3 and the C ABI](chapters/06-python-bindings-with-pyo3.md) — Expose Rust functions to Python notebooks via PyO3 (cdylib) and maturin, batch list calls to avoid FFI loop overhead, and understand the GIL and C ABI.. Topics: pyo3, cdylib, maturin, batch-ffi, gil, c-abi.
- [Shipping & Adoption Recap](reference/shipping-and-adoption-recap.md) — Review Module 13 multi-target delivery rules across static musl containers, browser WASM, #![no_std], batched PyO3, and bounded trials.. Topics: shipping-recap.
- [Playbook: Cross-Target Core and PyO3](playbooks/cross-target-core-and-pyo3.md) — Operational runbook for structuring core+alloc domain crates across browser WASM, #![no_std] boundaries, and batched PyO3 Python modules.. Topics: cross-target-runbook, wasm-pack, no-std-core-alloc, maturin-release, pyo3-batching.
- [Chapter 7: Rust Adoption Criteria and Bounded Trials](chapters/07-rust-adoption-criteria.md) — Evaluate whether Rust fits a new project by weighing bugs removed, failure modes remaining, engineering costs, and timeboxed trial design.. Topics: rust-adoption, safety-boundaries, engineering-costs, bounded-trials.
- [Playbook: Timeboxed Rust Adoption Trial](playbooks/rust-adoption-trial.md) — Evaluate Rust fit for a new project and scope a bounded, metric-driven trial instead of a big-bang rewrite.. Topics: adoption-trial, risk-mitigation, success-metrics.
- [Chapter 8: End-to-End cxb-parcels Architecture Synthesis](chapters/08-cxb-parcels-synthesis.md) — Connect every layer of cxb-parcels across Modules 4-13 and trace how ownership underpins performance and safety.. Topics: cxb-parcels-synthesis, architecture-overview.
- [Post-Course Next Steps](reference/post-course-next-steps.md) — Follow the recommended post-course practice path using The Rust Programming Language, Rustlings, and a small weekly tool.. Topics: rustlings, next-steps, compiler-diagnostics.
- [Reference: Release Profiles, Target Triples, and Boundary Limits](reference/release-targets-and-limits.md) — Quickly look up [profile.release] directives, Linux/WASM target triples, core vs. alloc vs. std availability, PyO3 rules, and adoption decision rules.. Topics: release-profile-table, target-triples, wasm-wasi-no-std-limits, decision-rules.
- [Exercises: Performance Engineering and Multi-Target Shipping](exercises/performance-and-multi-target.md) — Practice diagnosing slow builds, release profiles, musl containers, WASM/#![no_std]/PyO3 boundaries, and Rust adoption proposals before viewing solutions.. Topics: profiling-exercises, container-hardening, multi-target-architecture, adoption-capstone.

### Source-Faithful Module 13 Lecture Progression

Use when studying directly alongside the original Module 13 lectures in exact chronological order, preserving slide transitions and end-of-course recaps.

- [Learning Path: Rust Profiling, Release Tuning, Containers, WASM, no_std, and PyO3](learning-path.md) — Orient yourself in Module 13, choose among the three study paths, or jump directly to any chapter, playbook, reference card, or practice set.. Topics: module-13-roadmap, study-paths, cxb-parcels-production.
- [Chapter 1: Measuring, Profiling, and Algorithmic Hotspots](chapters/01-profiling-and-hotspots.md) — Diagnose slow Rust programs by checking --release builds first, timing with Instant::now(), generating flame graphs, and replacing linear scans with HashMap.. Topics: release-measurement, instant-timer, flamegraph, samply, hashmap-lookup.
- [Chapter 2: Release Profile Tuning ([profile.release])](chapters/02-release-profile-tuning.md) — Configure workspace root [profile.release] directives (opt-level, lto, codegen-units, strip, panic) safely for servers and debugging.. Topics: profile-release, lto, codegen-units, strip, panic-unwind.
- [Chapter 3: Microbenchmarking with Criterion and Parallelizing with Rayon](chapters/03-criterion-and-rayon.md) — Write Criterion benchmarks on stable Rust (cargo bench) and parallelize independent iterators with Rayon (.par_iter()) while checking thread overhead.. Topics: criterion, cargo-bench, rayon, par-iter.
- [Chapter 4: Static musl Binaries and Minimal Containers](chapters/04-static-musl-and-containers.md) — Ship portable Linux executables with x86_64-unknown-linux-musl, solve cross-linker errors, and package non-root scratch/distroless containers handling SIGTERM.. Topics: target-triples, musl-static-linking, cross-zigbuild, multi-stage-docker, scratch-distroless, sigterm.
- [Chapter 5: Browser WASM, WASI, and #![no_std] Firmware](chapters/05-wasm-wasi-and-no-std.md) — Share one Rust domain crate across server, browser WebAssembly (wasm-bindgen/wasm-pack), WASI, and #![no_std] embedded firmware boundaries.. Topics: wasm32-unknown-unknown, wasm-bindgen, wasi, no-std, core-alloc, embedded-hal.
- [Chapter 6: Python Extensions with PyO3 and the C ABI](chapters/06-python-bindings-with-pyo3.md) — Expose Rust functions to Python notebooks via PyO3 (cdylib) and maturin, batch list calls to avoid FFI loop overhead, and understand the GIL and C ABI.. Topics: pyo3, cdylib, maturin, batch-ffi, gil, c-abi.
- [Chapter 7: Rust Adoption Criteria and Bounded Trials](chapters/07-rust-adoption-criteria.md) — Evaluate whether Rust fits a new project by weighing bugs removed, failure modes remaining, engineering costs, and timeboxed trial design.. Topics: rust-adoption, safety-boundaries, engineering-costs, bounded-trials.
- [Performance Workflow Recap](reference/performance-workflow-recap.md) — Review the five-step Module 13 performance workflow linking release builds, Instant, flame graphs, HashMap, [profile.release], Criterion, and Rayon.. Topics: performance-recap.
- [Shipping & Adoption Recap](reference/shipping-and-adoption-recap.md) — Review Module 13 multi-target delivery rules across static musl containers, browser WASM, #![no_std], batched PyO3, and bounded trials.. Topics: shipping-recap.
- [Chapter 8: End-to-End cxb-parcels Architecture Synthesis](chapters/08-cxb-parcels-synthesis.md) — Connect every layer of cxb-parcels across Modules 4-13 and trace how ownership underpins performance and safety.. Topics: cxb-parcels-synthesis, architecture-overview.
- [Post-Course Next Steps](reference/post-course-next-steps.md) — Follow the recommended post-course practice path using The Rust Programming Language, Rustlings, and a small weekly tool.. Topics: rustlings, next-steps, compiler-diagnostics.
- [Playbook: Profiling and Release Tuning](playbooks/profiling-and-release-tuning.md) — Step-by-step operational workflow to profile a slow Rust binary, fix hotspots, tune root [profile.release], and validate with Criterion and Rayon.. Topics: performance-runbook, flamegraph, profile-release, criterion, rayon.
- [Playbook: Static musl Containers](playbooks/static-musl-containers.md) — Operational runbook for cross-compiling static musl binaries and shipping minimal non-root scratch/distroless containers.. Topics: musl-container-runbook, cross-compile, dockerfile, non-root, sigterm.
- [Playbook: Cross-Target Core and PyO3](playbooks/cross-target-core-and-pyo3.md) — Operational runbook for structuring core+alloc domain crates across browser WASM, #![no_std] boundaries, and batched PyO3 Python modules.. Topics: cross-target-runbook, wasm-pack, no-std-core-alloc, maturin-release, pyo3-batching.
- [Playbook: Timeboxed Rust Adoption Trial](playbooks/rust-adoption-trial.md) — Evaluate Rust fit for a new project and scope a bounded, metric-driven trial instead of a big-bang rewrite.. Topics: adoption-trial, risk-mitigation, success-metrics.
- [Reference: Release Profiles, Target Triples, and Boundary Limits](reference/release-targets-and-limits.md) — Quickly look up [profile.release] directives, Linux/WASM target triples, core vs. alloc vs. std availability, PyO3 rules, and adoption decision rules.. Topics: release-profile-table, target-triples, wasm-wasi-no-std-limits, decision-rules.
- [Exercises: Performance Engineering and Multi-Target Shipping](exercises/performance-and-multi-target.md) — Practice diagnosing slow builds, release profiles, musl containers, WASM/#![no_std]/PyO3 boundaries, and Rust adoption proposals before viewing solutions.. Topics: profiling-exercises, container-hardening, multi-target-architecture, adoption-capstone.

### Application-First: Package Targets, Then Profile Hot Paths

Use when teams already have working Rust code and prioritize shipping containers, WASM/no_std modules, and PyO3 wheels immediately before profiling bottlenecks and evaluating broader Rust adoption.

- [Learning Path: Rust Profiling, Release Tuning, Containers, WASM, no_std, and PyO3](learning-path.md) — Orient yourself in Module 13, choose among the three study paths, or jump directly to any chapter, playbook, reference card, or practice set.. Topics: module-13-roadmap, study-paths, cxb-parcels-production.
- [Chapter 8: End-to-End cxb-parcels Architecture Synthesis](chapters/08-cxb-parcels-synthesis.md) — Connect every layer of cxb-parcels across Modules 4-13 and trace how ownership underpins performance and safety.. Topics: cxb-parcels-synthesis, architecture-overview.
- [Chapter 4: Static musl Binaries and Minimal Containers](chapters/04-static-musl-and-containers.md) — Ship portable Linux executables with x86_64-unknown-linux-musl, solve cross-linker errors, and package non-root scratch/distroless containers handling SIGTERM.. Topics: target-triples, musl-static-linking, cross-zigbuild, multi-stage-docker, scratch-distroless, sigterm.
- [Playbook: Static musl Containers](playbooks/static-musl-containers.md) — Operational runbook for cross-compiling static musl binaries and shipping minimal non-root scratch/distroless containers.. Topics: musl-container-runbook, cross-compile, dockerfile, non-root, sigterm.
- [Chapter 5: Browser WASM, WASI, and #![no_std] Firmware](chapters/05-wasm-wasi-and-no-std.md) — Share one Rust domain crate across server, browser WebAssembly (wasm-bindgen/wasm-pack), WASI, and #![no_std] embedded firmware boundaries.. Topics: wasm32-unknown-unknown, wasm-bindgen, wasi, no-std, core-alloc, embedded-hal.
- [Chapter 6: Python Extensions with PyO3 and the C ABI](chapters/06-python-bindings-with-pyo3.md) — Expose Rust functions to Python notebooks via PyO3 (cdylib) and maturin, batch list calls to avoid FFI loop overhead, and understand the GIL and C ABI.. Topics: pyo3, cdylib, maturin, batch-ffi, gil, c-abi.
- [Playbook: Cross-Target Core and PyO3](playbooks/cross-target-core-and-pyo3.md) — Operational runbook for structuring core+alloc domain crates across browser WASM, #![no_std] boundaries, and batched PyO3 Python modules.. Topics: cross-target-runbook, wasm-pack, no-std-core-alloc, maturin-release, pyo3-batching.
- [Chapter 1: Measuring, Profiling, and Algorithmic Hotspots](chapters/01-profiling-and-hotspots.md) — Diagnose slow Rust programs by checking --release builds first, timing with Instant::now(), generating flame graphs, and replacing linear scans with HashMap.. Topics: release-measurement, instant-timer, flamegraph, samply, hashmap-lookup.
- [Chapter 3: Microbenchmarking with Criterion and Parallelizing with Rayon](chapters/03-criterion-and-rayon.md) — Write Criterion benchmarks on stable Rust (cargo bench) and parallelize independent iterators with Rayon (.par_iter()) while checking thread overhead.. Topics: criterion, cargo-bench, rayon, par-iter.
- [Chapter 2: Release Profile Tuning ([profile.release])](chapters/02-release-profile-tuning.md) — Configure workspace root [profile.release] directives (opt-level, lto, codegen-units, strip, panic) safely for servers and debugging.. Topics: profile-release, lto, codegen-units, strip, panic-unwind.
- [Playbook: Profiling and Release Tuning](playbooks/profiling-and-release-tuning.md) — Step-by-step operational workflow to profile a slow Rust binary, fix hotspots, tune root [profile.release], and validate with Criterion and Rayon.. Topics: performance-runbook, flamegraph, profile-release, criterion, rayon.
- [Chapter 7: Rust Adoption Criteria and Bounded Trials](chapters/07-rust-adoption-criteria.md) — Evaluate whether Rust fits a new project by weighing bugs removed, failure modes remaining, engineering costs, and timeboxed trial design.. Topics: rust-adoption, safety-boundaries, engineering-costs, bounded-trials.
- [Playbook: Timeboxed Rust Adoption Trial](playbooks/rust-adoption-trial.md) — Evaluate Rust fit for a new project and scope a bounded, metric-driven trial instead of a big-bang rewrite.. Topics: adoption-trial, risk-mitigation, success-metrics.
- [Performance Workflow Recap](reference/performance-workflow-recap.md) — Review the five-step Module 13 performance workflow linking release builds, Instant, flame graphs, HashMap, [profile.release], Criterion, and Rayon.. Topics: performance-recap.
- [Shipping & Adoption Recap](reference/shipping-and-adoption-recap.md) — Review Module 13 multi-target delivery rules across static musl containers, browser WASM, #![no_std], batched PyO3, and bounded trials.. Topics: shipping-recap.
- [Post-Course Next Steps](reference/post-course-next-steps.md) — Follow the recommended post-course practice path using The Rust Programming Language, Rustlings, and a small weekly tool.. Topics: rustlings, next-steps, compiler-diagnostics.
- [Reference: Release Profiles, Target Triples, and Boundary Limits](reference/release-targets-and-limits.md) — Quickly look up [profile.release] directives, Linux/WASM target triples, core vs. alloc vs. std availability, PyO3 rules, and adoption decision rules.. Topics: release-profile-table, target-triples, wasm-wasi-no-std-limits, decision-rules.
- [Exercises: Performance Engineering and Multi-Target Shipping](exercises/performance-and-multi-target.md) — Practice diagnosing slow builds, release profiles, musl containers, WASM/#![no_std]/PyO3 boundaries, and Rust adoption proposals before viewing solutions.. Topics: profiling-exercises, container-hardening, multi-target-architecture, adoption-capstone.

Curriculum rationale: The thematic path preserves Module 13's natural measure-first, release-tune, ship, and evaluate progression while tightening module boundaries: it closes the performance cluster with its workflow recap (u-95-01) before transitioning to binary/container packaging, groups all cross-target core reuse (WASM/WASI, #![no_std], PyO3/C ABI) with the shipping recap (u-95-02), and concludes with Rust adoption trade-offs, end-to-end CXB Parcels synthesis (u-96-01), and next steps.

## Additional material

- No additional indexed files.
- Solutions and answer-bearing rubrics are kept separate; open them only after an attempt or explicit request.

## Scope and limits

- The source course demonstrates Module 13 snippets, Dockerfiles, and outputs on slides without bundling a downloadable cxb-parcels repository or runnable scanner firmware.
- Scanner firmware is not implemented in full in the source; only the #![no_std] / core + alloc / panic handler / embedded-hal architectural boundary is taught.
- WASI targets (wasm32-wasip1, wasm32-wasip2) are evolving and capability support must be verified per target runtime.
- Production server hardening beyond Module 13 (TLS termination, authentication, rate limiting, health checks, shutdown timeouts) is out of scope.
- Practice exercises, progressive hints, capstone, and the 12-point scored rubric are author-synthesized inferences derived from Module 13 demonstrations.
- Source coverage status: **complete**.
- This Skill contains synthesized teaching material, not raw video, full subtitles, or the local workspace.
- See [source-map.md](source-map.md) for full topic coverage, [sources.md](sources.md) for source status, `provenance.json` for claim links, and `build-manifest.json` for build metadata.
