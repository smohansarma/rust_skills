# Exercise 4: Diagnosing Signature-Level `E0597` Across Scopes [Inferred Practice Adaptation]

> **Source Grounding Note:** This practice drill is an **inferred** adaptation grounded in the Module 8 `full_read` / `cut_read` inner-block `E0597` walkthrough (`conflict-longer-code-runtime-vs-signature`).

## User Job
Explain why `cargo check` rejects a reference whose runtime target outlives the inner block, and fix the caller scope cleanly.

## Drill Task
Given `fn longer_code<'a>(a: &'a str, b: &'a str) -> &'a str`:

```rust
let full_read = String::from("CXB-48213-NY");
let kept;
{
    let cut_read = String::from("CXB-4");
    kept = longer_code(&full_read, &cut_read);
}
println!("{kept}");
```

1. At runtime, `kept` points to `full_read`, which is still alive at `println!`. Why does `cargo check` still fail with `error[E0597]`?
2. Apply the minimal scope adjustment at the call site so the code compiles without cloning.

## Success Criteria
- Your explanation contrasts what the borrow checker assumes from the function's lifetime contract against what actually happens at runtime.
- `E0597` is resolved by adjusting caller scope without calling `.clone()`, and `cargo check` passes cleanly.

## Retry Loop
1. Trace the scopes of `full_read`, `cut_read`, and `kept`, then adjust the caller scope without cloning and run `cargo check`.
2. If `E0597` persists, check where `kept` is used relative to when each borrowed `String` is dropped and retry.
3. After your attempt, compare with [Module 8 Drill Solutions](../solutions/01-module8-drills-solutions-and-rubric.md#exercise-4).
