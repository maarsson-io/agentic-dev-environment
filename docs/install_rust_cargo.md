# Install Rust and Cargo

Install [Rust](https://www.rust-lang.org/) using [rustup](https://rustup.rs/), the official Rust toolchain manager.

Using rustup keeps Rust independent of Ubuntu's system packages and allows different toolchain versions to be installed when required by individual projects.

## Install Rustup

Download and run the official installation script:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Select the default installation option when prompted.

The default installation includes:

- `rustup` — Rust toolchain manager.
- `rustc` — Rust compiler.
- `cargo` — Package manager and build tool.
- `rustfmt` — Code formatter.
- `clippy` — Static code analysis tool.

Load the Rust environment into the current shell:

```bash
source "$HOME/.cargo/env"
```

## Verify the Installation

```bash
rustup --version
rustc --version
cargo --version
```

> [!NOTE]
> Rustup installs the Rust toolchain for the current Linux user without requiring `sudo`. Individual projects may specify their own Rust toolchain using a `rust-toolchain.toml` file.

Rust does not require a specific database system. Database drivers and other project-specific dependencies are managed through Cargo. Some dependencies may require additional system libraries.

---

<table>
  <tr>
    <td align="left"><a href="install_go.md">&larr; Install Go (Optional)</a></td>
    <td align="center"><a href="../README.md#step-by-step-setup-instructions">Back to Table of Contents</a></td>
    <td align="right"><a href="install_nodejs.md">Install Node.js (Optional) &rarr;</a></td>
  </tr>
</table>
