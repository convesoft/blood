---
title: Post-v1 freestanding x86-64 fork hardening and CI backlog
status: todo
type: epic
created_at: 2026-12-31T14:39:13Z
---

## Context and need

Following Bor's independent GO evaluation of `convesoft/blood` commit `cb76341e19fdc5838feacf61462a41c4ae124293` (zero compiler defects) and Bor PR #106, this epic tracks the post-v1 fork CI and freestanding `x86_64-unknown-none` follow-up backlog decided by the operator on 2026-12-31.

Only Issue 1 (running the fork's checks on GitHub) is `todo` and ready to start now. The remaining items are `draft` (or `draft` + `deferred`) stating the need and observed evidence without committing to designs before the operator's word or prerequisite audits.

## Non-goals (recorded 2026-12-31 in `docs/fork/freestanding.mara.md`)

- Inline assembly
- A firmware calling convention
- Interrupt or naked functions
- A second processor target

Reason: each grows the fork delta and makes Bor's return to official Blood harder, and Bor's no-C plan uses a small assembly file instead. Upstream naming drift remains tracked under `RISK-UPSTREAM-TARGET-DRIFT` (no separate issue needed).
