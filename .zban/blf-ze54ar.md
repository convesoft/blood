---
title: Implement freestanding x86-64 target (x86_64-unknown-none) for kernel code
status: todo
type: epic
priority: high
created_at: 2026-12-30T21:39:09Z
---

Goal: make `convesoft/blood` compile freestanding x86-64 (`x86_64-unknown-none`) ELF64 objects and static libraries suitable for operating system kernels such as Krona without Linux, POSIX, or libc runtime dependencies, red-zone violations, implicit SIMD/FP/TLS instructions, or silent removal of Blood safety checks, while preserving hosted-target behavior and keeping fork deltas small against upstream Blood.

## Architecture and governance

Normative product intent lives in `docs/fork/freestanding.mara.md`:
- Goal: `GOAL-2` (`Accepted`)
- Requirements (all `Draft` until implemented and verified): `REQ-FREESTANDING-TARGET`, `REQ-FREESTANDING-NO-HOST-RT`, `REQ-FREESTANDING-ISA-ABI`, `REQ-FREESTANDING-TRAPS`, `REQ-FREESTANDING-LINK-ABI`, `REQ-FREESTANDING-HOSTED-PARITY`
- Accepted architectural boundaries: `ADR-4` (align public target interface with upstream PR `anomalyco/blood#2225` atop v0.0.28 `target_profile.blood`), `ADR-5` (keep `x86_64-unknown-none` generic; exclude Krona-specific UEFI, Bor ABI, and linker-script policies), `ADR-6` (verify compiler contracts via `@mara verifies` in `tools/fork/` without marking upstream `compiler/` files)
- Operational risks: `RISK-REDZONE-AUDIT-GAP`, `RISK-UPSTREAM-TARGET-DRIFT`

## Execution roadmap and dependency graph

1. `blf-907xeq`: target identity (`x86_64-unknown-none`, `none-x64`, `x86_64-unknown-none-elf`, `os_tag = 4`, `@target(os: "none")`, `Ffi.none`, `Option<ErrnoKind>`) and bare `--emit staticlib` and `--emit ir` routing. Ready immediately.
2. `blf-f6t6ky` (after `blf-907xeq`, parallel with `blf-4v90gy`): freestanding x86-64 runtime independence and emit-closure isolation (zero Linux, POSIX, or libc symbols, 64-bit bare runtime unit, host-side `const` and `@derive` preserved).
3. `blf-4v90gy` (after `blf-907xeq`, parallel with `blf-f6t6ky`): kernel-safe x86-64 code generation (`noredzone` and `-mno-red-zone`, `-mgeneral-regs-only` and soft-float default, zero `%fs:` or `%gs:` TLS, stack, relocation, and cache-key discipline).
4. `blf-67jj7a` (after `blf-f6t6ky`, parallel with `blf-4v90gy` and `blf-z43cfs`): freestanding trap and failure handling (preserve bounds, overflow, div-zero, and contract checks plus `fails` without hosted trap helpers; closes Bor's `slice_trap` and `loop_trap`).
5. `blf-z43cfs` (after `blf-f6t6ky`, parallel with `blf-4v90gy` and `blf-67jj7a`): freestanding ELF64 entry points, C ABI, and external-linker staticlib contract (`ld -r --gc-sections`, `ld -static --gc-sections --no-undefined`, `@export` and `@c_fn` rooting, `--emit-header`, freestanding `memcpy` and `memset` contract).
6. `blf-3ra6pj` (after `blf-f6t6ky`, `blf-4v90gy`, `blf-67jj7a`, and `blf-z43cfs`): `dev verify freestanding` reference verification suite (checked-transfer suite, archive vs linked symbol checks, disassembly and red-zone audit, hosted parity, negative controls, flipping `REQ-FREESTANDING-*` to `Accepted`).
7. `blf-n3nk5x` (after `blf-3ra6pj`): `dev verify krona` real downstream Krona build, `bor-4j836e` instruction audit, candidate-compiler provenance proof, and 20-guest QEMU boot verification.

## Upstream and downstream evidence

- Upstream PR `anomalyco/blood#2225` (`simon/os-pr03-target-none`, open and code-clean on post-v0.0.28 `dev`): establishes the public target interface (`ADR-4`), leaves `is_freestanding()` false and POSIX runtime interim, and leaves 15 to 17 unresolved external symbols in bare archives.
- Downstream Bor (`~/Work/github.com/convesoft/bor`):
  - Merged PR #95 (`bor-4j836e`): `tools/insn_check.py` (22 unit tests) enforces zero vector/x87/FP-state/TLS/syscall instructions across kernel objects and linked `krona.so` (does not check red-zone; see `RISK-REDZONE-AUDIT-GAP`).
  - `experiments/blood/`: four checked-transfer callbacks (`slice_trap`, `slice_local`, `loop_trap`, `loop_local`) and hosted equivalence suite (49 slice pairs, 9 loop cases).
  - `.zban/bor-g6ax28.md`: Bor's separate downstream kernel policy migration epic.
