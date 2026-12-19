# Solution 4 (Capstone Lab): Tokio Async Safety & Axum Parcel Service

> **After-Attempt Solution & Inferred Rubric**: Open this file only after attempting [exercises/04-async-axum-service-lab.md](../exercises/04-async-axum-service-lab.md). The scored rubric below is an **inferred assessment adaptation** grounded in the source's verified Tokio diagnostics, `curl` checks, and `parcels-server` architecture.

---

## Part 1 Solution: Async Mechanics & Three Async Mistakes

1. **`E0752` & unused `Future`** (`su-77-04`, `su-77-05`, `su-78-02`):
   - `async fn main` fails `E0752` because no executor exists at entry to poll it; annotate with `#[tokio::main]`.
   - `read_scan(&mut r);` returns a lazy `impl Future` that is dropped unused without running (triggering the unused-`Future` warning); fix by calling `read_scan(&mut r).await`.
2. **Blocking Tokio workers** (`su-02`, `su-03`):
   - `std::fs::File` (and `std::thread::sleep` / long CPU work) stalls the worker thread and every task queued on it silently.
   - **Fixes**: Use `tokio::fs::File` + `AsyncWriteExt::write_all(...).await?` (and `tokio::time::sleep`), **or** offload blocking/CPU work to `tokio::task::spawn_blocking(|| ...).await`.
3. **`std::sync` guards across `.await`** (`su-04`..`su-07`):
   - `std::sync::RwLockWriteGuard` / `MutexGuard` is `!Send` (some OSes require unlocking on the locking thread), while `tokio::spawn` requires a `Send` future so tasks can resume on another worker thread.
   - **Fixes**: Scope `std::sync` lock updates inside `{ ... }` so the guard drops **before** `.await` (preferred for short updates—cheaper), **or** use `tokio::sync::RwLock`/`Mutex` when a guard must cross `.await`.
4. **Cancellation, `JoinSet`, and `Pin`** (`su-08`..`su-12`):
   - `lines.next_line()` is **cancel-safe** (dropping it loses no buffered bytes), whereas wrapping `log_scan` + `board.write().await.update` in `timeout` can drop the future after `log_scan` and before `update`, leaving `scans.log` and the API board out of sync. Keep multi-step updates outside `timeout`.
   - Track spawned sub-tasks in a `tokio::task::JoinSet` and drain with `while let Some(res) = tasks.join_next().await { res??; }`.
   - Polling `&mut sleep` across `select!` iterations triggers `E0277: PhantomPinned cannot be unpinned` because paused futures can be self-referential; pin it with `tokio::pin!(sleep);`.

---

## Part 2 Solution (Capstone Synthesis): `parcels-server` Architecture

1. **Shared State, Route, & `ParcelView` DTO** (`su-16`..`su-21`):
   ```rust
   struct AppState {
       parcels: tokio::sync::RwLock<HashMap<TrackingCode, Parcel>>,
   }

   let app = Router::new()
       .route("/parcels/{code}", get(get_parcel))
       .layer(TraceLayer::new_for_http())
       // + Tower 10s TimeoutLayer returning 408 Request Timeout
       .with_state(state);

   async fn get_parcel(
       State(app): State<Arc<AppState>>,
       Path(code): Path<String>,
   ) -> Result<Json<ParcelView>, StatusCode> {
       info!(code = %code, "looking up parcel");
       let code = TrackingCode::parse(&code).map_err(|_| StatusCode::BAD_REQUEST)?;
       let map = app.parcels.read().await;
       let Some(p) = map.get(&code) else {
           warn!(code = %code, "no such parcel");
           return Err(StatusCode::NOT_FOUND);
       };
       Ok(Json(ParcelView::from(p)))
   }
   ```
   - `ParcelView` omits `weight_g` so internal fields do not leak or break API responses.
   - Verified responses: `200 OK` JSON (`{"code":"CXB-48213NY","city":"Denver","status":{"Van":{"number":12}}}`), `404 Not Found` (`CXB-00000AA`), `400 Bad Request` (`HELLO`).
2. **Tracing & Timeouts** (`su-24`..`su-26`):
   - Call `tracing_subscriber::fmt::init();` at the top of `main`.
   - `TraceLayer::new_for_http()` opens per-request spans (`request{method=GET uri=/parcels/...}`) and logs `DEBUG` status/duration.
   - `10s` timeout layer returns `408 Request Timeout` and drops slow handler futures.
3. **Fail-Fast `PORT` & Coordinated Shutdown** (`su-27`..`su-30`):
   ```rust
   async fn shutdown_signal(token: CancellationToken) {
       tokio::signal::ctrl_c().await.expect("Ctrl+C handler");
       info!("shutdown signal received");
       token.cancel();
   }

   let port: u16 = match std::env::var("PORT") {
       Ok(p) => p.parse().expect("PORT must be a number"),
       Err(_) => 8080,
   };
   let listener = TcpListener::bind(("0.0.0.0", port)).await?;
   let token = CancellationToken::new();
   let intake = tokio::spawn(run_intake(state.clone(), token.clone()));

   axum::serve(listener, app)
       .with_graceful_shutdown(shutdown_signal(token.clone()))
       .await?;
   intake.await??;
   ```
   Awaiting `axum::serve` and then `intake.await??` ensures `main` still waits for Axum's in-flight HTTP requests even if `intake` drains first after `Ctrl+C` (while noting `su-22` monitors `intake` failures during live operation before shutdown).
4. **Explicit Production Scope Gaps** (`su-31`, `su-74-06`):
   1. Authentication
   2. TLS encryption
   3. Rate limiting
   4. Health check endpoints
   5. Forced shutdown timeout deadline
   6. Bounded TCP line lengths

---

## Scored Rubric (Inferred — 16 Points)

| Criterion | Points | Evidence Required |
| :--- | :---: | :--- |
| `E0752` (`#[tokio::main]`) + unused `Future` (`.await`) | 2 | Correct causes and fixes (`su-77-04`, `su-77-05`, `su-78-02`) |
| Worker blocking fixed (`tokio::fs` / `spawn_blocking`) | 2 | Explains silent stall + both remedies (`su-02`, `su-03`) |
| `!Send` guard across `.await` fixed (`{ ... }` vs. `tokio::sync`) | 2 | Explains thread-affinity + work-stealing + cost preference (`su-04`..`su-07`) |
| Cancel-safe timeout, `JoinSet`, and `tokio::pin!` | 3 | Explains torn two-step state, `next_line()` cancel-safety, `JoinSet`, `E0277` (`su-08`..`su-12`) |
| Axum `/parcels/{code}`, `ParcelView`, `200`/`404`/`400` | 3 | Curly-brace route, `State`/`Path`, `ParcelView` omitting `weight_g` (`su-16`..`su-21`) |
| `tracing`, `TraceLayer`, `10s` timeout, `PORT`, `CancellationToken`, 6 gaps | 4 | Fail-fast `PORT`, sequential `axum::serve` + `intake.await??`, all 6 gaps (`su-24`..`su-31`, `su-74-06`) |
