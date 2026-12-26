# `NPKProve` Architecture, 2020–2026 Research Landscape & Empirical Nitpick Audit

## 1. Upstream Repository State & Grounded Empirical Baseline

### 1.1 Live Target Repository (`https://github.com/shaglama/npkprove`)
- **Remote URL**: `https://github.com/shaglama/npkprove`
- **Verified Initial `HEAD` (`refs/heads/main`)**: `a5919cce9028af614895d910714d6ef502ca0e2f` (`initial`, `2026-12-25 15:59:46 -0500`)
- **License**: `Apache-2.0` (`LICENSE`)
- **Initial Tree**: `.gitignore`, `LICENSE`, `README.md` (`# NPKProve -- Proof Engine / Solver in Nitpick`), `research/placeholder`, `roadmap/placeholder`.
- **Integration Layout**: This blueprint maps directly onto `shaglama/npkprove`'s `research/`, `roadmap/`, `scripts/`, and `src/` tree so `phase0-seed/` and Specs `00`..`06` drop cleanly into the repository root and `research/`/`roadmap/` directories without restructuring.

### 1.2 Empirical Audit of Nitpick (`3f8b455`) SMT-LIB2 Obligations
Before selecting theory priorities for `NPKProve`, we audited the complete live Nitpick compiler (`src/backend/smt/{smt_kinds,smt_manifest,smt_obligations,smt_table,smt_writer,smt_encode}.npk`, `npkg/{verify,toolchain,floor_smt,floor_model}.npk`) and tallied every single row in `nitpick.obligations` (`10,465` rows) and `runtime/npkrt.obligations` (`408` rows), plus live `npkc --obligations` emission:

1. **98.3% of Nitpick's Encoded Compiler Obligations Are Integer Arithmetic (`QF_LIA` / `QF_NIA` / `QF_UFLIA`), Not Pure `QF_BV`!**
   - Across `nitpick.obligations` (`10,465` total rows):
     - **`int` domain (`8,133` rows = `98.3%` of all `8,268` encoded rows)**: `4,680` `discharged` + `3,453` `open`. Breakdown by kind: `overflow` (`5,194`), `bounds` (`2,469`), `terminate` (`2,034`), `limit` (`327`), `stack-depth` (`206`: `58` discharged, `148` open), `div-min` (`104`), `div-zero` (`81`), `shift-range` (`43`), `exhaustive` (`6` `checker`), `failsafe-post` (`1`), plus `1,985` `unencoded` rows.
     - **`bv` domain (`135` rows = `1.63%` of encoded rows)**: `76` `discharged`, `58` `open`, `1` `budget`. Crucially, when a Nitpick function touches bitwise `&`, `|`, `^`, `<<`, or `>>`, `smt_writer.npk` switches the entire file header from `(set-logic QF_LIA)` to `(set-logic ALL)` and bridges integer SSA terms into bit-vectors via `(_ int2bv W)` and `bv2nat` alongside `bvand`, `bvor`, `bvxor`, `bvshl`, `bvlshr`, and `bvashr`!
   - Across `runtime/npkrt.obligations` (`408` total rows):
     - `floor-spec` (`382` rows): `347` `int` `discharged` (`5` `int` `budget`), `14` `bv` `discharged` (`2` `bv` `budget`), and **`14` `fp` `discharged`** (all 14 in `@fmod` / `@fmodf` using `(_ FloatingPoint 11 53)` / `(_ FloatingPoint 8 24)`, `RNE`, `fp.to_real`, and Tier-2 `.t2.smt2` `Real`-interval twins `absr` / `to_real`).
     - `floor-model` (`26` rows): `26/26` `int` (`QF_LIA`) `discharged`.
   - **Architectural Consequence**: A solver that only bit-blasts pure `QF_BV` would discharge `< 2%` of `nitpick.obligations`! `NPKProve` **must** pair a world-class 3-tier `QF_LIA`/`QF_NIA` + `int2bv`/`bv2nat` bridge (Stage 2) with its Bitwuzla-grade 4-layer `QF_BV`/`QF_ABV`/`QF_FP` engine (Stage 3).

2. **Exact `npkc` / `npkg verify` Wire Protocol (`src/backend/smt/smt_writer.npk` & `npkg/verify.npk`)**:
   - **Pinned Baseline in `nitpick.toml`**: `z3-version = "4.16.0"`, `z3-sha256 = "9a1657b3169fc8e60f1447ab11c0f26c3bae915b020485f19c8e4138c069bc3c"`, `z3-options = ["smt.random_seed=0", "sat.random_seed=0", "rlimit=20000000", "lp.dio=false"]`.
   - **Directory Manifests**: `index.txt` (`# nitpick-smt-index v1` mapping per-function file IDs `0001.smt2`..`NNNN.smt2`) and `rows.txt` (`# nitpick-smt-rows v1`, 12 tab-separated columns: `idx`, `fn`, `file`, `line`, `col`, `kind` `1..22`, `role` `0..3`, `domain`, `tier`, `smt_file`, `label` `o1..oK`, `detail`).
   - **Incremental Push/Pop Query Shape**: Each `NNNN.smt2` declares `|name.k|` pipe-quoted SSA symbols (`Int` or `Bool`), emits `npk_sdiv` / `npk_srem` `define-fun` helpers when truncation division/remainder occurs, asserts exact decimal `2^n` range guards up to **`4,096` bits** (`pow2_dec` in `smt_writer.npk`), and wraps each obligation in `(push)` -> `(assert (! ... :named h_i))` -> `(assert (! (not <goal>) :named o_k))` -> `(check-sat)` -> `(pop)`.
   - **Strict P-7 Stdout Rule**: Normal verification requires **strictly one line per `(check-sat)`** (`unsat`, `sat`, or `unknown`) with zero extraneous banners; `--explain` prepends `(set-option :produce-models true)` / `(set-option :produce-unsat-cores true)` and appends `(get-model)`, `(get-unsat-core)`, or `(get-info :reason-unknown)`.

## 2. Deep-Dive Research Synthesis: What State-of-the-Art Tools Get Right—and Where They Fail (2020–2026)

| Tool / System | Best-in-Class Strengths to Adopt | Documented Pain Points & Failure Modes `NPKProve` Eliminates |
| :--- | :--- | :--- |
| **Z3 (`4.16.0` / Spacer)** | Broadest combined-theory coverage (`LIA`, `NIA`, `LRA`, `BV`, `Arrays`, `FP`, `UF`, `Quantifiers`, `Spacer` CHC); incremental `push`/`pop`; Nitpick's current oracle. | 1. **Butterfly Instability**: Mariposa ([Zhou et al., FMCAD'23](https://repositum.tuwien.at/bitstream/20.500.12708/188825/1/Zhou-2023-Mariposa%20Measuring%20SMT%20Instability%20in%20Automated%20Program%20Verific...-vor.pdf)) tested `17,043` queries (~578 CPU days), measuring **`2.6%` overall instability (up to `5.0%`)** under benign alpha-renaming, shuffling, or reseeding. 2. **Silent Soundness Bugs**: OpFuzz ([Winterer et al.](https://arxiv.org/html/2004.08799v4)) found **`157` Z3 soundness bugs**, `83` invalid-model bugs, and `316` crashes in 13 months; STORM ([arXiv:2004.05934](https://arxiv.org/pdf/2004.05934)) exposed `QF_LIA` Gomory-cut soundness bugs; Issue [#4461](https://github.com/Z3Prover/z3/issues/4461) misclassified SAT `QF_BV` formulas as UNSAT. 3. **`rlimit` Blind Spots & Spacer MBP Flaw**: [LLVM Analyzer RFC](https://discourse.llvm.org/t/analyzer-rfc-taming-z3-query-times/79520) documented `60+ min` Z3 hangs barely incrementing `rlimit`; [Tsukada & Unno (PLDI'24)](https://www.riec.tohoku.ac.jp/~unno/papers/pldi2024.pdf) proved Spacer's LIA MBP is refutationally incomplete. |
| **Bitwuzla (`0.7`–`0.9.1` & `SPFD` 2026)** | Dominant `QF_BV` / `QF_ABV` / `QF_FP` / quantified-BV architecture: **`5.1x` faster than Z3** and **`2.85x` faster than cvc5** across `140,438` benchmarks ([CAV'23](https://cs.stanford.edu/~preiner/talks/Preiner-CAV23.pdf), [SMT-COMP'24](https://bitwuzla.github.io/data/smtcomp2024/paper.pdf), [SMT-COMP'25](https://bitwuzla.github.io/data/smtcomp2025/paper.pdf)); `>=33`-bit BV arithmetic CEGAR ([CAV'24](https://bitwuzla.github.io/data/NiemetzPZ-CAV24.pdf)); `PropEngine` local search ([FMCAD'20](https://cs.stanford.edu/~niemetz/publications/2020/NiemetzPreiner-FMCAD20.pdf)); `Bitwuzla-SPFD` `tnum`+interval feasible-domain preprocessor ([Zenodo 2026](https://zenodo.org/records/20637194)). | 1. **No `QF_LIA` / `QF_NIA` Theory**: Cannot solve Nitpick's `8,133` unbounded integer obligations without `int2bv` truncation (unsound for `4,096`-bit `Int` bounds). 2. **Published Width-1 (`n=1`) IC Flaw**: [Truong et al.](https://easychair.org/publications/paper/MjQR/open) proved 3 of the 160 published FMCAD'20 Invertibility Conditions are invalid at bit-width `n = 1` unless special-cased. 3. **Heavy C++17 / GMP Coupling**: Not written in a zero-libc self-verified language. |
| **CaDiCaL `2.x` & Kissat `3.x`/`4.x`** | Modern CDCL gold standard: Focused/Stable phase alternation, Target/Best phases + integer `mems` ticks ([POS'20](https://fmv.jku.at/papers/BiereFleury-POS20.pdf)), multi-tier vivification ([POS'25](https://cca.informatik.uni-freiburg.de/biere/talks/Biere-POS25-talk.pdf)), Lazy Strong Chronological Backtracking ([SAT'24](https://arxiv.org/html/2501.07457v1)), and CaDiCaL 2.0 native `LRAT` tracing with `~0.3%` disabled / `~5%` enabled overhead ([CAV'24](https://cca.informatik.uni-freiburg.de/papers/BiereFallerFazekasFleuryFroleyksPollitt-CAV24.pdf), [SAT'23](https://m-fleury.github.io/ox-hugo/PolittFleuryBiere-SAT2023.pdf)). | Pure propositional CNF engines; traditional C/C++ implementations use `double` floating-point VSIDS decay, risking subtle cross-ISA FPU rounding drift unless replaced by fixed-point integer scores. |
| **Lean 4 (`bv_decide`) & cvc5 (`CPC` / `Ethos`)** | End-to-end kernel-checked proofs! Lean 4 reflects AIG bit-blasting + CaDiCaL `LRAT` certificates inside the kernel ([`BVDecide.LRAT.Checker`](https://lean-lang.org/doc/api/Std/Tactic/BVDecide/LRAT/Checker.html)); cvc5 emits fine-grained `Alethe` ([PxTP'21](https://www.hanielbarbosa.com/papers/pxtp2021.pdf)) and `CPC` checked by `Ethos` at `0.1x–1x` solve time ([IJCAR'26](https://www.schurr.io/pubs/ijcar2026.pdf)). | 1. **Proof-Term Memory Explosion**: `LRAT-Catcher` ([arXiv:2607.00815](https://arxiv.org/html/2607.00815v1), July 2026) documented that Lean 4's `lrat_proof` macro consumed **`36.6 GB` of RAM on a `6.5 MB` LRAT certificate** due to syntax-tree elaboration. 2. **Hardware TCB Gaps**: [arXiv:2612.19369](https://arxiv.org/html/2612.19369v1) (Dec 2026) highlighted unverified FFI boundaries when invoking external C++ CaDiCaL processes. |
| **ESBMC, CBMC/Kani & Alive2 (`v20`/`v21`)** | ESBMC's 3-step `k`-induction + interval invariant injection ([TACAS'19](https://ssvlab.github.io/lucasccordeiro/papers/tacas2019_2.pdf), [2026 Survey](https://arxiv.org/html/2605.26169v2)); CBMC's `(obj_id, offset)` pointer model ([arXiv:2302.02384](https://arxiv.org/html/2302.02384v1)); Alive2's `(val, poison)` + `undef`/`freeze` LLVM IR refinement ([PLDI'21](https://users.cs.utah.edu/~regehr/alive2-pldi21.pdf), [Alive2](https://github.com/AliveToolkit/alive2)). | ESBMC struggles on deep loops when `k`-induction lacks auxiliary octagonal invariants; CBMC bit-blasts unbounded arithmetic eagerly; Alive2 links against C++ Z3 and suffers Z3 timeouts on wide vector/division IR and edge cases like `#1439` (`va_copy`). |

## 3. Eight Concrete Ways `NPKProve` Does Better

1. **Zero-Float, Alpha-Canonical, Tick-Deterministic Architecture (Defeating Mariposa & `rlimit` Hangs)**:
   - Every heuristic inside `NPKProve`—EVSIDS activity rescaling, VMTF queue timestamps, `Q32.32` fast/slow LBD EMAs, Luby restarts, `PropEngine` score weights, and `TickBudget` charges—uses **100% deterministic integer arithmetic** (`0` `float`/`double` instructions in `src/sat/*`, `src/arith/*`, `src/bv/*`).
   - In `--canonicalize` mode (enabled by default for `nitpick` and `arbiter`), Layer-0 sorts commutative/associative children by structural Merkle hash and alpha-normalizes local variable indices by canonical DFS traversal order, making solver behavior **invariant to identifier renaming and assertion permutation**!
   - Every loop across every subsystem—including parser, simplifier, AIG rewriter, `PropEngine`, Simplex pivot, Gomory cut, and `E-matching`—charges `TickBudget` (`max_ticks`), guaranteeing crisp, reproducible termination with **zero uncounted `rlimit` blind spots**.

2. **Mandatory Dual-Binary Self-Certification (`npkprove` + `<1,500`-LOC `npkprove-kernel`)**:
   - Most SMT solvers treat proof production as a slow, optional research flag (often incompatible with preprocessing). In `NPKProve`, **every preprocessing rewrite, theory conflict lemma, and CDCL conflict emits an inline proof step**, and `npkprove-kernel` is built first in Stage 1 (`WP-05`).
   - **Zero Silent Soundness Bugs**: Before `npkprove` is allowed to print `unsat` in `nitpick`, `arbiter`, or `--certify` mode, the in-memory `LRAT` + Farkas + Congruence + BitBlast certificate must pass `npkprove-kernel`. Before `npkprove` prints `sat`, the candidate assignment is evaluated directly on the **original unrewritten input AST** using exact `BigInt`/`BV` semantics; any mismatch returns `unknown (:reason-unknown model-check-failed)` (or `EXIT_DEFECT = 3` in strict CI) rather than emitting a false verdict.

3. **Streaming `O(|clauses|)` Binary `LRAT` + Native `nlean` Zero-Copy Bridge**:
   - Applying the July 2026 `LRAT-Catcher` lesson ([arXiv:2607.00815](https://arxiv.org/html/2607.00815v1)), `npkprove-kernel` and `npkprove nlean-bridge` never materialize a proof AST in memory. Proof steps stream in compact LEB128 binary `LRAT` + tagged theory-lemma records (`Alethe-NPK`), checked in `O(|active_clauses|)` flat arena memory with zero GC pressure and zero C++ FFI boundary (`npkprove` and `nlean` are both pure Nitpick!).

4. **Direct Nitpick Obligation Protocol + `.npk` Source-Level Counterexample Repair**:
   - Instead of spawning thousands of fresh Z3 processes and re-parsing ASCII headers, `npkprove nitpick <obls_dir>` ingests `index.txt` + `rows.txt` natively, shares common `define-fun` (`npk_sdiv`/`npk_srem`) and type environments, and translates any `sat` counterexample + minimal `:named` unsat core (`h1..hN`, `oK`) directly into an actionable Nitpick diagnostic showing concrete failing variable values at `file.npk:line:col` and the exact `requires` / `invariant` / `decreases` guard needed to discharge it.

5. **3-Tier Exact Integer Engine (`SafeI64` -> Arena `BigInt`/`SafeRat` -> Certified `LIA`)**:
   - Tailored specifically to Nitpick's `98.3%` integer workload: `99%+` of Simplex pivots execute in `i64`/`i128`-overflow-checked `SafeI64` hardware registers (`0` heap allocations), promoting transparently on overflow to arena `BigInt`/`SafeRat` slices (`4,096`-bit `2^n` support, `0` `libgmp`), with every `LIA` cut/branch emitting an exact integer Farkas + `ceil_sub` step (eliminating STORM-class float cut bugs).

6. **Bitwuzla-SPFD 4-Layer `QF_BV` with Width-1-Corrected `PropEngine` & `>=33`-Bit CEGAR**:
   - Combines 2026 `Bitwuzla-SPFD` `tnum` (`value & mask == 0`) + wrapped interval domain propagation, `FMCAD'20` `PropEngine` local search patched with Truong et al.'s `n = 1` Invertibility Condition fixes, hash-consed AIG + polarity Tseitin CNF, and `CAV'24` `>=33`-bit lazy `bvmul`/`bvudiv`/`bvurem` CEGAR—plus native `(_ int2bv W)` / `bv2nat` bridging for Nitpick's mixed `(set-logic ALL)` bitwise obligations.

7. **NIKOS-Seeded `k`-Induction & IC3/PDR with Sound PLDI'24 MBP (`npkprove bmc`)**:
   - Bridges abstract interpretation and model checking: `npkprove bmc` imports octagonal/interval invariants (`var-pack-dbm-congruence`) directly into `k`-induction inductive steps and IC3 Frame `F_1`, pairs CBMC's `(MemObjId, offset)` memory model with Nitpick's `no-wildx` ownership guarantees, and implements Tsukada & Unno's (`PLDI'24`) complete LIA Model-Based Projection so CHC solving never hits Spacer's MBP completeness gap.

8. **Zero-C++ LLVM 20 IR Translation Validator (`npkprove equiv`)**:
   - Gives the Nitpick project its own native Alive2 equivalent for LLVM `20.1.8` (`(value, poison_mask)`, `undef` witnesses, `freeze`, exact memory refinement), validating `npkc` and `npkcee` passes in CI without building a C++20 Alive2+Z3 stack.

## 4. How `NPKProve` Stress-Tests the Nitpick Compiler (`npkc`)

| `NPKProve` Subsystem | Nitpick (`npkc` + `NIKOS`) Compiler Feature Stress-Tested |
| :--- | :--- |
| `src/sat/watcher.npk` & `clause_arena.npk` | High-density mutable slice indexing (`uint32[]`, `Lit[]`), 2-watched-literal in-place compaction loops with `decreases` termination proofs, and zero-wild-leak arena growth. |
| `src/bigint/safe_i64.npk` & `limbs.npk` | `int64` / `uint64` / `int128` overflow boundary checks (`overflow`, `shift-range`, `div-zero`, `div-min`), limb carry propagation, and Stein binary GCD `decreases` measures. |
| `src/bv/spfd_tnum.npk` & `prop_ic_n1.npk` | Exhaustive `pick` pattern matching over 45+ `BvOp` enum variants, bitwise `~`/`&`/`|`/`^`/shift encodings (`(set-logic ALL)` `int2bv`/`bv2nat` obligations in `smt_encode.npk`!). |
| `src/kernel/lrat_stream.npk` | Streaming `sys` `read`/`write` byte-ring buffers, LEB128 varint decoding without out-of-bounds reads, and proving `npkprove-kernel` `100%` `SAFE` (`0` open obligations, `0` NIKOS warnings). |
| **Stage 6 Self-Proof Fixed Point** | `npkc --obligations` emits `~4,000+` proof obligations for `npkprove` itself, and **`npkprove` discharges `100%` of its own compiler obligations** certified by `npkprove-kernel`! |

## 5. Frozen `16`-Port Interface Contract Table (`PORT-01`..`PORT-16`)

Every cross-track module boundary is frozen in `src/contracts/*.npk` during Stage 0 (`WP-01`..`WP-04`) and provided by a single owning Work Package:

| Port ID | Subsystem Boundary | Owner WP | Contract Surface (`src/` Path) |
| :--- | :--- | :--- | :--- |
| `PORT-01` | Core Handles, Arena, `TickBudget` & Diagnostics | `WP-02` | `src/contracts/handles.npk` |
| `PORT-02` | 22 Nitpick Obligation Kinds, Verdicts & CLI Flags | `WP-03` | `src/contracts/nitpick_obls.npk` |
| `PORT-03` | Zero-Float CDCL Primitives (`Lit`, `Q32.32` EMA, `Luby`) | `WP-04` | `src/contracts/cdcl_types.npk` |
| `PORT-04` | Trusted Proof Kernel (`LRAT` + `Alethe-NPK` Checker) | `WP-05` | `src/kernel/kernel_api.npk` |
| `PORT-05` | SMT-LIB2 v2.6 Lexer, Parser & Alpha-Canonical Term DAG | `WP-09` | `src/smt2/ast_dag.npk` |
| `PORT-06` | Nitpick `index.txt`/`rows.txt`/`.t2.smt2` Reader & P-7 Driver | `WP-12` | `src/nitpick/obl_manifest.npk` |
| `PORT-07` | Zero-Float CDCL SAT Solver + Incremental `constrain()` + LRAT | `WP-18` | `src/sat/cdcl_solver.npk` |
| `PORT-08` | `SafeI64` -> Arena `BigInt` / `SafeRat` Exact Math | `WP-21` | `src/bigint/rationals.npk` |
| `PORT-09` | Proof-Producing `QF_UF` Congruence Closure (`LCA` Forest) | `WP-24` | `src/euf/cc_solver.npk` |
| `PORT-10` | Certified `QF_LRA`/`QF_LIA`/`QF_NIA` Simplex, Cuts & `npk_sdiv` | `WP-30` | `src/arith/lia_solver.npk` |
| `PORT-11` | 4-Layer Bitwuzla-SPFD `QF_BV` + `int2bv`/`bv2nat` Bridge | `WP-37` | `src/bv/bv_solver.npk` |
| `PORT-12` | Lazy `QF_ABV`/`QF_AUFLIA` Arrays + SymFPU `QF_FP` + `MBQI` | `WP-41` | `src/theories/combined_theories.npk` |
| `PORT-13` | Nelson-Oppen / Delayed Theory Combination (`DTC`) & Model Audit | `WP-43` | `src/dpll_t/orchestrator.npk` |
| `PORT-14` | BMC + `k`-Induction + NIKOS-Seeded IC3/PDR CHC Engine | `WP-46` | `src/bmc/bmc_pdr.npk` |
| `PORT-15` | LLVM 20 IR Alive2-Grade Poison/Undef Equivalence Validator | `WP-48` | `src/equiv/llvm_refinement.npk` |
| `PORT-16` | Streaming `nlean` Binary Tactic & Proof-Stub Bridge | `WP-49` | `src/nlean/tactic_bridge.npk` |
