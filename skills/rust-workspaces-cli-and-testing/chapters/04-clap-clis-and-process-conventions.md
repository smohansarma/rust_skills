# Declarative Clap CLIs, Streams, Exit Codes, and Multi-Binary Targets

## User Job

Replace an interactive prompt loop with a scriptable declarative `clap` CLI (`parcels`), separate data output (`stdout`) from diagnostics (`stderr`), return `ExitCode` without skipping destructors, and build a second `src/bin/scangrep.rs` utility in the same package.

## Learning Objectives

After completing this chapter, you will be able to:
- Explain why CLI subcommands replace interactive prompt loops for automation, and why `clap` (`--features derive`) replaces manual `std::env::args()` parsing.
- Model CLI subcommands with `#[derive(Parser)]`, `#[derive(Subcommand)]`, and `///` help comments.
- Separate primary output (`println!` to `stdout`) from warnings/errors (`eprintln!` to `stderr`).
- Return `std::process::ExitCode` from `main` instead of calling `std::process::exit`, preserving `Drop` destructors such as `BufWriter` flushes.
- Add secondary binaries under `src/bin/` (`scangrep.rs`), stream logs cleanly, implement grep-style `0`/`1`/`2` exit codes, and run them with `cargo run --bin scangrep -- ...`.

---

## 1. From Interactive Prompt Loops to Declarative `clap` CLIs

Interactive prompt loops (`ask("Code: ")`, `ask("Weight: ")`, `ask("City: ")`) work for humans at a terminal, but are difficult for scripts to drive. A CLI tool accepts all inputs up front as words after its name:

- `parcels add CODE WEIGHT CITY` — registers one parcel
- `parcels list` — prints all parcels
- `parcels show CODE` — prints one parcel by code

### Why `std::env::args()` Breaks Down and `clap` Solves It

`let args: Vec<String> = std::env::args().collect();` gives raw command-line strings starting with the program's own name at index `0`. Hand-parsing becomes unwieldy once help text, error messages, and type validation are required.

With `clap` (`cargo add clap --features derive`), `#[derive(Parser)]` and `#[derive(Subcommand)]` define the CLI declaratively as Rust types, using `///` doc comments as `--help` descriptions:

```rust
#[derive(Parser)]
struct Cli {
    #[command(subcommand)]
    command: Command,
}

#[derive(Subcommand)]
enum Command {
    Add {
        code: String,
        weight: String,
        city: String,
    },
    List,
    Show {
        code: String,
    },
}
```

> **Note on Intro Preview vs. Final Implementation:** The Module 9 overview slide briefly previewed `Command::Add { code: String, grams: u32 }` (`parcels add CXB-1310 5000`), whereas the full Lecture 45 implementation uses `weight: String` so `parcels-core`'s `register` function handles weight validation and error reporting uniformly. Note that `clap` field types do control CLI-level validation when numeric types are used (e.g., a `u32` field accepts `"3"` and rejects `"2.5"`). Describing the CLI as a type outlasts any single parser crate.

### Dispatching Subcommands and Generated Diagnostics

`main` calls `Cli::parse()` and dispatches on `command`:
- **`Command::Add`**: calls `register` and then `save`, printing `Registered` **only after `save` succeeds** so confirmation is never emitted if persistence fails.
- **`Command::List`**: loads and prints every parcel.
- **`Command::Show`**: looks up and prints one parcel by code.

From those derived types and `///` comments, `clap` automatically generates `--help` subcommand listings, usage lines, error diagnostics, and nonzero failure exits for missing arguments (for example, running `parcels show` without a code prints the missing argument name and usage line and exits with failure).

---

## 2. `stdout` vs. `stderr` and `ExitCode` vs. `std::process::exit`

### Stream Separation (`println!` vs. `eprintln!`)

CLI programs write primary results to **`stdout` (`println!`)** and errors or warnings to **`stderr` (`eprintln!`)**:

```rust
Ok(p) => println!("{p}"),
Err(e) => eprintln!("warning: {e}"),
```

Separating streams ensures that redirecting output to a file—such as `parcels list > parcels.txt`—writes only valid parcel records into `parcels.txt`, while warnings like `warning: record 4: weight "abc" is not a number` still appear on the terminal without corrupting the output file.

### Exit Codes and Why `main` Should Return `ExitCode`

A process exit code of **`0`** indicates success, and any **nonzero** code (`1`, `2`, ...) indicates failure, letting automation scripts branch on program outcome (for example, `nightly.ps1` checking `if ($LASTEXITCODE -ne 0) { Send-Alert "list failed" }`).

**Warning — never use `std::process::exit` when destructors matter:** `std::process::exit` terminates the process immediately **without running `Drop` destructors**. If a stack local such as `out: BufWriter<File>` still holds buffered data, `std::process::exit` discards it and leaves `report.txt` at `0` bytes. Instead, have `main` return `std::process::ExitCode` (`ExitCode::SUCCESS`, `ExitCode::FAILURE`, or `ExitCode::from(code)`), ensuring locals are dropped and flushed normally on exit.

---

## 3. Multi-Binary Targets in `src/bin/`: `scangrep`

Any `.rs` file placed in `src/bin/` becomes an independent binary target in the Cargo package alongside `src/main.rs`—for example, `cli/src/bin/scangrep.rs`.

### Streaming `scan.log` and Grep-Style Exit Codes

`scangrep` searches the depot scanner log (`scan.log`) with three key behaviors:
1. **Incremental streaming with line numbers**: Opens `scan.log` with `BufReader::lines().enumerate()`, parses each line via `parse_scan(&line)`, prints matching lines (`s.code.contains(&pattern) || s.event.contains(&pattern)`) to `stdout`, and emits a `stderr` warning with the line number on half-written/malformed lines (such as line 4 `08:41 CXB-5107`) **without stopping** the search.
2. **Grep-style `0`/`1`/`2` exit codes**:
   - `0` (`ExitCode::SUCCESS`): one or more matches found.
   - `1` (`ExitCode::FAILURE`): no matches found.
   - `2` (`ExitCode::from(2)`): operational error such as a missing file.
   This lets caller scripts distinguish "not scanned" (`1`) from "log file missing" (`2`) directly via exit code.
3. **Running secondary binaries via Cargo**: Pass `--` after `--bin scangrep` so Cargo forwards the remaining arguments to the program instead of interpreting them as Cargo flags:

```bash
cargo run --bin scangrep -- "$PATTERN" "$FILE"
```

---

## Common Misconceptions

- **Misconception**: `eprintln!` and `println!` behave identically unless you inspect the console color.
  - **Correction**: Redirection (`> parcels.txt`) captures `stdout` (`println!`) while leaving `stderr` (`eprintln!`) on the terminal, preventing warnings from corrupting piped or redirected data.
- **Misconception**: `std::process::exit(1)` is equivalent to returning `ExitCode::FAILURE` from `main`.
  - **Correction**: `std::process::exit` skips `Drop` destructors, losing buffered writes in `BufWriter<File>`, whereas returning `ExitCode` runs destructors cleanly.

---

## Retrieval & Transfer Checks (Generator-Created Adaptation)

> **Note (Inference):** The prompts below are generator-created retrieval and transfer checks derived from the source demonstrations; they are not verbatim course quiz items.

1. **Retrieval**: Why did `parcels` print `"Registered"` only after `save(...)` returned `Ok(())`, and what happens if `parcels show` is invoked with no `CODE` argument?
2. **Retrieval**: What do exit codes `0`, `1`, and `2` mean in `scangrep`, and what Cargo command runs `scangrep` with arguments from the workspace root?
3. **Transfer**: A teammate writes a new binary `src/bin/export_csv.rs` that writes rows into a `BufWriter<File>` and calls `std::process::exit(0)` on completion, producing an empty `0`-byte output file. Identify the exact bug and show how changing `main`'s signature fixes it.
