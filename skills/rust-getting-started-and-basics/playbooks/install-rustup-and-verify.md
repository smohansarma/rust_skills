# Installing Rust with `rustup` and Verifying Your Toolchain

## Why `rustup`?

Because Rust ships frequent updates rather than being a one-time install, you install **`rustup`** from `rust-lang.org` to install Rust and manage its compiler versions.

## Operational Playbook

### 1. Run the Platform Installer

- **macOS and Linux:** Paste the install command from `rust-lang.org` into your terminal (on macOS, you may be prompted to install Apple's command-line tools if not already present).
- **Windows:** Download and run `rustup-init.exe` (64-bit) from `rust-lang.org/tools/install`. The installer displays the `Rust Visual C++ prerequisites` prompt (options 1–3) to install Microsoft's C++ build tools (linker and Windows API libraries) via the free Visual Studio Community installer.

### 2. What `rustup` Installs

`rustup` places the core toolchain into `~/.cargo/bin` and adds that folder to your `PATH`:

- `rustc` — the Rust compiler
- `cargo` — the build tool and package manager
- The Rust standard library (`std`)
- `rustfmt` — automatic code formatter
- `clippy` — code linter / checker

### 3. Open a New Terminal

Open a **new** terminal window after installation completes so your shell reloads the updated `PATH` containing `~/.cargo/bin`.

### 4. Verify Expected State

Run both version checks:

```bash
rustc --version
cargo --version
```

**Expected state (example from course baseline `1.100.1`):**

```text
rustc 1.100.1 (3f8e2a1c7 2026-11-26)
cargo 1.100.1 (9c4d7b2e1 2026-11-19)
```

How to read `MAJOR.MINOR.PATCH` (`1.100.1`):
- **Major (`1`):** Stable since Rust 1.0.
- **Minor (`100`):** Increments every **6 weeks** with new features and improvements (for example: `1.96` Jun 26, `1.97` Aug 7, `1.98` Sep 18, `1.99` Oct 30, `1.100` Dec 11).
- **Patch (`1`):** An urgent fix release adding no new features.

## Recovery

- If `rustc --version` reports `command not found`, close your pre-install terminal and open a new terminal session so `~/.cargo/bin` is on `PATH` (see [Manual rustc Compilation, PATH Resolution, and Setup Error Recovery](manual-rustc-and-path-recovery.md)).
