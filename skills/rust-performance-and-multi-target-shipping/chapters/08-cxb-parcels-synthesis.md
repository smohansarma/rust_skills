# Chapter 8: End-to-End `cxb-parcels` Architecture Synthesis (`u-96-01`)

> **User job:** Connect every layer of `cxb-parcels` across Modules 4–13—and see how ownership, borrowing, and deterministic scope cleanup underpin the entire production system.

## Learning Objectives

By the end of this chapter, you will be able to:
1. Trace how `cxb-parcels` layers domain validation, traits, persistence, concurrency, async HTTP, C FFI, and multi-target shipping (`WASM`, `PyO3`) without duplicating rules.
2. Explain how Module 3's ownership and borrowing rules enable both GC-free runtime speed and compile-time bug prevention across the entire workspace.

---

## System Architecture Across Modules 4–13 (`u-96-01`)

| Layer | Course Module | Mechanism in `cxb-parcels` |
| :--- | :--- | :--- |
| **Front-desk validation & errors** | Modules 4–5 | `TrackingCode::parse` enforces valid codes upfront; `ParcelError`, `Result`, and `?` handle every failure mode explicitly. |
| **Workspace & shared behavior** | Modules 7–8 | Multi-crate Cargo workspace where parcels and pallets share one `Label` trait. |
| **Persistence & test guardrails** | Module 9 | `records.json` saved and reloaded through the same validation rules; tests guard price bands and tracking codes. |
| **Concurrent depot scanners** | Module 10 | Many scanner connections share a lock-protected status board; skipping the lock fails to compile in safe Rust. |
| **Async tracking API** | Module 11 | Customer tracking endpoints run on `#[tokio::main]` and an Axum `Router`. |
| **Safe C label printer** | Module 12 | The C label-printer library is wrapped once in a small safe Rust API. |
| **Multi-target pricing & shipping** | Module 13 | The same pricing rules run in the browser via WebAssembly and in the data team's Python notebooks via `PyO3`, while the server ships as a static `musl` container. |

Underneath every layer sit Module 3's ownership invariants: each value has one owner, can be borrowed many times to read or once to mutate, and is freed deterministically when the owner leaves scope—delivering fast execution without a garbage collector while catching entire bug classes before tests even run.

---

## Common Misconceptions

- **Misconception:** "Each deployment target (CLI, Axum server, browser calculator, Python audit) needs its own copy of business rules."
  **Correction:** Structuring `cxb-parcels` as a Cargo workspace with pure shared core crates lets one validated domain implementation power every target.

---

## Practice Prompts

### Retrieval
1. Name at least five layers of `cxb-parcels` (from Modules 4–13) and the Rust feature each layer relies on.

### Transfer
- Before packaging `parcel-server` as a static `musl` container or exporting `parcels-core` to WASM and Python, which workspace and validation guarantees from earlier modules keep bad inputs and shared-state races out of production?
