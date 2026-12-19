# State Machine Transitions (`Parcel::advance_to`)

## Learning Objectives
By the end of this lesson, you will be able to:
- Encapsulate `Parcel`'s `status` field inside `mod parcel` so callers cannot bypass transition rules.
- Implement `advance_to(&mut self, next: ParcelStatus) -> Result<(), ...>` using a `(&self.status, &next)` match table.
- Distinguish when a catch-all `_` arm is dangerous (single-enum variant matching) versus appropriate (a state-transition pair table).

---

## 1. Why Encapsulate `Parcel` in `mod parcel`?

Even with `ParcelStatus` preventing impossible field combinations, leaving `status` public allows any caller to write:

```rust
parcel.status = ParcelStatus::Delivered; // Invalid jump straight from Received!
```

To enforce valid delivery ordering, place `Parcel` inside `mod parcel`, keep `status` private, expose a read-only getter `status(&self) -> &ParcelStatus`, and funnel all changes through `advance_to`:

```rust
mod parcel {
    pub struct Parcel {
        pub code: TrackingCode,
        pub weight_grams: u32,
        pub city: String,
        status: ParcelStatus,
    }

    impl Parcel {
        pub fn new(code: TrackingCode, weight_grams: u32, city: String) -> Self {
            Self {
                code,
                weight_grams,
                city,
                status: ParcelStatus::Received,
            }
        }

        pub fn status(&self) -> &ParcelStatus {
            &self.status
        }

        pub fn advance_to(&mut self, next: ParcelStatus) -> Result<(), String> {
            match (&self.status, &next) {
                (ParcelStatus::Received, ParcelStatus::Sorted)
                | (ParcelStatus::Sorted, ParcelStatus::OutForDelivery { .. })
                | (ParcelStatus::OutForDelivery { .. }, ParcelStatus::Delivered)
                | (ParcelStatus::OutForDelivery { .. }, ParcelStatus::Returned { .. }) => {
                    self.status = next;
                    Ok(())
                }
                _ => Err(format!("can't go from {:?} to {:?}", self.status, next)),
            }
        }
    }
}
```

### Key Details
- **Unit type `()`:** `Ok(())` signals that the transition succeeded with no return value needed beyond success.
- **Immediate validation:** Invalid jumps fail immediately at the call site and leave `self.status` untouched, so parcel state cannot drift.
- *(Note: In Module 5, `Result<(), String>` is upgraded to `Result<(), ParcelError>` returning `ParcelError::InvalidTransition { from: self.status.clone(), to: next }`.)*

---

## 2. Qualification: Why `_` Is Right Here (and Wrong Elsewhere)

Remember the rule from pattern matching: **avoid `_`** when matching variants of a single enum you own (such as `status_line`), because new variants silently fall into `_` without an `E0004` compiler error.

In `advance_to`'s **`(&self.status, &next)` tuple match**, however, a catch-all `_` arm **is** the right choice:
- Every unlisted `(current, next)` transition pair genuinely shares the exact same outcome ("transition not allowed" -> return `Err`).
- An invalid transition is rejected immediately at runtime rather than silently misclassified.

---

## Common Misconceptions
- **Misconception:** "Defining an enum `ParcelStatus` automatically enforces the order `Received -> Sorted -> Delivered`." -> **Reality:** An enum defines valid single states; ordering requires encapsulating the field in a module and checking transitions in a method like `advance_to`.

## Retrieval Prompts
1. Why must `Parcel` live in its own `mod parcel` with a private `status` field for `advance_to` to be effective?
2. Reconcile why `_` is discouraged in `status_line(&ParcelStatus)` yet recommended in `advance_to(&mut self, next)`.

## Transfer Prompts
1. Add a `Lost` variant to `ParcelStatus` and decide which `(current, Lost)` pairs should be permitted inside `advance_to`.
