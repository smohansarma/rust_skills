# Solutions & Scored Rubric: Type Modeling Drills (After-Attempt)

> **Disclosure:** Open this file **only after** you have written your own solutions and run `cargo check`.

---

## Reference Solution: Exercise 1
```rust
#[derive(Debug, Clone, PartialEq)]
struct Parcel {
    code: String,
    weight_grams: u32,
    city: String,
}

impl Parcel {
    fn new(code: String, weight_grams: u32, city: String) -> Self {
        Self { code, weight_grams, city }
    }
}

fn main() {
    let mut parcel = Parcel::new(
        String::from("CXB-01042-NY"),
        1200,
        String::from("New York"),
    );
    parcel.weight_grams = 1500;
    let copy = parcel.clone();
    println!("{:?} equal={}", parcel, parcel == copy);
}
```

## Reference Solution: Exercise 2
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

---

## Scored Rubric (6 Points — Inference Adaptation)

| Criterion | Points | Evidence Check |
|---|---|---|
| Named `Parcel` fields replace tuple positions | 2 | `code`, `weight_grams`, `city` declared on `struct Parcel` |
| Whole-binding `mut` + `#[derive(Debug, Clone, PartialEq)]` | 2 | `let mut parcel` compiles; `{:?}` and `==` pass `cargo check` |
| Exhaustive `ParcelStatus::is_final` without `_` | 2 | All 5 variants matched explicitly; `Delivered` & `Returned` return `true` |
