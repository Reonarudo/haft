# HAFT on ARM (AArch64): Gap Analysis

A technical assessment of what stands between today's x86-64/Intel-TSX HAFT and a
working ARM port. Written against the current tree (LLVM 3.7-based passes, Intel
TSX primary backend, IBM POWER8 secondary).

---

## TL;DR

The two compiler passes are the *easy* part. Both `ilr.cpp` (detection) and
`tx.cpp` (recovery) are **already architecture-agnostic at the IR level**: they
locate `SWIFT$move_*` / `SWIFT$check_*` / `tx_*` helpers *by name* (defined in
the runtime files) and rewrite the IR around them. They do **not** emit x86
machine intrinsics directly. The hard x86 coupling is concentrated in four
places, in rough order of difficulty:

1. **The LLVM X86 backend patch** — the optimizer-proof `swiftmov`/`swiftsub`/
   `swiftcmp` pseudo-instructions and the `X86ReplaceSwift` machine pass. This
   must be re-implemented for the AArch64 backend. *Hard.*
2. **HTM hardware/runtime** — ARM's transactional memory (TME) is optional in
   ARMv9-A and **effectively unavailable in shipping silicon**. This blocks the
   recovery half of HAFT entirely on real hardware. *Blocking, external.*
3. **The `.ll` runtime files** — hardcoded triple, datalayout, and
   `llvm.x86.*` intrinsic declarations. Mechanical but must be redone. *Medium.*
4. **Build/config glue** — target list, `-mrtm`/`-msse4.2`, TLS, mutex layout.
   *Easy, but several sharp edges.*

**Realistic recommendation:** ship a **detection-only AArch64 port first** (ILR
+ `checks-exit`, no transactions), which is achievable and useful, then gate the
HTM recovery layer on TME hardware/emulator availability as a phase 2.

---

## 1. How the x86 coupling is actually structured

This matters because it determines where the work lands.

```
ilr.cpp  ──references by name──▶  SWIFT$move_i32, SWIFT$check_i32, SWIFT$detected, ...
tx.cpp   ──references by name──▶  tx_start, tx_end, tx_abort, tx_cond_start, ...
                                          │
                                          ▼
              ilr.ll.checks-exit  (LLVM IR)        tx_intel.c  (C)
                 │  defines SWIFT$* in terms of        │ defines tx_* in terms of
                 ▼  llvm.x86.movswift / cmpswift        ▼ _xbegin/_xend/_xabort/_xtest
              X86 backend patch                      Intel TSX (RTM) hardware
              (X86InstrSwift.td +
               X86ReplaceSwift.cpp)
```

Verified couplings in the passes themselves:

- `src/ilr/pass/ilr.cpp` — the **only** hard x86 references are four HTM
  intrinsic names in a *skip list* (`llvm.x86.xtest/xbegin/xend/xabort`,
  ~line 191) so ILR does not try to duplicate them. Everything else is
  `SWIFT$*` helper lookups by name (lines 100–123). Vector helpers assume
  **128-bit** SIMD types (`<2 x i64>`, `<2 x double>`, `<4 x float>`).
- `src/tx/pass/tx.cpp` — **zero** machine/ISA references. It is pure IR
  rewriting over the `tx_*` function set (lines 88–93, 756–761). This pass is
  portable as-is.

**Implication:** the pass C++ is ~95% reusable. The port is dominated by (a) a
new LLVM backend patch and (b) new runtime files.

---

## 2. Gap-by-gap

### Gap A — ILR backend: optimizer-proof primitives for AArch64  *(hard, core)*

The whole point of the x86 patch (`install/patches/llvm370-01-x86-ilr-nocmp.patch`)
is that a naive "duplicate then compare" is deleted by GVN/CSE. HAFT defeats this
with opaque pseudo-instructions that survive every optimization and are lowered
to real instructions only in `addPreEmitPass()`, after scheduling.

To replicate on AArch64 we need, in the LLVM tree:

| x86 artifact | AArch64 equivalent to create |
|---|---|
| `IntrinsicsX86.td`: `int_x86_movswift/subswift/cmpswift` (+fp/vec) | `IntrinsicsAArch64.td`: `int_aarch64_movswift/subswift/cmpswift` (+fp/NEON) |
| `X86InstrSwift.td`: `SWIFTMOV/SUB/CMP/NOPSUB` pseudos | `AArch64InstrSwift.td`: same pseudos over GPR32/GPR64/FPR32/FPR64/FPR128 |
| `X86ReplaceSwift.cpp` (preemit MF pass) | `AArch64ReplaceSwift.cpp`, registered in `AArch64PassConfig::addPreEmitPass()` |
| Lowerings: `SWIFTMOV64rr→MOV64rr`, `SWIFTCMP→CMP`, `SWIFTSUB→SUB`, NOPSUB→`nopl` | `→ ORR Xd,XZR,Xm` (MOV alias), `→ SUBS XZR,Xn,Xm` (CMP alias), `→ SUBS`, `→ NOP`/`HINT` |

AArch64-specific subtleties:

- **No plain reg-reg `MOV` for GPRs.** `MOV Xd, Xm` is an alias of
  `ORR Xd, XZR, Xm`. The "swift move" must lower to `ORR` (or `MOV` alias). Fine,
  but the lowering table differs from x86's direct `MOVrr`.
- **Flags.** x86 sets `EFLAGS`; AArch64 uses **NZCV** and a separate `S`-form
  (`SUBS`/`ADDS`). `CMP` is itself an alias of `SUBS XZR, ...`. The
  `X86ISD::SWIFTCMP` SDNode and its `Defs = [EFLAGS]` must become an AArch64
  flag-setting node with `Defs = [NZCV]`. The ILR option
  `SWIFT_SIMPLE_CONTROL_FLOW` (shadow basic blocks driven off the status
  register) is the part most sensitive to this and needs the most care.
- **NEON maps cleanly for fixed 128-bit.** `<2 x i64>/<2 x double>/<4 x float>`
  → NEON `Q` registers (`FPR128`). Vector "swift move" → `ORR Vd.16b,Vn.16b,Vn.16b`;
  vector "swift sub" → `SUB`/`FSUB` NEON forms. Low risk.
- **SVE/SVE2 is a real hazard.** If the auto-vectorizer emits *scalable* vectors
  (`<vscale x ...>`), the fixed 128-bit swift movers do not cover them and the
  redundancy silently disappears for those values. Mitigation for phase 1:
  compile with `-march=armv8-a` (NEON only) / disable SVE, and assert no
  scalable-vector types reach the ILR pass. Full SVE support (variable length)
  is a substantial separate effort.

### Gap B — HTM recovery: ARM TME availability  *(blocking, external)*

`tx_intel.c` builds on Intel RTM (`_xbegin/_xend/_xabort/_xtest`). The ARM analog
is **TME (Transactional Memory Extension)**, an *optional* ARMv9-A feature with
ACLE intrinsics `__tstart() / __tcommit() / __tcancel() / __ttest()`
(`<arm_acle.h>`), feature macro `__ARM_FEATURE_TME`.

The structural mapping is clean — a hypothetical `src/tx/runtime/tx_arm.c`:

| Intel (`tx_intel.c`) | ARM TME equivalent |
|---|---|
| `status = _xbegin(); == _XBEGIN_STARTED` | `status = __tstart(); status == 0` (0 = started; nonzero = abort/cancel code) |
| `if (_xtest()) _xend();` | `if (__ttest()) __tcommit();` |
| `_xabort(0x40)` | `__tcancel(0x40)` (cancel reason in low bits) |
| `_xtest()` | `__ttest()` |

…plus a matching `HTM_FLAGS` (`-march=armv8-a+tme`) and `TX_VERSION = tx_arm.c`
in `src/Makefile.local`. So *if the hardware existed*, the recovery runtime is a
day of work.

**The blocker is silicon.** As of this writing essentially no shipping ARM core
implements TME — not Apple M-series, not AWS Graviton, not mainstream mobile
SoCs. Consequences:

- Real-hardware recovery is not testable today; it must target ARM Fast Models /
  FVP or a TME-aware emulator (e.g. QEMU with TME modelling) for development.
- The `xabort`-is-not-noreturn patch (`...-02-x86-xabort.patch`) exists so ILR
  can use abort as a *recoverable* fault response. We need the equivalent for
  the AArch64 `__tcancel`/intrinsic so the ILR `checks-txabort` runtime variant
  can route a detected fault into a transaction rollback. Verify whether the
  AArch64 TME intrinsic is already modelled as returning (it generally is) —
  this may be a no-op, unlike on x86.

This is *the* reason to decouple detection from recovery in the plan: ILR alone
needs no HTM and runs on any AArch64 chip.

### Gap C — `.ll` runtime files  *(medium, mechanical)*

`src/ilr/runtime/ilr.ll.checks-{exit,txabort}` (and the `_rust` variants)
hardcode:

```llvm
target datalayout = "e-m:e-i64:64-f80:128-n8:16:32:64-S128"   ; x86-64
target triple     = "x86_64-unknown-linux-gnu"
declare i64 @llvm.x86.movswift.i64(i64)                        ; x86 intrinsics
... SWIFT$move_*/SWIFT$check_*/SWIFT$detected defined in terms of the above
```

For AArch64 we need a parallel `ilr.ll.checks-exit.aarch64` with:

- `target triple = "aarch64-unknown-linux-gnu"`;
- the AArch64 datalayout (note: **no `f80`** — `long double` differs; layout
  string is `e-m:e-i8:8:32-i16:16:32-i64:64-i128:128-n32:64-S128` on AArch64
  Linux, to be confirmed against the toolchain);
- `declare ... @llvm.aarch64.movswift.*` matching the new intrinsics from Gap A;
- the `SWIFT$*` wrappers re-expressed over those intrinsics (the wrapper bodies
  are otherwise identical — `SWIFT$detected` still just `call exit(2)` or
  `tx_abort`).

These `.ll` files are produced by hand in the current tree, so this is
copy-edit-plus-rebuild, gated on Gap A landing so the intrinsic names exist.

### Gap D — build, toolchain, ABI glue  *(easy, with sharp edges)*

- **LLVM target list.** `Dockerfile`:
  `LLVM_TARGETS_TO_BUILD="X86"` → add `AArch64`. Apply the new AArch64 patch
  alongside the two x86 patches. The whole patched-LLVM-3.7 bootstrap must
  rebuild for/on ARM.
- **Compiler flags.** `Makefile.common` hardcodes `-msse4.2`; `Makefile.local`
  sets `HTM_FLAGS = -mrtm`. Replace with `-march=armv8-a` (+`+tme` when
  targeting recovery). `-fno-builtin` / `-D__NO_CTYPE=1` stay.
- **Whole-program/LTO + linker.** The flow keeps everything as bitcode through
  link (gold + `LLVMgold.so`, with `-flto` in the PARSEC patch). gold supports
  AArch64 ELF, so this should carry over; `lld` is a lower-friction modern
  alternative if gold/plugin setup fights us on ARM.
- **TLS counter.** `tx_*.c` comments describe `__txinstcounter` as
  "`mov %fs:0xfc,%rax`" — x86 segment-based TLS. On AArch64 thread-local access
  is via `TPIDR_EL0`. The `__thread` keyword makes the compiler handle this
  correctly, so it works as written; only the *comment/assumption* is x86. No
  code change expected, but worth a sanity check that the counter isn't read in
  any hand-tuned/asm path.
- **pthread mutex lock-elision assumption.** `TRANS_OPTIMIZE_CRITICALSECTIONS`
  assumes `((int*)&m)[0]` is glibc's mutex lock word. On AArch64 glibc the
  `__lock` field is still first in `struct __pthread_mutex_s`, so it *should*
  hold — but this is undefined-behavior territory and **must be re-verified on
  ARM** with the existing `src/tx/runtime/pthread_mutex_impl/check_mutex_impl.c`
  before trusting optimistic HTM locking.
- **Memory model.** x86 is TSO; AArch64 is weakly ordered. ILR (data
  redundancy) is order-insensitive and unaffected. The HTM lock-elision
  *fallback* path, however, may need explicit barriers (`DMB ISH`) where TSX got
  ordering for free. Relevant only once Gap B is in play.

---

## 3. Risk / effort summary

| Gap | Area | Effort | Risk | Blocks |
|---|---|---|---|---|
| A | AArch64 ILR backend patch (`*.td` + ReplaceSwift pass + NZCV flag node) | High | Med–High | Detection |
| B | TME runtime + **hardware availability** | Low code / **High external** | **High** | Recovery |
| C | AArch64 `.ll` runtime files | Medium | Low | Detection (after A) |
| D | Build flags, target list, TLS, mutex layout, barriers | Low | Low–Med | Both |
| — | Pass C++ (`ilr.cpp` / `tx.cpp`) | ~None | Low | — |

The two passes — the bulk of HAFT's research IP — are essentially free to port.
The cost is an LLVM backend patch (A) and an external hardware dependency (B).

---

## 4. Recommended phased plan

**Phase 0 — scaffolding.** Add `AArch64` to `LLVM_TARGETS_TO_BUILD`; parameterize
`Makefile.common`/`Makefile.local` for arch (drop `-msse4.2`/`-mrtm` behind a
variable). Stand up an AArch64 build/CI (native or emulated).

**Phase 1 — detection-only ILR on AArch64 (the realistic deliverable).**
Implement Gap A (backend patch, NEON-only, SVE disabled) and Gap C (`.ll`
runtime, `checks-exit`). Validate with `src/benches/simple` and the Phoenix
suite using `ACTION=ilr`. No HTM required — runs on any AArch64 Linux box
(Graviton, M-series VM, RPi-class). This delivers fault *detection* immediately.

**Phase 2 — HTM recovery, gated on TME.** Add `tx_arm.c` (Gap B) and the
`checks-txabort` AArch64 runtime; re-verify the mutex-layout assumption and add
weak-memory barriers as needed. Develop/test on FVP/QEMU-TME until silicon
ships. `tx.cpp` itself needs no changes. This completes full HAFT (`ACTION=haft`).

**Phase 3 — hardening.** SVE/SVE2 coverage (scalable swift primitives), broader
benchmark bring-up (PARSEC), and overhead measurement vs the x86 baseline.

---

## 5. Open questions to resolve before committing

1. Is the AArch64 TME intrinsic for cancel already modelled as *returning* in our
   LLVM 3.7 base, or do we need an `xabort`-style patch (Gap B / patch 02 analog)?
2. Which emulation target for Phase 2 — ARM FVP vs QEMU TME — has usable timing
   to make overhead numbers meaningful, or is recovery validated for
   *correctness only* until hardware exists?
3. Do we hard-disable SVE in Phase 1 (simpler, safe) or invest early in scalable
   swift primitives (larger, future-proof)?
4. Does target glibc keep the mutex lock word first on the ARM distro we target?
   (Run `check_mutex_impl.c` to confirm before enabling
   `TRANS_OPTIMIZE_CRITICALSECTIONS`.)
