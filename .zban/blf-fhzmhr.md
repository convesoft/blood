---
title: Supply memcpy, memset, memmove, memcmp from the compiler on the bare target
status: draft
type: feature
parent: blf-ygax6e
created_at: 2026-12-31T14:39:36Z
---

## Need

Determine whether and how the compiler should supply freestanding `memcpy`, `memset`, `memmove`, and `memcmp` on the bare `x86_64-unknown-none` target instead of requiring the consumer to provide them in C or assembly.

## Observed evidence (2026-12-31)

- Under the resolved v1 choice recorded in `docs/fork/freestanding.mara.md`, the consumer supplies `memcpy`, `memset`, `memmove`, and `memcmp` at external link time (matching `-ffreestanding` and avoiding symbol collisions with Bor's C implementations).
- Bor's new goal is zero C in the kernel image. A naive `memcpy`/`memset` written in Blood may be recognized by LLVM's loop-idiom pass and lowered back into a recursive call to itself.

## Start condition

Draft. Blocked on Bor's audit confirming whether compiler-supplied memory intrinsics are required, and then on the operator's decision.
