# Exercise 5: Escaping the `&'static str` Anti-Pattern [Inferred Practice Adaptation]

> **Source Grounding Note:** This practice drill is an **inferred** adaptation grounded in the Module 8 `'static` conflict walkthrough (`conflict-static-test-vs-runtime-callers`).

## User Job
Recognize why forcing `&'static str` onto a parser parameter passes literal-based unit tests while breaking real callers, and restore the correct signature.

## Drill Task
A developer hit a lifetime error calling `parse_scan` inside a loop and changed its signature to:

```rust
fn parse_scan(line: &'static str) -> Option<ScanLine<'static>> { ... }
```

Their unit test `assert!(parse_scan("09:14:22 SC-07 CXB-48213-NY Arrived").is_some());` passes `cargo test`, yet every caller reading runtime `String` lines from `scanner.log` fails to compile.

1. Why did the unit test pass while runtime `String` callers failed?
2. Restore the proper non-`'static` signature for `parse_scan` and explain the rule for callers that need records to outlive a loop.

## Success Criteria
- Your explanation contrasts why string-literal unit tests behave differently from runtime `String` callers under the `'static` constraint.
- `parse_scan` compiles and accepts runtime `String` lines without requiring `'static`, and you can state the design rule distinguishing in-loop borrowing from retaining parsed records past the loop.

## Retry Loop
1. Test the difference between passing a literal and passing `&String::from(...)` using `cargo test`.
2. Update `parse_scan` so the returned `ScanLine` borrows from the input `&str` rather than `'static`, and re-run `cargo check`.
3. After attempting, review [Module 8 Drill Solutions](../solutions/01-module8-drills-solutions-and-rubric.md#exercise-5).
