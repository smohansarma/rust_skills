# Chapter 1: Measuring, Profiling, and Algorithmic Hotspots

> **User job:** Diagnose why a Rust program (`daily-report` or `parcel-server`) is slow by checking build mode first, timing sections with `Instant::now()`, finding hotspots in a flame graph, and fixing quadratic scans with `HashMap`.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Eliminate the `dev` vs. `--release` measurement trap before touching application code.
2. Time code sections monotonically using `std::time::Instant::now()` and `.elapsed()`.
3. Configure `[profile.release] debug = true` so sampling profilers (`cargo flamegraph`, `samply`) show function names instead of raw addresses.
4. Explain why replacing a linear `Iterator::find` scan across 40,000 parcels with a `HashMap<&str, &Parcel>` achieves orders-of-magnitude speedup.

---

## 1. Measure with `--release` Before Rewriting (`u-s5-01`)

When CXB Parcels' `daily-report` processes **40,000 parcels** and **300,000 scans**, running an unoptimized `dev` build (`cargo build` / `cargo run`) takes **`128.4 s`** (over 2 minutes). Rebuilding the exact same code with `cargo build --release` drops runtime to **`15.21 s`**.

> **Rule:** Never diagnose performance—or rewrite code—from an unoptimized `dev` build. The exact same rule applies to `parcel-server` and any library benchmark.

A `15.21 s` release run is much faster than 2 minutes, yet still too slow for 40,000 parcels. Now that we are measuring a `--release` build, we can investigate where the time goes.

---

## 2. In-Code Timing with `Instant::now()` (`u-s5-02`)

To measure how long a section of code takes inside the program, the standard library provides `std::time::Instant`:

- `Instant::now()` reads a **monotonic clock** that only moves forward (unlike wall-clock `SystemTime`, which can jump).
- Calling `.elapsed()` returns a `Duration`, which you can print to standard error (`eprintln!`) around the report generation step.

**Critical limitation:** A timer tells you **how long** a phase took (`15.21 s`), **not where** inside that phase the CPU spent its time.

---

## 3. Finding Hotspots with Sampling Profilers and Flame Graphs (`u-s5-03`)

To find *where* time is spent, use a **sampling profiler**—a tool that interrupts the running program many times per second to record which function is executing:
- Common tools in Rust: `cargo flamegraph --release` and `samply record`.
- Results are rendered as a **flame graph**: each horizontal bar is a function, functions it calls stack upward on top of it, and **bar width equals time spent** in that function (plus its callees).

### Keeping Function Names in Release Profiles

Without debug symbols, flame graph bars display raw memory addresses instead of readable function names. Add `debug = true` to `[profile.release]` in the root `Cargo.toml` while profiling:

```toml
[profile.release]
debug = true
```

---

## 4. Algorithmic Fix Beats Compiler Tweaks: `Iterator::find` → `HashMap` (`u-s5-04`)

In `daily-report`'s flame graph, one bar dominates nearly the entire width: `Iterator::find` called inside `build_report`.

- **The hidden $O(n \times m)$ loop:** `find` was called once for each of the **300,000 scans**, linearly scanning the `Vec` of up to **40,000 parcels** from the beginning on every scan. Every single line looked clean and idiomatic when read in isolation.
- **The fix:** Build a `HashMap` index once, keyed by tracking code, then perform an $O(1)$ `.get(...)` lookup per scan:

```rust
use std::collections::HashMap;

let by_code: HashMap<&str, &Parcel> = parcels
    .iter()
    .map(|p| (p.code.as_str(), p))
    .collect();

// each scan: one lookup
let parcel = by_code.get(scan.code.as_str());
```

With that single data-structure change, `daily-report` drops from **`15.21 s` to well under `1 second`**. Most real-world speedups come from better data structures and algorithms rather than compiler flags.

---

## Common Misconceptions

- **Misconception:** "My Rust program is slower than Python/C, so Rust's optimizer isn't working or I need `unsafe`."
  **Correction:** `cargo run` and `cargo build` default to the unoptimized `dev` profile (`128.4 s` vs. `15.21 s` in `--release`). Always verify `--release` first, then profile for algorithmic bottlenecks.
- **Misconception:** "Clean iterator chains like `.iter().find(...)` are automatically fast because Rust has zero-cost abstractions."
  **Correction:** Zero-cost abstractions mean `.iter().find(...)` compiles without extra wrapper overhead relative to a hand-written loop—it is still an $O(n)$ linear scan every time it runs.
- **Misconception:** "Adding `Instant::now()` timers tells me which function to optimize."
  **Correction:** Timers tell you *how long* a block took; sampling profilers (`cargo flamegraph`, `samply`) tell you *where* inside that block time was spent.

---

## Practice Prompts

### Retrieval
1. In the `daily-report` benchmark (40,000 parcels, 300,000 scans), what runtimes separated `dev`, `--release` with `Iterator::find`, and `--release` with `HashMap`?
2. Why does `cargo flamegraph --release` need `debug = true` in `[profile.release]`?
3. What does `Instant::now()` guarantee that a wall-clock timestamp does not, and what question can `Instant` *not* answer?

### Transfer
- Suppose an endpoint in `parcel-server` takes 900 ms in `--release` when matching 50,000 incoming manifest lines against 20,000 active routes stored in a `Vec<Route>`. Outline the exact three-step diagnostic and fix sequence you would run before touching `[profile.release]` flags.
