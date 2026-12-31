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

- Upstream PR `anomalyco/blood#2225` (`simon/os-pr03-target-none`, open, unmerged, and `CONFLICTING` on `dev`; based on pre-v0.0.28 ancestor `00a6106df` prior to commit `458748c05` / `#9513` deleting `target_contract.blood` and introducing `v0.0.28`'s closed `TargetSpec`): establishes the reviewed public target interface (`ADR-4`), leaves `is_freestanding()` false and POSIX runtime interim, and leaves 15 to 17 unresolved external symbols in bare archives.
- Downstream `convesoft/bor` alignment (native `zban` and Mara links stay project-local; cross-repo links are repository-qualified Markdown):
  - Merged [convesoft/bor#95](https://github.com/convesoft/bor/pull/95) ([convesoft/bor/.zban/archive/bor-4j836e.md](https://github.com/convesoft/bor/blob/main/.zban/archive/bor-4j836e.md)): [convesoft/bor/tools/insn_check.py](https://github.com/convesoft/bor/blob/main/tools/insn_check.py) (now 23 unit tests) enforces `REQ-KERNEL-INSNS` (zero vector, x87, FP-state, TLS, and syscall instructions across kernel objects and linked `krona.so`; does not check red-zone, see `RISK-REDZONE-AUDIT-GAP`).
  - Merged [convesoft/bor#96](https://github.com/convesoft/bor/pull/96) (commit `28416861898975f032fc12dd93914f7d148952e4`, closing [convesoft/bor/.zban/archive/bor-8ta7cw.md](https://github.com/convesoft/bor/blob/main/.zban/archive/bor-8ta7cw.md)): upgraded Bor and Krona to official Blood `0.0.28` with zero `.blood` edits (59/59 host tests, 0 lint, 23/23 `test_insn_check.py`, 16/16 PASS across 20 QEMU guests), aligning Bor with this fork's `v0.0.28` base.
  - [convesoft/bor/experiments/blood/README.md](https://github.com/convesoft/bor/blob/main/experiments/blood/README.md): four checked-transfer callbacks (`slice_trap`, `slice_local`, `loop_trap`, `loop_local`) and hosted equivalence suite (49 slice pairs, 9 loop cases).
  - Related Bor issues: [convesoft/bor/.zban/bor-g6ax28.md](https://github.com/convesoft/bor/blob/main/.zban/bor-g6ax28.md) (kernel policy migration epic), [convesoft/bor/.zban/bor-q91rm0.md](https://github.com/convesoft/bor/blob/main/.zban/bor-q91rm0.md) (host-dependency tracing), and [convesoft/bor/.zban/bor-hsq3s0.md](https://github.com/convesoft/bor/blob/main/.zban/bor-hsq3s0.md) (measuring Blood compiler changes).
  - Cross-project Mara mapping, downstream verification/adoption handoff, and the compiler-limitation feedback loop are documented in `docs/fork/freestanding.mara.md`.

## Architectural direction (preferred starting points, subject to engineering validation)

- **Heap allocation:** Defer a general-purpose kernel allocator until a concrete workload requires one. Preserve the non-allocating freestanding subset and reject unsupported dependencies clearly.
- **Upstream compatibility:** Minimize divergence, reuse existing compiler abstractions, and preserve a practical path back to official upstream releases.
- **Handoff from `blf-907xeq`:** Because `std/rt/*.blood` calls `std.os.target()` (which fails closed on `os_tag = 4` under the 4-variant `v0.0.27` seed bridge), `blf-907xeq` lands the minimal bare emit-closure boundary (`close_emit_target`, `CloseRuntimePolicy.OmitBareStrFlush`, `push_noop_crash_stubs`, `RUNTIME_COMMON_C_DECLS`) so bare `--emit staticlib` and `--emit ir` work end-to-end while keeping `TargetProfile.is_freestanding() == false`. `blf-f6t6ky` replaces that interim hosted `write_unit_runtime` unit with a genuine zero-libc, zero-TLS 64-bit freestanding runtime unit.
