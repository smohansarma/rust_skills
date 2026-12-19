# Reference 1: Async Rust, Tokio Runtime & Axum Quick Reference

## User Job

Look up exact Tokio primitives, `Future`/executor mechanics, async safety rules, Axum extractors/middleware, and shutdown/port rules without rereading full chapters.

---

## 1. Async Model & `Future` Internals

| Concept | Mechanism / Signature | Key Rule / Caveat |
| :--- | :--- | :--- |
| `async fn` desugaring | `async fn f() -> T` returns `impl Future<Output = T>` | **Lazy**: calling it executes nothing until `.await`ed or polled; forgetting `.await` triggers an unused-`Future` warning (`su-77-04`, `su-77-05`). |
| `.await` & state machine | Compiler builds an `enum` storing variables live across `.await` points | Returns immediately if `Ready`; suspends and yields worker thread if `Pending` (`su-77-06`, `su-77-07`). |
| Executor & `Waker` | Runtime calls `poll()` (`Ready` / `Pending`); `Waker` notifies executor on I/O readiness | `std` provides `Future` + `async`/`.await` only—pick `tokio` (servers), `smol`, or `embassy` (embedded) (`su-77-08`, `su-77-09`). |
| Memory footprint | OS thread: **~2 MB** stack vs. parked async task: **~1 KB** state | Async helps **waiting** concurrency (thousands of idle sockets), **never** CPU speed (40 ms CPU work takes 40 ms and hogs the worker) (`su-77-02`, `su-77-10`). |
| `Pin` | Wrapper guaranteeing a value will not move in memory | Needed when re-polling a future across `select!` iterations (`E0277: PhantomPinned cannot be unpinned` -> `tokio::pin!`) (`su-12`). |

---

## 2. Tokio Primitives & `tokio::spawn` Bounds

- **Booting**: `#[tokio::main] async fn main()` avoids `error[E0752]: main function is not allowed to be async` (`su-78-02`). Add via `cargo add tokio --features full` (`su-78-01`).
- **`tokio::spawn` bounds**: Spawned tasks require **`'static` (owned data, no local borrows)** + **`Send`** (work-stealing runtime may move tasks across worker threads) (`su-78-06`).
- **Sync helpers inside async**: Pure CPU functions like `parse_scan(&line)` stay ordinary synchronous `fn`s (`su-77-03`, `su-78-04`).
- **Composition macros & helpers**:
  - `tokio::join!(a, b)`: runs independent futures concurrently on the **same task**, returning `(res_a, res_b)` (`su-78-07`).
  - `tokio::select! { ... }`: races futures, executes the first winner, and **drops** losing futures (`su-78-08`).
  - `tokio::time::timeout(dur, fut).await`: returns `Ok(res)` or `Err(_elapsed)`; drops `fut` on expiry (`su-78-09`).
  - `tokio::task::JoinSet`: tracks spawned sub-tasks and drains results via `join_next().await` instead of dropping `JoinHandle`s (`su-10`).

---

## 3. Decision Rules: Three Common Async Pitfalls

1. **Blocking on Tokio worker threads (`su-02`, `su-03`)**:
   - *Symptom*: `std::fs::File`, `std::thread::sleep`, or heavy CPU compiles cleanly yet stalls all tasks sharing that worker.
   - *Rule*: Switch to `tokio::fs::File` / `tokio::time::sleep`, or offload to `tokio::task::spawn_blocking(|| ...)`.
2. **Holding `std::sync` lock guards across `.await` (`su-04`, `su-05`, `su-06`, `su-07`)**:
   - *Symptom*: `cargo check` rejects `tokio::spawn` with `'future cannot be sent between threads safely'`.
   - *Rule*: Keep `std::sync::Mutex` / `RwLock` inside a tight `{ ... }` block so the guard drops **before** `.await` (cheaper). Switch to `tokio::sync::Mutex` / `RwLock` only when a guard must stay held across `.await`.
3. **Unsafe mid-step cancellation (`su-08`, `su-09`, `su-10`, `su-11`)**:
   - *Symptom*: Dropped future (`select!` / `timeout`) stops silently at `.await`; wrapping `log_scan` + `board.update` in `timeout` leaves torn state.
   - *Rule*: Only wrap **cancel-safe** waits (e.g., `BufReader::lines().next_line()`) in `timeout`; keep multi-step state updates outside `timeout`.

---

## 4. Axum HTTP API, Observability & Shutdown

| Feature | Exact Pattern / Behavior | Reference |
| :--- | :--- | :--- |
| Route parameter | `.route("/parcels/{code}", get(get_parcel))` (curly braces in current Axum) | `su-16` |
| Shared state | `.with_state(state)` with `Arc<AppState>` (`tokio::sync::RwLock<HashMap<...>>`) | `su-17` |
| Extractors & DTO | `State(app): State<Arc<AppState>>`, `Path(code): Path<String>` -> `Result<Json<ParcelView>, StatusCode>` (`ParcelView` omits `weight_g`) | `su-18`, `su-20` |
| HTTP statuses | `200 OK` JSON (`TrackingCode` via `collect_str`, `Status::Van { number }`), `404 Not Found`, `400 Bad Request` | `su-19`, `su-21` |
| Tracing | `tracing_subscriber::fmt::init()`, `info!`/`warn!` fields, `.layer(TraceLayer::new_for_http())` (`DEBUG` completion logs) | `su-24`, `su-25` |
| Timeouts | Tower `TimeoutLayer` (e.g., `10s`) returns `408 Request Timeout` and cancels slow handler futures | `su-26` |
| Port config | `std::env::var("PORT")`: defaults to `8080` if unset; `.parse().expect("PORT must be a number")` fails fast on invalid input | `su-30` |
| Graceful shutdown | `tokio_util::sync::CancellationToken` shared between `axum::serve(...).with_graceful_shutdown(...)` and `run_intake`; await `axum::serve` then `intake.await??` | `su-27`, `su-28`, `su-29` |
| Unimplemented scope | Auth, TLS, rate limits, health checks, forced shutdown deadline, bounded TCP line lengths | `su-31`, `su-74-06` |
