---
title: Report which safety check failed, and where, on the bare target
status: draft
type: feature
parent: blf-ygax6e
created_at: 2026-12-31T14:39:36Z
---

## Need

Report which language safety check failed (such as bounds check, integer overflow, division by zero, `requires`/`ensures`, or `assert`) and where it failed when executing on the bare `x86_64-unknown-none` target.

## Observed evidence and constraints (2026-12-31)

- Wanted before Bor starts moving C kernel code into Blood (`bor-1e66fm`, after Bor's M3 merges).
- Today every failed safety check on `x86_64-unknown-none` lowers to a bare `ud2` thunk with a `ptr null` site and no blame call or per-function `.fn_*` blame table. That was a deliberate v1 choice in `blf-67jj7a` (PR #6, `.zban/archive/blf-67jj7a.md`).
- Must preserve `blf-67jj7a`'s constraints: zero host runtime dependencies, preserved language safety checks and typed `fails { ... }` semantics, and nothing additional loaded into the kernel image unless a design explicitly measures and justifies the size and layout cost.

## Start condition

Draft. Starts only on the operator's word.
