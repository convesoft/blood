---
title: Report which safety check failed, and where, on the bare target
status: done
type: feature
parent: blf-ygax6e
created_at: 2026-12-31T14:39:36Z
closed_at: 2026-12-31T18:29:44Z
---

## Need

Report which language safety check failed (such as bounds check, integer overflow, division by zero, `requires`/`ensures`, or `assert`) and where it failed when executing on the bare `x86_64-unknown-none` target.

## Observed evidence and constraints (2026-12-31)

- Wanted before Bor starts moving C kernel code into Blood (`bor-1e66fm`, after Bor's M3 merges).
- Today every failed safety check on `x86_64-unknown-none` lowers to a bare `ud2` thunk with a `ptr null` site and no blame call or per-function `.fn_*` blame table. That was a deliberate v1 choice in `blf-67jj7a` (PR #6, `.zban/archive/blf-67jj7a.md`).
- Must preserve `blf-67jj7a`'s constraints: zero host runtime dependencies, preserved language safety checks and typed `fails { ... }` semantics, and nothing additional loaded into the kernel image unless a design explicitly measures and justifies the size and layout cost.

## Start condition

Draft. Starts only on the operator's word.

## Design decision (2026-12-31)

- **Scope narrowed by Bor `bor-1e66fm` measurements (confirmed by our prototypes):** `@export` functions keep named `__blood_trap_*` stubs (body + entry checks), a thin `@c_fn(..., signal_safe: true)` wrapper around an ordinary function keeps the stubs even when inlined, and only `signal_safe: true` bodies reduce checks to unnamed `ud2`. Therefore **Gap 1 (trap kind inside `signal_safe` bodies) is recorded as "avoidable downstream, not planned"**.
- **Chosen shape (Shape 1 — named `__blood_trap_*` `ud2` stubs + `nomerge` in bare `attributes #1` + bare `--symbols` without ALLOC `.eh_frame`):**
  - Reverses `blf-67jj7a`'s lack of `nomerge` on bare traps (Gap 2), bare `--symbols` forcing `UnitUnwind.Tables` / ALLOC `.eh_frame` (+7,200 B in Bor's `kernel.o`, Gap 3), raw-parts / `volatile_zero_slice` inline `ud2` bypassing named bounds traps on bare, `@.site_anon` emission in bare `@export` wrappers, and bare `qfnthunk_` inlining dropping `!dbg`.
  - Keeps from `blf-67jj7a`: named zero-dependency `@__blood_trap_*` `ud2` stubs (`%rip` = kind, `*(u64*)%rsp - 1` = call site, `%rsi`/`%rdx` = bounds `index`/`len`), `unit_strips_blame` (`ptr null` sites, 0 loaded `.rodata`/`.data` bytes, 0 `DT_TEXTREL`), no reporting hook symbol, zero host runtime, all 6 safety checks + typed `fails { ... }`, hosted and Wasm32 byte-identical.
- **Rejected shape (Shape 2 — inline `@llvm.ubsantrap(i8 1..21)` `ud1` + `nomerge`):** prototyped and verified (92 B vs 125 B `.text` on 5-check probe, RIP-only decoding even under OVMF early boot, passes `tools/insn_check.py`), but rejected under the narrowed Gaps 2+3 scope (`Laziness Protocol`, `GOAL-1`) because it drops `%rsi`/`%rdx` bounds operands, replaces named `__blood_trap_*` stubs with custom `ud1` opcode-byte decoding, and widens the fork delta across ~6 emitter files.
- **`$interrogate` panel (non-Google seats):** `claude-opus-5-6` (`medium`) + `claude-fable-5-2` (`medium`, refilling cybersecurity-stopped `codex/gpt-6.3-astra` `high`). All verified findings folded into implementation.
- **Exact non-ALLOC `.debug_*` sections emitted under bare `--symbols`:** `.debug_abbrev`, `.debug_frame`, `.debug_info`, `.debug_line`, `.debug_loc`, `.debug_ranges`, `.debug_str` (0 `.eh_frame`; comparing `--symbols` against non-`--symbols` on `9b5bb20b9`, `--symbols` adds 0 loaded bytes and 0 file bytes to `BOOTX64.EFI`). Note: `--symbols` produced a 78-byte instruction-selection diff in Bor's `krona.cand_verify` on `491ec35` with identical 649,481-byte `BOOTX64.EFI` size, so Bor must ship the `--symbols` EFI image alongside its `krona.so`.
- **Image and binary size deltas of `9b5bb20b9` vs previous Bor pin `cb76341e1` (both without `--symbols`):**
  - Default `BOOTX64.EFI`: **+995 B file size** (measured on Bor `d3fe0cf` and `dfb62c3`; PE `SizeOfImage` unchanged; on `d3fe0cf`, Bor split this into 119 additional separate `nomerge` trap sites: +605 B trap instructions, +179 B arguments net of null blame pointer, +40 B longer jumps, +200 B alignment, −29 B dropped `.site_anon`).
  - Compatibility `BOOTX64.EFI`: **+1,507 B file size** (measured on Bor `d3fe0cf` and `dfb62c3`; PE `SizeOfImage` unchanged).
  - `build/handler`: **1,792 B -> 2,264 B (+472 B file size, code 805 B -> 957 B / +152 B loaded `.text`)**, caused by `noinline` on `out.bare` `qfnthunk_` preventing closure inlining/devirtualization (6–11 extra guest instructions per Linux call on ~9,600, 0.06%–0.12%; accepted by Bor for adoption of `9b5bb20b9`; follow-up DWARF-thunk improvement filed as draft `blf-ngvzfw`, and baseline size/symbol delta reporting in `dev verify krona` filed as draft `blf-hjdb3e`).
  - `build/supervisor`: byte-identical (5,344 B).
- **Known upstream limitation (unchanged for hosted parity):** `@inline` trailing-block closure helpers spliced in `compiler/ir/` report the call-site line rather than the helper's internal line.

## Verification record (2026-12-31)

- `BLOOD_FORK_PIN_CLANG=1 dev test -- compiler/llvm/bare_rt_tests.blood compiler/llvm/llvm_rt_sigs_tests.blood compiler/llvm/signal_safe_tests.blood`: PASS (`passed=46 failed=0 skipped=0 refused=0`, covering `RtSliceFromParts`, `BoundsPolicy.Unchecked`, bare `nomerge`, `signal_safe`, `unit_library_metadata_linkage`, and `LocateMode.Lines` without `uwtable`; prior full 87/87 + 49/49 runs also passed).
- `BLOOD_FORK_PIN_CLANG=1 dev build`: PASS (`target/fork/blood`, smoke test `ok`).
- `BLOOD_FORK_PIN_CLANG=1 dev verify freestanding`: PASS across all 6 groups, including Group 6 (`tools/fork/verify_trap_diagnostics.blood`, `REQ-FREESTANDING-TRAP-DIAG`): 14 distinct `SIGILL` trap addresses (13 cases verified with exact `addr2line -f -i -s` `file:line` plus `exp_null` export-wrapper stub check, exact `__blood_trap_*` symbol matching, constant-length bounds `%rsi`/`%rdx`, same-kind overflows, `@inline` parent stack, closure thunk `lib.blood:41`, `signal_safe` distinct `ud2` sites, `requires`/`ensures`/`div`/`assert`), 2 named `@__blood_trap_bounds_check(ptr null) #1` calls in `vzero_helper` IR and 2 distinct compiled object call sites after `-O2`, 0 `.eh_frame`, 1 enumerated `.rodata` section audited clean, exact 7 non-ALLOC `.debug_*` sections, and no-`--symbols` negative control.
- `BLOOD_FORK_PIN_CLANG=1 BLOOD_BOR_DIR=/home/araketski/Work/github.com/convesoft/bor dev verify krona`: PASS against Bor `1a23aee1a47c5a60d8adab43ce96f76e53b8d855` with all 3 `tools/blood build` Makefile recipes (`krona.a`/`compat.a`, `checks.a`, `dev/krona.a`) rewritten to isolated candidate `blood` (105/105 host tests, `tools/test_insn_check.py`, 56 `make check-boot` scripts across all Bor EFI image variants, 0 leaked host symbols, 0 red-zone/SIMD/x87/TLS across 41,262+478+985+260 insns).
- `BLOOD_FORK_PIN_CLANG=1 dev checks`: PASS (0 lint findings in `tools/fork`, all 24 `kaizen --strict` checks, lint ratchet clean vs `e56c3530`, `zban check` + `mara project validate` 0 errors/warnings, 24/24 `tools/fork` tests, 62/62 reaching tests).
- `REQ-FREESTANDING-TRAP-DIAG` accepted in `docs/fork/freestanding.mara.md`.
