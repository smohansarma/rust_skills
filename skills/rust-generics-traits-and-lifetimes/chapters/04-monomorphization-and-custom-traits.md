# Chapter 4: Monomorphization and Custom Trait Design (`Label`)

## User Job
Understand how generics avoid runtime overhead via monomorphization, and define custom traits (`Label`) implemented independently by distinct domain types (`Parcel` and `Pallet`).

## Learning Objectives
- Explain monomorphization and why generic functions incur no extra per-call runtime dispatch cost (while noting binary-size trade-offs).
- Motivate custom traits when unrelated types (`Parcel` and `Pallet`) share a behavioral capability with different implementations.
- Declare a trait (`pub trait Label`) with a required method signature and implement it using `impl Label for Type`.

## Monomorphization: Zero-Cost Specialization (Qualified)
At runtime, generic functions like `largest<T>` normally add zero execution overhead because the compiler performs **monomorphization**: it generates a separate specialized machine-code copy of `largest` for each concrete type passed at call sites (e.g., `largest::<u32>` and `largest::<usize>`).

*Qualification:* Compiling a separate copy per concrete type can increase binary size and compile time when instantiated across many types—a trade-off weighed directly against dynamic dispatch (`dyn Trait`) in Chapter 9.

## Motivation: `Parcel` vs. `Pallet`
At the CXB Parcels dispatch desk, two distinct domain types need shipping labels printed:
- `Parcel`: an individual package with code, weight, and destination city.
- `Pallet`: a wooden platform holding a tracking `code` and a `Vec<Parcel>` for one large customer.

Their data layouts and formatted label text differ, yet both perform the same job. A **trait** captures that shared capability as a contract of methods that different types can each implement.

## Trait Declaration and `impl Trait for Type`
In `parcels-core/src/label.rs`, `Label` declares a single required method signature without a body:

```rust
pub trait Label {
    fn label_text(&self) -> String;
}
```

Each type supplies its own implementation block:

```rust
impl Label for Parcel {
    fn label_text(&self) -> String {
        // Formats company name, parcel code, weight, and city
        format!("CXB Parcels | {} | {}g | {}", self.code.as_str(), self.weight_grams, self.city)
    }
}

impl Label for Pallet {
    fn label_text(&self) -> String {
        let total: u32 = self.parcels.iter().map(|p| p.weight_grams).sum();
        format!(
            "CXB Parcels Pallet | {} | {} parcels | {}g",
            self.code.as_str(),
            self.parcels.len(),
            total
        )
    }
}
```

## Common Misconceptions
- **Misconception:** Calling a generic function `largest<T>` looks up types dynamically at runtime.  
  **Correction:** Monomorphization specializes the generic function at compile time into concrete per-type versions.
- **Misconception:** Two types must share a struct hierarchy or inheritance relationship to share a trait.  
  **Correction:** Rust uses composition and traits—`Parcel` and `Pallet` are completely separate structs that both implement `Label`.

## Retrieval & Transfer Prompts
- **Retrieval:** What does monomorphization produce when `largest` is called with `&[u32]` and `&[usize]`, and what trade-off is deferred for later analysis?
- **Transfer:** Sketch a `pub trait Weighable { fn weight_grams(&self) -> u32; }` and implement it for both `Parcel` and `Pallet` (summing parcel weights).
