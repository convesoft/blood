---
title: Add dev verify freestanding reference check for x86-64 freestanding codegen
status: done
type: task
priority: high
parent: blf-ze54ar
blocked_by:
  - blf-f6t6ky
  - blf-4v90gy
  - blf-67jj7a
  - blf-z43cfs
created_at: 2026-12-30T21:39:09Z
closed_at: 2026-12-31T12:44:20Z
---

## Motivation and intended outcome

Compiler unit tests alone cannot prove that freestanding `x86_64-unknown-none` output links cleanly with an external ELF64 linker, obeys every kernel ISA and red-zone invariant, preserves hosted behavior on real workloads, and catches regressions. In particular, Bor's `tools/insn_check.py` does not detect red-zone accesses (`RISK-REDZONE-AUDIT-GAP`), and archive-level symbol inspection alone misses differences between archive members and symbols retained after `--gc-sections`.

Intended outcome: add a real `dev verify freestanding` command in `dev.toml` backed by fork-owned Blood code under `tools/fork/` that builds the candidate fork compiler, compiles freestanding x86-64 reference fixtures (including Bor's four checked-transfer callbacks), inspects real linked and archive ELF64 outputs plus disassembly, runs hosted behavioral equivalence checks and failing negative controls, and flips verified `REQ-FREESTANDING-*` contracts from `Draft` to `Accepted` with `@mara verifies` markers (`ADR-6`).

## Relevant existing evidence and source references

- Bor checked-transfer fixtures and checks (aligned with Bor `RISK-HOST` and [convesoft/bor/.zban/bor-g6ax28.md](https://github.com/convesoft/bor/blob/main/.zban/bor-g6ax28.md)):
  - [convesoft/bor/experiments/blood/README.md](https://github.com/convesoft/bor/blob/main/experiments/blood/README.md)
  - [convesoft/bor/experiments/blood/main.blood](https://github.com/convesoft/bor/blob/main/experiments/blood/main.blood) (`slice_trap`, `slice_local`, `loop_trap`, `loop_local`)
  - [convesoft/bor/experiments/blood/test.c](https://github.com/convesoft/bor/blob/main/experiments/blood/test.c) (49 slice length pairs across `{0, 1, 63, 64, 65, 2^32, UINT64_MAX}` and 9 loop transfer cases)
  - [convesoft/bor/experiments/blood/check.sh](https://github.com/convesoft/bor/blob/main/experiments/blood/check.sh)
- Bor instruction audit rules ([convesoft/bor#95](https://github.com/convesoft/bor/pull/95), [convesoft/bor/.zban/archive/bor-4j836e.md](https://github.com/convesoft/bor/blob/main/.zban/archive/bor-4j836e.md), Bor `REQ-KERNEL-INSNS`): [convesoft/bor/tools/insn_check.py](https://github.com/convesoft/bor/blob/main/tools/insn_check.py) (vector registers `%xmm`/`%ymm`/`%zmm`/`%mm`/`%k0..7`, x87 `%st`/`f*`, FP/vector state instructions, `%fs:`/`%gs:`/TLS instructions, `syscall`/`sysret`, `(bad)`).
- Fork runner and Mara setup: `tools/fork/bfork.blood`, `tools/fork/bfork_tests.blood`, `dev.toml`, `docs/fork/freestanding.mara.md`.

## Scope and explicit non-goals

In scope:
- Declare `dev verify freestanding` in `dev.toml` driven by pure-Blood tooling under `tools/fork/` (never new `.sh` or `.py` scripts, per `AGENTS.md` and `ADR-1`).
- Compile freestanding x86-64 fixtures with the candidate fork compiler binary (`target/fork/blood`) across `--dev` and `--release` without setting `BLOOD_CPU`:
  - All four checked-transfer callbacks (`slice_trap`, `slice_local`, `loop_trap`, `loop_local`).
  - A dedicated callback-only freestanding fixture containing exclusively `@c_fn(..., signal_safe: true)` entry points (zero `@export` and zero non-`signal_safe` `@c_fn` declarations) verifying `REQ-FREESTANDING-LINK-ABI` without dummy `@export` wrappers (since Bor's historical `experiments/blood/main.blood` includes `@export("root")`).
  - Red-zone-pressure leaf function, auto-vectorization-pressure byte/struct loop, `extern service` C ABI round-trip, typed `fails { ... }`, and `--emit-header` C11 compile check.
- Link each callback with `ld --gc-sections --no-undefined` against declared C service stubs alone, reporting both archive-level symbols (`nm -g` / `ar`) and retained linked symbols (`nm`, `nm -u`, `readelf -s`), failing on any host runtime or trap symbol (`__blood_trap_*` pulling in libc, `dprintf`, `printf`, `fflush`, `_exit`, `mmap`, `sigaction`, `environ`, `pthread_*`, `errno`).
- Inspect object and linked disassembly (`objdump -d --no-show-raw-insn` and `objdump -r`) to fail on vector/x87/FP-state/`cpuid`/`%fs:`/`%gs:`/`syscall`/`sysret`/`(bad)` instructions and negative `%rsp` red-zone accesses.
- Run hosted behavioral equivalence (49 slice pairs, 9 loop cases) and verify actual trapping on an out-of-bounds/overflow case.
- Include failing negative controls proving each detector catches real regressions (hosted Linux object triggers SIMD/red-zone check, missing `extern service` fails `--no-undefined`, broken safety check fails trap test).
- Tag verification tests under `tools/fork/` with `@mara verifies` for `REQ-FREESTANDING-TARGET`, `REQ-FREESTANDING-NO-HOST-RT`, `REQ-FREESTANDING-ISA-ABI`, `REQ-FREESTANDING-TRAPS`, `REQ-FREESTANDING-LINK-ABI`, and `REQ-FREESTANDING-HOSTED-PARITY`, and flip those requirements from `Draft` to `Accepted` once proven.

Non-goals:
- Adding any placeholder or always-pass `dev verify freestanding` command before `blf-f6t6ky`, `blf-4v90gy`, `blf-67jj7a`, and `blf-z43cfs` land.
- Booting Krona in QEMU (covered by `blf-n3nk5x`).
- Placing `@mara` comments inside upstream `compiler/` files (`ADR-6`).

## Observable acceptance criteria

- `dev verify freestanding` runs cleanly through `dev`, executes against the candidate fork compiler binary in a private `$TMPDIR` scratch directory (removing scratch files on exit), passes every positive check and negative control, and prints exact artifact/symbol/disassembly verdicts.
- `mara project validate` and `dev check --variant assumptions` pass with `REQ-FREESTANDING-*` accepted and linked in `mara query view enforcement-map`.
- `dev checks` and `dev build` pass.

## Dependencies and downstream consumers

- Blocked by: `blf-f6t6ky`, `blf-4v90gy`, `blf-67jj7a`, `blf-z43cfs` (and transitively `blf-907xeq`).
- Unblocks: `blf-n3nk5x` (`dev verify krona`).

## Relevant Mara IDs

- `GOAL-2`, `REQ-FREESTANDING-TARGET`, `REQ-FREESTANDING-NO-HOST-RT`, `REQ-FREESTANDING-ISA-ABI`, `REQ-FREESTANDING-TRAPS`, `REQ-FREESTANDING-LINK-ABI`, `REQ-FREESTANDING-HOSTED-PARITY`, `ADR-6`, `RISK-REDZONE-AUDIT-GAP`

## Architectural direction (preferred starting points, subject to engineering validation)

- **Red-zone discipline:** Require explicit verification with negative controls. Bor's current instruction checker (`tools/insn_check.py`) does not detect red-zone accesses; its official 0.0.28 baseline recorded 270 leaf red-zone accesses with kernel interrupts disabled. `dev verify freestanding` must verify zero red-zone accesses directly with a failing negative control.
- **Upstream compatibility:** Keep fork verification under `tools/fork/` per `ADR-6` without marking upstream `compiler/` files.

## Implementation & verification summary

Implemented the pure-Blood `dev verify freestanding` verification suite under `tools/fork/` and promoted all six `REQ-FREESTANDING-*` requirements in `docs/fork/freestanding.mara.md` to `Accepted`:

- `tools/fork/verify_freestanding.blood` & `tools/fork/verify_freestanding_tests.blood`: pure-Blood verification harness and analyzers (`line_has_redzone_access`, `audit_disassembly`, `audit_undef_symbols`, `audit_archive_undef_symbols`, `audit_bare_ir`, `audit_bare_header`, `cmd_verify_freestanding`, `cmd_verify`) carrying `@mara verifies` markers for all 6 `REQ-FREESTANDING-*` requirements (`ADR-6` compliant: zero `@mara` markers in `compiler/` or `std/`).
- `tools/fork/bfork.blood` & `dev.toml`: added `run_with_env_capture`, wired `bfork verify freestanding [--dev|--release]`, declared `[task.verify.variant.freestanding]` (`needs = ["build"]`), and added `ld`, `nm`, `objdump`, `readelf` to `[doctor]`.
- Real compiler bugs caught and fixed by the new end-to-end suite:
  - `compiler/llvm/llvm_unit_entry.blood` & `compiler/llvm/llvm_unit/decls.blood`: bare `--emit ir` entry shards (`0000-entry.ll`) now omit TLS arena setup, `@llvm.threadlocal.address.p0`, `@__blood_argc`/`@__blood_argv`, and `buf_flush`.
  - `compiler/llvm/runtime/bare.blood`, `compiler/llvm/llvm_unit/decls.blood`, `compiler/llvm/llvm_unit.blood`: added `bare_rt_decl_allowed` and filtered hosted-only `RT_SIGS` declarations out of `push_tracked_rt_decl_rows` / `push_tracked_rt_decls` on bare targets, eliminating dead `GLOBAL HIDDEN UND` hosted export/arena symbols (`__blood_arena_cap`, `__blood_arena_restore`, `__blood_arena_foreign_exit`, `__blood_export_enter`, `__blood_export_leave`) from `--dev` (`-O0`) ELF `.symtab`s.
  - `compiler/llvm/bare_rt_tests.blood`: added unit tests for `bare_rt_decl_allowed`, `push_tracked_rt_decls(..., bare: true)`, and bare `unit_entry_ir_tracked`.
- `docs/fork/freestanding.mara.md`: accepted all 6 `REQ-FREESTANDING-*` requirements and updated resolved v1 choices; `docs/targets.md`: corrected `Ffi.none.c_flags` wording.

### Verification commands & results
- `dev test compiler/llvm/bare_rt_tests.blood` -> `7/7 passed`.
- `dev checks` -> `zban check` clean, `mara project validate` 0 errors/0 warnings, Mara `enforcement-map` shows all 6 `REQ-FREESTANDING-*` `accepted`/`behavioral`, `tools/fork` 0 lint findings, `kaizen --strict` 23/23 clean, lint ratchet 0 new, `17/17` fork tests passed, `62/62` workspace reaching tests passed.
- `dev verify freestanding` (`target/fork/blood` `0.0.28` + scoped Clang `23.1.8`) -> `ALL CHECKS PASSED`:
  - Group 1: target identity, aliases, `@target(os = "none")`, `Ffi.none`, 19 IR shards, and refusals (`--emit exe/dylib/cdylib`, `--lto`, `--rt-prefix`).
  - Group 2: Bor's 4 checked-transfer callbacks (`--dev` & `--release`, archive/linked zero-leakage audits, `ld -r`/`ld -static --gc-sections --no-undefined`, 49+9 equivalence).
  - Group 3: callback-only `@c_fn(..., signal_safe: true)` staticlib, freestanding C11 header (`clang --target=x86_64-unknown-none -ffreestanding -std=c11 -Wall -Werror`), `--gc-sections`, hosted parity, and `--no-undefined` negative control.
  - Group 4: ISA/ABI + red-zone (`bare rel=155 insns / dev=248 insns clean`, SysV64 7-arg + struct ptr + 32-byte sret round-trip; hosted Linux fixture negative control on `leaf_redzone`/`simd_pressure` caught `redzone=4, vector_fp=14`, covering both plain and indexed `%rsp` red-zone forms).
  - Group 5: 6 `SIGILL` (`ud2`) traps (`bounds`, `overflow`, `divzero`, `requires`, `ensures`, `assert`), typed `fails { ... }`, standalone zero-libc static link, and bare `Vec<u64>` / `@budget(max_steps)` / C `errno` refusals.
