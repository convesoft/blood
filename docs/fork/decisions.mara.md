<a id="01MB4E9M0VA08VR6Z5FR18FK3Z"></a>

## Run a daily Blood fork for freestanding x86-64 work while tracking upstream releases cheaply

| Type | Goal |
| --- | --- |
| ID | GOAL-1 |
| Status | Accepted |

This fork adds freestanding x86-64 compiler work and Increment workflow files while staying close to upstream Blood. Every fork change keeps the next upstream release merge small and isolates fork-owned files from upstream paths.

---

<a id="01MB4E9M1DHMAB6N9QKFWNZ9K6"></a>

## Fork rules, tracking, and tooling live in fork-owned paths

| Type | Decision |
| --- | --- |
| ID | ADR-1 |
| Status | Accepted |
| Contributes to | [GOAL-1](#01MB4E9M0VA08VR6Z5FR18FK3Z) |

Fork guidance, commands, tracking, decisions, executable helpers, and fork CI live in FORK.md, dev.toml, tools/fork/, .zban/, .mara/, docs/fork/, and .github/workflows/fork-ci.yml (amended 2026-12-31 for blf-20ajty). AGENTS.md keeps upstream's structure and gets only a single-line pointer replacing its open-work bullet so the file stays within its 8192-byte cap. Upstream skills, workspace.blood, tools/bootstrap-members.txt, and all inherited upstream .github/workflows/*.yml files stay unchanged (and disabled on convesoft/blood).

Non-goals: rewriting AGENTS.md to the Increment template; modifying or enabling inherited upstream workflows on the fork.

Rejected: editing AGENTS.md across multiple sections (conflicts on upstream syncs and breaches the 8192-byte Kaizen cap); writing new shell or Python tooling (violates upstream language invariants).

---

<a id="01MB4E9M2DHA4FF4XDN80C4K7N"></a>

## Track upstream releases on main through reviewed merge pull requests

| Type | Decision |
| --- | --- |
| ID | ADR-2 |
| Status | Accepted |
| Contributes to | [GOAL-1](#01MB4E9M0VA08VR6Z5FR18FK3Z) |

The fork's default integration branch is main on convesoft/blood, starting at tag v0.0.28 (c3b7430d145ebedb7248e0b92a86780d14c8c211). The dev branch remains the untouched upstream mirror, and upstream stays fetch-only. Topic pull requests target convesoft/blood:main only. Stable upstream tags sync through reviewed sync/upstream-v* merge pull requests with checks run against origin/main. No scheduled sync job runs automatically.

Non-goals: a linear fork history; automated upstream syncing; publishing fork releases.

Rejected: rebasing fork commits onto newer tags (recent upstream release tags have diverged, and rebasing rewrites shared main history); working on dev directly (mixes fork commits into the upstream mirror).

---

<a id="01MB4E9M3E8YTF8JN32GFMZ1MV"></a>

## Build and verify the fork with the pinned seed and a scoped Clang 23.1.8 driver in Blood

| Type | Decision |
| --- | --- |
| ID | ADR-3 |
| Status | Accepted |
| Contributes to | [GOAL-1](#01MB4E9M0VA08VR6Z5FR18FK3Z) |
| Justifies | [REQ-FORK-TOOLCHAIN](#01MB4E9M4DQY16D8W5R733FDES) |

A standalone Blood tool in tools/fork/ drives dev.toml tasks. Setup fetches Mara's pinned Blood grammar, fetches the tagged seed pinned in .github/release/seed.json through upstream .github/release/seed.sh, and—when host Clang is broken (23.1.0 to 23.1.6) or BLOOD_FORK_PIN_CLANG=1 is set—downloads and SHA-256-verifies LLVM 23.1.8 Linux x86-64 and extracts only Clang, LLD, llvm-ar, llvm-objcopy, and lib/clang/ under XDG_CACHE_HOME/blood-fork/. Builds and checks pass that Clang 23.1.8 driver through BLOOD_CC instead of host Clang 23.1.5, which triggers the -O2/-O3 loop-vectorization miscompile warning from upstream PR #9336 (note: dev setup still compiles bfork itself with host Clang before resolving 23.1.8). Host /usr/bin/clang and ~/.blood/default stay untouched.

Non-goals: replacing system Clang or changing the machine's default Blood toolchain used by other repositories; adding tools/fork to upstream workspace.blood.

Rejected: using host Clang 23.1.5 for optimized builds (affected by LLVM 23.1.0 to 23.1.6 LoopVectorize miscompile); writing bash wrapper scripts (violates upstream AGENTS.md Blood-only tooling rule).

---

<a id="01MB4E9M4DQY16D8W5R733FDES"></a>

## Select a verified seed and safe Clang driver without mutating host defaults

| Type | Requirement |
| --- | --- |
| ID | REQ-FORK-TOOLCHAIN |
| Status | Accepted |
| Enforcement | Behavioral |
| Contributes to | [GOAL-1](#01MB4E9M0VA08VR6Z5FR18FK3Z) |

The fork runner parses the pinned seed tag and platform SHA-256 from .github/release/seed.json, selects a Clang driver outside the broken upstream 23.1.0 through 23.1.6 range (preferring an explicit valid BLOOD_CC override or the cached scoped Clang 23.1.8 binary, and when BLOOD_FORK_PIN_CLANG=1 requiring the cached Clang 23.1.8 driver over host PATH Clang), extracts only the required Clang/LLD/llvm-ar/llvm-objcopy and lib/clang/ files from the SHA-256-verified archive, rejects broken Clang 23.1.0 through 23.1.6 drivers unless explicitly forced, and writes built compiler and tool binaries only under target/fork/ without changing ~/.blood/default or system toolchains.

---

<a id="01MB692GGW8E88B0BZ8PK5MVK0"></a>

## Run fork checks and freestanding verification on GitHub Actions without enabling upstream workflows

| Type | Requirement |
| --- | --- |
| ID | REQ-FORK-CI |
| Status | Accepted |
| Enforcement | Structural |
| Contributes to | [GOAL-1](#01MB4E9M0VA08VR6Z5FR18FK3Z) |

A single fork-owned GitHub Actions workflow (.github/workflows/fork-ci.yml) runs dev checks and dev verify freestanding on pull requests and on main using read-only permissions (contents: read), zero secrets, actions pinned by full commit SHA, and a SHA-256-verified cached Clang 23.1.8 driver (BLOOD_FORK_PIN_CLANG=1). All inherited upstream workflows remain untouched in git and disabled on convesoft/blood so the fork never publishes a release or deploys a site, and dev verify krona stays excluded because convesoft/bor is private.
