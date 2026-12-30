---
title: Add dev verify krona downstream kernel verification check
status: todo
type: task
parent: blf-ze54ar
created_at: 2026-12-30T21:39:09Z
---

Goal: add a real dev verify krona variant in dev.toml after the freestanding x86-64 target and Bor's bor-4j836e instruction check are ready. No placeholder success command before then.

Scope:
- Rebuild and boot Krona in a disposable checkout against the candidate fork compiler binary without modifying Bor's pinned toolchain or tracked files.
- Verify Krona's kernel object instruction audit (bor-4j836e), zero host-runtime symbol leakage, and Krona's boot and guest checks pass with the candidate compiler.
- Keep Bor's own compiler version upgrade (bor-g6ax28) as a separate downstream change in convesoft/bor.
