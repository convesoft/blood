---
title: Run the fork's checks on GitHub
status: todo
type: task
priority: high
parent: blf-ygax6e
created_at: 2026-12-31T14:39:36Z
---

## Need

`convesoft/blood` currently has no automatic continuous integration checks on GitHub; local `dev checks` and `dev verify freestanding` are the only enforcement bar. Pull requests and pushes to `main` need automated verification on GitHub without ever enabling inherited upstream workflows, publishing releases, or deploying sites.

## Observed evidence (2026-12-31)

- `gh workflow list -R convesoft/blood --all` showed all 17 inherited upstream workflows registered and `active` (including `Compiler release archives`, `Release a tool`, and `deploy-site`), contradicting the stale statement in `FORK.md` that zero workflows were registered.
- Zero runs, zero releases, and zero deployments have occurred across PRs #1–#9 because GitHub holds workflows dormant on forked repositories (`fork: true`) until Actions are explicitly enabled on the fork, even while `/actions/permissions` reports `enabled: true` and `/actions/workflows` lists them as `active`.
- Because `ADR-1` currently keeps `.github/workflows/` untouched, introducing a fork-owned workflow file requires disabling all 17 active upstream workflows first, amending `ADR-1` and `FORK.md` after independent design review, and stopping for explicit operator approval before anything can let workflows run on the fork.

## Scope boundaries

- Run `dev checks` and `dev verify freestanding` on pull requests and `main` (not `dev verify krona`, because `convesoft/bor` is private).
- New fork-owned workflow file only; never edit an upstream workflow file.
- Read-only permissions, no secrets, actions pinned by full commit SHA, and SHA-256-verified cached Clang driver.
- Stop before turning Actions on for the fork or merging while any upstream workflow is active; wait for operator approval.
