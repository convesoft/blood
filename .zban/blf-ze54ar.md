---
title: Implement freestanding x86-64 target (x86_64-unknown-none) for kernel code
status: todo
type: epic
priority: high
created_at: 2026-12-30T21:39:09Z
---

Goal: make Blood produce freestanding x86-64 ELF64 objects and static libraries suitable for kernel code such as Krona without pulling in Linux host runtime symbols, trap helpers, red-zone stack assumptions, or unsaved SIMD and TLS instructions.

Context from upstream PR anomalyco/blood#2225:
- PR #2225 adds the interim public surface (x86_64-unknown-none / none-x64, os_tag = 4, @target(os: "none"), Ffi.none) on top of upstream dev, but explicitly leaves TargetProfile.is_freestanding() false and TargetRuntime.Bare mapped to StderrSink.PosixWrite until a freestanding runtime unit exists.
- Remaining compiler constraints to close in this epic:
  1. Host runtime removal: replace interim StderrSink.PosixWrite and ensure bare exports and freestanding units emit zero POSIX or Linux libc dependencies.
  2. Trap helpers: eliminate host-runtime trap dependencies such as __blood_trap_bounds_check and __blood_trap_integer_overflow (which currently retain references to dprintf and the Linux runtime). Bor's experiments/blood/README.md documents four checked-transfer callbacks (slice_trap, slice_local, loop_trap, loop_local) where bounds or overflow checks across external calls still emit runtime trap calls on Blood 0.0.25.
  3. Red-zone discipline: kernel and interrupt-safe x86-64 code must respect -mno-red-zone (no stack writes below %rsp).
  4. SIMD and TLS register discipline: freestanding kernel objects must avoid %xmm, %ymm, %zmm, %fs:, and %gs: instructions (for example via -mgeneral-regs-only or target profile defaults), aligned with Bor's bor-4j836e instruction check.

Downstream evidence in Bor (kept separate from Bor's own compiler upgrade):
- experiments/blood/README.md: four checked-transfer callbacks and hosted equivalence test (49 size combinations, 9 transfer cases).
- .zban/bor-g6ax28.md: Krona kernel policy migration epic.
- .zban/bor-4j836e.md: kernel object SSE and TLS rejection check required before upgrading Bor's Blood toolchain.
