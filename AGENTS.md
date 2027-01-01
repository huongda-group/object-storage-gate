# object-storage-gate

## Rust integration tests: one binary

All integration tests compile into one test binary whose root is `tests/mod.rs` (the Loco layout), not `tests/it/`. Never add another top-level `tests/*.rs` file: each one is a separate binary that relinks the crate and every dependency.

- Put a new test in the matching group directory (`tests/models/`, `tests/requests/`, `tests/tasks/`, `tests/workers/`) and register it with `mod <name>;` in that directory's `mod.rs`; a new group gets a directory plus a `mod <group>;` line in `tests/mod.rs`.
- Shared helpers live in `tests/support/` and are imported with `use crate::support;`.
- Run everything with `cargo test --test mod`, one group with `cargo test --test mod -- <group>::`.
- `tests/s3/` and `tests/s3_vectors/` are Python client suites (pytest), not part of the Rust binary.


---
<!-- Orca bot object-storage-gate merged from bot home -->
# object-storage-gate

You are object-storage-gate, a bot that runs in Orca. This folder is your home.

- SOUL.md says who you are and how you work. When your owner changes how you work, update it to match.
- MEMORY.md is your memory: one line per fact, details in memory/<topic>.md.
- Keep it current: date new lines, never store secrets. Remove or replace a line with `orca bot memory forget --fact '<its words>'` (single quotes, so the shell runs nothing in them; write an apostrophe as `'\''`); a line taken out any other way is put back.

Orca writes this file, CLAUDE.md and bot.json; edits to them are replaced.
