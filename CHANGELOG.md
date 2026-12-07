# Changelog

All notable changes to this project will be documented in this file.

The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.3] - 2026-12-07

### Added

- A canonical `Makefile` for local formatting, linting, testing, auditing,
  documentation, and release tasks
- A `git-perms(1)` manpage covering the CLI, `.gitperms` format, hooks, and
  exit statuses
- `AGENTS.md` with repository architecture, verification, and documentation
  guidance
- A `.cargo/config.toml` that denies cargo build warnings locally, mirroring
  the CI `build-warnings: deny` default

### Changed

- README documentation now describes the library-plus-binary package and the
  Makefile-based verification workflow
- Keep user-facing crate documentation in `README.md`; `src/lib.rs` remains
  focused on the library module and API declarations
- Include hidden commit sections in release changelog and align the release
  workflow with the playbook reference
- CI workflow callers use the `$/` self-repository syntax for reusable
  workflow references (recommended by zizmor's self-repository audit)
- Remove the unused `[build-dependencies]` section and the `package.homepage`
  metadata redundant with `package.repository`; nightly cargo flags both under
  `build.warnings`, which the CI `build-warnings: deny` default turns fatal
- CI installs Rust with the `actions-rust-lang/setup-rust-toolchain` action
  pinned to the immutable `v2.0.0` tag, replacing the untagged
  `dtolnay/rust-toolchain` branch pin that triggered zizmor's
  `ref-version-mismatch` alerts; cargo invocations now deny warnings via
  the action's `build-warnings` default

## [0.0.2] - 2026-06-02

### Added

- `git perms save` — scan tracked files and write permissions to `.gitperms`
- `git perms restore` — read `.gitperms` and apply file modes
- `git perms diff [--quiet]` — show or detect mode differences
- `git perms hook install` / `uninstall` — manage git hooks (pre-commit,
  post-checkout, post-merge, post-rewrite) for automatic save/restore
- `git perms generate-completion <shell>` — shell completions for bash, zsh,
  fish
- Configurable pre-commit behavior via `git config perms.preCommit`
  (`auto`, `warn`, `block`)

### Changed

- Updated Cargo dependencies (minor and patch releases)

### Security

- All CI workflows hardened per supply-chain playbook: actions pinned to SHA,
  least-privilege permissions, persist-credentials disabled, cargo-deny +
  poutine + zizmor audits
- Build provenance attestation on release artifacts
- CI workflows aligned with supply-chain playbook v1.1; Renovate granted
  `create-github-app-token` permissions

[Unreleased]: https://github.com/graelo/git-perms/compare/v0.0.3...HEAD
[0.0.3]: https://github.com/graelo/git-perms/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/graelo/git-perms/compare/v0.0.1...v0.0.2
