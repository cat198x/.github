# Contributing to Catalog198x

Thanks for taking a look. Catalog198x catalogues and verifies retro software
collections; it's early days, and help is welcome — especially from people who
have wrangled large preservation sets and know where the edge cases hide.

This file applies to every repo in the [catalog198x](https://github.com/catalog198x)
org. The main one is [`catalog198x`](https://github.com/catalog198x/catalog198x)
(the Rust tool); [`docs`](https://github.com/catalog198x/docs) holds the references.

## Build and check

```sh
cargo build
cargo test
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
```

All four must pass before a change lands. Keep library code free of panics;
return errors instead.

## The safety bar

Catalog198x reorganises and deduplicates real collections, so the highest bar is
**never losing or misidentifying a file**:

- Verification must match the DATs exactly — a hash check that passes the wrong
  file, or fails a right one, is the worst kind of bug. Pin it with a test.
- Destructive operations (dedup, move, delete) need a dry-run path and must
  report what will change *before* changing it.
- A good fix for a verification or matching bug comes with a test using a known
  DAT entry and known bytes.

## Commits and PRs

- Write clear, imperative commit subjects that describe the effect, and explain
  the *why* in the body. Conventional-commit prefixes (`feat:`, `fix:`) are
  welcome but not required.
- Keep changes focused — one concern per PR.
- Fill in the PR template's checklist.

## Reporting issues

Use the issue templates: a **bug report** (please include the DAT, the files, and
the expected vs actual result) or a **feature request**.
