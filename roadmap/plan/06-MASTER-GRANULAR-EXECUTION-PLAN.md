# Spec 06 — `NPKProve` Master Granular Execution Plan (`56` WPs, `16` Ports, `36` Gates)

## 1. Execution Topologies: 8-Way Parallel Swarm OR Single-Writer

This plan supports two drop-in execution schedules over the exact same `56` Work Packages (`WP-00`..`WP-55`):
1. **Multi-Agent Swarm Schedule (`8` Zero-Collision Parallel Tracks `A..H`)**:
   - **Stage 0 (`WP-00`..`WP-04`)**: Sequential contract & Phase-0 seed freeze.
   - **Stage 1 (`WP-05`)**: Sequential Trusted Proof Kernel (`npkprove-kernel`) TCB gate.
   - **Stages 2–4 (`WP-06`..`WP-49`)**: **8 parallel tracks (`Tracks A..H`)** owning **strictly disjoint `src/` file paths** (`0` file or directory prefix collisions, machine-verified by `check_npkprove_plan.py`).
   - **Stages 5–6 (`WP-50`..`WP-55`)**: Unified CLI convergence, `arbiter` shadow sweeps, Mariposa/OpFuzz fuzzing, self-proof fixed point, and Z3 retirement cutover.
2. **Single-Writer Linear Schedule**:
   - Execute cleanly in numerical topological order `WP-00 -> WP-01 -> ... -> WP-55`, reaching a working SAT+LRAT prover at `WP-18`, a full Nitpick `QF_LIA`/`QF_NIA` drop-in Z3 replacement at `WP-30`, full Bitwuzla-grade `QF_BV`/`QF_ABV`/`QF_FP` at `WP-43`, BMC/PDR/Alive2/`nlean` at `WP-49`, and self-hosted Z3 retirement at `WP-55`.
- **Estimated Total Codebase Size**: `~16,500–22,000` LOC of `--extra-picky=no-wildx` `.npk` (`< 1,500` LOC in `src/kernel/*` TCB) + `~3,000` LOC Python 3 differential/fuzzing harnesses.

## 2. Master Work-Package Table (`WP-00`..`WP-55`)

| WP ID | Stage / Track | Model Tier | Owned Paths | Ports (`Consumes -> Provides`) | Deliverable & Verification Gates |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `WP-00` | `Stage 0` | `TIER-S` | `scripts/build.sh`, `nitpick.toml` | `NONE -> NONE` | Out-of-tree `npkc --extra-picky=no-wildx` -> `opt -O2` -> `llc` -> `ld.lld -static` build & NIKOS runner (`AT-01`). |
| `WP-01` | `Stage 0` | `TIER-M` | `src/session/arena_pool.npk` | `NONE -> NONE` | Single `Session` container, geometric flat byte/word arenas, and monotonic `sys` I/O ring buffers (`AT-01`). |
| `WP-02` | `Stage 0` | `TIER-M` | `src/contracts/handles.npk` | `NONE -> PORT-01` | Frozen `int64`-backed handles (`FileId`..`MemObjId`) with `0i64` `NO_*` sentinels (`AT-01`, `AT-02`). |
| `WP-03` | `Stage 0` | `TIER-M` | `src/contracts/nitpick_obls.npk` | `PORT-01 -> PORT-02` | Frozen 22 Nitpick `ObKind` variants (`smt_kinds.npk` parity), `SmtLogic`, `SolverVerdict`, `CertFormat`, `DiagSeverity` (`AT-02`). |
| `WP-04` | `Stage 0` | `TIER-H` | `src/contracts/cdcl_types.npk`, `src/contracts/bv_tnum.npk`, `src/contracts/proof_kernel.npk` | `PORT-01 -> PORT-03` | Zero-float `Lit`, `Q32.32` integer EMA, `LubyState`, `TickBudget`, `Tnum64`, seed RUP/Farkas kernel (`AT-02`, `AT-03`). |
| `WP-05` | `Stage 1` | `TIER-H` | `src/kernel/lrat_stream.npk`, `src/kernel/alethe_rules.npk`, `src/kernel/kernel_api.npk`, `src/bin/npkprove_kernel.npk` | `PORT-01, PORT-02, PORT-03 -> PORT-04` | `<1,500`-LOC streaming binary/ASCII `LRAT` + `Alethe-NPK` (`FARKAS`, `CEIL_DIV`, `EUF_CONG`, `BV_BLAST`, `ARRAY_AX`) checker (`AT-04`, `AT-05`). |
| `WP-06` | `Stage 2 / Track A` | `TIER-M` | `src/smt2/lexer.npk` | `PORT-01, PORT-02 -> NONE` | Zero-copy SMT-LIB2 v2.6 lexer (`\|name.k\|` quoted symbols, `#b`/`#x` literals, `4,096`-bit decimals, comments) (`AT-06`). |
| `WP-07` | `Stage 2 / Track A` | `TIER-M` | `src/smt2/sorts_syms.npk` | `PORT-01, PORT-02 -> NONE` | Parametric sort table (`Bool`, `Int`, `Real`, `BitVec(W)`, `FP(E,S)`, `Array(I,V)`) & scoped symbol table (`let`, `define-fun`) (`AT-06`). |
| `WP-08` | `Stage 2 / Track A` | `TIER-H` | `src/smt2/parser.npk` | `PORT-01, PORT-02 -> NONE` | Iterative explicit-stack SMT-LIB2 command/term parser (`:named`, `(_ int2bv W)`, `bv2nat`, `push`/`pop`, `check-sat`) (`AT-06`, `AT-07`). |
| `WP-09` | `Stage 2 / Track A` | `TIER-H` | `src/smt2/ast_dag.npk`, `src/smt2/canonicalize.npk` | `PORT-01, PORT-02 -> PORT-05` | Maximal-sharing hash-consed Term DAG + Mariposa-proof alpha-canonical structural Merkle ordering (`AT-07`, `AT-08`). |
| `WP-10` | `Stage 2 / Track B` | `TIER-M` | `src/nitpick/p7_cli.npk` | `PORT-01, PORT-02, PORT-05 -> NONE` | 100% drop-in Z3 P-7 CLI (`-version`, `-smt2`, `rlimit=`, `smt.random_seed=`, `lp.dio=false`, `(get-model)`, `(get-unsat-core)`) (`AT-09`). |
| `WP-11` | `Stage 2 / Track B` | `TIER-M` | `src/nitpick/source_explain.npk` | `PORT-01, PORT-02, PORT-05 -> NONE` | `.npk` counterexample & minimal `:named` unsat-core mapper suggesting `requires`/`invariant`/`decreases` repairs (`AT-10`). |
| `WP-12` | `Stage 2 / Track B` | `TIER-M` | `src/nitpick/obl_manifest.npk` | `PORT-01, PORT-02, PORT-05 -> PORT-06` | Direct Nitpick `index.txt` + 12-column `rows.txt` + Tier-2 `.t2.smt2` batch loader (`AT-09`, `AT-10`). |
| `WP-13` | `Stage 2 / Track C` | `TIER-H` | `src/sat/clause_arena.npk`, `src/sat/watcher.npk` | `PORT-01, PORT-03 -> NONE` | Flat `uint32[]` clause arena + inline binary watch fast-path + blocking-literal 2-watched-literal BCP (`AT-11`). |
| `WP-14` | `Stage 2 / Track C` | `TIER-H` | `src/sat/analyze_1uip.npk` | `PORT-01, PORT-03, PORT-04 -> NONE` | `1-UIP` conflict analysis, iterative stamp clause minimization, `OTFS`, `LSCB`, and inline `LRAT` chain emission (`AT-11`, `AT-12`). |
| `WP-15` | `Stage 2 / Track C` | `TIER-M` | `src/sat/decide_phases.npk` | `PORT-01, PORT-03 -> NONE` | Focused/Stable mode switcher, VMTF queue, integer EVSIDS max-heap, Target/Best phases, `WalkSAT` rephasing (`AT-12`). |
| `WP-16` | `Stage 2 / Track C` | `TIER-H` | `src/sat/tier_reduce.npk`, `src/sat/vivify.npk` | `PORT-01, PORT-03, PORT-04 -> NONE` | 3-tier (`CORE`/`TIER1`/`TIER2`) reduction with `LRAT` `d` steps + Kissat POS'25 multi-tier vivification (`AT-13`). |
| `WP-17` | `Stage 2 / Track C` | `TIER-H` | `src/sat/bve_probe.npk` | `PORT-01, PORT-03, PORT-04 -> NONE` | Proof-producing Bounded Variable Elimination (`BVE` + RAT witnesses + reconstruction stack) & failed-literal probing (`AT-13`). |
| `WP-18` | `Stage 2 / Track C` | `TIER-H` | `src/sat/cdcl_solver.npk` | `PORT-01, PORT-03, PORT-04 -> PORT-07` | Full CDCL solver API with CaDiCaL 2.0 incremental `constrain()`, assumption cores, and DPLL(T) propagator hooks (`AT-11`..`AT-14`). |
| `WP-19` | `Stage 2 / Track D` | `TIER-M` | `src/bigint/safe_i64.npk` | `PORT-01 -> NONE` | Hardware `i64`/`i128`-widened overflow-checked arithmetic & Stein binary `gcd64` fast-path (`AT-15`). |
| `WP-20` | `Stage 2 / Track D` | `TIER-H` | `src/bigint/limbs.npk` | `PORT-01 -> NONE` | Arena `uint32[]` arbitrary-precision `BigInt` (`add`, `sub`, `mul`, Knuth `div_rem`, shifts, `4,096`-bit decimal parser) (`AT-15`). |
| `WP-21` | `Stage 2 / Track D` | `TIER-H` | `src/bigint/rationals.npk` | `PORT-01 -> PORT-08` | Unified 16-byte `SafeRat` (`SmallRat` inline fast-path -> `BigRat` seamless promotion) + symbolic `eps` infinitesimals (`AT-15`, `AT-16`). |
| `WP-22` | `Stage 2 / Track D` | `TIER-M` | `src/euf/union_find.npk`, `src/euf/sig_table.npk` | `PORT-01, PORT-05 -> NONE` | Curried `App(a, b)` congruence graph, backtrackable union-find, and hash-consed signature table (`AT-17`). |
| `WP-23` | `Stage 2 / Track D` | `TIER-H` | `src/euf/proof_forest.npk` | `PORT-01, PORT-04, PORT-05 -> NONE` | Uncompressed directed equality proof-forest + iterative `LCA` minimal explanation & `RULE_EUF_CONG` emitter (`AT-17`). |
| `WP-24` | `Stage 2 / Track D` | `TIER-H` | `src/euf/cc_solver.npk` | `PORT-01, PORT-04, PORT-05, PORT-07 -> PORT-09` | Incremental DPLL(T) `QF_UF` theory solver with theory propagation and diseq conflict lemmas (`AT-17`, `AT-18`). |
| `WP-25` | `Stage 2 / Track E` | `TIER-M` | `src/arith/idl_bellman.npk` | `PORT-01, PORT-04, PORT-08 -> NONE` | Difference-logic (`QF_IDL` `x - y <= c`) negative-cycle fast-path emitting instant `1`-weight `RULE_FARKAS` proofs (`AT-19`). |
| `WP-26` | `Stage 2 / Track E` | `TIER-H` | `src/arith/tableau_csr.npk` | `PORT-01, PORT-08 -> NONE` | Dynamic sparse row/column CSR/CSC `SafeRat` Simplex tableau (`s_i = sum A_{ij} x_j`) with zero-copy `push`/`pop` bounds (`AT-20`). |
| `WP-27` | `Stage 2 / Track E` | `TIER-H` | `src/arith/dual_simplex.npk` | `PORT-01, PORT-04, PORT-08 -> NONE` | `CAV'06` Dual Simplex (`pivot_and_update`, Bland anti-cycling, unate bound propagation, exact `RULE_FARKAS` extractor) (`AT-20`). |
| `WP-28` | `Stage 2 / Track E` | `TIER-H` | `src/arith/lia_cuts_bnb.npk` | `PORT-01, PORT-04, PORT-07, PORT-08 -> NONE` | Exact `SafeRat` Gomory cuts, Diophantine row-GCD infeasibility (`RULE_LIA_CEIL_DIV`), and certified Branch-and-Bound (`AT-21`). |
| `WP-29` | `Stage 2 / Track E` | `TIER-H` | `src/arith/nia_sdiv.npk` | `PORT-01, PORT-04, PORT-05, PORT-08 -> NONE` | `QF_NIA` incremental linearization (sign/monotonicity/tangent lemmas) + exact Nitpick `npk_sdiv`/`npk_srem` lowering (`AT-22`). |
| `WP-30` | `Stage 2 / Track E` | `TIER-H` | `src/arith/lia_solver.npk` | `PORT-04, PORT-05, PORT-07, PORT-08 -> PORT-10` | Unified incremental `QF_LRA`/`QF_LIA`/`QF_NIA` theory solver discharging `98.3%` of Nitpick's encoded obligations (`AT-19`..`AT-22`). |
| `WP-31` | `Stage 3 / Track F` | `TIER-H` | `src/bv/rewrite_rules.npk` | `PORT-01, PORT-04, PORT-05 -> NONE` | Layer-0: 200+ proof-producing Bitwuzla algebraic, slice-extract, and two's-complement BV normalization rules (`AT-23`). |
| `WP-32` | `Stage 3 / Track F` | `TIER-H` | `src/bv/spfd_tnum.npk` | `PORT-01, PORT-05, PORT-08 -> NONE` | Layer-1: `Bitwuzla-SPFD` (2026) arbitrary-width `TnumW` (`val & mask == 0`) + wrapped signed/unsigned interval propagator (`AT-23`). |
| `WP-33` | `Stage 3 / Track F` | `TIER-H` | `src/bv/prop_ic_n1.npk`, `src/bv/prop_search.npk` | `PORT-01, PORT-03, PORT-05 -> NONE` | Layer-2: `FMCAD'20` `PropEngine` local search with Truong et al.'s `n = 1` width-1 Invertibility Condition fixes (`AT-24`). |
| `WP-34` | `Stage 3 / Track F` | `TIER-H` | `src/bv/aig_dag.npk`, `src/bv/tseitin_cnf.npk` | `PORT-01, PORT-04, PORT-07 -> NONE` | Layer-3: Structural-hashed AIG + 2-level truth-table rewriting + Plaisted-Greenbaum Tseitin CNF & `RULE_BV_BLAST` (`AT-25`). |
| `WP-35` | `Stage 3 / Track F` | `TIER-H` | `src/bv/cegar_wide.npk` | `PORT-01, PORT-05, PORT-07, PORT-09 -> NONE` | Layer-4: Bitwuzla `CAV'24` `>=33`-bit lazy `bvmul`/`bvudiv`/`bvurem` CEGAR abstraction & on-demand bit-blasting (`AT-25`). |
| `WP-36` | `Stage 3 / Track F` | `TIER-H` | `src/bv/int_bv_bridge.npk` | `PORT-05, PORT-07, PORT-10 -> NONE` | Exact `(_ int2bv W)` and `bv2nat` linear-bit linking bridge for Nitpick `(set-logic ALL)` bitwise obligations (`AT-26`). |
| `WP-37` | `Stage 3 / Track F` | `TIER-H` | `src/bv/bv_solver.npk` | `PORT-04, PORT-05, PORT-07, PORT-09, PORT-10 -> PORT-11` | Unified 4-layer `QF_BV` + `int2bv` orchestrator balancing `SPFD`, `PropEngine`, `AIG`, and `>=33`-bit CEGAR (`AT-23`..`AT-26`). |
| `WP-38` | `Stage 3 / Track G` | `TIER-M` | `src/theories/lazy_arrays.npk` | `PORT-04, PORT-05, PORT-07, PORT-09 -> NONE` | `JSAT'09` lazy `QF_ABV`/`QF_AUFLIA` array solver (`ROW1`, demand-driven `ROW2` & `EXT` with `RULE_ARRAY_AX`) (`AT-27`). |
| `WP-39` | `Stage 3 / Track G` | `TIER-H` | `src/theories/symfpu_fp.npk` | `PORT-05, PORT-10, PORT-11 -> NONE` | `TACAS'19` SymFPU unpacked IEEE-754 `Float32`/`Float64` word-blaster + `.t2.smt2` `fp.to_real` `@fmod`/`@fmodf` rules (`AT-28`). |
| `WP-40` | `Stage 3 / Track G` | `TIER-H` | `src/theories/ematch_mbqi.npk` | `PORT-05, PORT-07, PORT-09 -> NONE` | Multi-trigger `E-matching` compiler + counterexample-guided `MBQI` quantifier instantiation engine (`AT-29`). |
| `WP-41` | `Stage 3 / Track G` | `TIER-M` | `src/theories/combined_theories.npk` | `PORT-09, PORT-10, PORT-11 -> PORT-12` | Theory dispatcher packaging Arrays, `QF_FP`, and Quantifiers under unified incremental `TheoryPlugin` hooks (`AT-27`..`AT-29`). |
| `WP-42` | `Stage 3 / Track G` | `TIER-H` | `src/dpll_t/model_auditor.npk` | `PORT-04, PORT-05, PORT-08 -> NONE` | Independent exact evaluator checking every candidate `sat` model against the **unrewritten** input AST (`AT-30`). |
| `WP-43` | `Stage 3 / Track G` | `TIER-H` | `src/dpll_t/orchestrator.npk` | `PORT-04, PORT-07, PORT-09, PORT-10, PORT-11, PORT-12 -> PORT-13` | Delayed Theory Combination (`DTC` / polite Nelson-Oppen equality sharing) + mandatory `npkprove-kernel` & model audit gate (`AT-30`). |
| `WP-44` | `Stage 4 / Track H` | `TIER-H` | `src/bmc/mem_obj_model.npk`, `src/bmc/ssa_unwind.npk` | `PORT-05, PORT-13 -> NONE` | LLVM 20 IR / `.npk` SSA loop unwinder + CBMC/Kani `(MemObjId, offset)` capability-disjoint symbolic memory (`AT-31`). |
| `WP-45` | `Stage 4 / Track H` | `TIER-H` | `src/bmc/kinduction.npk`, `src/bmc/nikos_seed.npk` | `PORT-05, PORT-13 -> NONE` | ESBMC 3-step `k`-induction (`Base`, `Forward`, `Step`) + NIKOS octagonal/congruence invariant importer (`AT-31`). |
| `WP-46` | `Stage 4 / Track H` | `TIER-H` | `src/bmc/pdr_mbp.npk`, `src/bmc/bmc_pdr.npk` | `PORT-04, PORT-10, PORT-13 -> PORT-14` | IC3/PDR CHC engine with Farkas interpolation & Tsukada-Unno `PLDI'24` complete LIA Model-Based Projection (`AT-31`, `AT-32`). |
| `WP-47` | `Stage 4 / Track H` | `TIER-H` | `src/equiv/llvm_ir_reader.npk`, `src/equiv/poison_domain.npk` | `PORT-05, PORT-11, PORT-13 -> NONE` | LLVM `20.1.8` textual `.ll` function parser + Alive2 `(val, non_poison)` / `undef` / `freeze` instruction semantics (`AT-33`). |
| `WP-48` | `Stage 4 / Track H` | `TIER-H` | `src/equiv/llvm_refinement.npk` | `PORT-11, PORT-12, PORT-13 -> PORT-15` | `npkprove equiv` `src >= tgt` UB/poison/return/memory refinement prover & counterexample witness printer (`AT-33`). |
| `WP-49` | `Stage 4 / Track H` | `TIER-H` | `src/nlean/tactic_bridge.npk` | `PORT-04, PORT-10, PORT-11, PORT-13 -> PORT-16` | Streaming binary `NLNPK001` `nlean` RPC/batch bridge + backward cone-trimmed `LRAT`/Farkas byte-slice emitter (`AT-34`). |
| `WP-50` | `Stage 5` | `TIER-M` | `src/bin/npkprove_main.npk`, `src/arbiter/shadow_runner.npk` | `PORT-04, PORT-06, PORT-13, PORT-14, PORT-15, PORT-16 -> NONE` | Unified 7-subcommand `npkprove` CLI + `arbiter` Z3 `4.16.0` shadow runner with automatic `ddsmt` query minimizer (`AT-35`). |
| `WP-51` | `Stage 5` | `TIER-M` | `tests/sat_lrat_corpus.py`, `tests/opfuzz_storm_fuzzer.py` | `PORT-04, PORT-07, PORT-13 -> NONE` | Rung-1 `1,000+` CNF/`LRAT` suite + continuous OpFuzz operator-mutation & STORM assertion-splitting fuzzer (`AT-35`). |
| `WP-52` | `Stage 5` | `TIER-M` | `tests/mariposa_stability.py` | `PORT-05, PORT-13 -> NONE` | Mariposa 4-perturbation stability benchmark verifying `0.00%` alpha/shuffle drift & `<0.2%` seed variance (`AT-35`). |
| `WP-53` | `Stage 5` | `TIER-H` | `tests/nitpick_full_corpus.py` | `PORT-06, PORT-13 -> NONE` | Rung-2 (`408` `npkrt.obligations`) + Rung-3 (`10,465` `nitpick.obligations` + native toolchain repos) 100% certified sweep (`AT-35`, `AT-36`). |
| `WP-54` | `Stage 6` | `TIER-H` | `scripts/prove_the_prover.sh` | `PORT-04, PORT-06, PORT-13 -> NONE` | Rung-4 "Proving the Prover" fixed-point gate (`npkprove` discharges `100%` of its own `npkc --obligations` + NIKOS `SAFE`) (`AT-36`). |
| `WP-55` | `Stage 6` | `TIER-M` | `scripts/retire_z3_cutover.sh`, `docs/NPKPROVE-OPERATOR-MANUAL.md` | `PORT-06, PORT-16 -> NONE` | Rung-6 `nitpick.toml` Z3-retirement cutover script, `nlean` integration manual, and complete operator documentation (`AT-36`). |

## 3. Machine-Checkable Acceptance Gates (`AT-01`..`AT-36`)

| Gate ID | Stage | Concrete Pass / Fail Verification Criterion |
| :--- | :--- | :--- |
| `AT-01` | `Stage 0` | `scripts/build.sh` & `phase0-seed/verify_seed.sh` compile `--extra-picky=no-wildx` to zero-libc static ELFs with `-O0 == -O2` stdout parity. |
| `AT-02` | `Stage 0` | `check_npkprove_plan.py` verifies 100% enum/handle parity between `.npk` contracts and `npkprove-contracts.schema.json` across all 22 `ObKind`s. |
| `AT-03` | `Stage 0` | `ikos-analyzer` (`NIKOS`) proves `npk.npkprove_seed.nikos_proof_harness` `SAFE` (`0` unsafe checks, `0` warnings). |
| `AT-04` | `Stage 1` | `npkprove-kernel` stays `< 1,500` LOC, compiles with `0` open `npkc --obligations`, and passes NIKOS `SAFE` with `0` warnings. |
| `AT-05` | `Stage 1` | `npkprove-kernel` verifies `100%` of valid `LRAT` + `Alethe-NPK` test certificates in `O(|active_clauses|)` RAM and rejects `100%` of 50 mutated/corrupted certificates (`EXIT_FALSIFIED = 1`). |
| `AT-06` | `Stage 2` | `src/smt2/*` lexes and parses all `NNNN.smt2` and `NNNN.t2.smt2` files from `nitpick.obligations` and `npkrt.obligations` (`>10,800` queries) with `0` syntax errors and `0` recursion. |
| `AT-07` | `Stage 2` | `4,096`-bit decimal `2^n` constants (`smt_writer.npk:pow2_dec`), `\|name.k\|` symbols, `npk_sdiv`/`npk_srem` `define-fun`s, and `:named` annotations round-trip losslessly. |
| `AT-08` | `Stage 2` | Under `--canonicalize`, alpha-renaming all identifiers and permuting commutative operands yields identical `TermId` Merkle roots. |
| `AT-09` | `Stage 2` | `npkprove -smt2` passes `npkg verify`'s strict P-7 line-count, `-version`, `rlimit=`, and `--explain` protocol tests 1-for-1. |
| `AT-10` | `Stage 2` | `npkprove nitpick` maps planted `overflow`, `bounds`, and `terminate` failures back to exact `.npk` `line:col` counterexamples + contract hints. |
| `AT-11` | `Stage 2` | Binary watch fast-path + blocking-literal BCP + `1-UIP` match CaDiCaL/Z3 `sat`/`unsat` verdicts across `500` SAT-COMP micro/crafted CNFs. |
| `AT-12` | `Stage 2` | Zero `float`/`double` instructions exist in `npkprove`'s emitted LLVM `.ll` (`grep -E "float\|double" == 0` outside `QF_FP` parser constants); `-O0` and `-O2` conflict counts are identical. |
| `AT-13` | `Stage 2` | 3-tier clause deletion, multi-tier vivification, and `BVE` emit valid `LRAT` hints/RAT witnesses verified `100%` by `npkprove-kernel`. |
| `AT-14` | `Stage 2` | Incremental `push`/`pop` & `constrain()` across `50+` sequential `(check-sat)` scopes per file leak `0` stale clauses and extract minimal `:named` unsat cores. |
| `AT-15` | `Stage 2` | `SafeI64` -> `BigInt` boundary fuzzing across `+-2^62`, `+-2^63`, `+-2^128`, and `+-2^4096` matches Python `fractions.Fraction` `100%` across `100,000` random ops. |
| `AT-16` | `Stage 2` | On Nitpick `overflow`/`bounds`/`terminate` `QF_LIA` queries with bounds `<= 2^62`, `SafeRat` allocates `0` overflow `BigInt` limbs on `>=98%` of queries. |
| `AT-17` | `Stage 2` | `QF_UF` proof-forest `LCA` explanations produce minimal conflict clauses whose `RULE_EUF_CONG` steps pass `npkprove-kernel` `100%`. |
| `AT-18` | `Stage 2` | `QF_UF` incremental `push`/`pop` passes `500` SMT-LIB `QF_UF` diamond/congruence benchmarks with `0` Z3 divergences. |
| `AT-19` | `Stage 2` | `QF_IDL` Bellman-Ford negative-cycle fast-path solves difference-logic `bounds`/`terminate` obligations in `< 0.5 ms` median with certified `RULE_FARKAS` proofs. |
| `AT-20` | `Stage 2` | `CAV'06` Dual Simplex with Bland anti-cycling and symbolic `eps` infinitesimals solves `500` `QF_LRA` & `.t2.smt2` queries with `100%` kernel-verified Farkas proofs. |
| `AT-21` | `Stage 2` | Exact `SafeRat` Gomory cuts + Diophantine GCD + Branch-and-Bound pass `1,000` `QF_LIA` benchmarks + STORM regression seeds with `0` soundness bugs. |
| `AT-22` | `Stage 2` | `QF_NIA` + `npk_sdiv`/`npk_srem` discharges all `div-zero`, `div-min`, and constant/bounded nonlinear rows in `nitpick.obligations` & `npkrt.obligations`. |
| `AT-23` | `Stage 3` | Layer-0 BV rewrites + Layer-1 `Bitwuzla-SPFD` `TnumW`/interval propagation preserve `100%` equivalence across `50,000` random concrete witnesses (`BitVec(1..256)`). |
| `AT-24` | `Stage 3` | `PropEngine` local search with Truong et al.'s `n = 1` IC fixes passes exhaustive `BitVec(1)`, `BitVec(2)`, and `BitVec(64)` invertibility checks and finds audited `sat` models. |
| `AT-25` | `Stage 3` | Hash-consed AIG + Plaisted-Greenbaum Tseitin + `>=33`-bit `bvmul`/`bvudiv` CEGAR match Bitwuzla/Z3 across `1,000` `QF_BV` benchmarks (`100%` certified by `npkprove-kernel`). |
| `AT-26` | `Stage 3` | `(_ int2bv W)` / `bv2nat` bridge discharges all `135` `nitpick.obligations` + `16` `npkrt.obligations` `(set-logic ALL)` bitwise obligations with `0` Z3 divergences. |
| `AT-27` | `Stage 3` | Lazy `QF_ABV`/`QF_AUFLIA` arrays (`ROW1`/`ROW2`/`EXT`) pass `500` array benchmarks with `100%` `RULE_ARRAY_AX` kernel verification. |
| `AT-28` | `Stage 3` | SymFPU `QF_FP` + `.t2.smt2` `fp.to_real` discharges all `14/14` `@fmod` / `@fmodf` `runtime/npkrt.obligations` rows + IEEE-754 special-value (`NaN`/`+-0`/`+-Inf`/subnormal) suite. |
| `AT-29` | `Stage 3` | `E-matching` + `MBQI` discharges quantified array/invariant test suite while respecting `TickBudget` determinism (`0` infinite matching loops). |
| `AT-30` | `Stage 3` | `PORT-13` `DPLL(T)` orchestrator enforces mandatory `npkprove-kernel` check on `unsat` and unrewritten-AST evaluation on `sat` (`0` uncertified exits). |
| `AT-31` | `Stage 4` | `npkprove bmc --kinduction` detects planted UAF/OOB bugs (`(MemObjId, offset)`) and proves `k`-inductive loop safety on Nitpick slice/ring-buffer benchmarks. |
| `AT-32` | `Stage 4` | NIKOS-seeded IC3/PDR with Tsukada-Unno `PLDI'24` MBP proves non-`1`-inductive relational loops (`head <= tail <= cap`) and passes PLDI'24 MBP completeness regression tests. |
| `AT-33` | `Stage 4` | `npkprove equiv` validates `100+` `npkc` & `npkcee` `-O0` vs `-O2` LLVM `20.1.8` functions and flags planted invalid `nsw`/`shl`/`undef` optimizations. |
| `AT-34` | `Stage 4` | `npkprove nlean-bridge` verifies `bv_decide` & `omega_npk` goals in streaming `O(|active_clauses|)` RAM (`< 64 MB` on multi-megabyte `LRAT` certificates). |
| `AT-35` | `Stage 5` | `npkprove arbiter`, `mariposa_stability.py` (`0.00%` canonical drift, `< 0.2%` seed variance), and `24h`-equivalent `opfuzz_storm_fuzzer.py` complete with **`0` soundness defects**. |
| `AT-36` | `Stage 6` | **Rung 4 & Rung 6 Cutover**: `npkprove` discharges `100%` of `npkprove` + `npkprove-kernel` + `nitpick` + `npkrt` obligations with `0` Z3 calls, enabling Z3-free `nitpick.toml` verification. |
