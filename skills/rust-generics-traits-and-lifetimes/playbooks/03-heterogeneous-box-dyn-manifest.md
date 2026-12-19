# Playbook 3: Building Mixed Trait-Object Collections (`Vec<Box<dyn Label>>`)

## User Job
Store distinct types (`Parcel` and `Pallet`) that share a dyn-compatible trait (`Label`) inside a single ordered collection and dispatch trait methods uniformly at runtime.

## When to Use
Use this playbook when a collection must hold mixed concrete types in insertion order (like Van 3's manifest of single `Parcel`s and `Pallet`s) so homogeneous `<T: Label>` generics cannot be used.

## Procedure
1. **Verify the shared trait (`Label`) is dyn-compatible:**
   - Ensure methods take `&self`/`&mut self`, do not return `Self` by value, and have no generic type parameters on methods.
2. **Choose borrowed vs. owned trait-object pointer:**
   - If the collection only borrows existing items temporarily, prefer `&dyn Label` (`Vec<&dyn Label>` or `&[&dyn Label]`).
   - If the collection must own mixed items of different sizes (`Parcel` 56 bytes, `Pallet` 48 bytes), wrap each item in `Box<dyn Label>`:
   ```rust
   let load: Vec<Box<dyn Label>> = vec![
       Box::new(parcel),
       Box::new(pallet),
   ];
   print_manifest(&load);

   fn print_manifest(items: &[Box<dyn Label>]) {
       for item in items {
           println!("{}", item.label_text());
       }
   }
   ```

## Expected State
- Every element in `Vec<Box<dyn Label>>` has a uniform two-pointer fat-pointer size (`data` + `vtable`), satisfying `Vec`'s layout requirement.
- `print_manifest(&load)` calls the concrete `Parcel::label_text` or `Pallet::label_text` via vtable dispatch at runtime.

## Validation
- Run `cargo check` to confirm `Label` is dyn-compatible and `Box::new(...)` coerces cleanly to `Box<dyn Label>`.
- Run `cargo test` verifying mixed `Parcel` and `Pallet` manifest order and output formatting.

## Recovery
- **`error[E0277]` on `Vec<dyn Label>`:** Wrap elements in `Box<dyn Label>` (or `&dyn Label`) because bare `dyn Label` is unsized.
- **`error[E0038]` ("the trait cannot be made into an object"):** Check if you tried to use a non-dyn-compatible trait (e.g., `Clone` returning `Self`, or a trait with generic methods like `fn export<W: Write>(&self, out: W)`). Remove or separate those methods from the trait used with `dyn`.
