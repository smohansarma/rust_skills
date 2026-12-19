# Playbook: Timeboxed Rust Adoption Trial

> **User job:** Evaluate whether Rust fits a new service or component (such as *CxB Route planner*) and run a small, measurable, timeboxed trial instead of a high-risk big-bang rewrite.

## When to Use
Use this playbook when deciding whether to adopt Rust for a new project or migrate an existing bottleneck.

---

## Operational Playbook

### Step 1: Score Project Fit Against Rust's Strengths and Costs
1. Check whether the workload needs Rust's strengths:
   - **Strong fit:** busy servers needing speed and steady memory, single-file CLIs, microcontroller firmware, or hot code called from Python (`PyO3`) or browsers (WASM).
   - **Weak fit:** throwaway scripts, notebook data exploration, simple websites, or tight near-term deadlines when nobody on the team knows Rust yet.
2. Account for upfront costs: borrow-checker onboarding time, slower release builds (especially with `lto = true`), smaller hiring pool, and thinner crate ecosystems in areas like data science and desktop GUIs.

### Step 2: Account for Remaining Failure Modes
Even in safe Rust, design explicit engineering safeguards for what Rust does *not* automatically prevent:
- **Domain logic bugs:** enforce invariants with types (`TrackingCode::parse`) and automated tests.
- **Deadlocks:** enforce consistent lock acquisition ordering across shared resources.
- **`Rc` reference cycles:** avoid cyclic `Rc` graphs (use `Weak` where needed).
- **Release-mode integer wraparound:** use checked/saturating math for money and weight calculations (remember debug panics vs. release wraparound).
- **Panics and `unsafe`/C dependencies:** isolate tasks (keep unwinding on servers) and apply the strictest code review to every `unsafe` block and C library boundary.

### Step 3: Scope and Timebox One Bounded Trial
1. Reject big-bang rewrites; pick **one well-bounded component** (e.g., a price check, hot loop via `PyO3`, or standalone CLI tool).
2. Write down **concrete measurable success criteria upfront** (such as faster report runtime, fewer crashes, or single-binary deployment).
3. Timebox execution to **a few weeks**, then measure against the pre-declared criteria before committing to broader expansion.

---

## Expected State
- A written go/no-go decision record and, if greenlit, a single bounded component evaluated over a few weeks against explicit metrics—losing at most weeks if unsuccessful, or building team fluency for the next component if successful.

---

## Validation
- Confirm success metrics were recorded **before** coding started.
- Confirm any `unsafe` blocks or C dependencies in the trial received dedicated review.
- Confirm the post-trial measurement objectively compares baseline vs. Rust outcomes (runtime, memory, crashes, build/onboarding time).

---

## Recovery
- **Trial misses target metrics or timeline slips due to learning curve:** Stop at the timebox boundary, keep the surrounding Python/JS/existing service intact, and either narrow the Rust surface to a `PyO3`/WASM hot path or retain the original stack.
- **Release math silently wraps or locks deadlock:** Audit arithmetic for checked/saturating operations and document lock acquisition order before expanding Rust usage.
