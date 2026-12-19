# Reference: Ownership, Borrowing, and String Decision Rules

> **User job:** Rapidly look up `Copy` vs. move vs. `.clone()`, borrow rules (`E0382`–`E0596`), `&str` vs. `String` signatures, and string method return types without re-reading full chapters.

## 1. Decision Rule: Borrow vs. Move vs. `.clone()`

| Situation | Recommended Choice | Rationale |
| :--- | :--- | :--- |
| Function only reads a `String` or slice | Borrow (`&str` / `&T`) | Avoids ownership transfer and avoids unnecessary heap allocation |
| Function stores/owns the text or needs independent mutation | Move (`String`) or `.clone()` | Two owners cannot share one heap allocation |
| Small value (e.g., 12-byte code), clarity > micro-cost | `.clone()` acceptable | Negligible allocation cost for small non-loop paths |
| Large collection (e.g., 100,000 parcels) inside a loop | **Do not** `.clone()` blindly | Deep copy is loud and costly; borrow with `&T` / `&[T]` instead |
| Stack-only primitives (`u32`, `bool`, `char`, `&T`, `Copy` tuples/arrays) | Assignment implicitly copies | Cheap stack-byte copy; no heap block to double-free |

---

## 2. Decision Rule: Function String Parameters & Return Types

- **Read-only text parameter → `&str`:** Accepts both `"literal"` and `&my_string` (unlike `&String`, which rejects literals).
- **Stored/owned parameter → `String`:** Moves ownership into the struct or function.
- **Constructed text return → `String`:** Moves the newly allocated `String` out to the caller (never return `&local_string`, which fails with `E0515`).

---

## 3. Borrowing & NLL Rules

- **Many readers or one writer:** Any number of `&T` **OR** one `&mut T` at a time, never both simultaneously.
- **Non-Lexical Lifetimes (NLL):** A borrow ends at its **last use**, not at the closing brace `}`. Finishing a read before mutating in the same block resolves `E0502`.
- **Two `E0502` fixes on `Vec`:** Copy out a `Copy` element (`let first = weights[0];`), or consume the `&weights[0]` borrow before `weights.push(...)`.

---

## 4. Standard String Methods: View vs. Owned

Prefer pattern/character-safe methods over manual byte indexing or slicing:
- **Return `&str` views (no allocation):** `.trim()`, `.split(...)`
- **Return `bool` / `Result`:** `.starts_with(...)`, `.contains(...)`, `.parse::<T>()`
- **Return owned `String` (allocates):** `.to_uppercase()`, `format!(...)`
