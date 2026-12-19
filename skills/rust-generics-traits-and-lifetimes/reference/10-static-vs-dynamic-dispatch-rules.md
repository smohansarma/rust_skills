# Reference: Static Dispatch vs. Dynamic Dispatch Decision Rules

## User Job
Decide quickly whether a function or data structure should use static generics (`<T: Trait>` / `impl Trait`) or dynamic dispatch (`&dyn Trait` / `Box<dyn Trait>`).

## Decision Rules
1. **Default to generics** (`<T: Trait>` or `&impl Trait`):
   - Compiles via monomorphization into direct calls that can be inlined.
   - Zero per-call runtime indirection and zero heap allocation.
2. **Switch to `dyn Trait` when:**
   - Distinct concrete types (e.g., `Parcel` and `Pallet`) must share **one collection** (`Vec<Box<dyn Label>>`), **or**
   - The concrete type is chosen only at **runtime**.
3. **Prefer `&dyn Trait` over `Box<dyn Trait>`** whenever borrowing existing values suffices, avoiding per-item heap allocation.
4. **Hot-loop qualification:** For infrequent work like label printing, the vtable indirection and `Box` allocation overhead are unnoticeable; in tight hot loops (e.g., 1,000,000 calls) where inlining vs. binary bloat matters, **measure** before deciding.
