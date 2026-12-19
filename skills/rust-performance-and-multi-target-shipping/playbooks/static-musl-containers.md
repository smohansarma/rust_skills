# Playbook: Static `musl` Containers

> **User job:** Compile a portable static `x86_64-unknown-linux-musl` binary for `parcel-server` and ship it in a minimal non-root `FROM scratch` or `distroless` container with persistent `/data` storage and clean `SIGTERM` shutdown.

## When to Use
Use this playbook when deploying a Rust server or CLI from a developer workstation (macOS or newer Linux) onto Linux hosts or container runtimes.

---

## Operational Playbook

### Step 1: Check Host Triple and Target Requirements
1. Inspect your machine's triple with `rustc -vV`.
2. Decide whether a single Linux binary suffices (`cargo build --release -p parcel-server`) or if cross-distro Linux portability requires static `musl` linking (`x86_64-unknown-linux-musl`).
3. Verify that any C dependencies in workspace crates support `musl` builds; if high multi-threaded allocation contention is observed, evaluate swapping the allocator.

### Step 2: Build the Static `musl` Binary
- **Inside Linux / Docker builder (`rust:1.92`):**
  1. Install `musl-tools`.
  2. Run `rustup target add x86_64-unknown-linux-musl`.
  3. Build `cargo build --release --target x86_64-unknown-linux-musl -p parcel-server`.
- **Cross-compiling from macOS (`aarch64-apple-darwin`):**
  Use `cross` (containerized linker) or `cargo-zigbuild` (Zig linker) instead of bare `cargo build --target ...` to avoid host linker errors (`ld: unknown option: --as-needed`).

### Step 3: Package a Two-Stage Minimal Container
1. Copy `/parcel-server` from the `build` stage into **`FROM scratch`** (~6 MB, no shell, no `apt`), **or** into **`distroless`** if the service needs HTTPS root CA certificates or timezone files.
2. Create and own `/data` for UID `10001` (`COPY --from=build --chown=10001 /data /data`), set `USER 10001`, declare `ENV` paths (`PARCELS_FILE`, `SCANS_LOG`, `PORT=8080`), `VOLUME /data`, `EXPOSE 8080`, and `ENTRYPOINT ["/parcel-server"]`.

### Step 4: Configure Container Networking and Signal Handling
1. Bind the server listener to **`0.0.0.0`** (not `localhost` / `127.0.0.1`).
2. Publish the port when launching (`docker run -p 8080:8080 ...`) since `EXPOSE` only documents it.
3. Handle **`SIGTERM`** alongside `SIGINT` (`ctrl_c()`) in the server's graceful-shutdown handler so `docker stop` drains work cleanly instead of timing out to `SIGKILL`.

---

## Expected State
- Final container image is minimal (~6–10 MB vs. ~1.5 GB builder), contains no `/bin/sh` or package manager, runs as non-root `USER 10001`, persists `/data` across container replacements, accepts external traffic via `0.0.0.0:8080`, and exits cleanly on `docker stop`.

---

## Validation
- Verify `docker images` shows a ~6–10 MB final image rather than ~1.5 GB.
- Verify external HTTP requests reach the published `docker run -p` port (confirming `0.0.0.0` binding).
- Verify `/data/parcels.json` and `/data/scans.log` remain writable by UID `10001` and survive container recreation when a volume is mounted on `/data`.
- Verify `docker stop` triggers graceful shutdown immediately rather than hanging until Docker's forced-kill timeout.

---

## Recovery
- **Startup fails on older Linux with missing `glibc` version:** Rebuild targeting `x86_64-unknown-linux-musl` instead of `x86_64-unknown-linux-gnu`.
- **`error: linking with 'cc' failed` / `ld: unknown option: --as-needed` on macOS:** Build via `cross`, `cargo-zigbuild`, or inside the Docker stage-1 `rust` Linux container.
- **Outbound HTTPS or timezone lookup fails in `FROM scratch`:** Switch stage 2 to a `distroless` base image that retains CA certificates and tzdata.
- **Container unreachable from host despite `EXPOSE 8080`:** Bind `0.0.0.0` in Rust and pass `-p 8080:8080` to `docker run`.
- **Container hangs on `docker stop` and loses in-flight state:** Add `SIGTERM` handling alongside `tokio::signal::ctrl_c()`.
