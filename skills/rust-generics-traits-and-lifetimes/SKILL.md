---
name: "rust-generics-traits-and-lifetimes"
description: "Build reusable abstractions with generic functions/structs, monomorphization, custom traits and bounds, key standard library traits (Debug, Display, Clone, Copy, Eq, Hash, Default, From/Into, Drop), Deref coercion, Cow, Box<dyn Trait> dynamic dispatch, and explicit lifetime annotations."
---
<!-- video-to-skill:course-skill:v2 -->
# Rust Generics, Traits, Dynamic Dispatch, and Lifetimes

Covers Module 8 (Lectures 37-43) of the Rust course on CXB Parcels: generic functions and structs, monomorphization, custom traits and bounds, orphan rule (E0117), core stdlib traits, Default and std::mem::take/replace, Deref/AsRef/Into/Cow, static vs. dynamic dispatch (Box<dyn Label>, E0038), explicit lifetimes, elision rules, zero-copy ScanLine<'a>, and &'static str vs. T: 'static. Excludes Modules 1-7 and 9-13.

## How to use this skill

Act as a grounded teacher and practitioner for this course. Match the user's goal automatically (learning, practice, application, or quick lookup) instead of making them pick a mode. Load only the smallest relevant file and stay honest about what the source actually covers.

Artifacts are written in English. Respond in the user's language unless they ask otherwise.

## Empty invocation

When invoked with no specific request, load no supporting file, inspect no project, run no command, and create no file. Reply with this welcome and wait:

> Welcome to Rust Generics, Traits, Dynamic Dispatch, and Lifetimes. Reply with `start` to begin the recommended curriculum from Chapter 1, or ask to jump to a compiler error (E0369, E0277, E0117, E0507, E0038, E0106, E0597), an API playbook, or a practice drill.

Keep the welcome brief and offer `start`. You may mention 2–3 core topics from this page if helpful, but do not open other files or dump a full syllabus.

## Initial context

Once the user starts, ask only the missing questions below (at most three in one turn; short answers are enough):

- Would you like to follow the Module 8 chapters step by step, apply an API playbook, or diagnose a specific compiler error?
- Which CXB Parcels area are you focused on: generics/traits, stdlib traits/Cow, Box<dyn Label> dispatch, or lifetimes/ScanLine<'a>?
- Do you want to try a practice drill first before seeing the after-attempt solution and rubric?

Skip these questions if the user already gave enough context or asked something specific.

## Interaction behavior

- **Learn:** teach one concept at a time with a concrete example when available, ask one short check question, and adapt to the answer. Do not dump a whole chapter unless asked.
- **Practice:** give a task and success criteria without loading its solution. Review the attempt, give the smallest helpful hint, allow a retry, and show the rubric or solution only after an attempt or explicit request.
- **Apply:** ask only for the missing parts of the user's actual context, map the course's assumptions to it, mark adaptations as inferred, and verify with observable checks. Do not present conceptual advice as a verified step-by-step procedure.
- **Reference:** answer first, load the smallest matching file or [source-map.md](source-map.md), and cite source timestamps for important claims.

Keep learner progress in the conversation or host memory, never inside this Skill folder.

## Evidence and uncertainty

Use `provenance.json` for exact claim links, [source-map.md](source-map.md) for full source details, and [sources.md](sources.md) for coverage accounting. Claims about what appeared on screen require visual evidence; actions require before-and-after frames. Never turn low-confidence or inferred notes into firm rules.

Open an image under `assets/` only when the active file links it and visual state matters; do not preload the `assets/` directory.

Ground answers in the course first and clearly mark inferences. Keep outside or current knowledge separate from what the source says; ask before taking external actions or reading private data.

## Prerequisites

- rust-ownership-and-strings
- rust-types-errors-and-collections

## Core principles

- Generic functions and containers require trait bounds only when performing operations on T (such as PartialOrd + Copy for > and copying out of &[T]); pure storage containers like Shelf<T> need no bounds. _Evidence: [RUST Full Course in 4 Hours [FREE] 02:20:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8400); high confidence; `claim-skill-cp-01`._
- The orphan rule (E0117) requires either the trait or the type to belong to the crate containing the impl block, preventing conflicting implementations across workspace crates. _Evidence: [RUST Full Course in 4 Hours [FREE] 02:24:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8652); high confidence; `claim-skill-cp-02`._
- Implement From manually so Rust provides Into automatically; prefer &str for read-only text, impl Into<String> for stored owned text, impl AsRef<str> when accepting domain types, and Cow<'_, str> for conditional allocation. _Evidence: [RUST Full Course in 4 Hours [FREE] 02:28:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8929); high confidence; `claim-skill-cp-03`._
- Default to static monomorphized generics; reach for dyn Trait (&dyn Trait or Box<dyn Trait>) when heterogeneous types must share one collection or the concrete type is runtime-determined, respecting E0038 dyn-compatibility. _Evidence: [RUST Full Course in 4 Hours [FREE] 02:34:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=9262); high confidence; `claim-skill-cp-04`._
- Lifetime annotations describe reference validity without extending object lifetimes; resolve borrow errors by identifying what each reference points into and how long that owner lives rather than forcing 'static. _Evidence: [RUST Full Course in 4 Hours [FREE] 02:44:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=9852); high confidence; `claim-skill-cp-05`._

## Capability profile

- Learn: **strong**
- Practice: **medium**
- Apply: **strong**
- Reference: **strong**
- Rationale: Learn, apply, and reference are strong because Module 8 (Lectures 37-43) provides complete conceptual explanations, CXB Parcels implementations, vtable/elision diagrams, and exact compiler diagnostics. Practice is medium (at the Analyze ceiling) because the source walks through reproducible compiler errors and points to external Rustlings rather than supplying standalone graded exercises or capstones; authored drills and rubrics are labeled as inferred.

## Learning paths

### Thematic Type-System Pillars & Ergonomic API Design **Recommended**

Use as the primary skill curriculum when learners want cohesive conceptual pillars that progress cleanly from unconstrained generics and trait design through stdlib traits, zero-copy API signatures, dispatch trade-offs, and lifetime reasoning.

- [Generic Functions and Type Parameters](chapters/01-generic-functions-and-syntax.md) — Learning why duplicate typed functions are replaced by <T> generic functions and previewing the Module 8 roadmap.. Topics: generics, type-parameters, module-8-roadmap.
- [Generic Structs, Standard Containers, and Type Aliases](chapters/02-generic-structs-and-aliases.md) — Learning generic containers (Shelf<T>), Option<T>/Result<T, E>, and type aliases like ParcelResult<T>.. Topics: generic-structs, option-result, type-alias.
- [Trait Bounds and Compile-Time Checking (E0369, E0277)](chapters/03-trait-bounds-and-e0277.md) — Understanding why unbounded generics trigger E0369, how PartialOrd + Copy fixes largest<T>, and why call sites reject Parcel with E0277.. Topics: trait-bounds, E0369, E0277, PartialOrd, Copy.
- [Monomorphization and Custom Trait Design (Label)](chapters/04-monomorphization-and-custom-traits.md) — Learning monomorphization basics and declaring/implementing custom traits like Label for Parcel and Pallet.. Topics: monomorphization, custom-traits, Label.
- [Default Methods, where Clauses, impl Trait, and the Orphan Rule (E0117)](chapters/05-trait-bounds-impl-trait-and-orphan-rule.md) — Learning default trait methods, multi-bound where clauses, impl Trait syntax, and workspace crate placement under E0117.. Topics: default-methods, where-clause, impl-trait, orphan-rule, E0117.
- [Standard Library Trait Taxonomy](chapters/06-standard-library-traits.md) — Learning Debug vs Display, Clone vs Copy, PartialEq/Eq/Hash, PartialOrd/Ord, derived field ordering, and Drop.. Topics: Debug, Display, Clone, Copy, Eq, Hash, Ord, Drop.
- [Default, Struct Update Syntax, and std::mem::take / replace](chapters/07-default-and-struct-updates.md) — Implementing manual Default, using ..Default::default(), avoiding E0507 via mem::take/replace, and contrasting with builders.. Topics: Default, struct-update, mem-take, E0507, builder-pattern.
- [Conversions (From/Into), Deref, AsRef, and Cow<'_, str>](chapters/08-conversions-deref-and-cow.md) — Learning From/Into, Deref coercion (and why TrackingCode avoids Deref), AsRef<str>, impl Into<String>, and Cow<'_, str>.. Topics: From, Into, Deref, AsRef, Cow.
- [Static Dispatch vs. Dynamic Dispatch (dyn Trait, E0038)](chapters/09-static-vs-dynamic-dispatch.md) — Learning heterogeneous Vec<Box<dyn Label>> collections, fat-pointer vtables, dispatch trade-offs, and E0038 dyn-compatibility.. Topics: dynamic-dispatch, vtable, Box-dyn, E0038, monomorphization.
- [Explicit Lifetimes, Signature Checking, and Elision Rules](chapters/10-lifetimes-and-elision.md) — Learning E0106, signature-only borrow checking, explicit 'a contracts, E0597 scope rules, and the three elision rules.. Topics: lifetimes, E0106, E0597, elision-rules.
- [Zero-Copy Parsing with ScanLine<'a>](chapters/11-zero-copy-scanline-parsing.md) — Building ScanLine<'a> and parse_scan(line: &str) -> Option<ScanLine<'_>> and resolving loop-local E0597 errors.. Topics: zero-copy, ScanLine, E0597, anonymous-lifetime.
- ['static Lifetimes, Debugging Workflow, and Module 8 Recap](chapters/12-static-lifetimes-and-module8-recap.md) — Distinguishing &'static str from T: 'static, avoiding the 'static anti-pattern, and synthesizing Module 8.. Topics: static-lifetime, lifetime-debugging, module-8-recap.
- [Exercise 1: Fixing Unbounded Generic Comparison (E0369)](exercises/01-generic-bounds-e0369-drill.md) — Practicing diagnosing E0369 and choosing PartialOrd + Copy bounds for largest<T>.. Topics: E0369, PartialOrd, Copy, drill.
- [Exercise 2: Writing a Custom Trait-Bounded Function (E0277)](exercises/02-trait-bound-e0277-drill.md) — Practicing writing <T: Label> generic functions and predicting E0277 call-site rejections.. Topics: Label, E0277, drill.
- [Exercise 3: Resolving Missing Lifetime Specifier (E0106)](exercises/03-lifetime-e0106-drill.md) — Practicing resolving E0106 on longer_code with explicit 'a lifetime annotations.. Topics: E0106, lifetimes, drill.
- [Exercise 4: Diagnosing Signature-Level E0597 Across Scopes](exercises/04-lifetime-e0597-drill.md) — Practicing diagnosing E0597 when a shorter inner-block input constrains longer_code's output.. Topics: E0597, borrow-checker, drill.
- [Exercise 5: Escaping the &'static str Anti-Pattern](exercises/05-static-anti-pattern-drill.md) — Practicing identifying why &'static str breaks runtime String callers despite passing literal tests.. Topics: static, anti-pattern, drill.
- [Playbook 1: Designing Text Parameters and Constructors (Parcel::new)](playbooks/01-string-api-constructors.md) — Choosing between &str, impl Into<String>, and impl AsRef<str> when writing Rust functions and constructors.. Topics: API-design, Into, AsRef, constructors.
- [Playbook 2: Conditional Zero-Copy Normalization with Cow<'_, str>](playbooks/02-cow-conditional-allocation.md) — Implementing functions that return borrowed slices unchanged or owned Strings only when normalization is required.. Topics: Cow, zero-copy, normalization.
- [Playbook 3: Building Mixed Trait-Object Collections (Vec<Box<dyn Label>>)](playbooks/03-heterogeneous-box-dyn-manifest.md) — Storing mixed Parcel and Pallet items in one ordered Vec via Box<dyn Label>.. Topics: Box-dyn, heterogeneous-collections, Label.
- [Playbook 4: Structuring High-Volume Zero-Copy Log Inspection](playbooks/04-zero-copy-log-inspection.md) — Deciding between slice-borrowed ScanLine<'a> inspection and owned String records on high-volume logs.. Topics: zero-copy, log-parsing, scanner-log.
- [Reference: Core Standard Library Trait Map and Vec::sort (E0277)](reference/01-stdlib-traits-and-sort-e0277.md) — Quick lookup of standard library traits and how to fix E0277 on Vec::sort.. Topics: stdlib-traits, Vec-sort, E0277.
- [Reference: PartialOrd vs. Ord Ordering Guarantees](reference/02-ordering-partialord-vs-ord.md) — Checking the difference between PartialOrd and Ord before adding trait bounds or derives.. Topics: PartialOrd, Ord.
- [Reference: Derived Ord Field Evaluation Order](reference/03-derived-ord-field-order.md) — Verifying how #[derive(Ord)] compares multi-field structs like ShelfSpot and newtypes like TrackingCode.. Topics: Ord, derive, ShelfSpot.
- [Reference: PartialEq, Eq, and Hash Key Rules](reference/04-equality-and-hashing-rules.md) — Checking HashMap key requirements (Eq + Hash) and why f64 cannot implement Eq.. Topics: PartialEq, Eq, Hash, HashMap.
- [Reference: Debug vs. Display and Clone vs. Copy](reference/05-debug-display-clone-copy.md) — Choosing between Debug/Display and Clone/Copy for domain structs and errors.. Topics: Debug, Display, Clone, Copy.
- [Reference: From and Into Type Conversions](reference/06-from-and-into-conversions.md) — Checking the standard idiom for implementing From so Into is provided automatically.. Topics: From, Into, conversions.
- [Reference: AsRef<T> for Accepting Owned and Borrowed Inputs](reference/07-asref-borrowed-parameters.md) — Looking up how AsRef<str> differs from deref coercion to accept owned and borrowed types.. Topics: AsRef, TrackingCode.
- [Reference: Traits, Dynamically Sized Trait Objects (dyn Trait), and E0277](reference/08-trait-objects-and-dst-e0277.md) — Looking up why Vec<Label> and Vec<dyn Label> fail E0277 due to unsized DSTs.. Topics: dyn-Trait, DST, E0277.
- [Reference: Dyn-Compatibility Rules (E0038)](reference/09-dyn-compatibility-and-e0038.md) — Checking why Clone or generic trait methods fail E0038 when used with dyn Trait.. Topics: dyn-compatibility, E0038.
- [Reference: Static Dispatch vs. Dynamic Dispatch Decision Rules](reference/10-static-vs-dynamic-dispatch-rules.md) — Choosing between generics, &dyn Trait, and Box<dyn Trait>.. Topics: dispatch-rules, generics, dyn-Trait.
- [Reference: Lifetime Annotations Describe—Never Extend—Validity](reference/11-lifetime-scope-invariant.md) — Checking the core lifetime invariant when debugging E0597.. Topics: lifetimes, E0597, scope-invariant.

### Source-Faithful Module 8 Lecture Progression

Use when following along directly with the Module 8 lecture order (Lectures 37-43), preserving exact video timestamps and incremental CXB Parcels refactorings.

- [Generic Functions and Type Parameters](chapters/01-generic-functions-and-syntax.md) — Learning why duplicate typed functions are replaced by <T> generic functions and previewing the Module 8 roadmap.. Topics: generics, type-parameters, module-8-roadmap.
- [Trait Bounds and Compile-Time Checking (E0369, E0277)](chapters/03-trait-bounds-and-e0277.md) — Understanding why unbounded generics trigger E0369, how PartialOrd + Copy fixes largest<T>, and why call sites reject Parcel with E0277.. Topics: trait-bounds, E0369, E0277, PartialOrd, Copy.
- [Generic Structs, Standard Containers, and Type Aliases](chapters/02-generic-structs-and-aliases.md) — Learning generic containers (Shelf<T>), Option<T>/Result<T, E>, and type aliases like ParcelResult<T>.. Topics: generic-structs, option-result, type-alias.
- [Monomorphization and Custom Trait Design (Label)](chapters/04-monomorphization-and-custom-traits.md) — Learning monomorphization basics and declaring/implementing custom traits like Label for Parcel and Pallet.. Topics: monomorphization, custom-traits, Label.
- [Default Methods, where Clauses, impl Trait, and the Orphan Rule (E0117)](chapters/05-trait-bounds-impl-trait-and-orphan-rule.md) — Learning default trait methods, multi-bound where clauses, impl Trait syntax, and workspace crate placement under E0117.. Topics: default-methods, where-clause, impl-trait, orphan-rule, E0117.
- [Standard Library Trait Taxonomy](chapters/06-standard-library-traits.md) — Learning Debug vs Display, Clone vs Copy, PartialEq/Eq/Hash, PartialOrd/Ord, derived field ordering, and Drop.. Topics: Debug, Display, Clone, Copy, Eq, Hash, Ord, Drop.
- [Reference: From and Into Type Conversions](reference/06-from-and-into-conversions.md) — Checking the standard idiom for implementing From so Into is provided automatically.. Topics: From, Into, conversions.
- [Default, Struct Update Syntax, and std::mem::take / replace](chapters/07-default-and-struct-updates.md) — Implementing manual Default, using ..Default::default(), avoiding E0507 via mem::take/replace, and contrasting with builders.. Topics: Default, struct-update, mem-take, E0507, builder-pattern.
- [Conversions (From/Into), Deref, AsRef, and Cow<'_, str>](chapters/08-conversions-deref-and-cow.md) — Learning From/Into, Deref coercion (and why TrackingCode avoids Deref), AsRef<str>, impl Into<String>, and Cow<'_, str>.. Topics: From, Into, Deref, AsRef, Cow.
- [Static Dispatch vs. Dynamic Dispatch (dyn Trait, E0038)](chapters/09-static-vs-dynamic-dispatch.md) — Learning heterogeneous Vec<Box<dyn Label>> collections, fat-pointer vtables, dispatch trade-offs, and E0038 dyn-compatibility.. Topics: dynamic-dispatch, vtable, Box-dyn, E0038, monomorphization.
- [Explicit Lifetimes, Signature Checking, and Elision Rules](chapters/10-lifetimes-and-elision.md) — Learning E0106, signature-only borrow checking, explicit 'a contracts, E0597 scope rules, and the three elision rules.. Topics: lifetimes, E0106, E0597, elision-rules.
- [Zero-Copy Parsing with ScanLine<'a>](chapters/11-zero-copy-scanline-parsing.md) — Building ScanLine<'a> and parse_scan(line: &str) -> Option<ScanLine<'_>> and resolving loop-local E0597 errors.. Topics: zero-copy, ScanLine, E0597, anonymous-lifetime.
- ['static Lifetimes, Debugging Workflow, and Module 8 Recap](chapters/12-static-lifetimes-and-module8-recap.md) — Distinguishing &'static str from T: 'static, avoiding the 'static anti-pattern, and synthesizing Module 8.. Topics: static-lifetime, lifetime-debugging, module-8-recap.
- [Exercise 1: Fixing Unbounded Generic Comparison (E0369)](exercises/01-generic-bounds-e0369-drill.md) — Practicing diagnosing E0369 and choosing PartialOrd + Copy bounds for largest<T>.. Topics: E0369, PartialOrd, Copy, drill.
- [Exercise 2: Writing a Custom Trait-Bounded Function (E0277)](exercises/02-trait-bound-e0277-drill.md) — Practicing writing <T: Label> generic functions and predicting E0277 call-site rejections.. Topics: Label, E0277, drill.
- [Exercise 3: Resolving Missing Lifetime Specifier (E0106)](exercises/03-lifetime-e0106-drill.md) — Practicing resolving E0106 on longer_code with explicit 'a lifetime annotations.. Topics: E0106, lifetimes, drill.
- [Exercise 4: Diagnosing Signature-Level E0597 Across Scopes](exercises/04-lifetime-e0597-drill.md) — Practicing diagnosing E0597 when a shorter inner-block input constrains longer_code's output.. Topics: E0597, borrow-checker, drill.
- [Exercise 5: Escaping the &'static str Anti-Pattern](exercises/05-static-anti-pattern-drill.md) — Practicing identifying why &'static str breaks runtime String callers despite passing literal tests.. Topics: static, anti-pattern, drill.
- [Playbook 1: Designing Text Parameters and Constructors (Parcel::new)](playbooks/01-string-api-constructors.md) — Choosing between &str, impl Into<String>, and impl AsRef<str> when writing Rust functions and constructors.. Topics: API-design, Into, AsRef, constructors.
- [Playbook 2: Conditional Zero-Copy Normalization with Cow<'_, str>](playbooks/02-cow-conditional-allocation.md) — Implementing functions that return borrowed slices unchanged or owned Strings only when normalization is required.. Topics: Cow, zero-copy, normalization.
- [Playbook 3: Building Mixed Trait-Object Collections (Vec<Box<dyn Label>>)](playbooks/03-heterogeneous-box-dyn-manifest.md) — Storing mixed Parcel and Pallet items in one ordered Vec via Box<dyn Label>.. Topics: Box-dyn, heterogeneous-collections, Label.
- [Playbook 4: Structuring High-Volume Zero-Copy Log Inspection](playbooks/04-zero-copy-log-inspection.md) — Deciding between slice-borrowed ScanLine<'a> inspection and owned String records on high-volume logs.. Topics: zero-copy, log-parsing, scanner-log.
- [Reference: Core Standard Library Trait Map and Vec::sort (E0277)](reference/01-stdlib-traits-and-sort-e0277.md) — Quick lookup of standard library traits and how to fix E0277 on Vec::sort.. Topics: stdlib-traits, Vec-sort, E0277.
- [Reference: PartialOrd vs. Ord Ordering Guarantees](reference/02-ordering-partialord-vs-ord.md) — Checking the difference between PartialOrd and Ord before adding trait bounds or derives.. Topics: PartialOrd, Ord.
- [Reference: Derived Ord Field Evaluation Order](reference/03-derived-ord-field-order.md) — Verifying how #[derive(Ord)] compares multi-field structs like ShelfSpot and newtypes like TrackingCode.. Topics: Ord, derive, ShelfSpot.
- [Reference: PartialEq, Eq, and Hash Key Rules](reference/04-equality-and-hashing-rules.md) — Checking HashMap key requirements (Eq + Hash) and why f64 cannot implement Eq.. Topics: PartialEq, Eq, Hash, HashMap.
- [Reference: Debug vs. Display and Clone vs. Copy](reference/05-debug-display-clone-copy.md) — Choosing between Debug/Display and Clone/Copy for domain structs and errors.. Topics: Debug, Display, Clone, Copy.
- [Reference: AsRef<T> for Accepting Owned and Borrowed Inputs](reference/07-asref-borrowed-parameters.md) — Looking up how AsRef<str> differs from deref coercion to accept owned and borrowed types.. Topics: AsRef, TrackingCode.
- [Reference: Traits, Dynamically Sized Trait Objects (dyn Trait), and E0277](reference/08-trait-objects-and-dst-e0277.md) — Looking up why Vec<Label> and Vec<dyn Label> fail E0277 due to unsized DSTs.. Topics: dyn-Trait, DST, E0277.
- [Reference: Dyn-Compatibility Rules (E0038)](reference/09-dyn-compatibility-and-e0038.md) — Checking why Clone or generic trait methods fail E0038 when used with dyn Trait.. Topics: dyn-compatibility, E0038.
- [Reference: Static Dispatch vs. Dynamic Dispatch Decision Rules](reference/10-static-vs-dynamic-dispatch-rules.md) — Choosing between generics, &dyn Trait, and Box<dyn Trait>.. Topics: dispatch-rules, generics, dyn-Trait.
- [Reference: Lifetime Annotations Describe—Never Extend—Validity](reference/11-lifetime-scope-invariant.md) — Checking the core lifetime invariant when debugging E0597.. Topics: lifetimes, E0597, scope-invariant.

### Application-First: Compiler Diagnostics & Zero-Copy API Tasks

Use when learners want to start from concrete compiler errors (E0369, E0277, E0117, E0507, E0038, E0106, E0597) and practical API choices (Vec::sort, Parcel::new, Vec<Box<dyn Label>>, ScanLine<'a>) before unpacking the underlying rules.

- [Generic Functions and Type Parameters](chapters/01-generic-functions-and-syntax.md) — Learning why duplicate typed functions are replaced by <T> generic functions and previewing the Module 8 roadmap.. Topics: generics, type-parameters, module-8-roadmap.
- [Exercise 1: Fixing Unbounded Generic Comparison (E0369)](exercises/01-generic-bounds-e0369-drill.md) — Practicing diagnosing E0369 and choosing PartialOrd + Copy bounds for largest<T>.. Topics: E0369, PartialOrd, Copy, drill.
- [Trait Bounds and Compile-Time Checking (E0369, E0277)](chapters/03-trait-bounds-and-e0277.md) — Understanding why unbounded generics trigger E0369, how PartialOrd + Copy fixes largest<T>, and why call sites reject Parcel with E0277.. Topics: trait-bounds, E0369, E0277, PartialOrd, Copy.
- [Generic Structs, Standard Containers, and Type Aliases](chapters/02-generic-structs-and-aliases.md) — Learning generic containers (Shelf<T>), Option<T>/Result<T, E>, and type aliases like ParcelResult<T>.. Topics: generic-structs, option-result, type-alias.
- [Monomorphization and Custom Trait Design (Label)](chapters/04-monomorphization-and-custom-traits.md) — Learning monomorphization basics and declaring/implementing custom traits like Label for Parcel and Pallet.. Topics: monomorphization, custom-traits, Label.
- [Exercise 2: Writing a Custom Trait-Bounded Function (E0277)](exercises/02-trait-bound-e0277-drill.md) — Practicing writing <T: Label> generic functions and predicting E0277 call-site rejections.. Topics: Label, E0277, drill.
- [Default Methods, where Clauses, impl Trait, and the Orphan Rule (E0117)](chapters/05-trait-bounds-impl-trait-and-orphan-rule.md) — Learning default trait methods, multi-bound where clauses, impl Trait syntax, and workspace crate placement under E0117.. Topics: default-methods, where-clause, impl-trait, orphan-rule, E0117.
- [Reference: Core Standard Library Trait Map and Vec::sort (E0277)](reference/01-stdlib-traits-and-sort-e0277.md) — Quick lookup of standard library traits and how to fix E0277 on Vec::sort.. Topics: stdlib-traits, Vec-sort, E0277.
- [Reference: PartialOrd vs. Ord Ordering Guarantees](reference/02-ordering-partialord-vs-ord.md) — Checking the difference between PartialOrd and Ord before adding trait bounds or derives.. Topics: PartialOrd, Ord.
- [Reference: Derived Ord Field Evaluation Order](reference/03-derived-ord-field-order.md) — Verifying how #[derive(Ord)] compares multi-field structs like ShelfSpot and newtypes like TrackingCode.. Topics: Ord, derive, ShelfSpot.
- [Reference: PartialEq, Eq, and Hash Key Rules](reference/04-equality-and-hashing-rules.md) — Checking HashMap key requirements (Eq + Hash) and why f64 cannot implement Eq.. Topics: PartialEq, Eq, Hash, HashMap.
- [Reference: Debug vs. Display and Clone vs. Copy](reference/05-debug-display-clone-copy.md) — Choosing between Debug/Display and Clone/Copy for domain structs and errors.. Topics: Debug, Display, Clone, Copy.
- [Default, Struct Update Syntax, and std::mem::take / replace](chapters/07-default-and-struct-updates.md) — Implementing manual Default, using ..Default::default(), avoiding E0507 via mem::take/replace, and contrasting with builders.. Topics: Default, struct-update, mem-take, E0507, builder-pattern.
- [Standard Library Trait Taxonomy](chapters/06-standard-library-traits.md) — Learning Debug vs Display, Clone vs Copy, PartialEq/Eq/Hash, PartialOrd/Ord, derived field ordering, and Drop.. Topics: Debug, Display, Clone, Copy, Eq, Hash, Ord, Drop.
- [Reference: From and Into Type Conversions](reference/06-from-and-into-conversions.md) — Checking the standard idiom for implementing From so Into is provided automatically.. Topics: From, Into, conversions.
- [Playbook 1: Designing Text Parameters and Constructors (Parcel::new)](playbooks/01-string-api-constructors.md) — Choosing between &str, impl Into<String>, and impl AsRef<str> when writing Rust functions and constructors.. Topics: API-design, Into, AsRef, constructors.
- [Reference: AsRef<T> for Accepting Owned and Borrowed Inputs](reference/07-asref-borrowed-parameters.md) — Looking up how AsRef<str> differs from deref coercion to accept owned and borrowed types.. Topics: AsRef, TrackingCode.
- [Playbook 2: Conditional Zero-Copy Normalization with Cow<'_, str>](playbooks/02-cow-conditional-allocation.md) — Implementing functions that return borrowed slices unchanged or owned Strings only when normalization is required.. Topics: Cow, zero-copy, normalization.
- [Conversions (From/Into), Deref, AsRef, and Cow<'_, str>](chapters/08-conversions-deref-and-cow.md) — Learning From/Into, Deref coercion (and why TrackingCode avoids Deref), AsRef<str>, impl Into<String>, and Cow<'_, str>.. Topics: From, Into, Deref, AsRef, Cow.
- [Playbook 3: Building Mixed Trait-Object Collections (Vec<Box<dyn Label>>)](playbooks/03-heterogeneous-box-dyn-manifest.md) — Storing mixed Parcel and Pallet items in one ordered Vec via Box<dyn Label>.. Topics: Box-dyn, heterogeneous-collections, Label.
- [Reference: Traits, Dynamically Sized Trait Objects (dyn Trait), and E0277](reference/08-trait-objects-and-dst-e0277.md) — Looking up why Vec<Label> and Vec<dyn Label> fail E0277 due to unsized DSTs.. Topics: dyn-Trait, DST, E0277.
- [Reference: Dyn-Compatibility Rules (E0038)](reference/09-dyn-compatibility-and-e0038.md) — Checking why Clone or generic trait methods fail E0038 when used with dyn Trait.. Topics: dyn-compatibility, E0038.
- [Reference: Static Dispatch vs. Dynamic Dispatch Decision Rules](reference/10-static-vs-dynamic-dispatch-rules.md) — Choosing between generics, &dyn Trait, and Box<dyn Trait>.. Topics: dispatch-rules, generics, dyn-Trait.
- [Static Dispatch vs. Dynamic Dispatch (dyn Trait, E0038)](chapters/09-static-vs-dynamic-dispatch.md) — Learning heterogeneous Vec<Box<dyn Label>> collections, fat-pointer vtables, dispatch trade-offs, and E0038 dyn-compatibility.. Topics: dynamic-dispatch, vtable, Box-dyn, E0038, monomorphization.
- [Playbook 4: Structuring High-Volume Zero-Copy Log Inspection](playbooks/04-zero-copy-log-inspection.md) — Deciding between slice-borrowed ScanLine<'a> inspection and owned String records on high-volume logs.. Topics: zero-copy, log-parsing, scanner-log.
- [Exercise 3: Resolving Missing Lifetime Specifier (E0106)](exercises/03-lifetime-e0106-drill.md) — Practicing resolving E0106 on longer_code with explicit 'a lifetime annotations.. Topics: E0106, lifetimes, drill.
- [Exercise 4: Diagnosing Signature-Level E0597 Across Scopes](exercises/04-lifetime-e0597-drill.md) — Practicing diagnosing E0597 when a shorter inner-block input constrains longer_code's output.. Topics: E0597, borrow-checker, drill.
- [Reference: Lifetime Annotations Describe—Never Extend—Validity](reference/11-lifetime-scope-invariant.md) — Checking the core lifetime invariant when debugging E0597.. Topics: lifetimes, E0597, scope-invariant.
- [Explicit Lifetimes, Signature Checking, and Elision Rules](chapters/10-lifetimes-and-elision.md) — Learning E0106, signature-only borrow checking, explicit 'a contracts, E0597 scope rules, and the three elision rules.. Topics: lifetimes, E0106, E0597, elision-rules.
- [Zero-Copy Parsing with ScanLine<'a>](chapters/11-zero-copy-scanline-parsing.md) — Building ScanLine<'a> and parse_scan(line: &str) -> Option<ScanLine<'_>> and resolving loop-local E0597 errors.. Topics: zero-copy, ScanLine, E0597, anonymous-lifetime.
- [Exercise 5: Escaping the &'static str Anti-Pattern](exercises/05-static-anti-pattern-drill.md) — Practicing identifying why &'static str breaks runtime String callers despite passing literal tests.. Topics: static, anti-pattern, drill.
- ['static Lifetimes, Debugging Workflow, and Module 8 Recap](chapters/12-static-lifetimes-and-module8-recap.md) — Distinguishing &'static str from T: 'static, avoiding the 'static anti-pattern, and synthesizing Module 8.. Topics: static-lifetime, lifetime-debugging, module-8-recap.

Curriculum rationale: The thematic path organizes Module 8 into six cohesive type-system pillars: (1) unconstrained generics and monomorphization before trait-bound constraints, (2) custom trait design and crate rules, (3) standard library trait taxonomy bridging From/Into directly into API conversion parameters, (4) Deref, AsRef, Into, and Cow parameter ergonomics, (5) static vs. dynamic dispatch trade-offs and dyn-compatibility, and (6) explicit lifetimes, elision, borrowed structs, and 'static diagnostics. Grouping unconstrained generics (Shelf<T>, Option<T>, type aliases) ahead of E0369/bounds and connecting From/Into directly to Parcel::new(impl Into<String>) reduces context switching while preserving every prerequisite and conflict resolution.

## Additional material

- No additional indexed files.
- Solutions and answer-bearing rubrics are kept separate; open them only after an attempt or explicit request.

## Scope and limits

- Practice capability ceiling is medium: the source course demonstrates reproducible compiler errors and points to external Rustlings/The Rust Programming Language rather than providing standalone interactive exercises or graded rubrics; authored drills and the 10-point rubric are explicitly marked as inferred.
- Monomorphization binary-size bloat vs. dynamic-dispatch vtable/Box overhead in tight loops requires benchmarking on the target workload rather than relying on a fixed rule.
- Retaining owned ScanLine counterparts across threads (requiring T: 'static) is introduced conceptually in Module 8 and implemented in Module 10 outside this Skill's slice.
- Source coverage status: **complete**.
- This Skill contains synthesized teaching material, not raw video, full subtitles, or the local workspace.
- See [source-map.md](source-map.md) for full topic coverage, [sources.md](sources.md) for source status, `provenance.json` for claim links, and `build-manifest.json` for build metadata.
