# Sources and coverage

Check course coverage, find original timestamps, or verify a claim. Partial or failed sources are listed explicitly.

## Course sources

| Source | Creator | Platform | Coverage | Notes |
|---|---|---|---|---|
| [RUST Full Course in 4 Hours [FREE]](https://www.youtube.com/watch?v=7eInvwz7m7U) | Cloud X Berry | youtube | complete | — |

## Course accounting

- Course coverage: **complete**
- Inputs checked: 1
- Inspection reports: 1

| Item | Kind | Status | Coverage | Source ID |
|---|---|---|---|---|
| RUST Full Course in 4 Hours [FREE] | active-source | accessible | complete | youtube-7eInvwz7m7U |
| RUST Full Course in 4 Hours [FREE] | inspection-entry | accessible | — | youtube-7eInvwz7m7U |


## Claim timestamps

- `claim-cxb-parcels-progression` — The course uses CXB Parcels as one continuous project evolving from fn main labels to weights, statuses, file logs, and concurrent scanners. _(high, observed; [RUST Full Course in 4 Hours [FREE] 01:09-02:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=69) (speech+visual))_
- `claim-rust-speed-and-check-gate` — Rust matches C/C++ execution speed while checking memory usage at compile time before the program runs. _(high, observed; [RUST Full Course in 4 Hours [FREE] 00:10-00:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10) (speech+visual))_
- `claim-rust-origins-adoption` — Rust began in 2006 as Graydon Hoare's project, reached 1.0 in 2015, and runs in Android, Windows, the Linux kernel, browsers, cloud, and CLIs. _(high, observed; [RUST Full Course in 4 Hours [FREE] 06:34-06:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=393) (speech+visual))_
- `claim-use-after-free-c-vs-rust` — Manual C memory management risks silent use-after-free bugs (dispatch.c/labels.c reading reused slot 0x40), GC adds runtime overhead, and Rust checks ownership at compile time with no GC. _(high, observed; [RUST Full Course in 4 Hours [FREE] 04:15-06:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=254) (speech+visual))_
- `claim-when-to-use-rust-and-limits` — Choose Rust when speed, crashes, or security matter; use Python/JS for quick scripts/notebooks, remember rustc does not catch business-logic mistakes, and isolate rare unchecked code in unsafe. _(high, observed; [RUST Full Course in 4 Hours [FREE] 06:56-07:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=416) (speech+visual))_
- `claim-first-program-entry-point` — Rust programs live in .rs files starting at fn main() and use the println! macro to print lines. _(high, observed; [RUST Full Course in 4 Hours [FREE] 07:45-08:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=465) (speech+visual))_
- `claim-compile-time-vs-panic` — rustc checks types, names, and memory before creating a standalone executable, while unpreventable runtime bounds errors stop cleanly via panic. _(high, observed; [RUST Full Course in 4 Hours [FREE] 08:23-09:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=503) (speech+visual))_
- `claim-rustup-toolchain-install` — rustup installs rustc, cargo, std, rustfmt, and clippy into ~/.cargo/bin on PATH, verified via rustc --version and cargo --version in a new terminal. _(high, observed; [RUST Full Course in 4 Hours [FREE] 13:47-15:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=826) (speech+visual))_
- `claim-version-vs-edition-pinning` — Teams pin compiler versions via rust-toolchain.toml on the stable channel, whereas Cargo editions (such as 2024) select per-crate language rules. _(high, observed; [RUST Full Course in 4 Hours [FREE] 15:34-17:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=934) (speech+visual))_
- `claim-terminal-shell-prompt` — The terminal window hosts a shell (zsh, bash, or powershell) displaying a prompt ($ or %) ready for build and run commands. _(high, observed; [RUST Full Course in 4 Hours [FREE] 09:54-10:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=594) (speech+visual))_
- `claim-directory-navigation` — pwd, ls, cd <name>, and cd .. inspect and move the terminal working directory before building code. _(high, observed; [RUST Full Course in 4 Hours [FREE] 10:51-11:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=651) (speech+visual))_
- `claim-project-root-discipline` — All Cargo commands run from inside the project root directory; check pwd first when missing-file errors occur. _(high, observed; [RUST Full Course in 4 Hours [FREE] 13:20-13:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=800) (speech+visual))_
- `claim-manual-rustc-and-path-pitfalls` — Run ./main because current directories are omitted from PATH; open a new terminal for command not found and cd into the file folder for os error 2. _(high, observed; [RUST Full Course in 4 Hours [FREE] 11:39-13:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=698) (speech+visual))_
- `claim-rust-analyzer-and-playground` — rust-analyzer supplies inline errors, hover types, jump-to-definition, and completions in editors, while Rust Playground supports quick experiments without a local REPL. _(high, observed; [RUST Full Course in 4 Hours [FREE] 17:53-19:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1073) (speech+visual))_
- `claim-comments-syntax` — Rust supports // line comments explaining why, /* ... */ block comments, and /// documentation comments rendered by Cargo. _(high, observed; [RUST Full Course in 4 Hours [FREE] 19:40-20:32](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1180) (speech+visual))_
- `claim-cargo-check-pipeline-and-release` — cargo check validates syntax, types, and borrows faster by skipping machine-code generation, while cargo build --release is required for benchmarking or shipping. _(high, observed; [RUST Full Course in 4 Hours [FREE] 22:46-24:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1366) (speech+visual))_
- `claim-five-step-error-reading` — Read Rust compiler diagnostics top-to-bottom in five steps, fix the first error first, verify help: hints against domain intent, and never ignore warnings. _(high, observed; [RUST Full Course in 4 Hours [FREE] 24:36-27:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1475) (speech+visual))_
- `claim-module1-toolchain-recap` — Module 1 anchors compile-time safety, terminal/PATH execution of rustc binaries, and rustup release/edition management. _(high, observed; [RUST Full Course in 4 Hours [FREE] 27:59-28:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1679) (speech+visual))_
- `claim-immutability-shadowing-and-cents` — let bindings are immutable by default (E0384 without mut), shadowing can change types, weights use whole grams (u32), and money uses whole cents instead of f64. _(high, observed; [RUST Full Course in 4 Hours [FREE] 30:33-37:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1832) (speech+visual))_
- `claim-cents-div-mod-pattern` — Integer division (price / 100) and modulo remainder (price % 100) with :02 format whole cents into $dollars.cents. _(high, observed; [RUST Full Course in 4 Hours [FREE] 36:56-37:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2215) (speech+visual))_
- `claim-overflow-and-try-from` — Integer overflow panics in dev builds but wraps silently in --release; use checked_add/saturating_add/wrapping_add and prefer try_from over truncating as casts. _(high, observed; [RUST Full Course in 4 Hours [FREE] 35:40-48:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2139) (speech+visual))_
- `claim-match-inclusive-ranges-and-exhaustiveness` — match evaluates inclusive range arms (0..=999, 1_000..=4_999, 5_000..=19_999, _) top-to-bottom and enforces exhaustiveness (E0004), while trailing semicolons turn function returns into () (E0308). _(high, observed; [RUST Full Course in 4 Hours [FREE] 38:02-42:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2282) (speech+visual))_
- `claim-prefer-functions-over-macros` — println! is a macro for variadic compile-time checked formatting, but normal fn definitions should be preferred over custom macro_rules! whenever possible. _(high, observed; [RUST Full Course in 4 Hours [FREE] 43:29-44:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2608) (speech+visual))_
- `claim-stdin-retry-loop-and-u32-validation` — Reading stdin with std::io, trimming, and matching on .parse::<u32>() inside a loop avoids InvalidDigit panics and rejects negative or decimal inputs automatically. _(high, observed; [RUST Full Course in 4 Hours [FREE] 45:21-47:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2721) (speech+visual))_
- `claim-inferred-practice-drills` — Generator-created diagnostic, overflow, match-tier, and CLI capstone drills synthesize Modules 1-2 compiler errors and CXB Parcels pricing workflows without exposing solutions. _(medium, inferred; [RUST Full Course in 4 Hours [FREE] 24:36-47:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1475) (speech+visual))_
- `claim-inferred-solutions-and-rubric` — After-attempt solutions and 100-point rubric are generator-created adaptations grounded in the course's E0308/E0384 fixes, checked_add/try_from, price_for, and stdin retry loop. _(medium, inferred; [RUST Full Course in 4 Hours [FREE] 24:36-47:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1475) (speech+visual))_
- `claim-core-principle-01` — Rust matches C/C++ speed while enforcing memory safety at compile time before execution, with zero garbage collector. _(high, observed; [RUST Full Course in 4 Hours [FREE] 04:15-06:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=254) (speech+visual))_
- `claim-core-principle-02` — Read Rust compiler errors top-to-bottom in five steps, fix the first error first, and verify help: suggestions against domain intent. _(high, observed; [RUST Full Course in 4 Hours [FREE] 24:36-27:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1475) (speech+visual))_
- `claim-core-principle-03` — Use cargo check continuously while editing (skipping machine code generation), and always pass --release before benchmarking or shipping. _(high, observed; [RUST Full Course in 4 Hours [FREE] 22:46-24:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1366) (speech+visual))_
- `claim-core-principle-04` — Variables are immutable by default unless marked mut; use shadowing when transforming a value across types. _(high, observed; [RUST Full Course in 4 Hours [FREE] 30:33-37:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1832) (speech+visual))_
- `claim-core-principle-05` — Store non-negative weights as whole grams (u32) and money as whole cents—never f64—formatting dollars only for display with / and %. _(high, observed; [RUST Full Course in 4 Hours [FREE] 36:56-37:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2215) (speech+visual))_
- `claim-core-principle-06` — Use explicit overflow methods (checked_add, saturating_add, wrapping_add) and prefer try_from over truncating as casts. _(high, observed; [RUST Full Course in 4 Hours [FREE] 35:40-48:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2139) (speech+visual))_
- `claim-core-principle-07` — match arms must be exhaustive (or use _ on wide integer types), and omitting a trailing semicolon on a function's final expression returns its value. _(high, observed; [RUST Full Course in 4 Hours [FREE] 38:02-42:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2282) (speech+visual))_
- `claim-core-principle-08` — Wrap stdin().read_line and .trim().parse::<u32>() in a loop + match so typos re-prompt cleanly and u32 rejects negatives and decimals automatically. _(high, observed; [RUST Full Course in 4 Hours [FREE] 45:21-47:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2721) (speech+visual))_

## Included visual evidence

- [Visual: Course project progression mapping CXB Parcels milestones (label, weights, status, files, scanners) to Rust concepts (fn main, struct, enum, Result, threads).](assets/cxb-parcels-progression.png) (supports `claim-cxb-parcels-progression`)
- [Visual: Side-by-side C code (dispatch.c freeing 0x40, labels.c reading 0x40) with memory stick showing CXB-2210 Tom Reed corrupted output.](assets/use-after-free-c-diagram.png) (supports `claim-use-after-free-c-vs-rust`)
- [Visual: Pipeline diagram for cargo check showing main.rs -> read (check) -> types (check) -> borrows (check) -> machine code (X).](assets/vis-07-cargo-check-pipeline.png) (supports `claim-cargo-check-pipeline-and-release`)
- [Visual: Two-frame sequence showing the full match weight inclusive-range expression (0..=999, 1_000..=4_999, 5_000..=19_999, _) and the depot price-band table.](assets/vis-08-match-price-bands-range.png) (supports `claim-match-inclusive-ranges-and-exhaustiveness`)
