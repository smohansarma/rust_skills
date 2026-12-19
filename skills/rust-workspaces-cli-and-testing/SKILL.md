---
name: "rust-workspaces-cli-and-testing"
description: "Structure multi-crate Cargo workspaces with file-backed modules, pub/pub(crate) privacy, crates.io dependencies, feature flags, and SemVer; implement buffered/atomic JSON file persistence and clap CLIs; and enforce quality with unit/integration/doc tests, rustfmt, clippy, and CI gates."
---
<!-- video-to-skill:course-skill:v2 -->
# Cargo Workspaces, File I/O, Clap CLIs, Testing, and Tooling

Covers Modules 7 and 9 of the CXB Parcels Rust course: file-backed modules, pub/pub(crate) visibility, Cargo workspaces, crates.io SemVer and vetting, std::fs and TryFrom-validated JSON persistence with atomic saves, declarative clap CLIs and scangrep, and unit/integration/doc tests, rustfmt, Clippy, cargo doc, and CI gates.

## How to use this skill

Act as a grounded teacher and practitioner for this course. Match the user's goal automatically (learning, practice, application, or quick lookup) instead of making them pick a mode. Load only the smallest relevant file and stay honest about what the source actually covers.

Artifacts are written in English. Respond in the user's language unless they ask otherwise.

## Empty invocation

When invoked with no specific request, load no supporting file, inspect no project, run no command, and create no file. Reply with this welcome and wait:

> Welcome to Cargo Workspaces, File I/O, Clap CLIs, Testing, and Tooling. Say `start` to begin, or tell me whether you want to learn a chapter, practice with exercises, apply the playbook, or look up a quick rule.

Keep the welcome brief and offer `start`. You may mention 2–3 core topics from this page if helpful, but do not open other files or dump a full syllabus.

## Initial context

Once the user starts, ask only the missing questions below (at most three in one turn; short answers are enough):

- Which part are you working on right now: Cargo workspaces & visibility, crates.io & SemVer, validated JSON persistence, clap CLIs, or testing & CI gates?
- Do you want a guided chapter walkthrough, a hands-on practice prompt, or a quick lookup rule?
- Are you adapting these patterns to an existing Rust codebase or following along with cxb-parcels?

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

- rust-types-errors-and-collections

## Core principles

- Extract shared domain rules into a workspace library crate (src/lib.rs) rather than copying source files across binaries, preventing silent rule drift and enabling integration tests. _Evidence: [RUST Full Course in 4 Hours [FREE] 02:09:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7774); high confidence; `claim-skill-principle-s49-extract-shared-code-into-library`._
- Treat crates.io dependencies as build-time code execution: vet crates on crates.io and docs.rs, inspect cargo tree, and audit Cargo.lock on every change with cargo audit or cargo deny. _Evidence: [RUST Full Course in 4 Hours [FREE] 02:15:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8140); high confidence; `claim-skill-principle-s50-compile-time-code-execution-risk`._
- Gate JSON deserialization with #[serde(try_from = ...)] so untrusted or hand-edited files cannot bypass domain validation, and save atomically via a .json.tmp file, explicit writer.flush()?, and fs::rename. _Evidence: [RUST Full Course in 4 Hours [FREE] 02:51:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10269); high confidence; `claim-skill-principle-m9-s1-u15`._
- Return std::process::ExitCode from main instead of calling std::process::exit so Drop destructors such as BufWriter still flush, and separate stdout results from stderr diagnostics. _Evidence: [RUST Full Course in 4 Hours [FREE] 02:54:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10441); high confidence; `claim-skill-principle-m9-s2-u09`._
- Guard boundary conditions, UTF-8 byte limits, and API contracts with unit, integration, and doc tests, and gate merges on cargo fmt --check, cargo clippy -- -D warnings, cargo test, and cargo doc. _Evidence: [RUST Full Course in 4 Hours [FREE] 03:02:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10944); high confidence; `claim-skill-principle-m9-s4-u09`._

## Capability profile

- Learn: **strong**
- Practice: **medium**
- Apply: **strong**
- Reference: **strong**
- Rationale: Learn, Apply, and Reference are strong because Modules 7 and 9 provide complete conceptual explanations, verified workspace/CI diagrams, compiler error walkthroughs (E0583, E0761, E0603, E0624), and directly usable Rust implementations for workspaces, TryFrom-validated JSON persistence with atomic saves, clap CLIs, ExitCode/stream discipline, and the four-command CI gate. Practice is capped at medium to match the Analyze ceiling: the source demonstrates reproducible errors, panics, and tests rather than standalone graded exercise sets, so practice tasks and rubrics are explicitly labeled generator-created adaptations.

## Learning paths

### Workspace Architecture, Persistence, Clap CLIs, and CI Quality **Recommended**

Recommended default for most learners: progresses cleanly from modules and Cargo workspaces through dependency hygiene, validated JSON persistence, clap CLIs, and automated testing and CI gates.

- [File-Backed Modules, Visibility, and Cargo Workspaces](chapters/01-modules-and-cargo-workspaces.md) — Learning how to split a single-file binary into file-backed modules, manage pub and pub(crate) visibility, and extract a shared library crate into a Cargo workspace.. Topics: rust-modules, visibility, pub-crate, cargo-workspaces, path-dependencies.
- [crates.io Dependencies, SemVer, Features, and Supply-Chain Vetting](chapters/02-crates-io-semver-and-supply-chain.md) — Learning how cargo add, SemVer caret rules, Cargo.lock, crate features, and supply-chain vetting/auditing work.. Topics: crates-io, semver, cargo-lock, crate-features, supply-chain-security.
- [std::fs File I/O, Validated JSON Serialization, and Atomic Saves](chapters/03-files-and-validated-json-persistence.md) — Learning std::fs file I/O, Path vs PathBuf, serde/serde_json serialization, TryFrom deserialization gates, StoreError, and atomic temp-file saves.. Topics: std-fs, pathbuf, serde-json, try-from-validation, atomic-save.
- [Declarative Clap CLIs, Streams, Exit Codes, and Multi-Binary Targets](chapters/04-clap-clis-and-process-conventions.md) — Learning declarative clap Parser/Subcommand CLIs, stdout vs stderr separation, ExitCode vs process::exit, and src/bin secondary binaries.. Topics: clap, cli-subcommands, stdout-stderr, exit-code, src-bin.
- [Automated Testing, rustfmt, Clippy, Documentation, and CI Gates](chapters/05-testing-linting-docs-and-ci.md) — Learning Cargo unit, integration, and doc tests, rustfmt, Clippy lints, cargo doc, and the four-command CI merge gate.. Topics: cargo-test, integration-tests, doctests, rustfmt, clippy, ci-gate.
- [Practice Exercises & Capstone: Workspaces, Persistence, Clap CLIs, and Testing](exercises/workspace-persistence-cli-practice.md) — Practicing diagnosis and implementation of Cargo workspace boundaries, SemVer vetting, JSON TryFrom validation, clap CLIs, ExitCode, tests, and CI checks.. Topics: exercises, debugging, capstone, progressive-hints.
- [Operational Playbook: Cargo Workspaces, Validated JSON Persistence, Clap CLIs, and CI Gates](playbooks/workspace-cli-ci-playbook.md) — Applying the end-to-end Rust architecture workflow in a live repository: workspace extraction, dependency vetting, JSON persistence, clap CLI, and CI gating.. Topics: operational-playbook, validation, recovery, cxb-parcels.
- [Quick Reference & Decision Rules: Workspaces, File I/O, Clap CLIs, Testing, and Tooling](reference/workspace-io-clap-testing-reference.md) — Looking up compiler error codes, visibility rules, SemVer caret ranges, serde validation attributes, CLI exit conventions, test scopes, or CI commands.. Topics: quick-reference, decision-rules, compiler-errors, cli-conventions.

### Application-First: Build the Persistent CLI, Then Scale to a Workspace

Best for hands-on builders who want working JSON persistence and clap subcommands immediately before refactoring into a multi-crate workspace and adding tests, CI gates, and dependency audits.

- [Operational Playbook: Cargo Workspaces, Validated JSON Persistence, Clap CLIs, and CI Gates](playbooks/workspace-cli-ci-playbook.md) — Applying the end-to-end Rust architecture workflow in a live repository: workspace extraction, dependency vetting, JSON persistence, clap CLI, and CI gating.. Topics: operational-playbook, validation, recovery, cxb-parcels.
- [Practice Exercises & Capstone: Workspaces, Persistence, Clap CLIs, and Testing](exercises/workspace-persistence-cli-practice.md) — Practicing diagnosis and implementation of Cargo workspace boundaries, SemVer vetting, JSON TryFrom validation, clap CLIs, ExitCode, tests, and CI checks.. Topics: exercises, debugging, capstone, progressive-hints.
- [Quick Reference & Decision Rules: Workspaces, File I/O, Clap CLIs, Testing, and Tooling](reference/workspace-io-clap-testing-reference.md) — Looking up compiler error codes, visibility rules, SemVer caret ranges, serde validation attributes, CLI exit conventions, test scopes, or CI commands.. Topics: quick-reference, decision-rules, compiler-errors, cli-conventions.

### Source-Faithful Progression: Module 7 Architecture to Module 9 Engineering

Best when following along directly with the original lecture recording order across Module 7 (modules, workspaces, crates.io) and Module 9 (file I/O, clap CLIs, testing, and tooling).

- [Quick Reference & Decision Rules: Workspaces, File I/O, Clap CLIs, Testing, and Tooling](reference/workspace-io-clap-testing-reference.md) — Looking up compiler error codes, visibility rules, SemVer caret ranges, serde validation attributes, CLI exit conventions, test scopes, or CI commands.. Topics: quick-reference, decision-rules, compiler-errors, cli-conventions.
- [Practice Exercises & Capstone: Workspaces, Persistence, Clap CLIs, and Testing](exercises/workspace-persistence-cli-practice.md) — Practicing diagnosis and implementation of Cargo workspace boundaries, SemVer vetting, JSON TryFrom validation, clap CLIs, ExitCode, tests, and CI checks.. Topics: exercises, debugging, capstone, progressive-hints.
- [Operational Playbook: Cargo Workspaces, Validated JSON Persistence, Clap CLIs, and CI Gates](playbooks/workspace-cli-ci-playbook.md) — Applying the end-to-end Rust architecture workflow in a live repository: workspace extraction, dependency vetting, JSON persistence, clap CLI, and CI gating.. Topics: operational-playbook, validation, recovery, cxb-parcels.

Curriculum rationale: Organizing the 95 included semantic units into five thematic pillars—(1) file-backed modules and Cargo workspaces, (2) crates.io SemVer and supply-chain vetting, (3) std::fs and TryFrom-validated JSON persistence with atomic saves, (4) declarative clap CLIs and multi-binary exit-code conventions, and (5) unit/integration/doc tests, rustfmt, Clippy, and CI gates—aligns conceptual prerequisites while resolving Module 9's forward preview of Command::Add (m9-s0-u04) directly alongside its final weight: String implementation (m9-s2-u04). Two distinct alternates support hands-on application-first learners and strict lecture-order followers.

## Additional material

- No additional indexed files.
- Solutions and answer-bearing rubrics are kept separate; open them only after an attempt or explicit request.

## Scope and limits

- Practice capability ceiling is medium: the source course walks through reproducible compiler errors, runtime hazards, and Cargo tests rather than standalone graded labs, so exercises, hints, and the 100-point rubric are explicitly labeled generator-created adaptations.
- Resolves two source preview-vs-implementation differences in favor of the implemented lectures: Module 9 persists parcels.json with serde/serde_json rather than the Module 8 depot.csv preview, and Command::Add uses weight: String rather than the intro preview grams: u32.
- Covers only Modules 7 and 9 semantic units; smart pointers, concurrency, Tokio/Axum async servers, unsafe/Miri, C FFI, and deployment belong to sibling Skills.
- Source coverage status: **complete**.
- This Skill contains synthesized teaching material, not raw video, full subtitles, or the local workspace.
- See [source-map.md](source-map.md) for full topic coverage, [sources.md](sources.md) for source status, `provenance.json` for claim links, and `build-manifest.json` for build metadata.
