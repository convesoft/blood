---
title: Enforce kernel-safe x86-64 code generation (no red-zone, no implicit SIMD/FP, no TLS)
status: done
type: task
priority: high
parent: blf-ze54ar
blocked_by:
  - blf-907xeq
created_at: 2026-12-30T22:50:26Z
closed_at: 2026-12-31T11:28:21Z
---

## Motivation and intended outcome

Blood's hosted x86-64 defaults assume user-space Linux execution: `x86-64-v3` (AVX2), 128-byte SysV red-zone below `%rsp`, `%fs:`/`%gs:` thread-local storage, `"probe-stack"="inline-asm"` assuming OS guard pages, and `-fPIC`. Kernel and interrupt-safe code (such as Krona) faults or corrupts state if compiler output touches unsaved SIMD/FP/x87 registers, writes below `%rsp` into the red-zone, accesses `%fs:`/`%gs:`, or emits `cpuid`/`syscall`/`sysret`. Today Bor must work around part of this with `BLOOD_CPU=-mgeneral-regs-only`, which still does not enforce `-mno-red-zone` or eliminate implicit TLS.

Intended outcome: `x86_64-unknown-none` generates kernel-safe x86-64 machine code by default (without `BLOOD_CPU` environment workarounds) across both `--dev` and `--release`: no red-zone, no implicit vector/FP/x87/FP-state/`cpuid` instructions, no implicit `%fs:`/`%gs:` TLS accesses, no `syscall`/`sysret`, and safe stack/relocation/cache-key handling.

## Relevant existing evidence and source references

- Bor's merged [convesoft/bor#95](https://github.com/convesoft/bor/pull/95) ([convesoft/bor/.zban/archive/bor-4j836e.md](https://github.com/convesoft/bor/blob/main/.zban/archive/bor-4j836e.md), verified on `0.0.28` in [convesoft/bor#96](https://github.com/convesoft/bor/pull/96)): [convesoft/bor/tools/insn_check.py](https://github.com/convesoft/bor/blob/main/tools/insn_check.py) and `tools/test_insn_check.py` (23 unit tests) implement Bor `REQ-KERNEL-INSNS` and define the exact forbidden instruction families for kernel objects:
  - Vector registers: `%xmmN`, `%ymmN`, `%zmmN`, `%mmN`, `%k0..7`.
  - x87/FP: `%st`, `%st(N)`, `f*` mnemonics.
  - Vector/FP state: `vzeroupper`, `vzeroall`, `ldmxcsr`, `stmxcsr`, `vldmxcsr`, `vstmxcsr`, `emms`, `femms`, `fxsave*`, `fxrstor*`, `xsave*`, `xrstor*`, `xgetbv`, `xsetbv`, `wait`.
  - TLS/segment: `fs`/`gs` prefixes, `%fs`/`%gs` operands, `rdfsbase`, `wrfsbase`, `rdgsbase`, `wrgsbase`, `swapgs`, `lfs*`, `lgs*`.
  - Host syscall / undecoded: `syscall`, `sysret`, `sysretq`, `(bad)`.
  - Note (`RISK-REDZONE-AUDIT-GAP`): `tools/insn_check.py` does not check red-zone accesses; this issue and `blf-3ra6pj` must verify red-zone discipline directly.
- Existing v0.0.28 owners:
  - `compiler/codegen/simd_target.blood`: already parses `-mgeneral-regs-only`, `+soft-float`, `-sse`, `-sse2`, `-avx*`, and guards x86-64 SIMD/crypto dispatch (`x86_clear_general_regs`, `target_has_pclmul`, `x86_cpu_has_mask_allowed`).
  - `compiler/llvm/runtime/sigs.blood` (`target_cpu_attr_suffix`, `target_feature_attr_row`, `unit_stack_probe_attrs`).
  - `compiler/codegen/layout.blood:423` (already disables paired 16-byte TLS on freestanding) and `compiler/llvm/preempt.blood:10` (preemption check gating).
  - `compiler/emit/libllvm.blood` (`ObjOptions`, hardcoded `-fPIC`), `compiler/emit/cc_digest.blood`, `compiler/emit/native.blood`, `compiler/emit/cc/objcache.blood`.

## Scope and explicit non-goals

In scope:
- Default CPU and feature policy for `x86_64-unknown-none`: general-purpose x86-64 baseline with no implicit SSE/SSE2/AVX/AVX2/AVX-512/MMX/x87 usage and scalar/software crypto with no `cpuid` dispatch, reusing `compiler/codegen/simd_target.blood`.
- Red-zone discipline: emit `noredzone` function attribute in LLVM IR and pass `-mno-red-zone` when compiling objects for `x86_64-unknown-none` across user, glue, and runtime units.
- Zero implicit TLS in user and glue codegen: prevent emission of `@llvm.threadlocal.address.p0` / `thread_local` globals (`%fs:`/`%gs:`) across emitted user and glue LLVM units for `x86_64-unknown-none`, and fail closed if a freestanding user unit attempts to read a runtime TLS symbol. (Eliminating the interim hosted unit runtime's own TLS globals at `compiler/llvm/llvm_unit_rt.blood:416-431` is owned by `blf-f6t6ky`; `blf-3ra6pj` verifies zero TLS across the full linked output once both `blf-f6t6ky` and `blf-4v90gy` land.)
- Stack, preemption, and driver flags: audit and configure `unit_stack_probe_attrs`, `-ffreestanding`, `-fno-stack-protector`, unwind tables, preemption checks, and ELF PIC/code-model flags for `x86_64-unknown-none`.
- Cache-key soundness: include freestanding codegen attributes/flags in `TargetCpuAttrs`, `ObjOptions`, `StageIds`, and object cache keys so hosted and freestanding objects never collide.

Non-goals:
- Removing hosted POSIX/libc runtime declarations (covered by `blf-f6t6ky`).
- Designing freestanding trap semantics (covered by the freestanding trap handling issue).
- Supporting custom interrupt calling conventions (`x86-interrupt`) or inline-assembly kernel drivers in v1 unless required for correctness.
- Embedding Krona-specific fixed addresses or linker scripts (`ADR-5`).

## Technical constraints and invariants

- Reuse `compiler/codegen/simd_target.blood` and `compiler/llvm/runtime/sigs.blood` rather than creating a parallel feature parser or attribute writer (`docs/invariants.md`).
- Preserve emitted LLVM IR bytes on hosted Linux, macOS, Windows, and Wasm32 targets (`compiler/llvm/AGENTS.md`: attribute order and whitespace count).
- No new untracked `BLOOD_*` bypass environment variables (`docs/invariants.md`); any flag affecting codegen must enter cache digests and `verdicts.blood` if env-driven.
- Both Clang and `libLLVM` object-emission paths (whichever are enabled for `x86_64-unknown-none`) must honor the exact same `noredzone`, general-regs-only, and stack/relocation invariants.

## Questions the implementing agent must resolve

- Whether `x86_64-unknown-none` should default to `-fPIC` (matching hosted ELF) or non-PIC (`-fno-pic` / `-mcmodel=small` or `kernel`), and whether a generic code-model flag or target policy is needed for relocatable kernel objects (`ld -r`) and high-half or low-half kernels.
- How `unit_stack_probe_attrs` should behave on `x86_64-unknown-none` where OS guard pages may not exist (omit inline-asm probes by default vs keep bounded probes).
- How explicit floating-point operations (`f32`/`f64`) behave on `x86_64-unknown-none` (fail closed at compile time vs soft-float lowering without x87/SSE registers) and whether explicit CPU feature overrides (`BLOOD_CPU`) are rejected or allowed for opt-in SIMD.
- Whether `libLLVM` supports all required freestanding x86-64 codegen options directly or whether bare objects should compile through Clang (or both with parity checks).

## Observable acceptance criteria

- Compiling freestanding Blood functions (including leaf functions with small local buffers that normally use the x86-64 red-zone, byte-copy/struct-init loops that LLVM normally auto-vectorizes with SSE/AVX, hashing/CRC/crypto helpers, and `extern service` calls) for `x86_64-unknown-none` in both `--dev` and `--release` without setting `BLOOD_CPU`:
  - Emits `noredzone` on every defined function in user and glue LLVM IR and produces zero negative `%rsp` red-zone accesses in the compiled user and glue ELF64 object disassembly (also applies `noredzone` and general-regs-only attributes to the runtime unit compiler flags/attributes).
  - Produces zero vector, x87, FP-state, `cpuid`, `%fs:`/`%gs:` TLS, `syscall`, `sysret`, or `(bad)` instructions in compiled user and glue ELF64 object disassembly (runtime-unit TLS removal is independently owned by `blf-f6t6ky`, and full-archive/linked verification runs in `blf-3ra6pj`).
  - Produces zero OS-dependent stack-protector (`__stack_chk_fail`) or unsafe host-stack references.
- Hosted `x86_64-unknown-linux-gnu` builds still default to `x86-64-v3` with unchanged attributes and object cache keys.

## Required regression tests, negative controls, and external verification

- LLVM IR tests asserting `noredzone`, soft-float / general-regs-only target features, no `thread_local` / `@llvm.threadlocal.address.p0`, and stack-probe attribute behavior on `x86_64-unknown-none` vs unchanged output on `x86_64-unknown-linux-gnu`.
- Outside judge (real Clang 23.1.8 + `objdump -d --no-show-raw-insn` + `objdump -r`): compile a leaf function with local variables (red-zone pressure) and a 64-byte struct copy/loop (SIMD auto-vectorization pressure) for both `x86_64-unknown-linux-gnu` and `x86_64-unknown-none`, proving:
  - Positive control: `x86_64-unknown-none` object has zero negative `%rsp` accesses, zero `%xmm`/`%ymm`/`%zmm`/`%st`/`%fs`/`%gs`/`cpuid` instructions.
  - Negative control: the same source compiled for hosted `x86_64-unknown-linux-gnu` (or without `noredzone`/general-regs-only) DOES trigger the red-zone and vector-instruction detectors, proving the inspection actually catches regressions.
- Run `compiler/llvm/cpu_features_tests.blood`, `compiler/llvm/clmul_x86_tests.blood`, reaching tests, `dev checks`, and `dev build`.

## Dependencies and downstream consumers

- Blocked by: `blf-907xeq` (target identity and bare archive routing).
- Parallel with: `blf-f6t6ky` (freestanding runtime independence).
- Unblocks: `blf-3ra6pj` (`dev verify freestanding`) and `blf-n3nk5x` (`dev verify krona`).

## Relevant Mara IDs

- `GOAL-2`, `REQ-FREESTANDING-ISA-ABI`, `REQ-FREESTANDING-HOSTED-PARITY`, `ADR-5`, `ADR-6`, `RISK-REDZONE-AUDIT-GAP`

## Architectural direction (preferred starting points, subject to engineering validation)

- **Relocation and code model:** Preserve configurability. Evaluate PIC and non-PIC against actual kernel and firmware linking requirements before choosing defaults. Krona currently relies on PIC for UEFI relocation.
- **Red-zone discipline:** Require explicit verification with negative controls. Bor's current instruction checker (`tools/insn_check.py`) does not detect red-zone accesses; its official 0.0.28 baseline recorded 270 leaf red-zone accesses with kernel interrupts disabled. The freestanding target must eliminate this dependency.
- **Upstream compatibility:** Minimize divergence, reuse existing compiler abstractions (`compiler/codegen/simd_target.blood`, `compiler/llvm/runtime/sigs.blood`), and preserve a practical path back to official upstream releases.


## Implementation & verification summary

- **LLVM IR attributes (`compiler/llvm/runtime/sigs.blood`, `compiler/llvm/llvm_unit/decls.blood`):**
  - Added `BARE_X86_64_DEFAULT_FEATURES = "-x87,-mmx,-sse"`, `unit_red_zone_attr`, `bare_effective_cpu_attrs`, and `unit_trap_attrs_for`.
  - Emits `noredzone` on both `attributes #0` and `attributes #1` for `X86_64None`, omits `"probe-stack"="inline-asm"` / `"stack-probe-size"` (keeping compile-time `"warn-stack-size"="16777216"`), and defaults empty bare `TargetCpuAttrs` to `cpu: "x86-64", features: "-x87,-mmx,-sse"`.
  - Hosted Linux/macOS/Windows/Wasm IR attributes remain byte-for-byte unchanged.
- **SIMD/crypto/extension gating (`compiler/codegen/simd_target.blood`):**
  - `simd_isa_for(.X86_64None, cc_flags)` starts from general-regs-only (so empty or `-march=x86-64-v3` flags stay `SimdIsa.Generic`, while explicit `-mavx2` opt-in remains possible).
  - Gated `target_has_bmi2` and `target_has_crc32c` on `!target_is_bare(target)` alongside `target_has_pclmul` and `target_crypto_state`.
- **Preemption safepoints (`compiler/llvm/preempt.blood`):**
  - Disabled `preempt_fn_eligible` and failed closed in `preempt_emit_entry` on freestanding targets (`target_is_freestanding`), eliminating implicit `@llvm.threadlocal.address.p0` preemption polls.
- **Clang flags, `Ffi.none` C sources & cache keys (`compiler/emit/cc/flags.blood`, `compiler/emit/native/flags.blood`, `compiler/drive_core/workspace/manifest/parse.blood`):**
  - Added `BARE_X86_64_FLAGS = ["-ffreestanding", "-mno-red-zone", "-mgeneral-regs-only", "-fno-stack-protector"]` to `emit_cc_flags_for_resolved` (both Dev/Test and Release), `cc_identity_for_target`, `cc_flag_is_target_bound`, and `native_plan_flags_with` (seeded before package `c_flags` so `Ffi.none` C sources compile freestanding while `-fno-pic`/`-mcmodel=kernel` can override).
  - Extended `c_flag_allowed` with `-ffreestanding`, `-nostdlibinc`, `-fno-builtin`, `-mno-red-zone`, `-mgeneral-regs-only`, `-msoft-float`, `-mcmodel=small`, `-mcmodel=kernel`, `-fno-stack-protector`, `-fno-pic`, `-fno-pie`.
- **Resolved design questions:**
  - **Relocation/code model:** Default stays `-fPIC` on bare ELF (matching Krona UEFI relocation); `Ffi.none.c_flags` admits `-fno-pic`, `-fno-pie`, `-mcmodel=small`, and `-mcmodel=kernel`.
  - **Stack probes:** Omitted `"probe-stack"="inline-asm"` and `"stack-probe-size"` on bare (no OS guard-page assumption) while preserving compile-time `"warn-stack-size"="16777216"`.
  - **Explicit FP (`f32`/`f64`):** Verified with Clang 23.1.8 that `"-x87,-mmx,-sse"` lowers `f64` arithmetic to GPR-only soft-float libcalls (`__adddf3`) with zero x87/SSE registers (fails closed at `ld --no-undefined` unless soft-float builtins are supplied).
  - **`libLLVM` parity:** `X86_64None` stays exclusively on Clang children (`cc_digest.blood`), so `noredzone` and `BARE_X86_64_FLAGS` apply uniformly and fold into `CcIdentity`/`BackingObjSpec`/`emit_obj_key`/`native_job_key`.
- **Verification evidence:**
  - `dev test -- compiler/llvm/llvm_rt_sigs_tests.blood compiler/llvm/cpu_features_tests.blood compiler/llvm/clmul_x86_tests.blood compiler/llvm/bare_rt_tests.blood compiler/drive_core/workspace/manifest_tests.blood`: 95/95 passed; `dev test -- -k 'bare' compiler/emit/cc_tests.blood`: 3/3 passed.
  - `dev checks`: passed (0 new lint findings across 12 files, `kaizen --strict` 23/23, 11/11 fork tests, 62/62 workspace tests, `zban check`, `mara project validate`).
  - `dev build`: built `target/fork/blood` `0.0.28`, smoke test `ok`.
  - Outside-judge (`target/fork/blood` + Clang 23.1.8 + `objdump -d --no-show-raw-insn` + `ld --gc-sections --no-undefined -static`, unset `BLOOD_CPU`):
    - Bare `--emit ir`: every shard defining functions has `noredzone`, `"target-features"="-x87,-mmx,-sse"`, no `probe-stack`, no `thread_local`.
    - Bare `--release` archive (`libbare_rel.a`), `--dev` archive (`libbare_dev.a`), and standalone linked ELF64 (`kern.elf`): `redzone=0`, `simd_fp_cpuid=0`, `tls_seg=0`, `syscall_bad_chk=0` (including `Ffi.none` C source verified `__STDC_HOSTED__ == 0`).
    - Negative control (`x86_64-unknown-linux-gnu` on identical Blood source): `redzone=2`, `simd_fp_cpuid=147` (proving the disassembly audit catches regressions).
    - Explicit `f64` control (`fp_add`): lowers to GPR-only `call __adddf3` with zero x87/SSE registers.
