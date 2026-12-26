# Spec 05 — Multi-Oracle Differential Verification, Fuzzing & The 6-Rung Trophy Ladder

## 1. Zero-Trust Four-Oracle Verification Architecture

To uphold `safety > correctness > performance > all else` and ensure `NPKProve` can eventually replace Z3 `4.16.0` with **higher** assurance than Z3 itself:

1. **Oracle 1 — Mandatory Self-Certification (`npkprove-kernel` + Unrewritten AST Model Evaluator)**:
   - `100%` of `unsat` verdicts must pass `npkprove-kernel` (`LRAT` + `RULE_FARKAS` + `RULE_LIA_CEIL_DIV` + `RULE_EUF_CONG` + `RULE_BV_BLAST` + `RULE_ARRAY_AX`).
   - `100%` of `sat` verdicts must evaluate to `true` on every original assertion in the **unrewritten** input AST using exact `BigInt`/`BV`/`FP` evaluators.
   - Any failure of either check is a hard CI failure (`EXIT_DEFECT = 3`).
2. **Oracle 2 — Differential Shadow Arbiter against Z3 `4.16.0` (`npkprove arbiter`)**:
   - Runs every obligation query through both `npkprove` and pinned Z3 `4.16.0` (`sha256: 9a1657b3...`).
   - Outcome matrix:
     - `(unsat, unsat)` or `(sat, sat)` -> **AGREE** (with `npkprove` additionally supplying a machine-checked proof or audited model!).
     - `(unsat, unknown)` or `(sat, unknown)` -> **`NPKProve` Win** (Z3 hit `rlimit=20000000`, whereas `NPKProve`'s `npkprove-kernel` independently proved `NPKProve`'s verdict sound!).
     - `(unknown, unsat)` or `(unknown, sat)` -> **Completeness/Performance Gap Logged** (non-soundness regression tracked on dashboard).
     - `(unsat, sat)` or `(sat, unsat)` -> **CRITICAL SOUNDNESS ALARM (`EXIT_DEFECT = 3`)**: Because `npkprove` self-certifies both `unsat` and `sat`, any `sat`/`unsat` disagreement immediately isolates either a bug in `npkprove-kernel`/AST-evaluator or a genuine Z3 soundness bug, and auto-triggers delta-debugging (`ddsmt`-style AST reducer)!
3. **Oracle 3 — Mariposa 4-Perturbation Stability Gate (`tests/mariposa_stability.py`)**:
   - Following Zhou et al. ([FMCAD'23](https://repositum.tuwien.at/bitstream/20.500.12708/188825/1/Zhou-2023-Mariposa%20Measuring%20SMT%20Instability%20in%20Automated%20Program%20Verific...-vor.pdf)), mutates `500+` Nitpick obligations across `60` perturbation trials each:
     1. Symbol alpha-renaming (`|x.1|` -> `|sym_98412|`);
     2. Assertion order permutation;
     3. Commutative operand flipping (`a + b` -> `b + a`);
     4. Random seed sweep (`seed = 0..15`).
   - **Hard Gate**: Under `--canonicalize` (`seed = 0`), perturbations (1)–(3) must achieve **`0.00%` verdict instability and `0` tick delta**; across seed sweeps (4), overall verdict instability must be **`< 0.2%`** (`>13x` more stable than Z3's `2.6%` Mariposa baseline!).
4. **Oracle 4 — OpFuzz + STORM Grammar & Mutation Fuzzer (`tests/opfuzz_storm_fuzzer.py`)**:
   - Implements Winterer et al.'s ([OpFuzz](https://arxiv.org/html/2004.08799v4)) type-preserving operator mutation + STORM's ([arXiv:2004.05934](https://arxiv.org/pdf/2004.05934)) satisfiable-seed assertion splitting across `QF_LIA`, `QF_NIA`, `QF_BV` (explicitly stressing `BitVec(1)`, `BitVec(33)`, `BitVec(64)`, `BitVec(4096)`), `QF_ABV`, and `QF_FP`.

## 2. The 6-Rung Trophy Verification Ladder

| Rung | Target Benchmark Corpus | Mandatory Pass Criterion |
| :--- | :--- | :--- |
| **Rung 1** | **Propositional SAT & `LRAT` Kernel Corpus** (`1,000+` SAT-COMP crafted/circuit/PHP/Tseitin CNFs + corrupted proof negative suite) | `100%` verdict parity with CaDiCaL/Z3; `100%` of UNSAT proofs pass `npkprove-kernel` and external `lrat-check`; `100%` of corrupted proofs rejected (`EXIT_FALSIFIED = 1`). |
| **Rung 2** | **Nitpick Runtime Floor (`runtime/npkrt.obligations` — `408` rows)** (`347` `int` + `14` `bv` + `14` `fp` `@fmod`/`@fmodf` + `26` `floor-model` `QF_LIA` + `7` `budget`) | `375/375` discharged `int`/`floor-model` + `14/14` `bv` + `14/14` `fp` rows discharged with certified `npkprove-kernel` proofs (`0` `sat`/`unsat` divergence vs Z3 `4.16.0`). |
| **Rung 3** | **Full Nitpick Compiler & Native Toolchain Corpus** (`nitpick.obligations` `10,465` rows + `npkasm`, `npkld`, `npkmake`, `npkcee`, `noom`, `nitgb` obligations) | Drop-in `npkg verify` P-7 pass (`0` verdict regressions vs Z3 `4.16.0`, `< 0.2%` Mariposa seed instability, actionable `.npk` counterexample diagnostics on open rows). |
| **Rung 4** | **"Proving the Prover" Self-Hosting Fixed Point** (`npkc --obligations` run on `npkprove` + `npkprove-kernel` `.npk` source code) | `npkprove` discharges `100%` of `npkprove-kernel`'s and `npkprove`'s own safety & termination obligations with **`0` Z3 invocations**; NIKOS proves `npkprove-kernel` `SAFE` (`0` warnings). |
| **Rung 5** | **LLVM 20 `equiv` + `bmc` (`k`-Induction & NIKOS-Seeded PDR) Trophy** | `npkprove equiv` validates `100+` `npkc` & `npkcee` `-O0` vs `-O2` functions (catching planted NSW/shift-poison bugs); `npkprove bmc --kinduction --pdr` proves unbounded safety on arena/ring-buffer/`tnum` loops. |
| **Rung 6** | **Full Z3 Retirement & `nlean` Tactic Cutover** | `nitpick.toml` `[verify]` switches default solver to `npkprove` (zero external dependencies outside LLVM); `nlean` `@[decide_bv]` & `@[omega_npk]` verify `100%` of test theorems in `O(|clauses|)` memory. |
