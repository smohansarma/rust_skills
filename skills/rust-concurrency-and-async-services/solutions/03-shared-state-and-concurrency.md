# Solution 3: Shared State, Atomics, Deadlocks & Sync TCP Intake

> **After-Attempt Solution & Inferred Rubric**: Open this file only after attempting [exercises/03-shared-state-and-concurrency.md](../exercises/03-shared-state-and-concurrency.md). The scored rubric below is an **inferred assessment adaptation** grounded in the source's verified synchronization bugs and server rules.

---

## Task 1 Solution (`Mutex`, Poisoning, `RwLock`)

1. **Tight guard scope** (`su-054`): Holding `MutexGuard` across disk I/O (`write_all`) blocks all other threads waiting on `board`. Drop the guard first:
   ```rust
   {
       let mut map = board.lock().unwrap();
       map.insert(scan.code, scan.status);
   } // guard drops before slow disk I/O
   log.write_all(line.as_bytes())?;
   ```
2. **Poisoning (`LockResult`)** (`sh11-su-052`): If a thread panics while holding a `MutexGuard`, the lock becomes poisoned and `.lock()` returns `Err(PoisonError)`. `.unwrap()` propagates the panic; `err.into_inner()` recovers the guard only when you know the protected data's invariant remains valid.
3. **`RwLock` caveats** (`su-73-05`, `su-73-06`):
   - **OS-dependent writer starvation**: Continuous overlapping reads can starve a waiting writer on some OSes.
   - **Brief-read overhead**: `RwLock` can be slower or no faster than `Mutex` when reads are short—benchmark before switching.

---

## Task 2 Solution (`AtomicU64` & Global Lock Order)

1. **Atomic lost update** (`su-73-09`, `su-73-11`, `su-73-12`):
   - `load` + `store` executes as two separate steps; two threads can both load `40` and both store `41`, losing an update (a memory-safe race condition).
   - **Fix**: `SCANS.fetch_add(1, Ordering::Relaxed);` (for an independent counter) or `Ordering::SeqCst` (when unsure about cross-thread ordering).
2. **Silent deadlock** (`su-73-14`, `su-73-15`, `su-73-16`):
   - `cargo check` emits **no warning** because deadlocks are memory-safe in Rust.
   - At runtime, if Thread A holds `board` and Thread B holds `correction_log` simultaneously, both block forever (`exported: 0 rows`, silent freeze).
   - **Fix**: Enforce **one global lock acquisition order** (both threads lock `board` first, then `correction_log`) and minimize simultaneous lock holds.

---

## Task 3 Solution (`OnceLock`, `LazyLock`, `TcpListener`)

1. **`OnceLock` vs. `LazyLock`** (`su-74-07`, `su-74-08`): `OnceLock<Settings>` (Rust 1.70) starts empty and requires an explicit `SETTINGS.set(...)` call (e.g., in `main`); `LazyLock<Settings>` (Rust 1.80) stores an initialization closure and runs it automatically on first read.
2. **LAN binding** (`su-74-03`): Bind `"0.0.0.0:7878"` (all IPv4 interfaces) instead of `"127.0.0.1:7878"` (localhost only).
3. **Four TCP hardening gaps** (`su-74-06`):
   1. No TLS encryption.
   2. No authentication.
   3. No maximum line-length limit (`BufReader::lines()` reads unbounded bytes until `\n`).
   4. No read timeout.

---

## Scored Rubric (Inferred — 10 Points)

| Criterion | Points | Evidence Required |
| :--- | :---: | :--- |
| `MutexGuard` scoped before I/O + poisoning + `RwLock` caveats | 4 | `{ ... }` drop before `write_all`, `PoisonError::into_inner`, starvation & benchmark caveats (`sh11-su-052`, `su-054`, `su-73-05`, `su-73-06`) |
| `AtomicU64::fetch_add` + global lock ordering | 3 | Explains `load`+`store` race, `Relaxed`/`SeqCst`, silent deadlock & fixed order (`su-73-09`..`su-73-16`) |
| `OnceLock`/`LazyLock`, `0.0.0.0:7878`, and 4 TCP gaps | 3 | Accurate version/init split, `0.0.0.0` fix, TLS/auth/line-limit/timeout (`su-74-03`, `su-74-06`..`su-74-08`) |
