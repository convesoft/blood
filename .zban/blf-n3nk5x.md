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

Intended outcome: add a real `dev verify krona` command in `dev.toml` backed by pure-Blood tooling under `tools/fork/` that proves the exact candidate fork compiler binary builds, links, passes Krona's instruction audit (`REQ-KERNEL-INSNS`), and boots Krona's guest verification suite in a disposable checkout without modifying Bor's tracked files or pinned toolchain, producing a reproducible handoff record for downstream adoption in `convesoft/bor`.

## Relevant existing evidence and source references

- Downstream `convesoft/bor` baseline (already on official Blood `0.0.28`):
  - Merged [convesoft/bor#96](https://github.com/convesoft/bor/pull/96) (commit `28416861898975f032fc12dd93914f7d148952e4`, closing [convesoft/bor/.zban/archive/bor-8ta7cw.md](https://github.com/convesoft/bor/blob/main/.zban/archive/bor-8ta7cw.md)): upgraded Bor and Krona to official Blood `0.0.28` with zero `.blood` edits (59/59 host tests, 0 lint, 23/23 `tools/test_insn_check.py`, 16/16 PASS across 20 QEMU guests, both PR #95 negative controls reproduced on `0.0.28`).
  - Merged [convesoft/bor#95](https://github.com/convesoft/bor/pull/95) ([convesoft/bor/.zban/archive/bor-4j836e.md](https://github.com/convesoft/bor/blob/main/.zban/archive/bor-4j836e.md)): [convesoft/bor/tools/insn_check.py](https://github.com/convesoft/bor/blob/main/tools/insn_check.py) wired into [convesoft/bor/Makefile](https://github.com/convesoft/bor/blob/main/Makefile) for `build/kernel.o`, `build/job.o`, `build/supervisor`, `build/unsupported/supervisor`, `build/handler`, `build/compat-trace/handler`, and `--linked %/krona.so`.
  - Bor Mara docs: [convesoft/bor/docs/product.mara.md](https://github.com/convesoft/bor/blob/main/docs/product.mara.md) (`GOAL-KRONA`, `GOAL-BLOOD`), [convesoft/bor/docs/boot.mara.md](https://github.com/convesoft/bor/blob/main/docs/boot.mara.md) (`REQ-BOOT`, `REQ-KERNEL-INSNS`, `ADR-HANDOFF`, `ADR-NO-LIBEFI`, `RISK-HOST`), and [convesoft/bor/docs/native.mara.md](https://github.com/convesoft/bor/blob/main/docs/native.mara.md) (`REQ-NATIVE-EXEC`, `ADR-NATIVE-BLOOD`).
  - Bor tracking: [convesoft/bor/.zban/bor-g6ax28.md](https://github.com/convesoft/bor/blob/main/.zban/bor-g6ax28.md) (downstream kernel policy migration epic, kept separate in `convesoft/bor`) and [convesoft/bor/.zban/bor-hsq3s0.md](https://github.com/convesoft/bor/blob/main/.zban/bor-hsq3s0.md).
  - Downstream handoff and feedback process: `docs/fork/freestanding.mara.md`.

## Scope and explicit non-goals

In scope:
- Declare `dev verify krona` in `dev.toml` driven by pure-Blood code under `tools/fork/` (no new `.sh` or `.py` scripts).
- Copy or clone Bor into a private `$TMPDIR` scratch directory at a recorded `convesoft/bor` commit SHA (starting from `28416861898975f032fc12dd93914f7d148952e4` or newer `main`), never mutating the source `convesoft/bor` checkout, its tracked files, or `~/.blood/default`.
- Implement and emit the full downstream verification and adoption handoff record defined in `docs/fork/freestanding.mara.md`:
  - **Compiler provenance:** exact `convesoft/blood` commit SHA, build variant (`--dev` or `--release`), built binary path (`target/fork/blood` or `target/fork/blood-release`), binary SHA-256, `blood --version` output, and scoped Clang version (`23.1.8`). Isolate `PATH` / compiler invocation so ambient `~/.blood/default` cannot be used silently, backed by a failing negative control.
  - **Bor revision:** exact `convesoft/bor` commit SHA tested.
  - **Target configuration:** `--target x86_64-unknown-none --emit staticlib`, removal of `BLOOD_CPU=-mgeneral-regs-only`, and any minimal disposable-checkout Makefile override needed before Bor's own adoption PR lands.
  - **Verification evidence:** exact commands and verdicts for Bor host tests, `blood lint`, `tools/test_insn_check.py`, link-time `tools/insn_check.py` audits across all kernel/userspace/linked artifacts, linked vs archive undefined-symbol checks, and Krona's QEMU guest suite (`dev verify boot` / `dev checks`).
  - **Reproducibility:** clean replay from the recorded `(convesoft/blood SHA, convesoft/bor SHA, Clang version, command)` tuple, cleaning up `$TMPDIR` scratch files on exit.

Non-goals:
- Adding a placeholder success command before `blf-3ra6pj` lands.
- Modifying Bor's tracked files, `workspace.blood` pin, CI workflows, or Mara items inside `convesoft/bor` (those belong to a separate downstream adoption increment in `convesoft/bor`).
- Baking Krona-specific UEFI, Bor ABI, or linker-script rules into the Blood compiler (`ADR-5`).

## Questions the implementing agent must resolve

- How `dev verify krona` locates the Bor reference repository (for example an explicit CLI argument or env path with a clear fail-closed error when missing rather than silently skipping or passing).
- What minimal disposable-checkout Makefile override is needed if Bor `main` still builds `build/kernel.o` / `build/job.o` / `build/supervisor` without `--target x86_64-unknown-none` at the time this task runs.
- How compiler provenance is proved deterministically (for example isolated `PATH` containing only the candidate binary, SHA-256 check, and a negative control proving a missing or broken candidate binary fails instead of falling back to `~/.blood/default`).

## Observable acceptance criteria

- `dev verify krona` runs against a disposable copy of `convesoft/bor` at a recorded commit SHA (baseline `28416861898975f032fc12dd93914f7d148952e4` or newer), proves exact candidate-compiler provenance (including a failing negative control against ambient fallback), compiles Krona with `--target x86_64-unknown-none` without `BLOOD_CPU=-mgeneral-regs-only`, passes all `tools/insn_check.py` checks (`build/kernel.o`, `build/job.o`, userspace executables, `--linked %/krona.so`) with zero host-runtime symbol leakage, passes Krona's QEMU guest verification suite, and prints the complete reproducible handoff record.
- The source `convesoft/bor` checkout and `~/.blood/default` stay untouched (`git status` clean).
- `dev check --variant assumptions` and `dev checks` pass.

## Dependencies and downstream consumers

- Blocked by: `blf-3ra6pj` (`dev verify freestanding`, and transitively `blf-907xeq`, `blf-f6t6ky`, `blf-4v90gy`, `blf-67jj7a`, `blf-z43cfs`).
- Downstream consumer: `convesoft/bor` ([convesoft/bor/.zban/bor-g6ax28.md](https://github.com/convesoft/bor/blob/main/.zban/bor-g6ax28.md), Bor `GOAL-KRONA`, `GOAL-BLOOD`, `ADR-HANDOFF`, `ADR-NATIVE-BLOOD`).

## Relevant Mara IDs

- `GOAL-2`, `REQ-FREESTANDING-NO-HOST-RT`, `REQ-FREESTANDING-ISA-ABI`, `REQ-FREESTANDING-TRAPS`, `REQ-FREESTANDING-LINK-ABI`, `ADR-5`, `ADR-6`

## Architectural direction (preferred starting points, subject to engineering validation)

- **Compiler adoption:** Require both fork verification suites (`dev checks` + `dev verify freestanding`), reproducible compiler provenance (exact SHA, build variant, binary SHA-256, `blood --version`, scoped Clang version, isolated `PATH` negative control), and independent Bor verification before recommending downstream adoption.
- **Upstream compatibility:** Keep Krona-specific policy in Bor (`ADR-5`) and preserve a practical path back to official upstream releases.
