# AGENTS.md — docs-proof

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Rust, Apache-2.0. Lean proof certificates: versioned record (theorem, sha256 source hash, toolchain, kernel result) with a drift verifier flagging stale source or toolchain as typed errors. Zero Lean linkage anywhere in the tree (REQ-P1 structural half; the out-of-process invocation lands in docs-compiler). docs-core extension program (REQ-P). Published 0.1.0 2026-11-11.

| Registry | |
|---|---|
| area | docs |
| status | support |
| crates.io | `docs-proof` |
| site | https://docs-proof.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Crate manifest | `Cargo.toml` |
| Implementation | `src/` |
| Tests (integration, wasm ABI) | `tests/` |
| WASM build script | `scripts/build-wasm.sh` |
| Pattern adoption notes | `PATTERN_ADOPTION.md` |
| Supply-chain policy | `deny.toml` |
| Imports registry | `supply-chain/imports.lock` |
| History | `CHANGELOG.md` |
