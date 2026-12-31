---
title: Report and limit stack frame size at build time
status: draft
type: feature
parent: blf-ygax6e
created_at: 2026-12-31T14:39:36Z
---

## Need

Provide a per-function stack frame size report at build time and a configurable stack-frame limit that fails the build when exceeded on freestanding targets.

## Observed evidence (2026-12-31)

- Bor's `krona.enter` currently has a 35,496-byte stack frame, while kernel stacks are small and cannot rely on dynamic guard-page growth or inline stack probes (`probe-stack` is intentionally omitted on `x86_64-unknown-none` per `blf-4v90gy`).
- Today the bare target preserves LLVM's `warn-stack-size` attribute, which does not produce an actionable per-function report or a hard build-failing limit.
- Wanted before Bor starts moving C kernel code into Blood (`bor-1e66fm`, after Bor's M3 merges).

## Start condition

Draft. Starts only on the operator's word.
