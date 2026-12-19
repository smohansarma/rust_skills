# Source map

Full chronological index of ideas, examples, caveats, predictions, and open questions from the source material.

## RUST Full Course in 4 Hours [FREE]

### [00:03-00:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2) · definition · `su-001`

Rust is a programming language for building fast, reliable software, spanning from introductory programs to systems programming.

Introduces the scope of Rust and the course: from writing a first program up through systems programming.

- Speaker: Narrator
- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Establishes the baseline definition and scope of Rust at the start of the course.

### [00:10-00:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10) · claim · `su-002`

Rust matches C and C++ execution speed while checking memory usage before the program runs, catching classes of crashes and security holes during development.

Visual at 24.0s ('Checked before it runs') depicts `main.rs` (`let label = String::from("CxB-1042"); let copy = label; println!("{}", label);`) failing a compile-time `CHECK` gate before `RUN` because `label` is highlighted after being moved to `copy`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Core thesis of Rust's value proposition: zero-GC performance combined with compile-time memory safety.

### [00:27-00:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=26) · example · `su-003`

Rust is used where mistakes are expensive—operating systems, web browsers, cloud services, CLI tools, and fast modules inside programs written in other languages.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Concrete real-world application domains supporting Rust's safety-and-speed positioning.

### [00:43-01:09](https://www.youtube.com/watch?v=7eInvwz7m7U&t=43) · claim · `su-004`

Course learning goals cover reading Rust code, understanding ownership and borrowing, interpreting compiler error messages (the skill Rust developers use most), building CLI tools and servers, and calling Rust from Python.

Visual at 48.0s ('What you'll learn') shows an example snippet: `let weight = 2.5; let price = weight * 4.0; println!("${}", price);` producing output `$10`.

- Speaker: Narrator
- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Syllabus preview; retained as context for learner expectations and framing.

### [01:09-02:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=69) · example · `su-005`

The course uses one continuous project—CXB Parcels (a parcel depot tracking system)—growing from printing a parcel label to handling weights/prices, statuses, file logs, concurrent scanners, a web tracking service, and profiling.

Visuals at 96.0s and 120.0s show project progression from `main.rs` and `parcel.rs` (`CXB-1042`, `2.4 kg`, `$8.40`) across milestones: `fn main` (label) -> `struct` (weights) -> `enum` (status) -> `Result` (files) -> `threads` (scanners). Each Rust concept is introduced when a project requirement demands it.

- Speaker: Narrator
- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Running example domain context used throughout the course.

### [02:06-02:29](https://www.youtube.com/watch?v=7eInvwz7m7U&t=126) · claim · `su-006`

Rust's reputation for being hard to learn comes mainly from a few new ideas (such as ownership), which the course addresses by showing incremental code, outputs, common mistakes, and compiler messages.

Visual at 144.0s ('Hard to learn?') highlights `ownership` as the foundational block behind Rust's learning reputation.

- Speaker: Narrator
- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Pedagogical framing explaining how difficult concepts are paced.

### [02:29-02:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=149) · qualification · `su-007`

Prior coding experience in another language helps but is not required; every new term is explained on first introduction.

- Speaker: Narrator
- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Audience prerequisite qualification.

### [02:39-02:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=159) · question · `su-008`

Central motivating question: Why was another programming language needed at all?

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Directly sets up Lecture 01's memory-management comparison.

### [02:46-03:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=165) · claim · `su-009`

Promotional plug for CXB Academy (ebooks, interview guides, and courses linked in the description/pinned comment).

Visual at 181.32s shows the Cloud X Berry YouTube channel page.

- Speaker: Narrator
- Importance: incidental
- Status: omitted
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Promotional sponsor/platform plug unrelated to Rust technical instruction.

### [03:06-03:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=186) · claim · `su-010`

Module 1 covers seven getting-started steps: why Rust exists, source-to-executable compilation, daily terminal commands, installing Rust and aligning team versions, where code is written, Cargo (used for almost everything), and reading compiler errors.

Visuals at 192.0s and 216.0s display a 7-step module progress bar (1: WHY, 2: BUILD, 3: TERMINAL, 4: INSTALL, 5: editor with `main.rs` / `Cargo.toml` / `target/`, 6–7).

- Speaker: Narrator
- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Module 1 table of contents and structural preview.

### [03:55-04:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=235) · claim · `su-011`

Every running program stores data in memory and must return that memory for reuse when finished; programming languages have traditionally answered who frees memory in two main ways.

Visual at 240.0s shows CXB Parcels records (`CXB-0977`, `CXB-1042`, `CXB-1310`) alongside memory slots `0x10` through `0x80` (`0x40` marked `FREE`).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Establishes the memory-reclamation problem that motivates Rust's ownership design.

### [04:15-04:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=254) · claim · `su-012`

Manual memory management (e.g., C and C++) requires programmer code to allocate and explicitly free memory; this provides speed and full control, but works safely only if nobody makes a mistake.

Visual at 264.0s ('Two main ways', card 1 for C/C++) shows `parcels.c`: `Record *rec = malloc(sizeof(Record)); print_label(rec); free(rec);` pointing to slot `0x40` (`FREE`).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Defines the manual-management baseline against which Rust is contrasted.

### [04:33-04:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=273) · definition · `su-013`

Use-after-free occurs when one part of a program frees a memory block while another part retains the old address and reads from it later, potentially reading someone else's data.

Visual at 288.0s ('People make mistakes') illustrates `use-after-free` across two C files: `dispatch.c` executes `Record *rec = 0x40; free(rec);` while `labels.c` executes `Record *rec = 0x40; print_label(rec);`, printing `To: Tom Reed` after `0x40` was reused for `CXB-2210 Tom Reed`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Primary example of a memory-safety bug prevented by Rust.

### [04:49-04:59](https://www.youtube.com/watch?v=7eInvwz7m7U&t=288) · definition · `su-014`

Double free (freeing the same memory twice) and out-of-bounds writes (writing past the end of a memory block and overwriting adjacent data) are two other classic manual memory mistakes.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Enumerates related memory corruption classes alongside use-after-free.

### [04:59-05:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=298) · reason · `su-015`

Memory bugs can cause crashes, silent corruption (continuing to run with wrong data unnoticed), or security takeovers by attackers.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Explains why manual memory mistakes are high-severity defects rather than benign bugs.

### [05:06-05:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=305) · claim · `su-016`

Studies by Microsoft (2019) and Google's Chrome team (2020) both reported that most of their serious security bugs came from memory mistakes.

Visuals at 307.33s and 312.0s show cards labeled 'Microsoft 2019' and 'Chrome team 2020'; exact percentage figures were not yet revealed at the 312.0s periodic frame and are not stated in speech.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Empirical industry evidence supporting the prevalence of memory-safety vulnerabilities.

### [05:18-05:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=317) · claim · `su-017`

Automatic runtime memory management uses a garbage collector (Java, Go, C#) or reference counting with a backup collector (Python) running alongside the program to free unused memory, eliminating most manual memory bugs.

Terminology normalization: auto-captions transcribed 'Java, Go, and C', whereas visual `99d3e436281a64d2020aec39` at 336.0s explicitly displays the Java, Go, and C# logos.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Defines the second baseline memory model (garbage collection) contrasted with Rust.

### [05:40-05:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=339) · qualification · `su-018`

Garbage collection incurs runtime overhead—extra background work, short pauses, and higher memory consumption—which is fine for most apps but significant for browsers or operating systems.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Explains why GC alone does not satisfy systems-programming constraints.

### [05:51-06:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=351) · claim · `su-019`

Rust takes a third path with no garbage collector: the compiler (which turns code into runnable machine code) checks ownership rules before execution, refuses to compile code that could use freed memory, frees memory at compile-time-determined points, and also prevents common concurrency bugs.

Visual at 360.0s ('Rust takes a third path') shows the garbage-collector truck crossed out (`X`) while the Rust compiler box determines when `parcel` (`0x20`) and `route` (`0x50`) are freed. Thus Rust combines C-like speed and control with verified memory safety and concurrency safety.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Core architectural explanation of how Rust achieves memory safety without a garbage collector.

### [06:34-06:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=393) · claim · `su-020`

Rust began as Graydon Hoare's personal project in 2006, gained Mozilla backing, reached version 1.0 in 2015, and is now used in Android, Windows, the Linux kernel, browsers, cloud services, and CLI tools.

Terminology normalization: auto-captions rendered Graydon Hoare's first name as 'Graden'. Visual at 408.0s shows 'Where you'll find Rust' starting with Android.

- Speaker: Narrator
- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Historical provenance and production adoption evidence.

### [06:56-07:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=416) · counterpoint · `su-021`

Rust should not be used for everything: it takes longer to learn and longer to compile than most languages, so Python or JavaScript are usually faster choices for quick scripts, data notebooks, or simple websites.

Visual at 432.0s ('Rust for everything? No.') shows a skill-vs-time curve (Python rising faster initially than Rust), longer Rust build time vs Python, and three counter-examples: `rename.py` (Python), a data chart (Python), and a simple web page (JS).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Essential boundary/trade-off warning preventing dogmatic tool choice.

### [07:15-07:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=435) · qualification · `su-022`

Rust does not catch every bug: business-logic mistakes (such as a wrong pricing rule) still compile without complaint, though Rust eliminates most hard-to-find memory mistakes.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Clarifies the exact boundary of Rust's compile-time guarantees.

### [07:27-07:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=447) · qualification · `su-023`

Rust allows opting out of certain compiler checks for rare low-level cases via `unsafe` code.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Important qualification on how Rust handles low-level escape hatches.

### [07:34-07:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=454) · recommendation · `su-024`

Use Rust where speed matters, crashes are expensive, or security holes would be serious.

Visual at 456.0s ('Where Rust fits best') displays icons for 'speed matters' and 'crashes are expensive'.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Actionable decision heuristic summarizing Lecture 01.

### [07:45-08:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=465) · definition · `su-025`

Rust source code is plain text saved in `.rs` files (such as `main.rs`); `fn main()` defines the `main` function (a named block of code), which is where every Rust program starts running.

Visual at 480.0s shows `src/main.rs` containing `fn main() { println!("CxB Parcels CXB-1042"); }` and terminal output `CXB Parcels CXB-1042`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Defines Rust source file extension, functions, and program entry point.

### [08:10-08:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=489) · example · `su-026`

`println!` prints a line of text; the trailing `!` indicates it is a macro (code that writes more code for you), which beginners can treat as a print command.

Terminology normalization: auto-captions rendered `println!` as 'Print line with an exclamation mark'; visual at 480.0s confirms exact syntax `println!("CxB Parcels CXB-1042");`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: First Rust syntax example and macro distinction (`!` sigil).

### [08:23-08:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=503) · definition · `su-027`

The computer's processor only understands machine code (numeric instructions); Rust's compiler `rustc` reads, checks, and compiles `.rs` source into a standalone executable (e.g., `main`), a step that happens once before the program runs.

Terminology normalization: auto-captions transcribed `rustc` as 'Rust C'; visuals at 504.0s, 526.85s, and 528.0s show `main.rs` -> `rustc` -> `main` on a timeline before execution.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Explains the compilation pipeline from `.rs` text to native executable.

### [08:53-09:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=533) · distinction · `su-028`

Compiling and running occur at separate moments: misspelled names, type mismatches, and Rust's memory rules are checked by `rustc` during compilation, aborting without producing an executable so those errors never reach users.

Visual at 552.0s ('Never reaches a user') shows `main.rs` (`let weight: f64 = "2.4"; let code = "CXB-1042"; println!("{} {}", cod, weight);`) producing `$ rustc main.rs` errors `error[E0308]: mismatched types` (`src/main.rs:2:23`) and `error[E0425]: cannot find value \`cod\` in this scope` (`src/main.rs:4:23`), blocking creation of `main`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Demonstrates compile-time error prevention with concrete `rustc` diagnostics.

### [09:15-09:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=554) · definition · `su-029`

A panic is a clean runtime stop with an error message when a problem only appears while running (such as indexing the 10th element of a 3-element list), preventing out-of-bounds memory reads; most panics can later be avoided by handling errors in code.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Defines runtime panics and bounds-checking safety in contrast to compile-time errors.

### [09:37-09:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=577) · distinction · `su-030`

Unlike Python or JavaScript, which need an interpreter or engine installed on every host, a compiled Rust executable does not need Rust installed and generally runs when copied to another machine of the same system type.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Highlights standalone deployment advantage of compiled binaries.

### [09:54-10:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=594) · claim · `su-031`

Rust developers do most building and running from the terminal; even when editors offer a run button, guides, error messages, and teammates expect terminal fluency.

Visual at 600.0s ('Compile, then run') shows `$ rustc main.rs`, `$ ./main`, and output `CXB Parcels CXB-1042`.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Motivates why terminal literacy is required early in Rust.

### [10:13-10:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=612) · distinction · `su-032`

Terminal vs. shell: the terminal is the window application for typing text commands (Terminal on Mac/Linux, Windows Terminal or PowerShell on Windows), while the shell (`zsh`, `bash`, `powershell`) is the program inside that reads commands and behaves nearly identically for course purposes.

Terminology normalization: auto-captions rendered 'usually called terminal 2' (meaning 'Terminal, too') on Linux. Visual at 624.0s shows `tom - -zsh` on Mac (`tom@mac ~ %`) and `PowerShell 7.4.6` (`PS C:\Users\Tom>`) on Windows.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Clarifies terminal vs. shell across macOS, Windows, and Linux.

### [10:43-10:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=642) · definition · `su-033`

A prompt is a short line ending in a symbol such as `$` (dollar sign) or `%` (percent sign), indicating the shell is waiting for commands.

Visual at 648.0s ('The prompt') highlights `tom@mac ~ %` alongside `$` and `%` cards.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Explains how to read shell prompts in terminal examples.

### [10:51-11:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=651) · definition · `su-034`

The terminal always operates inside one folder at a time, called the working directory ('directory' means folder), and every command runs from there.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Foundational mental model needed to avoid file-not-found errors.

### [11:06-11:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=665) · example · `su-035`

Essential navigation commands: `pwd` (print working directory—shows `/` paths like `/Users/tom`, or `\` with a drive letter on Windows), `ls` (list folder contents), `cd <name>` (change directory into a folder), and `cd ..` (move up one level).

Visuals at 672.0s and 696.0s demonstrate `pwd` -> `/Users/tom`, `ls` -> `Desktop notes.txt parcels`, `cd parcels`, and `cd ..` alongside a folder tree diagram.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Core terminal navigation commands required for all subsequent lectures.

### [11:39-12:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=698) · example · `su-036`

Manual compile-and-run sequence: `cd parcels`, run `rustc main.rs` (producing `main` on macOS/Linux or `main.exe` on Windows), verify with `ls`, then run `./main` (or `.\main.exe` on Windows).

Terminology normalization: auto-captions dropped the dot in `./main` ('type /main') and rendered `.\main.exe` as 'back/main.exe'; visual at 720.0s explicitly shows `cd parcels`, `rustc main.rs`, `ls` -> `main main.rs`, and `./main` with `main.rs` containing `println!("CXB-1042 Emma Carter 2.4 kg");`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: First end-to-end terminal compilation and execution walkthrough.

### [12:12-12:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=731) · reason · `su-037`

`./main` is required instead of `main` because the shell only searches folders listed in `PATH` when given a bare command name; on macOS and Linux, the current directory is omitted from `PATH` for safety, so `./` means run the executable here.

Visual at 744.0s ('The PATH list') lists example `PATH` entries `/opt/homebrew/bin` (`brew`), `/usr/local/bin` (`node`), `/usr/bin` (`git`), `/bin` (`ls`).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Explains the `PATH` lookup mechanism behind `./` execution.

### [12:37-12:59](https://www.youtube.com/watch?v=7eInvwz7m7U&t=757) · warning · `su-038`

Beginner pitfall #1: running `rustc` in a terminal opened before installing Rust triggers `command not found` (`zsh: command not found: rustc`) because that session read `PATH` before `~/.cargo/bin` was added; open a new terminal or verify Rust's bin folder is on `PATH`.

Visual at 768.0s ('Open a new terminal') shows `zsh: command not found: rustc` alongside `~/.cargo/bin` -> `rustc` added at the bottom of `PATH`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: High-frequency installation troubleshooting step.

### [12:59-13:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=779) · warning · `su-039`

Beginner pitfall #2: running `rustc main.rs` from a fresh terminal (which starts in your home folder) produces `error: couldn't read \`main.rs\`: No such file or directory (os error 2)` when the file lives in a subfolder; fix by `cd`-ing into the right folder first.

Terminology normalization: auto-captions rendered `rustc main.rs` as 'rust cm main. RS'; visual at 792.0s ('Your file is fine') confirms exact command `rustc main.rs` and error `error: couldn't read \`main.rs\`: No such file or directory (os error 2)`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: High-frequency working-directory troubleshooting step.

### [13:20-13:30](https://www.youtube.com/watch?v=7eInvwz7m7U&t=800) · recommendation · `su-040`

Use the Up Arrow key to recall your previous command and the Tab key to autocomplete file or folder names.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Practical terminal ergonomics recommendation.

### [13:30-13:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=810) · recommendation · `su-041`

Every command in the course runs from a terminal inside the project folder (later via `cargo run` inside `cxb-parcels`); whenever a command reports it cannot find a file, check your current directory first.

Visual at 816.0s ('Check where you are first') contrasts `tom@mac parcels % rustc main.rs` (crossed out) with `tom@mac cxb-parcels % cargo run`.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Course-wide terminal habit rule.

### [13:47-14:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=826) · definition · `su-042`

Because Rust changes frequently rather than being a one-time install, you install `rustup` from `rust-lang.org` to install Rust and manage its versions.

Visual at 840.0s ('Installing Rust') depicts releases 1.96 through 1.100 alongside `rustup` and rejects 'One-time install'.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Introduces `rustup` as the official Rust toolchain manager.

### [14:08-14:32](https://www.youtube.com/watch?v=7eInvwz7m7U&t=847) · example · `su-043`

Platform installation flow: macOS/Linux users paste one command from `rust-lang.org` into the terminal (macOS may prompt for Apple's command line tools); Windows users download `rustup-init.exe` (64-bit) from `rust-lang.org/tools/install`, which prompts to install Microsoft's C++ build tools (linker and Windows API libraries) via the free Visual Studio Community installer.

Visual at 864.0s ('On Windows') preserves the exact `rustup-init.exe` prompt text (`Rust Visual C++ prerequisites`, options 1-3). Note: the exact macOS/Linux terminal install command string is not visible in the captured frames.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Covers OS-specific installation steps and native linker prerequisites.

### [14:32-15:03](https://www.youtube.com/watch?v=7eInvwz7m7U&t=871) · claim · `su-044`

`rustup` installs `rustc` (compiler), `cargo` (build tool), the standard library, `rustfmt` (formatter), and `clippy` (code checker) into `~/.cargo/bin` and adds that folder to `PATH`; open a new terminal afterward so the updated `PATH` takes effect.

Terminology normalization: auto-captions transcribed `~/.cargo/bin` as `.Cargo/bin` and omitted the names `rustfmt` and `clippy`, both of which are explicitly named in visual `a9da2490b037c3339d03bb18` at 888.0s ('One folder').

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Documents all toolchain components installed by `rustup` and their `PATH` location.

### [15:03-15:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=903) · example · `su-045`

Verify installation with `rustc --version` and `cargo --version` (e.g., `1.100.1`): major `1` has been stable since Rust 1.0, minor (`100`) increments every 6 weeks with new features/improvements, and patch (`1`) is an urgent fix release adding nothing new.

Terminology normalization: auto-captions rendered `rustc --version` as `rustc- version`; visual at 912.0s confirms `$ rustc --version` -> `rustc 1.100.1 (3f8e2a1c7 2026-11-26)` and `$ cargo --version` -> `cargo 1.100.1 (9c4d7b2e1 2026-11-19)`. Visual at 840.0s shows 6-week release dates (`1.96 JUN 26`, `1.97 AUG 7`, `1.98 SEP 18`, `1.99 OCT 30`, `1.100 DEC 11`).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Provides verification commands and explains Rust's semantic versioning and 6-week release cadence.

### [15:34-15:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=934) · definition · `su-046`

Every Rust release passes through `Nightly` (daily builds with unfinished features) and `Beta` (tested for 6 weeks) before reaching `Stable`; real work and this course use `stable`.

Visual at 936.0s ('Before it's stable') shows the three-stage pipeline: `Nightly` -> `Beta` -> `Stable`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Explains Rust release channels and recommends `stable`.

### [15:53-16:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=952) · claim · `su-047`

Updating Rust takes one command (spoken as 'Rust update', referring to `rustup update`) and is usually painless because Rust takes care to keep older code compiling.

Uncertainty note: auto-captions transcribed the command as 'Rust update' and no captured visual frame around 954s shows the exact CLI command string; inferred as `rustup update` based on context, while visual at 960.0s shows a 2019 `old_project` (`vec!["CXB-1042"]`) compiling cleanly with `cargo build` on `stable 1.100.1`.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: medium
- Origin: observed
- Modalities: speech+visual
- Note: Documents toolchain updating and Rust's backwards-compatibility guarantee.

### [16:02-16:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=961) · recommendation · `su-048`

Teams should pin their Rust version using a `rust-toolchain.toml` file in the project folder so developers and build servers use the exact same version (and `rustup` installs it automatically if missing).

Visual at 984.0s ('Write the version down') shows `cxb-parcels/rust-toolchain.toml` containing `[toolchain]\nchannel = "1.100.1"`, preventing mismatches between a developer on `1.100.1` (`ids.new_api(); // new in 1.100`) and a build server on `1.98.0`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Actionable team reproducibility practice with exact TOML configuration.

### [16:31-16:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=990) · definition · `su-049`

Rust uses **editions**—sets of language rules chosen per project (`2015`, `2018`, `2021`, `2024` in `Cargo.toml`)—to introduce larger changes without breaking old code; crates written for different editions work together in one program.

Terminology normalization: auto-captions rendered 'editions' as 'additions'; visuals at 1008.0s and 1032.0s explicitly label them `Editions` (`2015 RULES`, `2018 RULES`, `2021 RULES`, `2024 RULES`) and show `Cargo.toml` (`[package]\nname = "cxb-parcels"\nedition = "2024"`).

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Explains Rust editions and cross-edition interoperability.

### [16:56-17:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1016) · distinction · `su-050`

Version vs. edition: a **version** (e.g., `rustc 1.100.1`) is which compiler you have installed, whereas an **edition** (e.g., `edition = "2024"`) is which rule set a project asks that compiler to follow; newer compilers still understand every older edition.

Visual at 1032.0s ('Version vs edition') shows `rustc 1.100.1` supporting all four rulebooks (`2015`, `2018`, `2021`, `2024`), with `2024` marked `this course`.

- Speaker: Narrator
- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Resolves a frequent point of confusion between Rust compiler releases and language editions.

### [17:15-17:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1034) · qualification · `su-051`

This course uses the 2024 edition and was recorded on stable version 1.100.1; newer versions should run all code identically, though some compiler messages may be worded slightly differently.

- Speaker: Narrator
- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Sets version compatibility expectations for learners on newer toolchains.

### [17:27-17:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1047) · claim · `su-052`

Section wrap-up and transition to Lecture 05 (where to write Rust code, noting Rust code is plain text).

- Speaker: Narrator
- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Lecture closing transition to the next section outside this packet.

### [17:32-17:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1051) · claim · `sh01-su-001`

Rust source code is plain text (e.g., main.rs), so any text editor can open and edit it, though almost nobody writes Rust in a plain text editor in practice.

Visual frame at 1056s shows main.rs in a minimal Text Editor containing `mod parcel; use parcel::Parcel; fn main() { ... }`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [17:41-17:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1061) · reason · `sh01-su-002`

Developers use a code editor rather than a plain text editor because it syntax-highlights code for readability and provides a built-in terminal to run Cargo without switching windows.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [17:53-18:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1073) · definition · `sh01-su-003`

rust-analyzer is an official Rust language server—a background helper program used by most code editors that understands your code and surfaces compiler errors while you work.

Visual frame at 1080s shows rust-analyzer in VS Code underlining misspelled `prinln!` in red and reporting `cannot find macro 'prinln' in this scope` at `src/main.rs Ln 8, Col 5` in the Problems panel.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [18:13-18:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1093) · claim · `sh01-su-004`

rust-analyzer provides four key editor features: inline red-underline errors (typically on save) without manually running Cargo, hover type inspection, jump-to-definition, and context-aware name suggestions.

Slide at 1104s enumerates: (1) Errors, (2) Types (hovering `code` displays `let code: &str`), (3) Jump, (4) Suggest. Type inspection is especially helpful once types become long.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [18:33-18:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1112) · recommendation · `sh01-su-005`

Two common Rust editor choices are VS Code with the rust-analyzer extension and JetBrains RustRover (which includes built-in Rust support); Rust's rules are identical regardless of editor.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [18:49-19:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1129) · definition · `sh01-su-006`

The Rust Playground (play.rust-lang.org) is a zero-install web editor that compiles and runs small Rust programs on Rust's servers and displays output directly below.

Visual at 1176s shows play.rust-lang.org with RUN, Debug/Stable channel selectors, Share button, code editor, and Standard Output (`Compiling playground v0.0.1`, `CXB Parcels CXB-1042`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [19:08-19:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1147) · distinction · `sh01-su-007`

Unlike Python, Rust does not come with an interactive line-by-line prompt (REPL) because Rust compiles whole programs; developers use the Rust Playground for quick experiments instead.

Frame at 1152s contrasts a Python terminal prompt (`>>> 2 + 3` -> `5`) against Rust's whole-program compilation in the editor.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [19:21-19:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1160) · qualification · `sh01-su-008`

The Rust Playground can share small examples via a Share link, but it is limited to small programs with no local files of your own and only some popular libraries—so real work happens in a local project.

Visual at 1176s contrasts play.rust-lang.org against a local multi-file project (`Cargo.toml`, `src/main.rs`, `src/parcel.rs`).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [19:40-20:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1180) · recommendation · `sh01-su-009`

Single-line Rust comments start with `//`, causing the compiler to ignore everything to the end of the line; code shows what happens, while good comments explain why or what is planned.

Visual at 1200s shows `// Prints one CxB parcel label.`, `// tracking code`, and `// Weight is added once the depot's scale is connected.` in `main.rs`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [20:13-20:32](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1212) · definition · `sh01-su-010`

Rust also has multi-line block comments delimited by `/* ... */` and documentation comments starting with `///` that describe functions for callers and can be rendered into HTML docs by Cargo.

Visual at 1224s shows `/* CXB Parcels label printer. Runs at the depot's front desk. */` in `main.rs` and `/// Makes a new parcel for one address. pub fn new(code: &str, to: &str) -> Parcel {` in `parcel.rs`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [20:32-20:44](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1231) · claim · `sh01-su-011`

Transition concluding Lecture 05 (editors, Playground, comments) and introducing Cargo projects.

- Importance: incidental
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Lecture wrap-up and transition sentence.

### [20:44-21:07](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1243) · definition · `sh01-su-012`

Because multi-file projects with dependencies, settings, tests, and build profiles quickly outgrow manual `rustc` invocations, Rust includes Cargo as its build tool and package manager (which downloads and tracks third-party code).

Visual at 1248s depicts a real project spanning `main.rs`, `parcel.rs`, `label.rs`, and `tracking.rs`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [21:07-21:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1266) · example · `sh01-su-013`

Running `cargo new parcel_label` creates a new Rust project directory named `parcel_label` for the CXB Parcels project.

Terminal frame at 1272s shows `$ cargo new parcel_label`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [21:20-21:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1280) · definition · `sh01-su-014`

`Cargo.toml` is a human-readable manifest file describing the project (`[package]` name, version, and edition '2024') and a `[dependencies]` section listing external code used by the project.

Visual frame at 1296s shows `Cargo.toml`: ```toml [package] name = "parcel_label" version = "0.1.0" edition = "2024" [dependencies] ``` (Note: automatic captions transcribed "edition" as "addition".)

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [21:41-21:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1301) · claim · `sh01-su-015`

`cargo new` places starter code printing `Hello, world!` inside `src/main.rs` and initializes Git (`.git` and `.gitignore`) if the directory is not already inside a Git repository.

Visual at 1296s shows folder tree: `parcel_label/.git`, `parcel_label/src/main.rs`, `parcel_label/.gitignore`, `parcel_label/Cargo.toml`. Visual at 1320s shows `fn main() { println!("Hello, world!"); }` and `$ cargo run` outputting `Hello, world!`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [21:57-22:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1317) · example · `sh01-su-016`

Running `cargo run` on the three-`println!` parcel label program prints Cargo's status lines (`Compiling`, `Finished` with the `dev` profile, `Running` the binary path) followed by the program's output.

Visual at 1344s shows exact Cargo output: `Compiling parcel_label v0.1.0 (/home/dev/projects/parcel_label)` `Finished 'dev' profile [unoptimized + debuginfo] target(s) in 0.48s` `Running 'target/debug/parcel_label'`

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [22:27-22:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1347) · recommendation · `sh01-su-017`

Cargo places build outputs in `target/` (the debug executable is `target/debug/parcel_label`), which can be executed directly without Cargo; never edit `target/` manually and keep it out of Git since Cargo regenerates it.

Visual at 1368s shows `target/debug/parcel_label` inside the project tree alongside `.gitignore`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [22:46-23:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1366) · recommendation · `sh01-su-018`

`Cargo.lock` sits beside `Cargo.toml` and records the exact resolved version of every dependency so others reproduce the same build; commit `Cargo.lock` to Git.

Visual at 1368s confirms filename `Cargo.lock` (captions transcribed `cargo.l`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [23:00-23:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1380) · distinction · `sh01-su-019`

`cargo check` runs compiler checks (parsing, type checking, borrow checking) while skipping machine code generation so it is much faster during coding; `cargo build` compiles without running; `cargo run` builds and runs.

Diagram at 1392s shows `cargo check`: `main.rs -> read (✓) -> types (✓) -> borrows (✓) -> machine code (✗)`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [23:23-24:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1403) · warning · `sh01-su-020`

Never benchmark or ship the default `dev` profile build: `dev` builds fast with debug info and unoptimized machine code, whereas `cargo build --release` uses the `release` profile to optimize machine code into `target/release/`.

Visual at 1440s shows `$ cargo build --release` -> `Finished 'release' profile [optimized] target(s) in 1.92s`, with example comparison: `dev` (build 0.48s, run 4.80s) vs `release` (build 1.92s, run 0.40s) at `target/release/parcel_label`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [24:05-24:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1445) · recommendation · `sh01-su-021`

Recommended daily Cargo workflow: run `cargo check` while editing, `cargo run` to try the program, and `cargo build --release` when ready to measure speed or ship.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [24:20-24:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1460) · claim · `sh01-su-022`

In Rust you spend more time reading compiler errors than in most languages because the compiler catches problems before users do, and its error messages are highly helpful once you know how to read them.

Visual at 1464s shows `main.rs` -> rustc -> `error[E0308]: mismatched types` and `error[E0425]: cannot find value`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [24:36-25:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1475) · example · `sh01-su-023`

Writing `let weight: u32 = "1200";` produces a type mismatch caught by `cargo check`: `u32` specifies an unsigned whole number (>= 0), while anything in double quotes is text (`&str`), not a number.

Visuals at 1488s and 1512s show `src/main.rs`: ```rust fn main() { let weight: u32 = "1200"; println!("CXB-1042 {} g", weight); } ``` contrasting `1200` (number) vs `"1200"` (text).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [25:15-26:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1515) · definition · `sh01-su-024`

A Rust compiler error has structured parts: header (`error[E0308]: mismatched types`), location (`--> src/main.rs:2:23`), code snippet with `^^^^^^` (`expected 'u32', found '&str'`), secondary `---` annotation (`expected due to this` on `u32`), and `rustc --explain E0308` hint.

Visuals at 1536s, 1560s, and 1584s show the exact `cargo check` terminal output: `error[E0308]: mismatched types` `--> src/main.rs:2:23` `let weight: u32 = "1200";` ` --- ^^^^^^ expected 'u32', found '&str'` ` | expected due to this` `For more information about this error, try 'rustc --explain E0308'.` `error: could not compile 'cxb-parcels' (bin "cxb-parcels") due to 1 previous error` Also notes `&str` is the type Rust assigns to quoted text literals.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [26:33-26:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1592) · recommendation · `sh01-su-025`

Running `rustc --explain <CODE>` (e.g., `rustc --explain E0308`) displays a detailed explanation of the compiler error code along with small examples.

Visuals at 1536s-1632s confirm exact command `rustc --explain E0308` (captions transcribed `rust c--explain e0308` and `d-explain`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [26:38-26:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1598) · reason · `sh01-su-026`

Rust does not automatically coerce quoted text like `"1200"` into a number because implicit guesses can introduce silent bugs; you must remove the quotes (`let weight: u32 = 1200;`) to state your intent explicitly.

Visual at 1608s illustrates ambiguous coercions (`"1,200" -> 1`, `"12.00" -> 12`, `"1200" -> 12`) with a bug icon.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [26:58-27:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1617) · recommendation · `sh01-su-027`

Read Rust compiler errors in a five-step order: (1) error kind and code, (2) file/line/column location, (3) exact spot carets, (4) secondary labels explaining why, and (5) `rustc --explain <CODE>` if needed.

Slide at 1632s shows numbered checklist: 1. What kind (`E0308 mismatched types`), 2. Where (`src/main.rs line 2 · col 23`), 3. The spot (`expected u32 found &str`), 4. Why (`--- marks u32 expected due to this`), 5. More info (`rustc --explain E0308`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [27:14-27:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1634) · recommendation · `sh01-su-028`

When multiple compiler errors appear, fix the first error and re-run `cargo check`, because one root mistake often triggers several cascading errors further down.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [27:24-27:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1643) · qualification · `sh01-su-029`

Compiler `help:` suggestions are usually good, but verify that the suggested fix matches your domain intent—the compiler knows Rust's rules, not what your program is supposed to compute.

Visual at 1656s demonstrates `let price: f64 = 12;` failing with `error[E0308]` (`expected 'f64', found integer`) and `help: use a float literal` (`let price: f64 = 12.0;`), contrasting `help: 12.0 ≠ meant: 12.50` on the parcel label.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [27:38-27:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1658) · warning · `sh01-su-030`

A compiler warning means the code builds, but something looks suspicious (such as an unused variable); do not ignore warnings because they often point to real bugs.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [27:50-27:59](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1670) · analogy · `sh01-su-031`

Treat each Rust compiler error as a note from a thorough reviewer who checked every line, reading it slowly from top to bottom.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [27:59-28:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1679) · distinction · `sh01-su-032`

Why Rust exists: manual memory management in languages like C leads to crashes and security holes, while garbage collectors fix most of those bugs at the cost of runtime overhead; Rust enforces memory rules at compile time so programs stay both fast and safe.

Recap of Module 1 Lecture 01 (`Why build another language?`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [28:21-28:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1701) · claim · `sh01-su-033`

`rustc` compiles source code (`main.rs`) into an executable (`main`) from the terminal, where `pwd`, `ls`, and `cd` show/change location, the shell locates programs via `PATH`, and missing-file errors usually mean being in the wrong folder.

Visual at 1704s shows `main.rs (your code) -> rustc (compiles it) -> main (the program)`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [28:39-28:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1718) · claim · `sh01-su-034`

Rust is installed with `rustup`: a new stable release ships every 6 weeks (with patch/fix releases as the third digit, e.g., `1.100.1`), teams can pin a toolchain version in `rust-toolchain.toml`, and Rust editions (new projects use `2024`) are separate from compiler versions.

Visual at 1728s shows stable releases `1.98` (Sep 18) -> `1.99` (Oct 30, 6 weeks) -> `1.100` (Dec 11, 6 weeks), version `1.100.1` (`fix release`), and `rust-toolchain.toml`: ```toml [toolchain] channel = "1.100.1" ``` (Captions transcribed `rust-toolchain.l` and `Additions`.)

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [28:54-29:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1733) · claim · `sh01-su-035`

Recap of Lectures 05–07: write code with rust-analyzer, test ideas in the Playground, write 'why' comments, use Cargo (`check`, `run`, `--release`), and read compiler errors top-to-bottom.

- Importance: contextual
- Status: merged
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Summary recap of topics already captured in full detail in Sections 0–2.
- Merged into: `sh01-su-021`

### [29:14-29:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1753) · claim · `sh01-su-036`

Module 2 roadmap: turns the CXB Parcels label into a front-desk pricing tool covering variables and immutability, number types/overflow/money, `if`/`match`/three loops, functions and `println!` as a macro, and reading/validating user input.

Visual at 1776s previews unsigned integer types and ranges (`u8`: 0 to 255 with 256 overflow marker, `u16`: 0 to 65,535, `u32`: 0 to 4,294,967,295, `u64`: 0 to 18 quintillion) alongside a `$12.50` price tag.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Module 2 forward-looking roadmap; only Lecture 08 appears in this bounded packet.

### [29:55-30:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1794) · definition · `sh01-su-037`

A variable is a name bound to a value using `let` (e.g., `let weight = 1200;` binds `weight` to `1200` for a weighed parcel).

Visual at 1800s shows CXB Parcels front desk scale displaying `1200 g`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [30:18-30:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1818) · definition · `sh01-su-038`

Type inference means Rust deduces a variable's exact type at compile time when omitted—for `let weight = 1200;`, Rust infers `i32` without requiring a type annotation.

Visual at 1824s shows rust-analyzer inlay hint `let weight : i32 = 1200;`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [30:33-30:59](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1832) · claim · `sh01-su-039`

Every Rust variable is immutable (cannot change) by default unless marked `mut` after `let`; reassigning an immutable variable triggers `error[E0384]: cannot assign twice to immutable variable`.

Visual at 1848s shows: ```rust fn main() { let weight = 1200; weight = 1350; } ``` and `cargo check` reporting `error[E0384]: cannot assign twice to immutable variable 'weight'` at `src/main.rs:3:5`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [30:59-31:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1859) · reason · `sh01-su-040`

Immutability by default makes long functions easier to reason about because readers can trust most names keep their initial value, and only `mut`-marked bindings can change.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [31:10-31:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1870) · definition · `sh01-su-041`

Shadowing reuses an existing variable name with a new `let` binding (e.g., `let weight = weight + 50;`), creating a brand-new variable that hides the previous one from that point onward.

Visual at 1872s starts with `let weight = 1200;` and diagram `weight -> 1200`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [31:26-31:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1886) · distinction · `sh01-su-042`

Unlike `mut`, shadowing can change the type of a variable—useful when transforming a value across representations, such as parsing text `&str` weight into `u32`.

Visual at 1896s shows exact code: ```rust let weight = "1250"; // &str let weight: u32 = weight.parse().unwrap(); ```

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [31:38-32:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1897) · definition · `sh01-su-043`

`const` declares a constant that can never change (e.g., max parcel weight 30,000 g); it must always include an explicit type annotation, uses uppercase names by convention, and supports `_` digit separators (`30_000`) ignored by Rust.

Note: automatic captions rendered the spoken 30,000 example as `30_000000`; exact `const` code line was between sampled periodic frames (1896s and 1920s).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [32:00-32:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1919) · definition · `sh01-su-044`

`bool` is a primitive type holding `true` or `false` (e.g., whether a parcel is `fragile`).

Visual at 1920s illustrates `fragile -> false`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [32:08-32:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1928) · definition · `sh01-su-045`

`char` is a single Unicode character written in single quotes, supporting letters from any language as well as emojis.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [32:17-32:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1937) · definition · `sh01-su-046`

A tuple groups a fixed number of values that may have different types (e.g., `let parcel: (i32, bool) = (1250, true);`), accessed by `.0`/`.1` position or destructured into named variables in one `let`.

Visual at 1944s shows `let parcel : (i32, bool) = (1250, true);` (captions transcribed `tupil`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [32:37-32:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1957) · distinction · `sh01-su-047`

Unlike a tuple, an array holds a fixed number of values that must all share the same type (e.g., `let shelf: [u32; 3] = [1250, 800, 2100];`), indexed with square brackets starting at `0` (`shelf[0]` to `shelf[2]`).

Visual at 1968s shows `let shelf: [u32; 3] = [1250, 800, 2100];` with shelf slots 0 (`1250`), 1 (`800`), 2 (`2100`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [32:58-33:28](https://www.youtube.com/watch?v=7eInvwz7m7U&t=1978) · warning · `sh01-su-048`

Out-of-bounds array indexing is caught at compile time when using a constant index, or triggers a runtime panic (`index out of bounds` showing length and index) when computed dynamically—preventing C-style silent out-of-bounds memory reads.

Visual at 1992s shows: ```rust let shelf: [u32; 3] = [1250, 800, 2100]; let slot = scan_slot(); // returns 3 let x = shelf[slot]; ``` (Captions transcribed `Russ` for `Rust`.)

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [33:28-33:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2008) · claim · `sh01-su-049`

Recap of Lecture 08 (`let`, `mut`, `()` tuples, `[]` arrays) and transition to Lecture 09 on Rust number types.

Visual at 2016s summarizes: Name values (`let`), Choose what changes (`mut`), Group them (`( ) [ ]`).

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Lecture summary and transition to next lecture outside this packet.

### [33:35-33:47](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2015) · claim · `u01-number-type-purpose`

Every number in Rust has a type that determines its memory footprint and the range of values it can hold.

Every numeric value in Rust is statically typed; that type controls both how many bytes/bits of memory it occupies and its valid numeric range.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [33:47-34:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2026) · distinction · `u02-unsigned-vs-signed-families`

Whole numbers come in unsigned (u*) and signed (i*) families, with the bit width following the prefix.

Unsigned types (`u8`, `u16`, `u32`, `u64`, `u128`) start with `u` and cannot hold negative numbers (e.g., `u8` holds 0 to 255; `u32` holds up to ~4 billion). Signed types (`i8`, `i16`, `i32`, `i64`, `i128`) start with `i` and can hold negative values. The number after the letter is the bit width.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [34:10-34:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2049) · claim · `u03-default-integer-type-i32`

When context does not constrain an integer literal's type, Rust defaults to i32.

If nothing in the surrounding code specifies which integer type to infer, Rust picks `i32`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [34:14-34:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2053) · definition · `u04-usize-architecture-indexing`

usize matches the computer's pointer/architecture bit width (64 bits on most systems) and is used for lengths and collection positions.

Shown visually with a 64-bit PC (16 GB memory), a 64-bit grid, and a 5-slot parcel shelf (`0`..`4`) where `length: 5` and `position: 2` use `usize`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [34:26-34:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2066) · definition · `u05-f64-floating-point-definition`

Rust uses f64 (floating point) for numbers with decimal points.

For numbers requiring a decimal point, `f64` is introduced where `f` stands for floating point.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [34:33-34:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2073) · recommendation · `u06-weight-in-whole-grams-u32`

Store non-negative physical quantities as scaled integers when possible, such as parcel weight in whole grams using u32 instead of kilograms as a float.

Because parcel weights are never negative and never reach 4 billion grams, `weight: u32` storing whole grams (e.g., `1250 g` instead of `1.25 kg`) is preferred over floating-point kilograms.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [34:49-35:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2089) · warning · `u07-float-precision-warning-for-money`

Floating-point types like f64 cannot store most decimal fractions exactly (0.1 + 0.2 produces 0.30000000000000004), making them buggy for money.

Adding `0.1` and `0.2` as `f64` values yields `0.3` followed by many zeros and a `4`, which creates real financial bugs for prices.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [35:11-37:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2111) · recommendation · `u08-money-stored-as-whole-cents`

Store monetary amounts as whole cents in an integer type (e.g., 450 cents for $4.50) and convert to dollars only for display.

Visual frames confirm `let price: u32 = 450;` represents `$4.50` (note: auto-captions mis-transcribed '450 cents' as '$4.50' at 2115s).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [35:22-35:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2122) · definition · `u09-integer-overflow-definition`

Integer overflow occurs when a calculation produces a value above the maximum capacity of its integer type.

Illustrated by counting parcels in a `u8` (8 bits, max 255): when parcel #256 arrives, 256 requires a 9th bit (`1 00000000`) that does not fit in `u8`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [35:40-48:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2139) · warning · `u10-overflow-dev-vs-release-behavior`

In dev builds integer overflow panics, whereas in release builds it silently wraps around to zero by default.

In dev mode Rust panics with 'attempt to add with overflow'. In release mode (`--release`), overflow checks are omitted by default so a `u8` wraps around to `0` like a trip odometer—a subtle, hard-to-find bug.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [35:58-36:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2157) · recommendation · `u11-explicit-overflow-methods`

Use checked_add, saturating_add, or wrapping_add to make overflow behavior explicit in code.

On-screen example with `let count: u8 = 255;`: `count.checked_add(1)` returns `Option<u8>` (`None` on overflow); `count.saturating_add(1)` clamps at `255`; `count.wrapping_add(1)` intentionally wraps to `0`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [36:08-36:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2167) · qualification · `u12-none-forward-ref-module-5`

checked_add returns None when overflow occurs; handling None is covered later in Module 5.

Explicit curriculum boundary noting that `None` handling is deferred to Module 5.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [36:23-36:30](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2183) · claim · `u13-no-implicit-numeric-coercion`

Rust never implicitly converts or mixes distinct number types in arithmetic; adding u64 and u32 is a compile error.

Shown on screen: `let weight: u32 = 1250; let total: u64 = 5000; let sum = total + weight;` fails to compile.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [36:30-36:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2189) · warning · `u14-as-cast-truncation-warning`

The as operator converts numeric types without failing, silently truncating extra bits when narrowing (e.g., 300u16 as u8 yields 44).

Widening like `weight as u64` succeeds safely, and `200 as u8` equals `200`, but narrowing `let big: u16 = 300; let small = big as u8;` cuts off upper bits and prints `44` via `cargo run`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [36:48-36:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2208) · recommendation · `u15-try-from-safe-conversion`

Only use as when the value is guaranteed to fit; otherwise use try_from, which reports an error if conversion overflows the target type.

Slide title 'Or try_from' paired with speech guidance to prefer `try_from` over `as` whenever fit is uncertain.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [36:56-37:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2215) · claim · `u16-integer-division-and-remainder`

Dividing two integers yields an integer quotient with any remainder dropped (7 / 2 == 3), while % computes the remainder (7 % 2 == 1).

Integer division truncates fractional parts rather than producing a float, and the modulo operator `%` retrieves the leftover remainder.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [37:11-37:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2230) · example · `u17-printing-cents-with-div-mod`

Integer division and remainder format whole cents as dollars: price / 100 gives dollars and price % 100 gives cents.

On-screen code: `let price: u32 = 450; let dollars = price / 100; let cents = price % 100; println!("${dollars}.{cents:02}");` formats 450 cents as `$4.50`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [37:26-38:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2245) · distinction · `u18-if-requires-bool-condition`

Rust requires if conditions to evaluate to a bool; unlike Python or JavaScript, numbers are not truthy so `if weight` is a compile error.

On-screen code: `if weight > 20_000 { label.push_str(" HEAVY"); }` compiles cleanly, contrasted against Python/JS where `23 500 -> true` whereas Rust requires a boolean comparison `weight > 20 000 -> true`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [38:02-38:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2282) · definition · `u19-if-is-an-expression`

In Rust, if is an expression that returns a value when each branch ends with an expression without a trailing semicolon.

Shown via `let handling = if weight > 20_000 { "HEAVY" } else { ... };` where omitting the semicolon after `"HEAVY"` or `"STANDARD"` yields a `&str` value.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [38:19-38:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2298) · warning · `u20-if-branches-must-match-type`

Both branches of an if expression must return the same type; mismatched types trigger compiler error E0308.

If one branch produces text and `else` produces a number, Rust rejects it with `E0308: if and else have incompatible types`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [38:35-38:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2314) · definition · `u21-match-expression-and-arms`

match compares a value from top to bottom against pattern-code pairs called arms and runs the first matching arm, replacing long else-if chains.

Each arm consists of a pattern, `=>`, and result expression/block; arms are evaluated sequentially top-to-bottom.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [38:48-39:12](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2328) · example · `u22-match-inclusive-ranges-example`

Inclusive range patterns (start..=end) match both endpoints in a match arm, illustrated by parcel pricing tiers.

On-screen code: `match weight { 0..=999 => 450, 1_000..=4_999 => 790, 5_000..=19_999 => 1490, _ => 2900 }` where `weight = 2_400` selects `790` cents.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [39:09-39:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2348) · claim · `u23-match-exhaustiveness-and-wildcard`

match must exhaustively cover every possible value of the matched type; omitting a catch-all _ arm on u32 triggers compiler error E0004.

Because `u32` spans `0` to `4_294_967_295` and the explicit range arms stop at `19_999`, the `_` wildcard arm catches everything remaining. Leaving out `_` causes `E0004` ('non-exhaustive patterns'), and the compiler reports which values are uncovered.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [39:35-39:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2375) · qualification · `u24-match-exhaustiveness-module-4-preview`

Exhaustiveness checking in match becomes a primary safety tool when parcel statuses are modeled in Module 4.

Forward reference to Module 4 enum matching.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [39:41-40:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2380) · claim · `u25-loop-break-with-value`

loop repeats unconditionally until break, and `break <value>` can return a value from the loop expression.

Useful when iteration count is not known upfront. On-screen code: `let free = loop { if shelf[slot].is_empty() { break slot } slot += 1; };` scans `["CXB-1042", "CXB-2210", "", "CXB-0977"]` and yields slot `2`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [40:05-40:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2405) · qualification · `u26-loop-shelf-assumption-qualification`

The raw index-incrementing loop assumes the shelf always contains a free slot; Module 6 covers a cleaner approach for shelves that may be full.

Without a guaranteed empty slot, incrementing `slot` would panic out of bounds; Module 6 addresses safer collection/iterator patterns.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [40:11-40:20](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2410) · definition · `u27-while-loop-definition`

while repeats a block as long as a boolean condition remains true.

Illustrated by loading parcels into a delivery van while remaining weight capacity allows.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [40:20-40:42](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2420) · distinction · `u28-for-loop-ranges-inclusive-vs-exclusive`

for iterates over ranges or collections: `1..=3` includes 3 (1, 2, 3), while `0..3` excludes 3 (0, 1, 2) to match 3-element array indices.

On-screen code: `for van in 1..=3 { println!("Van {} ready", van); }`. Without `=`, `0..3` stops before `3`, matching positions `0, 1, 2` in a 3-slot array.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [40:42-40:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2442) · recommendation · `u29-for-loop-over-array-safety`

for is the most frequently used loop in Rust; iterating directly over an array prevents out-of-bounds reads because it stops at the last item.

On-screen code: `let shelf = ["CXB-1042", "CXB-2210", "CXB-0977"]; for code in shelf { println!("{}", code); }` safely prints all three codes.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [41:04-41:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2464) · definition · `u30-function-purpose-and-syntax`

Functions give reusable code a snake_case name declared with fn, typed parameters in parentheses, and `-> ReturnType`.

On-screen example: `fn price_for(weight: u32) -> u32 { match weight { 0..=2000 => 450, _ => 820, } }`, called as `let cents = price_for(1200);`. Naming convention is lowercase with underscores.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [41:28-41:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2487) · claim · `u31-explicit-types-at-function-boundaries`

Every function parameter and return type must be explicitly annotated because Rust infers types inside functions, not at their boundaries.

Annotating types at the function signature makes the first line a clear contract of inputs and outputs.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [41:51-42:09](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2510) · claim · `u32-implicit-return-vs-early-return`

A function returns the value of its final expression without needing the return keyword; return is only needed for early exits.

In `price_for`, the trailing `match` expression produces the `u32` return value directly. Use `return` when exiting before the end of the function body.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [42:09-42:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2528) · warning · `u33-trailing-semicolon-unit-e0308-pitfall`

Ending a function's final line with a semicolon turns the expression into a statement returning unit (), triggering E0308.

On-screen example `fn double(n: u32) -> u32 { n * 2; }`: the semicolon converts `n * 2` into a statement that yields `()` (unit, meaning no value), causing `E0308: expected u32, found ()`. Removing the semicolon (`n * 2`) fixes it and returns `42` for `double(21)`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [42:49-44:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2568) · example · `u34-println-named-placeholders-and-padding`

println! supports named variables inside {} and format specifiers like :02 for two-digit zero-padded output.

For example, `println!("Price: ${dollars}.{rest:02}");` ensures `5` cents renders as `05` and `450` cents renders as `$4.50`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [43:09-43:29](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2588) · distinction · `u35-display-vs-debug-formatting`

Plain {} uses user-facing Display formatting, whereas {:?} uses developer-facing Debug formatting required for tuples and arrays.

Tuples like `let parcel = (1200, true);` and arrays lack a single user-facing Display representation, so `println!("{parcel}");` is rejected; use `{:?}` to inspect their internals during development.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [43:29-43:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2608) · reason · `u36-why-println-is-a-macro`

println! is a macro rather than a function because it accepts arbitrary argument counts/types and validates placeholder matching at compile time.

Ordinary Rust functions take a fixed number of arguments with fixed types. `println!` expands at compile time into ordinary Rust code, checking that format braces match the supplied arguments.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [43:56-44:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2636) · example · `u37-common-std-macros-vec-format`

Common built-in macros include vec! for growable lists (covered in Module 6) and format! for returning formatted text as a String.

On-screen code: `let weights = vec![1200, 800, 3100];` and `let text = format!("${dollars}.{rest:02}");`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [44:10-44:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2650) · example · `u38-declarative-macro-rules-example`

Declarative macros are defined with macro_rules!, using $var:expr placeholders and $(...),* repetition.

On-screen macro: `macro_rules! label { ($($line:expr),*) => { $( println!("| {}", $line); )* }; }`. Calling `label!("CXB-1042", "Emma Carter", "$4.50");` expands into three `println!` calls.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [44:33-44:43](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2672) · recommendation · `u39-prefer-functions-over-macros`

Prefer normal functions over custom macros whenever a function can do the job, as functions are easier to read and yield clearer errors.

Macros should be reserved for the few cases functions cannot handle (like variadic compile-time checked arguments).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [45:07-45:21](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2706) · claim · `u40-std-io-import`

Terminal I/O lives in std::io in the standard library; importing `use std::io;` lets code reference `io` directly.

Visual shows `std` containing `collections`, `io`, `env`, `net`, `fmt`, `thread`, `fs`, and `time`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [45:21-46:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2721) · example · `u41-mutable-string-and-stdin-read-line`

To read keyboard input, create a mutable growable String (`let mut weight = String::new();`) and call `io::stdin().read_line(&mut weight)`.

`read_line` waits for the user to press Enter and appends their input (including the trailing newline `\n`) into the `weight` buffer.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [45:30-45:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2730) · definition · `u42-mut-borrow-preview-module-3`

Passing &mut weight to read_line lets the function modify the variable without taking ownership, which is called borrowing (covered in Module 3).

Notes that both how `String` works internally and borrowing rules are explained in Module 3.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [45:57-46:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2756) · claim · `u43-result-enum-and-expect`

Because reading input can fail, read_line returns a Result (Ok or Err), which Rust requires handling; .expect() unwraps Ok or panics with a message.

On-screen code: `io::stdin().read_line(&mut weight).expect("Could not read input");`. Diagram shows `Ok` yielding the `weight` bytes and `Err` wrapping `io::Error`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [46:22-46:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2781) · qualification · `u44-expect-prototype-qualification-module-5`

Using .expect() is fine for an initial version, while Module 5 introduces non-panicking error-handling patterns.

Visual badge explicitly notes 'Module 5: better ways'.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [46:27-46:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2786) · example · `u45-trim-parse-and-shadowing`

Chain .trim().parse() to strip trailing newlines/spaces and parse text into a number, annotating the shadowed variable's type (`let weight: u32 = ...`).

On-screen code: `let weight: u32 = weight.trim().parse().expect("Please type a number");`. Shadowing reuses the name `weight` for the parsed `u32`, and `: u32` tells `parse()` which numeric type to produce.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [46:53-47:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2812) · example · `u46-parse-result-and-invalid-digit-panic`

parse() also returns a Result; invalid text like '1.2 kg' with .expect() panics with ParseIntError { kind: InvalidDigit }.

Terminal output shows `1200` succeeding and `1.2 kg` panicking at `src/main.rs:8:10: Please type a number: ParseIntError { kind: InvalidDigit }`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [47:15-47:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2834) · recommendation · `u47-retry-loop-with-match-on-parse`

To avoid crashing on user typos, place input reading inside a loop and match on parse()'s Result: break with the number on Ok, or print a hint and retry on Err.

Demonstrates combining `loop`, `match`, `Result`, and `break <value>` so the desk program re-prompts until valid input is entered.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [47:35-47:49](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2855) · reason · `u48-type-driven-input-validation`

Choosing u32 as the parsed target type rejects negative numbers (-5) and decimals (1.2) automatically without extra validation code.

Because `u32` only accepts non-negative whole numbers, Rust's type-driven parsing enforces domain constraints (`-5` and `1.2` both return `Err`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [47:52-48:29](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2871) · claim · `u49-module-2-recap-variables-numbers`

Module 2 recap (Part 1): variables are immutable unless mut, shadowing reuses names, tuples/arrays panic on out-of-bounds, and u32 grams/cents plus checked arithmetic prevent precision and overflow bugs.

Summarizes Lectures 07–09 (showing `let weight_g = 1200; let mut scans = 0; let code = code.to_uppercase();` and `fn total(count: u8, extra: u8) -> u8 { count + extra }` under `cargo run --release`).

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Recap summary repeating concepts already extracted in detail across Lectures 09-12 (plus earlier lectures outside this packet).

### [48:29-48:59](https://www.youtube.com/watch?v=7eInvwz7m7U&t=2909) · claim · `u50-module-2-recap-control-flow-io`

Module 2 recap (Part 2): if/match select price bands exhaustively, loop/while/for repeat work, functions return their last expression, println! formats two-digit cents, and loop+read_line validates input.

Summarizes Lectures 10–12 and transitions into Module 3 where parcel records move between desk, sorter, and van.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Recap summary repeating concepts already extracted in Lectures 10-12 and teasing Module 3.

## Relations

- `su-003` **exemplifies** `su-002` — Real-world domains (OS kernels, browsers, cloud services, CLIs) exemplify where Rust's speed and pre-run memory safety matter.
- `su-011` **answers** `su-008` — Introduces the memory-reclamation problem that motivates why Rust was created.
- `su-013` **exemplifies** `su-012` — Use-after-free in `dispatch.c` and `labels.c` exemplifies the failure mode of manual `malloc`/`free`.
- `su-014` **exemplifies** `su-012` — Double free and out-of-bounds overwrites are additional failure modes of manual memory management.
- `su-015` **explains** `su-013` — Explains the severity of memory bugs: crashes, silent corruption, and security exploits.
- `su-016` **supports** `su-015` — Microsoft and Chrome security studies back up the claim that memory mistakes cause most serious vulnerabilities.
- `su-017` **contrasts-with** `su-012` — Garbage collection frees memory automatically at runtime, contrasting with manual C/C++ deallocation.
- `su-018` **qualifies** `su-017` — Qualifies GC benefits with runtime CPU, pause, and memory overhead.
- `su-019` **answers** `su-008` — Rust's compile-time ownership checks answer why a new language was needed: memory safety without GC runtime overhead.
- `su-019` **contrasts-with** `su-017` — Rust performs memory checks at compile time with zero collector rather than at runtime.
- `su-021` **qualifies** `su-019` — Qualifies Rust adoption by noting slower learning curve and compile times for scripts, notebooks, and simple websites.
- `su-022` **qualifies** `su-002` — Clarifies that compile-time memory checking does not catch business-logic mistakes.
- `su-023` **qualifies** `su-019` — Notes `unsafe` allows bypassing selected compiler checks when strictly needed.
- `su-024` **depends-on** `su-021` — Synthesizes the best-fit rule after weighing Rust's safety/speed benefits against its learning and build-time costs.
- `su-026` **exemplifies** `su-025` — `println!` inside `fn main()` provides the first concrete code example inside `.rs`.
- `su-028` **explains** `su-027` — Explains the practical consequence of separate compile and run stages: type, spelling, and memory errors block executable creation.
- `su-029` **contrasts-with** `su-028` — Contrasts runtime panics (e.g., out-of-bounds indexing) with errors caught before running by `rustc`.
- `su-030` **supports** `su-027` — Explains why compiling to a native executable enables standalone distribution without installing Rust.
- `su-032` **explains** `su-031` — Clarifies the distinction between the terminal window and the shell running inside it.
- `su-035` **depends-on** `su-034` — `pwd`, `ls`, `cd`, and `cd ..` operate relative to the working directory concept.
- `su-036` **exemplifies** `su-027` — Demonstrates running `rustc main.rs` and `./main` in the terminal.
- `su-037` **explains** `su-036` — Explains why `./main` (not bare `main`) is needed via `PATH` resolution.
- `su-038` **depends-on** `su-037` — `command not found` after installing Rust is explained by stale `PATH` in an already-open terminal.
- `su-039` **depends-on** `su-034` — `No such file or directory (os error 2)` happens when the terminal's working directory does not match the file's folder.
- `su-044` **explains** `su-038` — Explains why a new terminal is needed after `rustup` adds `~/.cargo/bin` to `PATH`.
- `su-045` **exemplifies** `su-044` — `rustc --version` and `cargo --version` verify the tools installed by `rustup`.
- `su-046` **explains** `su-045` — Explains the Nightly -> Beta -> Stable pipeline behind Rust's 6-week releases.
- `su-048` **qualifies** `su-047` — Qualifies 'just run the latest version' by recommending `rust-toolchain.toml` to keep teammates and CI aligned.
- `su-050` **explains** `su-049` — Distinguishes installed compiler version from project-configured edition rules.
- `su-051` **qualifies** `su-050` — Specifies the course's `2024` edition / `1.100.1` baseline and notes minor message wording changes in newer compilers.
- `sh01-su-002` **explains** `sh01-su-001` — Explains why developers choose code editors over plain text editors despite Rust files being plain text.
- `sh01-su-003` **supports** `sh01-su-002` — rust-analyzer provides live compiler diagnostics inside the code editor.
- `sh01-su-004` **explains** `sh01-su-003` — Details the four concrete IDE capabilities enabled by rust-analyzer.
- `sh01-su-005` **exemplifies** `sh01-su-003` — Recommends VS Code + rust-analyzer and JetBrains RustRover as concrete editor setups.
- `sh01-su-007` **explains** `sh01-su-006` — Explains why Rust lacks a REPL and why developers use the Rust Playground for quick experiments.
- `sh01-su-008` **qualifies** `sh01-su-006` — States the boundaries of the Rust Playground (small snippets, no local files, limited crates).
- `sh01-su-010` **supports** `sh01-su-009` — Adds multi-line block comments (/* */) and doc comments (///) alongside single-line // comments.
- `sh01-su-012` **updates** `sh01-su-033` — Explains why Cargo replaces manual rustc invocations once a project has multiple files and dependencies.
- `sh01-su-013` **exemplifies** `sh01-su-012` — Demonstrates initializing a Cargo project with `cargo new parcel_label`.
- `sh01-su-014` **explains** `sh01-su-013` — Details the `Cargo.toml` manifest generated by `cargo new`.
- `sh01-su-015` **explains** `sh01-su-013` — Details `src/main.rs` and Git initialization performed by `cargo new`.
- `sh01-su-016` **exemplifies** `sh01-su-015` — Shows `cargo run` compiling and executing the parcel label program.
- `sh01-su-017` **explains** `sh01-su-016` — Explains where `cargo run` writes the compiled binary (`target/debug/`) and how to handle `target/` in Git.
- `sh01-su-018` **supports** `sh01-su-014` — Distinguishes `Cargo.lock` exact dependency pinning from `Cargo.toml` configuration.
- `sh01-su-019` **supports** `sh01-su-021` — Distinguishes `cargo check`, `cargo build`, and `cargo run` to support the daily development loop.
- `sh01-su-020` **qualifies** `sh01-su-019` — Warns that default `dev` builds are unoptimized and requires `--release` for benchmarking or shipping.
- `sh01-su-023` **exemplifies** `sh01-su-022` — Demonstrates an intentional E0308 type mismatch (`let weight: u32 = "1200";`).
- `sh01-su-024` **explains** `sh01-su-023` — Breaks down every line of the E0308 diagnostic emitted for `let weight: u32 = "1200";`.
- `sh01-su-025` **supports** `sh01-su-024` — Explains how to invoke `rustc --explain E0308` shown in the diagnostic footer.
- `sh01-su-026` **explains** `sh01-su-023` — Explains why Rust refuses implicit string-to-number coercion and shows the fix.
- `sh01-su-027` **supports** `sh01-su-024` — Codifies the 5-step reading sequence derived from the E0308 diagnostic.
- `sh01-su-028` **supports** `sh01-su-027` — Adds the practical rule of fixing the first compiler error before chasing cascading errors.
- `sh01-su-029` **qualifies** `sh01-su-027` — Qualifies compiler `help:` suggestions with the requirement to check domain intent (12.0 vs 12.50).
- `sh01-su-030` **contrasts-with** `sh01-su-022` — Contrasts compiler warnings (code builds, potential bug) with hard compiler errors.
- `sh01-su-031` **explains** `sh01-su-027` — Frames compiler errors as a helpful line-by-line reviewer to reinforce reading top-to-bottom.
- `sh01-su-038` **explains** `sh01-su-037` — Explains why `let weight = 1200;` compiles without an explicit type annotation.
- `sh01-su-039` **qualifies** `sh01-su-037` — Establishes that `let` bindings are immutable by default unless `mut` is added.
- `sh01-su-040` **explains** `sh01-su-039` — Provides the readability rationale for Rust's default immutability.
- `sh01-su-041` **contrasts-with** `sh01-su-039` — Presents shadowing (`let x = ...`) as an alternative to `mut` for updating a name.
- `sh01-su-042` **explains** `sh01-su-041` — Distinguishes shadowing from `mut` by showing shadowing can change the binding's type.
- `sh01-su-043` **contrasts-with** `sh01-su-039` — Distinguishes `const` (always immutable, requires explicit type) from `let` and `let mut`.
- `sh01-su-047` **contrasts-with** `sh01-su-046` — Contrasts homogeneous fixed-size arrays `[T; N]` with heterogeneous fixed-size tuples `(T1, T2)`.
- `sh01-su-048` **qualifies** `sh01-su-047` — Documents compile-time and runtime bounds checking on array indexing and contrasts it with C.
- `sh01-su-048` **exemplifies** `sh01-su-032` — Provides a concrete runtime bounds-check example of Rust preventing C-style out-of-bounds memory reads.
- `u02-unsigned-vs-signed-families` **explains** `u01-number-type-purpose` — Expands on how Rust's signed/unsigned prefixes and bit widths determine value ranges and memory usage.
- `u06-weight-in-whole-grams-u32` **exemplifies** `u02-unsigned-vs-signed-families` — Applies u32 (unsigned 32-bit, up to ~4 billion) to parcel weight in grams.
- `u07-float-precision-warning-for-money` **qualifies** `u05-f64-floating-point-definition` — Warns that f64 cannot represent most decimal fractions like 0.1 + 0.2 exactly.
- `u08-money-stored-as-whole-cents` **depends-on** `u07-float-precision-warning-for-money` — Integer cents storage is motivated directly by f64 decimal imprecision.
- `u17-printing-cents-with-div-mod` **supports** `u08-money-stored-as-whole-cents` — Shows how integer cents (450) are formatted into dollars ($4.50) at print time.
- `u17-printing-cents-with-div-mod` **exemplifies** `u16-integer-division-and-remainder` — Demonstrates / 100 and % 100 on integer price values.
- `u10-overflow-dev-vs-release-behavior` **explains** `u09-integer-overflow-definition` — Details the runtime consequences (panic in dev vs wrap in release) when overflow occurs.
- `u11-explicit-overflow-methods` **supports** `u10-overflow-dev-vs-release-behavior` — Provides explicit checked/saturating/wrapping methods to avoid silent release-mode wrapping.
- `u12-none-forward-ref-module-5` **leaves-unresolved** `u11-explicit-overflow-methods` — Defers handling the None value returned by checked_add to Module 5.
- `u14-as-cast-truncation-warning` **qualifies** `u13-no-implicit-numeric-coercion` — Explains that while `as` resolves type mismatches explicitly, narrowing casts silently truncate.
- `u15-try-from-safe-conversion` **contrasts-with** `u14-as-cast-truncation-warning` — Recommends fallible try_from over lossy `as` whenever fit is not guaranteed.
- `u20-if-branches-must-match-type` **qualifies** `u19-if-is-an-expression` — Constrains `if` expressions so all branches yield the same type.
- `u21-match-expression-and-arms` **contrasts-with** `u19-if-is-an-expression` — Presents `match` as a cleaner alternative to long `else if` chains for >2 branches.
- `u22-match-inclusive-ranges-example` **exemplifies** `u21-match-expression-and-arms` — Demonstrates `match` arms with inclusive weight-band ranges.
- `u23-match-exhaustiveness-and-wildcard` **qualifies** `u22-match-inclusive-ranges-example` — Explains why the catch-all `_` arm is mandatory to cover all u32 values.
- `u24-match-exhaustiveness-module-4-preview` **leaves-unresolved** `u23-match-exhaustiveness-and-wildcard` — Defers enum exhaustiveness on parcel statuses to Module 4.
- `u26-loop-shelf-assumption-qualification` **qualifies** `u25-loop-break-with-value` — Notes that the `loop` shelf search assumes a free slot exists and defers full-shelf handling to Module 6.
- `u29-for-loop-over-array-safety` **supports** `u28-for-loop-ranges-inclusive-vs-exclusive` — Recommends direct `for` iteration over arrays as safer than manual index ranges.
- `u31-explicit-types-at-function-boundaries` **explains** `u30-function-purpose-and-syntax` — Explains why parameter and return types are mandatory in fn signatures.
- `u33-trailing-semicolon-unit-e0308-pitfall` **qualifies** `u32-implicit-return-vs-early-return` — Warns that a trailing semicolon suppresses implicit expression return and produces unit ().
- `u35-display-vs-debug-formatting` **qualifies** `u34-println-named-placeholders-and-padding` — Clarifies when `{}` fails (tuples/arrays) and `{:?}` Debug formatting is required.
- `u36-why-println-is-a-macro` **contrasts-with** `u31-explicit-types-at-function-boundaries` — Contrasts macros (variadic, compile-time checked) with functions (fixed arity and types).
- `u39-prefer-functions-over-macros` **qualifies** `u38-declarative-macro-rules-example` — Advises preferring regular functions over custom `macro_rules!` unless a macro is strictly needed.
- `u42-mut-borrow-preview-module-3` **explains** `u41-mutable-string-and-stdin-read-line` — Explains `&mut weight` as mutable borrowing and defers full rules to Module 3.
- `u44-expect-prototype-qualification-module-5` **qualifies** `u43-result-enum-and-expect` — Marks `.expect()` as a temporary prototype convenience until Module 5.
- `u46-parse-result-and-invalid-digit-panic` **qualifies** `u45-trim-parse-and-shadowing` — Shows that `.parse()` returns a `Result` that panics via `.expect()` on non-numeric input.
- `u47-retry-loop-with-match-on-parse` **updates** `u46-parse-result-and-invalid-digit-panic` — Replaces `.expect()` panic with a `loop` + `match` retry pattern so typos do not crash the program.
- `u47-retry-loop-with-match-on-parse` **depends-on** `u25-loop-break-with-value` — Uses `loop` with `break <value>` to extract the valid parsed u32.
- `u48-type-driven-input-validation` **supports** `u45-trim-parse-and-shadowing` — Shows that annotating `u32` automatically rejects negative numbers and decimals during parsing.
- `u49-module-2-recap-variables-numbers` **supports** `u08-money-stored-as-whole-cents` — Recaps whole-cent and whole-gram numeric choices from Module 2.
- `u50-module-2-recap-control-flow-io` **supports** `u47-retry-loop-with-match-on-parse` — Recaps the Module 2 control-flow and input-validation capstone.
- `su-026` **explains** `u38-declarative-macro-rules-example` — Lecture 03 introduces println! as a macro; Lecture 11 shows how macro_rules! defines macros.
