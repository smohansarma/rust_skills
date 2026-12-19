# Exercise 4 (Capstone Lab): Tokio Async Safety & Axum Parcel Service

> **Inferred Practice Adaptation**: The source course walks through `E0752`, unused `Future` warnings, blocking workers, `!Send` lock guards, timeout cancellation, `Pin` (`E0277`), Axum `curl` outputs, `TraceLayer`/`TimeoutLayer`, `PORT` parsing, and `CancellationToken` shutdown; this integrated capstone lab is an inferred adaptation combining those verified requirements. Attempt all tasks before opening [solutions/04-async-axum-service-lab.md](../solutions/04-async-axum-service-lab.md).

## User Job

Synthesize the full Module 10–11 skill by fixing all three async concurrency hazards in `parcels-server` and wiring a complete Axum JSON HTTP API with `tracing`, timeouts, `PORT` env validation, and `CancellationToken` graceful shutdown.

---

## Part 1: Async Mechanics & Three Common Async Mistakes

1. **Lazy `Future` & `E0752`** (`su-77-04`, `su-77-05`, `su-78-02`):
   - Why does `async fn main() { read_scan(&mut r); }` fail `cargo check` with `E0752` AND emit an unused-`Future` warning? Fix both.
2. **Blocking the Worker Thread** (`su-02`, `su-03`):
   - Inside `async fn handle_scanner`, writing logs with `std::fs::File::options().append(true).open(LOG)?` passes `cargo build`. Explain the runtime failure under load and write both fixes (`tokio::fs` vs. `tokio::task::spawn_blocking`).
3. **Holding a `std::sync` Lock Guard Across `.await`** (`su-04`..`su-07`):
   - Explain why holding `let mut b = board.write().unwrap();` across `log_scan(&line).await?;` inside `tokio::spawn` fails with `'future cannot be sent between threads safely'`. Give both fixes and state when `std::sync::Mutex` is still preferable to `tokio::sync::Mutex`.
4. **Timeout Cancellation & `Pin`** (`su-08`..`su-12`):
   - Why is `timeout(SIXTY, lines.next_line())` safe, while wrapping `log_scan` + `board.write().await.update(&scan)` in `timeout` creates stale API reads?
   - If you store spawned save futures instead of awaiting inline, how do you avoid dropping `JoinHandle`s?
   - Why does polling `&mut sleep` inside `tokio::select!` trigger `E0277: PhantomPinned cannot be unpinned`, and how do you fix it?

---

## Part 2 (Capstone Synthesis): Complete `parcels-server` Intake + Axum Service

Design and verify the integrated `parcels-server` architecture combining TCP scanner intake (`7878`) and Axum HTTP (`PORT` or `8080`) (`su-15`..`su-31`):

1. **Shared State & DTO**:
   - Define `AppState` sharing `tokio::sync::RwLock<HashMap<TrackingCode, Parcel>>` across intake and Axum via `Arc<AppState>` and `.with_state(state)`.
   - Implement `GET /parcels/{code}` (note curly-brace syntax!) returning `Result<Json<ParcelView>, StatusCode>` so `weight_g` stays private and `curl` returns `200 OK` JSON, `404 Not Found`, or `400 Bad Request`.
2. **Observability & Timeouts**:
   - Initialize `tracing_subscriber::fmt::init()`, emit `info!`/`warn!` events with `code = %code`, attach `TraceLayer::new_for_http()`, and add a `10s` HTTP timeout returning `408 Request Timeout`.
3. **Fail-Fast `PORT` & Coordinated Shutdown**:
   - Read `PORT` from `std::env::var("PORT")`, defaulting to `8080` when unset and panicking at startup on non-numeric values.
   - Coordinate shutdown with `tokio_util::sync::CancellationToken` between `axum::serve(...).with_graceful_shutdown(...)` and `run_intake`, awaiting `axum::serve` and then `intake.await??`.
4. **Scope Check**:
   - List the **six** production hardening items explicitly still absent from this service (`su-31`, `su-74-06`).

---

## Success Criteria

- Zero blocking `std` I/O on Tokio workers; zero `std::sync` guards held across `.await`; cancel-safe 60s timeout only around `lines.next_line()`.
- `/parcels/{code}` returns `200` (`ParcelView` without `weight_g`), `404`, and `400` cleanly.
- `PORT=abc` fails immediately at startup; `Ctrl+C` cancels `CancellationToken`, lets Axum finish in-flight requests, and drains active two-step scanner updates before exiting.
- Remaining production gaps (auth, TLS, rate limits, health checks, shutdown deadline, bounded TCP line lengths) are explicitly bounded.

## Progressive Hints

- **Hint 1**: `std` locks are `!Send` because some OSes require unlocking on the locking thread; put them in `{ ... }` before `.await` or use `tokio::sync`.
- **Hint 2**: `tokio::pin!(sleep);` pins a stack future so `&mut sleep` can be polled across `select!` iterations.
- **Hint 3**: In coordinated shutdown, `axum::serve(...).with_graceful_shutdown(shutdown_signal(token.clone())).await?;` runs before `intake.await??;` so `main` never drops `axum::serve` early if `intake` drains first.

## Retry Loop

Check each subsystem with `cargo check`, then verify the HTTP statuses (`200`, `404`, `400`), `PORT=bad`, and `Ctrl+C` drain sequence before opening [solutions/04-async-axum-service-lab.md](../solutions/04-async-axum-service-lab.md).
