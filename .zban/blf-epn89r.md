---
title: Make the compiler binary identical on every machine
status: draft
type: task
priority: deferred
parent: blf-ygax6e
created_at: 2026-12-31T14:39:36Z
---

## Need

Produce byte-identical `blood` compiler binaries across different build hosts so downstream consumers can verify compiler provenance directly by comparing binary SHA-256 digests across machines.

## Observed evidence (2026-12-31)

- During Bor's independent evaluation of `convesoft/blood` commit `cb76341e19fdc5838feacf61462a41c4ae124293`, Bor found that the built `blood` binary differs per host because the host linker embeds host-specific C runtime startup files (`crt*.o`).
- Bor PR #106 solved its downstream provenance need another way: the installer builds the evaluated Bor commit with the newly built compiler and compares both generated kernel static libraries (`krona.a` and `compat.a`) byte for byte.

## Reopen condition

Deferred. Reopen only if byte-for-byte comparison of the generated kernel static libraries stops being sufficient for downstream verification.
