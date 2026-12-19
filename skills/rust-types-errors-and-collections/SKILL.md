---
name: "rust-types-errors-and-collections"
description: "Model domains with structs, impl methods, #[derive], enums, and validated newtypes; handle absence and failures using Option, Result, ?, From, thiserror, and anyhow; and process in-memory data with Vec, HashMap, specialized collections, closures, and iterators."
---
<!-- video-to-skill:course-skill:v2 -->
# Rust Structs, Enums, Error Handling, Collections, and Iterators

Covers Modules 4-6 of the CXB Parcels Rust course (149 semantic units): modeling domains with structs, impl methods, #[derive], enums, pattern matching, validated newtypes, and state machines; handling absence and failures with Option, Result, ?, From, ParcelError, thiserror, and anyhow; and processing in-memory data with Vec, HashMap, BTreeMap, HashSet, VecDeque, closures, and lazy iterators.

## How to use this skill

Act as a grounded teacher and practitioner for this course. Match the user's goal automatically (learning, practice, application, or quick lookup) instead of making them pick a mode. Load only the smallest relevant file and stay honest about what the source actually covers.

Artifacts are written in English. Respond in the user's language unless they ask otherwise.

## Empty invocation

When invoked with no specific request, load no supporting file, inspect no project, run no command, and create no file. Reply with this welcome and wait:

> I can teach, practice, apply, or give quick references for Rust structs, enums, Option/Result/?, errors, collections, closures, and iterators. Say 'start' to follow the recommended path, or tell me what you want to work on.

Keep the welcome brief and offer `start`. You may mention 2–3 core topics from this page if helpful, but do not open other files or dump a full syllabus.

## Initial context

Once the user starts, ask only the missing questions below (at most three in one turn; short answers are enough):

- Are you following the default Thematic path, Source-Faithful lecture order, or Application-First playbooks?
- Which Rust compiler error or topic are you working on right now (structs/enums, Option/Result/?, or collections/iterators)?
- Would you prefer conceptual lessons, hands-on inferred drills, or ready-to-apply playbooks?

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

## Core principles

- Make illegal domain states unrepresentable by attaching variant-specific fields inside enums and wrapping primitive strings in module-private newtypes parsed once at the boundary. _Evidence: [RUST Full Course in 4 Hours [FREE] 01:19:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4759); high confidence; `claim-skill-principle-unrepresentable`._
- Use match exhaustively without a catch-all _ arm on enums you own so cargo check flags every update site with E0004, reserving _ for multi-pair tables where all unlisted pairs share one outcome. _Evidence: [RUST Full Course in 4 Hours [FREE] 01:22:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=4956); high confidence; `claim-skill-principle-exhaustive-match`._
- Eliminate null and sentinel traps with Option<T>, return Result<T, E> with ? and structured ParcelError enums for expected failures, and reserve panic! for internal invariant bugs. _Evidence: [RUST Full Course in 4 Hours [FREE] 01:31:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=5483); high confidence; `claim-skill-principle-option-result-errors`._
- Select Vec, HashMap, BTreeMap, HashSet, or VecDeque by access pattern and process data with closures and lazy iterator chains that avoid intermediate allocations. _Evidence: [RUST Full Course in 4 Hours [FREE] 01:53:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=6802); high confidence; `claim-skill-principle-collections-iterators`._

## Capability profile

- Learn: **strong**
- Practice: **medium**
- Apply: **strong**
- Reference: **strong**
- Rationale: Modules 4-6 provide complete conceptual explanations, memory diagrams, compiler error walkthroughs, ready-to-apply CXB Parcels code, and dense syntax/trait/collection lookups (strong learn, apply, reference). Practice is capped at medium because the source demonstrates reproducible compiler errors without standalone graded exercises or an automated test harness; drills and rubrics are explicitly labeled as inferred adaptations.

## Learning paths

### Thematic: Type Modeling, Error Boundaries, and Data Pipelines **Recommended**

Recommended default for most learners and reference skill synthesis: clusters related type-safety, error-handling, boundary-validation, collection, and iterator concepts so Result and pattern matching precede validated newtype constructors and state transitions.

- [Learning Path: Rust Structs, Enums, Error Handling, Collections, and Iterators](learning-path.md) — When starting the Skill, choosing between Thematic, Source-Faithful, or Application-First paths, or locating a topic across Modules 4-6.. Topics: curriculum, roadmap, modules-4-6.
- [Structs, Methods, #[derive], and Enums](learn/structs-and-enums.md) — When learning how to model Parcel structs, impl receiver modes (&self, &mut self, self), #[derive(Debug, Clone, PartialEq)], and ParcelStatus enums with variant data.. Topics: struct, impl, derive, enum, memory-layout.
- [Pattern Matching and Control Flow (match, if let, let else)](learn/pattern-matching-control-flow.md) — When learning exhaustive match, or-patterns, destructuring on references, E0004 safety, guards, @ bindings, if let, and let else.. Topics: match, pattern-matching, E0004, if-let, let-else.
- [Option<T> and Result<T, E> Fundamentals](learn/option-and-result-fundamentals.md) — When replacing sentinels and null with Option<T>, understanding Option<&T> zero-cost representation, and introducing Result<T, E>.. Topics: Option, Result, E0369, null-pointer-optimization.
- [Error Propagation (?) and Custom Error Enums (ParcelError)](learn/error-propagation-and-custom-errors.md) — When deciding between panic! and Result, propagating errors with ?, implementing Display/Error/From on ParcelError, or choosing thiserror vs anyhow.. Topics: question-mark, ParcelError, Display, From, thiserror, anyhow.
- [Newtypes and Boundary Validation (TrackingCode)](learn/newtypes-and-boundary-validation.md) — When wrapping primitive Strings in module-private tuple struct newtypes validated once at the boundary via parse().. Topics: newtype, TrackingCode, E0308, E0603, boundary-validation.
- [State Machine Transitions (Parcel::advance_to)](learn/state-machine-transitions.md) — When encapsulating state fields inside a module and enforcing valid state transitions with a (&self.status, &next) match table.. Topics: state-machine, encapsulation, advance_to.
- [Module 4 Type-Safety Recap](learn/module4-type-safety-recap.md) — When reviewing how Module 4 structs, impl methods, ParcelStatus enums, pattern matching, and TrackingCode fit together.. Topics: recap, module-4.
- [Collections: Vec, HashMap, BTreeMap, HashSet, and VecDeque](learn/collections-vec-maps-and-queues.md) — When choosing between Vec, HashMap, BTreeMap, HashSet, and VecDeque, handling safe indexing, and deriving Eq+Hash keys.. Topics: Vec, HashMap, BTreeMap, HashSet, VecDeque, E0599.
- [Module 6 Collections Checkpoint](learn/module6-collections-recap.md) — When reviewing the roles and trade-offs of Vec, HashMap, BTreeMap, HashSet, and VecDeque.. Topics: recap, collections.
- [Closures and Capture Modes (Fn, FnMut, FnOnce, move)](learn/closures-and-capture-modes.md) — When writing closures, sorting with sort_by_key, or diagnosing Fn/FnMut/FnOnce capture errors (E0382) and move semantics.. Topics: closures, Fn, FnMut, FnOnce, move, E0382.
- [Iterators and Lazy Pipelines](learn/iterators-and-pipelines.md) — When building lazy iterator pipelines (filter, map, sum, collect, enumerate, zip, fold, find, any/all, chain, flat_map) or debugging with dbg!/inspect.. Topics: iterators, laziness, collect, turbofish, debugging.
- [Apply Playbook: Depot Domain Models](apply/depot-domain-models.md) — When implementing Parcel, ParcelStatus, impl methods, and pattern-matched status formatting directly in a Rust codebase.. Topics: apply, Parcel, ParcelStatus, match.
- [Apply Playbook: Validated Boundaries and Structured Errors](apply/error-boundaries.md) — When implementing TrackingCode::parse, Parcel::advance_to, Option handling, ?, and ParcelError with Display/Error/From.. Topics: apply, TrackingCode, ParcelError, question-mark.
- [Apply Playbook: Collections, Closures, and Reporting Pipelines](apply/collections-and-pipelines.md) — When wiring Vec, HashMap, BTreeMap, HashSet, VecDeque, closure sorting, and iterator reporting pipelines.. Topics: apply, collections, iterators, reports.
- [Practice Drills: Type Modeling (struct and enum)](practice/type-modeling-drills.md) — When practicing converting loose tuples into Parcel structs, mutability bindings, and ParcelStatus enums.. Topics: practice, struct, enum.
- [Practice Drills: Collections and Closure Sorting](practice/collections-sorting-drills.md) — When practicing safe Vec::get indexing, HashMap key trait bounds (E0599), and closure sorting with Vec::sort_by_key.. Topics: practice, Vec, HashMap, sort_by_key.
- [Practice Drills: Error Boundaries, State Transitions, and Lazy Iterators](practice/errors-and-iterators-drills.md) — When practicing E0004 exhaustiveness, TrackingCode::parse, Option::unwrap_or, Parcel::advance_to, ?, From, and Result batch collect.. Topics: practice, errors, state-machine, iterators.
- [Quick Reference Cheatsheet: Types, Errors, Collections, and Iterators](cheatsheet.md) — When looking up syntax, compiler error codes (E0277, E0308, E0603, E0004, E0369, E0599, E0382), receiver modes, or collection/iterator tables.. Topics: cheatsheet, compiler-errors, syntax.
- [Decision Rules and Idiomatic Patterns](patterns.md) — When deciding between enum vs String/bool, match vs if let/let else, _ arm vs pair table, panic! vs Result, thiserror vs anyhow, or iterator vs for loop.. Topics: decision-rules, architecture, trade-offs.
- [Glossary: Rust Structs, Enums, Errors, Collections, and Iterators](glossary.md) — When checking concise definitions for Rust terms across Modules 4-6.. Topics: glossary, definitions.

### Source-Faithful: Modules 4-6 Lecture Chronology

Choose when following the video course lecture by lecture (Modules 4-6) and preserving the instructor's original motivating questions, deferred previews, and module recaps.

- [Learning Path: Rust Structs, Enums, Error Handling, Collections, and Iterators](learning-path.md) — When starting the Skill, choosing between Thematic, Source-Faithful, or Application-First paths, or locating a topic across Modules 4-6.. Topics: curriculum, roadmap, modules-4-6.
- [Structs, Methods, #[derive], and Enums](learn/structs-and-enums.md) — When learning how to model Parcel structs, impl receiver modes (&self, &mut self, self), #[derive(Debug, Clone, PartialEq)], and ParcelStatus enums with variant data.. Topics: struct, impl, derive, enum, memory-layout.
- [Pattern Matching and Control Flow (match, if let, let else)](learn/pattern-matching-control-flow.md) — When learning exhaustive match, or-patterns, destructuring on references, E0004 safety, guards, @ bindings, if let, and let else.. Topics: match, pattern-matching, E0004, if-let, let-else.
- [Newtypes and Boundary Validation (TrackingCode)](learn/newtypes-and-boundary-validation.md) — When wrapping primitive Strings in module-private tuple struct newtypes validated once at the boundary via parse().. Topics: newtype, TrackingCode, E0308, E0603, boundary-validation.
- [Module 4 Type-Safety Recap](learn/module4-type-safety-recap.md) — When reviewing how Module 4 structs, impl methods, ParcelStatus enums, pattern matching, and TrackingCode fit together.. Topics: recap, module-4.
- [Option<T> and Result<T, E> Fundamentals](learn/option-and-result-fundamentals.md) — When replacing sentinels and null with Option<T>, understanding Option<&T> zero-cost representation, and introducing Result<T, E>.. Topics: Option, Result, E0369, null-pointer-optimization.
- [State Machine Transitions (Parcel::advance_to)](learn/state-machine-transitions.md) — When encapsulating state fields inside a module and enforcing valid state transitions with a (&self.status, &next) match table.. Topics: state-machine, encapsulation, advance_to.
- [Error Propagation (?) and Custom Error Enums (ParcelError)](learn/error-propagation-and-custom-errors.md) — When deciding between panic! and Result, propagating errors with ?, implementing Display/Error/From on ParcelError, or choosing thiserror vs anyhow.. Topics: question-mark, ParcelError, Display, From, thiserror, anyhow.
- [Collections: Vec, HashMap, BTreeMap, HashSet, and VecDeque](learn/collections-vec-maps-and-queues.md) — When choosing between Vec, HashMap, BTreeMap, HashSet, and VecDeque, handling safe indexing, and deriving Eq+Hash keys.. Topics: Vec, HashMap, BTreeMap, HashSet, VecDeque, E0599.
- [Practice Drills: Collections and Closure Sorting](practice/collections-sorting-drills.md) — When practicing safe Vec::get indexing, HashMap key trait bounds (E0599), and closure sorting with Vec::sort_by_key.. Topics: practice, Vec, HashMap, sort_by_key.
- [Closures and Capture Modes (Fn, FnMut, FnOnce, move)](learn/closures-and-capture-modes.md) — When writing closures, sorting with sort_by_key, or diagnosing Fn/FnMut/FnOnce capture errors (E0382) and move semantics.. Topics: closures, Fn, FnMut, FnOnce, move, E0382.
- [Iterators and Lazy Pipelines](learn/iterators-and-pipelines.md) — When building lazy iterator pipelines (filter, map, sum, collect, enumerate, zip, fold, find, any/all, chain, flat_map) or debugging with dbg!/inspect.. Topics: iterators, laziness, collect, turbofish, debugging.
- [Module 6 Collections Checkpoint](learn/module6-collections-recap.md) — When reviewing the roles and trade-offs of Vec, HashMap, BTreeMap, HashSet, and VecDeque.. Topics: recap, collections.
- [Apply Playbook: Depot Domain Models](apply/depot-domain-models.md) — When implementing Parcel, ParcelStatus, impl methods, and pattern-matched status formatting directly in a Rust codebase.. Topics: apply, Parcel, ParcelStatus, match.
- [Apply Playbook: Validated Boundaries and Structured Errors](apply/error-boundaries.md) — When implementing TrackingCode::parse, Parcel::advance_to, Option handling, ?, and ParcelError with Display/Error/From.. Topics: apply, TrackingCode, ParcelError, question-mark.
- [Apply Playbook: Collections, Closures, and Reporting Pipelines](apply/collections-and-pipelines.md) — When wiring Vec, HashMap, BTreeMap, HashSet, VecDeque, closure sorting, and iterator reporting pipelines.. Topics: apply, collections, iterators, reports.
- [Practice Drills: Type Modeling (struct and enum)](practice/type-modeling-drills.md) — When practicing converting loose tuples into Parcel structs, mutability bindings, and ParcelStatus enums.. Topics: practice, struct, enum.
- [Practice Drills: Error Boundaries, State Transitions, and Lazy Iterators](practice/errors-and-iterators-drills.md) — When practicing E0004 exhaustiveness, TrackingCode::parse, Option::unwrap_or, Parcel::advance_to, ?, From, and Result batch collect.. Topics: practice, errors, state-machine, iterators.
- [Quick Reference Cheatsheet: Types, Errors, Collections, and Iterators](cheatsheet.md) — When looking up syntax, compiler error codes (E0277, E0308, E0603, E0004, E0369, E0599, E0382), receiver modes, or collection/iterator tables.. Topics: cheatsheet, compiler-errors, syntax.
- [Decision Rules and Idiomatic Patterns](patterns.md) — When deciding between enum vs String/bool, match vs if let/let else, _ arm vs pair table, panic! vs Result, thiserror vs anyhow, or iterator vs for loop.. Topics: decision-rules, architecture, trade-offs.
- [Glossary: Rust Structs, Enums, Errors, Collections, and Iterators](glossary.md) — When checking concise definitions for Rust terms across Modules 4-6.. Topics: glossary, definitions.

### Application-First: Build CXB Parcels Features Then Unpack Mechanics

Choose when learners prefer building working parcel-depot features first—modeling parcels, validating inputs with Result/?, and running collection reports—before diving into memory layout, borrow-checker capture rules, and compiler diagnostics.

- [Learning Path: Rust Structs, Enums, Error Handling, Collections, and Iterators](learning-path.md) — When starting the Skill, choosing between Thematic, Source-Faithful, or Application-First paths, or locating a topic across Modules 4-6.. Topics: curriculum, roadmap, modules-4-6.
- [Apply Playbook: Depot Domain Models](apply/depot-domain-models.md) — When implementing Parcel, ParcelStatus, impl methods, and pattern-matched status formatting directly in a Rust codebase.. Topics: apply, Parcel, ParcelStatus, match.
- [Practice Drills: Type Modeling (struct and enum)](practice/type-modeling-drills.md) — When practicing converting loose tuples into Parcel structs, mutability bindings, and ParcelStatus enums.. Topics: practice, struct, enum.
- [Structs, Methods, #[derive], and Enums](learn/structs-and-enums.md) — When learning how to model Parcel structs, impl receiver modes (&self, &mut self, self), #[derive(Debug, Clone, PartialEq)], and ParcelStatus enums with variant data.. Topics: struct, impl, derive, enum, memory-layout.
- [Pattern Matching and Control Flow (match, if let, let else)](learn/pattern-matching-control-flow.md) — When learning exhaustive match, or-patterns, destructuring on references, E0004 safety, guards, @ bindings, if let, and let else.. Topics: match, pattern-matching, E0004, if-let, let-else.
- [Apply Playbook: Validated Boundaries and Structured Errors](apply/error-boundaries.md) — When implementing TrackingCode::parse, Parcel::advance_to, Option handling, ?, and ParcelError with Display/Error/From.. Topics: apply, TrackingCode, ParcelError, question-mark.
- [Newtypes and Boundary Validation (TrackingCode)](learn/newtypes-and-boundary-validation.md) — When wrapping primitive Strings in module-private tuple struct newtypes validated once at the boundary via parse().. Topics: newtype, TrackingCode, E0308, E0603, boundary-validation.
- [Module 4 Type-Safety Recap](learn/module4-type-safety-recap.md) — When reviewing how Module 4 structs, impl methods, ParcelStatus enums, pattern matching, and TrackingCode fit together.. Topics: recap, module-4.
- [Option<T> and Result<T, E> Fundamentals](learn/option-and-result-fundamentals.md) — When replacing sentinels and null with Option<T>, understanding Option<&T> zero-cost representation, and introducing Result<T, E>.. Topics: Option, Result, E0369, null-pointer-optimization.
- [State Machine Transitions (Parcel::advance_to)](learn/state-machine-transitions.md) — When encapsulating state fields inside a module and enforcing valid state transitions with a (&self.status, &next) match table.. Topics: state-machine, encapsulation, advance_to.
- [Error Propagation (?) and Custom Error Enums (ParcelError)](learn/error-propagation-and-custom-errors.md) — When deciding between panic! and Result, propagating errors with ?, implementing Display/Error/From on ParcelError, or choosing thiserror vs anyhow.. Topics: question-mark, ParcelError, Display, From, thiserror, anyhow.
- [Apply Playbook: Collections, Closures, and Reporting Pipelines](apply/collections-and-pipelines.md) — When wiring Vec, HashMap, BTreeMap, HashSet, VecDeque, closure sorting, and iterator reporting pipelines.. Topics: apply, collections, iterators, reports.
- [Collections: Vec, HashMap, BTreeMap, HashSet, and VecDeque](learn/collections-vec-maps-and-queues.md) — When choosing between Vec, HashMap, BTreeMap, HashSet, and VecDeque, handling safe indexing, and deriving Eq+Hash keys.. Topics: Vec, HashMap, BTreeMap, HashSet, VecDeque, E0599.
- [Closures and Capture Modes (Fn, FnMut, FnOnce, move)](learn/closures-and-capture-modes.md) — When writing closures, sorting with sort_by_key, or diagnosing Fn/FnMut/FnOnce capture errors (E0382) and move semantics.. Topics: closures, Fn, FnMut, FnOnce, move, E0382.
- [Iterators and Lazy Pipelines](learn/iterators-and-pipelines.md) — When building lazy iterator pipelines (filter, map, sum, collect, enumerate, zip, fold, find, any/all, chain, flat_map) or debugging with dbg!/inspect.. Topics: iterators, laziness, collect, turbofish, debugging.
- [Module 6 Collections Checkpoint](learn/module6-collections-recap.md) — When reviewing the roles and trade-offs of Vec, HashMap, BTreeMap, HashSet, and VecDeque.. Topics: recap, collections.
- [Practice Drills: Collections and Closure Sorting](practice/collections-sorting-drills.md) — When practicing safe Vec::get indexing, HashMap key trait bounds (E0599), and closure sorting with Vec::sort_by_key.. Topics: practice, Vec, HashMap, sort_by_key.
- [Practice Drills: Error Boundaries, State Transitions, and Lazy Iterators](practice/errors-and-iterators-drills.md) — When practicing E0004 exhaustiveness, TrackingCode::parse, Option::unwrap_or, Parcel::advance_to, ?, From, and Result batch collect.. Topics: practice, errors, state-machine, iterators.
- [Quick Reference Cheatsheet: Types, Errors, Collections, and Iterators](cheatsheet.md) — When looking up syntax, compiler error codes (E0277, E0308, E0603, E0004, E0369, E0599, E0382), receiver modes, or collection/iterator tables.. Topics: cheatsheet, compiler-errors, syntax.
- [Decision Rules and Idiomatic Patterns](patterns.md) — When deciding between enum vs String/bool, match vs if let/let else, _ arm vs pair table, panic! vs Result, thiserror vs anyhow, or iterator vs for loop.. Topics: decision-rules, architecture, trade-offs.
- [Glossary: Rust Structs, Enums, Errors, Collections, and Iterators](glossary.md) — When checking concise definitions for Rust terms across Modules 4-6.. Topics: glossary, definitions.

Curriculum rationale: Grouping Modules 4-6 into six conceptual themes eliminates forward-reference friction in the source lectures while preserving every prerequisite: learners first master structs, enums, and exhaustive pattern matching, then learn Option, Result, ?, and structured errors before applying them to validated newtype boundaries (TrackingCode::parse) and state machines (Parcel::advance_to), and finally scale from individual parcels to collections, closures, and lazy iterator pipelines.

## Additional material

- No additional indexed files.
- Solutions and answer-bearing rubrics are kept separate; open them only after an attempt or explicit request.

## Scope and limits

- Practice drills, progressive hints, and scored rubrics are inferred adaptations grounded in course compiler diagnostics; no standalone graded capstone or automated test suite exists in the source.
- Modules 1-3 (ownership, borrowing, UTF-8 slices) and Modules 7-13 (Cargo workspaces, traits, lifetimes, concurrency, async, FFI, deployment) are covered in sibling Skills.
- Illustrative parcel weight price bands vary slightly across early slide decks (e.g., 450/790/1490/2900 cents in Module 4) while teaching identical Rust match semantics.
- Source coverage status: **complete**.
- This Skill contains synthesized teaching material, not raw video, full subtitles, or the local workspace.
- See [source-map.md](source-map.md) for full topic coverage, [sources.md](sources.md) for source status, `provenance.json` for claim links, and `build-manifest.json` for build metadata.
