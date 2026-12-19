# Apply Playbook: Depot Domain Models (`Parcel`, `ParcelStatus`, Pattern Matching)

This operational playbook gives you the working CXB Parcels domain-model implementation first, followed by expected state, validation checks, and recovery actions.

---

## 1. Operational Playbook: Modeling Parcels and Statuses

### Step 1: Define `ParcelStatus` with State-Specific Payloads
```rust
#[derive(Debug, Clone, PartialEq)]
enum ParcelStatus {
    Received,
    Sorted,
    OutForDelivery { van: u8 },
    Delivered,
    Returned { reason: String },
}

impl ParcelStatus {
    fn is_final(&self) -> bool {
        match self {
            ParcelStatus::Received => false,
            ParcelStatus::Sorted => false,
            ParcelStatus::OutForDelivery { .. } => false,
            ParcelStatus::Delivered => true,
            ParcelStatus::Returned { .. } => true,
        }
    }
}
```

### Step 2: Define `Parcel` and Its `impl` Block
```rust
#[derive(Debug, Clone, PartialEq)]
struct Parcel {
    code: String, // Replaced by private TrackingCode newtype in Error Boundaries
    weight_grams: u32,
    city: String,
    status: ParcelStatus,
}

impl Parcel {
    fn new(code: String, weight_grams: u32, city: String) -> Self {
        Self {
            code,
            weight_grams,
            city,
            status: ParcelStatus::Received,
        }
    }

    fn price_cents(&self) -> u32 {
        match self.weight_grams {
            0..=999 => 450,
            1000..=4999 => 790,
            5000..=19999 => 1490,
            _ => 2900,
        }
    }
}
```

### Step 3: React to Variants Without Moving Payloads
```rust
fn status_line(status: &ParcelStatus) -> String {
    match status {
        ParcelStatus::Received | ParcelStatus::Sorted => String::from("At the depot"),
        ParcelStatus::OutForDelivery { van } if *van > 5 => {
            format!("On contractor van {van}")
        }
        ParcelStatus::OutForDelivery { van } => format!("Out on van {van}"),
        ParcelStatus::Delivered => String::from("Delivered"),
        ParcelStatus::Returned { reason } => format!("Returned: {reason}"),
    }
}

fn handling_note(weight_grams: u32) -> String {
    match weight_grams {
        heavy @ 20_000.. => format!("Heavy: {heavy} g"),
        _ => String::from("Standard handling"),
    }
}
```

Use `if let`, `let else`, and struct `let` destructuring for single-variant or partial-field operations:
```rust
let Parcel { code, weight_grams, .. } = &parcel;

if let ParcelStatus::Returned { reason } = &parcel.status {
    println!("Reason: {reason}");
}

let ParcelStatus::OutForDelivery { van } = &parcel.status else {
    println!("Not on a van");
    return;
};
println!("Van {van} carrying {code} ({weight_grams} g)");
```

---

## 2. Expected State

- `Parcel::new(...)` always starts a parcel in `ParcelStatus::Received` (`is_final() == false`).
- `OutForDelivery` always carries `van: u8`, `Returned` always carries `reason: String`, and depot/delivered variants carry no dangling placeholders.
- `Parcel` and `ParcelStatus` implement `Debug`, `Clone`, and `PartialEq` so `println!("{:?}", parcel)` and `==` comparisons work out of the box.

## 3. Validation

- Run `cargo check` after adding any variant (such as `ParcelStatus::Lost`) to verify every `match` site without a `_` arm reports `error[E0004]` and receives explicit handling.
- Confirm guarded arms (`if *van > 5`) are always followed by an unguarded `OutForDelivery { van }` fallback arm.

## 4. Recovery

- **`error[E0277]` on `{:?}` or `==`:** Add `#[derive(Debug, Clone, PartialEq)]` above `struct Parcel` and `enum ParcelStatus`.
- **Moved `reason: String` error during `match`:** Match on `&parcel.status` (`&ParcelStatus`) so `reason` is borrowed as `&String`.
- **Unreachable/diverging `let else` error:** Ensure the `else` block diverges (`return`, `break`, `continue`, or `panic!`).
