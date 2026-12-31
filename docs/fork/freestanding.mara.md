# Freestanding x86-64 kernel support

This page defines the product goal, observable requirements, accepted scope boundaries, and operational risks for first-class `x86_64-unknown-none` support in `convesoft/blood`.

## Reading this page

- **Permanent contracts** live in the `REQ-FREESTANDING-*` items below. Every new requirement stays `Draft` until its compiler capability and automated verification exist.
- **Accepted architectural boundaries** live in `ADR-4` through `ADR-6`. Each decision records only choices backed by existing upstream, compiler, or Bor/Krona evidence.
- **Resolved v1 implementation choices** (delivered across `blf-907xeq`, `blf-f6t6ky`, `blf-4v90gy`, `blf-67jj7a`, and `blf-z43cfs`):
  - **Runtime unit:** dedicated 64-bit `compiler/llvm/runtime/bare.blood` emitter (zero libc/POSIX/pthread declarations, zero TLS, zero `@llvm.global_ctors`, zero heap allocator; leaves 32-bit `freestanding.blood` untouched).
  - **Traps and blame (`blf-67jj7a`, extended by `blf-481wsy`):** named zero-dependency `@__blood_trap_*` thunks lowering to `call void @llvm.trap(); unreachable` (`ud2`) with `ptr null` site, omitting `@__blood_blame` calls and per-function `.fn_*` blame tables on bare targets while preserving all language safety checks and typed `fails { ... }`. `blf-481wsy` keeps the blame-omission choice from `blf-67jj7a` and adds `nomerge` on bare trap sites (`attributes #1`, bare `signal_safe` `@llvm.trap() #1`, and bare raw-parts/`volatile_zero_slice` traps), bare closure-thunk `noinline` tail calls, and zero-`.eh_frame` non-ALLOC DWARF under `--symbols` (`.debug_abbrev`, `.debug_frame`, `.debug_info`, `.debug_line`, `.debug_loc`, `.debug_ranges`, `.debug_str`). Comparing `--symbols` against non-`--symbols` on `9b5bb20b9` adds 0 loaded bytes and 0 file bytes to `BOOTX64.EFI`; comparing `9b5bb20b9` against the previous Bor pin `cb76341e1` (both without `--symbols`) adds +995 B file size to `BOOTX64.EFI` (on Bor `d3fe0cf`, 119 separate `nomerge` trap sites; PE `SizeOfImage` unchanged), +1,507 B file size to the compatibility image, and +472 B file size (+152 B loaded `.text`) to `build/handler` (from `qfnthunk_` `noinline`, while `build/supervisor` stays byte-identical). Consumers using `--symbols` must pair `addr2line` against the exact binary built with `--symbols`, and linker scripts with `--orphan-handling=error` must handle or discard those seven `.debug_*` sections. Trap-kind naming inside `@c_fn(..., signal_safe: true)` bodies is avoidable downstream via `@export` or thin wrappers and is not planned.
  - **Relocation, code model, and stack probes:** `-fPIC` default on bare ELF (both Blood objects and `Ffi.none` C sources, matching Krona UEFI relocation) with `-fno-pic`/`-fno-pie`/`-mcmodel=small`/`-mcmodel=kernel` allowed in `Ffi.none.c_flags`; `"probe-stack"="inline-asm"` omitted while keeping compile-time `"warn-stack-size"`.
  - **Memory intrinsics (`memcpy`, `memset`, `memmove`, `memcmp`):** standard `-ffreestanding` external-linker contract supplied by the consumer kernel (avoiding symbol collisions with kernel implementations such as Bor's `boot/efi.c`).
  - **Callback entry points and single objects:** bare-only staticlib rooting of `@c_fn(..., signal_safe: true)` callbacks (retaining `hidden` / `STB_GLOBAL` linkage for `ld -r --gc-sections -u <sym>` and `ld -static --gc-sections --no-undefined`) and hook-free freestanding C11 `--emit-header`; `--emit staticlib` covers both partial and final links without adding `--emit obj`.
  - **Floating-point and SIMD:** `x86_64-unknown-none` enforces `-mgeneral-regs-only` (`-x87,-mmx,-sse`) even after `BLOOD_CPU` overrides across Blood and C sources; explicit `f32`/`f64` lowers to GPR-only soft-float libcalls (`__adddf3`) with zero x87/SSE registers.
  - **Heap allocator:** deferred until a concrete kernel workload requires one; non-allocating freestanding subset stays default and unprovided heap allocation fails closed.

## Cross-project alignment with `convesoft/bor`

Bor's official Blood `0.0.28` migration merged in [convesoft/bor#96](https://github.com/convesoft/bor/pull/96) (commit `28416861898975f032fc12dd93914f7d148952e4`, closing [convesoft/bor/.zban/archive/bor-8ta7cw.md](https://github.com/convesoft/bor/blob/main/.zban/archive/bor-8ta7cw.md)) with zero `.blood` source edits, after Bor's instruction audit merged in [convesoft/bor#95](https://github.com/convesoft/bor/pull/95) ([convesoft/bor/.zban/archive/bor-4j836e.md](https://github.com/convesoft/bor/blob/main/.zban/archive/bor-4j836e.md)). Because Bor now pins `0.0.28`, `convesoft/blood`'s `v0.0.28` base shares Bor's language and standard-library baseline.

Native Mara relations and `zban` dependencies stay project-local in each repository. The table below records the explicit cross-project references between `convesoft/blood` contracts and `convesoft/bor` items in [product.mara.md](https://github.com/convesoft/bor/blob/main/docs/product.mara.md), [boot.mara.md](https://github.com/convesoft/bor/blob/main/docs/boot.mara.md), and [native.mara.md](https://github.com/convesoft/bor/blob/main/docs/native.mara.md).

| `convesoft/blood` item | `convesoft/bor` item(s) | Boundary and alignment |
| --- | --- | --- |
| `GOAL-2` | `GOAL-KRONA`, `GOAL-BLOOD` (`Draft`), `ADR-HANDOFF`, `ADR-NATIVE-BLOOD` | `GOAL-2` delivers generic freestanding x86-64 compilation. Completing and verifying the full `GOAL-2` capability (`blf-3ra6pj` and `blf-n3nk5x`) is what enables revisiting Bor's `ADR-HANDOFF` and `ADR-NATIVE-BLOOD` (noting `ADR-NATIVE-BLOOD` also tracks upstream availability), while `GOAL-KRONA` and `GOAL-BLOOD` consume and validate it in Krona. |
| `REQ-FREESTANDING-TARGET` | `ADR-HANDOFF`, `ADR-NATIVE-BLOOD` | Supplies the prerequisite target identity (`x86_64-unknown-none`) needed by later freestanding increments; alone it does not satisfy `ADR-HANDOFF` or `ADR-NATIVE-BLOOD` because hosted runtime removal, kernel-safe codegen, traps, and external-linker verification land in subsequent increments. |
| `REQ-FREESTANDING-NO-HOST-RT` | `RISK-HOST`, `REQ-NATIVE-EXEC` | Removes the compiler-side root cause of host runtime symbol leakage (`RISK-HOST`) and supports standalone Blood executables without Linux loaders or syscalls (`REQ-NATIVE-EXEC`). |
| `REQ-FREESTANDING-ISA-ABI` | `REQ-KERNEL-INSNS`, `RISK-HOST` | Enforces kernel-safe x86-64 code generation by default (removing Bor's `BLOOD_CPU=-mgeneral-regs-only` workaround) and adds red-zone protection (`RISK-REDZONE-AUDIT-GAP`). |
| `REQ-FREESTANDING-TRAPS` | `RISK-HOST`, `ADR-BLOOD` (`Draft`) | Resolves the checked-slice and overflow trap hazard in `RISK-HOST` so kernel policy can move to Blood (`ADR-BLOOD`) without disabling checks or hoisting locals manually. |
| `REQ-FREESTANDING-LINK-ABI` | `ADR-NO-LIBEFI`, `ADR-NATIVE-BLOOD`, `REQ-NATIVE-EXEC` | Defines external-linker ELF64 staticlib `--gc-sections --no-undefined`, `@export` and `@c_fn` entry points, SysV64 C ABI, and the freestanding `memcpy` and `memset` contract paired with `ADR-NO-LIBEFI`. |
| `ADR-5` | `REQ-BOOT`, `REQ-CONSOLE`, `ADR-HANDOFF`, `ADR-NO-LIBEFI`, `REQ-NATIVE-*`, `ADR-NATIVE-JOB` | Keeps UEFI handoff, COM1 serial, Bor ABI v1, supervisor policy, and fixed memory layouts inside `convesoft/bor`. |
| `RISK-REDZONE-AUDIT-GAP` | `REQ-KERNEL-INSNS` | Records that Bor's `REQ-KERNEL-INSNS` (`tools/insn_check.py`) does not inspect negative `%rsp` red-zone accesses, so `dev verify freestanding` (`blf-3ra6pj`) checks red-zone discipline directly. |

### Downstream verification and adoption handoff

Every `dev verify krona` run (`blf-n3nk5x`) and downstream adoption handoff records a reproducible verification bundle:

1. **Compiler provenance:** exact `convesoft/blood` commit SHA, build variant (`--dev` or `--release`), built binary path (`target/fork/blood` or `target/fork/blood-release`), binary SHA-256, `blood --version` output, and scoped Clang version (`23.1.8`). `dev verify krona` isolates compiler resolution in the disposable checkout and includes a negative control proving fallback to ambient `~/.blood/default` cannot pass.
2. **Pinned Bor revision:** exact `convesoft/bor` commit SHA tested (current baseline `28416861898975f032fc12dd93914f7d148952e4` from [convesoft/bor#96](https://github.com/convesoft/bor/pull/96)).
3. **Target configuration:** exact `--target x86_64-unknown-none` and `--emit staticlib` flags, confirmation that `BLOOD_CPU=-mgeneral-regs-only` is omitted, and any minimal disposable-checkout Makefile override needed before Bor adopts the target.
4. **Verification evidence:** exact commands and verdicts for Bor host tests, `blood lint`, `tools/test_insn_check.py`, link-time `tools/insn_check.py` audits (`build/kernel.o`, `build/job.o`, userspace executables, `--linked %/krona.so`), linked vs archive undefined-symbol checks, and Krona's QEMU guest suite (`dev verify boot` and `dev checks`).
5. **Reproducibility and adoption boundary:** every check runs in a fresh `$TMPDIR` copy without mutating the source `convesoft/bor` checkout or `~/.blood/default`. Updating Bor's tracked `workspace.blood`, `Makefile`, CI pin, and Mara items happens in a separate reviewed increment in `convesoft/bor` (under [convesoft/bor/.zban/bor-g6ax28.md](https://github.com/convesoft/bor/blob/main/.zban/bor-g6ax28.md)).

### Compiler limitation feedback process

When Krona development in `convesoft/bor` hits a compiler limitation or freestanding regression, follow four steps:

1. **Minimize:** reduce the failure to a small standalone Blood reproducer with no UEFI, QEMU, or Bor ABI dependencies (following [convesoft/bor/experiments/blood/README.md](https://github.com/convesoft/bor/blob/main/experiments/blood/README.md)). Record the originating `bor-*` issue, Bor commit SHA, and compiler SHA or version.
2. **Classify and track:** open a `blf-*` issue in `convesoft/blood` with a repository-qualified Markdown link to the Bor issue while keeping native `zban` relations project-local. Confirm the fix belongs to generic `x86_64-unknown-none` behavior rather than Krona-specific policy (`ADR-5`).
3. **Fix and guard:** implement the fix in `convesoft/blood`, add a compiler regression test, and extend `dev verify freestanding` (`blf-3ra6pj`) with a positive check and failing negative control when a freestanding contract is affected.
4. **Confirm downstream:** rerun `dev verify krona` (`blf-n3nk5x`) against the pinned `convesoft/bor` revision and record the compiler SHA, Bor SHA, command, and verdict on both the `blf-*` issue and the originating `bor-*` issue.

---

<a id="01MB4J8AKRA4NTK8Z28MDEZN3M"></a>

## Compile freestanding x86-64 Blood code for kernels without host runtime dependencies

| Type | Goal |
| --- | --- |
| ID | GOAL-2 |
| Status | Accepted |

Make convesoft/blood compile Blood packages targeting x86_64-unknown-none into freestanding ELF64 objects and static libraries suitable for operating system kernels such as Krona. Emitted freestanding artifacts carry zero Linux, POSIX, or libc runtime dependencies, preserve Blood language safety checks, obey kernel-safe x86-64 register, stack, and TLS discipline by default, leave hosted targets unchanged, and keep fork deltas small against upstream Blood.

---

<a id="01MB4J8Z8SA4SEZKVXMMSG0B2F"></a>

## Recognize x86_64-unknown-none across target selection, attributes, manifests, and output routing

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-TARGET |
| Status | Accepted |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

The compiler accepts x86_64-unknown-none along with aliases none-x64 and x86_64-unknown-none-elf, assigns OS tag 4 and @target(os: "none"), selects Ffi.none in package.blood, models errno as absent, admits --emit staticlib and --emit ir, refuses unsupported hosted link kinds (Executable, CDylib, Dylib, HostExport) with an explicit diagnostic, and isolates freestanding build and verdict cache keys from hosted targets without probing a hosted ELF linker.

---

<a id="01MB4J8Z9BA7HKN7EK0P60BACH"></a>

## Emit zero Linux, POSIX, or libc runtime dependencies in freestanding x86-64 output

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-NO-HOST-RT |
| Status | Accepted |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Freestanding x86_64-unknown-none objects and static libraries emit zero references to Linux, POSIX, or libc host runtime symbols (such as dprintf, printf, fflush, _exit, mmap, sigaction, environ, getauxval, pthread_*, or host errno) and zero @llvm.global_ctors host initializers. Hosted std.sys.* services, std.os.Errno, and unprovided heap allocation fail closed at compile time, while host-side compile-time evaluation and @derive execution continue to work.

---

<a id="01MB4J8Z9XKCM8Y74Q18MDT63T"></a>

## Generate kernel-safe x86-64 code with no red-zone, no implicit vector or FP, and no implicit TLS

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-ISA-ABI |
| Status | Accepted |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |
| Mitigates | [RISK-REDZONE-AUDIT-GAP](#01MB4J8ZDMQ6MX093PSDV7DQ02) |

By default without BLOOD_CPU overrides, every function emitted for x86_64-unknown-none across --dev and --release obeys no-red-zone discipline (no stack accesses below %rsp), emits no implicit vector, x87, or FP-state instructions (%xmm, %ymm, %zmm, %mm, %k0 through %k7, %st, f* mnemonics, vzeroupper, fxsave, xsave, cpuid), emits no %fs: or %gs: TLS accesses and no syscall or sysret instructions, and avoids OS-dependent stack protectors or unsafe stack probes.

---

<a id="01MB4J8ZAE6SA6WYNXYMBSG9WY"></a>

## Preserve language safety checks and failure propagation on freestanding x86-64 without host trap helpers

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-TRAPS |
| Status | Accepted |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Bounds checks, integer overflow checks, division-by-zero checks, requires and ensures contracts, assert, and unreachable paths remain active on x86_64-unknown-none and lower to a freestanding trap mechanism with zero references to host-runtime trap helpers that pull in dprintf, printf, fflush, or _exit. Typed fails error propagation operates without host runtime calls, and Bor's four checked-transfer callbacks (slice_trap, slice_local, loop_trap, loop_local) preserve hosted behavior while linking with zero undefined host symbols.

---

<a id="01MB4J8ZAX09ARH6DY1CCD0HMC"></a>

## Produce external-linker-ready ELF64 freestanding archives with C ABI entry points and section GC

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-LINK-ABI |
| Status | Accepted |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Freestanding x86_64-unknown-none static libraries emit per-definition sections compatible with external ld -r --gc-sections and ld -static --gc-sections --no-undefined -T links, distinguish archive-level symbol tables from symbols retained in linked outputs, support exported C ABI entry points (@export and @c_fn(..., signal_safe: true) callbacks plus extern service calls under x86-64 SysV ABI) without requiring dummy @export wrappers on bare targets, support --emit-header, and define an explicit contract for freestanding memory intrinsics (memcpy, memset, memmove, memcmp).

---

<a id="01MB4J8ZBH3P766WSE8Q8SB8P3"></a>

## Preserve hosted-target behavior and existing compiler verification

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-HOSTED-PARITY |
| Status | Accepted |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Freestanding x86_64-unknown-none support changes no observable behavior, ABI, default CPU target, or linker selection on hosted Linux, macOS, Windows, or WebAssembly targets. Existing fork checks (dev checks and dev build), upstream reaching tests, and verdict caches stay green.

---

<a id="01MB4J8ZC26BYJS9B2EJE3VV5A"></a>

## Align x86_64-unknown-none target names, attributes, and manifest fields with upstream PR #2225 on v0.0.28

| Type | Decision |
| --- | --- |
| ID | ADR-4 |
| Status | Accepted |
| Contributes to | [GOAL-1](decisions.mara.md#01MB4E9M0VA08VR6Z5FR18FK3Z) |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |
| Justifies | [REQ-FREESTANDING-TARGET](#01MB4J8Z8SA4SEZKVXMMSG0B2F) |

Adopt the public target interface established by upstream PR anomalyco/blood#2225: target triple x86_64-unknown-none (aliases none-x64 and x86_64-unknown-none-elf), TargetOsKind.Bare, os_tag 4, @target(os: "none"), Ffi.none, Option<ErrnoKind>, and the four-variant seed-compatible std.os.Os bridge that keeps the pinned v0.0.27 bootstrap seed building. PR #2225 is based on pre-v0.0.28 ancestor 00a6106df (before commit 458748c05 / #9513 removed target_contract.blood and introduced the closed TargetSpec ADT already present in v0.0.28) and is currently unmerged and conflicting against upstream dev. Implement that public interface directly on v0.0.28's closed TargetSpec and compiler/codegen/target_profile.blood so future sync/upstream-v* merges stay small and conflict-light.

Non-goals: inventing a fork-specific triple or OS tag; adding a fifth std.os.Os variant before the bootstrap seed advances; reviving deleted target_contract.blood.

Rejected: inventing a custom krona or elf-bare target spelling (guarantees upstream divergence); bumping the pinned bootstrap seed early (violates ADR-3).

---

<a id="01MB4J8ZCKZGQ049TV5R75G440"></a>

## Keep x86_64-unknown-none generic and exclude Krona-specific kernel policies

| Type | Decision |
| --- | --- |
| ID | ADR-5 |
| Status | Accepted |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |
| Justifies | [REQ-FREESTANDING-ISA-ABI](#01MB4J8Z9XKCM8Y74Q18MDT63T) |
| Justifies | [REQ-FREESTANDING-LINK-ABI](#01MB4J8ZAX09ARH6DY1CCD0HMC) |

Scope x86_64-unknown-none to generic freestanding x86-64 guarantees needed by any operating system kernel or firmware: zero host runtime dependencies, no red-zone, no implicit SIMD, FP, or TLS instructions, freestanding traps, and external-linker-ready ELF64 static libraries and LLVM IR. Keep consumer-specific choices in Bor, including UEFI handoff (efi_main, GNU-EFI, ExitBootServices), Bor ABI v1 (int 0x81, bor_start, ELF notes), fixed memory layouts (0x40000000, 4096-byte .text.job), Krona entry symbol names, and custom linker scripts. Keep Executable, CDylib, Dylib, and HostExport refused on bare targets in v1 so kernels control final linking.

Non-goals: embedding UEFI, QEMU, Bor ABI, or linker-script orchestration inside blood build; shipping a bespoke kernel heap allocator in v1; and (recorded 2026-12-31) inline assembly, a firmware calling convention, interrupt or naked functions, and a second processor target. Each of those additions grows the fork delta and makes Bor's return to official Blood harder, and Bor's no-C plan uses a small assembly file instead.

Rejected: adding a Krona-specific target profile (creates unmergeable upstream divergence); building bare-metal executable linker orchestration inside blood (duplicates linker scripts kernels already own).

---

<a id="01MB4J8ZD328KGYWPDKR7E4M7N"></a>

## Verify freestanding compiler contracts through tools/fork without marking upstream compiler files

| Type | Decision |
| --- | --- |
| ID | ADR-6 |
| Status | Accepted |
| Contributes to | [GOAL-1](decisions.mara.md#01MB4E9M0VA08VR6Z5FR18FK3Z) |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Keep .mara/config.toml code indexing scoped to tools/fork/**/*.blood per ADR-1 and place no @mara comments inside upstream compiler/ or std/ files. Verify REQ-FREESTANDING-* contracts through @mara verifies (and fork-gate @mara enforces where applicable) markers on fork-owned verification code and tests under tools/fork/ (dev verify freestanding, dev verify krona, and fork integration tests) that run the compiled candidate fork compiler binary and inspect real ELF, disassembly, linker, and guest outputs.

Non-goals: indexing compiler/**/*.blood or std/**/*.blood in Mara; replacing real compiler artifact inspection with unit-test mocks.

Rejected: scattering @mara comments across upstream compiler/ files (causes merge conflicts on every sync/upstream-v* release merge and violates ADR-1); omitting Mara tracking for freestanding contracts (loses enforcement visibility and verification-changes regression detection).

---

<a id="01MB4J8ZDMQ6MX093PSDV7DQ02"></a>

## Bor's tools/insn_check.py does not detect x86-64 red-zone stack accesses

| Type | Risk |
| --- | --- |
| ID | RISK-REDZONE-AUDIT-GAP |
| Status | Accepted |
| Kind | Operational |
| Threatens | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Bor's merged instruction audit (bor-4j836e, PR #95) checks vector registers, x87 and FP instructions, FP and vector state instructions, %fs: and %gs: segment or TLS instructions, syscall and sysret, and undecoded bytes, but relies on compiler flags (-mno-red-zone) rather than disassembly checks for negative %rsp red-zone accesses. Downstream Krona verification alone cannot catch a regressed red-zone violation. Instead, dev verify freestanding (blf-3ra6pj) must explicitly verify red-zone discipline with a failing negative control.

---

<a id="01MB4J8ZE6JT649M3PZYFR2EHZ"></a>

## Upstream PR #2225 is unmerged and conflicting against dev, so upstream target contracts may still change

| Type | Risk |
| --- | --- |
| ID | RISK-UPSTREAM-TARGET-DRIFT |
| Status | Accepted |
| Kind | Operational |
| Threatens | [GOAL-1](decisions.mara.md#01MB4E9M0VA08VR6Z5FR18FK3Z) |
| Threatens | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Upstream PR anomalyco/blood#2225 sits on pre-v0.0.28 ancestor 00a6106df (prior to commit 458748c05 / #9513, which deleted target_contract.blood and introduced v0.0.28's closed TargetSpec ADT) and is currently unmerged and conflicting against upstream dev. As of 2026-12-31, PR #2225 remains open and explicitly describes itself as an interim non-freestanding surface, so only public names (target triples, attributes, and manifest fields) can drift against it, not freestanding runtime/codegen behavior. Matching PR #2225's reviewed public interface (ADR-4) on top of v0.0.28's TargetSpec minimizes likely drift during a future sync/upstream-v* merge.

---

<a id="01MB6H6JYHED0GNAYHJQHAFTRX"></a>

## Preserve distinct trap sites and zero-loaded-byte DWARF source lines on freestanding x86-64

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-TRAP-DIAG |
| Status | Accepted |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

On x86_64-unknown-none, safety-check trap call sites carry LLVM nomerge so distinct checks of the same kind in one function (including constant-length bounds checks, inlined helpers, raw-parts and volatile_zero_slice bounds checks, and signal_safe inline ud2 sites) stay at separate call/trap addresses without merging, while keeping named zero-dependency __blood_trap_* ud2 stubs and bounds (index, len) register operands. Under --symbols, bare x86_64-unknown-none emits non-ALLOC DWARF debug sections (.debug_abbrev, .debug_frame, .debug_info, .debug_line, .debug_loc, .debug_ranges, .debug_str) with zero ALLOC .eh_frame and zero loaded .rodata blame or path strings, preserving source file and line resolution (including closure thunks via bare noinline tail calls) without changing hosted or Wasm32 targets. Trap-kind naming inside @c_fn(..., signal_safe: true) bodies is avoidable downstream via @export or thin wrappers and is not planned.
