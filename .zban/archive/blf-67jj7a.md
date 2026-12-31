---
title: Implement freestanding trap and failure handling on x86_64-unknown-none
status: done
type: task
priority: high
parent: blf-ze54ar
blocked_by:
  - blf-f6t6ky
created_at: 2026-12-30T22:50:26Z
closed_at: 2026-12-31T11:46:20Z
---

## Motivation and intended outcome

In hosted Blood builds, runtime safety checks (bounds checks, integer overflow, division by zero, `requires`/`ensures` contracts, `assert`, unreachable) call `@__blood_trap_*` helpers in `compiler/llvm/llvm_rt_prelude.blood`, which pull in `dprintf`, `printf`, `fflush`, `_exit`, and `_longjmp`. Bor's `experiments/blood/README.md` proves that even `@c_fn(..., signal_safe: true)` callbacks retain `__blood_trap_bounds_check` (`slice_trap`) and `__blood_trap_integer_overflow` (`loop_trap`) across external calls, dragging `dprintf` into freestanding links. Disabling checks would violate Blood's safety guarantees.

Intended outcome: `x86_64-unknown-none` preserves all Blood runtime safety checks and typed `fails { ... }` error propagation while lowering traps through a freestanding mechanism that introduces zero hosted runtime dependencies (`dprintf`, `printf`, `fflush`, `_exit`, `_longjmp`), closing all four Bor checked-transfer cases (`slice_trap`, `slice_local`, `loop_trap`, `loop_local`).

## Relevant existing evidence and source references

- Downstream reproducer and contracts in `convesoft/bor` (mitigates Bor `RISK-HOST` and unblocks Bor `ADR-BLOOD` / [convesoft/bor/.zban/bor-g6ax28.md](https://github.com/convesoft/bor/blob/main/.zban/bor-g6ax28.md)):
  - [convesoft/bor/experiments/blood/README.md](https://github.com/convesoft/bor/blob/main/experiments/blood/README.md)
  - [convesoft/bor/experiments/blood/main.blood](https://github.com/convesoft/bor/blob/main/experiments/blood/main.blood) (`slice_trap`/`send_fields`, `slice_local`, `loop_trap`/`feed_all`, `loop_local`)
  - [convesoft/bor/experiments/blood/test.c](https://github.com/convesoft/bor/blob/main/experiments/blood/test.c) (49 slice length combinations across `{0, 1, 63, 64, 65, 2^32, UINT64_MAX}` and 9 loop transfer cases)
  - [convesoft/bor/experiments/blood/check.sh](https://github.com/convesoft/bor/blob/main/experiments/blood/check.sh)
- Existing v0.0.28 owners:
  - `compiler/llvm/llvm_rt_prelude.blood` (21 `@__blood_trap_*` wrappers, `@__blood_fail_report`)
  - `compiler/llvm/runtime/freestanding.blood:727-768` (`push_freestanding_traps_and_fail`: currently 32-bit `align 4` / `i32` `ptrtoint`, writes `@__blood_last_trap`, calls `@llvm.trap(); unreachable`, no-op `@__blood_blame`)
  - `compiler/llvm/llvm_rt_glue.blood` (direct `@llvm.trap(); unreachable` paths)
  - `compiler/llvm/` call sites that emit `@__blood_trap_*` and blame metadata (`--strip-blame`, `BlameSection.Omitted`)

## Scope and explicit non-goals

In scope:
- Lower all Blood safety traps (bounds check, integer overflow, division/remainder by zero, `requires`/`ensures`, `assert`, unreachable, and runtime trap paths) on `x86_64-unknown-none` without emitting hosted `dprintf`/`printf`/`fflush`/`_exit`/`_longjmp` dependencies.
- Preserve exact trap conditions: out-of-bounds slices/indices, overflowing arithmetic, and violated contracts must still trap on `x86_64-unknown-none` (never silently wrap, truncate, or omit checks).
- Verify typed `fails { ... }` propagation works end-to-end on `x86_64-unknown-none` with zero hosted runtime calls.
- Ensure Bor's four checked-transfer callbacks (`slice_trap`, `slice_local`, `loop_trap`, `loop_local`) compile for `x86_64-unknown-none`, link with `--gc-sections --no-undefined` with zero undefined host trap symbols, and match hosted behavior on valid and trapping inputs.

Non-goals:
- Weakening or disabling bounds or overflow checks on freestanding targets.
- Implementing kernel-specific panic printing, serial output, or stack-unwinding backtraces (those belong to the consumer kernel, e.g. via `extern service` or an optional trap hook if chosen).
- Redesigning Blood's prover (`compiler/prove/`) to eliminate checks statically (prover improvements are orthogonal; freestanding trap lowering must remain sound whenever a check cannot be proved away).

## Technical constraints and invariants

- Zero `unsafe`, zero silent safety weakening (`AGENTS.md`, `GOAL-2`).
- Trap paths must introduce zero `%fs:`/`%gs:` TLS accesses and zero SIMD/FP instructions (compatible with `blf-4v90gy`).
- Distinguish archive-level symbols from symbols retained in linked code: even if an archive contains optional freestanding runtime members, linking a single callback with `--gc-sections --no-undefined` must retain zero host trap or stdio symbols.
- Keep `wasm32-unknown-unknown` and hosted Linux/macOS/Windows trap behavior unchanged; place no `@mara` markers in upstream `compiler/` files (`ADR-6`).

## Questions the implementing agent must resolve

- Freestanding trap representation: whether freestanding x86-64 traps should emit direct inline `@llvm.trap()` (`ud2`), call a minimal zero-dependency freestanding trap thunk (optionally recording compact 64-bit trap info without TLS), or allow an optional consumer-defined trap hook symbol (weak default to `ud2` or explicit manifest/CLI policy).
- Blame metadata and `--strip-blame`: how trap site strings and `BlameSection.Omitted` behave on `x86_64-unknown-none` so no unnecessary `.rodata` blame strings or `strlen` calls are retained unless requested.
- How `@export` functions that declare `fails { ... }` behave at the C ABI boundary on freestanding targets (where hosted `RtMode.Library` normally uses `_longjmp` / `@__blood_export_jmp`).

## Observable acceptance criteria

- All four Bor checked-transfer callbacks (`slice_trap`, `slice_local`, `loop_trap`, `loop_local`) compile under `--target x86_64-unknown-none --emit staticlib` and link individually with `ld --gc-sections --no-undefined` against declared C service stubs alone with zero `__blood_trap_*` hosted relocations and zero `dprintf`/`printf`/`fflush`/`_exit`/`_longjmp` references.
- Valid inputs across the 49 slice length combinations and 9 loop transfer cases produce byte-identical outputs to hosted execution.
- Out-of-bounds and integer-overflow inputs actually execute a deterministic trap instruction (such as `ud2`, observable as `SIGILL` in a hosted C test runner or in disassembly) rather than silently continuing with corrupt data.
- Typed `fails { ... }` functions propagate and catch errors cleanly on `x86_64-unknown-none` with zero hosted runtime dependencies.

## Required regression tests, negative controls, and external verification

- Compiler IR and native tests covering bounds checks, integer overflow, division by zero, `requires`/`ensures`, `assert`, and `fails { ... }` on `x86_64-unknown-none`.
- External linker & execution check: compile the four checked-transfer callbacks for `x86_64-unknown-none`, link each with `--gc-sections --no-undefined` against minimal C service stubs, verify `nm -u` / `objdump -r` shows zero host trap/libc references, and verify both normal equivalence and actual trapping on an out-of-bounds/overflow input.
- Negative control: confirm that an intentionally out-of-bounds index or overflowing addition still emits a trap check and triggers a trap (proving safety checks were not silently stripped).
- Run reaching tests, `dev checks`, and `dev build`.

## Dependencies and downstream consumers

- Blocked by: `blf-f6t6ky` (freestanding runtime independence).
- Parallel with: `blf-4v90gy` (kernel-safe x86-64 codegen) and `blf-z43cfs` (freestanding ELF64 entry points and external-linker ABI contract).
- Unblocks: `blf-3ra6pj` (`dev verify freestanding`) and `blf-n3nk5x` (`dev verify krona`).

## Relevant Mara IDs

- `GOAL-2`, `REQ-FREESTANDING-TRAPS`, `REQ-FREESTANDING-NO-HOST-RT`, `REQ-FREESTANDING-HOSTED-PARITY`, `ADR-5`, `ADR-6`

## Architectural direction (preferred starting points, subject to engineering validation)

- **Freestanding traps:** Prefer `ud2` as the initial zero-dependency trap mechanism. Preserve diagnostic information where practical. Introduce configurable trap hooks when a concrete consumer requires them. Preserve language safety checks and typed failure semantics.
- **Upstream compatibility:** Minimize divergence, reuse existing compiler abstractions, and preserve a practical path back to official upstream releases.


## Implementation & verification summary

- **Freestanding trap lowering (`compiler/llvm/runtime/trap_sites.blood`, `compiler/llvm/body/ops.blood`, `compiler/llvm/body/terminators.blood`, `compiler/llvm/body/function.blood`, `compiler/llvm/box_prim.blood`, `compiler/llvm/unit/export.blood`, `compiler/llvm/llvm_unit.blood`, `compiler/llvm/llvm_unit_entry.blood`):**
  - Added canonical `unit_strips_blame(target, mode)` in `compiler/llvm/runtime/trap_sites.blood` (true for `--strip-blame` or bare-metal targets with `BlameSection.Omitted`).
  - `emitter_site` returns `"null"` on `target_is_bare(fe.target)` so safety traps call named zero-dependency `ud2` thunks (`@__blood_trap_<kind>(ptr null)`, `@__blood_trap_bounds(ptr null, i64 idx, i64 len)`) without interning `.site_*` structs or `.fn_<hash>` strings in `.rodata`.
  - `push_body_trap` skips dead `@__blood_blame` calls on bare targets while retaining exact `requires`/`ensures` trap checks.
  - Per-function `.fn_<hash>` external declarations and entry blame tables are omitted on bare targets (matching `BlameSection.Omitted`).
  - Hosted Linux/macOS/Windows and Wasm32 trap and blame behavior remain byte-for-byte unchanged.
- **Resolved design questions:**
  - **Trap representation:** Named zero-dependency `@__blood_trap_<kind>` thunks executing `call void @llvm.trap(); unreachable` (`ud2`) with `ptr null` site — zero libc/TLS/heap dependencies, zero `.rodata` site/blame bloat, and preserves exact trap kind in `%rip` plus caller return address on the stack (and `idx`/`len` in `%rsi`/`%rdx` for bounds traps). Optional consumer-defined trap hooks remain deferred until a concrete consumer requires them.
  - **`@export` with `fails { ... }`:** Remains rejected at C ABI boundary by `compiler/check/sig/node/export.blood:471`; internal Blood functions using typed `fails { ... }` propagate and catch cleanly on bare with zero hosted runtime calls.
- **Verification evidence:**
  - `dev test -- compiler/llvm/bare_rt_tests.blood compiler/llvm/freestanding_tests.blood compiler/llvm/signal_safe_tests.blood compiler/llvm/llvm_unit_entry_tests.blood`: 53/53 passed.
  - `dev checks`: passed (0 new lint findings across 9 files, `kaizen --strict` 23/23, 11/11 fork tests, 62/62 workspace tests, `zban check`, `mara project validate`).
  - `dev build`: built `target/fork/blood` `0.0.28`, smoke test `ok`.
  - External verification (`target/fork/blood` + fork-matched `std-store` + Clang 23.1.8 + `ld --gc-sections --no-undefined -static`, unset `BLOOD_CPU`):
    - Bor's 4 checked-transfer callbacks (`slice_trap`, `slice_local`, `loop_trap`, `loop_local`): zero `.fn_*` undefined symbols, zero `dprintf`/`printf`/`fflush`/`_exit`/`_longjmp`, all 4 link standalone with `ld --gc-sections --no-undefined -static`, and Bor's `test.c` passes all 49 length pairs and 9 transfer cases.
    - All 6 trap kinds (`bounds`, `overflow`, `divzero`, `requires`, `ensures`, `assert`) + typed `fails { ... }`: zero `.site_*`/`.blame_caller`/`.blame_callee`/`.fn_<hash>` relocations, valid calls & typed `fails` pass, and all 6 negative trapping inputs execute `ud2` (`SIGILL`).
