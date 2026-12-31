---
title: Add dev verify krona downstream kernel verification check
status: done
type: task
parent: blf-ze54ar
blocked_by:
  - blf-3ra6pj
created_at: 2026-12-30T21:39:09Z
closed_at: 2026-12-31T13:16:26Z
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

## Implementation & verification summary

Implemented the pure-Blood `dev verify krona` downstream kernel verification runner and declared `[task.verify.variant.krona]` in `dev.toml`:

- `tools/fork/verify_krona.blood` & `tools/fork/verify_krona_tests.blood`:
  - `parse_verify_krona_args`: accepts `--dev`/`--release`, `--bor <path>` / `BLOOD_BOR_DIR`, and `--bor-rev <rev>` / `BLOOD_BOR_REV`, failing closed when no Bor path is provided. Canonicalizes `--bor` via `git -C <dir> rev-parse --show-toplevel` so relative paths work cleanly.
  - Companion `.provenance` verification (`parse_build_provenance`) + `BLOOD_TOOLCHAIN=local` + `build_isolated_path`: `bfork build` writes `${out_bin}.provenance` (`sha`, `dirty`, `variant`, `sha256`), and `verify krona` refuses stale/mismatched binaries, sets `BLOOD_TOOLCHAIN=local` on every candidate invocation (including `smoke_test_built_blood`, `--version`, `--std-store`, and Bor commands), strips `~/.blood` and any ambient `blood` directory from `PATH`, and enforces both an empty-bin `PATH` negative control and a two-sided `toolchain: "9.9.9"` dispatch control (`blood check` fails with `BLOOD_TOOLCHAIN`/`BLOOD_TOOLCHAIN_ACTIVE` unset and `BLOOD_TOOLCHAIN_AUTO=0`, and succeeds with `BLOOD_TOOLCHAIN=local`).
  - `patch_bor_makefile_for_freestanding`: patches only the disposable `$TMPDIR` clone's `Makefile` to replace `BLOOD_CPU=-mgeneral-regs-only blood build $(@F:.a=) --release --emit staticlib -o $@` with `blood build $(@F:.a=) --target x86_64-unknown-none --release --emit staticlib -o $@` (with `BLOOD_CPU` unset in the environment).
  - `verify_krona_archives_and_objects`: audits `build/krona.a` and `build/compat.a` via `audit_archive_undef_symbols`, audits standalone userspace binaries (`build/supervisor`, `build/unsupported/supervisor`, `build/handler`, `build/compat-trace/handler`) via `audit_undef_symbols`, and runs `require_clean_disasm` (red-zone + ISA audit) across `build/kernel.o`, `build/job.o`, `build/supervisor`, and `build/handler`.
  - `format_krona_handoff_record` & `count_make_check_scripts`: prints the full 5-section adoption handoff record matching `docs/fork/freestanding.mara.md`, dynamically counting executed `python3 -B tools/` check scripts from `make check-boot` output and recording shell-quoted, variant- and revision-preserving replay commands.
- `tools/fork/verify_freestanding.blood` & `tools/fork/verify_freestanding_tests.blood`: wired `bfork verify krona` dispatch and extended `audit_archive_undef_symbols` to admit intra-archive Blood symbols (`__blood_*`, `blood$*`, `.fn_*`, `.blame_*`) defined within the same archive while rejecting unrelated dot-prefixed symbols.
- `tools/fork/bfork.blood` & `dev.toml`: stamped `${out_bin}.provenance` in `cmd_build`, passed `BLOOD_TOOLCHAIN=local` in `smoke_test_built_blood`, updated `usage()`, and declared `[task.verify.variant.krona]` and `[task.verify.variant.krona-release]`.

### Reproducible Downstream Verification & Adoption Handoff Record

- **convesoft/blood baseline:** `2e1da2893927b2b28d874093515f44fddcea6a6f` (PR #8 merged on `main`; PR #9 adds `tools/fork/` verification only, zero `compiler/`/`std/` changes; verified clean `dirty=0` on PR #9 head)
- **Build variant & binary:** `--dev`, `target/fork/blood`, SHA-256 `8da30b92cbcdeacefc7888fe43446b9fc39444fd789be94ebce0c4ac08cafc03`, `blood 0.0.28 (store vintage #b6a0044a)`
- **Scoped Clang:** `clang version 23.1.8 (https://github.com/llvm/llvm-project 8bd1f7f0e77138b8a5a310dd1d74e74510aa32a3)`
- **Toolchain isolation:** PASS (`BLOOD_TOOLCHAIN=local`; `which blood` resolved only to `${scratch}/cand-bin/blood`; empty-bin `PATH` control and two-sided `9.9.9` workspace-pin dispatch control verified)
- **convesoft/bor SHA:** `21903852931b6c9f2925a9feb9070d5d3027d4d1` (source checkout clean and `HEAD` unchanged before and after)
- **Target configuration:** `--target x86_64-unknown-none --release --emit staticlib`, `BLOOD_CPU` unset, `BLOOD_TOOLCHAIN=local` (disposable Makefile override only)
- **Verification verdicts:**
  - `dev checks` (in `convesoft/blood`): PASS (`zban check`, `mara project validate`, `tools/fork` 0 lint findings, `kaizen --strict` 23/23, lint ratchet 0 new, `21/21` fork tests, `62/62` workspace tests).
  - Bor host `blood check` + `blood lint` + `blood build -o build/krona` + `blood test`: PASS (`86/86` host tests passed, 0 lint).
  - Bor `python3 -B tools/test_insn_check.py`: PASS (`OK (skipped=2)`).
  - Bor `make check-boot`: PASS (exit 0; 37 `python3 -B tools/` check script invocations across all 5 EFI/compat image variants, including link-time `tools/insn_check.py` on `kernel.o`, `job.o`, userspace binaries, and `--linked %/krona.so`, plus `check-guests`, `check-builds`, `check-merge`, `check-uxn`).
  - Archive & linked symbol audits: PASS (`nm -u` + `nm -g --defined-only` on `build/krona.a`, `build/compat.a`: 0 leaked host symbols; `nm -u` on `supervisor`, `unsupported/supervisor`, `handler`, `compat-trace/handler`: 0 undefined symbols).
  - Red-zone & ISA audit: PASS (`objdump -d --no-show-raw-insn` on `build/kernel.o=24862`, `build/job.o=473`, `build/supervisor=841`, `build/handler=225` = **26,401** instructions: **0 red-zone**, **0 SIMD/x87/TLS**; down from 270 leaf red-zone accesses on official `0.0.28`).
- **Replay command:** `BLOOD_BOR_DIR='<path-to-bor>' BLOOD_BOR_REV='21903852931b6c9f2925a9feb9070d5d3027d4d1' dev verify krona` (or `dev verify krona-release`; disposable `$TMPDIR` scratch removed on exit).
