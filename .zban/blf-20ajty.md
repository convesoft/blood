---
title: Run the fork's checks on GitHub
status: in-progress
type: task
priority: high
parent: blf-ygax6e
created_at: 2026-12-31T14:39:36Z
---

## Need

`convesoft/blood` currently has no automatic continuous integration checks on GitHub; local `dev checks` and `dev verify freestanding` are the only enforcement bar. Pull requests and pushes to `main` need automated verification on GitHub without ever enabling inherited upstream workflows, publishing releases, or deploying sites.

## Observed evidence (2026-12-31)

- `gh workflow list -R convesoft/blood --all` showed all 17 inherited upstream workflows registered and `active` (including `Compiler release archives`, `Release a tool`, and `deploy-site`), contradicting the stale statement in `FORK.md` that zero workflows were registered.
- Zero runs (not even skipped runs), zero releases, and zero deployments occurred across PRs #1–#10 even though `ci.yml`, `ratchet-diff.yml`, and `compiler-release.yml` have un-branched `pull_request` triggers matching those PRs. That rules out job-level `github.repository` gates (which still record skipped runs) and matches GitHub's default forked-repository dormancy for inherited workflows while `/actions/permissions` reports `enabled: true`.
- Opening PR #11 (adding `.github/workflows/fork-ci.yml` after all 17 inherited upstream workflows were already manually disabled) immediately registered `Fork CI` (`475761197`) and started read-only run `52984799294` on the `pull_request` event. Whether GitHub unlocked only the newly authored fork workflow or initialized Actions repository-wide cannot be distinguished without experimenting on an active upstream workflow.
- Because `ADR-1` currently keeps `.github/workflows/` untouched, introducing a fork-owned workflow file requires disabling all 17 active upstream workflows first, amending `ADR-1` and `FORK.md` after independent design review, and stopping for explicit operator approval before anything can let workflows run on the fork.

## Scope boundaries

- Run `dev checks` and `dev verify freestanding` on pull requests and `main` (not `dev verify krona`, because `convesoft/bor` is private).
- New fork-owned workflow file only; never edit an upstream workflow file.
- Read-only permissions, no secrets, actions pinned by full commit SHA, and SHA-256-verified cached Clang driver.
- Stop before turning Actions on for the fork or merging while any upstream workflow is active; wait for operator approval.

## Progress

1. **Disabled all 17 inherited upstream workflows on `convesoft/blood`** via `gh workflow disable <id> --repo convesoft/blood` and verified via `gh workflow list -R convesoft/blood --all` that all 17 show `disabled_manually` BEFORE opening PR #11. Zero upstream workflows ran, zero releases exist, and zero deployments exist.
2. **Independent Design Judge (`claude-opus-5-6`):** verdict `Approve with revisions` (R1–R6). All revisions applied:
   - R1: Selective `tar --wildcards` extraction in `tools/fork/bfork.blood` (~664 MB vs 12 GB full archive).
   - R2: Omitted `DEV_BASE` (which `dev` clears without `--changed`); accepted empty diff on `main` pushes while PR runs check the full diff.
   - R3: Configured `TMPDIR=$RUNNER_TEMP` via `$GITHUB_ENV` step instead of invalid job-level `runner` context.
   - R4: Dropped redundant seed cache, pinned `actions/cache/restore` & `actions/cache/save` to `v6.1.0` (`55cc8345863c7cc4c66a329aec7e433d2d1c52a9`), saved right after `dev setup`, keyed on `hashFiles('tools/fork/bfork.blood')`.
   - R5: Added hardened 5-step upstream-sync workflow-safety procedure in `FORK.md` (diff `.github/workflows/` -> disable Actions -> push/merge new workflows while Actions is off -> compare against `gh workflow list --all` and disable every non-`Fork CI` workflow before re-enabling -> re-verify after re-enabling and PR events).
   - R6: Indexed `.github/workflows/fork-ci.yml` in `.mara/config.toml` (bumped Blood grammar pin `0.0.24 -> 0.0.28` so `mara code add blood` works under `@convesoft/mara@0.4.1-rc.6`), added `# @mara enforces REQ-FORK-CI`, amended `ADR-1`, `ADR-3`, `REQ-FORK-TOOLCHAIN`, and added `Draft` `REQ-FORK-CI` (`Enforcement: Structural`).
   - Also added `ClangPinMode { Auto, Pinned }` (`BLOOD_FORK_PIN_CLANG=1`) support + unit tests in `tools/fork/bfork.blood`/`bfork_tests.blood`, `mara code add blood` in `dev.toml` `[setup]`, `env -u GITHUB_PATH dev setup`, `BLOOD_RELEASE_REPO=anomalyco/blood`, and `timeout-minutes: 60`.
3. **Operator approved going live (2026-12-31):** Operator approved `Fork CI` going live and set repository `allowed_actions = selected` (GitHub-owned and Marketplace-verified actions both off, allowing only the 4 exact SHA-pinned action patterns used in `.github/workflows/fork-ci.yml`). Recorded the operator-owned policy in `FORK.md` (including the upstream-sync procedure) and pushing PR #11 for live `Fork CI` verification under `allowed_actions = selected` and independent pushed-head review.
