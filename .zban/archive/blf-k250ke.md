---
title: "set-up-project-commands: set up convesoft/blood fork for daily Increment development"
status: done
type: task
priority: high
created_at: 2026-12-30T21:39:09Z
closed_at: 2026-12-30T21:51:02Z
---

Goal: set up convesoft/blood at tag v0.0.28 (c3b7430d145ebedb7248e0b92a86780d14c8c211) for daily Increment development, proving the unchanged compiler builds with the pinned v0.0.27 seed and a scoped Clang 23.1.8 driver.

Scope:
- Pin convesoft/blood:main at v0.0.28 as default branch, preserve dev as upstream mirror, make upstream fetch-only, and default gh to convesoft/blood.
- Add FORK.md, a one-line AGENTS.md link within the 8192-byte cap, dev.toml, pure-Blood tools/fork/, .zban/ (prefix blf), and lean .mara/ (docs/fork/).
- Verify setup, unchanged compiler build and smoke test, targeted tests, upstream checks (Kaizen strict and lint ratchet-diff), zban check, and Mara validation.
- Track the next x86-64 freestanding target epic and future dev verify freestanding and dev verify krona checks.

Mara IDs: GOAL-1, ADR-1, ADR-2, ADR-3, REQ-FORK-TOOLCHAIN.

## Summary of Changes

Set up convesoft/blood at exact tag v0.0.28 (c3b7430d145ebedb7248e0b92a86780d14c8c211) for daily Increment development. Created origin/main at v0.0.28 and set it as the fork default branch while leaving dev untouched at 953f6507e537b7ca33e8521eb24cf376b18eac4e, guarded upstream as fetch-only (DISABLED), and defaulted gh to convesoft/blood.

Added FORK.md, a single-line pointer in AGENTS.md (8,187 bytes, within the 8,192-byte cap), dev.toml, pure-Blood fork runner tools/fork/{package.blood,bfork.blood,bfork_tests.blood}, .zban/ (prefix blf), and lean .mara/ with docs/fork/decisions.mara.md (GOAL-1, ADR-1..ADR-3, REQ-FORK-TOOLCHAIN). Filed next freestanding x86-64 epic blf-ze54ar with follow-up tasks blf-3ra6pj (dev verify freestanding) and blf-n3nk5x (dev verify krona).

Proof:
- dev doctor: exit 0 (dev.toml valid, all [doctor] programs present).
- dev setup: exit 0 (16 s; v0.0.27 seed SHA-256 OK, target/fork/bfork and target/fork/blood-dev built, scoped Clang 23.1.8 selected under XDG_CACHE_HOME/blood-fork/llvm-23.1.8, workspace store staged).
- dev build: exit 0 (1m 42s cold / 3.2s warm; built blood 0.0.28 store vintage #b6a0044a; smoke package compiled and printed ok).
- dev build --variant release: exit 0 (4m 13s; built blood 0.0.28 #2aed2e7c with zero Clang warnings; smoke package compiled and printed ok).
- dev test: exit 0 (7.5s; 8/8 tools/fork tests + 62/62 upstream tests, 1 Windows-only skipped).
- dev test -- tools/fork/bfork_tests.blood: exit 0 (0.1s; 8/8 passed).
- dev test -- compiler/drive_core/toolchain/link_toolchain_tests.blood: exit 0 (1.2s; 50/50 passed, 1 Windows-only skipped).
- dev check: exit 0 (2.4s; tools/fork check + 0 lint findings, all 24 blood-dev kaizen --strict checks OK vs origin/main, blood-dev ci ratchet-diff --base origin/main --ratchet lint clean).
- dev check --variant assumptions: exit 0 (0.04s; zban check No problems found, mara project validate 0 errors).
- dev checks: exit 0 (3.5s warm; check, check --variant assumptions, and test --variant after-check all passed).
- Negative control: BLOOD_CC=/usr/bin/clang (Clang 23.1.5) rejected with explicit diagnostic; ~/.blood/default remained toolchains/v0.0.25.

Ruled out:
- Using host Clang 23.1.5 directly (affected by LLVM 23.1.0..=23.1.6 -O2/-O3 LoopVectorize miscompile, PR #9336).
- Extracting LLVM-23.1.8-Linux-X64.tar.zst with default tar --zstd (fails on 1 GiB zstd window; fixed with tar -I 'zstd --long=31').
- Symlinking std/ into the smoke test workspace (Blood refuses symlinked workspace member directories; fixed by copying std/) or pointing 0.0.28 at 0.0.27's seed/std-store (sysroot manifest format mismatch).
- Adding bash/python wrapper scripts (upstream AGENTS.md requires Blood-only new repo tooling).

Mara IDs: GOAL-1, ADR-1, ADR-2, ADR-3, REQ-FORK-TOOLCHAIN.
