# Playbook 3: Axum HTTP Service Operations, Middleware & Coordinated Shutdown

## User Job

Operate the `parcels-server` Axum JSON tracking API alongside TCP scanner intake with `tracing` observability, 10s request timeouts, `PORT` env configuration, and coordinated `CancellationToken` graceful shutdown—while honoring explicit production boundaries.

---

## Step-by-Step Operational Workflow

### 1. Wire Shared `AppState` & Axum Router
- Share `Arc<AppState>` (containing `tokio::sync::RwLock<HashMap<TrackingCode, Parcel>>` loaded from `parcels.json`) between TCP scanner intake and Axum via `.with_state(state)` (`su-17`).
- Define route `/parcels/{code}` using **curly braces** (`get(get_parcel)`) (`su-16`).
- In `get_parcel(State(app), Path(code))`:
  - Parse `TrackingCode::parse(&code).map_err(|_| StatusCode::BAD_REQUEST)?` (`400`).
  - Read-lock `app.parcels.read().await` and look up `code`, returning `StatusCode::NOT_FOUND` (`404`) if absent.
  - Return `Ok(Json(ParcelView::from(p)))` (`200`), keeping internal `Parcel` fields like `weight_g` out of the public JSON contract (`su-19`, `su-20`).

### 2. Enable Structured `tracing`, `TraceLayer`, and `TimeoutLayer`
- Call `tracing_subscriber::fmt::init();` at the top of `main` (`su-24`).
- Emit key-value events (`info!(code = %code, "looking up parcel");`, `warn!(code = %code, "no such parcel");`) (`su-24`).
- Attach Tower middleware to the `Router`:
  - `.layer(TraceLayer::new_for_http())` for automatic per-request spans (`request{method=GET uri=/parcels/...}`) and `DEBUG` completion status/duration (`su-25`).
  - Tower HTTP timeout layer (e.g., `10s`) returning `408 Request Timeout` and dropping stalled handler futures (`su-26`). Never place atomic multi-step mutations inside a cancelable timeout (`su-26`).

### 3. Configure `PORT` Fail-Fast & Coordinate Shutdown
- Parse `PORT` from `std::env::var("PORT")`: default to `8080` if unset, and **fail fast** (`.parse().expect("PORT must be a number")`) if set to a non-numeric value (`su-30`).
- Bind `TcpListener::bind(("0.0.0.0", port)).await?` (`su-30`).
- Create `let token = CancellationToken::new();` (`tokio_util::sync::CancellationToken`) and clone it into both `run_intake(state.clone(), token.clone())` and `shutdown_signal(token.clone())` (`su-28`):

![Graceful shutdown with CancellationToken](../assets/graceful-shutdown-cancellation-token.png)

- Wire `axum::serve(listener, app).with_graceful_shutdown(shutdown_signal(token.clone())).await?;` followed by `intake.await??;` so `main` waits for **both** in-flight HTTP requests and active two-step scanner intake tasks to drain (`su-27`, `su-28`, `su-29`).
- *(Note: During live operation prior to `Ctrl+C`, monitor `intake` via `tokio::select!` or handle errors so an unexpected `intake` exit without cancellation does not silently leave HTTP serving stale data (`su-22`, `su-29`).)*

---

## Expected State

- `curl -i localhost:8080/parcels/CXB-48213NY` -> `HTTP/1.1 200 OK`, `content-type: application/json`, `{"code":"CXB-48213NY","city":"Denver","status":{"Van":{"number":12}}}` (`su-21`).
- `curl -i localhost:8080/parcels/CXB-00000AA` -> `404 Not Found` (`su-21`).
- `curl -i localhost:8080/parcels/HELLO` -> `400 Bad Request` (`su-21`).
- On `Ctrl+C`, `shutdown_signal` logs `"shutdown signal received"`, cancels `token`, Axum stops accepting new HTTP connections and finishes in-flight requests, and `intake` drains active two-step scans before `main` exits (`su-27`, `su-28`, `su-29`).

## Validation

- Run the three `curl -i` checks above (`200`, `404`, `400`) and verify `weight_g` does not appear in the JSON payload (`su-20`, `su-21`).
- Start with `PORT=invalid` and verify startup fails immediately rather than silently falling back to `8080` (`su-30`).
- Send `Ctrl+C` while an HTTP request or active scan is in flight and verify clean drain logs before exit (`su-28`).

## Recovery & Explicit Scope Limits

- **404 on routes that look valid**: Verify route syntax uses `{code}` curly braces rather than legacy `:code` (`su-16`).
- **Missing `DEBUG` request logs**: Check `RUST_LOG` or subscriber filter configuration—`TraceLayer::new_for_http()` logs finished requests at `DEBUG` level by default (`su-25`).
- **Explicit unimplemented production controls**: This service intentionally does **not** yet include **authentication, TLS, rate limiting, health checks, a forced shutdown deadline, or bounded TCP line lengths** (`su-31`, `su-74-06`). Place behind a trusted reverse proxy / private network or implement those controls before public deployment.
