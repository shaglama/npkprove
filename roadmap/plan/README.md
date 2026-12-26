# `NPKProve` — Certified SMT Solver, Proof Kernel & Model Checker in Nitpick

- **Upstream Repository**: `https://github.com/shaglama/npkprove` (live initial seed commit `a5919cce9028af614895d910714d6ef502ca0e2f`, `Apache-2.0` license)
- **Implementation Language**: 100% `--extra-picky=no-wildx` Nitpick (`.npk`), static zero-libc ELF binaries (`npkprove` + `npkprove-kernel`) linked solely against `npkrt.o`
- **Toolchain Baseline**: LLVM `20.1.8` (`x86_64-unknown-linux-gnu`), Z3 `4.16.0` (shadow arbiter during Stages 1–5; retired as a required dependency at Stage 6)
- **Architectural Mandate**: `safety > correctness > performance > all else` — **zero floating-point heuristics in the solver core**, **zero uncertified `unsat` verdicts**, and **zero unchecked `sat` models**

## Mission & Strategic Role in the Nitpick Ecosystem

Today, the Nitpick compiler (`npkc`) and package verifier (`npkg verify`) rely on an external C++ Z3 `4.16.0` binary (`sha256: 9a1657b3...`) to discharge `10,465` compiler proof obligations (`nitpick.obligations`) and `408` runtime floor obligations (`runtime/npkrt.obligations`), while `nlean` (Nitpick's native Lean variant) requires high-speed, kernel-checkable decision procedures for bit-vectors and linear integer arithmetic.

`NPKProve` is engineered along a deliberate three-horizon trajectory:
1. **Immediate Horizon — Independent Third Set of Eyes (`npkprove arbiter` & `npkprove-kernel`)**: Runs in lockstep shadow mode alongside Z3 `4.16.0` on every `npkc --obligations` directory. Unlike Z3—which acts as a monolithic 600k-LOC C++ oracle—`NPKProve` pairs an aggressive solver (`npkprove`) with a tiny, loop-bounded, NIKOS-verified proof checker (`npkprove-kernel`, `< 1,500` LOC) that independently verifies every `unsat` proof certificate (binary `LRAT` + exact rational Farkas combinations + EUF congruence chains + bit-blast rules) and evaluates every `sat` counterexample against the **unrewritten** input AST.
2. **Mid-Term Horizon — Native `nlean` Tactic Engine & Compiler-Co-Designed Verifier (`bmc` / `equiv`)**: Supplies streaming `O(|clauses|)` `LRAT` + arithmetic certificates directly to `nlean` (eliminating Lean 4 `lrat_proof`'s multi-gigabyte syntax-tree blowup), adds `k`-induction + NIKOS-seeded IC3/PDR bounded/unbounded model checking (`npkprove bmc`), and brings Alive2-grade LLVM 20 poison/undef translation validation (`npkprove equiv`) to `npkc` and `npkcee`.
3. **Long-Term Horizon — Full Z3 Replacement (Zero Non-LLVM Dependencies)**: Implements a 100% drop-in `-smt2` / `-version` P-7 protocol frontend plus a faster binary obligation protocol (`npkprove nitpick`), retiring Z3 so the entire Nitpick toolchain (`npkc`, `npkcee`, `npkasm`, `npkld`, `npkmake`, `nlean`, `npkprove`) relies on **nothing outside LLVM** (and eventually self-links via `npkasm` + `npkld`).

## Seven Unified CLI Subcommands (`npkprove`)

| Mode / Invocation | Purpose & Protocol Contract |
| :--- | :--- |
| `npkprove [opts] -smt2 <file.smt2>` | **100% Drop-In Z3 P-7 Replacement**: Accepts `npkg verify`'s exact flags (`-version`, `smt.random_seed=0`, `sat.random_seed=0`, `rlimit=<N>`, `lp.dio=false`, `-smt2`), printing strictly `N` verdict lines (`unsat` / `sat` / `unknown`) plus `--explain` `(get-model)` / `(get-unsat-core)` / `(get-info :reason-unknown)`. |
| `npkprove nitpick <obls_dir>` | **Direct Nitpick Obligation Engine**: Parses `index.txt` + `rows.txt` + `NNNN.smt2` / `NNNN.t2.smt2` directly in batches, sharing module symbol tables across obligations and mapping `sat` counterexamples + minimal `:named` cores back to `.npk` line/column repair suggestions. |
| `npkprove arbiter <obls_dir> --z3=<bin>` | **Differential Shadow Arbiter**: Runs `npkprove` (with mandatory `npkprove-kernel` check) and Z3 `4.16.0` side-by-side, flagging any `sat`/`unsat` divergence (`EXIT_DEFECT = 3`), automatically delta-minimizing divergent queries, and logging tick vs Z3 `rlimit` telemetry. |
| `npkprove check-proof <formula> <cert>` | **Standalone Kernel Audit** (also built as standalone static binary `npkprove-kernel`): Verifies binary/text `LRAT` and `Alethe-NPK` (`LRAT` + Farkas + EUF + BitBlast) certificates in `O(|F|)` memory with zero search heuristics. |
| `npkprove bmc <target.ll\|.npk> [--k=N] [--kinduction] [--pdr]` | **Bounded & Unbounded Model Checker**: SSA unwinding + CBMC/Kani `(MemObjId, offset)` capability memory model + ESBMC 3-step `k`-induction + NIKOS-seeded IC3/PDR CHC engine with Tsukada-Unno PLDI'24 sound Model-Based Projection. |
| `npkprove equiv <src.ll> <tgt.ll> [--fn=sym]` | **LLVM 20 Alive2-Grade Translation Validator**: Proves `(value, poison_mask)` + `undef`/`freeze` + memory refinement between unoptimized (`-O0`) and optimized (`-O2`) LLVM 20 IR emitted by `npkc` and `npkcee`. |
| `npkprove nlean-bridge [--stdio\|--batch]` | **Certified `nlean` Decision Procedure**: Discharges bit-vector (`bv_decide`) and linear arithmetic (`omega_npk`) goals from `nlean`, streaming compact binary `LRAT` + Farkas certificates without syntax-tree blowup. |

## Complete Blueprint Directory Contents

| File | Role in the `NPKProve` Engineering Suite |
| :--- | :--- |
| `00-ARCHITECTURE-LANDSCAPE-AND-NITPICK-AUDIT.md` | 2020–2026 research synthesis, empirical audit of `10,465` `nitpick.obligations` + `408` `npkrt.obligations` rows, 8 ways `NPKProve` outperforms Z3/Lean/ESBMC/Alive2, compiler stress matrix, and `16` frozen `PORT-*` contracts. |
| `01-CDCL-SAT-CORE-AND-LRAT-KERNEL-SPEC.md` | Zero-float CDCL SAT core (`Q32.32` EMAs, Luby, EVSIDS+VMTF, Target Phases, `1-UIP`+`OTFS`, `LSCB`, 3-tier clauses, vivification, `BVE`, `constrain()`) and `<1,500`-LOC streaming `LRAT` kernel. |
| `02-ARITHMETIC-LIA-NIA-EUF-AND-NITPICK-BRIDGE-SPEC.md` | `SafeI64` -> `BigInt`/`SafeRat` promotion, proof-forest `QF_UF` congruence closure, `CAV'06` Dual Simplex with exact Farkas extraction, certified Branch-and-Bound/Gomory `QF_LIA`, `QF_NIA` (`npk_sdiv`/`npk_srem`), and Nitpick bridge. |
| `03-BITWUZLA-GRADE-QFBV-ARRAYS-FP-AND-QUANTIFIERS-SPEC.md` | Alpha-canonical DAG hashing, 4-layer Bitwuzla-SPFD `QF_BV` (`tnum`+intervals, `n=1`-fixed `PropEngine`, AIG+Tseitin, `>=33`-bit CEGAR), `int2bv`/`bv2nat`, lazy `QF_ABV`, SymFPU `QF_FP` + `.t2.smt2`, and `E-matching`/`MBQI`. |
| `04-BEYOND-Z3-ESBMC-LEAN-BMC-KINDUCTION-PDR-ALIVE2-SPEC.md` | `npkprove bmc` (`(MemObjId, offset)` memory + `k`-induction), NIKOS-seeded IC3/PDR with PLDI'24 sound MBP, `npkprove equiv` LLVM 20 poison/undef validator, and `nlean-bridge`. |
| `05-VERIFICATION-ORACLES-AND-6-RUNG-TROPHY-LADDER.md` | Multi-oracle differential testing, Mariposa 4-perturbation stability gate, OpFuzz/STORM mutation fuzzer, and the 6-Rung Trophy Verification Ladder up to full Z3 retirement. |
| `06-MASTER-GRANULAR-EXECUTION-PLAN.md` | `56` Work Packages (`WP-00`..`WP-55`), `16` Ports (`PORT-01`..`PORT-16`), `36` Acceptance Gates (`AT-01`..`AT-36`), 8 zero-collision parallel worker tracks (`Tracks A..H`), and single-writer schedule. |
| `npkprove-contracts.schema.json` | JSON Schema Draft 2020-12 definitions for `ArbiterReportV1`, `ProofCertHeaderV1`, `WorkspaceConfigV1`, all 22 `ObKind` variants, `SmtLogic`, `SolverVerdict`, `CertFormat`, and `DiagSeverity`. |
| `npkprove-workspace.toml` | Canonical toolchain, deterministic tick-budget, kernel-certification, and arbiter configuration manifest. |
| `check_npkprove_plan.py` | Zero-dependency Python 3 (`-Werror -B`) offline verifier checking schemas, TOMLs, all `56` WPs, `0` parallel path collisions, `16` ports, `36` gates, and `.npk` Phase-0 seed parity. |
| `phase0-seed/` | Live `npkc --extra-picky=no-wildx` + `NIKOS` (`SAFE`) verified Nitpick Phase-0 seed (`src/contracts/{handles,nitpick_obls,cdcl_types,bv_tnum,proof_kernel}.npk`, `src/npkprove_seed.npk`, `verify_seed.sh`). |

## Verification Quickstart

```bash
python3 -Werror -B check_npkprove_plan.py
bash phase0-seed/verify_seed.sh
```
