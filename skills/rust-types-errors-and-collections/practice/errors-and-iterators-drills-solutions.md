# Solutions & Scored Rubric: Errors and Iterators Drills (After-Attempt)

> **Disclosure:** Open this file **only after** completing your own implementations and running `cargo check`.

---

## Reference Solution: Exercise 1
- In `status_line` and `is_final`, add `ParcelStatus::Lost => ...` explicitly (removing any `_` catch-all).
- `TrackingCode::parse`:
```rust
pub fn parse(text: &str) -> Result<TrackingCode, crate::ParcelError> {
    if !text.is_ascii() || text.len() != 12 {
        return Err(crate::ParcelError::BadCode(String::from("Use 12 plain characters")));
    }
    if !text.starts_with("CXB-") || &text[9..10] != "-" {
        return Err(crate::ParcelError::BadCode(String::from("Expected CXB-NNNNN-CC format")));
    }
    for b in text[4..9].bytes() {
        if !b.is_ascii_digit() {
            return Err(crate::ParcelError::BadCode(String::from("Middle 5 characters must be digits")));
        }
    }
    for b in text[10..].bytes() {
        if !b.is_ascii_uppercase() {
            return Err(crate::ParcelError::BadCode(String::from("Depot code must be uppercase ASCII")));
        }
    }
    Ok(TrackingCode(String::from(text)))
}
```

## Reference Solution: Exercise 2
```rust
let shelf: [Option<u32>; 4] = [Some(1250), Some(800), None, Some(2400)];
let mut load = 0;
for slot in shelf {
    load += slot.unwrap_or(0);
}

impl From<std::num::ParseIntError> for ParcelError {
    fn from(error: std::num::ParseIntError) -> ParcelError {
        ParcelError::BadWeight(error)
    }
}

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

## Reference Solution: Exercise 3
```rust
for parcel in &parcels {
    println!("{}", parcel.city);
}

let batch: Result<Vec<Parcel>, ParcelError> = raw_rows
    .iter()
    .map(|(code, weight, city)| register(code, weight, city))
    .collect();
```

---

## Scored Rubric (9 Points — Inference Adaptation)

| Criterion | Points | Evidence Check |
|---|---|---|
| Exhaustive `Lost` handling + private `TrackingCode::parse` | 3 | No `_` in `status_line`/`is_final`; ASCII+length+slice checks before `Ok` |
| Safe `unwrap_or(0)`, `advance_to` pair match, `?` + `From` | 3 | No `unwrap()` on `shelf`; `advance_to` leaves `self.status` unchanged on `Err`; `register` uses `?` |
| Side-effect `for` loop + `Result` batch `collect` | 3 | Zero `unused Map` warnings; `collect::<Result<Vec<Parcel>, ParcelError>>()` short-circuits on first `Err` |
