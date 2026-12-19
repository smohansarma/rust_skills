# Chapter 5: Browser WASM, WASI, and `#![no_std]` Firmware

> **User job:** Share one pure-Rust core crate (`parcels-core`) across server, browser WebAssembly (`wasm32-unknown-unknown`), WASI, and bare-metal `#![no_std]` microcontrollers without duplicating business rules.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Explain how compiling `parcels-core` to WebAssembly eliminates duplicated JavaScript pricing logic (`prices.js` off-by-one bug).
2. Wire a thin `#[wasm_bindgen]` wrapper crate (`parcels-web`) with `wasm-pack` and call it from JavaScript (`await init()`).
3. Apply the four structural constraints of `wasm32-unknown-unknown` (DOM access, threads, files/sockets, boundary overhead) and distinguish browser WASM from WASI (`wasm32-wasip1`, `wasm32-wasip2`).
4. Partition shared crates around `#![no_std]`, `core`, `alloc`, custom panic handlers, and `embedded-hal` traits so one library serves server, browser, and handheld scanners.

---

## 1. One Source of Truth: Fixing Duplicated JS Rules (`u-92-01`)

On the CXB Parcels website (`cxbparcels.com/price`), customers type a weight to preview shipping charges. Because the site maintained a separate `prices.js` copy of the pricing bands, a subtle off-by-one bug (`if (grams < 999)` instead of `<= 999`) quoted **`790` cents** for a `999 g` parcel while the Rust desk (`0..=999`) charged **`450` cents**.

Compiling the Rust pricing logic directly for the browser removes the duplicated rule entirely.

---

## 2. Browser WebAssembly (`wasm32-unknown-unknown`) and `wasm-bindgen` (`u-92-02`, `u-92-03`)

**WebAssembly (WASM)** is a compact binary format (for example, an ~18 KB `pricing.wasm` starting with magic bytes `00 61 73 6D`) that runs near native speed inside the browser's **sandbox**—an isolated execution space unable to reach the host machine.

- **Target triple:** `wasm32-unknown-unknown` (32-bit WASM, no vendor, no operating system).
- **Zero-change core:** Because `parcels-core`'s `pricing::price_for` uses no files, threads, or network, it compiles to `wasm32-unknown-unknown` unchanged.
- **JS glue via `wasm-bindgen` and `wasm-pack` (`u-92-03`):** Add a thin wrapper crate (`parcels-web`) whose exported function carries `#[wasm_bindgen]` and delegates to `parcels-core::pricing::price_for`. Running `wasm-pack` emits the `.wasm` binary and `parcels_web.js` glue:

```javascript
import init, { price_for } from "./pkg/parcels_web.js";

await init();
const p = price_for(999); // 450
result.textContent = p + " ¢";
```

Now both the depot desk and `cxbparcels.com/price` execute the exact same Rust band rules (`999 g` → `450 ¢`).

---

## 3. Browser WASM Limits and Non-Browser WASI (`u-92-04`, `u-92-05`)

Browser WASM enforces four structural boundaries (`u-92-04`):
1. **No direct DOM access:** WASM cannot touch web page elements directly; it calls JavaScript via `wasm-bindgen` glue.
2. **No threads by default:** `std::thread::spawn` is unavailable on default `wasm32-unknown-unknown`.
3. **No files or sockets:** `std::fs` and `TcpStream` do not exist in the browser sandbox; calling `std` APIs that rely on them fails at runtime.
4. **Boundary crossing cost:** Every JS↔WASM call pays boundary overhead—give WASM a substantial unit of work rather than making thousands of tiny calls inside a JS loop.

**Outside the browser — WASI (`u-92-05`):** For server-side or CLI WebAssembly workloads that *do* need standardized capability-based access to files and clocks, Rust provides **WASI** targets (`wasm32-wasip1`, `wasm32-wasip2`). Because WASI support is still evolving, verify which capabilities your chosen WASI runtime supports before depending on them.

---

## 4. Bare-Metal Firmware with `#![no_std]` (`u-92-06`, `u-92-07`, `u-92-08`)

Handheld depot scanners run **firmware** directly on microcontrollers—small chips with their own memory and **no operating system**. Because Rust's `std` requires an OS for files, threads, and clocks, firmware crates declare `#![no_std]` (and `#![no_main]` with `#[entry]`) so the compiler links `core` instead:

- **What `core` keeps (`u-92-06`):** `Option<T>`, `Result<T, E>`, slices (`&[u8]`), iterators (`.iter()`), `core::fmt`, and all compile-time ownership and borrow-checker guarantees.
- **What `#![no_std]` gives up and how firmware restores it (`u-92-07`):**
  - No `println!`, no `HashMap`, and no default heap.
  - Configuring a chip allocator restores `Vec`, `String`, and `Box` via the **`alloc`** crate.
  - With no OS to terminate a crashed program, firmware must define a **panic handler** (for example, lighting an error LED on the scanner and restarting).
  - Accessing hardware pins and buttons goes through **`embedded-hal`** traits implemented by each chip family's HAL crate.

### Architecture: One Library, Three Places

![Architecture diagram of parcels-core (pricing, tracking_code::parse with core + alloc) targeting server, browser WASM, and handheld scanner](../assets/one-library-three-places.png)

*(Note: The course does not implement the full scanner firmware, demonstrating the architectural boundary instead.)* By restricting `parcels-core` (`pricing`, `tracking_code::parse`) to **`core` and `alloc`** only, **one Rust library** serves:
1. The Linux **server** (`parcel-server`)
2. The customer **browser** (`wasm32-unknown-unknown` via `parcels-web`)
3. The handheld **microcontroller scanner** (`#![no_std]` + `alloc`)

*Looking ahead (`u-92-08`):* One more team wants the exact same Rust price rules without leaving their existing workflow—the data team working in **Python**.

---

## Common Misconceptions

- **Misconception:** "Rust code compiled to `wasm32-unknown-unknown` can read local files or open TCP sockets through `std`."
  **Correction:** `std` compiles for `wasm32-unknown-unknown`, but `std::fs` and `TcpStream` operations fail at runtime inside the browser sandbox (and browser WASM cannot mutate the DOM directly without JS glue).
- **Misconception:** "`#![no_std]` disables ownership, borrowing, `Option`, or `Result`."
  **Correction:** Ownership and borrowing are compile-time rules enforced identically in `core`, which also provides `Option`, `Result`, slices, iterators, and `core::fmt`.
- **Misconception:** "Sharing `parcels-core` with `#![no_std]` requires rewriting everything without `Vec` or `String`."
  **Correction:** Adding `alloc` (backed by a chip allocator on embedded targets) retains `Vec`, `String`, and `Box` across server, WASM, and firmware.

---

## Practice Prompts

### Retrieval
1. Which target triple does Rust use for browser WebAssembly, and which files does `wasm-pack` generate from a `#[wasm_bindgen]` crate?
2. List the four constraints of `wasm32-unknown-unknown` in the browser, and explain when WASI applies.
3. In a `#![no_std]` crate, what stays available in `core`, what does `alloc` restore, and why is an explicit panic handler required?

### Transfer
- You are splitting a crate `shipping-domain` so it can run in `parcel-server`, a browser quote widget, and a `#![no_std]` barcode scanner. A teammate puts `std::fs::read_to_string` inside `shipping-domain::pricing` and makes `shipping-domain` depend on `std::collections::HashMap`. Explain where each target breaks and how to restructure the crate.
