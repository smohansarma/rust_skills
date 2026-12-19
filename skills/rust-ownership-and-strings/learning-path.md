# Module 3 Learning Path: Ownership, Borrowing, RAII Drop, and UTF-8 Strings

> **User job:** Orient yourself in Rust's memory model, choose a study path, and navigate directly to the smallest chapter, playbook, reference card, or practice set you need.

## Module Overview & Learning Objectives

Rust's Module 3 introduces the memory model that powers the **CXB Parcels** codebase across every layer:

- **Stack vs. heap memory:** Why fixed-size values live in fast LIFO stack frames while growable data (`String`, `Vec`) stores its bytes on the heap with a fixed-size stack header.
- **Ownership & deterministic `Drop`:** How single ownership and lexical scopes (`{ }`) free heap memory, close files, and release resources automatically without a runtime garbage collector.
- **Moves, `Copy`, and `.clone()`:** Why `String` assignment moves ownership (triggering `E0382` on reuse), which types implement `Copy`, and when explicit `.clone()` is justified.
- **Borrowing & Non-Lexical Lifetimes (NLL):** How `&T` (shared read) and `&mut T` (exclusive write) prevent dangling references (`E0515`), double mutable borrows (`E0499`), read/write overlap (`E0502`), and data races at compile time.
- **`String` vs. `&str` and UTF-8 safety:** How owned text, string slices, parameter rules, and UTF-8 byte-vs-character semantics prevent runtime panics.

---

## Study Paths

### 1. Thematic Path (Recommended Default)
Follows a dependency-clean conceptual arc so RAII `Drop` and lexical scope cleanup are clear before moves and borrowing:

1. [Chapter 1: Stack Frames, Heap Allocation, and `String` Layout](chapters/01-stack-and-heap.md)
2. [Chapter 2: Ownership Rules and Lexical Scopes](chapters/02-ownership-and-scopes.md)
3. [Chapter 3: Deterministic Cleanup and RAII `Drop`](chapters/03-raii-and-deterministic-drop.md)
4. [Reference: `Drop` Trait and Safe Rust Memory-Safety Boundaries](reference/drop-trait-and-safety-boundaries.md)
5. [Chapter 4: Move Semantics, `E0382`, and Ownership Transfers](chapters/04-moves-and-e0382.md)
6. [Playbook: Early `drop()` and Post-Move Cleanup](playbooks/early-drop-and-cleanup.md)
7. [Chapter 5: `Copy` vs. `.clone()`](chapters/05-copy-vs-clone.md)
8. [Chapter 6: Shared Borrowing (`&T`) and Lifetime Basics](chapters/06-shared-borrowing.md)
9. [Chapter 7: Mutable Borrowing (`&mut T`), `E0502`, and NLL](chapters/07-mutable-borrowing-and-nll.md)
10. [Chapter 8: `String` vs. `&str` and Slice Borrowing](chapters/08-string-vs-str-and-slices.md)
11. [Chapter 9: UTF-8 Encoding, `.len()` vs. `.chars()`, and Safe String Methods](chapters/09-utf8-and-string-methods.md)

### 2. Source-Faithful Lecture Sequence
Matches the recorded lecture progression (Lectures 13–21) if you are following along with timestamps:

1. [Chapter 1: Stack & Heap](chapters/01-stack-and-heap.md) →
2. [Chapter 2: Ownership Rules](chapters/02-ownership-and-scopes.md) →
3. [Chapter 4: Moves & `E0382`](chapters/04-moves-and-e0382.md) →
4. [Chapter 5: `Copy` vs. `.clone()`](chapters/05-copy-vs-clone.md) →
5. [Chapter 6: Shared Borrowing](chapters/06-shared-borrowing.md) →
6. [Chapter 7: Mutable Borrowing & NLL](chapters/07-mutable-borrowing-and-nll.md) →
7. [Chapter 3: RAII & Deterministic `Drop`](chapters/03-raii-and-deterministic-drop.md) →
8. [Playbook: Early `drop()`](playbooks/early-drop-and-cleanup.md) →
9. [Reference: `Drop` Boundaries](reference/drop-trait-and-safety-boundaries.md) →
10. [Chapter 8: `String` vs. `&str`](chapters/08-string-vs-str-and-slices.md) →
11. [Chapter 9: UTF-8 & String Methods](chapters/09-utf8-and-string-methods.md)

### 3. Application-First Path (Day-to-Day APIs & Compiler Errors First)
Prioritizes choosing `String` vs. `&str`, avoiding UTF-8 panics, and resolving borrow-checker errors before studying stack/heap internals:

1. [Playbook: `String`, `&str`, and UTF-8 Text Safety](playbooks/string-and-utf8-playbook.md)
2. [Playbook: Borrow-Checker Error Recovery (`E0382`–`E0502`)](playbooks/borrow-checker-recovery.md)
3. [Chapters 1, 4–7, 3, 9](chapters/01-stack-and-heap.md) + [Early `drop()`](playbooks/early-drop-and-cleanup.md) + [`Drop` Boundaries](reference/drop-trait-and-safety-boundaries.md) for the underlying memory mechanics.

---

## Supporting Practice & Quick Lookup

- **Practice (attempt before checking answers):** [Exercises: Ownership, Borrowing, and UTF-8 Strings](exercises/ownership-borrowing-and-strings.md)
- **Quick Lookup:** [Decision Rules & Error Reference](reference/ownership-and-string-decision-rules.md)

---

## Check Your Understanding (Retrieval & Transfer)

- **Retrieval:** Without opening the chapters yet, what are the three memory regions/concepts Rust uses to manage a `String` (`ptr`, `len`, `cap` on stack vs. character bytes on heap), and how does that explain why `String` moves while `u32` copies?
- **Transfer:** Before diving into a specific chapter, identify which problem you hit most often in Rust code today: fixing `cargo check` borrow errors (`E0382`, `E0499`, `E0502`, `E0515`), choosing function parameter types (`&str` vs. `String`), or preventing runtime panics on non-ASCII text.
