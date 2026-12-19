# Release Channels, `rust-toolchain.toml` Pinning, and Rust Editions

## Quick Reference: Release Channels

Every Rust release progresses through three channels:

```text
Nightly (daily builds, unfinished features)  ──►  Beta (tested 6 weeks)  ──►  Stable (production & this course)
```

Real-world production work and this course use the **`stable`** channel.

## Updating Rust Safely

Updating Rust takes a single `rustup` update command (spoken in the course as "Rust update", inferred as `rustup update`) and is generally painless because Rust maintains strong backwards compatibility—for example, a 2019 `old_project` (`vec!["CXB-1042"]`) still builds cleanly with `cargo build` on `stable 1.100.1`.

## Team Alignment: Pin Versions with `rust-toolchain.toml`

Do not leave team members or CI servers on mismatched compiler versions (for example, a developer calling `ids.new_api(); // new in 1.100` while a build server runs `1.98.0`). Add a `rust-toolchain.toml` file in the project root:

```toml
# cxb-parcels/rust-toolchain.toml
[toolchain]
channel = "1.100.1"
```

When anyone runs Cargo or `rustc` inside that folder, `rustup` reads `rust-toolchain.toml` and automatically installs and uses the pinned version if missing.

## Compiler Version vs. Rust Edition

| Concept | Where Configured | What It Controls | Examples |
| :--- | :--- | :--- | :--- |
| **Compiler version** | Installed via `rustup` / pinned in `rust-toolchain.toml` | Which `rustc` binary you have installed (ships every 6 weeks) | `rustc 1.100.1` |
| **Rust edition** | Set per crate in `Cargo.toml` (`edition = "2024"`) | Which language rulebook (`2015`, `2018`, `2021`, `2024`) the compiler applies to that crate | `edition = "2024"` |

Key rules:
- **Editions** let Rust introduce larger language changes without breaking older crates.
- Crates written in different editions (`2015`, `2018`, `2021`, `2024`) compile and link together seamlessly inside one program because newer compilers understand every older edition.
- **Course baseline:** This course uses **`edition = "2024"`** and was recorded on **`stable 1.100.1`**. Newer compiler versions run all course code identically, though exact diagnostic wording may vary slightly.

## Retrieval & Transfer Check

- **Retrieval prompt:** What is the difference between `rustc` version `1.100.1` and `edition = "2024"` in `Cargo.toml`?
- **Transfer prompt:** A colleague's laptop is on Rust `1.98.0`, your workstation is on `1.100.1`, and a dependency crate in your workspace uses `edition = "2021"` while your app uses `edition = "2024"`. Which discrepancy is solved by `rust-toolchain.toml`, and which requires no fix at all?
