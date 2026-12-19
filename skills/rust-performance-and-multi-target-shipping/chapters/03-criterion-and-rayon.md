# Chapter 3: Microbenchmarking with `criterion` and Parallelizing with `rayon`

> **User job:** Verify small hot-path speedups statistically on stable Rust using `criterion` (`cargo bench`) and parallelize independent iterator pipelines with `rayon` (`.par_iter()`) only when measurement proves a net gain.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Write a `criterion` benchmark (`pricing/benches/price.rs`) using `criterion_group!` and `criterion_main!` on stable Rust.
2. Interpret `cargo bench` confidence intervals and `p`-values to separate real speedups from noise.
3. Convert an iterator chain to `rayon` (`.par_iter()`) while preserving compile-time thread safety and checking for thread-overhead regressions.

---

## 1. Microbenchmarking on Stable Rust with `criterion` (`u-s5-09`)

When tuning hot functions such as `pricing::price_for`—which the website and data team call millions of times—wall-clock `Instant` runs are too noisy. Use the `criterion` crate with `cargo bench` on stable Rust.

Example `pricing/benches/price.rs`:

```rust
use criterion::{criterion_group, criterion_main, Criterion};
use pricing::price_for;

fn bench(c: &mut Criterion) {
    c.bench_function("price_for", |b| b.iter(|| price_for(2.4, 3)));
}

criterion_group!(benches, bench);
criterion_main!(benches);
```

Running `cargo bench` before and after a change outputs a steady estimate and statistical comparison, for example:

```text
price_for   time:   [412.31 ns 415.02 ns 417.90 ns]
            change: [-12.4% -11.6% -10.8%] (p = 0.00 < 0.05)
```

This tells you whether a micro-optimization produced a statistically real improvement (`p < 0.05`) or mere measurement noise.

---

## 2. Data Parallelism with `rayon` (`.par_iter()`) (`u-s5-10`)

When work splits cleanly into independent per-item computations across CPU cores, `rayon` parallelizes an iterator chain with minimal code change:

```rust
use rayon::prelude::*;

fn main() {
    let (scans, by_code) = load_index();
    let rows: Vec<Row> = scans
        .par_iter()
        .map(|s| price_row(s, &by_code))
        .collect();
}
```

- **Compile-time safety preserved:** Rust's borrow checker and `Send`/`Sync` bounds still verify at compile time that the closure is safe to run across threads.
- **Qualification — always measure:** Spawning and coordinating worker threads carries fixed overhead. On small collections or very cheap per-item work, `.par_iter()` can be **slower** than sequential `.iter()`. Always measure before and after.

---

## Common Misconceptions

- **Misconception:** "Replacing `.iter()` with `.par_iter()` always speeds up loops."
  **Correction:** Thread pool dispatch and synchronization cost time; small or trivial workloads often run slower under `.par_iter()` than `.iter()`.
- **Misconception:** "Benchmarking a single `price_for` call with `Instant::now()` gives reliable nanosecond numbers."
  **Correction:** Sub-microsecond functions require repeated statistical sampling (`criterion` + `cargo bench`) to separate signal from OS/CPU noise.

---

## Practice Prompts

### Retrieval
1. What macros does `criterion` use to register and run benchmark functions on stable Rust, and what does `(p = 0.00 < 0.05)` indicate?
2. Why can `.par_iter()` run slower than `.iter()` even though the compiler guarantees thread safety?

### Transfer
- You want to optimize `pricing::price_for` and test whether scoring 500 parcel weights in parallel with `rayon` helps. Describe how you verify both changes with `cargo bench` and decide whether to keep `.par_iter()`.
