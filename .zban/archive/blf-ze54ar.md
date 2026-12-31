---
title: Implement freestanding x86-64 target (x86_64-unknown-none) for kernel code
status: done
type: epic
priority: high
created_at: 2026-12-30T21:39:09Z
closed_at: 2026-12-31T13:16:46Z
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

## Roadmap completion summary

All 7 implementation and verification increments of the `x86_64-unknown-none` freestanding compiler roadmap are complete and verified:

1. `blf-907xeq` — PR #3 (`2e6799891`): target identity (`x86_64-unknown-none`, `none-x64`, `x86_64-unknown-none-elf`), `TargetOsKind.Bare`, `os_tag = 4`, `@target(os = "none")`, `Ffi.none`, `Option<ErrnoKind>`, bare `staticlib`/`ir` routing, hosted link/LTO/`--rt-prefix` refusals, cache isolation.
2. `blf-f6t6ky` — PR #4 (`104b9dfc2`): dedicated 64-bit freestanding runtime `compiler/llvm/runtime/bare.blood`, direct `fastcc` `@export` wrappers, centralized `bare_unsupported_op`, post-emit `bare_check_emitted_ir` guard.
3. `blf-4v90gy` — PR #5 (`8c7b2203f`): kernel-safe x86-64 codegen (`noredzone`, `-x87,-mmx,-sse` enforced after overrides, no inline stack probes, disabled `BMI2`/`CRC32C`/`PCLMUL`/crypto/preemption, `-ffreestanding -mno-red-zone -mgeneral-regs-only -fno-stack-protector`, `-fPIC` default on bare C sources, expanded `c_flag_allowed`).
4. `blf-67jj7a` — PR #6 (`ab2da8e88`): site-free, blame-free `ud2` trap lowering (`unit_strips_blame`, `ptr null` trap site, zero per-function `.fn_*` blame tables on bare) preserving all 6 safety checks and typed `fails { ... }`.
5. `blf-z43cfs` — PR #7 (`f79508a32`): bare-only `@c_fn(..., signal_safe: true)` staticlib rooting and hook-free freestanding C11 `--emit-header`.
6. `blf-3ra6pj` — PR #8 (`2e1da2893`): pure-Blood `dev verify freestanding` suite, bare entry IR & `--dev` dead-decl hardening (`bare_rt_decl_allowed`), and Mara acceptance of all 6 `REQ-FREESTANDING-*` requirements.
7. `blf-n3nk5x` — PR #9 (`feat/dev-verify-krona`): pure-Blood `dev verify krona` / `dev verify krona-release` downstream kernel verifier proving compiler provenance (companion `.provenance` stamp, `BLOOD_TOOLCHAIN=local`, isolated `PATH` and mismatched-pin negative controls), Bor `21903852931b` host check/lint/test/build (`86/86`), `tools/test_insn_check.py`, all 5 EFI/compat image builds & `tools/insn_check.py` audits, 0 leaked host symbols, 0 red-zone accesses across 26,401 kernel/userspace instructions, and `make check-boot` (37 check script invocations across `check-guests`, `check-builds`, `check-merge`, `check-uxn`).

Downstream adoption inside `convesoft/bor` (`bor-g6ax28`) stays cleanly separated as its own increment in `convesoft/bor` (`ADR-5`).
