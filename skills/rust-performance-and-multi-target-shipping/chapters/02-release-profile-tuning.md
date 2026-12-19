# Chapter 2: Release Profile Tuning (`[profile.release]`)

> **User job:** Configure workspace `[profile.release]` directives (`opt-level`, `lto`, `codegen-units`, `strip`, `panic`) in the right manifest without breaking server fault isolation or flame-graph debuggability.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Place `[profile.release]` in the workspace root `Cargo.toml` so Cargo actually applies it.
2. Explain how `lto = true` and `codegen-units = 1` trade build time for cross-crate optimization.
3. Evaluate the operational risks of `strip = true` (lost symbols in backtraces/flame graphs) and `panic = "abort"` (whole-process crash in multi-task servers like `parcel-server`).

---

## 1. Workspace Root `[profile.release]` Placement (`u-s5-05`)

In a multi-crate Cargo workspace (`members = ["report", "parcel-server", "pricing"]`), Cargo **ignores** `[profile.*]` tables inside member crate manifests such as `parcel-server/Cargo.toml`.

Always configure `[profile.release]` in the **workspace root `Cargo.toml`**:

```toml
[workspace]
members = ["report", "parcel-server", "pricing"]

[profile.release]
opt-level = 3
```

Note that `opt-level = 3` (maximum speed optimization) is already the default for `--release` builds.

---

## 2. Whole-Program Optimization: `lto` and `codegen-units` (`u-s5-06`)

To squeeze additional runtime speed out of a release binary:

```toml
[profile.release]
opt-level = 3
lto = true
codegen-units = 1
```

- **`lto = true` (Link-Time Optimization):** Allows the compiler to optimize and inline across crate boundaries (`report`, `pricing`, `serde`, `chrono`) at once instead of optimizing each crate in isolation.
- **`codegen-units = 1`:** Stops Cargo from splitting each crate into multiple parallel codegen chunks, so the optimizer sees the whole crate together.
- **Trade-off:** Both settings noticeably increase release **build time** in exchange for smaller or faster runtime execution.

---

## 3. Binary Size vs. Diagnostics and Server Safety: `strip` and `panic` (`u-s5-07`, `u-s5-08`)

Two `[profile.release]` options carry serious operational trade-offs:

1. **`strip = true` (`u-s5-07`):** Removes symbol names from the compiled binary, shrinking executable size. However, crash backtraces and flame graphs (`cargo flamegraph`, `samply`) lose function names—leaving unreadable raw addresses unless symbols are preserved separately.
2. **`panic = "abort"` (`u-s5-08`):** Skips stack unwinding (walking back up the stack to run `Drop` destructors and clean up values) and immediately terminates the entire OS process on any panic.
   - In a multi-task server like `parcel-server`, default unwinding (`panic = "unwind"`) allows a single panicking task to fail without tearing down the whole server process. **Leave `panic` at its default unwinding setting for servers.**

---

## Common Misconceptions

- **Misconception:** "Putting `[profile.release]` inside `parcel-server/Cargo.toml` tunes `parcel-server` without affecting other crates."
  **Correction:** Cargo ignores `[profile.*]` sections inside workspace member crates; profiles must live in the workspace root `Cargo.toml`.
- **Misconception:** "`panic = \"abort\"` is a free speedup and size win for every binary."
  **Correction:** On a multi-task server like `parcel-server`, `panic = "abort"` turns a single panicking task into an instant whole-process crash without stack unwinding (`Drop`).

---

## Practice Prompts

### Retrieval
1. Why must `[profile.release]` be placed in the workspace root `Cargo.toml`?
2. What does `strip = true` break during incident investigation, and why should `parcel-server` keep default stack unwinding instead of `panic = "abort"`?

### Transfer
- A production team enables `strip = true` and `panic = "abort"` inside `parcel-server/Cargo.toml` and complains that neither option reduced binary size—and when moved to root `Cargo.toml`, a single bad request crashes all active connections and yields hex-only crash logs. Explain both outcomes and recommend the safer `[profile.release]` setup.
