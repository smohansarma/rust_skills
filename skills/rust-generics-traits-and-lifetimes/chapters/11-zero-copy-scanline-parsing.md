# Chapter 11: Zero-Copy Parsing with `ScanLine<'a>`

## User Job
Build zero-copy borrowed structs (`ScanLine<'a>`) for high-volume log parsing, use `'_` elision markers, and resolve `E0597` when deciding between borrowing inside a loop and owning records.

## Learning Objectives
- Explain the allocation savings of zero-copy slice parsing on high-volume `scanner.log` inspection.
- Define `struct ScanLine<'a>` and `parse_scan(line: &str) -> Option<ScanLine<'_>>`.
- Diagnose `error[E0597]` when collecting `ScanLine<'_>` values parsed from a loop-local `String`.
- Apply the core rule: **borrow for reading/searching, own for keeping**.

## Zero-Copy Log Inspection (`scanner.log`)
CXB Parcels scanner logs generate 194,452 lines per day, each formatted with space-separated fields—time, scanner ID, tracking code, and event (for example, `09:14:22 SC-07 CXB-48213-NY Arrived`). Because most lines are discarded immediately after inspection, pointing four `&str` slices directly into the existing line buffer copies **0 bytes** and avoids four heap `String` allocations per line.

## `ScanLine<'a>` and `parse_scan`
To store four borrowed slices in a struct, bind all four fields to `'a`:

```rust
struct ScanLine<'a> {
    time: &'a str,
    scanner: &'a str,
    code: &'a str,
    event: &'a str,
}

fn parse_scan(line: &str) -> Option<ScanLine<'_>> {
    let mut parts = line.split(' ');
    let time = parts.next()?;
    let scanner = parts.next()?;
    let code = parts.next()?;
    let event = parts.next()?;
    if parts.next().is_some() {
        return None;
    }
    Some(ScanLine { time, scanner, code, event })
}
```

- Lifetime Elision Rule 2 ties `ScanLine<'_>`'s lifetime to `line`.
- Writing the explicit anonymous lifetime `'_` keeps the hidden borrow visible and avoids compiler lints on recent toolchains.

## Loop-Local `String` Lifetime Error (`E0597`)
Trying to collect `ScanLine` values parsed from a loop-local `String` into a `Vec` that outlives the loop fails `cargo check`:

```rust
let mut scans = Vec::new();
for _ in 0..1000 {
    let mut line = String::new();
    // read line...
    if let Some(scan) = parse_scan(&line) {
        scans.push(scan); // error[E0597]: `line` does not live long enough
    }
}
search(&scans);
```

Each `line` is dropped at the end of its loop iteration, so `scans` cannot hold references into it after the loop exits.

## Two Valid Fixes: Borrow for Searching vs. Own for Keeping
1. **Process inside the loop while `line` is alive:** Call `search_one(&scan)` inside the loop body before `line` is dropped—retaining zero-copy speed.
2. **Store owned `String` fields:** If parsed records must outlive the loop, use an owned counterpart struct with `String` fields instead of `&'a str` (revisited in Module 10).

## Common Misconceptions
- **Misconception:** Writing `Option<ScanLine<'_>>` creates a heap copy of the four slices.  
  **Correction:** `ScanLine<'_>` stores four pointer+length `&str` slices pointing directly into `line`.
- **Misconception:** Changing `Vec` capacity or reusing `let mut line` outside the loop lets `scans` hold old slices across iterations.  
  **Correction:** Mutating or overwriting a `String` while `&str` borrows into it exist is also rejected by the borrow checker.

## Retrieval & Transfer Prompts
- **Retrieval:** Why does `parse_scan(line: &str) -> Option<ScanLine<'_>>` reject a trailing fifth token (`parts.next().is_some()`), and why does pushing `ScanLine` into `scans` across loop iterations trigger `E0597`?
- **Transfer:** When reading 194,452 log lines to count `"Arrived"` events in a single pass, should you use `ScanLine<'a>` or an owned struct, and why?
