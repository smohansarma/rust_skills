# Playbook: Profiling and Release Tuning

> **User job:** Diagnose and fix slow Rust batch jobs or services (`daily-report`, `parcel-server`, `pricing`) using `--release` measurement, `Instant`, flame graphs, data-structure fixes, root `[profile.release]` tuning, `criterion`, and `rayon`.

## When to Use
Use this playbook before rewriting slow Rust code or adding `unsafe` optimizations.

---

## Operational Playbook

### Step 1: Verify Release-Build Baseline
1. Reproduce the workload using `cargo build --release -p <crate>` (never diagnose from a plain `dev` build).
2. Wrap the slow outer phase with `std::time::Instant::now()` and `.elapsed()`, printing duration to `stderr`.

### Step 2: Capture a Symbolized Flame Graph
1. In the **workspace root `Cargo.toml`**, temporarily enable debug symbols under `[profile.release]`:
   ```toml
   [profile.release]
   debug = true
   ```
   *(Ensure `strip = true` is not active while profiling.)*
2. Run `cargo flamegraph --release -p <crate>` or `samply record`.
3. Inspect the widest horizontal stack bar to locate the actual hotspot (e.g., `Iterator::find` inside a 300,000-scan loop over 40,000 parcels).

### Step 3: Fix Algorithmic / Data-Structure Bottlenecks First
1. Replace repeated linear scans with an indexed lookup (`HashMap<&str, &Parcel>` built once via `.collect()`).
2. Re-measure the `--release` build with `Instant` before touching compiler flags.

### Step 4: Tune Workspace Root `[profile.release]`
1. Confirm `[profile.release]` is in the **root** `Cargo.toml` (not inside a member crate like `parcel-server/Cargo.toml`).
2. Add whole-program optimization flags when build time allows:
   ```toml
   [profile.release]
   opt-level = 3
   lto = true
   codegen-units = 1
   ```
3. For multi-task servers (`parcel-server`), **leave `panic` at default unwinding** (do not set `panic = "abort"`).

### Step 5: Microbenchmark (`criterion`) and Parallelize (`rayon`) Selectively
1. Add a `criterion` benchmark (`benches/*.rs` with `criterion_group!` / `criterion_main!`) and run `cargo bench` before and after edits.
2. For CPU-heavy independent loops, test switching `.iter()` to `.par_iter()` (`use rayon::prelude::*;`) and keep it only if benchmarks improve.

---

## Expected State
- Release binary runs dramatically faster than `dev` (for `daily-report`: `128.4 s` dev → `15.21 s` linear `--release` → `< 1 s` with `HashMap`).
- `cargo bench` prints a confidence interval and `p < 0.05` change summary without symbolless addresses in flame graphs.

---

## Validation
- Confirm `[profile.release]` appears in workspace root `Cargo.toml` and takes effect during `cargo build --release`.
- Confirm flame graph bars display readable Rust function names rather than hex addresses.
- Run `cargo bench` before and after changes to verify statistically significant gains (`p < 0.05`) for both `criterion` targets and `rayon` `.par_iter()` conversions.

---

## Recovery
- **Flame graph shows memory addresses instead of function names:** Remove `strip = true` if set and add `debug = true` under root `[profile.release]`, then rebuild and re-profile.
- **`[profile.release]` changes have no effect:** Move the table from the member crate's `Cargo.toml` into the workspace root `Cargo.toml`.
- **`rayon` `.par_iter()` is slower than `.iter()`:** Revert to `.iter()`—the per-item work is too cheap to amortize thread pool dispatch overhead.
- **One panicking task crashes the whole server:** Check root `[profile.release]` and remove `panic = "abort"` so unwinding isolates task panics.
