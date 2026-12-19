# Error Propagation (`?`) and Custom Error Enums (`ParcelError`)

## Learning Objectives
By the end of this lesson, you will be able to:
- Decide cleanly between `panic!` (bugs in your own code) and `Result` (expected operational failures), and between `.unwrap()` and `.expect("reason")`.
- Eliminate nested `match` error-handling boilerplate with `?`, including in `fn main() -> Result<(), E>` and on `Option` via `.ok_or(err)`.
- Model structured errors with a custom enum (`ParcelError`), `std::fmt::Display`, `std::error::Error`, and `From<E>` conversions for `?`.
- Identify the Rust ecosystem split between `thiserror` (structured library errors) and `anyhow` (application error aggregation).

---

## 1. `panic!` vs. `Result`, and `unwrap` vs. `expect`

- **Use `panic!`** for bugs in your own code—broken invariants or off-by-one indexing (e.g., `if slot <= shelf.len()` triggering `index out of bounds: the len is 3 but the index is 3`). A panic stops the current thread.
- **Use `Result`** for expected failures in normal operation (bad user input, missing files, network down) so callers can re-prompt, retry, or report.
- **`unwrap` vs. `expect`:** Calling `.unwrap()` on `Err` panics and prints the error payload (e.g., `called Result::unwrap() on an Err value: "Use 12 plain characters"`). While acceptable in quick prototypes or `#[test]`s that should fail loudly, avoid it on expected user-facing failures. When failure should genuinely be impossible, prefer `.expect("tracking codes are checked by parse")` so any unexpected panic documents your assumption.

---

## 2. Propagating Errors with `?`

When several fallible steps occur in sequence—such as `TrackingCode::parse(code)` and `parse_weight(weight)` inside `register`—writing explicit `match` blocks after each step buries core logic in boilerplate.

The **`?` operator** unwraps `Ok(v)` or returns `Err(e)` early from the enclosing function in one character:

```rust
fn register(code: &str, weight: &str, city: &str) -> Result<Parcel, String> {
    let code = TrackingCode::parse(code)?;
    let weight = parse_weight(weight)?;
    Ok(Parcel::new(code, weight, String::from(city)))
}
```

![Side-by-side comparison of nested match blocks versus ? with matching early-return control flow](../assets/match-vs-question-mark-flow.png)

### Key Rules for `?`
- **Explicit exit points:** Every `?` visually flags a potential early-return exit point while keeping the happy path readable top-to-bottom.
- **Compatible return type required (`E0277`):** `?` only compiles inside a function returning a compatible `Result` or `Option`. Using `?` inside a plain `fn main()` fails `cargo check` with `error[E0277]`.
- **Two ways to handle `Result` in `main`:**
  1. Handle it with `match` (as in an interactive desk loop).
  2. Change `main` to `fn main() -> Result<(), String>` and end with `Ok(())`. When `main` returns `Err(e)`, the program prints `Error: <error>` and exits with a non-zero exit code (`exit code 1`), which shell scripts (e.g., checking `$LASTEXITCODE -ne 0`) can inspect.
- **`?` on `Option` and `.ok_or()`:** On `Option`, `?` yields `Some(v)` or returns `None` early (e.g., `let sum = a.checked_add(b)?; let sum = sum.checked_add(c)?; Some(sum)`). However, `Option` and `Result` do **not** mix automatically with `?`: inside a `Result`-returning function, convert `Option` to `Result` first with `.ok_or(err)`:
  ```rust
  let sum = add_weights(a, b, c).ok_or(String::from("Total too big"))?;
  ```

*(Note: In the initial `register` version above, both `TrackingCode::parse` and `parse_weight` return `String` errors so types match without conversion. Next, we replace plain-text `String` errors with a structured error enum.)*

---

## 3. Structured Errors: `ParcelError`, `Display`, `Error`, and `From`

Plain-text `String` errors prevent callers from reacting differently to distinct causes without fragile string parsing. Instead, define a custom error enum:

```rust
use std::error::Error;
use std::fmt;
use std::num::ParseIntError;

#[derive(Debug)]
enum ParcelError {
    BadCode(String),
    BadWeight(ParseIntError),
    TooHeavy(u32),
    InvalidTransition {
        from: ParcelStatus,
        to: ParcelStatus,
    },
}
```

### Unifying Functions Under `ParcelError`
`TrackingCode::parse(...) -> Result<TrackingCode, ParcelError>`, `Parcel::advance_to(&mut self, next: ParcelStatus) -> Result<(), ParcelError>` (cloning `self.status` into `InvalidTransition`, which is why `ParcelStatus` derived `Clone` in Module 4), and `register(...) -> Result<Parcel, ParcelError>` all share one domain error type.

### `Display` and `std::error::Error`
Printing `ParcelError` with `{}` fails `cargo check` with `error[E0277]: ParcelError doesn't implement std::fmt::Display`. Keep `Debug` for developers and implement `fmt::Display` for user-facing messages using `write!(f, ...)`:

```rust
impl fmt::Display for ParcelError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            ParcelError::BadCode(msg) => write!(f, "Bad tracking code: {msg}"),
            ParcelError::BadWeight(e) => write!(f, "Bad weight: {e}"),
            ParcelError::TooHeavy(g) => write!(f, "Parcel too heavy: {g} g"),
            ParcelError::InvalidTransition { from, to } => {
                write!(f, "Cannot move from {from:?} to {to:?}")
            }
        }
    }
}

impl Error for ParcelError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            ParcelError::BadWeight(e) => Some(e),
            _ => None,
        }
    }
}
```

### Automatic Error Conversion via `From`
`?` automatically converts errors using the `From` trait! Implementing `From<ParseIntError> for ParcelError` eliminates the manual `parse_weight` string-wrapping helper:

```rust
impl From<ParseIntError> for ParcelError {
    fn from(error: ParseIntError) -> ParcelError {
        ParcelError::BadWeight(error)
    }
}
```

Now `weight.trim().parse::<u32>()?` inside `register` automatically turns `ParseIntError` into `ParcelError::BadWeight`.

### Exhaustive Caller Handling
Callers at the parcel desk match on `ParcelError` and handle every variant (even unreachable ones like `InvalidTransition`, enforced by the compiler):

```rust
match register(&code, &weight, &city) {
    Ok(parcel) => print_label(&parcel),
    Err(error @ (ParcelError::BadCode(_) | ParcelError::BadWeight(_))) => {
        println!("{error}");
        ask_again();
    }
    Err(ParcelError::TooHeavy(_)) => println!("Send it to freight"),
    Err(ParcelError::InvalidTransition { .. }) => log_bug(),
}
```

---

## 4. Ecosystem Split: `thiserror` vs. `anyhow`

Writing `Display`, `Error`, and `From` by hand is repetitive. In real Rust projects (adding crates is covered in Module 7):
- **`thiserror` (libraries):** Uses `#[derive(Debug, Error)]` with `#[error(...)]` and `#[from]` attributes to generate `Display`, `Error`, and `From` implementations for structured error enums.
- **`anyhow` (applications):** Provides `anyhow::Error` to hold any error with contextual notes (e.g., `"registering CXB-48213-NY"`) at the top of an application.

![Ecosystem boundary placing thiserror in libraries and anyhow in applications](../assets/thiserror-vs-anyhow-split.png)

**Module 5 Progression Recap:** `Option` replaces sentinel values; `Result` explains expected failures while `panic!` flags bugs; `?` propagates failures while keeping early exits visible; and `ParcelError` + `Display` + `Error` + `From` give typed, formatted, auto-converted errors.

---

## Common Misconceptions
- **Misconception:** "The `?` operator swallows errors silently like a catch-all try block." -> **Reality:** Every `?` is an explicit early-return point that propagates `Err` (or `None`) to the caller, converting via `From` when needed.
- **Misconception:** "`?` automatically converts `Option` into `Result` inside a `Result`-returning function." -> **Reality:** You must explicitly supply an error using `.ok_or(err)` before applying `?`.

## Retrieval Prompts
1. Why does `?` inside a plain `fn main()` fail with `E0277`, and what are the two fixes?
2. Which trait does `?` invoke to turn `ParseIntError` into `ParcelError::BadWeight` automatically?
3. When should a Rust project choose `thiserror` vs. `anyhow`?

## Transfer Prompts
1. Add a `NetworkTimeout` variant to an error enum and trace how `cargo check` guides updates at every caller `match`.
2. Write a function returning `Result<u32, ParcelError>` that chains `checked_add` (`Option`) using `.ok_or(...)` and `?`.
