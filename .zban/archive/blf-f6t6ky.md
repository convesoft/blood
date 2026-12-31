---
title: Implement freestanding x86-64 runtime independence and emit-closure isolation
status: done
type: task
priority: high
parent: blf-ze54ar
blocked_by:
  - blf-907xeq
created_at: 2026-12-30T22:50:26Z
closed_at: 2026-12-31T10:55:49Z
---

## Motivation and intended outcome

Upstream PR `anomalyco/blood#2225` leaves `TargetProfile.is_freestanding()` false on `x86_64-unknown-none` and keeps an interim POSIX runtime (`StderrSink.PosixWrite`), leaving 15 to 17 unresolved external host runtime symbols in bare archives. A kernel target cannot depend on Linux, POSIX, or libc runtime functions (`dprintf`, `printf`, `fflush`, `_exit`, `mmap`, `sigaction`, `environ`, `getauxval`, `pthread_*`, `errno`) or `@llvm.global_ctors`.

Intended outcome: compiling non-trapping freestanding Blood code for `x86_64-unknown-none` emits zero Linux, POSIX, or libc runtime symbol references and zero host initializers, fails closed on hosted `std.sys.*` / `std.os.Errno` / unprovided heap allocation, and keeps host-side compile-time evaluation (`const` baking and `@derive` expansion) working.

## Relevant existing evidence and source references

- `compiler/llvm/llvm_unit_rt.blood` (`write_unit_runtime`, L356-420): currently branches on `target_is_freestanding(target)` and only supports `LlvmTarget.Wasm32Unknown`; non-freestanding ELF targets emit full Linux/POSIX libc declarations.
- `compiler/llvm/runtime/freestanding.blood` and `compiler/llvm/runtime/wasm.blood`: existing zero-libc freestanding runtime emitter, currently restricted to `PtrWidth.B32` (32-bit `align 4`, `ptrtoint ... to i32`), emitting dummy `pthread_*`/`getpid`/`sysconf` stubs and `@llvm.threadlocal.address.p0` in `push_freestanding_cell_and_arena`.
- `compiler/llvm/llvm_unit_entry.blood`: emits hosted TLS arena init and `mmap` / `_exit` calls.
- Upstream PR `anomalyco/blood#2225`: `CloseRuntimePolicy` (`OmitBareStrFlush`), `close_emit_target` (keeps `CloseTarget.runtime` intact for host-side const/deriver evaluation while stripping eager hosted `std.rt.*` roots from bare emission), dropping stale `rt_buf_flush_bits()` demand on capture-free `fn(...)`, no-op crash stubs (no `@llvm.global_ctors`), no-op `BirOp.Park`, and fail-closed `fails { std.os.Errno }` C calls.
- `compiler/link/rt.blood` and `compiler/query/close.blood`.

## Scope and explicit non-goals

In scope:
- Strip eager hosted `std.rt.*` roots from the `x86_64-unknown-none` emit closure while preserving host-side compile-time evaluation and `@derive` execution.
- Replace the hosted Linux/POSIX unit runtime path on `x86_64-unknown-none` (`compiler/llvm/llvm_unit_rt.blood:416-431` and related globals) with a 64-bit freestanding runtime unit that declares zero Linux, POSIX, or libc symbols, zero `pthread_*` stubs, zero `@llvm.global_ctors` initializers, and zero `thread_local` globals or `@llvm.threadlocal.address.p0` accesses.
- Fail closed at compile time when freestanding code reaches hosted `std.sys.*` default layers, `fails { std.os.Errno }`, or heap allocation without a provided allocator/page source.
- Ensure capture-free `fn(...)`, `extern service` calls, fixed arrays, slices, structs, enums, and pure control flow compile cleanly without pulling in hosted string-flush or allocator roots.

Non-goals:
- Designing or shipping a kernel heap allocator / `FreestandingPageSource` implementation in v1 (fail closed cleanly on unprovided allocation; leave pluggable kernel allocators for a future increment).
- Changing trap lowering for bounds/overflow/contracts (handled by the freestanding trap handling issue; ensure clean separation so trap emission builds directly on this freestanding runtime boundary).
- Enforcing `-mno-red-zone` or `-mgeneral-regs-only` compiler flags (handled by the kernel-safe codegen issue).

## Technical constraints and invariants

- Preserve zero host-side regressions: host-side `const` evaluation and `@derive` expansion run on the host BIR VM and must remain intact when building a package for `x86_64-unknown-none`.
- Preserve 32-bit `wasm32-unknown-unknown` byte-for-byte behavior (see `compiler/llvm/AGENTS.md` and `compiler/llvm/freestanding_tests.blood`).
- Follow `docs/invariants.md`: extend `compiler/query/close.blood`, `compiler/link/rt.blood`, and `compiler/llvm/runtime/` directly without duplicating closure or runtime tables; place no `@mara` comments in upstream `compiler/` files (`ADR-6`).
- Do not emit `@llvm.threadlocal.address.p0` or `thread_local` globals inside the new 64-bit bare runtime unit.

## Questions the implementing agent must resolve

- Whether to generalize `compiler/llvm/runtime/freestanding.blood` to support both 32-bit Wasm32 (with allocator) and 64-bit bare-metal (without mandatory allocator, TLS, or Wasm `pthread_*` stubs), or introduce a dedicated minimal bare-metal runtime emitter behind `write_unit_runtime`.
- Which `std` subset is admitted vs refused at close time on `x86_64-unknown-none` (for example `str` literals/slices vs heap `Vec`/recursive-cell enums/UTF-8 out-sinks, as examined in PR #2225).
- Whether `TargetProfile.is_freestanding()` becomes `true` for `TargetOsKind.Bare` once the 64-bit bare runtime unit lands, and auditing every existing `target_is_freestanding()` call site (`layout.blood`, `llvm_unit_rt.blood`, `freestanding.blood`, etc.) so Wasm32-specific assumptions stay gated on `target_is_wasm()`.

## Observable acceptance criteria

- Compiling representative freestanding packages (pure arithmetic, structs/enums, slices, capture-free `fn(...)`, `extern service` calls, and packages using `@derive` / `const` evaluation) with `--target x86_64-unknown-none --emit staticlib` produces ELF64 archives with zero undefined references to Linux, POSIX, or libc symbols (`dprintf`, `printf`, `fflush`, `_exit`, `malloc`, `free`, `mmap`, `sigaction`, `environ`, `getauxval`, `pthread_*`, `errno`), zero `.init_array` / `@llvm.global_ctors` host initializers, and zero `thread_local` / `@llvm.threadlocal.address.p0` TLS globals in the emitted bare runtime unit.
- Attempting to use hosted `std.sys.*` default layers, `fails { std.os.Errno }`, or heap allocation on `x86_64-unknown-none` fails closed with a clear compile-time diagnostic instead of emitting undefined host symbols.
- `wasm32-unknown-unknown` freestanding tests and hosted Linux tests pass unchanged.

## Required regression tests, negative controls, and external verification

- Compiler tests for bare emit-closure stripping, host-side `const`/`@derive` preservation under `--target x86_64-unknown-none`, and zero-libc runtime IR emission.
- Negative controls: verify programs that reference hosted `std.sys.Fs`, `std.os.Errno`, or heap `Vec` allocation fail closed on `x86_64-unknown-none`.
- External inspection: inspect emitted `.a` archives and linked objects with `nm -u` / `readelf -s` / `objdump -h` to verify zero Linux/POSIX/libc undefined symbols and zero `.init_array` host runtime constructors.
- Run `compiler/llvm/freestanding_tests.blood`, reaching tests, `dev checks`, and `dev build`.

## Dependencies and downstream consumers

- Blocked by: `blf-907xeq` (target identity and bare archive routing).
- Parallel with: `blf-4v90gy` (kernel-safe x86-64 code generation).
- Unblocks: `blf-67jj7a` (freestanding trap and failure handling), `blf-z43cfs` (freestanding ELF64 entry points and external-linker ABI contract), `blf-3ra6pj`, and `blf-n3nk5x`.
- Downstream consumer alignment: addresses the compiler-side root cause of [convesoft/bor/docs/boot.mara.md](https://github.com/convesoft/bor/blob/main/docs/boot.mara.md) (`RISK-HOST`), supports [convesoft/bor/docs/native.mara.md](https://github.com/convesoft/bor/blob/main/docs/native.mara.md) (`REQ-NATIVE-EXEC`), and aligns with [convesoft/bor/.zban/bor-q91rm0.md](https://github.com/convesoft/bor/blob/main/.zban/bor-q91rm0.md).

## Relevant Mara IDs

- `GOAL-2`, `REQ-FREESTANDING-NO-HOST-RT`, `REQ-FREESTANDING-HOSTED-PARITY`, `ADR-4`, `ADR-5`, `ADR-6`

## Architectural direction (preferred starting points, subject to engineering validation)

- **Heap allocation:** Defer a general-purpose kernel allocator until a concrete workload requires one. Preserve the non-allocating freestanding subset and reject unsupported dependencies clearly at compile time.
- **Handoff boundary from `blf-907xeq`:** `blf-907xeq` already lands PR #2225's minimal bare emit-closure isolation (`close_emit_target`, `CloseRuntimePolicy.OmitBareStrFlush`, `rt_linked_type_bits`, `bare_str_trap_ir`, `push_noop_crash_stubs`, `RUNTIME_COMMON_C_DECLS`) because `std/rt/*.blood` calls `std.os.target()` which fails closed on `os_tag = 4` under the 4-variant seed bridge. Measured `nm -u` baseline on a `--target x86_64-unknown-none --emit staticlib` archive built by `target/fork/blood` after `blf-907xeq` leaves 16 external C/libc symbols (`dprintf`, `_exit`, `fflush`, `free`, `_longjmp`, `malloc`, `memcpy`, `posix_memalign`, `pthread_key_create`, `pthread_setspecific`, `putchar`, `_setjmp`, `snprintf`, `strlen`, `__tls_get_addr`, `write`). Note also a known pre-pruning limitation from `blf-907xeq`: `stage_unit` accumulates `needs_bits` across all BIR blocks before LLVM target pruning, so an inline `if std.os.linux() { ... }` branch inside one function body calling a foreign op that returns `Option<str>` still requests `CopyBytes`/`Utf8` on bare (`@target(os: "linux")` items are already pruned at close). `blf-f6t6ky` builds directly on that boundary to replace the interim hosted `write_unit_runtime` (`RUNTIME_COMMON_C_DECLS`, TLS globals, `@llvm.threadlocal.address.p0`) with a genuine 64-bit zero-libc freestanding runtime unit, audit and flip `TargetProfile.is_freestanding()` for `.Bare`, address target-aware block liveness if needed for mixed hosted/bare `std` functions, and add compile-time rejections for hosted `std.sys.*`, `std.os.Errno`, and unprovided heap allocation.
- **Upstream compatibility:** Minimize divergence, reuse existing compiler abstractions, and preserve a practical path back to official upstream releases.

## Summary of Changes

### Delivered

- **Dedicated 64-bit bare-metal runtime emitter (`compiler/llvm/runtime/bare.blood`, `compiler/llvm/llvm_unit_rt.blood`):** Added `BareRtEmit` / `bare_rt_ir` dispatched from `write_unit_runtime` for `LlvmTarget.X86_64None`, emitting zero Linux/POSIX/libc external declarations, zero `thread_local` globals or `@llvm.threadlocal.address.p0` accesses, zero `@llvm.global_ctors` host initializers, and no heap allocator, while keeping 32-bit `wasm32-unknown-unknown` (`compiler/llvm/runtime/freestanding.blood` and `wasm.blood`) byte-for-byte untouched. Removed the interim `RUNTIME_COMMON_C_DECLS` bare POSIX branch from `write_unit_runtime`.
- **Freestanding target predicate (`compiler/codegen/target_profile.blood`):** Audited all 6 `is_freestanding` / `target_is_freestanding` sites and flipped `TargetProfile.is_freestanding()` to `true` for `TargetOsKind.Bare` (`layout.blood` automatically disables the 16-byte TLS box freelist).
- **Direct bare `@export` wrappers (`compiler/llvm/ffi/cdylib_embed.blood`, `compiler/llvm/unit/export.blood`):** Disabled `cdylib_firewall`, `thread_exit_attach`, `mask_node`, and `is_framed` on `target_is_bare(target)` so bare `@export` wrappers emit direct `call fastcc` C ABI wrappers with zero `_setjmp`, `@__blood_export_jmp`, `@__blood_trap_guard_reset`, or TLS lookups.
- **Fail-closed hosted TLS & default-allocator BIR ops (`compiler/llvm/llvm_body.blood`, `compiler/llvm/llvm_rt_views.blood`, `compiler/llvm/llvm_rt_glue.blood`):** Failed closed with `BodyGap` on bare for `BirOp.RtAlloc`, `BirOp.RtFree`, `BirOp.RtStateGet`, `BirOp.RtStateSet`, `BirOp.RtCellAddr`, `BirOp.CurrentTid`, `BirOp.ArenaSave`, `BirOp.ArenaRestore`, `BirOp.ArenaAllocSlice`, and `PerfCounter.{HeapAllocs,HeapBytes,BufferCopies}`.
- **Tests & docs (`compiler/llvm/bare_rt_tests.blood`, `compiler/codegen/target_profile_tests.blood`, `compiler/llvm/target_profile_tests.blood`, `docs/targets.md`):** Added unit tests covering bare runtime IR absence of libc/TLS/ctors, disabled firewall/thread-exit hooks, and fail-closed hosted BIR ops; updated target profile tests and `docs/targets.md`.

### Ruled-out alternatives

- Parameterizing 32-bit `compiler/llvm/runtime/freestanding.blood` for 64-bit bare metal: ruled out because `freestanding.blood` is tightly coupled to 32-bit `align 4` Wasm TLSF allocation, Wasm `pthread_*`/`getpid`/`sysconf` stubs, and `@llvm.threadlocal.address.p0`. A dedicated `compiler/llvm/runtime/bare.blood` keeps `wasm32-unknown-unknown` byte-for-byte untouched and keeps bare metal zero-libc and zero-TLS.
- Calling `rt_singletons_defined_for` in `bare_rt_ir`: ruled out because it emits `thread_local` globals (`@__blood_rt_tls`, `@__blood_tls_tid`).

### Verification evidence

- `dev test -- compiler/llvm/bare_rt_tests.blood compiler/llvm/freestanding_tests.blood compiler/codegen/target_profile_tests.blood compiler/llvm/target_profile_tests.blood compiler/llvm/cdylib_trap_abi_tests.blood`: 28/28 passed (`wasm32` freestanding tests unchanged).
- `dev checks`: passed (`zban check`, `mara project validate`, `tools/fork`, `kaizen --strict` all 23 checks, `ratchet-diff` 0 new findings across 11 files, `blood check` on all 9 changed files, 11/11 fork tests, 62/62 workspace tests).
- `dev build`: passed (`target/fork/blood` `0.0.28`, `smoke_bin` passed).
- External artifact & linker verification with `target/fork/blood` + Clang `23.1.8` + `ld --gc-sections --no-undefined -static -e _start`:
  - Representative package (`const`, `@derive(std.Eq, Copy)`, structs, enums, slices, capture-free `fn(i64) -> i64`, `extern service`) compiled in both `--release` and `--dev` produced `.a` archives with zero Linux/POSIX/libc undefined symbols, zero `.init_array`/`.ctors`, zero `R_X86_64_*TLS` relocations, and linked cleanly into standalone static ELF64 binaries (`kern.elf`, `kern-dev.elf`) with zero undefined symbols against only the declared `ext_add` C stub.
  - Negative controls failed closed at compile time: hosted `std.sys.SystemFs` (`rc=1`) and heap `Vec<u64>` (`rc=1`).
- `govern-verification`: `verification-changes` and `test-changes` vs `origin/main` (`2e6799891`) both returned `complete` with 0 lost checks or tests.
