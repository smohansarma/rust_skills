# Rust Learning Skills 🦀

A collection of **8 focused AI Agent Skills** designed to teach Rust through structured lessons, practical examples, exercises, coding workflows, and reference materials.

This project transforms a **4.55-hour Rust course containing 13 modules and 806 learning units** into eight specialized, reusable Agent Skills.

Instead of producing one massive course summary, the `video-to-skill` workflow decomposed the course into focused learning capabilities. Each Skill works as an on-demand tutor, practice coach, operational playbook, and quick reference.

You can load only the topic you need, learn interactively, practice concepts, and apply Rust knowledge to real-world projects without loading the entire course into your agent's context.

## ✨ What Makes This Project Useful?

- **Focused learning:** Eight independent Skills organized into a recommended learning sequence.
- **Interactive tutoring:** Learn concepts through explanations and guided examples.
- **Practical exercises:** Reinforce concepts through exercises, progressive hints, and separate solutions.
- **Real-world application:** Use operational playbooks when writing or reviewing Rust code.
- **Quick references:** Access topic-specific cheatsheets, patterns, and technical references.
- **Source traceability:** Trace learning concepts back to the original course using timestamps and source metadata.

## 📚 Skills & Recommended Learning Roadmap

The eight Skills are organized in a recommended learning order.

### 1. rust-getting-started-and-basics

**151 units | Prerequisites: None**

Start learning Rust from the fundamentals.

Topics include:
- Installing Rust using rustup, Cargo, and rust-analyzer.
- Understanding memory safety and compiler diagnostics.
- Variables, scalar and compound data types.
- Overflow-safe arithmetic and type conversions.
- Control flow, functions, loops, and pattern matching.
- Terminal input and output.

### 2. rust-ownership-and-strings

**91 units | Prerequisites: rust-getting-started-and-basics**

Understand Rust's ownership and memory management model.

Topics include:
- Stack and heap memory.
- Ownership rules, moves, Copy, and Clone.
- Shared and mutable borrowing.
- Non-Lexical Lifetimes (NLL).
- RAII and deterministic cleanup with Drop.
- String, &str, slices, and UTF-8.

### 3. rust-types-errors-and-collections

**149 units | Prerequisites: rust-ownership-and-strings**

Build reliable applications using Rust's type system.

Topics include:
- Structs, enums, methods, and derived traits.
- Newtypes and domain modeling.
- Option and Result.
- Error propagation using ? and custom errors.
- thiserror and anyhow.
- Vec, HashMap, closures, and iterators.

### 4. rust-workspaces-cli-and-testing

**104 units | Prerequisites: rust-types-errors-and-collections**

Learn how to structure, test, and maintain Rust projects.

Topics include:
- Cargo workspaces and multi-crate applications.
- Modules, visibility, and dependencies.
- crates.io, feature flags, and Semantic Versioning.
- JSON and CSV persistence.
- Command-line applications using clap.
- Unit, integration, and documentation tests.
- rustfmt, clippy, and CI workflows.

### 5. rust-generics-traits-and-lifetimes

**67 units | Prerequisites: rust-ownership-and-strings, rust-types-errors-and-collections**

Explore advanced Rust abstractions and reusable code.

Topics include:
- Generic functions and structs.
- Monomorphization and custom traits.
- Trait bounds and standard library traits.
- Deref coercion and Cow.
- Static and dynamic dispatch.
- Box<dyn Trait>.
- Lifetime annotations and lifetime elision.

### 6. rust-concurrency-and-async-services

**143 units | Prerequisites: rust-types-errors-and-collections, rust-generics-traits-and-lifetimes**

Build concurrent and asynchronous Rust applications.

Topics include:
- Smart pointers: Box, Rc, RefCell, Cell, Weak, and Arc.
- Threads, channels, and shared state.
- Mutex, RwLock, and atomic operations.
- Async programming and Tokio.
- Futures, executors, and task management.
- Building HTTP APIs using Axum.
- Middleware, cancellation, and graceful shutdown.

### 7. rust-unsafe-ffi-and-macros

**52 units | Prerequisites: rust-ownership-and-strings, rust-workspaces-cli-and-testing, rust-generics-traits-and-lifetimes**

Understand lower-level Rust capabilities and interoperability.

Topics include:
- Unsafe Rust and its safety boundaries.
- Undefined Behavior and Miri.
- C interoperability using FFI.
- Safe wrappers around C libraries.
- build.rs, repr(C), CString, and CStr.
- Declarative macros using macro_rules!.
- Rust compilation pipeline: tokens, MIR, and LLVM.

### 8. rust-performance-and-multi-target-shipping

**49 units | Prerequisites: rust-workspaces-cli-and-testing, rust-concurrency-and-async-services**

Optimize Rust applications and prepare them for deployment.

Topics include:
- Profiling and identifying performance bottlenecks.
- Flame graphs and Criterion benchmarks.
- Release profile optimization.
- Parallel processing with Rayon.
- Static binaries using musl.
- Minimal Docker containers.
- WebAssembly, WASI, and no_std.
- Python bindings using PyO3 and maturin.
- Evaluating Rust adoption trade-offs.

## 🚀 Installation

This repository uses the [Skills CLI](https://github.com/vercel-labs/skills) to install Agent Skills.

**Prerequisite:** Node.js 22.20 or later.

### Install one Skill

```bash
npx skills add smohansarma/rust_skills --skill rust-ownership-and-strings
```

Replace `rust-ownership-and-strings` with any Skill name from the roadmap.

### Install all eight Skills

```bash
npx skills add smohansarma/rust_skills --all
```

### Browse available Skills without installing

```bash
npx skills add smohansarma/rust_skills --list
```

Skills CLI supports multiple AI coding agents, including Codex, Claude Code, Cursor, and OpenCode.

## 💡 How to Use

After installation, ask your AI coding agent to use the relevant Skill.

**Learn interactively:**

```text
Teach me Rust ownership and borrowing using the
rust-ownership-and-strings Skill.
Start with beginner-friendly explanations and
give me practical exercises.
```

**Apply knowledge to a real project:**

```text
Use rust-concurrency-and-async-services to help me
design an asynchronous HTTP API using Axum.
Explain the implementation step by step.
```

**Practice and improve:**

```text
Use rust-generics-traits-and-lifetimes to teach me
trait bounds and lifetimes with practical examples.
Give me exercises and hints before showing solutions.
```

## 🔎 Source Traceability

The learning materials are grounded in the original Rust course.

Each Skill contains source-related metadata and references, including:

- `source-map.md` — Maps learning topics to their original source locations.
- `sources.md` — Records source information.
- `provenance.json` — Contains generation and source provenance metadata.

These files help connect individual learning materials to the original video and its timestamps.

## 📁 Repository Structure

```text
rust_skills/
├── README.md
├── LICENSE
└── skills/
    ├── rust-getting-started-and-basics/
    ├── rust-ownership-and-strings/
    ├── rust-types-errors-and-collections/
    ├── rust-workspaces-cli-and-testing/
    ├── rust-generics-traits-and-lifetimes/
    ├── rust-concurrency-and-async-services/
    ├── rust-unsafe-ffi-and-macros/
    └── rust-performance-and-multi-target-shipping/
```

Each Skill contains its own `SKILL.md` and supporting learning materials.

## 📄 License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.

The license applies to the original material that the repository owner has the right to distribute. Third-party course content and assets remain subject to their respective rights and licenses.
