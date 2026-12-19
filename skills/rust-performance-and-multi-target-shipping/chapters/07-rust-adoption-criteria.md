# Chapter 7: Rust Adoption Criteria and Bounded Trials

> **User job:** Decide whether Rust fits a new project (such as *CxB Route planner*) by weighing bugs removed, failure modes remaining, and engineering costs, and structure an incremental trial instead of a big-bang rewrite.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Contrast the bug classes safe Rust eliminates (without a garbage collector) against Java/Go and against the six failure modes Rust still allows.
2. Explain Google Android's published vulnerability data (~1,000× reduction vs. C/C++ alongside an `unsafe` near miss in `Krabby AVIF`).
3. Weigh Rust's engineering costs (learning curve, build times with LTO, hiring pool, thinner data-science/desktop-GUI ecosystems) against project fit.
4. Scope a small, bounded, timeboxed Rust trial with upfront measurable success criteria.

---

## 1. The Decision Question: Should the Next Project Use Rust? (`u-93-07`, `u-94-01`)

After shipping `cxb-parcels` across CLI, server, browser, and Python, a team asks whether the next project—such as *CxB Route planner* (6 developers, 40 drivers)—should also be written in Rust. Answer by evaluating three dimensions:
1. **What Rust removes**
2. **What Rust leaves behind**
3. **What Rust costs**

---

## 2. What Safe Rust Removes vs. Java/Go (`u-94-02`, `u-94-03`)

In safe Rust (`u-94-02`):
- **Use-after-free & double-free:** Rejected at compile time.
- **Out-of-bounds `Vec` reads:** Bounds-checked; panics rather than silently reading adjacent memory.
- **Data races:** Two threads touching the same value concurrently with at least one writing fail to compile.
- **Null references:** Safe references are never null (`Option<T>` models absence; only `unsafe` code dereferences raw null pointers).
- **Ignored `Result` values:** Trigger compiler warnings (`#[must_use]`).

**How Rust differs from Java and Go (`u-94-03`):** Java and Go are also mostly memory safe, but they rely on a runtime **garbage collector** and do **not** prevent data races at compile time the way Rust's ownership and `Send`/`Sync` type system does.

---

## 3. What Rust Leaves Behind (`u-94-04`, `u-94-05`)

Rust is not magic. Six failure modes remain (`u-94-04`):
1. **Domain logic bugs** compile cleanly (e.g., routing Boston parcels to the wrong van).
2. **Deadlocks** from acquiring two locks in opposite orders (such as the status board and scan log).
3. **Memory leaks** via reference cycles (e.g., `Rc` cycles).
4. **Integer overflow wraparound in `--release`:** Debug builds panic on overflow (`u8` `255 + 1`), whereas release builds wrap silently by default—requiring checked/saturating arithmetic for money and weight math.
5. **Panics** still stop a thread or the entire process.
6. **`unsafe` blocks and C libraries** can reintroduce memory errors, which is why `unsafe` warrants the strictest code review.

**Real-world boundary (`u-94-05`):** Google's Android team (November 2025) reported roughly **1,000× fewer memory safety vulnerabilities** per line in Rust than in C/C++, alongside a near miss: an `unsafe` block in the `Krabby AVIF` image library still introduced a buffer overflow (caught before public release). Rust slashes memory-safety risk dramatically, not to zero.

---

## 4. Engineering Costs, Project Fit, and Bounded Trials (`u-94-06`, `u-94-07`, `u-94-08`)

**Costs (`u-94-06`):**
- Upfront **learning curve** while engineers internalize the borrow checker.
- **Slower compile times**, especially release builds with `lto = true`.
- **Smaller hiring pool** compared to mainstream languages.
- **Thinner crate ecosystems** in areas such as data science and desktop GUI apps.

**Project-fit guide (`u-94-07`):**

| Fit | Project Shape |
| :--- | :--- |
| **Strong fit** | Busy servers needing speed and steady memory; single-binary CLI tools; microcontroller firmware (`#![no_std]`); hot code called from Python (`PyO3`) or browsers (WASM). |
| **Weaker fit (prefer Python/JS)** | Throwaway scripts; interactive notebook data exploration; simple websites; tight near-term deadlines (e.g., next month) when nobody on the team knows Rust. |

**Incremental adoption (`u-94-08`):** Avoid big-bang rewrites. Pick one well-bounded component (like a price check or log searcher), write down concrete success metrics beforehand (faster reports, fewer crashes), timebox a few weeks, and measure. If it fails, only weeks are lost; if it succeeds, the next component starts with team experience—just as `cxb-parcels` grew from one label utility.

---

## Common Misconceptions

- **Misconception:** "Writing a project in Rust eliminates all bugs, deadlocks, and security vulnerabilities."
  **Correction:** Safe Rust eliminates use-after-free, double-free, null references, and data races, but logic bugs, lock-ordering deadlocks, `Rc` cycles, release-mode integer wrapping, panics, and `unsafe`/C bugs remain possible.
- **Misconception:** "Switching an existing service to Rust requires rewriting the whole system at once."
  **Correction:** Start with a small, bounded component (or hot path via `PyO3`/WASM) with pre-declared success metrics over a few weeks.

---

## Practice Prompts

### Retrieval
1. Name four bug classes safe Rust eliminates at compile time (or bounds-check panic) and four failure modes Rust still allows.
2. What did Google's Android data (Nov 2025) demonstrate about Rust vs. C/C++ and `unsafe`?

### Transfer
- Your organization proposes rewriting a 100k-line Python data-analytics web app in Rust over 5 weeks, even though none of the 4 engineers know Rust yet. Using Module 13's decision criteria, explain what to reject, what alternative incremental trial (if any) fits, and what metrics you would require upfront.
