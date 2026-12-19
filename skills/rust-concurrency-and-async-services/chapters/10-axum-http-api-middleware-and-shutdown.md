# Chapter 10: Axum JSON HTTP API, Tracing, Middleware, and Coordinated Shutdown

## User Job

Expose the shared CXB parcel status board over a customer-facing Axum JSON HTTP API alongside TCP scanner intake, harden it with structured `tracing`, `TraceLayer`, `TimeoutLayer`, `PORT` configuration, and `CancellationToken` graceful shutdown, and accurately bound remaining production gaps.

## Learning Objectives

- Build an Axum `Router` with curly-brace path parameters (`/parcels/{code}`), `State<Arc<AppState>>`, `Path<String>`, and `Result<Json<ParcelView>, StatusCode>` DTO responses (`200`, `400`, `404`).
- Coordinate TCP scanner intake (`7878`) and Axum HTTP (`8080`) over one `Arc<AppState>` (`tokio::sync::RwLock`) and detect subsystem failure with `tokio::select!`.
- Replace interleaved `println!` logs with `tracing` events/spans, `tracing_subscriber::fmt::init()`, and `tower_http::trace::TraceLayer`.
- Apply Tower `TimeoutLayer` (`408 Request Timeout`), `CancellationToken` graceful shutdown across both Axum and scanner intake, and fail-fast `PORT` environment configuration—while explicitly documenting what production features remain unimplemented.

---

## 1. Customer HTTP API with Axum (`Router`, Extractors, DTOs)

While handheld scanners connect via TCP line protocols, customer phones and browsers query parcel statuses over **HTTP** (requests with a method like `GET` and path; responses with a status code and body, e.g., `GET /parcels/CXB-48213NY`) (`su-13`, `su-14`).

**Axum** is a widely used Rust web framework built on Tokio where a `Router` maps HTTP methods and paths to async handler functions (`su-15`, `su-76-02`):

- **Current route parameter syntax**: In current versions of Axum, dynamic path segments use **curly braces** (`/parcels/{code}`), not older colon syntax (`:code`), wired with `.route("/parcels/{code}", get(get_parcel))` (`su-16`).

### Sharing State Between Scanner Intake and Axum

Share the parcel map between the TCP scanner intake and Axum handlers via `Arc<AppState>` attached with `.with_state(state)` (`su-17`):

- `AppState` holds `parcels: tokio::sync::RwLock<HashMap<TrackingCode, Parcel>>` loaded from `parcels.json` at startup (`su-17`).
- `RwLock` fits many concurrent customer readers and a scanner-intake writer (which acquires `.write().await` and calls `advance_to`). `tokio::sync::RwLock` yields the worker while waiting; `std::sync::RwLock` also works provided no guard crosses `.await` (`su-17`).

### Extractors, Validation, and `ParcelView` DTO

Axum handler arguments are **extractors** pulling values out of each request (`su-18`):

```rust
async fn get_parcel(
    State(app): State<Arc<AppState>>,
    Path(code): Path<String>,
) -> Result<Json<ParcelView>, StatusCode> {
    let code = TrackingCode::parse(&code).map_err(|_| StatusCode::BAD_REQUEST)?;
    let map = app.parcels.read().await;
    let p = map.get(&code).ok_or(StatusCode::NOT_FOUND)?;
    Ok(Json(ParcelView::from(p)))
}
```

- **Status mapping** (`su-19`):
  - Invalid tracking code -> `400 Bad Request` (malformed caller input).
  - Valid code missing from map -> `404 Not Found`.
- **Why `ParcelView` instead of `Parcel`** (`su-20`): The stored `Parcel` struct includes `weight_g: u32`; returning a `#[derive(Serialize)] ParcelView` DTO exposing only `code`, `city`, and `status` prevents leaking internal fields or breaking clients when internal fields evolve.
- `Json(...)` sets `content-type: application/json` and `200 OK`; `Result<Json<ParcelView>, StatusCode>` converts either branch into an HTTP response (`su-20`).

### Verified `curl` Behavior

Testing with `curl` confirms the Serde JSON formats (`TrackingCode` serializes via `collect_str`, `Status::Van { number: u32 }` as a nested object) (`su-21`):
- `curl -i localhost:8080/parcels/CXB-48213NY` -> `HTTP/1.1 200 OK`, `content-type: application/json`, `{"code":"CXB-48213NY","city":"Denver","status":{"Van":{"number":12}}}`
- `CXB-00000AA` -> `404 Not Found`
- `HELLO` -> `400 Bad Request`

### Running Intake and Axum Together (`tokio::select!`)

During normal operation, run scanner intake (port `7878`) and Axum HTTP (port `8080`) sharing one `AppState` and await both with `tokio::select!` (`su-22`):

- Keeping `intake`'s `JoinHandle` in `tokio::select! { r = intake => ..., r = serve => ... }` ensures that if intake fails to bind or stops unexpectedly, `main` terminates with diagnostics instead of silently serving a stale parcel board (`su-22`).

---

## 2. Structured Observability with `tracing` & `TraceLayer`

Concurrent `println!` output from thousands of requests interleaves (`looking up CXB-2210`, `looking up CXB-1042`) with no way to correlate one customer's request (`su-23`).

The **`tracing`** crate separates recording structured **events** (`info!`, `warn!` with key-value fields) and **spans** (named work units whose fields propagate to inner events) from **subscribers** that format/route output (`su-24`):

```rust
// Top of main:
tracing_subscriber::fmt::init();

// Inside get_parcel:
info!(code = %code, "looking up parcel");
// On missing parcel:
warn!(code = %code, "no such parcel");
```

Adding Tower's **`TraceLayer::new_for_http()`** via `.layer(TraceLayer::new_for_http())` wraps every handler before and after each request, opening a per-request span (`request{method=GET uri=/parcels/...}`) and logging completion status and duration at `DEBUG` level by default (`su-25`).

---

## 3. Request Timeouts (`TimeoutLayer`)

Wrapping the `Router` with `tower-http`'s timeout layer returns **`408 Request Timeout`** and drops slow handler futures (e.g., at `10s`) (`su-26`).

- Protects against slow disks or stuck locks hanging HTTP requests indefinitely (`su-26`).
- Relies on the exact dropped-future cancellation semantics from Chapter 9: any atomic multi-step work must stay out of cancelable timeouts (`su-26`).

---

## 4. Coordinated Graceful Shutdown (`CancellationToken`)

Without graceful shutdown, `Ctrl+C` kills in-flight HTTP requests mid-response (`su-27`). Axum supports `.with_graceful_shutdown(shutdown_signal())` awaiting `tokio::signal::ctrl_c()`, which stops accepting new connections and lets in-flight requests finish (`su-27`).

However, when `main` returns, Tokio drops any remaining background tasks—including scanner intake (`su-28`). Coordinate both subsystems with `tokio_util::sync::CancellationToken`:

![Graceful shutdown with CancellationToken](../assets/graceful-shutdown-cancellation-token.png)

```rust
async fn shutdown_signal(token: CancellationToken) {
    tokio::signal::ctrl_c().await.expect("Ctrl+C handler");
    info!("shutdown signal received");
    token.cancel();
}

// In main, after state:
let token = CancellationToken::new();
let intake = tokio::spawn(run_intake(state.clone(), token.clone()));
axum::serve(listener, app)
    .with_graceful_shutdown(shutdown_signal(token.clone()))
    .await?;
intake.await??;
```

- Canceling one `CancellationToken` notifies every cloned holder so `run_intake` stops accepting new scanners and finishes active two-step scans (`1 scans.log` -> `2 board`) before exiting (`su-28`).
- **Shutdown ordering qualification**: If `intake` finishes draining **before** the last HTTP request completes after `Ctrl+C`, `main` must still await `axum::serve` to completion (which the sequential `.await?` above does), whereas an unexpected `intake` exit *without* cancellation remains an error (`su-29`). (Compare with `su-22`'s `select!` during live operation before shutdown.)

---

## 5. `PORT` Env Config & Explicit Production Scope Boundaries

Read the HTTP listening port from `std::env::var("PORT")`, defaulting to `8080` when missing, and **fail fast** at startup if `PORT` is non-numeric so typos never silently bind `8080` (`su-30`):

```rust
let port: u16 = match std::env::var("PORT") {
    Ok(p) => p.parse().expect("PORT must be a number"),
    Err(_) => 8080,
};
let listener = TcpListener::bind(("0.0.0.0", port)).await?;
```

### Explicit Remaining Production Gaps

Even after adding `tracing`, 10-second timeouts, `CancellationToken` graceful shutdown, and `PORT` configuration (leaving `get_parcel` clean), the course explicitly bounds what remains unimplemented for public production deployment (`su-31`, `su-74-06`):
- **Authentication** and **TLS** encryption
- **Rate limiting**
- **Health check** endpoints
- **Shutdown timeout deadline** (forcing exit if a client refuses to close)
- **Bounded TCP line lengths** on scanner intake

Modules 10–11 summarize cleanly (`su-32`, `su-33`): async multiplexes waiting across connections via lazy `Future` state machines polled by Tokio (`join!`, `select!`, `timeout`), avoiding worker blocking (`spawn_blocking`), `!Send` guards across `.await`, and unsafe mid-step cancellation, while pairing Axum (`200`/`404`/`400`) with `tracing`, timeouts, `PORT` config, and coordinated shutdown.

---

## Retrieval & Transfer Prompts

1. **Retrieval**: Why does `get_parcel` return `Json<ParcelView>` instead of `Json<Parcel>`, and why must `main` still await `axum::serve` even if `intake` finishes draining first after `Ctrl+C`?
2. **Transfer**: Suppose a service uses `TimeoutLayer::new(Duration::from_secs(10))` on an Axum `POST /shipments` handler that first charges an external ledger and then inserts a row in an in-memory map. Explain why a `408 Request Timeout` can leave the ledger and map inconsistent, and how to restructure the critical work.
