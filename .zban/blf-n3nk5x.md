---
title: Add dev verify krona downstream kernel verification check
status: todo
type: task
parent: blf-ze54ar
blocked_by:
  - blf-3ra6pj
created_at: 2026-12-30T21:39:09Z
---

## Motivation and intended outcome

Passing self-contained freestanding reference fixtures (`blf-3ra6pj`) is necessary but not sufficient to prove Blood works for a real x86-64 operating system kernel. Krona exercises multi-object linking, `extern service` hardware boundaries, UEFI/EFI image assembly, `tools/insn_check.py` auditing across kernel and userspace artifacts, and 20 QEMU guest boot checks across five image variants.

Intended outcome: add a real `dev verify krona` command in `dev.toml` backed by pure-Blood tooling under `tools/fork/` that proves the exact candidate fork compiler binary builds, links, passes Krona's instruction audit (`bor-4j836e`), and boots Krona's guest verification suite in a disposable checkout without modifying Bor's tracked files or pinned toolchain.

## Relevant existing evidence and source references

- Downstream Bor repository (`~/Work/github.com/convesoft/bor`):
  - `dev.toml` (`dev checks`: 59 host tests, host build, `verify reuse`, `verify suite`, `verify boot` across 20 guests and 5 EFI image variants).
  - `Makefile` and merged PR #95 (`bor-4j836e`): runs `tools/insn_check.py` on `build/kernel.o`, `build/job.o`, `build/supervisor`, `build/unsupported/supervisor`, `build/handler`, `build/compat-trace/handler`, and `--linked %/krona.so`, plus 22 unit tests in `tools/test_insn_check.py`.
  - `.zban/bor-g6ax28.md` (Bor's own downstream kernel policy migration epic, kept separate in `convesoft/bor`).
  - Note: Bor is independently migrating from official Blood `0.0.25` to official Blood `0.0.28`; confirm Bor's active `main` revision at implementation time.

## Scope and explicit non-goals

In scope:
- Declare `dev verify krona` in `dev.toml` driven by pure-Blood code under `tools/fork/` (no new `.sh` or `.py` scripts).
- Clone or copy Bor into a disposable `$TMPDIR` scratch directory (never mutating `~/Work/github.com/convesoft/bor`, its tracked files, or `~/.blood/default`).
- Wire the exact candidate fork compiler binary (`target/fork/blood` or `target/fork/blood-release`, recording its absolute path, SHA-256, and `--version` / build receipt) into the disposable Bor build and **prove provenance** (verify the Bor build actually invoked the candidate fork compiler binary and did not silently fall back to `~/.blood/default` or a PATH `blood` binary).
- Verify Krona builds cleanly with `--target x86_64-unknown-none` (without `BLOOD_CPU=-mgeneral-regs-only` workarounds), passes `tools/insn_check.py` on every kernel/userspace/linked artifact with zero undefined host-runtime symbols, and passes Krona's boot and guest checks (`dev verify boot` / `dev checks`).
- Remove disposable scratch directories when done.

Non-goals:
- Adding a placeholder success command before `blf-3ra6pj` lands.
- Modifying Bor's tracked files, `workspace.blood` compiler pin, or Bor's `bor-g6ax28` migration inside `convesoft/bor`.
- Baking Krona-specific UEFI, Bor ABI, or linker-script rules into the Blood compiler (`ADR-5`).

## Questions the implementing agent must resolve

- How `dev verify krona` locates the Bor reference repository (for example explicit path argument / env override or local clone path, failing closed with a clear message when unavailable rather than silently passing).
- What minimal disposable-checkout configuration (Makefile override or target flag) is needed if Bor `main` has not yet switched its default `Makefile` from Linux staticlib to `--target x86_64-unknown-none` at the time this task runs.
- How provenance is proved deterministically (for example isolated `PATH` containing only a wrapper/symlink to the candidate binary, compiler SHA-256 receipt check, and failing negative control when the candidate binary is absent or replaced by an incompatible binary).

## Observable acceptance criteria

- `dev verify krona` runs against a disposable Bor checkout using the exact built candidate fork compiler, proves candidate-compiler provenance (including a negative control proving fallback to ambient `blood` is impossible), passes Bor's `tools/insn_check.py` checks (`build/kernel.o`, `build/job.o`, linked `krona.so`, and userspace objects) with zero host-runtime symbol leakage, and passes Krona's QEMU boot and guest verification suite.
- `~/Work/github.com/convesoft/bor` and `~/.blood/default` remain completely untouched (`git status` clean).
- `dev check --variant assumptions` and `dev checks` pass.

## Dependencies and downstream consumers

- Blocked by: `blf-3ra6pj` (`dev verify freestanding`, and transitively `blf-907xeq`, `blf-f6t6ky`, `blf-4v90gy`, `blf-67jj7a`, `blf-z43cfs`).
- Downstream consumer: `convesoft/bor` (`bor-g6ax28`).

## Relevant Mara IDs

- `GOAL-2`, `REQ-FREESTANDING-NO-HOST-RT`, `REQ-FREESTANDING-ISA-ABI`, `REQ-FREESTANDING-TRAPS`, `REQ-FREESTANDING-LINK-ABI`, `ADR-5`, `ADR-6`
