---
title: Add dev verify freestanding reference check for x86-64 freestanding codegen
status: todo
type: task
priority: high
parent: blf-ze54ar
blocked_by:
  - blf-f6t6ky
  - blf-4v90gy
  - blf-67jj7a
  - blf-z43cfs
created_at: 2026-12-30T21:39:09Z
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
