---
title: Keep closure-thunk DWARF source lines without noinline on the bare target
status: draft
type: feature
priority: low
parent: blf-ygax6e
discovered_from: blf-481wsy
created_at: 2026-12-31T20:19:54Z
---

## Need

Preserve exact `file:line` DWARF source resolution for traps inside closure-value bodies on `x86_64-unknown-none` under `--symbols` without forcing `noinline` on `qfnthunk_*` tail-calls.

## Observed evidence (2026-12-31)

- In `blf-481wsy` (`9b5bb20b9`), bare `qfnthunk_*` tail-calls were marked `noinline` in `compiler/llvm/llvm_type_glue/enums_closures_runtime.blood` so LLVM would not strip `!dbg` locations when inlining a closure body into a debug-less thunk.
- Measured by Bor on `dfb62c3` / `d3fe0cf` (`cb76341e1` vs `9b5bb20b9`, both without `--symbols`):
  - `build/handler` grew from 1,792 B to 2,264 B (+472 B file, code 805 B -> 957 B / +152 B `.text`) even though the handler has zero trap sites.
  - Disassembly confirmed `noinline` stopped LLVM from inlining and devirtualizing `qfnthunk_6df58aa7`, `compat.handler_569a`, and `compat.serve_6418`, turning direct tail-jumps to `bor_call` into a 16-byte stack closure setup + `call compat.serve_6418` + indirect `jmp *(%rax)` -> `qfnthunk_` -> `compat.handler_569a` -> `bor_call`.
  - Bor measured 6 to 11 extra guest instructions per Linux call on ~9,600 (0.06% to 0.12%), with time medians inside the spread; Bor accepted `9b5bb20b9` as-is.
- Why a conditional `noinline` (for example only where a trap is reachable) does not solve Bor's handler:
  - Per-unit `UnitInput` carries callee signatures (`blocks: []`), not transitive callee bodies, so `write_closure_helpers_checked` cannot inspect trap reachability locally without plumbing a new cross-unit summary bit through `compiler/query/` and `UnitCallee`.
  - Even with interprocedural reachability, Bor's handler closure calls `extern service` `bor_call`, which conservative trap-freedom analyses treat as potentially trapping, and closures that do contain checked operations would still lose inlining.

## Prototyped alternative (measured, not merged)

- **Shape:** remove `noinline` from `write_closure_helpers_checked` (`compiler/llvm/llvm_type_glue/enums_closures_runtime.blood`) and instead attach a `DISubprogram` and `!DILocation` (`!dbg`) to each bare `qfnthunk_*` definition inside `shard_finish` (`compiler/llvm/ir.blood`) whenever `target_is_bare(target) && assembly.debug_units.len() > 0` (`--symbols` builds), mirroring `attach_export_wrapper_debug` (`compiler/llvm/unit/export.blood`).
- **Fork delta:** ~45 lines added in `compiler/llvm/ir.blood` (`shard_finish` + `push_ir_glue_def_debug`) and 3 lines removed in `compiler/llvm/llvm_type_glue/enums_closures_runtime.blood` (net +42 lines in one file). Zero changes to `IrGlueDef` / `bind.Pack` / `store_v2` caches, `glue_shard_*` hoisting, or hosted/Wasm32 targets.
- **Measured prototype results (Bor `dfb62c3` + `dev verify freestanding`):**
  - `dev verify freestanding`: all 6 groups passed, including `d_closure_trap` (`clo_div` and `clo_oob`) resolving exact `lib.blood:41` via `addr2line -f -i -s` with zero `noinline`.
  - Bor `dfb62c3` `build/handler`: restored to 1,792 B (825 B text = 805 B `.text` + 20 B note), byte-identical to `cb76341e1` under both non-`--symbols` and `--symbols` builds, with `qfnthunk_6df58aa7`, `compat.handler_569a`, and `compat.serve_6418` completely inlined back into direct tail-jumps to `bor_call`.
  - `compat/BOOTX64.EFI` dropped from +1,507 B to +995 B over `cb76341e1` (matching `BOOTX64.EFI` +995 B, saving 512 B).
  - Exact same 7 non-ALLOC `.debug_*` sections and 0 `.eh_frame`.
- **What it loses / tradeoffs:**
  - `addr2line -i` inline stacks for inlined closure traps include a synthetic `<thunk>:0` frame between the exact closure-body `file:line` and the outer caller frame (same pattern as synthetic export wrappers).
  - Standalone unit-IR tests calling `rows_text` directly (bypassing `shard_finish`) do not receive thunk debug metadata unless routed through `shard_finish` (all real `blood build` object emissions go through `shard_finish`).

## Start condition

Draft. Starts only on the operator's word.
