# object-storage-gate

## Rust tests

Integration tests compile into one binary rooted at `tests/mod.rs`. Never add another top-level `tests/*.rs` file: each one becomes a separate binary that relinks the crate and every dependency.

- **New test:** put it in the matching group (`tests/models/`, `tests/requests/`, `tests/tasks/`, `tests/workers/`) and add `mod <name>;` to that group's `mod.rs`.
- **New group:** create `tests/<group>/mod.rs` and add `mod <group>;` to `tests/mod.rs`.
- **Shared helpers:** keep them in `tests/support/` and import them with `use crate::support;`.

| Run | Command |
|---|---|
| Everything in Rust | `cargo test` |
| All integration tests | `cargo test --test mod` |
| One integration group | `cargo test --test mod -- <group>::` |
| Unit tests in `src/` | `cargo test --lib` |

Two directories under `tests/` are not Rust test groups:

- `tests/s3/` is a Python client suite (pytest).
- `tests/s3_vectors/` is AWS SigV4 test-vector data read by the unit tests in `src/s3/sigv4.rs`. Do not edit or remove it as unused.

---
<!-- Orca bot object-storage-gate merged from bot home -->

## Orca bot

This section applies only when you run as the object-storage-gate bot in Orca. This folder is your home.

- `SOUL.md` says who you are and how you work. Update it when your owner changes how you work.
- `MEMORY.md` is your memory: one dated line per fact, with details in `memory/<topic>.md`. Keep it current and never store secrets.
- Remove or replace a memory line only with `orca bot memory forget --fact '<its words>'`; a line taken out any other way is put back. Keep the single quotes so the shell runs nothing inside them, and write an apostrophe as `'\''`.

Orca writes this file, CLAUDE.md and bot.json; edits to them are replaced.
