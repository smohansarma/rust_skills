# Chapter 12: `'static` Lifetimes, Debugging Workflow, and Module 8 Recap

## User Job
Distinguish `&'static str` references from `T: 'static` bounds, avoid the `'static` parameter anti-pattern, resolve lifetime errors systematically, and synthesize Module 8's type-system tools.

## Learning Objectives
- Contrast `&'static str` (program-duration data in the binary) with `T: 'static` (no non-`'static` borrowed references, satisfied by owned `String`).
- Explain why `parse_scan(line: &'static str)` passes string-literal unit tests while breaking runtime callers.
- Apply the two diagnostic questions for resolving any lifetime error.
- Connect all five Module 8 pillars across the CXB Parcels codebase.

## `&'static str` vs. `T: 'static`
- **`&'static str`** is a reference valid for the entire program run—such as string literals baked into the binary:
  ```rust
  const COMPANY: &'static str = "CxB Parcels";
  ```
- **`T: 'static`** as a trait/generic bound means type `T` **contains no non-`'static` borrowed references**. Crucially, an owned `String` satisfies `T: 'static` even though it can be dropped early!
  ```rust
  fn keep<T: 'static>(value: T) {
      drop(value);
  }
  ```
  Both `&'static str` and owned `String` satisfy `keep`, whereas `ScanLine<'a>` (holding non-`'static` borrows) does not. (Module 10 relies on `T: 'static` for spawned threads that may outlive their spawning scope.)

## Warning: The `'static` Parameter Anti-Pattern
Slapping `'static` onto a function parameter (`fn parse_scan(line: &'static str) -> Option<ScanLine<'static>>`) is the wrong fix for lifetime errors:
- Unit tests using string literals (`"09:14:22 SC-07 CXB-48213-NY Arrived"`) pass `cargo test`, creating the illusion of a working fix.
- Every real caller passing a runtime `String` fails with a compiler error stating `line` must be borrowed for `'static`.

## Two Questions That Resolve Lifetime Errors
Instead of guessing `'static`, ask two concrete questions about your data:
1. **What does this reference point into?**
2. **How long does that owner live?**

Either encode that real relationship in the signature (e.g., `ScanLine<'a>` borrowing only for a single search pass through `scanner.log`) or change the type to own its data (`String`).

## Module 8 Synthesis
Module 8 integrates five type-system pillars on CXB Parcels:
1. **Generics:** `largest<T: PartialOrd + Copy>`, `struct Shelf<T> { slots: Vec<Option<T>> }`, `type ShelfResult<T> = Result<Option<T>, ShelfError>;`, and `impl<T> Shelf<T> { fn take(&mut self, slot: usize) -> ShelfResult<T> { ... } }`.
2. **Custom Traits & Crate Rules:** `Label` with required `label_text` and default `print_label`, `+` / `where` / `impl Trait`, and the orphan rule (`E0117`).
3. **Standard Traits & Flexible Text:** `Debug`, `Display`, `Clone`/`Copy`, `PartialEq`/`Eq`/`Hash`, `PartialOrd`/`Ord`, `Drop`, `Default` + `std::mem::take`/`replace`, `From`/`Into`, `Deref` coercion, `AsRef<str>`, `impl Into<String>`, and `Cow<'_, str>`.
4. **Dispatch:** Compile-time monomorphization vs. `Vec<Box<dyn Label>>` runtime vtables and `E0038` dyn-compatibility.
5. **Lifetimes:** `'a` signature contracts, elision rules, `ScanLine<'a>`, and `'static` clarity—remembering that lifetimes describe validity without extending it.

## Common Misconceptions
- **Misconception:** `T: 'static` means `value` cannot be dropped until the program exits.  
  **Correction:** Owned `String` satisfies `T: 'static` and is dropped normally as soon as its owner goes out of scope.
- **Misconception:** Passing a unit test with `&'static str` proves `parse_scan` works for file/network input.  
  **Correction:** String literals live in the binary (`'static`), whereas runtime `String` lines do not.

## Retrieval & Transfer Prompts
- **Retrieval:** Why does `String` satisfy `fn keep<T: 'static>(value: T)` while `ScanLine<'a>` does not, and what two questions replace guessing `'static`?
- **Transfer:** A teammate sees `E0597` when returning a `ScanLine` from a file-reading helper and changes the helper parameter to `&'static str`. Explain what breaks for callers and propose the two valid architectural alternatives.
