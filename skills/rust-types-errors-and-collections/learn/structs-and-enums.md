# Structs, Methods, `#[derive]`, and Enums

## Learning Objectives
By the end of this lesson, you will be able to:
- Group related parcel attributes into a `struct` with explicit ownership and whole-binding mutability (`mut`).
- Attach methods (`&self`, `&mut self`, `self`) and associated functions (`Type::new`) inside an `impl` block.
- Derive `Debug`, `Clone`, and `PartialEq` with `#[derive(...)]` to resolve `E0277` and enable printing, cloning, and equality.
- Replace error-prone `String` statuses and contradictory `bool` flags with an `enum` whose variants carry only state-specific data.

---

## 1. Why Group Loose Variables into a `struct`?

Keeping a parcel's tracking code, weight, and city as separate loose variables forces functions to accept many unrelated parameters and expresses no structural link between them. A `struct` groups those fields into a single custom type.

Unlike a tuple—which stores values only by position—a `struct` names every part so the code documents what each value means.

```rust
struct Parcel {
    code: String,
    weight_grams: u32,
    city: String,
}

let parcel = Parcel {
    code: String::from("CXB-01042-NY"),
    weight_grams: 1200,
    city: String::from("New York"),
};
println!("{}", parcel.city);
```

### Mutability and Ownership Rules on Structs
- **Whole-binding mutability:** To mutate any field on a struct (such as `parcel.weight_grams`), the entire variable binding must be declared `mut` (`let mut parcel = ...`). Rust does not allow marking only one field mutable.
- **Struct ownership and moves:** A struct owns its fields. Dropping a `Parcel` frees both owned `String` heap allocations (`code` and `city`), and moving a `Parcel` moves all three fields together.

---

## 2. Behavior in `impl` Blocks: Methods and Associated Functions

Functions attached to a type go inside an `impl` (implementation) block.

```rust
impl Parcel {
    fn new(code: String, weight_grams: u32, city: String) -> Self {
        Self { code, weight_grams, city }
    }

    fn price_cents(&self) -> u32 {
        match self.weight_grams {
            0..=999 => 450,
            1000..=4999 => 790,
            5000..=19999 => 1490,
            _ => 2900,
        }
    }

    fn reweigh(&mut self, grams: u32) {
        self.weight_grams = grams;
    }

    fn into_label(self) -> String {
        format!("{} {}", self.code, self.city)
    }
}
```

### Receiver Modes (`&self`, `&mut self`, `self`)
A method's first parameter determines its access:
- `&self` **borrows immutably** (read-only access, e.g., `parcel.price_cents()`).
- `&mut self` **borrows mutably** (mutates the struct in place, e.g., `parcel.reweigh(1500)`).
- `self` **takes ownership** and consumes the value (`parcel.into_label()` moves `parcel`, leaving it unusable afterward).

**Auto-borrowing at call sites:** You do not write `&` when calling a method (`parcel.price_cents()`). Rust inspects the method signature and automatically borrows `parcel` as `&self` or `&mut self` as needed.

### Associated Functions and `Self`
Functions inside an `impl` block that do **not** take `self` are **associated functions**, called with `Type::name(...)` (such as `Parcel::new(...)` or `String::from(...)`). Inside `impl`, `Self` (capital `S`) is an alias for the enclosing type (`Parcel`). Note that `new` is an idiomatic naming convention—unlike `fn`, `let`, `impl`, `struct`, `match`, and `self`, `new` is not a Rust keyword.

---

## 3. Compiler Attributes: `#[derive(Debug, Clone, PartialEq)]`

Printing a custom struct with `{:?}` fails `cargo check` with `error[E0277]: Parcel doesn't implement Debug`, because structs do not implement `Debug` automatically.

The `#[derive(...)]` attribute invokes a compiler macro to generate standard trait implementations automatically:

```rust
#[derive(Debug, Clone, PartialEq)]
struct Parcel {
    code: String,
    weight_grams: u32,
    city: String,
}

let copy = parcel.clone();
println!("{}", parcel == copy);
```

- `Debug` enables `{:?}` formatting of the type name and fields.
- `Clone` generates `.clone()` by cloning each field.
- `PartialEq` enables `==` and `!=` by comparing all fields.

*(Qualification: `Debug`, `Clone`, and `PartialEq` are traits—covered thoroughly in Module 8. Here, `#[derive(...)]` simply asks the compiler to write the standard implementations.)*

---

## 4. Modeling Exclusive States with `enum`: `ParcelStatus`

A natural question follows once `Parcel` holds static attributes: **how should a `Parcel` represent which delivery step it is currently at?**

### Why Strings and Boolean Flags Fail
- **Plain `String` status fails silently on typos:** `parcel.status = String::from("deliverd");` compiles cleanly, while `if parcel.status == "delivered"` silently evaluates to `false` at runtime.
- **Multiple `bool` fields permit impossible states:** Fields like `is_sorted`, `is_delivered`, and `is_returned` allow contradictory combinations (such as delivered and returned at the same time), forcing every caller to guard against invalid states manually.

### Defining an `enum` with Variant Data
An `enum` (enumeration) defines a fixed set of mutually exclusive choices called **variants**, written `EnumName::Variant`. Typos like `ParcelStatus::Delivrred` are caught at compile time.

Rust enum variants can also carry their own data, making **illegal states unrepresentable** in the type system:

```rust
#[derive(Debug, Clone, PartialEq)]
enum ParcelStatus {
    Received,
    Sorted,
    OutForDelivery { van: u8 },
    Delivered,
    Returned { reason: String },
}
```

Here, a `van` number exists *only* while `OutForDelivery`, and a `reason` exists *only* when `Returned`—eliminating empty placeholder fields on parcels still at the desk.

### Three Variant Shapes
Enum variants follow the same three shapes as structs:
1. **Unit variant:** `Sorted` (carries no data).
2. **Struct-like variant:** `OutForDelivery { van: u8 }`, `Returned { reason: String }` (named fields—clearer when a field's meaning is not obvious).
3. **Tuple-like variant:** `Returned(String)` (positional fields).

### Adding `status` to `Parcel` and Methods on `ParcelStatus`
`Parcel` adds `status: ParcelStatus`, initialized in `Parcel::new` to `ParcelStatus::Received`. Reassigning `status` (e.g., to `ParcelStatus::OutForDelivery { van: 3 }`) drops the previous variant and replaces it.

Enums can also have `impl` blocks and `#[derive(Debug, Clone, PartialEq)]`:

```rust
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

### Enum Memory Size Warning
An enum occupies space for its **largest variant** plus a hidden **discriminant tag** (e.g., `0..=4`), which Rust may pack into unused padding or niche space—so never assume an exact byte size.

![Enum memory layout showing ParcelStatus sized for its largest variant plus a hidden discriminant tag](../assets/enum-memory-layout-discriminant.png)

### Standard Library Preview: `Result<T, E>` and `Option<T>`
Rust's standard library uses the exact same enum mechanism for fallible and optional values: `pub enum Result<T, E> { Ok(T), Err(E) }` (such as `"1200".parse()` returning `Ok` vs `"12oo".parse()` returning `Err`) and `Option<T>` (covered in Module 5).

Next question: *How should code cleanly react to each enum variant beyond basic equality checks?* That leads directly to pattern matching with `match`, `if let`, and `let else`.

---

## Common Misconceptions
- **Misconception:** "Marking one field `mut` lets me keep the rest of a struct immutable." -> **Reality:** Rust only supports whole-binding mutability (`let mut parcel`), not per-field `mut` qualifiers.
- **Misconception:** "`new` is a special Rust constructor keyword." -> **Reality:** `new` is just a naming convention for an associated function without `self`.
- **Misconception:** "An enum only takes memory for its active variant." -> **Reality:** Every `ParcelStatus` value is sized for the largest variant (`Returned { reason: String }`) plus a discriminant tag (subject to compiler layout optimizations).

## Retrieval Prompts
1. Why does `println!("{:?}", parcel)` fail with `E0277` on a plain `struct Parcel`, and how do you fix it?
2. Compare the caller effect of `&self`, `&mut self`, and `self` on a method like `into_label`.
3. Why does attaching `van: u8` to `ParcelStatus::OutForDelivery { van: u8 }` make illegal states unrepresentable compared to putting `van: u8` directly on `Parcel`?

## Transfer Prompts
1. Design a `ShipmentBatch` struct and a `BatchState` enum where `Dispatched` carries a carrier ID and `Failed` carries an error note, without allowing a `Pending` batch to hold a carrier ID.
2. Predict what `cargo check` reports if you derive `PartialEq` on `Parcel` after adding a field whose type does not implement `PartialEq`.
