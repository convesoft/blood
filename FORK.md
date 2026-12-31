# convesoft/blood fork

This fork is upstream [Blood](https://github.com/anomalyco/blood) pinned to stable release tags (`v0.0.28` at `c3b7430d145ebedb7248e0b92a86780d14c8c211`) plus freestanding x86-64 compiler work and Increment workflow files. [AGENTS.md](AGENTS.md) still applies. Where this file differs, this file wins for fork work. Fork goals, requirements, decisions, and risks live under [docs/fork/index.mara.md](docs/fork/index.mara.md) (`docs/fork/decisions.mara.md` and `docs/fork/freestanding.mara.md`).

## Keep the fork delta small

- Put fork-only workflow, tracking, and helper files in fork-owned paths: `FORK.md`, `dev.toml`, `tools/fork/`, `.zban/`, `.mara/`, `docs/fork/`, and `.github/workflows/fork-ci.yml`.
- Keep `AGENTS.md` at or below its 8192-byte Kaizen cap (`tools/docs-budget.tsv`). It carries only the single-line `FORK.md` pointer replacing upstream's open-work bullet.
- Leave upstream `skills/`, `workspace.blood`, `tools/bootstrap-members.txt`, and all inherited upstream `.github/workflows/*.yml` files unchanged.
- Write new executable repo tooling in Blood under `tools/fork/`, never as new `.sh` or `.py` scripts.

## Remotes, branches, and GitHub safety

- `origin` is `convesoft/blood`. Its default integration branch is `main`, started at exact tag `v0.0.28` (`c3b7430d145ebedb7248e0b92a86780d14c8c211`).
- `dev` is the untouched upstream mirror. Never commit fork work to `dev`.
- `upstream` (`anomalyco/blood`) is fetch-only (`git remote set-url --push upstream DISABLED`). Never open a pull request, issue, or comment on `anomalyco/blood`, never push to it, never publish releases, and never enable upstream automation.
- A fresh clone with both remotes can default `gh` to `upstream`. Run `gh repo set-default convesoft/blood` once per clone, verify `gh repo set-default --view` prints `convesoft/blood` before any GitHub write, and pass `--repo convesoft/blood` to `gh` write commands.
- When using T3 Code PR tools, pass `repository: "convesoft/blood"` explicitly. Never call `pull_request_create` if `pull_request_list` returns `anomalyco/blood` pull requests; create the pull request with `gh pr create --repo convesoft/blood --base main` and link it with `link_pull_request`.

## Toolchain prerequisites

- The bootstrap seed is pinned in [.github/release/seed.json](.github/release/seed.json) (`v0.0.27` bootstraps `v0.0.28`). `dev setup` fetches and SHA-256-verifies it via `.github/release/seed.sh` into `target/fork/seed/`. `tools/fork/bfork` verifies the seed binary version against `.github/release/seed.json` before running commands. Never change `~/.blood/default`.
- `dev doctor` checks that `clang` is present on `PATH` so `dev setup` can build `target/fork/bfork` (`--dev`, using host `clang`); `tools/fork/bfork` validates the Clang version banner. Upstream Clang `23.1.0` through `23.1.6` has a known `-O2`/`-O3` loop-vectorization miscompile (`anomalyco/blood#9336`). By default, if `PATH` Clang is safe (such as `23.1.8`), `bfork` uses it directly; if host Clang falls in `23.1.0` through `23.1.6` or `BLOOD_FORK_PIN_CLANG=1` is set (as in GitHub CI), `dev setup` downloads and SHA-256-verifies LLVM `23.1.8` Linux x86-64, extracts only Clang/LLD/`llvm-ar`/`llvm-objcopy` and `lib/clang/` under `$XDG_CACHE_HOME/blood-fork/llvm-23.1.8` (serialized via a sibling lock and atomic `mv -T`), and passes it through `BLOOD_CC` without changing `/usr/bin/clang`. Explicit `BLOOD_CC` overrides are validated and fail fast without touching the shared cache.

## Commands

[dev.toml](dev.toml) declares these commands, and `dev list` prints them. Run `dev setup` once in each fresh worktree. `dev doctor` checks host prerequisites. All heavy commands queue through `dev` per `~/.config/dev/config.toml`.

| Command | Tools and environment | Duration | Tests run | Report format and path |
| --- | --- | --- | --- | --- |
| `dev setup` | `mara`, `bash`, `curl`, `jq`, `tar`, `zstd`. Fetches Mara's pinned Blood grammar, fetches the verified `v0.0.27` seed into `target/fork/seed/`, builds `target/fork/bfork` and `target/fork/blood-dev`, caches scoped Clang `23.1.8` (when host Clang is broken or `BLOOD_FORK_PIN_CLANG=1`), and stages the workspace store | 16 s warm (add about 25 s on first LLVM 23.1.8 download) | None | Console |
| `dev build` | Verified seed and scoped Clang `23.1.8`. Builds `blood.drive.main` (`--dev`) to `target/fork/blood` (stamping `.provenance`) and compiles and runs a disposable smoke package | 1 min 42 s cold, 3 s warm | Smoke package (`smoke.main`) | Console |
| `dev build --variant release` | Same as `dev build`, optimized release build to `target/fork/blood-release` | 4 min 13 s cold | Smoke package (`smoke.main`) | Console |
| `dev test` | Verified seed and safe Clang `23.1.8`. Runs `tools/fork/` tests plus targeted toolchain and doc-gate tests | 7 s cold, under 2 s warm | Fork + 62 upstream cases (1 Windows-only skipped) | Console |
| `dev check` | Verified seed, `target/fork/blood-dev`, and safe Clang `23.1.8`. Runs `blood check`/`lint` on `tools/fork/`, `blood-dev kaizen --strict`, `blood-dev ci ratchet-diff --base origin/main --ratchet lint --scope std --scope compiler --include-advice`, `blood check` on all changed workspace `.blood` files, and `blood lint` on changed `pkg/`/`apps/` `.blood` files | 2 s to 3 s | None | Console |
| `dev check --variant assumptions` | `zban check` and `mara project validate` | Under 1 s | None | Console |
| `dev checks` | `check`, `check --variant assumptions`, and `test` (ordered after `check` to avoid Blood store contention) | 4 s warm | Fork + 62 upstream cases (1 Windows-only skipped) | Console |
| `dev verify freestanding` | Built `target/fork/blood`, Clang `23.1.8`, `ld`, `nm`, `objdump`, `readelf`, `addr2line`. Runs the 6-group freestanding `x86_64-unknown-none` reference suite and negative controls | ~4 min | 6 freestanding fixture groups | Console |
| `dev verify krona` | Built `target/fork/blood` (+ `.provenance`) and explicit `BLOOD_BOR_DIR` / `--bor <path>`. Runs Krona host checks, EFI/compat builds, symbol & red-zone audits, and `make check-boot` in a disposable Bor clone (`dev verify krona-release` for `--release`) | ~3 min | Bor host tests + `make check-boot` + audits | Console |

Run one test file with `dev test -- <path>`, for example `dev test -- tools/fork/bfork_tests.blood` or `dev test -- compiler/drive_core/toolchain/link_toolchain_tests.blood`.

## Verification

- Upstream `.github/workflows/` mixes jobs gated to `anomalyco/blood` with ungated jobs (including in `windows.yml`, `bench-receipts.yml`, `deploy-site.yml`, `compiler-release.yml`, and standalone test and release workflows). All 17 inherited upstream workflows were registered on `convesoft/blood` (`2026-12-30T23:01:53+01:00`) and produced zero runs—not even skipped runs—across PRs #1–#10, even though `ci.yml`, `ratchet-diff.yml`, and `compiler-release.yml` declare `pull_request` triggers without a branch filter matching those PRs. That rules out job-level `github.repository` gates (which still create skipped runs) and matches GitHub's default forked-repository dormancy for inherited workflows while `/actions/permissions` reports `enabled: true`. However, adding a new fork-owned workflow in PR #11 (`.github/workflows/fork-ci.yml`, after all 17 inherited upstream workflows were manually disabled) immediately registered `Fork CI` and started run `52984799294` on the `pull_request` event. Whether GitHub unlocked only the newly authored fork workflow or initialized Actions repository-wide cannot be distinguished without experimenting on an active upstream workflow (which this fork never does). All 17 inherited upstream workflows are `disabled_manually` (verified via `gh workflow list -R convesoft/blood --all`). Never edit or re-enable inherited upstream workflows on the fork.
- Fork CI lives solely in `.github/workflows/fork-ci.yml`, which runs `dev checks` and `dev verify freestanding` with read-only permissions, zero secrets, actions pinned by full commit SHA, and a SHA-256-verified cached Clang `23.1.8` driver (`dev verify krona` stays local because `convesoft/bor` is private).
- **Repository allowed-actions policy (operator-owned):** `convesoft/blood` restricts Actions to `selected` with GitHub-owned and Marketplace-verified actions both disabled, allowing only these exact four SHA-pinned patterns:
  - `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`
  - `actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce`
  - `actions/cache/restore@55cc8345863c7cc4c66a329aec7e433d2d1c52a9`
  - `actions/cache/save@55cc8345863c7cc4c66a329aec7e433d2d1c52a9`
  The operator owns this repository setting; any change to a `uses:` line in `.github/workflows/fork-ci.yml` requires the operator to update the allowlist first before the change can run.
- **Upstream sync workflow-safety procedure** (because newly added or renamed upstream workflow files can register and fire immediately on a `pull_request` or push event, and may not appear in `gh workflow list` while Actions is disabled):
  1. Diff incoming `.github/workflows/` files against `origin/main` (`git diff --name-status origin/main..<upstream-tag> -- .github/workflows/`) to list every added, renamed, or modified upstream workflow file.
  2. Turn GitHub Actions **off** for `convesoft/blood` before pushing the `sync/upstream-v*` branch, opening the sync PR, or updating the `dev` mirror.
  3. Push the sync, run local `dev checks` and `dev build`, and if any upstream workflow file was added or renamed, merge the sync PR to `main` while Actions remains **off** so the new file lands on the default branch without firing on the PR event.
  4. Compare `gh workflow list -R convesoft/blood --all` against the full `.github/workflows/` directory and disable every workflow other than `Fork CI` (`gh workflow disable <id> --repo convesoft/blood`). Do **not** turn Actions back on while any added or renamed upstream workflow file is missing from the disabled list (if GitHub will not register it while Actions is off, keep Actions off and escalate to the operator).
  5. Once every upstream workflow is confirmed `disabled_manually`, turn Actions back on (preserving the operator-owned `selected` allowed-actions allowlist above; never widen it or change it without operator approval) and immediately re-verify `gh workflow list -R convesoft/blood --all` (and re-verify after opening and after merging any sync PR) to confirm `Fork CI` is the sole `active` workflow.
- Local `dev checks` and `dev build` remain required before hand-in; record their exact commands and results in each pull request.
- Before handing in a change to code, requirements, or checks, apply Increment's `govern-verification` (`change` scope) against `origin/main` and inspect `mara query view enforcement-map`.
- For compiler changes, also run the reaching tests (`blood test --list <symbol>`) and upstream's outside judges described in [AGENTS.md](AGENTS.md).

## Work and intent tracking

- **Issues (`zban`):** prefix is `blf` in `.zban/`. Claim or open an issue for non-trivial changes, append proof commands, verdicts, ruled-out approaches, and touched Mara IDs before closing (`--status done`), commit `.zban/` updates with the change, and file follow-ups with `--discovered-from`.
- **Intent and enforcement (`.mara/`):** lean Mara covers fork-owned behavior only, with documents in `docs/fork/*.mara.md` and code indexing scoped to `tools/fork/**/*.blood` and `.github/workflows/fork-ci.yml`. Per `ADR-6`, freestanding compiler contracts are verified through fork-owned checks under `tools/fork/` rather than placing `@mara` markers inside upstream `compiler/` files.
  - Ground before editing fork paths: `mara query view file-grounding --input path=<repo-relative-path>` or `mara query view grounding --id <ID>`, then `mara get <ID>`.
  - Lock new or changed `GOAL`, `REQ`, and `ADR` items before writing production code (`Draft` until checks pass, then `Accepted`).
  - Tag fork code and checks with `@mara implements`, `@mara enforces`, or `@mara verifies`. Never strip `@mara` markers.
  - Validate with `dev check --variant assumptions` before committing.

## Git, upstream sync, review, and hand-in

- Work on a topic branch in a dedicated worktree cut from `origin/main`.
- Commit style: Conventional Commits (`feat(scope): ...`, `fix(scope): ...`, `chore(fork): ...`). Never force-push `main` or shared branches.
- Upstream release syncs: recent upstream release tags have diverged. Sync a new stable tag onto `main` through a reviewed `sync/upstream-v*` merge pull request (`--merge`, never rebase), running `dev checks` against `origin/main`. No scheduled sync job runs automatically.
- Default hand-in: open a pull request on `convesoft/blood` against `main`, ready for review, listing `dev checks` output, `dev build` output when compiler inputs changed, and the review verdict.
- Review: every pushed pull request head gets an independent review before merge. Exempt: `.zban/`-only changes that neither add nor rescope an issue. Sensitive paths requiring `thermo-nuclear-review`: `dev.toml`, `tools/fork/`, `.github/`, `compiler/codegen/`, `compiler/llvm/`, `compiler/emit/`, `compiler/drive_core/toolchain/`, `compiler/drive_core/target.blood`, and `compiler/link/`.
- Merging: once required local checks and independent review pass with no open findings, the lead agent squash-merges topic pull requests (and merge-commits `sync/upstream-v*` pull requests) into `convesoft/blood:main` and removes the worktree. Never publish releases.
- Temporary files: never hardcode `/tmp`. Use disk-backed `$TMPDIR` (else `mkdir -p -m 700 "$HOME/.tmp"` and export `TMPDIR="$HOME/.tmp"`), create scratch directories with `mktemp -d "$TMPDIR/agent.XXXXXXXX"`, prefer `$XDG_RUNTIME_DIR` for Unix sockets, and delete your own temporary files when finished.

## Delegation

Delegation inherits global `AGENTS.md` with two overrides:

| Child | Provider and model | Reasoning level |
| --- | --- | --- |
| Fast worker | OpenCode `opencode-go/deepseek-v4.1-flash` | `high` (`low` for mechanical edits only, never `max`) |
| Explorer (read-only) | Antigravity `gemini-helium` | `low` |
