# Rust's Value Proposition: Speed, Compile-Time Safety, and Real-World Domains

## Learning Objectives

- State Rust's core engineering promise regarding runtime performance and compile-time memory checking.
- Identify the kinds of software systems where Rust's safety-and-speed guarantees provide the highest return.

## Speed Without Runtime Memory Surprises

Rust matches C and C++ execution speed while checking memory usage **before** the program runs, catching entire classes of crashes and security holes during development rather than in production.

In the course's opening demonstration (`main.rs`), moving a `String` value and then trying to print the original binding fails at the compile-time `CHECK` gate before the `RUN` step:

```rust
let label = String::from("CxB-1042");
let copy = label;
println!("{}", label); // Rejected at compile-time CHECK gate before RUN
```

Because `rustc` rejects invalid memory usage during compilation, the program never produces a binary that could read stale memory at runtime.

## Where Mistakes Are Expensive

Rust is used in domains where runtime failures, silent corruption, or security vulnerabilities carry severe costs:

- **Operating systems** (kernel and low-level system components)
- **Web browsers** (rendering and engine subsystems exposed to untrusted input)
- **Cloud services** (high-throughput, latency-sensitive backend infrastructure)
- **CLI tools** (fast, standalone native binaries)
- **Fast native modules** embedded inside programs written in other languages (such as Python)

## Common Misconception

- **Misconception:** *"Rust checks memory at runtime with a lightweight background monitor."*
  **Correction:** The check happens at compile time before any executable runs, so there is no garbage collector or runtime memory-tracking tax in normal execution.

## Retrieval & Transfer Check

- **Retrieval prompt:** Why does `println!("{}", label);` after `let copy = label;` fail before the program ever executes?
- **Transfer prompt:** You are building a high-throughput CLI log parser and a fast helper module for an existing Python service. Which two properties of Rust explain why teams choose it for both tasks?
