---
title: Build programs for Bor's native ABI
status: draft
type: feature
priority: deferred
parent: blf-ygax6e
created_at: 2026-12-31T14:39:36Z
---

## Need

Build standalone programs targeting Bor's native userspace ABI (including CLI tools such as `zban` for Bor's self-hosting plan).

## Observed evidence (2026-12-31)

- Bor's self-hosting plan (`bor-tcagd9`) wants `zban` built as a native Bor userspace program.
- Today `x86_64-unknown-none` intentionally excludes Bor ABI v1 and executable linking (`ADR-5`), keeping Krona/Bor policy outside the compiler.
- Large scope that requires its own dedicated architectural design and contract review before any implementation begins.

## Reopen condition

Deferred. Needs its own design and operator authorization before starting.
