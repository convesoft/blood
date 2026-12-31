---
title: Add x86_64-unknown-none target identity, manifest fields, and bare archive routing
status: done
type: task
priority: high
parent: blf-ze54ar
created_at: 2026-12-30T22:50:26Z
closed_at: 2026-12-31T10:27:49Z
---

## Motivation and intended outcome

Blood v0.0.28 has no freestanding x86-64 target profile, OS tag, conditional compilation attribute, or manifest FFI section. Future freestanding runtime, codegen, trap, and ABI increments cannot be built or tested until `x86_64-unknown-none` exists end-to-end across target parsing, `@target`, `package.blood`, build routing, and caching.

Intended outcome: `blood build --target x86_64-unknown-none` (and aliases `none-x64`, `x86_64-unknown-none-elf`) resolves a first-class bare x86-64 ELF64 target, supports `@target(os: "none")` and `Ffi.none`, emits LLVM IR (`--emit ir`) and static libraries (`--emit staticlib`) for simple freestanding code, refuses unsupported hosted link kinds with a clear diagnostic, and keeps hosted targets and caches unaffected.

## Relevant existing evidence and source references

- Upstream PR `anomalyco/blood#2225` (open, unmerged, and currently `CONFLICTING` on `dev`; branch `simon/os-pr03-target-none`): establishes the reviewed public target interface (`x86_64-unknown-none`, `none-x64`, `x86_64-unknown-none-elf`, `TargetOsKind.Bare`, `ParsedEnv.Bare`, `os_tag = 4`, `@target(os: "none")`, `Ffi.none`, `Option<ErrnoKind>`, seed-compatible 4-variant `std.os.Os` bridge, `link_bare_refusal`). Note that PR #2225 is based on pre-v0.0.28 ancestor `00a6106df`, before commit `458748c05` (`#9513`) deleted `target_contract.blood` and introduced the closed `TargetSpec` ADT already present in `v0.0.28` (`compiler/codegen/target_profile.blood`).
- Existing v0.0.28 owners:
  - `compiler/codegen/target_profile.blood` (`LlvmTarget`, `TargetOsKind`, `TARGET_PROFILES`, `TargetProfile.os_tag`, `TargetProfile.is_freestanding`)
  - `compiler/drive_core/target.blood` (`Target`, `Target.parse`)
  - `compiler/drive_core/link_policy.blood` and `compiler/drive/build/targets.blood` (`qv2_link_refusal`, `LinkKind`)
  - `compiler/drive_core/workspace/manifest/parse.blood` (`FfiSpec`)
  - `compiler/drive/test_run/verdicts.blood` (`k2_verdict_context_with_hw`, `observe_elf_linker`)
  - `compiler/llvm/ir.blood` (`shard_layout`, `push_target_header`)
  - `compiler/drive_core/identity/stage_identity.blood` and `compiler/emit/cc/objcache.blood`

## Scope and explicit non-goals

In scope:
- Target identity and parsing for `x86_64-unknown-none`, `none-x64`, and `x86_64-unknown-none-elf` with ELF64 SysV64 64-bit little-endian layout.
- OS tag `4` and `@target(os: "none")` conditional compilation, plus seed-compatible `std.os` behavior (`linux()`, `macos()`, `windows()` return `false`; live `std.os.target()` fails closed without adding a fifth `std.os.Os` variant before the seed advances).
- `Ffi.none` in `package.blood` (`FfiSpec.none`).
- Modeling `errno` as absent (`Option<ErrnoKind>` or equivalent) on bare targets.
- Admitting `--emit staticlib` and `--emit ir` on bare targets while refusing `Executable`, `CDylib`, `Dylib`, and `HostExport` with an explicit diagnostic.
- Skipping hosted ELF linker probing, direct `ld.lld`, and native link proofs on bare targets, and ensuring target identity enters build, object, and verdict cache keys cleanly.

Non-goals:
- Removing hosted POSIX/libc runtime symbols from the unit runtime or stripping emit-closure `std.rt.*` roots (covered by the freestanding runtime independence issue).
- Enforcing `-mno-red-zone`, `-mgeneral-regs-only`, or TLS elimination defaults (covered by the kernel-safe codegen issue).
- Replacing hosted trap helpers (covered by the freestanding trap handling issue).
- Implementing bare-metal `--emit exe` linking or any Krona-specific UEFI, Bor ABI, or linker-script behavior.

## Technical constraints and invariants

- Preserve the pinned v0.0.27 bootstrap seed (`ADR-3`, `ADR-4`): `std/` and `compiler/` must still compile with the pinned seed, so do not add a fifth `std.os.Os` variant until upstream advances the seed.
- Follow `docs/invariants.md`: extend canonical owners (`target_profile.blood`, `target.blood`, `link_policy.blood`, `manifest/parse.blood`, `verdicts.blood`); add no bespoke caches, no untracked `BLOOD_*` bypass env vars, and no `.None` enum variant name collisions (`TargetOsKind.Bare`, not `.None`).
- Keep `FORK.md` delta minimal (`ADR-1`, `ADR-6`): place no `@mara` markers in upstream `compiler/` files.
- Keep `TargetProfile.is_freestanding()` honest: do not flip it to `true` for bare x86-64 until a 64-bit freestanding runtime unit actually handles it (avoid silently trapping or breaking `write_unit_runtime`).

## Questions the implementing agent must resolve

- How to adapt PR #2225's pre-`458748c05` target additions onto `v0.0.28`'s closed `TargetSpec` ADT in `compiler/codegen/target_profile.blood` and `compiler/drive_core/target.blood` without reviving deleted `target_contract.blood`.
- Which compiler stages and cache-key encoders hash `TargetOsKind`, `LlvmTarget`, or `Target` (including `verdicts.blood`, `stage_identity.blood`, and `objcache.blood`), and whether `CACHE_FORMAT` or `WIRE_VERSION` needs a bump or stays unchanged as in PR #2225.
- Whether Clang vs in-process `libLLVM` object compilation should be routed identically or Clang-only initially for bare `staticlib` emission, and how `observe_elf_linker` behaves when `target.is_bare()` is true.

## Observable acceptance criteria

- `blood build --target x86_64-unknown-none --emit ir`, `--target none-x64`, and `--target x86_64-unknown-none-elf` emit valid LLVM IR with triple `x86_64-unknown-none` and ELF64 x86-64 datalayout.
- `blood build --target x86_64-unknown-none --emit staticlib` produces a real ELF64 static archive (`.a`) containing x86-64 ELF64 relocatable objects verifiable with `llvm-ar`/`ar` and `readelf`/`objdump`.
- `@target(os: "none")` includes items on `x86_64-unknown-none` and excludes them on Linux, macOS, Windows, and WebAssembly; `@target(os: "linux")` items are excluded on `x86_64-unknown-none`.
- `package.blood` accepts `Ffi { none: Link { ... } }` and selects it only for bare targets.
- `blood build --target x86_64-unknown-none` for `Executable`, `CDylib`, `Dylib`, and `HostExport` fails closed with an explicit refusal diagnostic.
- `dev build` and `dev checks` pass with zero regressions on hosted Linux and existing target tests.

## Required regression tests, negative controls, and external verification

- Unit and compiler tests covering target parsing (`x86_64-unknown-none`, `none-x64`, `x86_64-unknown-none-elf`), `os_tag == 4`, `@target(os: "none")`, `Ffi.none`, `Option<ErrnoKind>`, link-kind refusals, and verdict/object cache key separation.
- Negative controls: verify unsupported link kinds (`Executable`, `CDylib`, `Dylib`, `HostExport`) and invalid target triples fail closed; verify `@target(os: "none")` does not leak onto Linux targets.
- Outside judge: compile emitted LLVM IR with real scoped Clang 23.1.8 (`--target=x86_64-unknown-none`) and inspect the resulting ELF64 archive headers with `readelf -h` / `objdump -f`.
- Run reaching tests (`blood test --list`) for modified target and link-policy symbols plus `dev checks` and `dev build`.

## Dependencies and downstream consumers

- Blocked by: none (ready to start immediately).
- Unblocks: `blf-f6t6ky` (freestanding runtime independence) and `blf-4v90gy` (kernel-safe x86-64 code generation), and transitively `blf-67jj7a`, `blf-z43cfs`, `blf-3ra6pj`, and `blf-n3nk5x`.
- Downstream consumer alignment: provides the prerequisite target identity (`x86_64-unknown-none`) toward revisiting [convesoft/bor/docs/boot.mara.md](https://github.com/convesoft/bor/blob/main/docs/boot.mara.md) (`ADR-HANDOFF`) and [convesoft/bor/docs/native.mara.md](https://github.com/convesoft/bor/blob/main/docs/native.mara.md) (`ADR-NATIVE-BLOOD`, baseline Blood `0.0.28` merged in [convesoft/bor#96](https://github.com/convesoft/bor/pull/96)). Those downstream revisit conditions are satisfied only once the full freestanding capability is implemented and verified through `blf-3ra6pj` and `blf-n3nk5x` (and upstream availability is assessed for `ADR-NATIVE-BLOOD`).

## Relevant Mara IDs

- `GOAL-2`, `REQ-FREESTANDING-TARGET`, `REQ-FREESTANDING-HOSTED-PARITY`, `ADR-4`, `ADR-5`, `ADR-6`, `RISK-UPSTREAM-TARGET-DRIFT`

## Summary of Changes

### Delivered

- **Target identity & parsing (`compiler/codegen/target_profile.blood`, `compiler/drive_core/target.blood`, `compiler/llvm/ir.blood`):** Added unit variant `TargetSpec.Bare` on `v0.0.28`'s closed `TargetSpec` ADT (21 canonical targets; `aarch64-unknown-none` remains unrepresentable), `LlvmTarget.X86_64None`, `TargetOsKind.Bare`, `ParsedEnv.Bare`, `NONE_X64`, `is_bare`/`target_is_bare`, `os_tag = 4`, ELF64 SysV64 little-endian profile with `default_cpu_flag = "-march=x86-64"` and exact Clang 23.1.8 datalayout (`e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-i128:128-f80:128-n8:16:32:64-S128`), and accepted aliases (`none-x64`, `x86_64-unknown-none`, `x86_64-unknown-none-elf`, `x86_64-none`, `x86_64-none-elf`, `amd64-none-elf`) while preserving Arm/GCC Linux triples with `none` in the vendor slot (`aarch64-none-linux-gnu`, `x86_64-none-linux-gnu`, `aarch64-none-linux-musl`, `aarch64-none-linux`).
- **OS tag `4`, `@target(os: "none")`, and seed-compatible `std.os` bridge (`compiler/def.blood`, `compiler/bir/types.blood`, `compiler/check/sig/node/ty.blood`, `compiler/prove/bir/op_types.blood`, `compiler/eval/interp.blood`, `compiler/resolve/items_more.blood`, `compiler/llvm/unit/prune.blood`, `compiler/llvm/llvm_body.blood`, `std/os.blood`, `std/os/errno_gen.blood`):** Extended `TARGET_OS_WORDS` to 5 entries (`TARGET_OS_MASK = 31`, `none` bit `16`) with table-driven `target_os_bit`, kept `std.os.Os` at 4 variants for pinned `v0.0.27` bootstrap seed compatibility (`compat: expires: 2027-01-21 (#2044)`), routed `std.os.macos()`/`windows()` through `std.os.target_os()`, and enforced fail-closed diagnostics when live `std.os.target()` is evaluated on `os_tag 4`.
- **Absent `errno` modeling (`compiler/codegen/target_profile.blood`, `compiler/llvm/runtime/libc.blood`, `compiler/llvm/ffi/ccall.blood`, `compiler/llvm/ir/preamble.blood`, `compiler/llvm/llvm_unit_rt.blood`, `compiler/llvm/llvm_unit_entry.blood`, `compiler/llvm/llvm_crash_unwind.blood`):** Replaced sentinel strings with `TargetProfile.errno: Option<ErrnoKind>`, `target_errno_fn -> Option<str>`, and `require_errno_fn -> str fails { BodyGap }`.
- **Manifest `Ffi.none` (`compiler/drive_core/workspace/manifest/parse.blood`, `compiler/drive_core/workspace/native_link.blood`):** Added `FfiSpec.none` with identical path/flag confinement and selected `common + none` only for `TargetOsKind.Bare`.
- **Bare output routing, linker skip, and cache isolation (`compiler/drive_core/link_policy.blood`, `compiler/drive_core/toolchain/{direct_ld,elf_archive,link_apple,link_exec}.blood`, `compiler/drive/build/targets.blood`, `compiler/drive/cli_parse.blood`, `compiler/drive/test_run/verdicts.blood`, `compiler/drive/std_sysroot/runtime.blood`, `compiler/emit/cc_digest.blood`, `compiler/emit/cc/flags.blood`, `compiler/emit/link_proof/prove.blood`, `compiler/runner/test_exec.blood`):** Admitted `--emit staticlib` and `--emit ir` on bare targets, refused `Executable`/`CDylib`/`Dylib`/`HostExport` (`link_bare_refusal`) and `--lto thin|full` / `--rt-prefix` on bare targets, skipped `observe_elf_linker`, direct `ld.lld`, `BLOOD_LTO` probing, in-process `libLLVM`, and native link proofs on bare targets, and preserved distinct object/verdict cache keys without bumping `CACHE_FORMAT` (37), `PROBE_VERSION` (26), or `WIRE_VERSION` (31).
- **Minimal bare emit-closure isolation (`compiler/link/rt.blood`, `compiler/query/{close,closed_bundle,stage_inst,stage_unit}.blood`, `compiler/query/session/{delta,snapshot_wire}.blood`, `compiler/llvm/{llvm_unit,llvm_unit/decls,llvm_unit_entry,llvm_unit_rt,llvm_type_glue,llvm_rt_glue,llvm_rt_prelude,llvm_crash_unwind}.blood`, `compiler/llvm/runtime/{sigs,export_frame}.blood`, `compiler/codegen/{c_ffi,simd_target}.blood`, `compiler/llvm/{crypto/sha256,simd/movemask}.blood`):** Stripped eager hosted `std.rt.*` roots from bare emit closures (`close_emit_target`, `CloseRuntimePolicy.OmitBareStrFlush`) while preserving host-side `const`/`@derive` evaluation, dropped stale `rt_buf_flush_bits()` demand on capture-free `fn(...)`, routed unbound bare `str` retain/drop slow paths through `@__blood_rt_trap`, emitted no-op crash stubs (no `@llvm.global_ctors`), no-op `BirOp.Park`, and scalar crypto dispatch on bare.
- **Fork check-runner & docs (`tools/fork/bfork.blood`, `tools/fork/bfork_tests.blood`, `FORK.md`, `docs/targets.md`, `docs/guide/ffi.md`, `tools/docs-budget.tsv`):** Fixed `bfork check` to run `blood check` on all changed workspace files and raw `blood lint` only on unratcheted `pkg/`/`apps/` files (keeping `std/`/`compiler/` gated by `ratchet-diff --include-advice`), and updated target/FFI docs to reflect `none-x64` and `Ffi.none`.
- **Roadmap architectural guidance:** Recorded trap (`ud2` default), relocation/PIC, red-zone negative controls, deferred kernel heap allocator, adoption provenance, and upstream compatibility guidance across `blf-ze54ar`, `blf-f6t6ky`, `blf-4v90gy`, `blf-67jj7a`, `blf-3ra6pj`, and `blf-n3nk5x`.

### Ruled-out alternatives

- Reviving deleted `compiler/codegen/target_contract.blood` from pre-`458748c05` PR #2225: rejected in favor of `v0.0.28`'s closed `TargetSpec` ADT (`TargetSpec.Bare`), keeping `aarch64-unknown-none` unrepresentable at the type level.
- Adding a fifth `std.os.Os.Bare` variant immediately: rejected because it breaks compilation with the pinned `v0.0.27` bootstrap seed (`ADR-3`, `ADR-4`).
- Flipping `TargetProfile.is_freestanding()` to `true` before a 64-bit freestanding runtime unit exists: rejected to keep runtime boundaries honest until `blf-f6t6ky` lands.
- Leaving bare emit-closure isolation entirely out of `blf-907xeq`: ruled out because `std/rt/*.blood` calls `std.os.target()`, which fails closed on `os_tag = 4` under the 4-variant seed bridge and would prevent even trivial bare `--emit staticlib` / `--emit ir` builds from succeeding.
- Accepting `REQ-FREESTANDING-TARGET` prematurely: kept `Draft` per `ADR-6` until `dev verify freestanding` lands in `tools/fork/` (`blf-3ra6pj`).

### Verification evidence

- `dev setup`: passed (seed `v0.0.27`, scoped Clang `23.1.8`, `target/fork/bfork`, `target/fork/blood-dev`).
- `dev checks`: passed (`zban check` 0 errors, `mara project validate` 0 errors/warnings, `tools/fork` check + 0 lint, `blood-dev kaizen --strict` all 23 checks including `docs drift (31 pages)`, `ratchet-diff --base origin/main --ratchet lint --scope std --scope compiler --include-advice` 0 new findings across 82 changed files, `blood check` on all 82 changed files, 11/11 fork tests, 62/62 workspace tests).
- `dev build`: passed (built `target/fork/blood` `0.0.28` with pinned `v0.0.27` seed; `smoke_bin` passed with output `ok`).
- Targeted compiler suites via `dev test`:
  - `target_profile_tests.blood`, `target_tests.blood`, `items_more_tests.blood`, `items_tests.blood`, `manifest_tests.blood`, `link_policy_tests.blood`, `direct_ld_tests.blood`, `link_apple_tests.blood`, `targets_tests.blood`, `scan_tests.blood`, `link_proof_tests.blood`, `verdicts_tests.blood`, `dual_target_tear_tests.blood`, `ffi_callback_tests.blood`, `llvm_unit_rt_primitives_tests.blood`, `crash_trace_tests.blood`, `interp_rt_cells_tests.blood`, `codec_lang_target_tests.blood`, `codec_function_tests.blood`, `rt_type_tests.blood`, `stage_inst_tests.blood`, `close_finish_tests.blood`, `stage_unit_tests.blood`, `cli_parse_tests.blood`, `llvm_rt_sigs_tests.blood`, `export_tests.blood`, `clmul_x86_tests.blood`, `sha256_avx2_tests.blood`, `llvm_preamble_tests.blood`, `llvm_unit_entry_tests.blood`, `c_symbol_tests.blood`, `pkg_manifest_tests.blood`, `test_exec_tests.blood`, `codec_test_meta_tests.blood`, `verify_bir_tests.blood -k 'prune normalization'`, `build_tests.blood -k 'target'`, `cc_tests.blood -k 'bare x86_64 target stays on clang'`: all passed (note: 5 pre-existing Linux `libLLVM.so` tests in `cc_tests.blood` skip/fail on this Arch host because `/usr/lib/libLLVM.so.23.1` is 23.1.5 while scoped 23.1.8 ships static `.a` libs).
- External artifact & negative-control verification with `target/fork/blood` + scoped Clang `23.1.8` + `llvm-ar` + `readelf` + `objdump` + `nm`:
  - Positive controls passed: `--emit ir` (`entry_main`) and `--staticlib --emit-ir` across `x86_64-unknown-none`, `none-x64`, `x86_64-unknown-none-elf` emitted exact triple/datalayout, included `@target(os: "none")` exports, excluded `@target(os: "linux")` exports, and compiled cleanly with `clang --target=x86_64-unknown-none -c -x ir`; `--emit staticlib` produced ELF64 little-endian x86-64 relocatable archives (`bare_os` disassembles to `mov $0x4, %al; pop %rbp; ret`); alternating Linux/bare builds in the same DB confirmed hosted parity and cache isolation; `Ffi.none` compiled `c/bare_only.c` and excluded `c/linux_only.c` (`#error`); `BLOOD_LTO=thin` on bare succeeded without probing `ld.lld`.
  - Negative controls passed (all exited non-zero with explicit diagnostics): bare `Executable`, `--emit cdylib`, `--emit dylib`, `--export-rt`, `--lto thin`, `--rt-prefix kern`, `aarch64-unknown-none`, live `std.os.target()` (`os_tag 4`), and `fails { std.os.Errno }` (`does not provide errno`).
- `govern-verification`: `verification-changes` and `test-changes` against `origin/main` (`ee71d146c547b34f2587a2853b52f4b0c7c8cb1a`) both returned `complete` with 0 lost checks or tests.
- `$thermos` review (`gpt-6.3-astra` high + `claude-opus-5-6` medium): 0 High; resolved all actionable Medium/Low findings (`aarch64-none-linux-gnu` vendor preservation, bare `BLOOD_LTO`/`--lto`/`--rt-prefix` guard, `@target` diagnostic wording, `require_errno_fn`, bare query & glue unit tests, `docs/targets.md` & `docs/guide/ffi.md`, `target_os_bit`/`os_errno`/`vm_target_os`/`stage_unit` cleanups).

### Remaining limitations (tracked in follow-on issues)

- `TargetProfile.is_freestanding()` remains `false` for `TargetOsKind.Bare`; bare `--emit staticlib` still links the interim shared per-unit runtime with 16 unresolved C/libc/TLS symbols (`dprintf`, `_exit`, `fflush`, `free`, `_longjmp`, `malloc`, `memcpy`, `posix_memalign`, `pthread_key_create`, `pthread_setspecific`, `putchar`, `_setjmp`, `snprintf`, `strlen`, `__tls_get_addr`, `write`), tracked in `blf-f6t6ky`.
- `stage_unit` accumulates `needs_bits` across all BIR blocks before LLVM target pruning, so an inline `if std.os.linux() { ... }` branch inside a single function calling a `NullableCStr` foreign op still demands UTF-8 helpers on bare (`@target(os: "linux")` items are pruned at close), recorded in `blf-f6t6ky`.
- `-mno-red-zone`, `-mgeneral-regs-only`, TLS elimination, and `Ffi.none` freestanding C flag allowlists belong to `blf-4v90gy`; `ud2` trap lowering belongs to `blf-67jj7a`; `@c_fn` callback-only entry ABI belongs to `blf-z43cfs`; committed `dev verify freestanding` belongs to `blf-3ra6pj`.
