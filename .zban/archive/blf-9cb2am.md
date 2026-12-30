---
title: Plan freestanding x86-64 implementation roadmap, Mara contracts, and zban backlog
status: done
type: task
priority: high
parent: blf-ze54ar
created_at: 2026-12-30T22:50:26Z
closed_at: 2026-12-30T22:52:34Z
---

Goal: turn epic blf-ze54ar into an independently executable implementation backlog backed by lean Mara goals, draft requirements, accepted architectural boundaries, and accurate zban dependencies, without starting compiler implementation.

Scope:
- Extend docs/fork/ with index.mara.md and freestanding.mara.md (GOAL-2, draft REQ-FREESTANDING-* contracts, accepted ADR-4 to ADR-6, and operational RISKs).
- Refine blf-ze54ar, blf-3ra6pj, and blf-n3nk5x, add implementation child tasks under blf-ze54ar, and wire blocked_by so zban list --ready lists only work ready to start immediately.
- Preserve session delegation overrides in FORK.md.

## Summary of Changes

- Added `docs/fork/index.mara.md` and `docs/fork/freestanding.mara.md` with accepted `GOAL-2`, six `Draft` requirements (`REQ-FREESTANDING-TARGET`, `REQ-FREESTANDING-NO-HOST-RT`, `REQ-FREESTANDING-ISA-ABI`, `REQ-FREESTANDING-TRAPS`, `REQ-FREESTANDING-LINK-ABI`, `REQ-FREESTANDING-HOSTED-PARITY`), three `Accepted` architectural decisions (`ADR-4`, `ADR-5`, `ADR-6`), two `Accepted` operational risks (`RISK-REDZONE-AUDIT-GAP`, `RISK-UPSTREAM-TARGET-DRIFT`), and explicit open implementation questions.
- Refined epic `blf-ze54ar`, created five dependency-wired implementation issues (`blf-907xeq`, `blf-f6t6ky`, `blf-4v90gy`, `blf-67jj7a`, `blf-z43cfs`), and updated `blf-3ra6pj` and `blf-n3nk5x` with real `blocked_by` edges so `zban list --ready` exposes only `blf-907xeq`.
- Preserved session delegation overrides (`Fast worker` OpenCode `opencode-go/deepseek-v4.1-flash`, `Explorer` Antigravity `gemini-helium`) and updated Mara documentation pointers in `FORK.md`.

### Ruled-out approaches

- Indexing `compiler/**/*.blood` in `.mara/config.toml` or placing `@mara` comments in upstream compiler files (rejected in `ADR-6` to preserve small upstream merge deltas per `ADR-1`).
- Adding a meta-requirement `REQ-FREESTANDING-VERIFY` duplicating the behavioral requirements (omitted per `mara-docs-layout`; `blf-3ra6pj` and `blf-n3nk5x` supply `@mara verifies` for `REQ-FREESTANDING-*`).
- Cherry-picking upstream PR `anomalyco/blood#2225` directly onto v0.0.28 (PR #2225 is based on pre-v0.0.28 ancestor `00a6106df` before commit `458748c05` / `#9513` deleted `target_contract.blood` and introduced `v0.0.28`'s closed `TargetSpec`, and is `CONFLICTING` on upstream `dev`; documented in `ADR-4` and `RISK-UPSTREAM-TARGET-DRIFT`).
- Adding bare-metal `--emit exe` linking or Krona-specific UEFI/Bor-ABI/linker-script policies to `blood` (excluded in `ADR-5`).

### Verification

- `dev check --variant assumptions`: passed (`zban check`: 0 problems; `mara project validate`: 0 errors, 0 warnings).
- `dev setup && dev checks`: passed (`blood check`/`lint` on `tools/fork/`, `blood-dev kaizen --strict`, `blood-dev ci ratchet-diff`, 11 fork tests + 62 upstream tests with 1 Windows-only skip).
- Mara `govern-verification` (`verification-changes` and `test-changes` vs `origin/main` `21029e5ce`): `complete`, 0 lost checks, 0 lost obligations, 11/11 tests preserved.
- `zban list --ready`: only `blf-907xeq`.

### Touched Mara IDs

`GOAL-1`, `GOAL-2`, `REQ-FREESTANDING-TARGET`, `REQ-FREESTANDING-NO-HOST-RT`, `REQ-FREESTANDING-ISA-ABI`, `REQ-FREESTANDING-TRAPS`, `REQ-FREESTANDING-LINK-ABI`, `REQ-FREESTANDING-HOSTED-PARITY`, `ADR-4`, `ADR-5`, `ADR-6`, `RISK-REDZONE-AUDIT-GAP`, `RISK-UPSTREAM-TARGET-DRIFT`

### Cross-project `convesoft/bor` alignment addendum

- Added explicit Mara cross-project mapping (`GOAL-2`, `REQ-FREESTANDING-*`, `ADR-5`, `RISK-REDZONE-AUDIT-GAP` <-> Bor `GOAL-KRONA`, `GOAL-BLOOD`, `REQ-KERNEL-INSNS`, `REQ-NATIVE-EXEC`, `ADR-HANDOFF`, `ADR-BLOOD`, `ADR-NO-LIBEFI`, `ADR-NATIVE-BLOOD`, `RISK-HOST`), the downstream verification and adoption handoff protocol, and the four-step compiler-limitation feedback loop to `docs/fork/freestanding.mara.md`.
- Recorded merged [convesoft/bor#96](https://github.com/convesoft/bor/pull/96) (`28416861898975f032fc12dd93914f7d148952e4`, `bor-8ta7cw`, official Blood `0.0.28` pin) and updated all Bor references in `.zban/` issue bodies to repository-qualified Markdown links while keeping native `zban` relations strictly project-local (`blf-*` only).
