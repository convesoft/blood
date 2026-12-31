---
title: Heap allocator hook for the bare target
status: draft
type: feature
priority: deferred
parent: blf-ygax6e
created_at: 2026-12-31T14:39:36Z
---

## Need

Provide an explicit, consumer-supplied heap allocator hook on the bare `x86_64-unknown-none` target so allocating standard types can opt in without pulling in a host allocator.

## Observed evidence (2026-12-31)

- Deferred in `docs/fork/freestanding.mara.md` (`ADR-5` and resolved v1 choices) until a concrete kernel workload requires dynamic allocation.
- Today the non-allocating freestanding subset stays default and unprovided heap allocation fails closed at compile time.
- No request from Bor yet.

## Reopen condition

Deferred. Reopen only when a concrete kernel workload requires dynamic heap allocation and the operator authorizes design work.
