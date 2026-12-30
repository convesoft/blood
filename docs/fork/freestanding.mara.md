# Freestanding x86-64 kernel support

This page defines the product goal, observable requirements, accepted scope boundaries, and operational risks for first-class `x86_64-unknown-none` support in `convesoft/blood`.

## Reading this page

- **Permanent contracts** live in the `REQ-FREESTANDING-*` items below. Every new requirement stays `Draft` until its compiler capability and automated verification exist.
- **Accepted architectural boundaries** live in `ADR-4` through `ADR-6`. Each decision records only choices backed by existing upstream, compiler, or Bor/Krona evidence.
- **Open implementation questions** stay out of normative items until the implementing increment resolves them. They include:
  - Whether to generalize `compiler/llvm/runtime/freestanding.blood` from 32-bit to 64-bit (stripping Wasm32 `pthread_*` stubs, mandatory heap allocation, and TLS) or emit a separate minimal bare-metal runtime unit.
  - Whether freestanding traps lower inline to `@llvm.trap()` (`ud2`), route through a minimal freestanding trap thunk, or support an optional kernel-supplied trap symbol, and how blame metadata behaves without host `dprintf`.
  - Whether `x86_64-unknown-none` defaults to `-fPIC` or non-PIC relocation and code-model settings (`-mcmodel`), and how any override is exposed without adding untracked environment variables.
  - How `unit_stack_probe_attrs` handles kernel stacks that lack OS guard pages.
  - Whether freestanding memory intrinsics (`memcpy`, `memset`, `memmove`, `memcmp`) are emitted as scalar helpers, expanded inline for bounded sizes, or declared as an explicit external environment contract.
  - Whether `--emit staticlib` should accept `@c_fn` callbacks without a dummy `@export` function, and whether single-object emission (`--emit obj`) is needed alongside static archives.
  - Whether explicit floating-point operations on `x86_64-unknown-none` fail closed by default or lower through soft-float, and how explicit SIMD opt-in works if a consumer asks for it.
  - How a future increment might expose an optional kernel allocator or page source once the non-allocating v1 freestanding subset is proven.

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
| Status | Draft |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

The compiler accepts x86_64-unknown-none along with aliases none-x64 and x86_64-unknown-none-elf, assigns OS tag 4 and @target(os: "none"), selects Ffi.none in package.blood, models errno as absent, admits --emit staticlib and --emit ir, refuses unsupported hosted link kinds (Executable, CDylib, Dylib, HostExport) with an explicit diagnostic, and isolates freestanding build and verdict cache keys from hosted targets without probing a hosted ELF linker.

---

<a id="01MB4J8Z9BA7HKN7EK0P60BACH"></a>

## Emit zero Linux, POSIX, or libc runtime dependencies in freestanding x86-64 output

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-NO-HOST-RT |
| Status | Draft |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Freestanding x86_64-unknown-none objects and static libraries emit zero references to Linux, POSIX, or libc host runtime symbols (such as dprintf, printf, fflush, _exit, mmap, sigaction, environ, getauxval, pthread_*, or host errno) and zero @llvm.global_ctors host initializers. Hosted std.sys.* services, std.os.Errno, and unprovided heap allocation fail closed at compile time, while host-side compile-time evaluation and @derive execution continue to work.

---

<a id="01MB4J8Z9XKCM8Y74Q18MDT63T"></a>

## Generate kernel-safe x86-64 code with no red-zone, no implicit vector or FP, and no implicit TLS

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-ISA-ABI |
| Status | Draft |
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
| Status | Draft |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Bounds checks, integer overflow checks, division-by-zero checks, requires and ensures contracts, assert, and unreachable paths remain active on x86_64-unknown-none and lower to a freestanding trap mechanism with zero references to host-runtime trap helpers that pull in dprintf, printf, fflush, or _exit. Typed fails error propagation operates without host runtime calls, and Bor's four checked-transfer callbacks (slice_trap, slice_local, loop_trap, loop_local) preserve hosted behavior while linking with zero undefined host symbols.

---

<a id="01MB4J8ZAX09ARH6DY1CCD0HMC"></a>

## Produce external-linker-ready ELF64 freestanding archives with C ABI entry points and section GC

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-LINK-ABI |
| Status | Draft |
| Enforcement | Behavioral |
| Contributes to | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Freestanding x86_64-unknown-none static libraries emit per-definition sections compatible with external ld -r --gc-sections and ld -static --gc-sections --no-undefined -T links, distinguish archive-level symbol tables from symbols retained in linked outputs, support exported C ABI entry points (@export and @c_fn callbacks plus extern service calls under x86-64 SysV ABI) without requiring dummy @export wrappers, support --emit-header, and define an explicit contract for freestanding memory intrinsics (memcpy, memset, memmove, memcmp).

---

<a id="01MB4J8ZBH3P766WSE8Q8SB8P3"></a>

## Preserve hosted-target behavior and existing compiler verification

| Type | Requirement |
| --- | --- |
| ID | REQ-FREESTANDING-HOSTED-PARITY |
| Status | Draft |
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

Adopt the public target interface established by code-clean upstream PR anomalyco/blood#2225: target triple x86_64-unknown-none (aliases none-x64 and x86_64-unknown-none-elf), TargetOsKind.Bare, os_tag 4, @target(os: "none"), Ffi.none, Option<ErrnoKind>, and the four-variant seed-compatible std.os.Os bridge that keeps the pinned v0.0.27 bootstrap seed building. Implement that interface atop v0.0.28's compiler/codegen/target_profile.blood rather than porting post-v0.0.28 upstream dev refactors such as target_contract.blood, so future sync/upstream-v* merges stay small and conflict-light.

Non-goals: inventing a fork-specific triple or OS tag; adding a fifth std.os.Os variant before the bootstrap seed advances; backporting unrelated upstream dev refactors.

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

Non-goals: embedding UEFI, QEMU, Bor ABI, or linker-script orchestration inside blood build; shipping a bespoke kernel heap allocator in v1.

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

## Upstream dev has diverged from v0.0.28 around target contracts

| Type | Risk |
| --- | --- |
| ID | RISK-UPSTREAM-TARGET-DRIFT |
| Status | Accepted |
| Kind | Operational |
| Threatens | [GOAL-1](decisions.mara.md#01MB4E9M0VA08VR6Z5FR18FK3Z) |
| Threatens | [GOAL-2](#01MB4J8AKRA4NTK8Z28MDEZN3M) |

Upstream PR anomalyco/blood#2225 targets post-v0.0.28 dev after the compiler/codegen/target_contract.blood split and other internal refactors. Implementing x86_64-unknown-none atop v0.0.28 target_profile.blood will require targeted reconciliation during a future sync/upstream-v* merge once upstream releases those refactors or merges PR #2225. Matching PR #2225's public interface (ADR-4) limits the merge work to internal plumbing.
