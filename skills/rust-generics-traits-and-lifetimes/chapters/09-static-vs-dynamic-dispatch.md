# Chapter 9: Static Dispatch vs. Dynamic Dispatch (`dyn Trait`, `E0038`)

## User Job
Store heterogeneous trait-implementing types in one collection (`Vec<Box<dyn Label>>`), understand fat pointers and vtables, weigh static monomorphization against dynamic dispatch, and diagnose `E0038` dyn-compatibility errors.

## Learning Objectives
- Explain why `print_all<T: Label>(items: &[T])` cannot hold mixed `Parcel` and `Pallet` values in one `Vec`.
- Distinguish traits (`Label`), dynamically sized trait objects (`dyn Label` causing `E0277`), and boxed fat pointers (`Vec<Box<dyn Label>>`).
- Compare static dispatch (monomorphization + inlining + binary size) against dynamic dispatch (data pointer + vtable lookup + heap `Box`).
- Diagnose `error[E0038]` when a trait is not dyn-compatible (`Clone` returning `Self`, or generic methods like `Export::export<W: Write>`).

## The Heterogeneous Collection Problem
Van 3 loads a mix of single `Parcel` items and whole `Pallet` platforms in loading order. Because `Parcel` and `Pallet` are distinct types (shown visually as 56 bytes vs. 48 bytes), they cannot share a single homogeneous `Vec<T>`, and `print_all<T: Label>(items: &[T])` requires one concrete type `T`.

## Why `Vec<Label>` and `Vec<dyn Label>` Fail (`E0277`)
- `Vec<Label>` is invalid because `Label` is a **trait**, not a type.
- `Vec<dyn Label>` fails with `error[E0277]` because `dyn Label` is a **dynamically sized type (DST)**: `Parcel` and `Pallet` have different sizes, whereas `Vec` requires every element slot to have the exact same compile-time size.

## Solution: `Vec<Box<dyn Label>>`
Wrapping each item in `Box<dyn Label>` stores fixed-size two-pointer fat pointers in the `Vec`, allowing mixed `Parcel` and `Pallet` values in one manifest:

```rust
let load: Vec<Box<dyn Label>> = vec![Box::new(parcel), Box::new(pallet)];
print_manifest(&load);

fn print_manifest(items: &[Box<dyn Label>]) {
    for item in items {
        println!("{}", item.label_text());
    }
}
```

## Static Dispatch vs. Dynamic Dispatch Mechanics
- **Static dispatch (generics):** Calling `print_all` on `&[Parcel]` and `&[Pallet]` generates monomorphized copies (`print_all::<Parcel>` calling `Parcel::label_text` and `print_all::<Pallet>` calling `Pallet::label_text`). Direct calls can be inlined into the caller.
- **Dynamic dispatch (`Box<dyn Label>`):** Each `Box<dyn Label>` holds **two pointers**: a `data` pointer to the heap-allocated `Parcel` or `Pallet`, and a `vtable` pointer to that concrete type's virtual method table storing the runtime addresses of its trait methods.

![Box<dyn Label> fat pointer layout with data pointer to heap Parcel and vtable pointer to virtual method table](../assets/box-dyn-label-vtable.png)

## Performance, Binary Size, and Practical Guidance
- Static dispatch increases binary size and compile times when instantiated across many types.
- Dynamic dispatch adds one vtable pointer indirection, usually blocks inlining, and `Box` adds one heap allocation per item—though for infrequent operations like printing labels the overhead is unnoticeable; measure before optimizing hot loops (e.g., 1,000,000 calls).
- **Rule of thumb:** Default to generics; reach for `dyn` only when distinct types must share one collection or the concrete type is known only at runtime, and prefer `&dyn Trait` over `Box<dyn Trait>` when borrowing suffices.

## Dyn-Compatibility (`E0038`)
A trait is **dyn-compatible** only if every method can be called through a vtable without knowing the concrete type's size or generic parameters:
- `Box<dyn Clone>` fails with `error[E0038]` because `clone(&self) -> Self` returns `Self` by value, which requires knowing the concrete type's size.
- `pub trait Export { fn export<W: Write>(&self, out: W); }` fails with `E0038` because a vtable cannot contain an entry for every possible concrete type `W`.
- `Label` (`label_text(&self) -> String`, `print_label(&self)`) has neither restriction, so `dyn Label` is valid.

## Common Misconceptions
- **Misconception:** `Box<dyn Trait>` should replace generics everywhere for cleaner signatures.  
  **Correction:** Default to generics (or `&impl Trait`); use `dyn Trait` when you need heterogeneous collections or runtime-chosen types, preferring `&dyn Trait` over `Box<dyn Trait>` when ownership isn't needed.
- **Misconception:** Any trait that compiles on structs can be placed in `Box<dyn Trait>`.  
  **Correction:** Methods returning `Self` by value or taking generic method type parameters violate dyn-compatibility (`E0038`).

## Retrieval & Transfer Prompts
- **Retrieval:** What two pointers sit inside `Box<dyn Label>`, why does `Vec<dyn Label>` fail `E0277`, and why do `Clone` and `Export::export<W: Write>` fail `E0038`?
- **Transfer:** If a function only needs to print labels from an existing heterogeneous slice of references `&[&dyn Label]`, why is `&dyn Label` preferable to `Box<dyn Label>`?
