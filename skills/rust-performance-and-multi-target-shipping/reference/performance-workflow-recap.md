# Performance Workflow Recap (`u-95-01`)

> **User job:** Review the end-to-end Module 13 performance workflow before transitioning to binary packaging and multi-target delivery.

## Five-Step Performance Loop

1. **Verify `--release` first:** Never benchmark or rewrite from an unoptimized `dev` build (`128.4 s` → `15.21 s` on `daily-report`).
2. **Time outer phases, then flame-graph hotspots:** `std::time::Instant::now()` tells *how long*; `flamegraph.svg` (`cargo flamegraph` / `samply` with `debug = true`) pinpoints *where*—revealing `find` inside a 300,000-scan loop (~`24.3 s` in recap / `15.21 s` in initial run).
3. **Fix the data structure:** Replacing linear `Vec` scans with a `HashMap` cuts report runtime below 1 second.
4. **Tune root `[profile.release]` carefully:** Add `lto = true` and `codegen-units = 1` in the workspace root `Cargo.toml`, while leaving stack unwinding enabled on `parcel-server` (avoid `panic = "abort"`).
5. **Verify micro-changes and parallelism:** Measure small changes statistically with `criterion` (`cargo bench`), and parallelize independent work with `rayon` (`.par_iter()`) only when benchmarks confirm thread overhead pays off.
