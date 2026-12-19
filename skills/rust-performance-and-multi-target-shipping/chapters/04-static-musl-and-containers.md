# Chapter 4: Static `musl` Binaries and Minimal Containers

> **User job:** Compile `parcel-server` into a portable static Linux executable using `x86_64-unknown-linux-musl`, avoid cross-linker pitfalls, and package it inside a ~6 MB `FROM scratch` (or `distroless`) non-root container that binds `0.0.0.0` and handles `SIGTERM`.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Build a single workspace release binary with `cargo build --release -p parcel-server`.
2. Diagnose why dynamically linked `glibc` binaries fail on older Linux hosts and fix portability with `x86_64-unknown-linux-musl`.
3. Explain target triples (`rustc -vV`), `musl` caveats (C dependencies and allocator contention), and cross-linking tools (`cross`, `cargo-zigbuild`).
4. Author a multi-stage `Dockerfile` using `FROM scratch` (or `distroless`), non-root `USER 10001`, `/data` `VOLUME` + `ENV`, `0.0.0.0` binding, and `SIGTERM` shutdown.

---

## 1. Building a Single Release Binary and the `glibc` Portability Trap (`u-91-01`, `u-91-02`)

Shipping a Rust service begins with compiling the target workspace member (`-p` selects one package such as `parcel-server` alongside `parcel-core` and `scanner-cli`):

```bash
cargo build --release -p parcel-server
```

Cargo compiles all Rust crate dependencies into one executable under `target/release/`.

**The Linux `glibc` caveat (`u-91-02`):** By default on Linux, that executable **dynamically links** to the system C library (`glibc`, such as `glibc 2.39` on Ubuntu 24.04). Copying a binary compiled on a newer Linux distribution onto an older Linux server can fail at startup when the binary asks for a newer `glibc` version than the host provides.

---

## 2. Target Triples and Static Linking with `musl` (`u-91-03`, `u-91-04`, `u-91-05`)

Rust identifies build machines and target destinations with a **target triple**:
`<processor>-<vendor>-<os>[-<abi/c-lib>]`

| Triple | Processor | Vendor | OS | C Library |
| :--- | :--- | :--- | :--- | :--- |
| `x86_64-unknown-linux-gnu` | 64-bit Intel/AMD | `unknown` (generic) | `linux` | `gnu` (`glibc`) |
| `aarch64-apple-darwin` | Apple Silicon | `apple` | `darwin` (macOS) | — |
| `x86_64-unknown-linux-musl` | 64-bit Intel/AMD | `unknown` | `linux` | `musl` (statically linked) |

Run `rustc -vV` to print your current machine's `host` triple (for example, `aarch64-apple-darwin`).

### Building a Static `musl` Binary (`u-91-04`)

Install the standard library (`rust-std`) for the `musl` target once, then compile:

```bash
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl -p parcel-server
```

Because Rust's `musl` targets **statically link** the small `musl` C library into the executable by default, the single output binary runs across both older and newer 64-bit Linux hosts.

### Two `musl` Production Caveats (`u-91-05`)

Before shipping a static `musl` binary, check two things:
1. **C dependencies:** Any C code pulled in by a Rust crate must also receive a `musl` build (pure-Rust crates compile cleanly; C-backed crates need a `musl`-capable C toolchain).
2. **Multi-threaded allocator contention:** `musl`'s default memory allocator can bottleneck when many threads allocate concurrently; allocation-heavy services often swap in an alternative allocator.

---

## 3. Cross-Compiling Linker Errors (`cross` and `cargo-zigbuild`) (`u-91-06`)

`rustup target add` downloads `rust-std`, **not** a target C linker. Compiling from macOS for `x86_64-unknown-linux-musl` often fails at the final link step:

```text
error: linking with 'cc' failed: exit status: 1
ld: unknown option: --as-needed
```

Two standard tools resolve missing cross-linkers:
- **`cross`:** Runs the Cargo build inside a container preconfigured with the target linker and sysroot.
- **`cargo-zigbuild`:** Uses the Zig compiler as a cross-platform linker.

---

## 4. Multi-Stage Docker Builds: `FROM scratch` vs. `distroless` (`u-91-07`, `u-91-08`)

The `rust:1.92` builder image is **~1.5 GB** because it contains the full compiler toolchain. A **two-stage Dockerfile** compiles the static `musl` binary in stage 1 and copies only the single executable into an empty `FROM scratch` image in stage 2:

```dockerfile
# stage 1: build
FROM rust:1.92 AS build
RUN apt-get update && apt-get install -y musl-tools
RUN rustup target add x86_64-unknown-linux-musl
WORKDIR /src
COPY . .
RUN cargo build --release --target x86_64-unknown-linux-musl -p parcel-server
RUN cp target/x86_64-unknown-linux-musl/release/parcel-server /

# stage 2: just the file
FROM scratch
COPY --from=build /parcel-server /
ENTRYPOINT ["/parcel-server"]
```

- **Size & attack surface:** The resulting image is **~6 MB** (vs. ~1.5 GB; an unstripped/recap build may sit around ~9.8 MB) and contains **no `/bin/sh` and no `apt`**, giving attackers far less utility if compromised.
- **`scratch` vs. `distroless` (`u-91-08`):** `FROM scratch` contains **no HTTPS CA certificates and no timezone files**. If the service makes outbound TLS calls or needs timezone data, switch stage 2 to a **`distroless`** base image, which stays tiny while including root CA certificates and timezone data (still without a shell or package manager).

---

## 5. Non-Root User, `/data` Volume, `0.0.0.0`, and `SIGTERM` (`u-91-09`, `u-91-10`, `u-91-11`)

To run `parcel-server` cleanly in production containers:

```dockerfile
FROM scratch
COPY --from=build /parcel-server /
COPY --from=build --chown=10001 /data /data
USER 10001
ENV PARCELS_FILE=/data/parcels.json
ENV SCANS_LOG=/data/scans.log
ENV PORT=8080
VOLUME /data
EXPOSE 8080
ENTRYPOINT ["/parcel-server"]
```

1. **Non-root persistence (`u-91-09`):** `USER 10001` drops root privileges, `--chown=10001` grants the non-root UID write access to `/data` (`parcels.json`, `scans.log`), `ENV` configures file paths and `PORT=8080`, and `VOLUME /data` persists state across container restarts.
2. **Bind `0.0.0.0`, not `localhost` (`u-91-10`):** Binding `127.0.0.1` (`localhost`) traps the server inside the container's loopback interface; bind **`0.0.0.0`** so external traffic reaches it.
3. **`EXPOSE` vs. `docker run -p` (`u-91-10`):** `EXPOSE 8080` in a `Dockerfile` is documentation only; **`docker run -p`** actually publishes the port on the host.
4. **Handle `SIGTERM`, not only `Ctrl+C` (`u-91-10`):** `docker stop` sends **`SIGTERM`** (not `SIGINT` / `Ctrl+C`). A Tokio server awaiting only `tokio::signal::ctrl_c()` ignores `SIGTERM` and gets forcefully killed (`SIGKILL`) after Docker's timeout without clean shutdown. Listen for both `SIGINT` and `SIGTERM`.

*Looking ahead (`u-91-11`):* Beyond server containers, the same `cxb-parcels` pricing and tracking logic is needed in two non-server environments: **a web browser** and **a microcontroller with no operating system**.

---

## Common Misconceptions

- **Misconception:** "Running `rustup target add x86_64-unknown-linux-musl` on macOS gives you everything needed to cross-compile a Linux binary."
  **Correction:** `rustup` provides `rust-std` for the target, not a Linux linker; without `cross` or `cargo-zigbuild` (or building inside a Linux container), linking fails (`ld: unknown option: --as-needed`).
- **Misconception:** "`EXPOSE 8080` in a Dockerfile opens the port to the host, and `docker stop` triggers `ctrl_c()`."
  **Correction:** `EXPOSE` is purely metadata (`docker run -p` publishes ports), and `docker stop` sends `SIGTERM` rather than `SIGINT`.
- **Misconception:** "`FROM scratch` works identically for every Rust service."
  **Correction:** `scratch` omits CA root certificates and timezone data; services that verify TLS certificates or rely on system tzdata need `distroless` (or explicit cert/tzdata files).

---

## Practice Prompts

### Retrieval
1. Why can a `cargo build --release` binary built on Ubuntu 24.04 (`glibc 2.39`) fail to start on an older Linux server, and what target triple eliminates that dependency?
2. List the two caveats to verify before shipping a static `musl` binary.
3. What happens when `docker stop` stops a container whose Rust server only awaits `tokio::signal::ctrl_c()`?

### Transfer
- You are reviewing a teammate's `Dockerfile` for a Rust HTTP service that calls an external HTTPS API and stores state in `/var/app/state.json`. They used `FROM scratch`, bound `127.0.0.1:8080`, wrote `EXPOSE 8080`, and omitted `USER`. Identify every runtime or operational failure this causes and how to fix each one.
