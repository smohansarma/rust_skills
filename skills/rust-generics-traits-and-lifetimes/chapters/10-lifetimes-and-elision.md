# Chapter 10: Explicit Lifetimes, Signature Checking, and Elision Rules

## User Job
Annotate explicit lifetimes (`'a`) to resolve `E0106`, predict borrow-checker errors (`E0597`) from function signatures alone, apply Rust's three lifetime elision rules, and declare lifetime parameters on borrowing structs.

## Learning Objectives
- Diagnose `error[E0106]: missing lifetime specifier` on multi-input reference-returning functions (`longer_code`).
- Explain why Rust checks callers using function signatures alone—never function bodies.
- Read `fn longer_code<'a>(a: &'a str, b: &'a str) -> &'a str` as tying the returned reference to the *shorter* of the two input lifetimes.
- Explain why lifetime annotations describe validity rather than extending object lifetimes (`E0597`).
- Apply all three lifetime elision rules and declare lifetimes on structs that hold references.

## `E0106` and Signature-Only Borrow Checking
Two sorting-belt scanners read the same label—one full read (`"CXB-48213-NY"`) and one cut read (`"CXB-4"`). Returning the longer slice without copying fails `cargo check`:

```rust
fn longer_code(a: &str, b: &str) -> &str { // error[E0106]: missing lifetime specifier
    if a.len() >= b.len() { a } else { b }
}
```

Rust refuses to infer the output lifetime by inspecting the function body because **Rust checks calls using only function signatures** (never bodies). This ensures changing an internal implementation cannot silently break callers' borrow checks.

## Explicit Lifetime Parameters (`'a`)
A lifetime `'a` names the stretch of code for which a reference is valid:

```rust
fn longer_code<'a>(a: &'a str, b: &'a str) -> &'a str {
    if a.len() >= b.len() { a } else { b }
}
```

Declaring `<'a>` is a contract between caller and callee: the returned `&'a str` is guaranteed valid only while **both** `a` and `b` remain valid—so when the two inputs have different scopes, `'a` resolves to the **shorter** lifetime.

## Lifetimes Describe—Never Extend (`E0597`)
Lifetime annotations **never keep a value alive** past its drop point. Consider calling `longer_code(&full_read, &cut_read)` when `cut_read` lives in an inner block:
- At runtime, `full_read` is longer, so `kept` actually points into `full_read`.
- Yet `cargo check` rejects using `kept` after the inner block ends with **`error[E0597]: cut_read does not live long enough`**, because the signature `longer_code<'a>` says the return value may borrow from either `a` or `b`.
- Moving `println!("{kept}");` inside the inner block (while both `full_read` and `cut_read` are still alive) compiles cleanly.

## The Three Lifetime Elision Rules
In most code, Rust fills in omitted lifetimes deterministically using three rules:
1. **Rule 1:** Each `&` input parameter gets its own distinct lifetime (`'a`, `'b`, `'c`, ...).
2. **Rule 2:** If there is exactly one input lifetime, that lifetime is assigned to all output references.
3. **Rule 3:** If a method takes `&self` or `&mut self`, `self`'s lifetime is assigned to all output references.

![The three lifetime elision rules mapped across six functions and TrackingCode methods](../assets/lifetime-elision-three-rules.png)

Applied to CXB Parcels signatures:
- `TrackingCode::depot(&self) -> &str` (`&self.0[10..]`) and `TrackingCode::as_str(&self) -> &str` (`&self.0`) omit `'a` via **Rule 3** (`&'a self -> &'a str`).
- `register(code: &str, weight: &str, city: &str) -> Result<Parcel, ParcelError>` gets `'a`, `'b`, `'c` via **Rule 1** and returns an owned `Result` with no output references.
- `longer_code` has two `&str` inputs, no `self`, and an `&str` output—none of Rules 2 or 3 apply, so `'a` must be written explicitly.

## Structs Holding References
Just like functions, any struct that stores a borrowed reference must declare a lifetime parameter on the struct itself (e.g., `struct ScanLine<'a>` in Chapter 11).

## Common Misconceptions
- **Misconception:** Adding `'a` makes the referenced `String` live longer.  
  **Correction:** `'a` only describes existing scopes to the borrow checker; once a value is dropped, no annotation can keep a reference to it valid.
- **Misconception:** If a function's `if` branch clearly returns `a` at runtime, the borrow checker will ignore `b`'s shorter scope.  
  **Correction:** Borrow checking relies solely on the function signature (`'a` = intersection/shorter of `a` and `b`).

## Retrieval & Transfer Prompts
- **Retrieval:** State all three lifetime elision rules and explain why `TrackingCode::depot(&self) -> &str` compiles without `'a` while `longer_code(a: &str, b: &str) -> &str` triggers `E0106`.
- **Transfer:** Given `fn first_word<'a>(line: &'a str, _delimiter: &str) -> &'a str`, why can the caller drop the delimiter string before using the returned `&str`?
