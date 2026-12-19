# Reference: Lifetime Annotations Describe—Never Extend—Validity

## User Job
Avoid the core mental-model trap behind `E0597` by remembering what `'a` actually means to Rust's borrow checker.

## Core Invariant
**Lifetime annotations (`'a`) only describe how long existing references are valid; they never extend a value's lifetime.** Once an owner is dropped at the end of its scope, no lifetime annotation can keep a reference to it alive.

## Practical Consequences
- A function signature `fn longer_code<'a>(a: &'a str, b: &'a str) -> &'a str` constrains callers so the returned reference is treated as valid only during the intersection (shorter) of `a` and `b`.
- Even if runtime logic always returns the longer-lived string (`full_read`), `cargo check` enforces the signature contract and rejects any use after `cut_read` drops (`E0597`).

## Decision Rule
When `cargo check` reports `E0597`, either shorten the reference's usage so it stays inside the shortest input's scope, decouple unrelated input lifetimes in the signature, or return owned data (`String`).
