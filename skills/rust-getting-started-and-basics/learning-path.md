# Course Roadmap, Learning Paths, and CXB Parcels Scope

## What This Skill Covers

Rust is a programming language for building fast, reliable software, spanning from introductory programs to systems programming. This Skill covers **Modules 1–2** of the CXB Parcels Rust curriculum (using Rust `edition = "2024"`, recorded on stable `rustc 1.100.1`):

- **Why Rust exists**: comparing manual memory management, garbage collection, and Rust's compile-time ownership checks.
- **Toolchain and editor setup**: installing `rustup`, navigating the terminal (`pwd`, `ls`, `cd`), running `rustc` and Cargo, configuring `rust-analyzer`, and using the Rust Playground.
- **Compiler diagnostics literacy**: reading structured compiler errors (`E0308`, `E0425`, `E0384`, `E0004`) and warnings before code ever runs.
- **Language fundamentals and safe CLI I/O**: variables, default immutability, shadowing, `const`, scalar and compound types, whole-gram/whole-cent numeric modeling, overflow-safe arithmetic, explicit conversions, `if`/`match`/loops, functions, macros, and validated terminal input.

> **Scope Boundary:** Modules 3–13 (ownership/borrowing mechanics, `String` heap internals, structs, enums, non-panicking `Result` propagation, collections, concurrency, async, FFI, and deployment) are outside this Skill and deferred to later skills. Prior coding experience in another language helps, but is not required; every new term is introduced from scratch.

## The Running Project: CXB Parcels

The course builds one continuous application—**CXB Parcels**, a parcel depot tracking system (`CXB-1042`, `2.4 kg`, `$8.40`)—introducing each Rust concept only when a concrete depot requirement demands it. Across the full course, the project evolves from printing a parcel label (`fn main`) to handling weights and prices (`struct`), tracking parcel statuses (`enum`), writing file logs (`Result`), and coordinating concurrent scanners (`threads`). Modules 1–2 deliver the foundation: printing labels, computing tiered parcel prices in whole cents, and validating front-desk weight input at the terminal.

![CXB Parcels project progression](assets/cxb-parcels-progression.png)

## Choose Your Learning Path

1. **Thematic (`thematic-toolchain-to-cli`, Recommended Default):**
   Follows `chapters/01`–`02` and `reference/` (why Rust and memory safety) -> `chapters/03`–`04` (how `rustc` works) -> `playbooks/` (installing `rustup`, terminal navigation, Cargo) -> `playbooks/reading-compiler-diagnostics.md` -> `chapters/07`–`11` and `patterns.md` (variables, numbers, control flow, functions/macros, terminal I/O) -> `exercises/module1-2-practice-drills.md`. Best for most learners because every subsequent code example can be checked and run immediately.
2. **Application-First (`application-first-cargo-cli`):**
   Starts with `chapters/03`, `playbooks/install-rustup-and-verify.md`, `playbooks/directory-navigation-basics.md`, `playbooks/terminal-project-root-workflow.md`, `chapters/06`, `playbooks/cargo-project-workflow.md`, and Modules 2 CLI chapters (`07`, `patterns.md`, `09`, `11`) to build the interactive parcel-pricing CLI immediately, then circles back to compiler diagnostics, overflow/conversions, macros, manual `rustc`/`PATH` internals, and memory-safety theory. Best if you already code in another language.
3. **Source-Faithful (`source-faithful-lecture-order`):**
   Follows the original video lecture sequence verbatim from Module 1's motivation and manual `rustc` compilation through `rustup`, editors, Cargo, compiler errors, and Module 2's variables, numbers, control flow, functions, and terminal input.

## Learning Objectives

- Explain what distinguishes Rust from manually managed and garbage-collected languages.
- Navigate the three learning paths and identify which concepts belong to Modules 1–2 versus later modules.

## Retrieval & Transfer Check

- **Retrieval prompt:** What are the five CXB Parcels project milestones shown in the roadmap, and which two foundational capabilities are built in Modules 1–2?
- **Transfer prompt:** If you are already comfortable with Python or TypeScript and want to get a working CLI running before studying `PATH` and memory-management theory, which curriculum path should you select?
