---
name: "rust-unsafe-ffi-and-macros"
description: "Use unsafe's five extra operations without Undefined Behavior, detect UB with Miri, wrap C libraries behind safe Rust APIs (unsafe extern \"C\", build.rs, #[repr(C)], CString/CStr, bindgen), write hygienic macro_rules! macros, and understand rustc's tokens-to-MIR-to-LLVM compilation pipeline."
---
<!-- video-to-skill:course-skill:v2 -->
# Unsafe Rust, Safe C FFI Wrappers, Macros, and Compiler Pipeline

Covers Module 12 (52 semantic units) of the Rust course: unsafe boundaries and Miri UB detection, wrapping libcxb_label behind parcels-printer for parcels-cli, hygienic macro_rules! macros (label!, field_line!, id_type!), and rustc's tokens-to-LLVM compilation pipeline and zero-cost abstractions. Excludes custom procedural macro crate implementation, internal C source code of libcxb_label, and exhaustive UB proof beyond tested Miri paths.

## How to use this skill

Act as a grounded teacher and practitioner for this course. Match the user's goal automatically (learning, practice, application, or quick lookup) instead of making them pick a mode. Load only the smallest relevant file and stay honest about what the source actually covers.

Artifacts are written in English. Respond in the user's language unless they ask otherwise.

## Empty invocation

When invoked with no specific request, load no supporting file, inspect no project, run no command, and create no file. Reply with this welcome and wait:

> Welcome to Unsafe Rust, Safe C FFI Wrappers, Macros, and Compiler Pipeline (Rust 2024). Tell me where you want to start: learn the four themes, apply the FFI/unsafe playbook, practice with drills, or jump to quick reference rules.

Keep the welcome brief and offer `start`. You may mention 2–3 core topics from this page if helpful, but do not open other files or dump a full syllabus.

## Initial context

Once the user starts, ask only the missing questions below (at most three in one turn; short answers are enough):

- Walk me through what unsafe allows vs. still checks, and how Miri catches UB.
- How do I wrap a C library safely in a dedicated crate using unsafe extern "C", CString/CStr, and build.rs?
- When should I use macro_rules! vs. a regular function, and where does rustc run borrow checking?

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
- rust-workspaces-cli-and-testing
- rust-generics-traits-and-lifetimes

## Core principles

- unsafe does not disable borrow checking or type checking; it only unlocks five specific operations, so safe wrappers must enforce invariants and document // SAFETY:. _Evidence: [RUST Full Course in 4 Hours [FREE] 03:53:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14020); high confidence; `claim-skill-unsafe-checks`._
- Violating invariants in unsafe causes Undefined Behavior that can pass tests yet miscompile in --release; test pure-Rust unsafe paths with cargo +nightly miri test. _Evidence: [RUST Full Course in 4 Hours [FREE] 03:55:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14113); high confidence; `claim-skill-ub-miri`._
- Isolate all unsafe C FFI bindings (unsafe extern "C", std::ffi, CString/CStr, build.rs) inside one dedicated crate (parcels-printer) so consumers (parcels-cli) stay 100% safe. _Evidence: [RUST Full Course in 4 Hours [FREE] 03:57:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14273); high confidence; `claim-skill-ffi-isolation`._
- Preserve allocator symmetry across FFI: copy C-owned strings into Rust Strings via CStr::from_ptr before freeing the C pointer once with the C library's free function. _Evidence: [RUST Full Course in 4 Hours [FREE] 04:00:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14426); high confidence; `claim-skill-allocator-symmetry`._
- macro_rules! is hygienic and operates on tokens (enabling variadics, ident, and ty), but prefer regular functions for fixed typed arguments to keep compiler errors clear. _Evidence: [RUST Full Course in 4 Hours [FREE] 04:04:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14685); high confidence; `claim-skill-macros-vs-fn`._
- rustc lowers source through tokens -> AST (macro expansion) -> HIR (type check) -> MIR (borrow check) -> LLVM IR (monomorphization & codegen), trading compile time and size for zero runtime overhead. _Evidence: [RUST Full Course in 4 Hours [FREE] 04:06:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=14787); high confidence; `claim-skill-rustc-pipeline`._

## Capability profile

- Learn: **strong**
- Practice: **medium**
- Apply: **strong**
- Reference: **strong**
- Rationale: Preserves Analyze capability ceilings: strong conceptual, FFI implementation, and reference coverage across all 52 Module 12 units (unsafe/Miri, parcels-printer C FFI, hygienic macro_rules!, and rustc pipeline), with medium practice ceiling because standalone drills and rubrics are generator-inferred from course error walkthroughs and Miri tests.

## Learning paths

### Thematic: Sound Unsafe Boundaries, Safe C FFI, Token Macros, and Compiler Pipeline **Recommended**

Recommended default for learners who want clear conceptual boundaries: master unsafe invariants and Miri before wrapping C FFI, connect token lexing directly to macro_rules!, and close with rustc lowering and zero-cost trade-offs.

- [Unsafe Rust, Raw Pointers, Undefined Behavior, and Miri](references/01-unsafe-and-miri.md) — Read first when learning what unsafe unlocks and still checks, raw pointers, UB, safe wrappers with // SAFETY: comments, Rust 2024 rules, and Miri testing.. Topics: unsafe, raw pointers, undefined behavior, SAFETY comments, static mut, Miri.
- [Wrapping C Libraries Behind Safe Rust APIs (parcels-printer)](references/02-safe-c-ffi-wrappers.md) — Read when wrapping a C library in a dedicated crate using unsafe extern "C", std::ffi, #[repr(C)], CString/CStr, allocator symmetry, and build.rs.. Topics: FFI, unsafe extern C, std::ffi, CString, CStr, build.rs, bindgen.
- [Token-Level Lexing and Hygienic macro_rules! Macros](references/03-macros-and-tokens.md) — Read when authoring multi-arm macro_rules! macros, using expr/ident/ty fragment specifiers, debugging with cargo expand, or deciding between functions and macros.. Topics: tokens, macro_rules!, compile_error!, hygiene, ident, ty, cargo expand.
- [The rustc Compilation Pipeline and Zero-Cost Abstractions](references/04-rustc-pipeline-and-zero-cost.md) — Read when tracing AST, HIR, MIR, LLVM IR, and linking, understanding monomorphization and cargo check speed, or evaluating zero-cost abstraction trade-offs.. Topics: AST, HIR, MIR, LLVM IR, monomorphization, cargo check, zero-cost abstractions.
- [Operational Playbook: Safe unsafe, C FFI Wrapping, Macros, and Verification](references/05-apply-playbook.md) — Invoke when implementing or auditing a C FFI wrapper crate, unsafe block, or macro_rules! utility and running cargo check, cargo expand, and Miri.. Topics: operational playbook, validation, Miri, FFI recovery, build.rs.
- [Practice Drills & Capstone (Prompts, Criteria, and Hints)](references/06-practice-drills.md) — Use when practicing unsafe audits, C FFI debugging, macro_rules! authoring, compiler stage diagnostics, or the parcels-printer capstone before viewing solutions.. Topics: practice drills, capstone, hints, success criteria.
- [Quick Reference & Decision Rules](references/08-quick-reference-and-decisions.md) — Load for rapid lookup of unsafe's five operations, Rust 2024 rules, std::ffi/CString/CStr tables, macro fragment specifiers, rustc stages, and decision rules.. Topics: quick reference, decision rules, Rust 2024, FFI table, rustc stages.

### Source-Faithful: Module 12 Lecture Progression

Use when following the exact chronological progression of Module 12 from the label-printer motivating problem through unsafe Rust, C FFI, declarative macros, the rustc pipeline, and the closing three-part recap.

- [Source-Faithful Track: Module 12 Lecture Progression](references/09-source-faithful-track.md) — Load only when following the alternative source-faithful chronological lecture progression (Intro -> Lecture 60 -> Lecture 61 -> Lecture 62 -> Lecture 63 -> Recap) instead of the default thematic track.. Topics: source-faithful, Module 12, lecture sequence, unsafe, FFI, macros, rustc.
- [Operational Playbook: Safe unsafe, C FFI Wrapping, Macros, and Verification](references/05-apply-playbook.md) — Invoke when implementing or auditing a C FFI wrapper crate, unsafe block, or macro_rules! utility and running cargo check, cargo expand, and Miri.. Topics: operational playbook, validation, Miri, FFI recovery, build.rs.
- [Practice Drills & Capstone (Prompts, Criteria, and Hints)](references/06-practice-drills.md) — Use when practicing unsafe audits, C FFI debugging, macro_rules! authoring, compiler stage diagnostics, or the parcels-printer capstone before viewing solutions.. Topics: practice drills, capstone, hints, success criteria.
- [Quick Reference & Decision Rules](references/08-quick-reference-and-decisions.md) — Load for rapid lookup of unsafe's five operations, Rust 2024 rules, std::ffi/CString/CStr tables, macro fragment specifiers, rustc stages, and decision rules.. Topics: quick reference, decision rules, Rust 2024, FFI table, rustc stages.

### Application-First: Build the Safe C FFI Crate and Macros Before Deep-Diving Safety and Compiler Internals

Use when experienced Rust developers want to ship the parcels-printer C FFI wrapper and CLI integration first, then audit the underlying unsafe/UB/Miri rules, author label!/id_type! macros, and examine rustc internals.

- [Application-First Workshop Track: Ship C FFI & Macros First](references/10-application-first-track.md) — Load only when following the alternative application-first workshop order: ship parcels-printer C FFI and parcels-cli integration first, then audit unsafe/Miri, macros, and rustc internals.. Topics: application-first, workshop, parcels-printer, FFI, macros, unsafe, rustc.
- [Operational Playbook: Safe unsafe, C FFI Wrapping, Macros, and Verification](references/05-apply-playbook.md) — Invoke when implementing or auditing a C FFI wrapper crate, unsafe block, or macro_rules! utility and running cargo check, cargo expand, and Miri.. Topics: operational playbook, validation, Miri, FFI recovery, build.rs.
- [Practice Drills & Capstone (Prompts, Criteria, and Hints)](references/06-practice-drills.md) — Use when practicing unsafe audits, C FFI debugging, macro_rules! authoring, compiler stage diagnostics, or the parcels-printer capstone before viewing solutions.. Topics: practice drills, capstone, hints, success criteria.
- [Quick Reference & Decision Rules](references/08-quick-reference-and-decisions.md) — Load for rapid lookup of unsafe's five operations, Rust 2024 rules, std::ffi/CString/CStr tables, macro fragment specifiers, rustc stages, and decision rules.. Topics: quick reference, decision rules, Rust 2024, FFI table, rustc stages.

Curriculum rationale: Organizes the 52 units into four cohesive systems-programming themes with inline synthesis checkpoints: first establishing unsafe's five operations, raw pointers, UB, safe wrappers, and Miri verification; next isolating C FFI (unsafe extern "C", CString/CStr, allocator symmetry, build.rs) inside a dedicated safe crate; then introducing token-level lexing directly alongside hygienic macro_rules! patterns before functions vs. macros guidance; and finally tracing AST/HIR/MIR/LLVM lowering, monomorphization, build iteration, and zero-cost abstraction trade-offs.

## Additional material

- No additional indexed files.
- Solutions and answer-bearing rubrics are kept separate; open them only after an attempt or explicit request.

## Scope and limits

- Miri (cargo +nightly miri test) interprets only tested pure-Rust execution paths; it catches UB on covered branches but cannot prove the absence of UB everywhere or interpret prebuilt C binaries.
- Zero-cost abstractions shift cost to compile time and binary size, run slower in unoptimized debug builds, and depend on release optimizer behavior—measure critical paths rather than assuming.
- Custom procedural macro crate authoring is out of scope beyond recognizing derive/attribute macros and knowing they require a separate crate.
- The vendor C library (libcxb_label / cxb_label.h) is treated as an opaque prebuilt archive; only its header signatures and ownership contract are covered.
- Course practice ceiling is medium: standalone drills, progressive hints, and scored rubrics are generator-authored inferences labeled explicitly and grounded in course diagnostics.
- Source coverage status: **complete**.
- This Skill contains synthesized teaching material, not raw video, full subtitles, or the local workspace.
- See [source-map.md](source-map.md) for full topic coverage, [sources.md](sources.md) for source status, `provenance.json` for claim links, and `build-manifest.json` for build metadata.
