# Learning Path: Rust Smart Pointers, Concurrency, Tokio Async, and Axum Web APIs

## User Job

Use this guide to navigate the **rust-concurrency-and-async-services** Skill cleanly from Module 9's concurrent-scanner preview through Module 10 (smart pointers, threads, shared state, synchronous TCP) and Module 11 (async `Future`s, Tokio, async safety, Axum HTTP APIs, middleware, and graceful shutdown).

## Where This Skill Begins

At the close of Module 9 (`cxb-parcels`), the depot's scanners are about to run concurrently, requiring safe data sharing across threads (`m9-s5-u04`). Every chapter, playbook, exercise, and reference sheet in this Skill builds directly on that progression on the `parcels-server` codebase.

## Three Supported Tracks

### 1. Capability-Layered Mastery (Recommended Default)

Best for building a reusable mental model for choosing smart pointers, synchronization primitives, async tasks, and Axum middleware without premature async complexity:

1. **Single-Threaded Smart Pointers**: [01-single-threaded-smart-pointers.md](chapters/01-single-threaded-smart-pointers.md) → [01-smart-pointers-diagnostics.md](exercises/01-smart-pointers-diagnostics.md)
2. **Thread Ownership & Message Passing**: [02-threads-send-sync-and-channels.md](chapters/02-threads-send-sync-and-channels.md) → [02-threads-and-send-sync.md](exercises/02-threads-and-send-sync.md)
3. **Shared State, Atomics & Deadlocks**: [03-shared-state-atomics-and-deadlocks.md](chapters/03-shared-state-atomics-and-deadlocks.md) → [patterns.md](patterns.md)
4. **Synchronous TCP Scaling Wall**: [04-sync-tcp-server-parcels.md](chapters/04-sync-tcp-server-parcels.md) → [03-shared-state-and-concurrency.md](exercises/03-shared-state-and-concurrency.md) → [01-sync-tcp-scanner-intake.md](playbooks/01-sync-tcp-scanner-intake.md)
5. **Async Model, Tokio & Safety Hazards**: [05-async-waiting-model-and-syntax.md](chapters/05-async-waiting-model-and-syntax.md) → [06-future-internals-and-executors.md](chapters/06-future-internals-and-executors.md) → [07-tokio-runtime-tasks-and-join.md](chapters/07-tokio-runtime-tasks-and-join.md) → [08-async-pitfalls-blocking-and-locks.md](chapters/08-async-pitfalls-blocking-and-locks.md) → [02-tokio-scanner-timeouts-and-concurrency.md](playbooks/02-tokio-scanner-timeouts-and-concurrency.md) → [09-future-cancellation-joinset-and-pin.md](chapters/09-future-cancellation-joinset-and-pin.md) → [cheatsheet.md](cheatsheet.md)
6. **Axum HTTP API & Hardening**: [10-axum-http-api-middleware-and-shutdown.md](chapters/10-axum-http-api-middleware-and-shutdown.md) → [04-async-axum-service-lab.md](exercises/04-async-axum-service-lab.md) → [03-axum-service-operations-and-shutdown.md](playbooks/03-axum-service-operations-and-shutdown.md) → [01-async-runtime-and-future-reference.md](reference/01-async-runtime-and-future-reference.md) → [02-smart-pointers-sync-and-diagnostics.md](reference/02-smart-pointers-sync-and-diagnostics.md)

### 2. Chronological Lecture Progression (Modules 10–11)

Best if you are matching video timestamps, incremental commits, or compiler diagnostics sequentially: follow Chapters 01 → 02 → 03 → 04 → `patterns.md` (for `OnceLock`/`LazyLock` introduced in Lecture 54) → `playbooks/01-sync-tcp-scanner-intake.md` → Chapters 05 → 06 → 07 → `playbooks/02-tokio-scanner-timeouts-and-concurrency.md` → `reference/01-async-runtime-and-future-reference.md` → Chapters 08 → 09 → 10, then exercises and operational playbooks.

### 3. Service-First Architecture Drilldown

Best for experienced Rust developers who want to stand up `parcels-server` TCP intake and the Axum JSON API first (`chapters/04` → `playbooks/01` → `chapters/05` → `chapters/07` → `playbooks/02` → `chapters/10`), then inspect `Future` internals, async hazards, synchronization primitives, and single-threaded smart pointers underneath (`chapters/06` → `chapters/08` → `chapters/09` → `exercises/04` → `chapters/03` → `patterns.md` → `chapters/02` → `chapters/01`).

## How Practice & Solutions Work

Exercises in `exercises/` are explicitly labeled **inferred practice adaptations** grounded in the compiler errors, runtime panics, and `curl` verifications demonstrated in the course. Always attempt each task and run `cargo check` / `cargo test` before opening the corresponding file in `solutions/`.
