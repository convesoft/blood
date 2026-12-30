---
title: Add x86_64-unknown-none target identity, manifest fields, and bare archive routing
status: todo
type: task
priority: high
parent: blf-ze54ar
created_at: 2026-12-30T22:50:26Z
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
