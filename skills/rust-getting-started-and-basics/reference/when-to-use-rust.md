# When to Use Rust: Trade-offs, Boundaries, and `unsafe`

## Decision Rules: Is Rust the Right Tool?

| Scenario / Need | Recommendation | Grounded Reason |
| :--- | :--- | :--- |
| **Speed matters, crashes are expensive, or security holes would be serious** | **Use Rust** | Zero-GC performance combined with compile-time memory and concurrency checks. |
| **Quick one-off scripts (`rename.py`), data notebooks, or simple web pages** | **Use Python or JavaScript** | Rust takes longer to learn and longer to compile than most languages, so Python/JS deliver results faster for lightweight tasks. |
| **Catching business-logic mistakes (e.g., a wrong parcel pricing rule)** | **Do not rely on the Rust compiler alone** | Rust eliminates most hard-to-find memory bugs, but logic errors in valid types still compile without complaint. |
| **Rare low-level hardware/FFI requirements needing manual pointer control** | **Opt out selectively with `unsafe`** | Rust lets you isolate unchecked low-level operations inside explicit `unsafe` blocks rather than abandoning safety everywhere. |

## Core Qualifications to Keep in Mind

1. **Steeper initial curve & longer compile times:** Expect more upfront compiler checks than in Python or JavaScript; that upfront time pays off when software runs in production for years.
2. **Memory safety != logic correctness:** Tests and domain checks are still essential—for example, `rustc` will happily compile a parcel pricing tier that charges `$4.50` when the business rule meant `$7.90`.
3. **Escape hatch exists (`unsafe`):** You can bypass specific compiler checks in rare low-level situations, keeping the rest of the codebase checked.

## Retrieval & Transfer Check

- **Retrieval prompt:** Name two bug categories Rust catches before running, one bug category Rust does *not* catch, and two tasks where Python or JavaScript is usually a better choice.
- **Transfer prompt:** A teammate asks to rewrite a 30-line CSV file-renaming script from Python into Rust "so the pricing calculation cannot have any bugs." Give two grounded reasons to push back.
