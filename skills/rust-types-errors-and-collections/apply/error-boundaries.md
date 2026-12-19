# Apply Playbook: Validated Boundaries and Structured Errors

This operational playbook combines Module 4's `TrackingCode` boundary validation and `Parcel::advance_to` state machine with Module 5's `Option`, `Result`, `?`, `ParcelError`, and `thiserror`/`anyhow` workflow.

---

## 1. Operational Playbook: End-to-End Boundary and Error Pipeline

### Step 1: Encapsulate `TrackingCode` in `mod tracking`
```rust
mod tracking {
    #[derive(Debug, Clone, PartialEq, Eq, Hash)]
    pub struct TrackingCode(String);

    impl TrackingCode {
        pub fn parse(text: &str) -> Result<TrackingCode, crate::ParcelError> {
            if !text.is_ascii() || text.len() != 12 {
                return Err(crate::ParcelError::BadCode(String::from(
                    "Use 12 plain characters",
                )));
            }
            if !text.starts_with("CXB-") || &text[9..10] != "-" {
                return Err(crate::ParcelError::BadCode(String::from(
                    "Expected CXB-NNNNN-CC format",
                )));
            }
            for b in text[4..9].bytes() {
                if !b.is_ascii_digit() {
                    return Err(crate::ParcelError::BadCode(String::from(
                        "Expected 5 digits after CXB-",
                    )));
                }
            }
            for b in text[10..].bytes() {
                if !b.is_ascii_uppercase() {
                    return Err(crate::ParcelError::BadCode(String::from(
                        "Expected 2 uppercase letters",
                    )));
                }
            }
            Ok(TrackingCode(String::from(text)))
        }

        pub fn depot(&self) -> &str {
            &self.0[10..]
        }
    }
}
```

### Step 2: Model `ParcelError` with `Display`, `Error`, and `From`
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

impl fmt::Display for ParcelError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            ParcelError::BadCode(msg) => write!(f, "Bad tracking code: {msg}"),
            ParcelError::BadWeight(e) => write!(f, "Bad weight: {e}"),
            ParcelError::TooHeavy(g) => write!(f, "Parcel too heavy: {g} g"),
            ParcelError::InvalidTransition { from, to } => {
                write!(f, "Invalid transition from {from:?} to {to:?}")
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

impl From<ParseIntError> for ParcelError {
    fn from(error: ParseIntError) -> ParcelError {
        ParcelError::BadWeight(error)
    }
}
```
*(In multi-crate projects, use `thiserror` in libraries to derive `Display`/`Error`/`#[from]` and `anyhow` in applications for contextual propagation.)*

### Step 3: Enforce State Transitions with `Parcel::advance_to` and Propagate with `?`
Keep `status` private inside `mod parcel` and validate pairs in `advance_to`:
```rust
pub fn advance_to(&mut self, next: ParcelStatus) -> Result<(), ParcelError> {
    match (&self.status, &next) {
        (ParcelStatus::Received, ParcelStatus::Sorted)
        | (ParcelStatus::Sorted, ParcelStatus::OutForDelivery { .. })
        | (ParcelStatus::OutForDelivery { .. }, ParcelStatus::Delivered)
        | (ParcelStatus::OutForDelivery { .. }, ParcelStatus::Returned { .. }) => {
            self.status = next;
            Ok(())
        }
        _ => Err(ParcelError::InvalidTransition {
            from: self.status.clone(),
            to: next,
        }),
    }
}

fn register(code: &str, weight: &str, city: &str) -> Result<Parcel, ParcelError> {
    let code = tracking::TrackingCode::parse(code)?;
    let weight: u32 = weight.trim().parse()?;
    if weight > 30_000 {
        return Err(ParcelError::TooHeavy(weight));
    }
    Ok(Parcel::new(code, weight, String::from(city)))
}
```

![Side-by-side comparison of nested match blocks versus ? with matching early-return control flow](../assets/match-vs-question-mark-flow.png)

### Step 4: Handle `Option` Safely at Boundaries
- Use `[Option<u32>; 4]` for shelf slots, summing loads with `slot.unwrap_or(0)`, transforming present weights with `slot.map(|w| w + 50)`, checking overflow with `a.checked_add(b)?`, and converting `Option` into `Result` inside `Result`-returning functions via `.ok_or(err)?`.
- At the desk boundary, `match register(&code, &weight, &city)` routes `BadCode | BadWeight` to `ask_again()`, `TooHeavy` to freight, and `InvalidTransition` to bug logging.

---

## 2. Expected State

- Every `TrackingCode` value in memory is guaranteed 12-byte ASCII (`CXB-NNNNN-CC`), so `code.depot()` cannot panic.
- Every `Parcel` transitions only along `Received -> Sorted -> OutForDelivery -> Delivered | Returned`.
- Entry-point `fn main() -> Result<(), ParcelError>` prints `Error: <error>` and exits with code `1` on `Err`.

## 3. Validation

- Run `cargo check` to confirm zero `unused Result` warnings and zero missing `ParcelError` arms in the desk `match`.
- Verify direct external construction `TrackingCode(String::from("bad"))` is rejected with `error[E0603]` and argument swaps fail with `error[E0308]`.

## 4. Recovery

- **`error[E0277]` using `?` in `main`:** Change signature to `fn main() -> Result<(), ParcelError>` and end with `Ok(())`, or handle the `Result` with `match`.
- **`?` fails on an `Option` inside a `Result` function:** Chain `.ok_or(ParcelError::...)` before `?`.
- **Invalid state transition at runtime:** `advance_to` returns `Err(ParcelError::InvalidTransition { from, to })` while leaving `self.status` unchanged so the caller can log or reject the request safely.
