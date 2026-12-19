# Learning Path: Rust Structs, Enums, Error Handling, Collections, and Iterators

This Skill covers Modules 4–6 of the CXB Parcels Rust course: turning loose variables into self-validating domain types (`struct`, `enum`, pattern matching, newtypes, state transitions), modeling absence and failure without `null` or exceptions (`Option`, `Result`, `?`, `From`, `ParcelError`, `thiserror`, `anyhow`), and scaling to in-memory collections, closures, and lazy iterator pipelines.

## Prerequisites

- **Rust ownership and strings** (`rust-ownership-and-strings`): stack vs. heap allocation, ownership moves, immutable and mutable borrowing (`&T`, `&mut T`), `String` vs. `&str` UTF-8 slices, and basic `match` expressions.

## Choose Your Curriculum Path

### 1. Thematic Path (Recommended Default)
**Best for:** Most learners and reference synthesis. Clusters related type-safety, error-handling, and boundary-validation ideas so `Option`, `Result`, and `?` precede validated newtypes (`TrackingCode::parse`) and state machines (`Parcel::advance_to`), before scaling to collections and iterators.

1. [Structs and Enums](learn/structs-and-enums.md) — `Parcel`, `impl` methods (`&self`, `&mut self`, `self`), `#[derive]`, and `ParcelStatus` with variant data.
2. [Pattern Matching and Control Flow](learn/pattern-matching-control-flow.md) — Exhaustive `match`, `|` or-patterns, destructuring, `&ParcelStatus`, `E0004`, guards, `@` bindings, `if let`, and `let else`.
3. [Option and Result Fundamentals](learn/option-and-result-fundamentals.md) — Replacing sentinels/`null` with `Option<T>`, zero-cost `Option<&T>`, `Result<T, E>`, and `#[must_use]` warnings.
4. [Error Propagation and Custom Errors](learn/error-propagation-and-custom-errors.md) — `panic!` vs. `Result`, `?` operator, `ParcelError`, `Display`, `Error`, `From`, `thiserror`, and `anyhow`.
5. [Newtypes and Boundary Validation](learn/newtypes-and-boundary-validation.md) — `TrackingCode(String)`, `E0308` type safety, module privacy (`E0603`), `TrackingCode::parse`, and boundary validation.
6. [State Machine Transitions](learn/state-machine-transitions.md) — Private `status` field in `mod parcel` and `Parcel::advance_to(&mut self, next)`.
7. [Module 4 Type-Safety Recap](learn/module4-type-safety-recap.md) — End-to-end recap of Module 4 domain modeling.
8. [Collections: Vec, Maps, Sets, and Queues](learn/collections-vec-maps-and-queues.md) — `Vec<T>`, `HashMap<K, V>`, `BTreeMap`, `HashSet`, and `VecDeque`.
9. [Module 6 Collections Checkpoint](learn/module6-collections-recap.md) — Collection selection recap before closures and iterators.
10. [Closures and Capture Modes](learn/closures-and-capture-modes.md) — `|...|` syntax, `sort_by_key`, environment capture, `Fn`/`FnMut`/`FnOnce`, and `move`.
11. [Iterators and Pipelines](learn/iterators-and-pipelines.md) — `next()`, `.iter()`/`.iter_mut()`/`.into_iter()`, `filter`/`map`/`sum`, laziness, `collect`, `enumerate`, `zip`, `fold`, `find`, `any`/`all`, `chain`, `flat_map`, `dbg!`/`inspect`.

### 2. Source-Faithful Path
**Best for:** Following the video course lecture-by-lecture across Modules 4, 5, and 6 while preserving the instructor's original motivating questions and module recaps.

- Follows Module 4 (`learn/structs-and-enums.md` -> `learn/pattern-matching-control-flow.md` -> `learn/newtypes-and-boundary-validation.md` -> `learn/module4-type-safety-recap.md`), then Module 5 (`learn/option-and-result-fundamentals.md` -> `learn/state-machine-transitions.md` -> `learn/error-propagation-and-custom-errors.md`), then Module 6 (`learn/collections-vec-maps-and-queues.md` -> `practice/collections-sorting-drills.md` -> `learn/closures-and-capture-modes.md` -> `learn/iterators-and-pipelines.md` -> `learn/module6-collections-recap.md`).

### 3. Application-First Path
**Best for:** Builders who want working CXB Parcels features first before unpacking compiler diagnostics and memory layout.

- Starts with the hands-on playbooks ([Depot Domain Models](apply/depot-domain-models.md), [Error Boundaries](apply/error-boundaries.md), [Collections and Pipelines](apply/collections-and-pipelines.md)) paired with the `learn/` deep dives, `practice/` drills, and `reference/` sheets.

## Practice, Apply, and Reference Artifacts

- **Apply Playbooks:** [Depot Domain Models](apply/depot-domain-models.md), [Error Boundaries](apply/error-boundaries.md), [Collections and Pipelines](apply/collections-and-pipelines.md)
- **Practice Drills** *(inferred exercises adapted from course compiler errors and depot tasks)*: [Type Modeling Drills](practice/type-modeling-drills.md), [Collections and Sorting Drills](practice/collections-sorting-drills.md), [Errors and Iterators Drills](practice/errors-and-iterators-drills.md) *(solutions remain hidden until after you attempt them)*
- **Reference:** [Quick Reference Cheatsheet](cheatsheet.md), [Decision Rules and Patterns](patterns.md), [Glossary](glossary.md)
