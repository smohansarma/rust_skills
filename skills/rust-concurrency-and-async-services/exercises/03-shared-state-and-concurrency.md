# Exercise 3: Shared State, Atomics, Deadlocks & Sync TCP Intake

> **Inferred Practice Adaptation**: The source course walks through `Mutex` poisoning/slow-I/O bugs, `RwLock` trade-offs, `AtomicU64` lost updates, silent lock-order deadlocks, and `TcpListener` hardening gaps directly; this standalone lab is an inferred adaptation built from those verified cases. Attempt all tasks before opening [solutions/03-shared-state-and-concurrency.md](../solutions/03-shared-state-and-concurrency.md).

## User Job

Eliminate slow `Mutex` critical sections, `AtomicU64` lost-update races, and silent multi-lock deadlocks, and configure `OnceLock`/`LazyLock` and `TcpListener` safely.

---

## Task 1: Fix `MutexGuard` Scope, Poisoning, and `RwLock` Selection

1. Identify the concurrency bug in this snippet (`su-054`):
   ```rust
   let mut map = board.lock().unwrap();
   map.insert(scan.code, scan.status);
   log.write_all(line.as_bytes())?;
   ```
   Rewrite it so the `MutexGuard` is released before disk I/O.
2. Explain what `Err(PoisonError)` from `.lock()` means and compare `.unwrap()` vs. `err.into_inner()` (`sh11-su-052`).
3. Your parcel board has many desk clerks reading and few scanners writing. You switch to `Arc<RwLock<HashMap<...>>>`. Name **two** caveats you must still watch for (`su-73-05`, `su-73-06`).

## Task 2: Fix an `AtomicU64` Lost-Update Race & Silent Deadlock

1. Why does the following compile cleanly with zero warnings yet lose scan counts under load (`su-73-11`, `su-73-12`)?
   ```rust
   static SCANS: AtomicU64 = AtomicU64::new(0);
   let n = SCANS.load(Ordering::SeqCst);
   SCANS.store(n + 1, Ordering::SeqCst);
   ```
   Fix it in one line and state when `Ordering::Relaxed` vs. `Ordering::SeqCst` is appropriate (`su-73-09`).
2. Thread A locks `board` then `correction_log`. Thread B locks `correction_log` then `board` (`su-73-14`, `su-73-15`, `su-73-16`).
   - Why won't `cargo check` warn you?
   - What happens at runtime when both threads acquire their first lock simultaneously?
   - How do you fix it structurally?

## Task 3: Sync TCP Intake & Global Config (`OnceLock`, `LazyLock`, `TcpListener`)

1. Contrast `OnceLock` (Rust 1.70) and `LazyLock` (Rust 1.80) for storing read-only startup `Settings` (`su-74-07`, `su-74-08`).
2. A developer binds `TcpListener::bind("127.0.0.1:7878")?`, tests locally, and deploys—then every Wi-Fi scanner fails to connect (`su-74-03`). What change fixes LAN connectivity?
3. List the **four** production hardening gaps still present in a basic `BufReader::lines()` `TcpListener` handler (`su-74-06`).

---

## Success Criteria

- `MutexGuard` drops inside a tight `{ ... }` block before `write_all`.
- Atomic increment uses `SCANS.fetch_add(1, ...)` rather than `load` + `store`.
- Global lock order (`board` -> `correction_log`) is enforced on both threads.
- `0.0.0.0:7878` and all four TCP hardening gaps (TLS, auth, max line size, read timeout) are identified.

## Progressive Hints

- **Hint 1**: Rust `MutexGuard` unlocks when dropped (`}`), not via an explicit `.unlock()` method.
- **Hint 2**: An atomic `load` followed by `store` is **two** separate steps; another thread can interleave between them.
- **Hint 3**: Safe Rust stops **data races**, not **race conditions** (`load`+`store`) or **deadlocks** (`su-75-04`).

## Retry Loop

Re-audit each snippet against Rust's safety boundary (`sh11-su-033`, `su-75-04`): if a bug compiles cleanly (`load`+`store`, lock-order cycle, holding lock across disk I/O), trace thread interleaving step by step before opening [solutions/03-shared-state-and-concurrency.md](../solutions/03-shared-state-and-concurrency.md).
