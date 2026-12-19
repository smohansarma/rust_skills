# Source map

Full chronological index of ideas, examples, caveats, predictions, and open questions from the source material.

## RUST Full Course in 4 Hours [FREE]

### [02:04:31-02:04:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7470) · prediction · `u-s46-03`

Module 7 transitions from single-file programs to modules, crates, and workspaces.

Forward pointer from Module 6 Recap to Module 7.

- Importance: incidental
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Chapter transition preview.

### [02:04:38-02:05:08](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7478) · claim · `u-s47-01`

Module 7 roadmap: split single-file code into file-backed modules with `pub`/`use` visibility, then share rules across programs via a workspace library crate.

Visual (`periodic-000312.jpg`) shows the four-step Module 7 progression (Modules, Pub and Use, Workspace, Crates.io) and `main.rs` shrinking from 178 lines to `mod` declarations.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Module roadmap overview; Lecture 34 covers Modules & Privacy while Workspaces and crates.io are in later lectures outside this packet.

### [02:05:08-02:05:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7507) · recommendation · `u-s47-02`

External crates from `crates.io` can be added with `cargo add` (e.g., `cargo add serde`), after inspecting version numbers and trustworthiness.

Visual (`periodic-000313.jpg`) shows `PS C:\cxb-parcels\parcels-core> cargo add serde` adding `serde = "1.0.228"` to `Cargo.toml`, alongside `anyhow` and `thiserror`. Full coverage belongs to Lecture 36 outside this packet.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Preview of Lecture 36 (Crates from crates.io) outside this packet.

### [02:05:16-02:05:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7515) · definition · `u-s48-01`

A Rust module is a named section of code with its own privacy boundary used to organize programs as a single file grows.

When `main.rs` holds tracking codes, parcels, pricing rules, and the desk loop across hundreds of lines, locating code is tedious and every part can access every other part.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:05:39-02:06:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7538) · claim · `u-s48-02`

Writing `mod name;` with a semicolon inside `main.rs` tells the compiler to load that module's body from `name.rs` in `src/`.

Inline `mod tracking { ... }` blocks move into dedicated files (`tracking.rs`, `parcel.rs`, `parcel_status.rs`, `parcel_error.rs`, `pricing.rs`), leaving `main.rs` with five `mod` lines and the desk loop (`periodic-000315.jpg`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:06:15-02:06:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7575) · definition · `u-s48-03`

A crate is a compilation unit whose compilation starts at its crate root (`main.rs` here); `.rs` files not declared via `mod` from the crate root are ignored silently.

Visual (`periodic-000316.jpg`) highlights `main.rs` as the crate root. A standalone `.rs` file in `src/` with no `mod` line pointing to it is never compiled and produces no warning.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:06:36-02:06:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7596) · warning · `u-s48-04`

Declaring `mod pricing;` without a matching file causes compiler error `E0583` (`file not found for module`), naming `src/pricing.rs` and `src/pricing/mod.rs`.

On-screen `cargo build` output (`periodic-000317.jpg`): `error[E0583]: file not found for module 'pricing'` with `= help: to create the module 'pricing', create file "src\pricing.rs" or "src\pricing\mod.rs"`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:06:50-02:07:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7610) · distinction · `u-s48-05`

A module with submodules (e.g., `tracking` containing `mod checks;` at `tracking/checks.rs`) places its own code in either `tracking.rs` or `tracking/mod.rs`, never both (`E0761`).

Newer Rust code prefers `tracking.rs` over `tracking/mod.rs` so editor tabs show distinct filenames (`tracking.rs`, `parcel.rs`, `pricing.rs`) instead of multiple `mod.rs` tabs (`periodic-000318.jpg`). Having both files for the same module causes error `E0761`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:07:22-02:07:44](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7641) · claim · `u-s48-06`

Module items are private by default (visible only inside their module and child modules); calling a private item from outside without `pub` triggers error `E0603`.

On-screen split editor (`periodic-000319.jpg`): `main.rs` calls `pricing::price_for(grams)` while `pricing.rs` defines `fn price_for(grams: u32) -> u32` without `pub`, yielding `E0603` ('function `price_for` is private').

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:07:44-02:07:52](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7663) · distinction · `u-s48-07`

`pub struct` leaves individual struct fields private unless marked `pub`, whereas `pub enum` automatically makes all of its variants public.

Distinguishes visibility defaults between structs (per-field opt-in) and enums (all variants public once the enum is `pub`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:07:52-02:08:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7672) · claim · `u-s48-08`

`pub(crate)` makes an item public to every module within the same crate while keeping it hidden from external crates.

Behaves like `pub` inside a single-crate binary, but once external crates depend on your code, `pub(crate)` lets you change internal helpers without breaking external callers (`periodic-000320.jpg`, `periodic-000321.jpg`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:08:01-02:08:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7681) · example · `u-s48-08b`

On-screen crate diagram labels the `pub(crate)` helper inside `parcel` as `may_go_to`, reachable from `main.rs`, `tracking`, `pricing`, `parcel_status`, and `parcel_error`, but blocked from `another crate`.

Slide `periodic-000321.jpg` ('Inside, yes. Outside, no.') shows `may_go_to` inside `parcel` in `cxb-parcels`, whereas narration calls the helper `can move to`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: visual

### [02:08:01-02:08:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7681) · example · `u-s48-08a`

Narration describes a `pub(crate)` helper on `Parcel` named `can move to` (`can_move_to`) called by `advance_to` and other crate modules.

Spoken example: 'parcel gets a helper called can move to. It answers whether the parcel may move to a given status without changing it. Advance to calls it and so can any module in the crate.'

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:08:26-02:08:41](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7705) · definition · `u-s48-09`

Absolute paths from the crate root start with `crate::` (e.g., `crate::tracking::TrackingCode`), while relative parent paths start with `super::`.

`crate::` resolves from the crate root from any module; `super::` moves one level up to the enclosing parent module (`f07a8111152f61f21f65e747`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:08:41-02:08:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7720) · example · `u-s48-10`

Inside `tracking/checks.rs`, `use super::CODE_LENGTH;` accesses the private `CODE_LENGTH` constant (`12`) in parent `tracking` because child modules can see ancestor private items.

On-screen code (`periodic-000322.jpg`): `use super::CODE_LENGTH; pub fn length_ok(text: &str) -> bool { text.len() == CODE_LENGTH }`, with diagram showing lock icon on `CODE_LENGTH = 12` inside `tracking`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:08:53-02:09:09](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7732) · definition · `u-s48-11`

`use` imports an item so it can be referenced by its short name, and `pub use` re-exports a nested item at a shorter public path.

Re-exporting with `pub use` matters most when external crates depend on your crate's public API.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:09:09-02:09:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7748) · reason · `u-s48-12`

Modules organize one binary program cleanly, but cannot share code like `TrackingCode` and pricing rules with a separate `scanner server` binary.

Visual (`periodic-000323.jpg`: 'Tidy, but locked inside one program') sets up Lecture 35 (Libraries & Workspaces).

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:09:16-02:09:37](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7755) · reason · `s49-shared-code-duplication-problem`

Duplicating shared domain rules across separate programs causes silent rule drift.

The desk program holds tracking-code parsing and price bands, which a second scanner server also needs. Copying files (tracking.rs with 'code: 5 or 6 digits', pricing.rs) into the second program leads to bug fixes landing in one copy and being forgotten in the other, causing the two programs to disagree on which tracking codes are valid.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:09:34-02:09:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7774) · recommendation · `s49-extract-shared-code-into-library`

Extract shared rules into a library crate instead of copying source files across binaries.

To eliminate divergence between the desk program and the scanner server, move shared modules such as tracking.rs and pricing.rs into a common library crate used by both executables.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:09:38-02:10:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7778) · distinction · `s49-binary-vs-library-crate`

Binary crates have main() with src/main.rs root; library crates have no main() with src/lib.rs root.

Rust crates come in two kinds, identified by Cargo via their root source file: a binary crate has a main() function, uses main.rs as its root, and compiles into a runnable executable; a library crate has no main(), uses lib.rs as its root, and exposes reusable code for other crates.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:10:00-02:10:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7799) · definition · `s49-package-definition-and-crate-limits`

A Cargo package is a folder with Cargo.toml holding at most one library crate and any number of binaries.

Each crate lives inside a package—a directory containing a Cargo.toml manifest that describes how to build it. A package may contain at most one library crate plus any number of binary crates (for example, parcel-label began as a package with one binary crate).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:10:13-02:10:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7812) · definition · `s49-workspace-definition-and-manifest`

A Cargo workspace groups multiple packages built together via a top-level [workspace] Cargo.toml.

When parcel-label grows to three packages, the project folder is renamed cxb-parcels (preserving its Git history) and becomes a workspace. Its root Cargo.toml replaces [package] with `[workspace]`, `resolver = "3"`, and `members = ["parcels-core", "parcels-cli", "parcels-server"]`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:10:39-02:10:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7838) · example · `s49-parcels-core-lib-and-pub-mod`

Moving shared modules into parcels-core requires renaming main.rs to lib.rs and marking mod declarations pub mod.

In the cxb-parcels layout, parcels-core is the library package containing src/lib.rs alongside parcel.rs, parcel_error.rs, parcel_status.rs, pricing.rs, and tracking.rs. Changing `mod` lines to `pub mod` (e.g., `pub mod parcel;`, `pub mod tracking;`) exposes all five modules to external crates.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:10:54-02:11:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7853) · claim · `s49-pub-use-reexport`

Re-exporting with `pub use` in lib.rs provides shorter import paths for downstream crates.

Adding `pub use parcel::Parcel;` in parcels-core/src/lib.rs allows consumers to import `parcels_core::Parcel` instead of writing the longer path `parcels_core::parcel::Parcel`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:11:04-02:11:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7864) · example · `s49-cli-definition-and-parcels-cli`

CLI means command-line interface; parcels-cli holds the desk loop in main.rs and names its binary `parcels`.

A CLI (Command Line Interface) is a program operated by typing commands in a terminal (such as `parcels` running `> add CXB-48213-NY 1250`). The parcels-cli package keeps the desk loop in src/main.rs and configures its Cargo.toml package/binary name so clerks invoke `parcels`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:11:20-02:11:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7880) · definition · `s49-path-dependency`

A path dependency points Cargo to a local directory on disk instead of a registry version.

Under `[dependencies]` in parcels-cli/Cargo.toml, `parcels-core = { path = "../parcels-core" }` links the adjacent workspace package directly from disk.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:11:33-02:11:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7892) · warning · `s49-hyphen-to-underscore-crate-name`

Cargo converts hyphens in package names to underscores in Rust code; writing a hyphen in a path is a syntax error.

Although the Cargo package name is `parcels-core`, Rust identifiers cannot contain hyphens. Cargo translates hyphens to underscores so Rust code writes `use parcels_core::tracking::TrackingCode;`. Typing `use parcels-core::...` is a common mistake that produces a syntax error.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:11:51-02:12:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7911) · example · `s49-pub-crate-boundary-e0624`

`pub(crate)` blocks access from other workspace packages; calling an internal helper yields E0624.

Because parcels-core and parcels-cli are separate crates, `pub(crate) fn can_move_to(&self, to: &ParcelStatus) -> bool` in parcels-core/src/parcel.rs is invisible to parcels-cli. Calling `parcel.can_move_to(&ParcelStatus::Sorted)` fails compilation with `E0624` (method `can_move_to` is private), directing callers to use the public `advance_to` method that enforces transition checks.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:12:10-02:12:30](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7929) · example · `s49-todo-macro-placeholder`

`todo!()` type-checks in any expected-value position because it diverges, letting unfinished workspace crates compile.

The third workspace member, parcels-server/src/main.rs, contains only `fn main() { todo!() }`. Because `todo!()` never returns, it satisfies any expected return type so the entire workspace compiles while parcels-core is finished first; running `cargo run -p parcels-server` panics at runtime with `not yet implemented`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:12:30-02:12:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7950) · distinction · `s49-todo-vs-unimplemented-distinction`

`todo!()` and `unimplemented!()` both panic with 'not yet implemented', but communicate different author intent.

`todo!()` signals to readers that implementation is planned and forthcoming, whereas `unimplemented!()` signals that a case is not supported with no promise that it ever will be.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:12:48-02:13:03](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7967) · claim · `s49-workspace-shared-lock-and-target`

A Cargo workspace shares a single top-level Cargo.lock and target folder across all member packages.

With one root Cargo.lock and one target/ directory at cxb-parcels, all three packages resolve to the exact same locked dependency versions and compile shared dependencies once.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:13:01-02:13:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7980) · recommendation · `s49-workspace-cargo-build-and-run-p`

Use `cargo build` at the workspace root to build all members, and `cargo run -p <package>` to run a specific binary.

When a workspace contains multiple binary packages (parcels-cli and parcels-server), plain `cargo run` is ambiguous because Cargo does not know which binary to launch; pass `-p` to select the package, e.g., `cargo run -p parcels-cli`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:13:18-02:13:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=7998) · definition · `s50-crates-io-and-serde-purpose`

crates.io is Rust's public crate registry; serde serializes and deserializes Rust values to text formats like JSON.

Rather than hand-writing a parser and writer for a full file format when saving depot parcels to disk, developers pull shared crates from crates.io (the public registry where anyone can publish and download crates). `serde` is the standard crate for converting Rust values into formats like JSON and back.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:13:46-02:14:03](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8026) · example · `s50-cargo-add-command`

`cargo add <crate>` looks up the newest version and appends it under [dependencies] in Cargo.toml.

Running `cargo add` inside parcels-core (such as `cargo add serde` or `cargo add thiserror`, as well as `anyhow` from Module 5) resolves the latest version and writes entries like `serde = "1.0.229"` and `thiserror = "2.0.21"` to parcels-core/Cargo.toml.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:14:03-02:14:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8043) · definition · `s50-semver-three-numbers`

Semantic Versioning (SemVer) encodes compatibility promises in MAJOR.MINOR.PATCH.

In a version like `1.1.0`, the third number (`PATCH`) increments for bug fixes, the middle number (`MINOR`) increments for backward-compatible new features, and the first number (`MAJOR`) increments when breaking changes may occur.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:14:26-02:14:48](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8066) · claim · `s50-caret-requirement-1x`

A plain Cargo version string is a caret (^) range by default, not an exact version pin.

Writing `serde = "1.0.5"` acts as `^1.0.5`: it permits any newer SemVer-compatible release up to, but excluding, `2.0.0` (for example, `1.0.230`, `1.4.2`, and `1.99.0` are allowed, while `2.0.0` is blocked).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:14:48-02:15:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8087) · qualification · `s50-caret-requirement-0x-qualification`

Below version 1.0.0, Cargo's caret requirement treats minor increments as potentially breaking.

Before 1.0, a minor bump is allowed to break callers, so `"0.3.1"` permits `0.3.x` patch versions (`0.3.2`, `0.3.9`) but excludes `0.4.0` and `1.0.0`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:15:01-02:15:16](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8101) · distinction · `s50-cargo-toml-range-vs-lock-and-update`

Cargo.toml declares an allowed version range; Cargo.lock pins the exact picked version until `cargo update` runs.

Cargo.lock records the exact version chosen from the Cargo.toml range (e.g., `version = "1.0.230"`) so builds stay identical across team laptops until `cargo update` advances dependencies to the newest compatible versions within their ranges and rewrites Cargo.lock.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:15:16-02:15:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8116) · definition · `s50-crate-features-and-serde-derive`

Crate features are opt-in optional modules; unenabled features are not compiled, keeping builds smaller and faster.

Crates expose optional features toggled by name. Generating serialization code for custom structs in `serde` requires enabling its `derive` feature via `cargo add serde --features derive`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:15:40-02:15:57](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8140) · warning · `s50-compile-time-code-execution-risk`

Adding a crate grants its authors build-time code execution via build scripts and procedural macros.

Trusting an external crate includes trusting code that executes on your machine during compilation: Cargo runs build scripts before compiling a crate, and procedural macros (such as those powering `derive`) also execute code at compile time.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:15:57-02:16:13](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8157) · warning · `s50-typosquatting-warning`

Beware typosquatting lookalike crate names; copy crate names from official pages or docs rather than memory.

Attackers publish lookalike crates such as `serde_jsn` (missing one letter from `serde_json`) containing arbitrary payloads. Always copy the exact crate name from its crates.io page or documentation.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:16:13-02:16:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8173) · recommendation · `s50-crate-vetting-checklist`

Vet crates on crates.io and docs.rs for downloads, recent maintenance, maintainers, source links, and docs.

Before adding a dependency, inspect its crates.io page (download counts, last release date, maintainers, and source repository link) and its documentation on docs.rs (where crates.io documentation is hosted). A crate with few downloads and no docs is not automatically malicious, but requires closer review.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:16:34-02:16:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8193) · claim · `s50-transitive-dependencies-cargo-tree`

Every crate brings transitive dependencies shown by `cargo tree`; small tasks may be better served by std or custom code.

Adding `serde` with `derive` pulls in transitive crates such as `serde_core`, `serde_derive`, `proc-macro2`, `quote`, `syn`, and `unicode-ident` (inspectable with `cargo tree -p serde`). A web framework can pull dozens of crates that you ship, so for small jobs using the standard library or a few lines of your own code may be preferable.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:16:56-02:17:26](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8215) · recommendation · `s50-cargo-audit-and-cargo-deny`

Audit Cargo.lock against RustSec advisories on every lockfile change using `cargo audit` or `cargo deny`.

Run automated checks every time Cargo.lock changes rather than once a year: `cargo audit` checks locked crate versions against the public RustSec advisory database (e.g., known vulnerable versions of `time`, `chrono`, `smallvec`), and `cargo deny` additionally enforces license policies and banned-crate lists.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:17:26-02:17:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8245) · claim · `s51-recap-modules-and-visibility`

Recap of file-backed modules, default privacy with `pub`/`pub(crate)`, and `crate::`/`super::` paths.

Summarizes how the desk program evolved from one main.rs into separate files wired with `mod`, where items stay private unless marked `pub` (with `pub(crate)` keeping `can_move_to` internal to the crate) and cross-file paths start with `crate` or `super`.

- Importance: supporting
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Recap of prior Module 7 lectures preceding this task's section slice; retained for continuity on module boundaries and visibility.

### [02:17:46-02:18:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=8265) · claim · `s51-recap-workspace-and-crates-io`

Recap of cxb-parcels workspace extraction, `serde` + `derive`, SemVer/Cargo.lock, and crate vetting.

Summarizes extracting `parcels-core` (lib.rs) into the `cxb-parcels` workspace alongside `main.rs` binaries (`parcels-cli`, and `parcels-server` behind `todo!()`), sharing one Cargo.lock and target folder, adding `serde` with `derive`, SemVer ranges vs lockfile picks, and checking a crate's name, page, and dependency tree before trusting it.

- Importance: supporting
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Module 7 recap repeating concepts already extracted with full provenance in Lectures 35 and 36.

### [02:46:43-02:46:51](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10003) · prediction · `su-recap-03`

Module 9 moves depot data into CSV files (depot.csv) and turns the parcels tool into a CLI program with tests.

Visual shows depot.csv (code,city,grams rows) feeding into parcels-cli.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Forward preview of Module 9 rather than Module 8 instructional content.

### [02:46:51-02:47:09](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10010) · claim · `m9-s0-u01`

Module 9 adds persistent file storage to the parcels app by serializing parcels to JSON with serde, loading them back safely, and handling corrupted files.

Transitioning from an in-memory program, the parcels app gains persistence via JSON serialization with serde and safe deserialization with error handling for broken files.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:47:09-02:47:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10028) · claim · `m9-s0-u02`

Module 9 converts the interactive desk program into a CLI with subcommands (parcels add, parcels list) and builds a second small binary, scangrep, to search the scanner log.

The four-part roadmap shown on screen covers: (1) Files & JSON, (2) Command Line, (3) Tests, and (4) Tooling. The CLI replaces interactive prompts with subcommands and adds scangrep for searching scanner logs.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:47:11-02:47:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10030) · example · `m9-s0-u04`

The intro slide previews #[derive(Subcommand)] enum Command { Add { code: String, grams: u32 }, List } with CLI invocation parcels add CXB-1310 5000.

Shown in main.rs - cxb-parcels in the Module 9 intro slide at 10032.0s as a preview of clap subcommands; Lecture 45 later uses weight: String instead of grams: u32 so register validates weight.

- Importance: contextual
- Status: included
- Confidence: high
- Origin: observed
- Modalities: visual+speech

### [02:47:19-02:47:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10039) · claim · `m9-s0-u03`

Module 9 introduces automated Cargo tests and standard Rust tooling (rustfmt, Clippy, and cargo doc) to keep growing code correct, formatted, checked, and documented.

Cargo runs automated tests to keep code right as it evolves, while rustfmt, Clippy, and cargo doc enforce consistent style, lint checks, and documentation.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:47:29-02:47:39](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10049) · reason · `m9-s1-u01`

Registered parcels live only in memory and disappear when the program stops, so the depot needs to persist them in a file.

Running `cargo run -p parcels-cli` registers parcels in RAM, and once `parcels-cli` stops (`Desk closed.`), that in-memory list is lost.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:47:39-02:47:56](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10058) · definition · `m9-s1-u02`

Rust's filesystem utilities live in std::fs, where fs::read_to_string reads an entire file into a String and fs::write writes text to a file.

Shown in parcels-core/src/store.rs: `fn read(path: &Path) -> io::Result<String> { fs::read_to_string(path) }` and `fn save(path: &Path, t: &str) -> io::Result<()> { fs::write(path, t) }`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:47:56-02:48:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10075) · distinction · `m9-s1-u03`

Rust models filesystem paths with two types parallel to text: Path (&Path) is a borrowed view like &str, while PathBuf owns its path like String.

Just as `&str` is a borrowed view and `String` is owned text, `&Path` is a borrowed path view and `PathBuf` is an owned path.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:48:05-02:48:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10085) · example · `m9-s1-u04`

Path::new("data").join("parcels.json") constructs an owned PathBuf using the operating system's native path separator.

In store.rs: `let dir = Path::new("data"); dir.join("parcels.json")` returns `PathBuf` and automatically inserts the right separator on each OS.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:48:19-02:48:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10098) · claim · `m9-s1-u05`

fs::read_to_string and fs::write return io::Result<T> (with io::Error); inspecting e.kind() == ErrorKind::NotFound lets load start with an empty Vec on first run while propagating real errors.

`io::Result` resolves to `Ok(String)` or `Err(io::Error)`. `e.kind()` distinguishes causes such as missing file (`ErrorKind::NotFound`) vs permission denied, allowing `load` to return `Ok(Vec::new())` when `parcels.json` does not exist yet.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:48:40-02:48:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10120) · example · `m9-s1-u06`

To read a growing log file incrementally without loading it all at once, wrap File::open(path)? in BufReader::new(file) and iterate over reader.lines().

Shown in parcels-core/src/scan.rs: `let file = File::open(path)?; let reader = BufReader::new(file); for line in reader.lines() { scans.push(parse_scan(&line?)); }`. `BufReader` reads in large blocks and yields one `io::Result<String>` per line.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:48:54-02:49:05](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10134) · definition · `m9-s1-u07`

JSON is a text format of names and values inside curly braces; converting a Rust value into text is serializing, and reading it back into Rust values is deserializing.

Serializing encodes structured Rust data as text (JSON); deserializing parses that text back into Rust types.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:49:05-02:49:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10144) · claim · `m9-s1-u08`

serde (with the derive feature) lets types describe their shape once, while format crates like serde_json handle JSON encoding and decoding.

In `parcels-core/Cargo.toml`: `serde = { version = "1", features = ["derive"] }` and `serde_json = "1"`. Decoupling data shape description from any specific format crate is the lasting design idea.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:49:18-02:49:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10158) · example · `m9-s1-u09`

Deriving Serialize and Deserialize on Parcel and ParcelStatus serializes a Parcel to a JSON object with code, weight, city, and status, and serializes data-carrying variants like OutForDelivery as objects holding their fields.

Structs map to JSON objects with named fields; enums with associated data (such as `OutForDelivery` carrying a van number) serialize as JSON objects holding the variant payload.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:49:38-02:50:01](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10177) · warning · `m9-s1-u10`

A plain #[derive(Deserialize)] on TrackingCode(String) bypasses FromStr validation and accepts arbitrary strings; #[serde(try_from = "String", into = "String")] forces deserialization through TryFrom<String> (calling .parse()) and serializes via From<TrackingCode> for String.

In `parcels-core/src/tracking.rs`, `#[derive(Serialize, Deserialize)]` alone would read `"hello"` into `TrackingCode` without calling `from_str`. Adding `#[serde(try_from = "String", into = "String")]` delegates deserialization to `impl TryFrom<String> for TrackingCode` (`s.parse()`) and serialization to `impl From<TrackingCode> for String` (`c.0`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:50:01-02:50:17](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10201) · claim · `m9-s1-u11`

Cross-field or numeric invariants like Parcel weight require the same deserialization gate: #[serde(try_from = "ParcelRecord")] deserializes an unchecked ParcelRecord first and validates the 30,000 g limit in TryFrom<ParcelRecord>.

Shown in `parcels-core/src/parcel.rs`: `#[derive(Serialize, Deserialize)] #[serde(try_from = "ParcelRecord")] pub struct Parcel { ... }`. Without this gate, a hand-edited file could load a 50,000 g parcel bypassing `register`'s 30,000 g limit.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:50:17-02:50:31](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10217) · example · `m9-s1-u12`

StoreError defines Io(io::Error) and Json(serde_json::Error) variants with From implementations for both so ? converts either disk or JSON failures.

Shown in `parcels-core/src/store.rs`: `#[derive(Debug)] pub enum StoreError { Io(io::Error), Json(serde_json::Error) }`, paired with `impl From<io::Error> for StoreError` and `impl From<serde_json::Error> for StoreError`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:50:31-02:50:44](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10230) · example · `m9-s1-u13`

When parcels.json is manually edited to drop a digit from a tracking code, loading halts with a StoreError::Json containing the parse error message plus line and column, keeping invalid data out of the program.

Demonstrates the end-to-end benefit of `#[serde(try_from = ...)]` and `StoreError`: invalid JSON data fails cleanly at load time with location metadata rather than corrupting in-memory state.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:50:44-02:51:10](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10244) · warning · `m9-s1-u14`

save wraps the file in BufWriter::new(file) to batch writes for serde_json::to_writer_pretty, and must call writer.flush()? explicitly because BufWriter's Drop silently discards any final flush error.

Shown in `store.rs`: `let mut writer = BufWriter::new(file); serde_json::to_writer_pretty(&mut writer, parcels)?; writer.flush()?;`. Because `Drop::drop` returns `()`, any write failure during automatic drop-time flushing would be lost without an explicit `writer.flush()?`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:51:10-02:51:33](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10269) · recommendation · `m9-s1-u15`

Because File::create truncates an existing file immediately, save writes to a temporary file (path.with_extension("json.tmp")) in the same folder, flushes, and replaces the target with fs::rename(&tmp, path)?.

Updated `save` in `store.rs`: `let tmp = path.with_extension("json.tmp"); let mut writer = BufWriter::new(File::create(&tmp)?); serde_json::to_writer_pretty(&mut writer, parcels)?; writer.flush()?; fs::rename(&tmp, path)?; Ok(())`. If writing or flushing fails midway, `parcels.json` preserves the last good list.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:51:33-02:51:46](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10293) · reason · `m9-s2-u01`

Interactive prompt loops are hard for scripts to drive, whereas a CLI tool accepts all inputs up front as words after its name.

The desk loop (`ask("Code: ")`, `ask("Weight: ")`, `ask("City: ")`) works for interactive human use, while CLI arguments allow non-interactive automation.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:51:46-02:52:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10306) · example · `m9-s2-u02`

The parcels CLI accepts three subcommands via arguments: parcels add CODE WEIGHT CITY, parcels list, and parcels show CODE.

`parcels add` registers one parcel, `parcels list` prints all parcels, and `parcels show` prints one parcel by code.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:52:00-02:52:19](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10320) · claim · `m9-s2-u03`

std::env::args() provides CLI arguments as strings (starting with the program's own name), but parsing them manually becomes unwieldy once help text, error messages, and type validation are required.

`let args: Vec<String> = std::env::args().collect();` exposes raw arguments where index 0 is the binary name, motivating a declarative parser library.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:52:19-02:52:52](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10338) · claim · `m9-s2-u04`

With clap (--features derive), #[derive(Parser)] struct Cli and #[derive(Subcommand)] enum Command define CLI subcommands and typed arguments declaratively, using /// comments as help text.

Installed via `cargo add clap --features derive`. `struct Cli { #[command(subcommand)] command: Command }` and `enum Command { Add { code: String, weight: String, city: String }, List, Show { code: String } }`. Field types control clap validation (e.g., `u32` accepts `"3"` and rejects `"2.5"`), while `weight` stays `String` because `register` validates it. Describing the CLI as a type outlasts any single crate.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:52:52-02:53:11](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10372) · example · `m9-s2-u05`

main calls Cli::parse() and dispatches with match: Add calls register then save (printing Registered only after save succeeds), List loads and prints every parcel, and Show looks up one parcel by code.

Ordering `save` before printing `Registered` ensures confirmation is only emitted when persistence succeeds.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:53:11-02:53:27](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10390) · claim · `m9-s2-u06`

clap automatically generates error diagnostics, usage lines, nonzero failure exits for missing arguments (e.g., parcels show), and --help subcommand listings from the derived types and doc comments.

Running `parcels show` without a code prints the missing argument name and usage line and exits with failure; `parcels --help` lists every subcommand with its `///` doc comment.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:53:27-02:53:55](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10406) · distinction · `m9-s2-u07`

CLI programs write primary results to stdout (println!) and errors or warnings to stderr (eprintln!) so redirecting output to a file keeps warnings on the terminal without corrupting the output file.

In `main.rs`: `Ok(p) => println!("{p}")` vs `Err(e) => eprintln!("warning: {e}")`. Redirecting `parcels list > parcels.txt` writes only parcels to `parcels.txt` while `warning: record 4: weight "abc" is not a number` still prints to the terminal.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:53:55-02:54:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10434) · definition · `m9-s2-u08`

A process exit code of 0 indicates success and any nonzero code (1, 2, ...) indicates failure, allowing automation scripts to branch on program outcome.

Shown on screen with PowerShell `$LASTEXITCODE` and `nightly.ps1` checking `if ($LASTEXITCODE -ne 0) { Send-Alert "list failed" }`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:54:02-02:54:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10441) · warning · `m9-s2-u09`

std::process::exit terminates immediately without running Drop destructors—losing buffered data in an unflushed BufWriter—so main should return std::process::ExitCode instead.

Returning `ExitCode::FAILURE` / `ExitCode::SUCCESS` from `fn main() -> ExitCode` ensures stack locals (such as `out: BufWriter<File>`) are dropped normally and flushed on exit, whereas `std::process::exit` leaves `report.txt` at 0 bytes.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:54:25-02:54:34](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10465) · claim · `m9-s2-u10`

Any .rs file placed in src/bin/ becomes an independent binary target in the Cargo package, such as cli/src/bin/scangrep.rs.

Demonstrates Cargo's multi-binary package convention alongside `src/main.rs`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:54:34-02:54:58](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10474) · example · `m9-s2-u11`

scangrep streams scan.log line by line with BufReader::lines().enumerate(), prints lines whose code or event matches the pattern to stdout, and warns to stderr with line numbers on malformed lines without stopping.

In `cli/src/bin/scangrep.rs`: `parse_scan(&line)` parses each line; matching lines (`s.code.contains(&pattern) || s.event.contains(&pattern)`) go to `println!`, while a half-written line like line 4 (`08:41 CXB-5107`) emits a `stderr` warning and search continues.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:54:58-02:55:15](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10497) · example · `m9-s2-u12`

scangrep mirrors Unix grep exit codes: 0 when matches are found, 1 when none are found, and 2 (ExitCode::from(2)) when an operational error such as a missing file occurs.

This convention lets caller scripts check whether a parcel was scanned directly via the exit code.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:55:15-02:55:29](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10514) · example · `m9-s2-u13`

To run a secondary binary via Cargo with arguments, pass -- after --bin scangrep (cargo run --bin scangrep -- <pattern> <file>) so Cargo forwards remaining arguments to the program.

The standalone `--` delimiter tells Cargo that everything following belongs to the target binary rather than Cargo itself.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:55:29-02:55:42](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10528) · reason · `m9-s3-u01`

Trying a CLI tool by hand verifies behavior only once, whereas automated tests re-verify it every time the code changes.

Illustrates manual testing (`cargo run -p parcels-cli -- add CXB-48213-NY 2400`) vs repeated verification across changes (`new price band`, `rename a field`, `add parcels list`, `fix the label`, `new city`, `faster parse`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:55:42-02:55:59](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10541) · definition · `m9-s3-u02`

In Cargo's built-in testing framework, a test is a zero-argument function marked #[test] that passes if it completes without panicking and fails if it panics; cargo test runs all tests in the package.

`cargo test` discovers every `#[test]` function across the package and executes them.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:55:59-02:56:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10559) · claim · `m9-s3-u03`

Unit tests typically reside at the bottom of the source file inside #[cfg(test)] mod tests { use super::*; }, compiling only during tests and gaining access to private parent items.

In `parcels-core/src/tracking.rs`: `#[cfg(test)]` (conditional configuration) excludes test code from release/normal builds, and `use super::*;` imports both `pub struct TrackingCode` and private `fn digits_ok(part: &str) -> bool`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:56:25-02:56:40](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10584) · example · `m9-s3-u04`

assert! takes a boolean condition and panics if false, used in TrackingCode::parse tests to verify a valid code succeeds and a four-digit code returns an error.

Initial tests for `TrackingCode::parse` check both positive (`parses_a_good_code`) and negative (`rejects_four_digits`) cases.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [02:56:40-02:56:53](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10600) · claim · `m9-s3-u05`

assert_eq!(left, right) compares two values, panics if they differ, and prints both values on failure; by Rust convention the actual result goes on the left and expected on the right.

Because `assert_eq!` itself cannot distinguish actual from expected, putting the real value first makes failure output (`left: 790`, `right: 450`) consistent across tests.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:56:53-02:57:06](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10612) · example · `m9-s3-u06`

Because bugs hide at boundary conditions, pricing tests explicitly check both sides of every price band edge (999 vs 1_000, 4_999 vs 5_000, and 19_999 vs 20_000).

In `parcels-core/src/pricing.rs`: `edge_999_and_1000` asserts `price_for(999) == 450` and `price_for(1_000) == 790`; `edge_4999_and_5000` asserts `price_for(4_999) == 790` and `price_for(5_000) == 1490`; and `edge_19999_and_20000` tests the upper edge.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:57:06-02:57:22](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10626) · example · `m9-s3-u07`

A #[test] function can return Result<(), E> (such as Result<(), ParcelError>), allowing ? inside multi-step tests and failing with the error if any step returns Err.

In `parcels-core/src/parcel.rs`: `fn registers_and_prices() -> Result<(), ParcelError>` uses `TrackingCode::parse("CXB-48213-NY")?`, `Parcel::register(code, 2_400)?`, `assert_eq!(parcel.price(), 790);`, and `Ok(())`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:57:22-02:57:45](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10641) · claim · `m9-s3-u08`

Tests for code intended to panic use #[should_panic(expected = "...")], which passes only if execution panics with a message containing the expected substring.

In `parcels-core/src/label.rs`: `label_line` asserts `assert!(text.len() <= 40, "label line too long");` to catch internal caller bugs, and `#[test] #[should_panic(expected = "too long")] fn rejects_a_long_line()` passes `&"X".repeat(41)` to verify both the panic and its reason.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:57:24-02:57:32](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10644) · qualification · `m9-s3-u09`

str::len() measures UTF-8 byte length rather than character count (for example, "Zürich" is 6 characters but 7 bytes), which matters for byte-capped assertions like label_line's 40-byte limit.

Visual inset on the `#[should_panic]` slide explicitly contrasts `Zürich`: 6 characters vs 7 bytes (`ü` takes 2 bytes in UTF-8).

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:57:45-02:57:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10664) · example · `m9-s3-u10`

The matches! macro tests whether an expression matches an expected error pattern, such as asserting that advance_to from Received straight to Delivered returns an invalid-transition error.

Shown in test `parcel::tests::cannot_skip_to_delivered`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:57:54-02:58:23](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10674) · distinction · `m9-s3-u11`

Unit tests live alongside source code and access private items, whereas integration tests live in tests/ next to src/, compile as separate crates seeing only pub library items, and are a key reason core logic belongs in parcels-core rather than a binary crate.

Shown in `parcels-core/tests/prices.rs`: `use parcels_core::price_for;`. Binary functions cannot be imported by integration tests, though integration tests can still spawn the binary as a subprocess and inspect stdout.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:58:23-02:58:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10703) · claim · `m9-s3-u12`

Doc tests are code examples inside /// doc comments; cargo test executes them automatically so documentation fails the test suite if it drifts out of date.

Shown in `parcels-core/src/parcel.rs` on `pub fn register`: triple-slash fenced code block with `# use parcels_core::{Parcel, TrackingCode};` (hidden boilerplate line in rendered docs) plus `assert_eq!(parcel.price(), 790);`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:58:36-02:59:25](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10715) · example · `m9-s3-u13`

Shifting price_for boundaries to 0..=1_000 => 450 and 1_001..=4_999 => 790 compiles without compiler warnings because ranges still meet with no gap, yet cargo test catches the bug in edge_999_and_1000 (left: 450, right: 790).

Demonstrates reading `cargo test` failure output: per-test `... ok` / `... FAILED` lines, `failures:` stdout showing test name, file/line (`parcels-core\src\pricing.rs:23:9`), `left: 450`, `right: 790`, and summary (`8 passed; 1 failed`).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [02:59:25-03:00:00](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10765) · claim · `m9-s4-u01`

rustfmt (cargo fmt) reformats every file in a package to one standard style so code reviews focus on logic rather than whitespace, and cargo fmt --check fails without modifying files if formatting differs.

Standardizes indentation, line breaks, and spacing across contributors; `--check` is used as a merge/CI check.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:00:00-03:00:14](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10799) · claim · `m9-s4-u02`

cargo clippy runs 750+ lints for code that compiles cleanly but is likely wrong, slow, or hard to read, emitting diagnostics with source location, help suggestions, and lint names.

Clippy diagnostics share rustc's error layout (location arrow `--> src\weight.rs:8:5`, `help:` fix, and `note:` naming the lint).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:00:14-03:00:36](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10814) · example · `m9-s4-u03`

In total_weight, ending the function with return total; compiles cleanly but triggers clippy::needless_return because the last expression in a Rust function is already its return value.

Clippy outputs `warning: unneeded 'return' statement` and `help: remove 'return'` with note `clippy::needless_return`.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:00:36-03:00:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10835) · claim · `m9-s4-u04`

Clippy groups lints into categories (correctness, suspicious, style, complexity, perf): correctness lints like clippy::eq_op (p.grams == p.grams) are denied as errors by default, whereas style lints like needless_return are warnings.

Shown in `weight.rs`: `pub fn is_heavy(p: &Parcel) -> bool { p.grams == p.grams }` fails `cargo clippy` with `error: equal expressions as operands to '=='` and `#[deny(clippy::eq_op)] on by default`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:00:54-03:01:02](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10853) · qualification · `m9-s4-u05`

When a lint does not fit a specific location, an #[allow(clippy::...)] attribute disables it locally and should be accompanied by a comment explaining why.

Demonstrated on screen with `#[allow(clippy::needless_return)]` above a single function rather than silencing the lint crate-wide.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:01:02-03:01:35](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10861) · claim · `m9-s4-u06`

Triple-slash /// comments document the item below them; cargo doc --open builds HTML documentation pages and opens them, using standard Rust headings (# Errors, # Examples) shared across stdlib and docs.rs.

Shown in `scan.rs` for `pub fn parse(line: &str) -> Result<Parcel, ParseError>`: one-line summary, `# Errors`, and `# Examples` (which also runs as a doctest). `docs.rs` builds identical layouts for crates published on `crates.io`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:01:35-03:02:03](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10895) · example · `m9-s4-u07`

Reading std::fs::read_to_string's docs page illustrates how Rust signatures express flexibility: <P: AsRef<Path>>(path: P) -> io::Result<String> accepts &str, String, or PathBuf, followed by Errors and copyable Examples.

Reading the signature, `Errors` (nonexistent path or invalid UTF-8), and `Examples` on `doc.rust-lang.org/std/fs/fn.read_to_string.html`.

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:02:03-03:02:24](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10922) · claim · `m9-s4-u08`

A type's Trait Implementations doc section answers whether values can be compared, used as HashMap keys, or converted via traits like From/Into (e.g., PathBuf implements From<String>, enabling .into()).

Shows how to read Rust API documentation beyond function signatures to discover type capabilities and conversions.

- Importance: supporting
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech

### [03:02:24-03:02:54](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10944) · recommendation · `m9-s4-u09`

A CI server gates merges to main on four commands: cargo fmt --check, cargo clippy -- -D warnings, cargo test, and cargo doc; if any fails, the change waits until fixed.

Shown in 'The CI server' diagram: (1) `cargo fmt --check` (layout), (2) `cargo clippy -- -D warnings` (lints as errors), (3) `cargo test` (unit, integration, and doc tests), and (4) `cargo doc` (docs build cleanly).

- Importance: core
- Status: included
- Confidence: high
- Origin: observed
- Modalities: speech+visual

### [03:02:54-03:03:18](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10974) · claim · `m9-s5-u01`

Module 9 recap (Files & JSON): Parcels serialize to parcels.json with serde, deserialize through TryFrom validation, separate disk vs JSON errors in StoreError, and save safely via temp-file flush and rename.

Recap restating Lecture 44 content with visual summary of `StoreError::Io` vs `StoreError::Json`.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Multi-topic Module 9 recap restating Lecture 44 units.

### [03:03:18-03:03:38](https://www.youtube.com/watch?v=7eInvwz7m7U&t=10998) · claim · `m9-s5-u02`

Module 9 recap (CLI tools): clap turns an enum into add/list/show subcommands, results go to stdout while problems go to stderr, main returns ExitCode, and scangrep skips unparseable scan.log lines.

Recap restating Lecture 45 content alongside `scan.log` showing 4 valid lines read and 2 malformed lines skipped.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech+visual
- Note: Multi-topic Module 9 recap restating Lecture 45 units.

### [03:03:38-03:03:50](https://www.youtube.com/watch?v=7eInvwz7m7U&t=11017) · claim · `m9-s5-u03`

Module 9 recap (Testing & Tooling): Tests in source files, tests/, and docs guard parsing, price-band edges, and status rules, and merges wait until cargo fmt, Clippy, tests, and cargo doc pass.

Recap restating Lectures 46 and 47.

- Importance: contextual
- Status: context-only
- Confidence: high
- Origin: observed
- Modalities: speech
- Note: Multi-topic Module 9 recap restating Lectures 46 and 47 units.

## Relations

- `u-s48-02` **explains** `u-s48-01` — Shows how mod name; splits inline modules into separate files.
- `u-s48-04` **qualifies** `u-s48-03` — Documents E0583 when a mod declaration lacks a matching file.
- `u-s48-05` **explains** `u-s48-04` — Explains the two candidate file layouts named in E0583 and warns against E0761.
- `u-s48-07` **qualifies** `u-s48-06` — Clarifies pub struct field defaults vs pub enum variant defaults.
- `u-s48-08a` **exemplifies** `u-s48-08` — Illustrates pub(crate) with spoken helper name can_move_to.
- `u-s48-08b` **exemplifies** `u-s48-08` — Illustrates pub(crate) with slide label may_go_to.
- `u-s48-10` **exemplifies** `u-s48-09` — Demonstrates super:: accessing a private constant in the parent module.
- `s49-extract-shared-code-into-library` **answers** `s49-shared-code-duplication-problem` — Extracting shared parsing and pricing rules into a library crate solves the duplicate-code divergence problem.
- `s49-parcels-core-lib-and-pub-mod` **exemplifies** `s49-binary-vs-library-crate` — Renaming main.rs to lib.rs in parcels-core applies the library-crate root rule.
- `s49-pub-use-reexport` **supports** `s49-parcels-core-lib-and-pub-mod` — Re-exporting Parcel from lib.rs simplifies imports across the five pub mod modules.
- `s49-path-dependency` **depends-on** `s49-workspace-definition-and-manifest` — Workspace binary crates link sibling library crates via local path dependencies.
- `s49-hyphen-to-underscore-crate-name` **qualifies** `s49-path-dependency` — While Cargo.toml uses hyphenated `parcels-core`, Rust source imports must use `parcels_core`.
- `s49-pub-crate-boundary-e0624` **explains** `s49-binary-vs-library-crate` — Demonstrates that library and binary packages in a workspace are distinct crates for `pub(crate)` visibility.
- `s49-todo-vs-unimplemented-distinction` **contrasts-with** `s49-todo-macro-placeholder` — Distinguishes planned placeholders (`todo!`) from intentionally unsupported cases (`unimplemented!`).
- `s50-caret-requirement-0x-qualification` **qualifies** `s50-caret-requirement-1x` — Tightens the default caret compatibility rule for pre-1.0 versions where minor bumps may break.
- `s50-cargo-toml-range-vs-lock-and-update` **explains** `s50-caret-requirement-1x` — Explains how Cargo.lock freezes one resolved pick from the Cargo.toml caret range until `cargo update`.
- `s50-compile-time-code-execution-risk` **qualifies** `s50-crate-features-and-serde-derive` — Warns that procedural macros like serde's derive run arbitrary code on the developer machine at compile time.
- `s50-crate-vetting-checklist` **answers** `s50-typosquatting-warning` — Provides concrete verification steps on crates.io and docs.rs to avoid typosquatted or untrustworthy crates.
- `s50-cargo-audit-and-cargo-deny` **supports** `s50-transitive-dependencies-cargo-tree` — Automates ongoing RustSec, license, and ban checks over the full transitive dependency graph in Cargo.lock.
- `m9-s1-u01` **explains** `m9-s0-u01` — Explains why the parcels app needs JSON file memory: in-memory lists vanish when the process exits.
- `m9-s1-u04` **exemplifies** `m9-s1-u03` — Demonstrates converting a borrowed &Path via .join("parcels.json") into an owned PathBuf.
- `m9-s1-u05` **explains** `m9-s1-u02` — Explains how to inspect io::Result / ErrorKind::NotFound returned by fs::read_to_string.
- `m9-s1-u08` **supports** `m9-s1-u07` — Identifies serde + serde_json as the Rust implementation of format-independent serialization and deserialization.
- `m9-s1-u10` **qualifies** `m9-s1-u09` — Warns that plain #[derive(Deserialize)] bypasses FromStr validation on newtypes like TrackingCode unless #[serde(try_from, into)] is added.
- `m9-s1-u11` **supports** `m9-s1-u10` — Extends the TryFrom deserialization gate pattern from TrackingCode to multi-field Parcel invariants (30,000 g max weight).
- `m9-s1-u13` **exemplifies** `m9-s1-u12` — Shows StoreError::Json surfacing line/column parse failures when a hand-edited file breaks TrackingCode validation.
- `m9-s1-u14` **qualifies** `m9-s1-u12` — Notes that BufWriter batches writes efficiently but requires explicit writer.flush()? so Drop does not swallow StoreError::Io.
- `m9-s1-u15` **updates** `m9-s1-u14` — Upgrades save from direct File::create + flush() to writing a temp file, flushing, and atomic fs::rename so failed writes never corrupt parcels.json.
- `m9-s2-u01` **explains** `m9-s0-u02` — Explains why the interactive prompt loop is replaced by CLI subcommands for scriptability.
- `m9-s2-u04` **supports** `m9-s2-u03` — Solves the boilerplate of manual std::env::args() parsing with clap derive macros.
- `m9-s2-u04` **updates** `m9-s0-u04` — Refines the intro preview Command::Add { code, grams: u32 } to weight: String so core register handles weight validation.
- `m9-s2-u05` **exemplifies** `m9-s2-u04` — Shows how main parses Cli and dispatches Command::Add, List, and Show.
- `m9-s2-u06` **supports** `m9-s2-u04` — Shows clap's automatic error diagnostics, exit codes, and --help output generated from the Command type.
- `m9-s2-u07` **explains** `m9-s2-u05` — Explains why CLI results go to stdout while warnings/errors go to stderr.
- `m9-s2-u09` **qualifies** `m9-s2-u08` — Qualifies how to return exit codes in Rust: prefer returning ExitCode from main over std::process::exit so Drop destructors (like BufWriter) still run.
- `m9-s2-u09` **depends-on** `m9-s1-u14` — Relies on the same BufWriter Drop-flush behavior introduced in Lecture 44.
- `m9-s2-u11` **depends-on** `m9-s1-u06` — Reuses BufReader::lines() and parse_scan in the scangrep binary to skip malformed lines while warning to stderr.
- `m9-s2-u12` **exemplifies** `m9-s2-u08` — Demonstrates grep-style 0/1/2 exit codes using ExitCode::from(2).
- `m9-s3-u01` **explains** `m9-s0-u03` — Explains why automated cargo tests replace one-off manual CLI verification.
- `m9-s3-u03` **explains** `m9-s3-u02` — Details where unit tests live (#[cfg(test)] mod tests) and how use super::*; accesses private functions.
- `m9-s3-u06` **exemplifies** `m9-s3-u05` — Uses assert_eq! to test exact boundary values on both sides of each price band.
- `m9-s3-u09` **qualifies** `m9-s3-u08` — Clarifies that label_line's text.len() <= 40 assertion checks UTF-8 bytes rather than character count.
- `m9-s3-u11` **contrasts-with** `m9-s3-u03` — Contrasts integration tests in tests/ (separate crates limited to pub APIs) with unit tests in src/ (able to call private items).
- `m9-s3-u13` **supports** `m9-s3-u06` — Proves the value of edge tests when an off-by-one band change compiles cleanly yet fails edge_999_and_1000.
- `m9-s4-u03` **exemplifies** `m9-s4-u02` — Illustrates a Clippy style diagnostic (clippy::needless_return) with location and help line.
- `m9-s4-u05` **qualifies** `m9-s4-u04` — Shows how #[allow(clippy::...)] with a justifying comment overrides a lint locally when appropriate.
- `m9-s4-u06` **supports** `m9-s3-u12` — Connects /// doc comments and # Examples doctests to cargo doc --open HTML generation and standard # Errors/# Examples conventions.
- `m9-s4-u07` **explains** `m9-s1-u02` — Shows how fs::read_to_string's <P: AsRef<Path>> signature in stdlib docs accepts &str, String, and PathBuf.
- `m9-s4-u09` **depends-on** `m9-s4-u01` — CI merge gate includes cargo fmt --check.
- `m9-s4-u09` **depends-on** `m9-s4-u04` — CI merge gate escalates Clippy warnings to errors with cargo clippy -- -D warnings.
- `m9-s4-u09` **depends-on** `m9-s3-u02` — CI merge gate runs cargo test across unit, integration, and doc tests.
- `m9-s4-u09` **depends-on** `m9-s4-u06` — CI merge gate verifies documentation builds cleanly with cargo doc.
- `u-s48-12` **answers** `s49-extract-shared-code-into-library` — Extracting shared domain code into a Cargo workspace library crate solves single-binary module sharing limits.
- `su-recap-03` **updates** `m9-s0-u01` — Module 9's actual implementation uses JSON serialization via serde/serde_json rather than the CSV file previewed in Module 8's recap.
