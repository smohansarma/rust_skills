# Source map

Full chronological index of ideas, examples, caveats, predictions, and open questions from the source material.

## RUST Full Course in 4 Hours [FREE]

### [04:10:06-04:10:42](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15005) · claim · `u-s4-01`

Module 13 roadmap covers profiling, release tuning, single-binary/container shipping, WebAssembly, `no_std`, Python bindings, and choosing Rust.

Previews Lectures 64–68 on the `cxb-parcels` system (`cargo build --release -p parcel-server`, flame graphs, `[profile.release]`, containers, WebAssembly, bare-metal devices, Python FFI, and project selection criteria).

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:10:42-04:11:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15041) · warning · `u-s5-01`

Before rewriting slow code, measure with `--release`: unoptimized `dev` builds severely distort performance numbers.

For 40,000 parcels and 300,000 scans, plain `cargo build` (`dev`, unoptimized) took `128.4 s` (>2 minutes), whereas `cargo build --release` dropped execution to `15.21 s`. The same rule applies to `parcel-server`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:11:20-04:11:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15080) · example · `u-s5-02`

Use `std::time::Instant::now()` and `.elapsed()` to time sections in code, noting timers reveal how long—not where—time was spent.

`Instant::now()` reads a monotonic clock that only moves forward; `.elapsed()` returns a `Duration` printed to stderr.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:11:40-04:12:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15099) · example · `u-s5-03`

Use sampling profilers (`cargo flamegraph --release`, `samply record`) with `debug = true` in `[profile.release]` to visualize hotspots.

A flame graph stacks called functions upward where bar width equals time spent. Setting `[profile.release] debug = true` keeps debug symbols so bars show function names instead of memory addresses.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:12:05-04:12:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15124) · example · `u-s5-04`

Replacing a linear `Vec` `Iterator::find` scan across 40,000 parcels with a `HashMap<&str, &Parcel>` cut report runtime from 15.21 s to under 1 second.

The flame graph showed `Iterator::find` called 300,000 times, linearly scanning up to 40,000 parcels per scan. Building `let by_code: HashMap<&str, &Parcel> = parcels.iter().map(|p| (p.code.as_str(), p)).collect();` makes each scan an O(1) `.get(...)` lookup, illustrating that better data structures beat compiler tweaks.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:12:37-04:12:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15156) · warning · `u-s5-05`

Place `[profile.release]` settings in the workspace root `Cargo.toml`, because Cargo ignores profiles in member crates.

Shown on screen: `[profile.release]` in `parcel-server/Cargo.toml` is ignored; settings like `opt-level = 3` (already the release default) must be in root `Cargo.toml`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:12:56-04:13:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15175) · recommendation · `u-s5-06`

Setting `lto = true` and `codegen-units = 1` in `[profile.release]` enables whole-program optimization at the cost of slower builds.

`lto = true` (Link-Time Optimization) optimizes across all crates; `codegen-units = 1` avoids splitting each crate into separate codegen units so the optimizer sees it whole.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:13:16-04:13:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15195) · warning · `u-s5-07`

`strip = true` shrinks release binaries by removing symbol names, causing crash backtraces and flame graphs to lose function names.

Shown in `[profile.release]` alongside `opt-level = 3`, `lto = true`, and `codegen-units = 1`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:13:25-04:13:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15204) · warning · `u-s5-08`

`panic = "abort"` skips stack unwinding and stops the entire process on any panic; leave default unwinding for multi-task servers like `parcel-server`.

Unwinding walks back up the stack cleaning up values; with `panic = "abort"`, one panicking task terminates the whole server instead of just that task.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:13:40-04:14:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15220) · example · `u-s5-09`

Use `criterion` with `cargo bench` on stable Rust to statistically compare microbenchmarks before and after a change.

`pricing/benches/price.rs` benchmarks `price_for(2.4, 3)` via `criterion_group!` and `criterion_main!`; `cargo bench` reports `[412.31 ns 415.02 ns 417.90 ns]` and `change: [-12.4% -11.6% -10.8%] (p = 0.00 < 0.05)` to separate real gains from noise.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:14:04-04:14:30](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15244) · qualification · `u-s5-10`

`rayon` (`.par_iter()`) parallelizes independent iterators across CPU cores safely, but thread overhead can make small or cheap workloads slower—always measure.

Replacing `.iter()` with `.par_iter()` via `use rayon::prelude::*;` keeps compile-time thread-safety checks, yet spawning and coordinating threads has fixed cost so `.par_iter()` is not automatically faster on cheap work.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:14:32-04:14:59](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15272) · claim · `u-91-01`

Building a single release executable with `cargo build --release -p parcel-server` bundles workspace dependencies into one binary under `target/release/`.

To move `parcel-server` from a developer's Mac to a Linux server, build the workspace member with `cargo build --release -p parcel-server` (`-p` selects one workspace member such as `parcel-server` alongside `parcel-core` and `scanner-cli` in `Cargo.toml`). Cargo compiles every Rust crate dependency into a single executable in `target/release/`.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:14:57-04:15:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15296) · warning · `u-91-02`

Default Linux Rust binaries dynamically link `glibc`, so binaries built on a newer Linux distribution can fail to start on an older Linux server.

On Linux, a standard Rust binary dynamically links to the system C library (`glibc`, e.g., `glibc 2.39` on Ubuntu 24.04). Copying a binary compiled on a newer Linux machine onto an older Linux server can fail at launch because the binary requests a newer `glibc` version than the target host provides.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:15:20-04:15:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15319) · definition · `u-91-03`

A target triple specifies processor, vendor, operating system, and optional C library (e.g., `x86_64-unknown-linux-gnu` or `aarch64-apple-darwin`); `rustc -vV` prints the host triple.

Rust identifies build machines and destinations with a target triple: processor (`x86_64` for 64-bit Intel/AMD or `aarch64` for Apple Silicon), vendor (`unknown` when generic, or `apple`), OS (`linux`, `darwin`), and optionally C library (`gnu` for `glibc`). Running `rustc -vV` displays the current machine's `host` triple (shown as `aarch64-apple-darwin`).

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:15:53-04:16:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15353) · claim · `u-91-04`

Installing and targeting `x86_64-unknown-linux-musl` statically links the `musl` C library by default, producing one portable executable for almost any 64-bit Linux.

To build for another triple, run `rustup target add x86_64-unknown-linux-musl` once to download `rust-std`, then compile with `cargo build --release --target x86_64-unknown-linux-musl`. Rust's `musl` targets statically link `musl` into the binary by default, so the resulting file runs across older and newer 64-bit Linux hosts.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:16:21-04:16:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15380) · qualification · `u-91-05`

Static `musl` builds require checking two caveats: C dependencies in crates must also compile for `musl`, and `musl`'s allocator can bottleneck multi-threaded allocation.

Before shipping a `musl` binary, verify: (1) any C code pulled in by a crate also receives a `musl` build, and (2) whether `musl`'s default memory allocator degrades performance when many threads allocate concurrently, in which case teams often swap the allocator.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:16:36-04:17:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15396) · qualification · `u-91-06`

Cross-compiling requires a target-capable linker in addition to `rust-std`; `cross` (containerized) and `cargo-zigbuild` (Zig linker) solve host linker errors.

Compiling on macOS for Linux can fail at the final linking step (e.g., `error: linking with 'cc' failed: exit status: 1` / `ld: unknown option: --as-needed`) because `rustup` provides `rust-std` but not a Linux linker. Two common fixes are `cross` (builds inside a container with the right linker) and `cargo-zigbuild` (uses the Zig compiler as the linker).

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:17:00-04:17:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15420) · recommendation · `u-91-07`

Use a multi-stage Docker build—compiling the `musl` binary in a `rust` builder image and copying only the executable into `FROM scratch`—to shrink images from ~1.5 GB to ~6 MB.

Because the `rust:1.92` build image (~1.5 GB) includes the compiler, stage 1 installs `musl-tools`, adds `x86_64-unknown-linux-musl`, and builds the release binary; stage 2 uses `FROM scratch`, copies `/parcel-server` via `COPY --from=build`, and sets `ENTRYPOINT ["/parcel-server"]`. The ~6 MB result omits `/bin/sh` and `apt`, reducing attacker utility.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:17:33-04:17:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15452) · distinction · `u-91-08`

Unlike `scratch`, which omits HTTPS CA certificates and timezone data, a `distroless` base image stays minimal while including those files.

When an application needs TLS root certificates or timezone files, `scratch` lacks them; `distroless` provides a tiny alternative image that retains certificates and timezone data without adding a shell or package manager.

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:17:40-04:18:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15460) · example · `u-91-09`

Run containerized services as a non-root user (`USER 10001`) with an owned `/data` volume and `ENV` configuration for file paths and port.

In the `cxb-parcels` Dockerfile, `/data` (holding `parcels.json` and `scans.log`) is copied with `--chown=10001`, `USER 10001` drops root, `ENV` sets `PARCELS_FILE=/data/parcels.json`, `SCANS_LOG=/data/scans.log`, and `PORT=8080`, and `VOLUME /data` persists state across container restarts.

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:18:01-04:18:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15481) · warning · `u-91-10`

Bind container servers to `0.0.0.0`, publish ports with `docker run -p` (`EXPOSE` is documentation only), and handle `SIGTERM` for `docker stop`.

Listening on `localhost` traps the server inside the container; bind `0.0.0.0` so external requests reach it. `EXPOSE 8080` only documents the port, while `docker run -p` publishes it. Because `docker stop` sends `SIGTERM` rather than `Ctrl+C` (`SIGINT`), a server awaiting only `tokio::signal::ctrl_c()` misses `SIGTERM` and gets forcefully killed after a timeout without clean shutdown.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:18:33-04:18:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15512) · open-question · `u-91-11`

Transition noting that the server's pricing rules are also needed in a web browser and on an environment with no operating system.

Sets up Lectures 66 by identifying two non-server targets for `cxb-parcels` pricing and tracking logic: browsers and bare-metal microcontrollers.

- Speaker: Course Narrator
- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Narrative transition to Lecture 66.

### [04:18:39-04:19:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15519) · example · `u-92-01`

Duplicating pricing rules in JavaScript (`if (grams < 999)`) caused the website to quote 790 cents for 999 g while the Rust desk (`0..=999`) charged 450 cents.

The CXB Parcels site (`cxbparcels.com/price`) had a separate `prices.js` implementation with an off-by-one bug (`grams < 999` instead of `<= 999`), mispricing 999 g parcels. Compiling the Rust pricing code to run in the browser eliminates duplicated business logic.

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:19:04-04:19:28](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15544) · definition · `u-92-02`

WebAssembly (WASM) is a compact, near-native binary format running in a browser sandbox, targeted in Rust via `wasm32-unknown-unknown`.

Browsers execute WASM inside a sandbox—a closed execution space isolated from the rest of the computer—often near native speed (visual shows an 18 KB `pricing.wasm` starting with magic bytes `00 61 73 6D`). Rust compiles to browser WASM using the `wasm32-unknown-unknown` target triple (32-bit WASM, no vendor, no OS).

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:19:28-04:20:09](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15567) · claim · `u-92-03`

Pure Rust logic compiles directly to WASM; a thin `#[wasm_bindgen]` crate (`parcels-web`) built with `wasm-pack` generates the `.wasm` and JS glue so the site calls `price_for` from one source of truth.

Because `parcels-core`'s `pricing::price_for` uses no files, threads, or network, it compiles to `wasm32-unknown-unknown` unchanged. Adding a small `parcels-web` crate with `#[wasm_bindgen]` and running `wasm-pack` emits `parcels_web.js` and the `.wasm` module, which `app.js` loads via `await init()` and calls `price_for(999)` -> `450`.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:20:09-04:20:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15609) · warning · `u-92-04`

Browser WASM cannot directly access the DOM, lacks threads by default and files/sockets altogether, and incurs per-call JS-WASM boundary overhead.

Three structural limits apply on `wasm32-unknown-unknown`: (1) WASM cannot manipulate web page DOM directly and must call JS via glue code, (2) threads (`std::thread::spawn`) are unavailable by default, and (3) files (`std::fs`) and sockets (`TcpStream`) do not exist, causing `std` functions using them to fail at runtime. Additionally, each JS-WASM crossing has a cost, so batch real work rather than making thousands of tiny calls.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:20:41-04:20:52](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15640) · qualification · `u-92-05`

Outside browsers, WASI (`wasm32-wasip1`, `wasm32-wasip2`) standardizes WASM access to files and clocks, though support is still evolving and must be verified per runtime.

WASI targets provide a standard capability interface for non-browser WASM workloads needing files or clock access. Because the WASI ecosystem is still maturing, teams must check which features are supported before depending on them.

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:20:52-04:21:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15652) · definition · `u-92-06`

Microcontroller firmware runs without an OS using `#![no_std]` and `core`, preserving `Option<T>`, `Result<T, E>`, slices, iterators, `core::fmt`, and compile-time ownership/borrowing.

Handheld depot scanners run firmware on microcontrollers with no OS. Since `std` relies on an OS for files, threads, and clocks, firmware crates use `#![no_std]` (and `#![no_main]` / `#[entry]`) so the compiler links `core` instead—retaining `Option`, `Result`, slices (`&[u8]`), `.iter()`, `core::fmt`, and compile-time borrow checking.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:21:37-04:22:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15696) · qualification · `u-92-07`

`#![no_std]` drops `println!`, `HashMap`, and default heap allocation, requiring an explicit panic handler, optional `alloc` (`Vec`/`String`/`Box`), and `embedded-hal` traits for pins; shared `core`/`alloc` modules can run on server, browser, and microcontroller.

Without `std`, firmware has no `println!`, `HashMap`, or default heap; configuring a chip allocator restores `Vec`, `String`, and `Box` via `alloc`. Developers write a panic handler (e.g., lighting an error LED and restarting) and access pins/buttons via `embedded-hal` traits implemented by chip-specific HAL crates. Restricting `parcels-core` (`pricing`, `tracking_code::parse`) to `core` and `alloc` lets one library serve server, browser WASM, and embedded firmware.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:22:26-04:22:30](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15745) · open-question · `u-92-08`

Transition noting that the Python data team also wants to consume the Rust price rules.

Leads into Lecture 67 by introducing the data team's Python workflow.

- Speaker: Course Narrator
- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Narrative transition to Lecture 67.

### [04:22:28-04:22:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15747) · example · `u-93-01`

The data team audits ~20 million monthly parcel records in Python (`51min 48s` with a duplicated Python band check) and can call Rust as a Python module instead of rewriting in Rust.

In `recheck.ipynb` (`Python 3.12`), iterating over 20,000,000 rows from `charges_nov.csv` via `records.itertuples()` with an independent Python copy of the pricing bands takes `51min 48s`. Exporting Rust functions as a Python module avoids migrating the data team away from Python.

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:22:55-04:23:52](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15774) · claim · `u-93-02`

`PyO3` exposes Rust functions to Python via a `cdylib` workspace crate (`parcels-py`) using `#[pyfunction]`, `PyResult`, and `#[pymodule]`.

Add a `parcels-py` crate with `[lib] name = "parcels_py"` and `crate-type = ["cdylib"]` (a C dynamic library loaded at runtime by Python) depending on `pyo3 = "0.23"` and `parcels-core`. Mark exported functions (`check_weight`, `price_for`) with `#[pyfunction]`, return `PyResult<u32>` so out-of-limit weights raise Python `ValueError` catchable via `try`/`except`, and list exports inside a `#[pymodule]` function named `parcels_py`.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:23:52-04:24:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15832) · recommendation · `u-93-03`

Use `maturin` (`maturin develop --release`) to build and install `PyO3` modules into `.venv` or build wheels; `PyO3` type-checks arguments at the Python-Rust border.

`maturin develop` compiles `parcels-py` and installs `parcels_py` into the active Python virtual environment alongside `pandas` and `numpy`—remember `--release` to avoid benchmarking a slow dev build, and build a wheel (`maturin`) to distribute it. At the boundary, `PyO3` converts Python ints to `u32`, raising `OverflowError` on `-5` and `TypeError` on strings before entering Rust.

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:24:34-04:25:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15874) · warning · `u-93-04`

Avoid calling a Rust function per item inside a Python loop; pass the whole collection (`price_all`) in one call so Rust runs the loop.

A common mistake is calling `parcels_py.price_for(...)` once per row inside the existing Python loop, which pays Python-to-Rust crossing overhead on every record and leaves the loop in Python for little speedup. Instead, expose a batched function (`price_all` taking a `Vec` of weights and returning `Vec` of prices, reporting which item failed if over limit) so the list crosses once and Rust iterates.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [04:25:08-04:25:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15908) · qualification · `u-93-05`

Standard CPython enforces the GIL (one thread executing Python at a time), but `PyO3` can release the GIL during pure-Rust work and supports free-threaded Python builds.

When Rust performs long computation without touching Python objects, `PyO3` lets it release the Global Interpreter Lock (GIL) so other Python threads can run concurrently; `PyO3` can also target newer Python builds compiled without the GIL.

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:25:34-04:26:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15933) · claim · `u-93-06`

Python calls Rust via the C ABI—the shared calling and value-passing contract used by CPython extensions and languages like C, Go, Ruby, Java, Swift, and C#—keeping one pricing implementation across desk, web, and notebooks.

Standard CPython is implemented in C and loads extension modules across the C ABI (introduced in Module 12). `PyO3` generates a module conforming to that C ABI, enabling the desk CLI, website WASM, and Python data notebook to share one Rust pricing rule.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:26:11-04:26:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15971) · open-question · `u-93-07`

Transition asking when Rust is the right choice for a project in the first place.

Sets up Lecture 68's decision framework.

- Speaker: Course Narrator
- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Narrative transition to Lecture 68.

### [04:26:14-04:26:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15973) · question · `u-94-01`

Should the next project (`CxB Route planner`, 6 developers, 40 drivers) use Rust too? Decide by weighing what Rust removes, what it leaves, and what it costs.

Even after successfully deploying Rust across CLI, server, browser, and Python, adopting Rust for a new system depends on evaluating three dimensions: bug classes eliminated, failure modes remaining, and engineering costs.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:26:34-04:27:04](https://www.youtube.com/watch?v=7eInvwz7m7U&t=15993) · claim · `u-94-02`

Safe Rust eliminates use-after-free, double-free, data races, and null references at compile time, bounds-checks `Vec` indexing (panicking instead of reading out-of-bounds memory), and warns on ignored `Result` values.

In safe Rust: use-after-free and double-free fail to compile; reading past the end of a `Vec` panics rather than leaking adjacent memory; data races (two threads accessing the same value concurrently with at least one writing) are rejected at compile time; safe references are never null (`Option` models absence, and only `unsafe` code dereferences raw null pointers); and unused `Result` values trigger compiler warnings.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:27:04-04:27:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16024) · distinction · `u-94-03`

Unlike Java and Go, which achieve memory safety using a garbage collector, Rust provides memory safety without a garbage collector and adds compile-time data-race checking.

Java and Go are also mostly memory safe, but rely on a garbage collector at runtime and do not prevent data races at compile time the way Rust does.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:27:16-04:27:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16035) · qualification · `u-94-04`

Rust still allows logic bugs, lock-ordering deadlocks, `Rc` memory leaks, release-mode integer wraparound, panics, and memory bugs inside `unsafe` blocks or C dependencies.

What Rust leaves behind: (1) domain logic bugs compile cleanly; (2) acquiring two locks in opposite orders still deadlocks; (3) reference cycles (`Rc`) can leak memory; (4) integer overflow panics in debug builds (`u8 = 255 + 1`) but wraps around silently by default in release builds, requiring care for money and weight math; (5) panics still stop a thread or program; and (6) `unsafe` blocks or C libraries can reintroduce memory errors, so `unsafe` warrants strict code review.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:27:56-04:28:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16075) · example · `u-94-05`

Google's Android team (Nov 2025) reported ~1,000x fewer memory safety vulnerabilities per line in Rust than C/C++, alongside a pre-release `unsafe` buffer overflow in `Krabby AVIF`.

Published Android data illustrates both the magnitude of improvement and its boundary: Rust cut memory safety vulnerability density by roughly 1,000x compared to C and C++, yet an `unsafe` block in the `Krabby AVIF` image library still produced a buffer overflow (caught before public release)—meaning risk drops sharply but not to zero.

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:28:25-04:28:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16104) · counterpoint · `u-94-06`

Rust's engineering costs include a steep borrow-checker learning curve, slower builds (especially release builds with `lto = true`), harder hiring, and fewer mature crates in areas like data science and desktop apps.

Teams pay upfront in onboarding time while developers learn the borrow checker, longer compilation times (particularly with Link-Time Optimization enabled in `[profile.release]`), a smaller talent pool, and thinner library ecosystems in domains like data science and desktop GUI development.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:28:45-04:29:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16124) · recommendation · `u-94-07`

Rust fits busy servers, single-binary CLIs, firmware, and hot paths for Python/browsers; it is weaker for throwaway scripts, notebook data work, simple websites, or tight deadlines with no Rust experience.

Per the decision table: Rust fits well for (1) busy servers needing speed and steady memory, (2) single-file CLI tools, (3) firmware, and (4) hot code called from Python or browsers. Python or JavaScript is often quicker for throwaway scripts, notebook data work, or simple websites, and Rust is risky when nobody on the team knows it and a deadline is next month.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:29:19-04:29:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16159) · recommendation · `u-94-08`

Adopt Rust incrementally with a small, bounded trial—define measurable success criteria upfront, timebox a few weeks, and expand only after measuring results.

Avoid big-bang rewrites: pick one well-bounded component (e.g., a price check or log searcher), write down concrete success metrics (such as faster reports or fewer crashes) beforehand, spend a few weeks, and measure. If it fails, only weeks are lost; if it succeeds, the next piece benefits from team experience—matching how CXB Parcels grew step-by-step from one label-printing utility.

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:29:52-04:30:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16191) · claim · `u-95-01`

Module 13 performance workflow recap: measure first (`Instant::now()`, flame graphs), replace $O(n)$ loop lookups with a `HashMap`, tune release `lto`/`codegen-units`, benchmark with `criterion`, and parallelize with `rayon`.

Summarizing the earlier performance lectures in Module 13: a release build helped the slow `daily-report`, `Instant::now()` and `flamegraph.svg` pinpointed `find` inside a loop (24.3s), switching to a `HashMap` fixed the bottleneck, `lto` and `codegen-units = 1` optimized release builds (keeping unwinding on for the server), `criterion` measured changes, and `rayon` parallelized independent work where worthwhile.

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:30:18-04:30:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16217) · claim · `u-95-02`

Module 13 shipping & adoption recap: ship static `musl` binaries in minimal multi-stage containers, reuse core rules via WASM, `#![no_std]`, and batched `PyO3`, and evaluate Rust via small weighed trials.

Recaps Lectures 65–68: static `x86_64-unknown-linux-musl` binary (9.8 MB shown) in a tiny container listening on `0.0.0.0:8080` and handling `SIGTERM`; browser WASM calculator and `#![no_std]` firmware trade-offs; batched list calls to `PyO3` for Python; and weighing what Rust removes, leaves, and costs with a small trial.

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:30:55-04:32:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16254) · example · `u-96-01`

End-to-end synthesis of the CXB Parcels system uniting Modules 4–13: validated types, `Result`/`?`, multi-crate workspaces, traits, JSON + tests, concurrent locks, Tokio/Axum async API, safe C FFI wrapper, WASM, and `PyO3`.

Connects every piece of the CXB Parcels architecture on screen: `TrackingCode::parse` and `ParcelError`/`Result`/`?` at the front desk (Modules 4–5); multi-crate workspace and shared `Label` trait for parcels and pallets (Modules 7–8); validated JSON persistence in `records.json` and tests (Module 9); lock-protected shared status board for concurrent depot scanners (Module 10); async tracking API using `#[tokio::main]` and Axum `Router` (Module 11); a safe wrapper around the C label-printer library (Module 12); and shared pricing in WASM and Python via `PyO3` (Module 13).

- Speaker: Course Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [04:32:36-04:33:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=16356) · recommendation · `u-96-03`

Next steps after the course: read *The Rust Programming Language* book, practice fixing compiler errors in *Rustlings*, and build a small real weekly tool while reading compiler diagnostics first when stuck.

Three-step learning path: (1) read the free online *The Rust Programming Language* book for deeper coverage; (2) work through *Rustlings* (small non-compiling exercises like `variables1.rs` to train reading compiler messages); and (3) build a small useful tool (e.g., a log searcher or file renamer) rather than a large toy project, always starting with `rustc` error explanations and `help:` suggestions (e.g., `error[E0507]` suggesting `&args[2]`).

- Speaker: Course Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

## Relations

- `u-s5-02` **supports** `u-s5-01` — Adds in-code Instant timing after verifying release-build behavior.
- `u-s5-03` **answers** `u-s5-02` — Flame graphs answer where time goes, addressing Instant's limitation.
- `u-s5-04` **exemplifies** `u-s5-03` — Shows how a flame graph pinpoints a linear scan fixed by HashMap.
- `u-s5-06` **depends-on** `u-s5-05` — lto and codegen-units belong in the root Cargo.toml [profile.release].
- `u-s5-07` **contrasts-with** `u-s5-03` — strip = true removes symbols that flame graphs and backtraces need.
- `u-s5-08` **qualifies** `u-s5-05` — Warns against panic = "abort" in server workloads inside [profile.release].
- `u-s5-10` **supports** `u-s5-09` — Advises measuring parallelized iterators just like microbenchmarks.
- `u-91-02` **qualifies** `u-91-01` — Default Linux release binaries dynamically link glibc, creating portability failures on older Linux hosts.
- `u-91-04` **answers** `u-91-02` — Static linking via x86_64-unknown-linux-musl eliminates the glibc version dependency across Linux machines.
- `u-91-04` **depends-on** `u-91-03` — Cross-building for musl requires understanding host vs target triples.
- `u-91-05` **qualifies** `u-91-04` — Static musl builds still require musl-compatible C dependencies and attention to allocator contention.
- `u-91-06` **qualifies** `u-91-04` — Targeting a different OS/triple requires a target-capable linker (via cross or cargo-zigbuild), not just rustup target add.
- `u-91-08` **contrasts-with** `u-91-07` — Distroless retains CA certs and timezone data that FROM scratch omits.
- `u-91-11` **raises** `u-92-01` — Introduces browser and OS-less targets explored in Lecture 66.
- `u-92-03` **answers** `u-92-01` — Compiling pricing.rs via wasm-bindgen/wasm-pack removes the duplicated JS pricing bug.
- `u-92-03` **depends-on** `u-92-02` — parcels-web compiles to the wasm32-unknown-unknown target defined for browser sandboxes.
- `u-92-04` **qualifies** `u-92-03` — Documents DOM, threading, filesystem/socket, and JS-WASM boundary overhead constraints.
- `u-92-05` **contrasts-with** `u-92-04` — WASI targets restore standardized file and clock access outside browser sandboxes.
- `u-92-07` **qualifies** `u-92-06` — Details what #![no_std] gives up and how alloc, panic handlers, and HAL crates restore needed capabilities.
- `u-92-08` **raises** `u-93-01` — Introduces the Python data team's need for the shared Rust pricing rules.
- `u-93-02` **answers** `u-93-01` — PyO3 wraps parcels-core into a cdylib extension module for the data team's Python notebooks.
- `u-93-04` **qualifies** `u-93-02` — Warns that per-record FFI calls from Python negate speedups unless batched in Rust.
- `u-93-06` **explains** `u-93-02` — Explains that CPython extensions communicate with Rust over the C ABI.
- `u-93-07` **raises** `u-94-01` — Prompts Lecture 68's evaluation of when to choose Rust.
- `u-94-02` **answers** `u-94-01` — Details the memory and concurrency bug classes Rust removes.
- `u-94-03` **contrasts-with** `u-94-02` — Distinguishes Rust's compile-time safety without GC from Java and Go.
- `u-94-04` **qualifies** `u-94-02` — Lists failure modes Rust still permits (logic bugs, deadlocks, Rc leaks, release wrap, panics, unsafe/C).
- `u-94-05` **exemplifies** `u-94-04` — Android data exemplifies both ~1,000x fewer memory bugs and a real unsafe buffer overflow.
- `u-94-06` **qualifies** `u-94-01` — Supplies the learning-curve, build-time, hiring, and crate-ecosystem costs.
- `u-94-07` **answers** `u-94-01` — Maps Rust's strengths and weaknesses onto concrete project categories.
- `u-94-08` **qualifies** `u-94-06` — Mitigates adoption risk and costs via small, measurable, timeboxed trials.
- `u-95-02` **updates** `u-91-04` — Recaps static musl binary shipping (showing 9.8 MB binary size) alongside container, WASM, no_std, PyO3, and trial themes.
- `u-s4-01` **explains** `u-91-01` — Module 13's profiling and release-tuning roadmap continues into static musl binary packaging, containers, WASM, no_std, and PyO3.
