---
title: Finalize freestanding ELF64 entry points, C ABI, and external-linker staticlib contract
status: done
type: task
priority: high
parent: blf-ze54ar
blocked_by:
  - blf-f6t6ky
created_at: 2026-12-30T22:50:26Z
closed_at: 2026-12-31T12:04:39Z
---

## Motivation and intended outcome

Kernels such as Krona do not invoke `blood build` to link their final image; they compile Blood packages into ELF64 relocatable objects or static libraries and link them externally with `ld -r --gc-sections -u <entry>` or `ld -static --gc-sections --no-undefined -T <script>` alongside assembly entry stubs and C boot code. Today Blood's `--emit staticlib` has hosted assumptions that break or awkwardly constrain kernels: it refuses packages that export only `@c_fn` callbacks unless a dummy `@export` function is added (`compiler/drive/build/targets.blood:231`), its archive/object packaging and `--rt-prefix` host hooks assume hosted library consumers, and its contract for compiler-emitted freestanding memory intrinsics (`memcpy`, `memset`, `memmove`, `memcmp`) is undocumented.

Intended outcome: `x86_64-unknown-none` produces clean, deterministic ELF64 static libraries (and single relocatable object output if warranted) whose `@export` and `@c_fn` entry points, `extern service` C ABI calls, section-GC layout, `--emit-header` output, and freestanding memory intrinsic contract work directly with external ELF64 linkers under `--gc-sections --no-undefined`.

## Relevant existing evidence and source references

- Downstream consumer evidence in `convesoft/bor` (aligned with Bor `ADR-NO-LIBEFI`, `ADR-NATIVE-BLOOD`, and `REQ-NATIVE-EXEC` in [convesoft/bor/docs/boot.mara.md](https://github.com/convesoft/bor/blob/main/docs/boot.mara.md) and [convesoft/bor/docs/native.mara.md](https://github.com/convesoft/bor/blob/main/docs/native.mara.md)):
  - [convesoft/bor/Makefile](https://github.com/convesoft/bor/blob/main/Makefile): links `build/kernel.o` (`ld -r --gc-sections -u krona_enter`), `build/job.o` (`krona_job`, `krona_inversions` in a single 4096-byte page via `boot/job.ld`), `build/supervisor` (`bor_start` via `user/supervisor.ld`), and provides scalar `memset` and `memcpy` in `boot/efi.c` (`ADR-NO-LIBEFI`, [convesoft/bor#95](https://github.com/convesoft/bor/pull/95)) because Blood-emitted code calls them.
  - [convesoft/bor/experiments/blood/main.blood](https://github.com/convesoft/bor/blob/main/experiments/blood/main.blood): had to define a dummy `@export("root")` because `--emit staticlib` rejects packages whose entry points are `@c_fn(..., signal_safe: true)` callbacks.
- Existing v0.0.28 owners:
  - `compiler/drive/build/targets.blood` (`qv2_export_name`, `qv2_link_refusal`, `V2BuildShape`, `--emit-header`, `@export` consts)
  - `compiler/drive_core/link_policy.blood` (`LinkKind`, `link_is_archive`, `CDYLIB_HOST_HOOKS`, `--rt-prefix`)
  - `compiler/codegen/abi.blood` and `compiler/codegen/cabi.blood` (`CAbi.SysV64`, `param_abi`, `return_abi`, `sret`)
  - `compiler/emit/libllvm.blood` (`ObjOptions.elf` -> `-ffunction-sections -fdata-sections`, `SHT_LLVM_ADDRSIG`)
  - `compiler/emit/native.blood` and archive creation (`llvm-ar` / `ar`).

## Scope and explicit non-goals

In scope:
- Entry-point rooting and symbol visibility for `x86_64-unknown-none`: support `@export` functions/consts and, strictly on bare targets (preserving hosted staticlib behavior under `REQ-FREESTANDING-HOSTED-PARITY`), admit `@c_fn(..., signal_safe: true)` callbacks as staticlib archive entry roots without requiring a dummy `@export` function (directly fulfilling `REQ-FREESTANDING-LINK-ABI`); ensure exported symbol names and linkage (`default` vs `hidden`) match external-linker expectations (`-u <sym>`).
- Per-definition section layout (`-ffunction-sections -fdata-sections`) verified under both `ld -r --gc-sections` and `ld -static --gc-sections --no-undefined -T <script>`, explicitly distinguishing archive-level symbol tables from symbols retained in linked outputs.
- Verify x86-64 SysV64 C ABI compliance for `@export`, `@c_fn`, and `extern service` calls (scalar, pointer, `@repr(C)` struct, sret, slice/buffer patterns) against real C callers and callees compiled with `-ffreestanding -mno-red-zone -mgeneral-regs-only`.
- Verify `--emit-header` generates valid freestanding C11 headers (avoiding hosted-only libc assumptions if any).
- Establish and document the freestanding memory intrinsic contract (`memcpy`, `memset`, `memmove`, `memcmp`) on `x86_64-unknown-none`: either provide scalar freestanding implementations or state clearly which standard freestanding symbols the external linker must supply.

Non-goals:
- Implementing `--emit exe` bare-metal linking or linker-script generation inside `blood build` (`ADR-5`).
- Adding Krona-specific entry names (`krona_enter`, `bor_start`), ELF notes, UEFI shims, or fixed segment layouts (`ADR-5`).
- Replacing Bor's `Makefile` or changing Bor's repository.

## Technical constraints and invariants

- Keep one canonical ABI owner (`compiler/codegen/abi.blood`, `compiler/codegen/cabi.blood`) and one link-policy owner (`compiler/drive_core/link_policy.blood`) (`docs/invariants.md`).
- Never introduce unimplemented CLI flags into `--help` (`AGENTS.md`); only add a flag such as `--emit obj` if it is genuinely needed and fully implemented.
- Preserve hosted `--emit staticlib`, `--emit cdylib`, `--emit-header`, and `--rt-prefix` behavior on Linux and Apple arm64 targets.
- Keep `FORK.md` delta small (`ADR-1`, `ADR-6`): no `@mara` markers in upstream `compiler/` files.

## Questions the implementing agent must resolve

- What exact linkage/visibility (`default` vs `hidden`) bare-target `@c_fn(..., signal_safe: true)` callback-only staticlib roots need for `ld -u <sym>` while leaving hosted staticlib rejection behavior untouched (`REQ-FREESTANDING-HOSTED-PARITY`).
- Whether a single relocatable object output (`--emit obj`) is needed or whether `--emit staticlib` (`.a` with `-ffunction-sections -fdata-sections`) already cleanly serves both `ld -r --gc-sections -u <sym>` and `ld -static --gc-sections --no-undefined`.
- Whether `x86_64-unknown-none` should omit hosted library hooks (`blood_rt_init` / `CDYLIB_HOST_HOOKS`) from bare staticlib symbol tables unless explicitly requested.
- Whether compiler-emitted `memcpy`/`memset`/`memmove`/`memcmp` calls should be satisfied by scalar helpers in the freestanding runtime archive member (GC'd if unused) or left as standard `-ffreestanding` external symbols supplied by the kernel.

## Observable acceptance criteria

- Both a freestanding Blood package exposing `@export` functions and a dedicated **callback-only** freestanding Blood package exposing exclusively `@c_fn(..., signal_safe: true)` entry points (zero `@export` declarations and zero non-`signal_safe` `@c_fn` declarations) plus `extern service` imports compile with `--target x86_64-unknown-none --emit staticlib` and link cleanly with both `ld -r --gc-sections -u <entry>` and `ld -static --gc-sections --no-undefined -T <minimal.ld>` against a C and assembly test program compiled with `-ffreestanding -mno-red-zone -mgeneral-regs-only`.
- Linking one entry point with `--gc-sections` drops unreachable functions and archive members; linked output retains zero unexpected undefined symbols and matches the documented freestanding `memcpy`/`memset`/`memmove`/`memcmp` contract.
- `--emit-header` produces a valid C11 header that compiles cleanly under `clang -ffreestanding -std=c11 -Wall -Werror` and matches the actual SysV64 ABI of exported functions and `@repr(C)` structs.
- Hosted staticlib/cdylib builds on Linux remain unchanged.

## Required regression tests, negative controls, and external verification

- Compiler tests for bare staticlib export/entry resolution, `--emit-header`, and archive packaging.
- Outside-judge link test using real `clang --target=x86_64-unknown-none -ffreestanding -mno-red-zone -mgeneral-regs-only` + `ld` (`ld -r --gc-sections` and `ld -static --gc-sections --no-undefined -T <script>`), covering both an `@export` package and a dedicated callback-only (exclusively `@c_fn(..., signal_safe: true)`, zero `@export` and zero non-`signal_safe` `@c_fn`) regression fixture, checking:
  - Archive-level symbol table (`nm -g`) vs linked symbol table (`nm`, `nm -u`, `readelf -s`) proving `--gc-sections` drops unused code and retains zero host symbols.
  - C-to-Blood and Blood-to-`extern service` C ABI round-trip tests (scalars, pointers, `@repr(C)` structs, multi-argument calls, sret returns).
- Negative controls: verify linking fails under `--no-undefined` when a declared `extern service` C symbol is omitted, and verify duplicate `@export` symbols are rejected at compile time.
- Run reaching tests, `dev checks`, and `dev build`.

## Dependencies and downstream consumers

- Blocked by: `blf-f6t6ky` (freestanding runtime independence).
- Parallel with: `blf-4v90gy` (kernel-safe x86-64 codegen) and `blf-67jj7a` (freestanding trap and failure handling).
- Unblocks: `blf-3ra6pj` (`dev verify freestanding`) and `blf-n3nk5x` (`dev verify krona`).

## Relevant Mara IDs

- `GOAL-2`, `REQ-FREESTANDING-LINK-ABI`, `REQ-FREESTANDING-HOSTED-PARITY`, `ADR-5`, `ADR-6`


## Implementation & verification summary

- **Bare-only callback staticlib rooting (`compiler/drive/build/targets.blood`, `compiler/drive/qv2/artifacts.blood`):**
  - Added `allow_signal_safe: bool = false` to `qv2_export_name`, `qv2_scope_exports_for`, `qv2_scope_exports`, `qv2_library_exact_scope`, `qv2_finish_library_scope`, `qv2_export_params`, and `qv2_export_symbols`, enabled strictly when `compiler.target_is_bare(llvm)` is true.
  - Callback-only freestanding packages (containing exclusively `@c_fn(..., signal_safe: true)` callbacks, zero `@export`) and exact callback targets now build cleanly under `--target x86_64-unknown-none --emit staticlib` without requiring a dummy `@export` root.
  - Hosted Linux/macOS/Windows/Wasm32 staticlib/cdylib rejection of callback-only packages and exact `signal_safe` targets remains unchanged (`REQ-FREESTANDING-HOSTED-PARITY`).
- **Freestanding C11 `--emit-header` (`compiler/emit/cdylib_header.blood`, `compiler/drive/build/targets.blood`):**
  - Bare targets omit the 5 hosted embedding-runtime hooks (`blood_thread_enter`, `blood_thread_leave`, `blood_last_trap_code`, `blood_last_trap_msg`, `blood_cdylib_last_trap`) alongside Wasm, and emit C11 prototypes for rooted `@c_fn(..., signal_safe: true)` callbacks on bare targets.
- **Resolved design questions:**
  - **Callback linkage/visibility:** `@c_fn(..., signal_safe: true)` keeps `hidden` (`STB_GLOBAL` + `STV_HIDDEN`) in ELF64 static archives, which works directly with `ld -r --gc-sections -u <cb>` and `ld -static --gc-sections --no-undefined -T <script>`.
  - **Single `.o` vs `--emit staticlib`:** `--emit staticlib` (`.a` with `-ffunction-sections -fdata-sections`) serves both `ld -r --gc-sections -u <entry>` and `ld -static --gc-sections --no-undefined -T <script>` cleanly with section GC; no redundant `--emit obj` flag is needed (`AGENTS.md`: one canonical thing).
  - **Hosted library hooks:** Omitted from bare runtime units (`bare.blood`) and bare `--emit-header` (`cdylib_header.blood`).
  - **Memory intrinsics (`memcpy`, `memset`, `memmove`, `memcmp`):** Standard C11/LLVM `-ffreestanding` external-linker contract — consumers/kernels supply them (matching Bor's `boot/efi.c` / `ADR-NO-LIBEFI`), avoiding symbol collisions with kernel implementations and failing loudly under `--no-undefined` if omitted. Documented in `docs/targets.md`.
- **Verification evidence:**
  - `dev test -- compiler/drive/build/targets_tests.blood`: 26/26 passed; `dev test -- -k 'bare' compiler/emit/cdylib_header_tests.blood`: 1/1 passed.
  - `dev checks`: passed (0 new lint findings across 5 files, `kaizen --strict` 23/23, 11/11 fork tests, 62/62 workspace tests, `zban check`, `mara project validate`).
  - `dev build`: built `target/fork/blood` `0.0.28`, smoke test `ok`.
  - Outside-judge (`target/fork/blood` + fork-matched `std-store` + `clang --target=x86_64-unknown-none -ffreestanding -mno-red-zone -mgeneral-regs-only -fno-stack-protector` + `ld`):
    - `@export` package: freestanding C11 header syntax check OK (no host hooks), `ld -r --gc-sections` + `ld -static --gc-sections --no-undefined -T minimal.ld` OK (`unused_export` GC'd), SysV64 7-arg + `@repr(C)` struct ptr + 32-byte sret round-trip execution OK.
    - Dedicated callback-only package (exclusively `@c_fn(..., signal_safe: true)`, zero `@export`): freestanding C11 header syntax check OK (declares `cb_only_entry`, no host hooks), `ld -r --gc-sections -u cb_only_entry` + `ld -static --gc-sections --no-undefined -T minimal.ld` OK (`cb_unused` GC'd), execution OK.
    - Negative controls: missing `extern service` C symbol (`c_cb_sink`) fails under `ld --no-undefined` (`rc=1`), duplicate `@export("dup_sym")` fails at compile time (`rc=1`).
