# Exercise 3: Resolving Missing Lifetime Specifier (`E0106`) [Inferred Practice Adaptation]

> **Source Grounding Note:** This practice drill is an **inferred** adaptation grounded in the Module 8 `longer_code` lifetime-signature walkthrough for `E0106`.

## User Job
Fix `error[E0106]` on a two-input slice comparison function and articulate the lifetime contract established by `'a`.

## Drill Task
Two scanners read the same label (`"CXB-48213-NY"` vs. `"CXB-4"`), and the comparison helper fails `cargo check`:

```rust
fn longer_code(a: &str, b: &str) -> &str {
    if a.len() >= b.len() { a } else { b }
}
```

1. Explain why Rust refuses to infer the output lifetime from `if a.len() >= b.len()`.
2. Add the explicit lifetime parameter `'a` so the function compiles.
3. State what `'a` resolves to when `a` and `b` have different scopes at a call site.

## Success Criteria
- `longer_code` passes `cargo check` with explicit lifetime annotations linking the input references and the returned slice.
- Your explanation accounts for why Rust does not inspect the function body when inferring output lifetimes and identifies which input scope constrains the returned reference when callers pass different scopes.

## Retry Loop
1. Add `'a` to the signature and run `cargo check`.
2. If `cargo check` reports an undeclared lifetime name, ensure `<'a>` is declared in angle brackets right after `longer_code` and retry.
3. After attempting, check [Module 8 Drill Solutions](../solutions/01-module8-drills-solutions-and-rubric.md#exercise-3).
