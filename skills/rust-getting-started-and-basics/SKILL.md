---
name: "rust-getting-started-and-basics"
description: "Set up Rust with rustup, Cargo, and rust-analyzer; understand compile-time memory safety and compiler diagnostics; and write foundational programs using variables, scalar/compound types, overflow-safe arithmetic, control flow, functions, and terminal I/O."
---
<!-- video-to-skill:course-skill:v2 -->
# Rust Getting Started, Cargo Tooling, and Language Basics

Covers Modules 1-2 of the CXB Parcels Rust course (edition 2024, stable rustc 1.100.1): why Rust's compile-time memory safety exists, installing and pinning toolchains with rustup, terminal/PATH navigation and manual rustc execution, editors (rust-analyzer) and Rust Playground, Cargo workflows, 5-step compiler diagnostic reading, variables/mutability/shadowing/const, scalar and compound types, whole-gram and whole-cent modeling, overflow/conversion safety, control flow (if, match, loop, while, for), functions/macros, and validated terminal I/O. Excludes Modules 3-13 (borrowing rules, String internals, structs, enums, Result propagation beyond expect/match, collections, concurrency, async, and FFI).

## How to use this skill

Act as a grounded teacher and practitioner for this course. Match the user's goal automatically (learning, practice, application, or quick lookup) instead of making them pick a mode. Load only the smallest relevant file and stay honest about what the source actually covers.

Artifacts are written in English. Respond in the user's language unless they ask otherwise.

## Empty invocation

When invoked with no specific request, load no supporting file, inspect no project, run no command, and create no file. Reply with this welcome and wait:

> Welcome to CXB Parcels Rust Foundations (Modules 1-2, Rust 2024 / stable 1.100.1). Say "start" to begin step by step, or ask to set up rustup and Cargo, diagnose compiler errors, or practice the parcel-pricing CLI.

Keep the welcome brief and offer `start`. You may mention 2–3 core topics from this page if helpful, but do not open other files or dump a full syllabus.

## Initial context

Once the user starts, ask only the missing questions below (at most three in one turn; short answers are enough):

- Which learning path fits you best right now: Thematic (recommended), Application-First (hands-on Cargo CLI immediately), or Source-Faithful?
- Do you already have rustup and a code editor with rust-analyzer installed, or should we start with toolchain setup?
- What would you like to do first: learn a concept, run a setup/Cargo playbook, look up a quick reference, or try a practice drill?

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

- No prior Rust experience required; prior coding experience in another language helps but every term is introduced from scratch.
- Access to a terminal (macOS/Linux Terminal or Windows Terminal/PowerShell) and internet access to install rustup or use play.rust-lang.org.

## Core principles

- Rust matches C/C++ speed while enforcing memory safety at compile time before execution, with zero garbage collector. _Evidence: [RUST Full Course in 4 Hours [FREE] 04:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=254); high confidence; `claim-core-principle-01`._
- Read Rust compiler errors top-to-bottom in five steps, fix the first error first, and verify help: suggestions against domain intent. _Evidence: [RUST Full Course in 4 Hours [FREE] 24:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1475); high confidence; `claim-core-principle-02`._
- Use cargo check continuously while editing (skipping machine code generation), and always pass --release before benchmarking or shipping. _Evidence: [RUST Full Course in 4 Hours [FREE] 22:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1366); high confidence; `claim-core-principle-03`._
- Variables are immutable by default unless marked mut; use shadowing when transforming a value across types. _Evidence: [RUST Full Course in 4 Hours [FREE] 30:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1832); high confidence; `claim-core-principle-04`._
- Store non-negative weights as whole grams (u32) and money as whole cents—never f64—formatting dollars only for display with / and %. _Evidence: [RUST Full Course in 4 Hours [FREE] 36:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2215); high confidence; `claim-core-principle-05`._
- Use explicit overflow methods (checked_add, saturating_add, wrapping_add) and prefer try_from over truncating as casts. _Evidence: [RUST Full Course in 4 Hours [FREE] 35:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2139); high confidence; `claim-core-principle-06`._
- match arms must be exhaustive (or use _ on wide integer types), and omitting a trailing semicolon on a function's final expression returns its value. _Evidence: [RUST Full Course in 4 Hours [FREE] 38:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2282); high confidence; `claim-core-principle-07`._
- Wrap stdin().read_line and .trim().parse::<u32>() in a loop + match so typos re-prompt cleanly and u32 rejects negatives and decimals automatically. _Evidence: [RUST Full Course in 4 Hours [FREE] 45:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2721); high confidence; `claim-core-principle-08`._

## Capability profile

- Learn: **strong**
- Practice: **medium**
- Apply: **strong**
- Reference: **strong**
- Rationale: Modules 1-2 provide complete conceptual explanations, memory/pipeline visuals, verified Cargo and rustup procedures, compiler diagnostic walkthroughs (E0308, E0425, E0384, E0004), and dense lookup tables supporting strong Learn, Apply, and Reference capabilities. Practice remains bounded at medium per the Analyze ceiling because the source walks through reproducible compiler errors, panics, and terminal workflows rather than standalone interactive exercises; drills, progressive hints, capstone, and scored rubrics are explicitly labeled generator-created adaptations.

## Learning paths

### Toolchain Foundations to Safe CLI Fundamentals **Recommended**

Recommended default for most learners: groups toolchain installation, editor/Cargo setup, and compiler-error literacy ahead of language basics so every subsequent concept can be checked and run smoothly.

- [Course Roadmap, Learning Paths, and CXB Parcels Scope](learning-path.md) — Orienting yourself at the start of Modules 1-2, choosing between the thematic, application-first, or source-faithful paths, or checking course scope boundaries.. Topics: rust-overview, cxb-parcels, learning-paths, scope.
- [Rust's Value Proposition: Speed, Compile-Time Safety, and Real-World Domains](chapters/01-rust-promise-and-domains.md) — Understanding Rust's core speed-plus-safety promise and the domains where memory errors are costly.. Topics: compile-time-safety, systems-programming, domains.
- [Rust Origins, 1.0 Milestone, and Production Adoption](reference/rust-origins-and-ecosystem.md) — Looking up Rust's 2006 origin, 2015 1.0 milestone, and production deployments (Android, Windows, Linux kernel).. Topics: history, rust-1.0, production-adoption.
- [Memory Management Models: Manual C/C++, Garbage Collection, and Rust Ownership](chapters/02-memory-management-models.md) — Learning why Rust was needed by comparing manual malloc/free bugs (use-after-free), garbage collection overhead, and compile-time ownership.. Topics: memory-management, use-after-free, garbage-collection, ownership.
- [When to Use Rust: Trade-offs, Boundaries, and unsafe](reference/when-to-use-rust.md) — Deciding whether Rust or Python/JavaScript fits a project, or checking what bugs Rust does and does not catch.. Topics: decision-rules, trade-offs, unsafe, logic-bugs.
- [Your First Rust Program: .rs Files, fn main(), and println!](chapters/03-first-program-and-println.md) — Writing or reading your very first main.rs entry point and println! call.. Topics: main-rs, fn-main, println.
- [How rustc Compiles Source to Machine Code (Compile Errors vs. Panics)](chapters/04-compilation-and-panics.md) — Understanding how rustc builds native binaries, why compile errors block executables, and how runtime panics work.. Topics: rustc, machine-code, compile-time-vs-runtime, panic.
- [Installing Rust with rustup and Verifying Your Toolchain](playbooks/install-rustup-and-verify.md) — Installing Rust on macOS, Linux, or Windows via rustup and verifying rustc/cargo versions.. Topics: rustup, installation, cargo-bin, version-check.
- [Release Channels, rust-toolchain.toml Pinning, and Rust Editions](reference/release-channels-toolchains-and-editions.md) — Pinning a compiler version with rust-toolchain.toml, choosing stable vs nightly/beta, or distinguishing Rust versions from editions.. Topics: stable-channel, rust-toolchain-toml, editions, rustup-update.
- [Terminal, Shell, and Prompt Essentials for Rust Developers](chapters/05-terminal-and-shell-basics.md) — Clarifying what the terminal window, shell (zsh/bash/powershell), and prompt mean before running CLI commands.. Topics: terminal, shell, prompt.
- [Working Directory Navigation (pwd, ls, cd)](playbooks/directory-navigation-basics.md) — Navigating folders in the terminal before running rustc or cargo commands.. Topics: working-directory, pwd, ls, cd.
- [Terminal Shortcuts and Project-Root Discipline](playbooks/terminal-project-root-workflow.md) — Using Up Arrow/Tab shortcuts and recovering when a terminal command cannot find Cargo.toml or source files.. Topics: terminal-shortcuts, project-root, cargo-run.
- [Manual rustc Compilation, PATH Resolution, and Setup Error Recovery](playbooks/manual-rustc-and-path-recovery.md) — Compiling a single main.rs file with rustc, understanding ./main and PATH, or fixing 'command not found' and 'os error 2'.. Topics: rustc, path, command-not-found, os-error-2.
- [Code Editors, rust-analyzer Diagnostics, and the Rust Playground](chapters/06-editors-rust-analyzer-and-playground.md) — Setting up VS Code + rust-analyzer or RustRover, or deciding when to test snippets on play.rust-lang.org.. Topics: rust-analyzer, vscode, rustrover, rust-playground.
- [Rust Comments: Line (//), Block (/* */), and Doc Comments (///)](reference/comments-and-doc-comments.md) — Looking up single-line, block, and /// doc-comment syntax and commenting best practices.. Topics: comments, doc-comments.
- [Cargo Project Workflow: cargo new, check, build, run, and --release](playbooks/cargo-project-workflow.md) — Creating a Cargo project, reading Cargo.toml/Cargo.lock, managing target/, or running check/build/run/--release.. Topics: cargo, cargo-toml, cargo-lock, cargo-check, release-profile.
- [Reading Rust Compiler Errors and Warnings (5-Step Triage)](playbooks/reading-compiler-diagnostics.md) — Diagnosing E0308 or other compiler errors, running rustc --explain, or verifying compiler help: hints against business intent.. Topics: compiler-errors, e0308, rustc-explain, warnings.
- [Module 1 Synthesis & Toolchain Quick Reference](cheatsheet.md) — Reviewing the Module 1 mental model and looking up essential rustup, rustc, Cargo, and terminal commands.. Topics: cheatsheet, module-1-recap, cargo-commands.
- [Variables, Immutability, Compound Types, and Safe Numeric/Money Modeling](chapters/07-variables-types-and-money-cents.md) — Learning let/mut/shadowing/const, tuples/arrays with bounds checking, integer/float families, and storing weights/money safely.. Topics: variables, mutability, shadowing, const, tuples, arrays, u32, cents.
- [Formatting Whole Cents with Integer Division (/) and Remainder (%)](patterns.md) — Displaying whole-cent integer prices as formatted $dollars.cents strings using / and %.. Topics: integer-division, modulo, currency-formatting.
- [Integer Overflow Behavior and Explicit Numeric Conversions (as vs. try_from)](chapters/08-integer-overflow-and-conversions.md) — Handling integer overflow safely across dev/release builds or converting between integer widths without silent truncation.. Topics: integer-overflow, checked-add, as-cast, try-from.
- [Control Flow (if, match, Loops), Functions, and Output Formatting](chapters/09-control-flow-functions-and-formatting.md) — Writing if/match expressions, choosing loop/while/for, defining functions without trailing-semicolon E0308 bugs, and formatting with {} vs {:?}.. Topics: if-expression, match, exhaustiveness, loops, functions, display-vs-debug.
- [How Rust Macros Work (println!, vec!, format!, macro_rules!) vs. Functions](chapters/10-macros-vs-functions.md) — Understanding why println! uses !, seeing vec!/format!/macro_rules!, and deciding between functions and macros.. Topics: macros, println, vec, format, macro-rules.
- [Interactive Terminal I/O, Result Handling, and Type-Driven Input Validation](chapters/11-terminal-io-and-input-validation.md) — Reading stdin with std::io, parsing lines with .trim().parse(), handling Result, and building a non-crashing retry loop.. Topics: std-io, stdin, result, parse, retry-loop, input-validation.
- [Modules 1-2 Practice Drills & Front-Desk CLI Capstone (Inferred)](exercises/module1-2-practice-drills.md) — Practicing Modules 1-2 compiler diagnostics, overflow/conversion safety, exhaustive match/functions, and building the interactive CXB Parcels CLI.. Topics: exercises, capstone, compiler-triage, cxb-parcels-cli.

### Hands-On Cargo CLI First, Internals Later

Use when the learner already programs in another language and wants to install rustup, scaffold a Cargo project, build the interactive parcel-pricing CLI immediately, and backfill memory-safety theory and manual rustc/PATH internals afterward.

- [Course Roadmap, Learning Paths, and CXB Parcels Scope](learning-path.md) — Orienting yourself at the start of Modules 1-2, choosing between the thematic, application-first, or source-faithful paths, or checking course scope boundaries.. Topics: rust-overview, cxb-parcels, learning-paths, scope.
- [Your First Rust Program: .rs Files, fn main(), and println!](chapters/03-first-program-and-println.md) — Writing or reading your very first main.rs entry point and println! call.. Topics: main-rs, fn-main, println.
- [Installing Rust with rustup and Verifying Your Toolchain](playbooks/install-rustup-and-verify.md) — Installing Rust on macOS, Linux, or Windows via rustup and verifying rustc/cargo versions.. Topics: rustup, installation, cargo-bin, version-check.
- [Working Directory Navigation (pwd, ls, cd)](playbooks/directory-navigation-basics.md) — Navigating folders in the terminal before running rustc or cargo commands.. Topics: working-directory, pwd, ls, cd.
- [Terminal Shortcuts and Project-Root Discipline](playbooks/terminal-project-root-workflow.md) — Using Up Arrow/Tab shortcuts and recovering when a terminal command cannot find Cargo.toml or source files.. Topics: terminal-shortcuts, project-root, cargo-run.
- [Code Editors, rust-analyzer Diagnostics, and the Rust Playground](chapters/06-editors-rust-analyzer-and-playground.md) — Setting up VS Code + rust-analyzer or RustRover, or deciding when to test snippets on play.rust-lang.org.. Topics: rust-analyzer, vscode, rustrover, rust-playground.
- [Cargo Project Workflow: cargo new, check, build, run, and --release](playbooks/cargo-project-workflow.md) — Creating a Cargo project, reading Cargo.toml/Cargo.lock, managing target/, or running check/build/run/--release.. Topics: cargo, cargo-toml, cargo-lock, cargo-check, release-profile.
- [Rust Comments: Line (//), Block (/* */), and Doc Comments (///)](reference/comments-and-doc-comments.md) — Looking up single-line, block, and /// doc-comment syntax and commenting best practices.. Topics: comments, doc-comments.
- [Variables, Immutability, Compound Types, and Safe Numeric/Money Modeling](chapters/07-variables-types-and-money-cents.md) — Learning let/mut/shadowing/const, tuples/arrays with bounds checking, integer/float families, and storing weights/money safely.. Topics: variables, mutability, shadowing, const, tuples, arrays, u32, cents.
- [Formatting Whole Cents with Integer Division (/) and Remainder (%)](patterns.md) — Displaying whole-cent integer prices as formatted $dollars.cents strings using / and %.. Topics: integer-division, modulo, currency-formatting.
- [Control Flow (if, match, Loops), Functions, and Output Formatting](chapters/09-control-flow-functions-and-formatting.md) — Writing if/match expressions, choosing loop/while/for, defining functions without trailing-semicolon E0308 bugs, and formatting with {} vs {:?}.. Topics: if-expression, match, exhaustiveness, loops, functions, display-vs-debug.
- [Interactive Terminal I/O, Result Handling, and Type-Driven Input Validation](chapters/11-terminal-io-and-input-validation.md) — Reading stdin with std::io, parsing lines with .trim().parse(), handling Result, and building a non-crashing retry loop.. Topics: std-io, stdin, result, parse, retry-loop, input-validation.
- [Reading Rust Compiler Errors and Warnings (5-Step Triage)](playbooks/reading-compiler-diagnostics.md) — Diagnosing E0308 or other compiler errors, running rustc --explain, or verifying compiler help: hints against business intent.. Topics: compiler-errors, e0308, rustc-explain, warnings.
- [Integer Overflow Behavior and Explicit Numeric Conversions (as vs. try_from)](chapters/08-integer-overflow-and-conversions.md) — Handling integer overflow safely across dev/release builds or converting between integer widths without silent truncation.. Topics: integer-overflow, checked-add, as-cast, try-from.
- [How Rust Macros Work (println!, vec!, format!, macro_rules!) vs. Functions](chapters/10-macros-vs-functions.md) — Understanding why println! uses !, seeing vec!/format!/macro_rules!, and deciding between functions and macros.. Topics: macros, println, vec, format, macro-rules.
- [How rustc Compiles Source to Machine Code (Compile Errors vs. Panics)](chapters/04-compilation-and-panics.md) — Understanding how rustc builds native binaries, why compile errors block executables, and how runtime panics work.. Topics: rustc, machine-code, compile-time-vs-runtime, panic.
- [Terminal, Shell, and Prompt Essentials for Rust Developers](chapters/05-terminal-and-shell-basics.md) — Clarifying what the terminal window, shell (zsh/bash/powershell), and prompt mean before running CLI commands.. Topics: terminal, shell, prompt.
- [Manual rustc Compilation, PATH Resolution, and Setup Error Recovery](playbooks/manual-rustc-and-path-recovery.md) — Compiling a single main.rs file with rustc, understanding ./main and PATH, or fixing 'command not found' and 'os error 2'.. Topics: rustc, path, command-not-found, os-error-2.
- [Rust's Value Proposition: Speed, Compile-Time Safety, and Real-World Domains](chapters/01-rust-promise-and-domains.md) — Understanding Rust's core speed-plus-safety promise and the domains where memory errors are costly.. Topics: compile-time-safety, systems-programming, domains.
- [Memory Management Models: Manual C/C++, Garbage Collection, and Rust Ownership](chapters/02-memory-management-models.md) — Learning why Rust was needed by comparing manual malloc/free bugs (use-after-free), garbage collection overhead, and compile-time ownership.. Topics: memory-management, use-after-free, garbage-collection, ownership.
- [Rust Origins, 1.0 Milestone, and Production Adoption](reference/rust-origins-and-ecosystem.md) — Looking up Rust's 2006 origin, 2015 1.0 milestone, and production deployments (Android, Windows, Linux kernel).. Topics: history, rust-1.0, production-adoption.
- [When to Use Rust: Trade-offs, Boundaries, and unsafe](reference/when-to-use-rust.md) — Deciding whether Rust or Python/JavaScript fits a project, or checking what bugs Rust does and does not catch.. Topics: decision-rules, trade-offs, unsafe, logic-bugs.
- [Release Channels, rust-toolchain.toml Pinning, and Rust Editions](reference/release-channels-toolchains-and-editions.md) — Pinning a compiler version with rust-toolchain.toml, choosing stable vs nightly/beta, or distinguishing Rust versions from editions.. Topics: stable-channel, rust-toolchain-toml, editions, rustup-update.
- [Module 1 Synthesis & Toolchain Quick Reference](cheatsheet.md) — Reviewing the Module 1 mental model and looking up essential rustup, rustc, Cargo, and terminal commands.. Topics: cheatsheet, module-1-recap, cargo-commands.
- [Modules 1-2 Practice Drills & Front-Desk CLI Capstone (Inferred)](exercises/module1-2-practice-drills.md) — Practicing Modules 1-2 compiler diagnostics, overflow/conversion safety, exhaustive match/functions, and building the interactive CXB Parcels CLI.. Topics: exercises, capstone, compiler-triage, cxb-parcels-cli.

### Source-Faithful Lecture Progression (Modules 1–2)

Use when following the original video lecture sequence verbatim from motivation and manual rustc compilation through Cargo, diagnostics, variables, numbers, control flow, functions, and terminal input.

- [Course Roadmap, Learning Paths, and CXB Parcels Scope](learning-path.md) — Orienting yourself at the start of Modules 1-2, choosing between the thematic, application-first, or source-faithful paths, or checking course scope boundaries.. Topics: rust-overview, cxb-parcels, learning-paths, scope.
- [Rust's Value Proposition: Speed, Compile-Time Safety, and Real-World Domains](chapters/01-rust-promise-and-domains.md) — Understanding Rust's core speed-plus-safety promise and the domains where memory errors are costly.. Topics: compile-time-safety, systems-programming, domains.
- [Memory Management Models: Manual C/C++, Garbage Collection, and Rust Ownership](chapters/02-memory-management-models.md) — Learning why Rust was needed by comparing manual malloc/free bugs (use-after-free), garbage collection overhead, and compile-time ownership.. Topics: memory-management, use-after-free, garbage-collection, ownership.
- [Rust Origins, 1.0 Milestone, and Production Adoption](reference/rust-origins-and-ecosystem.md) — Looking up Rust's 2006 origin, 2015 1.0 milestone, and production deployments (Android, Windows, Linux kernel).. Topics: history, rust-1.0, production-adoption.
- [When to Use Rust: Trade-offs, Boundaries, and unsafe](reference/when-to-use-rust.md) — Deciding whether Rust or Python/JavaScript fits a project, or checking what bugs Rust does and does not catch.. Topics: decision-rules, trade-offs, unsafe, logic-bugs.
- [Your First Rust Program: .rs Files, fn main(), and println!](chapters/03-first-program-and-println.md) — Writing or reading your very first main.rs entry point and println! call.. Topics: main-rs, fn-main, println.
- [How rustc Compiles Source to Machine Code (Compile Errors vs. Panics)](chapters/04-compilation-and-panics.md) — Understanding how rustc builds native binaries, why compile errors block executables, and how runtime panics work.. Topics: rustc, machine-code, compile-time-vs-runtime, panic.
- [Terminal, Shell, and Prompt Essentials for Rust Developers](chapters/05-terminal-and-shell-basics.md) — Clarifying what the terminal window, shell (zsh/bash/powershell), and prompt mean before running CLI commands.. Topics: terminal, shell, prompt.
- [Working Directory Navigation (pwd, ls, cd)](playbooks/directory-navigation-basics.md) — Navigating folders in the terminal before running rustc or cargo commands.. Topics: working-directory, pwd, ls, cd.
- [Manual rustc Compilation, PATH Resolution, and Setup Error Recovery](playbooks/manual-rustc-and-path-recovery.md) — Compiling a single main.rs file with rustc, understanding ./main and PATH, or fixing 'command not found' and 'os error 2'.. Topics: rustc, path, command-not-found, os-error-2.
- [Terminal Shortcuts and Project-Root Discipline](playbooks/terminal-project-root-workflow.md) — Using Up Arrow/Tab shortcuts and recovering when a terminal command cannot find Cargo.toml or source files.. Topics: terminal-shortcuts, project-root, cargo-run.
- [Installing Rust with rustup and Verifying Your Toolchain](playbooks/install-rustup-and-verify.md) — Installing Rust on macOS, Linux, or Windows via rustup and verifying rustc/cargo versions.. Topics: rustup, installation, cargo-bin, version-check.
- [Release Channels, rust-toolchain.toml Pinning, and Rust Editions](reference/release-channels-toolchains-and-editions.md) — Pinning a compiler version with rust-toolchain.toml, choosing stable vs nightly/beta, or distinguishing Rust versions from editions.. Topics: stable-channel, rust-toolchain-toml, editions, rustup-update.
- [Code Editors, rust-analyzer Diagnostics, and the Rust Playground](chapters/06-editors-rust-analyzer-and-playground.md) — Setting up VS Code + rust-analyzer or RustRover, or deciding when to test snippets on play.rust-lang.org.. Topics: rust-analyzer, vscode, rustrover, rust-playground.
- [Rust Comments: Line (//), Block (/* */), and Doc Comments (///)](reference/comments-and-doc-comments.md) — Looking up single-line, block, and /// doc-comment syntax and commenting best practices.. Topics: comments, doc-comments.
- [Cargo Project Workflow: cargo new, check, build, run, and --release](playbooks/cargo-project-workflow.md) — Creating a Cargo project, reading Cargo.toml/Cargo.lock, managing target/, or running check/build/run/--release.. Topics: cargo, cargo-toml, cargo-lock, cargo-check, release-profile.
- [Reading Rust Compiler Errors and Warnings (5-Step Triage)](playbooks/reading-compiler-diagnostics.md) — Diagnosing E0308 or other compiler errors, running rustc --explain, or verifying compiler help: hints against business intent.. Topics: compiler-errors, e0308, rustc-explain, warnings.
- [Module 1 Synthesis & Toolchain Quick Reference](cheatsheet.md) — Reviewing the Module 1 mental model and looking up essential rustup, rustc, Cargo, and terminal commands.. Topics: cheatsheet, module-1-recap, cargo-commands.
- [Variables, Immutability, Compound Types, and Safe Numeric/Money Modeling](chapters/07-variables-types-and-money-cents.md) — Learning let/mut/shadowing/const, tuples/arrays with bounds checking, integer/float families, and storing weights/money safely.. Topics: variables, mutability, shadowing, const, tuples, arrays, u32, cents.
- [Integer Overflow Behavior and Explicit Numeric Conversions (as vs. try_from)](chapters/08-integer-overflow-and-conversions.md) — Handling integer overflow safely across dev/release builds or converting between integer widths without silent truncation.. Topics: integer-overflow, checked-add, as-cast, try-from.
- [Formatting Whole Cents with Integer Division (/) and Remainder (%)](patterns.md) — Displaying whole-cent integer prices as formatted $dollars.cents strings using / and %.. Topics: integer-division, modulo, currency-formatting.
- [Control Flow (if, match, Loops), Functions, and Output Formatting](chapters/09-control-flow-functions-and-formatting.md) — Writing if/match expressions, choosing loop/while/for, defining functions without trailing-semicolon E0308 bugs, and formatting with {} vs {:?}.. Topics: if-expression, match, exhaustiveness, loops, functions, display-vs-debug.
- [How Rust Macros Work (println!, vec!, format!, macro_rules!) vs. Functions](chapters/10-macros-vs-functions.md) — Understanding why println! uses !, seeing vec!/format!/macro_rules!, and deciding between functions and macros.. Topics: macros, println, vec, format, macro-rules.
- [Interactive Terminal I/O, Result Handling, and Type-Driven Input Validation](chapters/11-terminal-io-and-input-validation.md) — Reading stdin with std::io, parsing lines with .trim().parse(), handling Result, and building a non-crashing retry loop.. Topics: std-io, stdin, result, parse, retry-loop, input-validation.
- [Modules 1-2 Practice Drills & Front-Desk CLI Capstone (Inferred)](exercises/module1-2-practice-drills.md) — Practicing Modules 1-2 compiler diagnostics, overflow/conversion safety, exhaustive match/functions, and building the interactive CXB Parcels CLI.. Topics: exercises, capstone, compiler-triage, cxb-parcels-cli.

Curriculum rationale: Organizes all 138 included semantic units into a cohesive thematic arc: first grounding why Rust's compile-time memory checks and rustc model exist, then installing rustup and setting up terminal/editor/Cargo tooling before practicing compiler error reading, and finally progressing cleanly through bindings, overflow-safe integer/money arithmetic, control flow, functions/macros, and validated terminal I/O.

## Additional material

- No additional indexed files.
- Solutions and answer-bearing rubrics are kept separate; open them only after an attempt or explicit request.

## Scope and limits

- Scoped strictly to Modules 1-2; ownership/borrowing rules, String heap internals, structs, enums, Option/Result propagation beyond .expect()/match, collections, concurrency, async, and FFI are deferred to later skills.
- Interactive practice drills, progressive hints, capstone prompt, and the 100-point scored rubric are generator-created (inferred) adaptations of the video demonstrations.
- The exact macOS/Linux rustup curl install command string and exact percentage figures from the Microsoft (2019) and Chrome (2020) memory-bug studies were not stated in speech or captured frames and are omitted.
- Exact const MAX_WEIGHT syntax line and the exact 'rustup update' CLI string were inferred/verified from narration context where frames fell between periodic samples.
- Source coverage status: **complete**.
- This Skill contains synthesized teaching material, not raw video, full subtitles, or the local workspace.
- See [source-map.md](source-map.md) for full topic coverage, [sources.md](sources.md) for source status, `provenance.json` for claim links, and `build-manifest.json` for build metadata.
