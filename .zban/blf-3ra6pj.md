---
title: Add dev verify freestanding reference check for x86-64 freestanding codegen
status: todo
type: task
priority: high
parent: blf-ze54ar
created_at: 2026-12-30T21:39:09Z
---

Goal: add a real dev verify freestanding variant in dev.toml once the freestanding x86-64 target exists. No placeholder success command before the target lands.

Scope:
- Compile freestanding x86-64 test fixtures including the four checked-transfer callbacks from Bor's experiments/blood/README.md (slice_trap, slice_local, loop_trap, loop_local).
- Link each callback with declared services alone using section garbage collection and fail on any undefined host runtime or trap helper symbol (such as __blood_trap_bounds_check, __blood_trap_integer_overflow, or dprintf).
- Inspect generated objects with objdump to fail on unexpected %xmm, %ymm, %zmm, %fs:, %gs:, or red-zone stack accesses.
- Include hosted behavioral equivalence checks and failing negative controls proving the check catches regressions.
- Record contracts in docs/fork/ and link them with @mara verifies.
