---
title: Report artifact size and symbol/inlining deltas against a baseline in dev verify krona
status: draft
type: feature
priority: low
parent: blf-ygax6e
discovered_from: blf-481wsy
created_at: 2026-12-31T20:19:54Z
---

## Need

Report artifact byte sizes, section sizes, and symbol/inlining changes against a previous fork commit or baseline in `dev verify krona`, so loaded-byte growth and unexpected de-inlining are surfaced in every downstream handoff record.

## Observed evidence (2026-12-31)

- During `blf-481wsy` (`9b5bb20b9`), `dev verify krona` verified compiler provenance, host tests, `tools/test_insn_check.py`, `make check-boot`, archive/linked undefined-symbol audits, and red-zone/ISA instruction counts, but recorded no ELF/EFI sizes or symbol diffs against the previous fork commit (`cb76341e1`).
- As a result, Bor's own adoption evaluation (comparing `cb76341e1` against `9b5bb20b9`, both without `--symbols`) was the first place the following deltas appeared:
  - `BOOTX64.EFI`: +995 B file size (on Bor `d3fe0cf` and `dfb62c3`; PE `SizeOfImage` unchanged; on `d3fe0cf`, Bor split this into 119 additional separate `nomerge` trap sites: +605 B trap instructions, +179 B arguments net of null blame pointer, +40 B longer jumps, +200 B alignment, −29 B dropped `.site_anon`).
  - `compat/BOOTX64.EFI`: +1,507 B file size (PE `SizeOfImage` unchanged).
  - `build/handler`: 1,792 B -> 2,264 B (+472 B file size, +152 B loaded `.text`) from three newly out-of-line closure symbols (`qfnthunk_6df58aa7`, `compat.handler_569a`, `compat.serve_6418`).

## Proposed scope

1. **Always-on handoff metrics (near-zero runtime cost):** extend `KronaHandoffRecord` in `tools/fork/verify_krona.blood` to record exact file sizes, `.text`/`.rodata`/`.data` sizes, and defined symbol counts for Bor's key artifacts (`build/esp/EFI/BOOT/BOOTX64.EFI`, `build/compat/esp/EFI/BOOT/BOOTX64.EFI`, `build/kernel.o`, `build/job.o`, `build/supervisor`, `build/handler`), plus machine-readable summary output if needed.
2. **Optional baseline diff mode (`--compare-compiler <path>` or `--baseline <json>`):** compare the candidate build on the exact same Bor commit against either a saved baseline metrics file (zero extra compile time) or a second compiler binary such as Bor's current pin, printing per-artifact loaded-byte deltas, `.text` deltas, and added/removed symbols (immediately flagging newly out-of-line `qfnthunk_*` or helper symbols).
3. Keep the default `dev verify krona` run fast (no mandatory second compiler build on every run) while making old-vs-new size and symbol comparisons one flag away during adoption handoffs.

## Start condition

Draft. Starts only on the operator's word.
