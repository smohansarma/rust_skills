---
name: "rust-concurrency-and-async-services"
description: "Select single- and multi-threaded smart pointers (Box, Rc, RefCell, Cell, Weak, Arc), coordinate OS threads with mpsc channels, Mutex, RwLock, and AtomicU64, and build async Tokio services and Axum JSON HTTP APIs with TraceLayer/TimeoutLayer middleware, spawn_blocking, and CancellationToken shutdown."
---
<!-- video-to-skill:course-skill:v2 -->
# Rust Smart Pointers, Concurrency, Tokio Async, and Axum Web APIs

Covers Modules 10-11 (plus Module 9's concurrent-scanner handoff m9-s5-u04) on the CXB Parcels / parcels-server codebase: single-threaded smart pointers (Box, Rc, RefCell, Cell, Weak), OS threads, Send/Sync, mpsc channels, thread::scope, Arc/Mutex/RwLock/AtomicU64, OnceLock/LazyLock, deadlock ordering, synchronous TCP intake and its scaling wall, async Futures/executors, Tokio tasks/join!/select!/timeout, async pitfalls (blocking workers, !Send guards, cancellation, Pin), and Axum JSON HTTP APIs with tracing, TimeoutLayer, PORT config, and CancellationToken shutdown.

## How to use this skill

Act as a grounded teacher and practitioner for this course. Match the user's goal automatically (learning, practice, application, or quick lookup) instead of making them pick a mode. Load only the smallest relevant file and stay honest about what the source actually covers.

Artifacts are written in English. Respond in the user's language unless they ask otherwise.

## Empty invocation

When invoked with no specific request, load no supporting file, inspect no project, run no command, and create no file. Reply with this welcome and wait:

> Welcome to Rust Concurrency & Async Services (Modules 10-11 on parcels-server). Type `start` to begin the recommended track, or tell me what you want to learn, practice, build, or look up.

Keep the welcome brief and offer `start`. You may mention 2–3 core topics from this page if helpful, but do not open other files or dump a full syllabus.

## Initial context

Once the user starts, ask only the missing questions below (at most three in one turn; short answers are enough):

- Which layer do you want to start with: smart pointers, threads & shared state, or Tokio & Axum services?
- Are you learning the mental models step by step, diagnosing a Rust compiler error, or standing up parcels-server?
- Would you like to test yourself with an inferred diagnostic lab before viewing the solution?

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

- rust-types-errors-and-collections
- rust-generics-traits-and-lifetimes

## Core principles

- Box<T> provides 1-to-1 heap ownership for trait objects (Box<dyn Label>) and fixed-size recursive types (E0072). _Evidence: [RUST Full Course in 4 Hours [FREE] 03:04:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11088); high confidence; `skill-principle-01`._
- Rc<T> shares single-threaded read-only ownership; compose RefCell<T> or Cell<T> for interior mutability and Weak<T> to break memory-leaking cycles. _Evidence: [RUST Full Course in 4 Hours [FREE] 03:10:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11431); high confidence; `skill-principle-02`._
- Send and Sync eliminate data races at compile time, while logical race conditions (atomic load+store, event order) and deadlocks remain the developer's responsibility. _Evidence: [RUST Full Course in 4 Hours [FREE] 03:12:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11555); high confidence; `skill-principle-03`._
- Prefer share-nothing mpsc channels or zero-clone std::thread::scope when possible; use Arc<RwLock<T>>/Arc<Mutex<T>>, AtomicU64::fetch_add, and one global lock order for shared mutable state. _Evidence: [RUST Full Course in 4 Hours [FREE] 03:24:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=12253); high confidence; `skill-principle-04`._
- Async tasks multiplex ~1 KB parked Futures across few worker threads for waiting I/O, never speeding up CPU math; keep blocking work in spawn_blocking, keep std locks out of .await, and keep multi-step updates outside cancelable timeouts. _Evidence: [RUST Full Course in 4 Hours [FREE] 03:40:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13200); high confidence; `skill-principle-05`._
- Expose public Axum DTOs (ParcelView) over shared Arc<AppState> with tracing, timeouts, fail-fast PORT validation, and CancellationToken coordinated shutdown while bounding unimplemented production controls. _Evidence: [RUST Full Course in 4 Hours [FREE] 03:44:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=13470); high confidence; `skill-principle-06`._

## Capability profile

- Learn: **strong**
- Practice: **medium**
- Apply: **strong**
- Reference: **strong**
- Rationale: Learn, Apply, and Reference match Analyze's strong ceilings via complete conceptual walkthroughs, verified parcels-server implementations, and diagnostic/API lookup tables. Practice is capped at medium to match Analyze's ceiling because standalone exercises and scored rubrics are inferred adaptations built from source-verified compiler errors, panics, and curl checks.

## Learning paths

### Capability-Layered Mastery: Ownership Models to Resilient Async Services **Recommended**

Recommended default for learners and practitioners building a reusable mental model for choosing smart pointers, thread primitives, Tokio async tasks, and Axum HTTP middleware without premature async hazards.

- [Chapter 1: Single-Threaded Smart Pointers (Box, Rc, RefCell, Cell, Weak)](chapters/01-single-threaded-smart-pointers.md) — Use when learning or reviewing Box, Rc, RefCell, Cell, Weak, E0072, E0594, runtime borrow panics, or reference-cycle leaks.. Topics: Box, Rc, RefCell, Cell, Weak, E0072, E0594, reference-cycles.
- [Exercise 1: Smart Pointers & Compiler/Runtime Diagnostics](exercises/01-smart-pointers-diagnostics.md) — Use when practicing E0072, E0594, RefCell borrow panics, Cell<T>, and breaking Rc cycles with Weak<T> before viewing solutions.. Topics: Box, Rc, RefCell, Cell, Weak, E0072, E0594.
- [Learning Path: Rust Smart Pointers, Concurrency, Tokio Async, and Axum Web APIs](learning-path.md) — Use when orienting a learner across the three supported curriculum tracks or locating the next chapter, playbook, exercise, or reference guide.. Topics: curriculum-tracks, module-10-11-overview, parcels-server.
- [Chapter 2: OS Threads, Send/Sync, mpsc Channels, and std::thread::scope](chapters/02-threads-send-sync-and-channels.md) — Use when learning std::thread::spawn, E0373, E0277, Send/Sync marker traits, mpsc channels, or zero-clone scoped threads.. Topics: threads, Send, Sync, E0373, E0277, mpsc, thread-scope.
- [Exercise 2: Threads, Send/Sync, mpsc Channels & thread::scope](exercises/02-threads-and-send-sync.md) — Use when practicing E0373, E0277 (Rc not Send), mpsc writer hangs, and std::thread::scope zero-clone parallelization.. Topics: threads, E0373, E0277, Send, mpsc, thread-scope.
- [Chapter 3: Shared Mutable State (Arc, Mutex, RwLock, AtomicU64) & Deadlocks](chapters/03-shared-state-atomics-and-deadlocks.md) — Use when learning Arc, Mutex poisoning, RwLock trade-offs, AtomicU64 orderings and fetch_add, or preventing lock-order deadlocks.. Topics: Arc, Mutex, PoisonError, RwLock, AtomicU64, Ordering, deadlocks.
- [Shared Ownership, Synchronization & Global Initialization Patterns](patterns.md) — Use when selecting between Arc<Mutex<T>>, Arc<RwLock<T>>, AtomicU64, OnceLock, LazyLock, or designing a deadlock-free global lock order.. Topics: Arc, Mutex, RwLock, AtomicU64, OnceLock, LazyLock, lock-ordering.
- [Exercise 3: Shared State, Atomics, Deadlocks & Sync TCP Intake](exercises/03-shared-state-and-concurrency.md) — Use when practicing Mutex guard scoping, PoisonError, RwLock caveats, AtomicU64 fetch_add, global lock ordering, and TCP intake configuration.. Topics: Mutex, RwLock, AtomicU64, deadlocks, OnceLock, LazyLock, TcpListener.
- [Chapter 4: Synchronous TCP Server (parcels-server) & the Scaling Wall](chapters/04-sync-tcp-server-parcels.md) — Use when learning synchronous TcpListener intake, 0.0.0.0 vs 127.0.0.1 binding, OnceLock/LazyLock config, TCP hardening gaps, or thread-per-connection limits.. Topics: TcpListener, BufReader, OnceLock, LazyLock, scaling-wall, hardening-gaps.
- [Playbook 1: Synchronous TCP Scanner Intake (parcels-server)](playbooks/01-sync-tcp-scanner-intake.md) — Use when implementing or operating the synchronous thread-per-connection TCP scanner intake server for tens of LAN devices.. Topics: TcpListener, mpsc, Arc-RwLock, AtomicU64, OnceLock, lock-order.
- [Chapter 5: The Async Waiting Model, async fn, and .await](chapters/05-async-waiting-model-and-syntax.md) — Use when learning why async scales waiting I/O, how async fn returns a lazy Future, why forgetting .await does nothing, and why async does not speed up CPU math.. Topics: async-fn, await, lazy-future, cpu-vs-io.
- [Chapter 6: Future Internals, State Machines, and Executors](chapters/06-future-internals-and-executors.md) — Use when learning how .await suspends, compiler-generated enum state machines, poll()/Waker loops, and why std omits a built-in async runtime.. Topics: Future, state-machine, poll, Waker, executor, tokio, smol, embassy.
- [Chapter 7: Tokio Runtime, tokio::spawn, join!, select!, and timeout](chapters/07-tokio-runtime-tasks-and-join.md) — Use when migrating TCP intake to Tokio, fixing E0752 with #[tokio::main], satisfying Send + 'static on tokio::spawn, or using join!/select!/timeout.. Topics: tokio, E0752, tokio-spawn, join!, select!, timeout.
- [Chapter 8: Async Pitfalls — Blocking Workers & !Send Lock Guards](chapters/08-async-pitfalls-blocking-and-locks.md) — Use when diagnosing silent worker stalls from std::fs/std::thread::sleep or 'future cannot be sent between threads safely' from std lock guards.. Topics: spawn_blocking, blocking-io, Send-guard, tokio-sync-Mutex.
- [Playbook 2: Tokio Async Scanner Intake, Timeouts & Concurrency Safety](playbooks/02-tokio-scanner-timeouts-and-concurrency.md) — Use when migrating parcels-server intake to Tokio, adding 60s silence timeouts, and auditing async tasks for worker-thread blocking or cancellation bugs.. Topics: tokio, spawn_blocking, timeout, cancel-safe, JoinSet.
- [Chapter 9: Future Cancellation, Cancel-Safety, JoinSet, and Pin](chapters/09-future-cancellation-joinset-and-pin.md) — Use when designing cancel-safe timeouts, preventing torn two-step updates on dropped futures, tracking sub-tasks with JoinSet, or fixing PhantomPinned E0277.. Topics: cancellation, cancel-safe, JoinSet, Pin, PhantomPinned.
- [Async & Tokio Worker-Thread Cheat Sheet](cheatsheet.md) — Use as a one-page cheat sheet on Future mechanics, Tokio composition macros, and worker-thread sharing hazards before async pitfalls.. Topics: cheatsheet, tokio, Future, worker-threads.
- [Chapter 10: Axum JSON HTTP API, Tracing, Middleware, and Coordinated Shutdown](chapters/10-axum-http-api-middleware-and-shutdown.md) — Use when building Axum routes (/parcels/{code}), extractors, ParcelView DTOs, tracing/TraceLayer, TimeoutLayer, PORT config, and CancellationToken shutdown.. Topics: axum, State, Path, Json, tracing, TraceLayer, TimeoutLayer, CancellationToken, PORT.
- [Playbook 3: Axum HTTP Service Operations, Middleware & Coordinated Shutdown](playbooks/03-axum-service-operations-and-shutdown.md) — Use when standing up, validating with curl, configuring PORT, or gracefully shutting down the Axum tracking service alongside TCP intake.. Topics: axum, curl, tracing, TimeoutLayer, CancellationToken, PORT.
- [Exercise 4 (Capstone Lab): Tokio Async Safety & Axum Parcel Service](exercises/04-async-axum-service-lab.md) — Use as the integrated capstone lab synthesizing Tokio async pitfall fixes with the full Axum HTTP API, tracing, timeouts, PORT config, and CancellationToken shutdown.. Topics: capstone, tokio, spawn_blocking, JoinSet, Pin, axum, CancellationToken.
- [Reference 1: Async Rust, Tokio Runtime & Axum Quick Reference](reference/01-async-runtime-and-future-reference.md) — Use for fast lookup of Future/executor mechanics, Tokio macros, async safety decision rules, Axum extractors, curl expectations, and shutdown wiring.. Topics: reference, Future, tokio, axum, tracing, CancellationToken.
- [Reference 2: Smart Pointers, Synchronization & Compiler Diagnostics](reference/02-smart-pointers-sync-and-diagnostics.md) — Use for fast lookup of Box/Rc/RefCell/Cell/Weak/Arc/Mutex/RwLock/AtomicU64/OnceLock/LazyLock selection rules and compiler error fixes.. Topics: reference, smart-pointers, diagnostics, E0072, E0594, E0373, E0277, E0752.

### Chronological Course Progression on parcels-server (Modules 10-11)

Use when following the original video lectures sequentially or matching timestamps, compiler diagnostics, and incremental commits on the parcels-server repository.

- [Learning Path: Rust Smart Pointers, Concurrency, Tokio Async, and Axum Web APIs](learning-path.md) — Use when orienting a learner across the three supported curriculum tracks or locating the next chapter, playbook, exercise, or reference guide.. Topics: curriculum-tracks, module-10-11-overview, parcels-server.
- [Chapter 1: Single-Threaded Smart Pointers (Box, Rc, RefCell, Cell, Weak)](chapters/01-single-threaded-smart-pointers.md) — Use when learning or reviewing Box, Rc, RefCell, Cell, Weak, E0072, E0594, runtime borrow panics, or reference-cycle leaks.. Topics: Box, Rc, RefCell, Cell, Weak, E0072, E0594, reference-cycles.
- [Chapter 2: OS Threads, Send/Sync, mpsc Channels, and std::thread::scope](chapters/02-threads-send-sync-and-channels.md) — Use when learning std::thread::spawn, E0373, E0277, Send/Sync marker traits, mpsc channels, or zero-clone scoped threads.. Topics: threads, Send, Sync, E0373, E0277, mpsc, thread-scope.
- [Chapter 3: Shared Mutable State (Arc, Mutex, RwLock, AtomicU64) & Deadlocks](chapters/03-shared-state-atomics-and-deadlocks.md) — Use when learning Arc, Mutex poisoning, RwLock trade-offs, AtomicU64 orderings and fetch_add, or preventing lock-order deadlocks.. Topics: Arc, Mutex, PoisonError, RwLock, AtomicU64, Ordering, deadlocks.
- [Chapter 4: Synchronous TCP Server (parcels-server) & the Scaling Wall](chapters/04-sync-tcp-server-parcels.md) — Use when learning synchronous TcpListener intake, 0.0.0.0 vs 127.0.0.1 binding, OnceLock/LazyLock config, TCP hardening gaps, or thread-per-connection limits.. Topics: TcpListener, BufReader, OnceLock, LazyLock, scaling-wall, hardening-gaps.
- [Shared Ownership, Synchronization & Global Initialization Patterns](patterns.md) — Use when selecting between Arc<Mutex<T>>, Arc<RwLock<T>>, AtomicU64, OnceLock, LazyLock, or designing a deadlock-free global lock order.. Topics: Arc, Mutex, RwLock, AtomicU64, OnceLock, LazyLock, lock-ordering.
- [Playbook 1: Synchronous TCP Scanner Intake (parcels-server)](playbooks/01-sync-tcp-scanner-intake.md) — Use when implementing or operating the synchronous thread-per-connection TCP scanner intake server for tens of LAN devices.. Topics: TcpListener, mpsc, Arc-RwLock, AtomicU64, OnceLock, lock-order.
- [Exercise 1: Smart Pointers & Compiler/Runtime Diagnostics](exercises/01-smart-pointers-diagnostics.md) — Use when practicing E0072, E0594, RefCell borrow panics, Cell<T>, and breaking Rc cycles with Weak<T> before viewing solutions.. Topics: Box, Rc, RefCell, Cell, Weak, E0072, E0594.
- [Exercise 2: Threads, Send/Sync, mpsc Channels & thread::scope](exercises/02-threads-and-send-sync.md) — Use when practicing E0373, E0277 (Rc not Send), mpsc writer hangs, and std::thread::scope zero-clone parallelization.. Topics: threads, E0373, E0277, Send, mpsc, thread-scope.
- [Exercise 3: Shared State, Atomics, Deadlocks & Sync TCP Intake](exercises/03-shared-state-and-concurrency.md) — Use when practicing Mutex guard scoping, PoisonError, RwLock caveats, AtomicU64 fetch_add, global lock ordering, and TCP intake configuration.. Topics: Mutex, RwLock, AtomicU64, deadlocks, OnceLock, LazyLock, TcpListener.
- [Chapter 5: The Async Waiting Model, async fn, and .await](chapters/05-async-waiting-model-and-syntax.md) — Use when learning why async scales waiting I/O, how async fn returns a lazy Future, why forgetting .await does nothing, and why async does not speed up CPU math.. Topics: async-fn, await, lazy-future, cpu-vs-io.
- [Chapter 6: Future Internals, State Machines, and Executors](chapters/06-future-internals-and-executors.md) — Use when learning how .await suspends, compiler-generated enum state machines, poll()/Waker loops, and why std omits a built-in async runtime.. Topics: Future, state-machine, poll, Waker, executor, tokio, smol, embassy.
- [Chapter 7: Tokio Runtime, tokio::spawn, join!, select!, and timeout](chapters/07-tokio-runtime-tasks-and-join.md) — Use when migrating TCP intake to Tokio, fixing E0752 with #[tokio::main], satisfying Send + 'static on tokio::spawn, or using join!/select!/timeout.. Topics: tokio, E0752, tokio-spawn, join!, select!, timeout.
- [Playbook 2: Tokio Async Scanner Intake, Timeouts & Concurrency Safety](playbooks/02-tokio-scanner-timeouts-and-concurrency.md) — Use when migrating parcels-server intake to Tokio, adding 60s silence timeouts, and auditing async tasks for worker-thread blocking or cancellation bugs.. Topics: tokio, spawn_blocking, timeout, cancel-safe, JoinSet.
- [Async & Tokio Worker-Thread Cheat Sheet](cheatsheet.md) — Use as a one-page cheat sheet on Future mechanics, Tokio composition macros, and worker-thread sharing hazards before async pitfalls.. Topics: cheatsheet, tokio, Future, worker-threads.
- [Chapter 8: Async Pitfalls — Blocking Workers & !Send Lock Guards](chapters/08-async-pitfalls-blocking-and-locks.md) — Use when diagnosing silent worker stalls from std::fs/std::thread::sleep or 'future cannot be sent between threads safely' from std lock guards.. Topics: spawn_blocking, blocking-io, Send-guard, tokio-sync-Mutex.
- [Chapter 9: Future Cancellation, Cancel-Safety, JoinSet, and Pin](chapters/09-future-cancellation-joinset-and-pin.md) — Use when designing cancel-safe timeouts, preventing torn two-step updates on dropped futures, tracking sub-tasks with JoinSet, or fixing PhantomPinned E0277.. Topics: cancellation, cancel-safe, JoinSet, Pin, PhantomPinned.
- [Chapter 10: Axum JSON HTTP API, Tracing, Middleware, and Coordinated Shutdown](chapters/10-axum-http-api-middleware-and-shutdown.md) — Use when building Axum routes (/parcels/{code}), extractors, ParcelView DTOs, tracing/TraceLayer, TimeoutLayer, PORT config, and CancellationToken shutdown.. Topics: axum, State, Path, Json, tracing, TraceLayer, TimeoutLayer, CancellationToken, PORT.
- [Playbook 3: Axum HTTP Service Operations, Middleware & Coordinated Shutdown](playbooks/03-axum-service-operations-and-shutdown.md) — Use when standing up, validating with curl, configuring PORT, or gracefully shutting down the Axum tracking service alongside TCP intake.. Topics: axum, curl, tracing, TimeoutLayer, CancellationToken, PORT.
- [Exercise 4 (Capstone Lab): Tokio Async Safety & Axum Parcel Service](exercises/04-async-axum-service-lab.md) — Use as the integrated capstone lab synthesizing Tokio async pitfall fixes with the full Axum HTTP API, tracing, timeouts, PORT config, and CancellationToken shutdown.. Topics: capstone, tokio, spawn_blocking, JoinSet, Pin, axum, CancellationToken.
- [Reference 1: Async Rust, Tokio Runtime & Axum Quick Reference](reference/01-async-runtime-and-future-reference.md) — Use for fast lookup of Future/executor mechanics, Tokio macros, async safety decision rules, Axum extractors, curl expectations, and shutdown wiring.. Topics: reference, Future, tokio, axum, tracing, CancellationToken.
- [Reference 2: Smart Pointers, Synchronization & Compiler Diagnostics](reference/02-smart-pointers-sync-and-diagnostics.md) — Use for fast lookup of Box/Rc/RefCell/Cell/Weak/Arc/Mutex/RwLock/AtomicU64/OnceLock/LazyLock selection rules and compiler error fixes.. Topics: reference, smart-pointers, diagnostics, E0072, E0594, E0373, E0277, E0752.

### Service-First Architecture: Build parcels-server from TCP and Axum Down to Primitives

Use for experienced Rust developers who want to stand up the TCP intake and Axum JSON API with tracing, timeouts, and CancellationToken first, then inspect async internals, synchronization, and smart pointers underneath.

- [Learning Path: Rust Smart Pointers, Concurrency, Tokio Async, and Axum Web APIs](learning-path.md) — Use when orienting a learner across the three supported curriculum tracks or locating the next chapter, playbook, exercise, or reference guide.. Topics: curriculum-tracks, module-10-11-overview, parcels-server.
- [Chapter 4: Synchronous TCP Server (parcels-server) & the Scaling Wall](chapters/04-sync-tcp-server-parcels.md) — Use when learning synchronous TcpListener intake, 0.0.0.0 vs 127.0.0.1 binding, OnceLock/LazyLock config, TCP hardening gaps, or thread-per-connection limits.. Topics: TcpListener, BufReader, OnceLock, LazyLock, scaling-wall, hardening-gaps.
- [Playbook 1: Synchronous TCP Scanner Intake (parcels-server)](playbooks/01-sync-tcp-scanner-intake.md) — Use when implementing or operating the synchronous thread-per-connection TCP scanner intake server for tens of LAN devices.. Topics: TcpListener, mpsc, Arc-RwLock, AtomicU64, OnceLock, lock-order.
- [Chapter 5: The Async Waiting Model, async fn, and .await](chapters/05-async-waiting-model-and-syntax.md) — Use when learning why async scales waiting I/O, how async fn returns a lazy Future, why forgetting .await does nothing, and why async does not speed up CPU math.. Topics: async-fn, await, lazy-future, cpu-vs-io.
- [Chapter 7: Tokio Runtime, tokio::spawn, join!, select!, and timeout](chapters/07-tokio-runtime-tasks-and-join.md) — Use when migrating TCP intake to Tokio, fixing E0752 with #[tokio::main], satisfying Send + 'static on tokio::spawn, or using join!/select!/timeout.. Topics: tokio, E0752, tokio-spawn, join!, select!, timeout.
- [Playbook 2: Tokio Async Scanner Intake, Timeouts & Concurrency Safety](playbooks/02-tokio-scanner-timeouts-and-concurrency.md) — Use when migrating parcels-server intake to Tokio, adding 60s silence timeouts, and auditing async tasks for worker-thread blocking or cancellation bugs.. Topics: tokio, spawn_blocking, timeout, cancel-safe, JoinSet.
- [Chapter 10: Axum JSON HTTP API, Tracing, Middleware, and Coordinated Shutdown](chapters/10-axum-http-api-middleware-and-shutdown.md) — Use when building Axum routes (/parcels/{code}), extractors, ParcelView DTOs, tracing/TraceLayer, TimeoutLayer, PORT config, and CancellationToken shutdown.. Topics: axum, State, Path, Json, tracing, TraceLayer, TimeoutLayer, CancellationToken, PORT.
- [Chapter 6: Future Internals, State Machines, and Executors](chapters/06-future-internals-and-executors.md) — Use when learning how .await suspends, compiler-generated enum state machines, poll()/Waker loops, and why std omits a built-in async runtime.. Topics: Future, state-machine, poll, Waker, executor, tokio, smol, embassy.
- [Async & Tokio Worker-Thread Cheat Sheet](cheatsheet.md) — Use as a one-page cheat sheet on Future mechanics, Tokio composition macros, and worker-thread sharing hazards before async pitfalls.. Topics: cheatsheet, tokio, Future, worker-threads.
- [Chapter 8: Async Pitfalls — Blocking Workers & !Send Lock Guards](chapters/08-async-pitfalls-blocking-and-locks.md) — Use when diagnosing silent worker stalls from std::fs/std::thread::sleep or 'future cannot be sent between threads safely' from std lock guards.. Topics: spawn_blocking, blocking-io, Send-guard, tokio-sync-Mutex.
- [Chapter 9: Future Cancellation, Cancel-Safety, JoinSet, and Pin](chapters/09-future-cancellation-joinset-and-pin.md) — Use when designing cancel-safe timeouts, preventing torn two-step updates on dropped futures, tracking sub-tasks with JoinSet, or fixing PhantomPinned E0277.. Topics: cancellation, cancel-safe, JoinSet, Pin, PhantomPinned.
- [Playbook 3: Axum HTTP Service Operations, Middleware & Coordinated Shutdown](playbooks/03-axum-service-operations-and-shutdown.md) — Use when standing up, validating with curl, configuring PORT, or gracefully shutting down the Axum tracking service alongside TCP intake.. Topics: axum, curl, tracing, TimeoutLayer, CancellationToken, PORT.
- [Exercise 4 (Capstone Lab): Tokio Async Safety & Axum Parcel Service](exercises/04-async-axum-service-lab.md) — Use as the integrated capstone lab synthesizing Tokio async pitfall fixes with the full Axum HTTP API, tracing, timeouts, PORT config, and CancellationToken shutdown.. Topics: capstone, tokio, spawn_blocking, JoinSet, Pin, axum, CancellationToken.
- [Reference 1: Async Rust, Tokio Runtime & Axum Quick Reference](reference/01-async-runtime-and-future-reference.md) — Use for fast lookup of Future/executor mechanics, Tokio macros, async safety decision rules, Axum extractors, curl expectations, and shutdown wiring.. Topics: reference, Future, tokio, axum, tracing, CancellationToken.
- [Chapter 3: Shared Mutable State (Arc, Mutex, RwLock, AtomicU64) & Deadlocks](chapters/03-shared-state-atomics-and-deadlocks.md) — Use when learning Arc, Mutex poisoning, RwLock trade-offs, AtomicU64 orderings and fetch_add, or preventing lock-order deadlocks.. Topics: Arc, Mutex, PoisonError, RwLock, AtomicU64, Ordering, deadlocks.
- [Shared Ownership, Synchronization & Global Initialization Patterns](patterns.md) — Use when selecting between Arc<Mutex<T>>, Arc<RwLock<T>>, AtomicU64, OnceLock, LazyLock, or designing a deadlock-free global lock order.. Topics: Arc, Mutex, RwLock, AtomicU64, OnceLock, LazyLock, lock-ordering.
- [Chapter 2: OS Threads, Send/Sync, mpsc Channels, and std::thread::scope](chapters/02-threads-send-sync-and-channels.md) — Use when learning std::thread::spawn, E0373, E0277, Send/Sync marker traits, mpsc channels, or zero-clone scoped threads.. Topics: threads, Send, Sync, E0373, E0277, mpsc, thread-scope.
- [Exercise 2: Threads, Send/Sync, mpsc Channels & thread::scope](exercises/02-threads-and-send-sync.md) — Use when practicing E0373, E0277 (Rc not Send), mpsc writer hangs, and std::thread::scope zero-clone parallelization.. Topics: threads, E0373, E0277, Send, mpsc, thread-scope.
- [Exercise 3: Shared State, Atomics, Deadlocks & Sync TCP Intake](exercises/03-shared-state-and-concurrency.md) — Use when practicing Mutex guard scoping, PoisonError, RwLock caveats, AtomicU64 fetch_add, global lock ordering, and TCP intake configuration.. Topics: Mutex, RwLock, AtomicU64, deadlocks, OnceLock, LazyLock, TcpListener.
- [Chapter 1: Single-Threaded Smart Pointers (Box, Rc, RefCell, Cell, Weak)](chapters/01-single-threaded-smart-pointers.md) — Use when learning or reviewing Box, Rc, RefCell, Cell, Weak, E0072, E0594, runtime borrow panics, or reference-cycle leaks.. Topics: Box, Rc, RefCell, Cell, Weak, E0072, E0594, reference-cycles.
- [Exercise 1: Smart Pointers & Compiler/Runtime Diagnostics](exercises/01-smart-pointers-diagnostics.md) — Use when practicing E0072, E0594, RefCell borrow panics, Cell<T>, and breaking Rc cycles with Weak<T> before viewing solutions.. Topics: Box, Rc, RefCell, Cell, Weak, E0072, E0594.
- [Reference 2: Smart Pointers, Synchronization & Compiler Diagnostics](reference/02-smart-pointers-sync-and-diagnostics.md) — Use for fast lookup of Box/Rc/RefCell/Cell/Weak/Arc/Mutex/RwLock/AtomicU64/OnceLock/LazyLock selection rules and compiler error fixes.. Topics: reference, smart-pointers, diagnostics, E0072, E0594, E0373, E0277, E0752.

Curriculum rationale: A thematic capability-layered sequence is recommended because it groups single-threaded smart pointers (Box, Rc, RefCell, Cell, Weak), cross-thread ownership and message passing (Send/Sync, mpsc, thread::scope), shared-state synchronization and global initialization (Arc, Mutex, RwLock, AtomicU64, OnceLock/LazyLock, lock ordering), the synchronous TCP scaling wall, Tokio async fundamentals paired directly with async safety hazards (blocking workers, !Send lock guards, future cancellation), and Axum HTTP service hardening into coherent decision layers. Compared to the lecture order, this avoids introducing tokio::select! and timeouts before cancellation safety, and co-locates OnceLock/LazyLock with static atomics rather than burying them inside TCP socket setup.

## Additional material

- No additional indexed files.
- Solutions and answer-bearing rubrics are kept separate; open them only after an attempt or explicit request.

## Scope and limits

- Practice capability ceiling is medium: the source course demonstrates compiler diagnostics, runtime panics, and curl outputs rather than standalone graded exercises, so exercises/ and after-attempt rubrics in solutions/ are explicitly labeled inferred adaptations.
- Production hardening gaps remain explicitly unimplemented in parcels-server: authentication, TLS encryption, rate limiting, health check endpoints, a forced shutdown deadline, and bounded TCP line lengths.
- RwLock writer priority is OS-dependent (Windows vs. Linux) and can starve writers under continuous reads; benchmark against Mutex when reads are short.
- OnceLock requires Rust 1.70+ and LazyLock requires Rust 1.80+.
- Source coverage status: **complete**.
- This Skill contains synthesized teaching material, not raw video, full subtitles, or the local workspace.
- See [source-map.md](source-map.md) for full topic coverage, [sources.md](sources.md) for source status, `provenance.json` for claim links, and `build-manifest.json` for build metadata.
