# 06 — `npkprove` Work Plan (59 Work Packages, 16 Ports, 40 Gates)

> **One writer or several.** All shared types live in `src/contracts/*.npk` (`WP-02`..`WP-04`). One writer goes through the stages in order. Several can share Stage 2 after `AT-05`, each keeping to its own files; §4 says who waits for whom.

## 1. Stages

- **Stage 0 (`WP-00`..`WP-04`, `WP-50`)**: The pinned toolchain and builder, contracts, and **the thin path**: `src/bin/npkprove_main.npk` reads a file with one question of the kind `x - y <= c`, finds a negative cycle, writes a proof of `assert`, `linear` and `rup`, and prints `unsat`; for a question without a cycle it prints `sat` after trying its assignment; for anything else `unknown`. A first checker of a few steps, in the same package, reads the same file and says yes or no. Four files show it: one of each answer, and a proof of the first file held against the second, which must be refused.
- **Stage 1 (`WP-05`, `WP-56`..`WP-58`)**: The checker with its own reader and numbers, and the slow second checker. The solver's packages use it from their first day.
- **Stage 2 (`WP-06`..`WP-15`, `WP-18`..`WP-30`, `WP-42`, `WP-43`, `WP-51`..`WP-53`)**: The first release: Booleans, integers, products and functions; `-smt2`, `arbiter`, rungs 1 to 3.
- **Stage 3 (`WP-31`, `WP-32`, `WP-34`..`WP-37`)**: Bits, and their link to integers.
- **Stage 4 (`WP-38`..`WP-41`)**: Floats. Arrays and quantifiers only when somebody needs them.
- **Stage 5 (`WP-16`, `WP-17`, `WP-33`)**: Speed, where measurements ask for it.
- **Stage 6 (`WP-44`..`WP-49`)**: The engines of doc 04, each by itself, each after a document about its input.
- **Stage 7 (`WP-54`, `WP-55`)**: Its own questions, and the rehearsal for `npkg`. It can begin after Stage 4 and needs neither 5 nor 6.

**First release, 0.1.0**, is Stages 0 to 2: a second opinion on Nitpick's integer questions, with a checked proof or a tried assignment for each answer. **0.2.0** adds bits and floats. This cut is a proposal (§5).

`WP-50` writes the first, small version of each file it needs. After `AT-37` each file belongs to the package that the table names.

## 2. Work Package Table (`WP-00`..`WP-58`)

| WP ID | Stage / Track | Tier | Owned Paths | Consumes -> Provides | Deliverable & Gates |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `WP-00` | `Stage 0` | `TIER-S` | `scripts/toolchain.sh`, `scripts/build.sh`, `nitpick.toml`, `tests/tools.toml` | `NONE -> NONE` | Pinned Nitpick, `npkrt.o`, LLVM, Z3, NIKOS, CaDiCaL and an LRAT checker, by hash; the builder; the seed as §6 asks (`AT-01`, `AT-03`) |
| `WP-01` | `Stage 0` | `TIER-M` | `src/session/arena_pool.npk` | `NONE -> NONE` | One `Session`, growing arrays with a limit, buffered reading and writing (`AT-01`) |
| `WP-02` | `Stage 0` | `TIER-M` | `src/contracts/handles.npk` | `NONE -> PORT-01` | `int64` handles, their packed forms with checked conversion, ticks with the rules of doc 01 §3 (`AT-01`, `AT-02`) |
| `WP-03` | `Stage 0` | `TIER-M` | `src/contracts/nitpick_obls.npk` | `PORT-01 -> PORT-02` | The 22 kinds as `npkc` spells them, verdicts, reasons for `unknown`, exit codes (`AT-02`) |
| `WP-04` | `Stage 0` | `TIER-H` | `src/contracts/cdcl_types.npk`, `src/contracts/proof_steps.npk`, `src/contracts/theory_api.npk` | `PORT-01 -> PORT-03` | Literals with their range, the steps of doc 01 §4.2, the interface of a theory (`AT-02`, `AT-37`) |
| `WP-05` | `Stage 1` | `TIER-H` | `src/kernel/lrat_stream.npk`, `src/kernel/rules.npk`, `src/kernel/kernel_api.npk`, `src/bin/npkprove_kernel.npk` | `PORT-01, PORT-02, PORT-03, WP-50, WP-56, WP-57 -> PORT-04` | Doc 01 §4: all steps but those of later stages (`AT-04`, `AT-05`) |
| `WP-06` | `Stage 2 / Track A` | `TIER-M` | `src/smt2/lexer.npk` | `PORT-01, PORT-02 -> NONE` | Words, quoted names, numerals up to 2^4096 and beyond, comments (`AT-06`) |
| `WP-07` | `Stage 2 / Track A` | `TIER-M` | `src/smt2/sorts_syms.npk` | `PORT-01, PORT-02 -> NONE` | Sorts, names with their scopes, `let`, `define-fun` (`AT-06`) |
| `WP-08` | `Stage 2 / Track A` | `TIER-H` | `src/smt2/parser.npk` | `PORT-01, PORT-02, WP-06, WP-07 -> NONE` | Commands and terms without recursion; what isn't supported is named (`AT-06`, `AT-07`) |
| `WP-09` | `Stage 2 / Track A` | `TIER-H` | `src/smt2/ast_dag.npk`, `src/smt2/canonicalize.npk` | `PORT-01, PORT-02, WP-08 -> PORT-05` | Doc 03 §1 (`AT-07`, `AT-08`) |
| `WP-10` | `Stage 2 / Track B` | `TIER-M` | `src/nitpick/p7_cli.npk` | `PORT-01, PORT-02, PORT-05 -> NONE` | Doc 02 §6: options, lines, `get-model` and the others (`AT-09`) |
| `WP-11` | `Stage 2 / Track B` | `TIER-M` | `src/nitpick/source_explain.npk` | `PORT-01, PORT-02, PORT-05 -> NONE` | A counterexample in the function's own names; the place in the source once `npkc` gives it (`AT-10`) |
| `WP-12` | `Stage 2 / Track B` | `TIER-M` | `src/nitpick/obl_manifest.npk`, `tests/corpus/` | `PORT-01, PORT-02, PORT-05 -> PORT-06` | Doc 00 §1.2, and the inventory of doc 05 §2 (`AT-09`, `AT-10`) |
| `WP-13` | `Stage 2 / Track C` | `TIER-H` | `src/sat/clause_arena.npk`, `src/sat/watcher.npk` | `PORT-01, PORT-03 -> NONE` | Doc 01 §2 (`AT-11`) |
| `WP-14` | `Stage 2 / Track C` | `TIER-H` | `src/sat/analyze_1uip.npk` | `PORT-01, PORT-03, PORT-04, WP-13 -> NONE` | Learned clauses with hints that check (`AT-11`, `AT-13`) |
| `WP-15` | `Stage 2 / Track C` | `TIER-M` | `src/sat/decide_phases.npk` | `PORT-01, PORT-03 -> NONE` | Scores, saved phases, Luby (`AT-12`) |
| `WP-16` | `Stage 5` | `TIER-H` | `src/sat/incremental.npk`, `src/sat/vivify.npk` | `PORT-01, PORT-03, PORT-04, PORT-07 -> NONE` | Learned clauses kept between questions, with selectors in the proof; vivification. Only if times on the corpus ask for it (`AT-14`) |
| `WP-17` | `Stage 5` | `TIER-H` | `src/sat/bve_probe.npk` | `PORT-01, PORT-03, PORT-04, PORT-07 -> NONE` | Elimination of variables for questions without later assertions, with steps the checker knows (`AT-14`) |
| `WP-18` | `Stage 2 / Track C` | `TIER-H` | `src/sat/cdcl_solver.npk`, `src/sat/reduce.npk` | `PORT-01, PORT-03, PORT-04, WP-14, WP-15 -> PORT-07` | The whole search with a theory behind `PORT-03`, and `npkprove dimacs` (`AT-11`..`AT-13`) |
| `WP-19` | `Stage 2 / Track D` | `TIER-M` | `src/bigint/safe_i64.npk` | `PORT-01 -> NONE` | Small numbers with their test (`AT-15`) |
| `WP-20` | `Stage 2 / Track D` | `TIER-H` | `src/bigint/limbs.npk` | `PORT-01 -> NONE` | Large whole numbers (`AT-15`) |
| `WP-21` | `Stage 2 / Track D` | `TIER-H` | `src/bigint/rationals.npk` | `PORT-01, WP-19, WP-20 -> PORT-08` | Fractions, and `q + e * delta` (`AT-15`) |
| `WP-22` | `Stage 2 / Track D` | `TIER-M` | `src/euf/union_find.npk`, `src/euf/sig_table.npk` | `PORT-01, PORT-05 -> NONE` | Classes that can be undone (`AT-17`) |
| `WP-23` | `Stage 2 / Track D` | `TIER-H` | `src/euf/proof_forest.npk` | `PORT-01, PORT-04, PORT-05, WP-22 -> NONE` | Explanations as `trans` and `cong` (`AT-17`) |
| `WP-24` | `Stage 2 / Track D` | `TIER-H` | `src/euf/cc_solver.npk` | `PORT-01, PORT-03, PORT-04, PORT-05, WP-23 -> PORT-09` | Doc 02 §2 (`AT-17`) |
| `WP-25` | `Stage 2 / Track E` | `TIER-M` | `src/arith/idl_bellman.npk` | `PORT-01, PORT-04, PORT-08 -> NONE` | Differences (`AT-19`) |
| `WP-26` | `Stage 2 / Track E` | `TIER-H` | `src/arith/tableau_csr.npk` | `PORT-01, PORT-08 -> NONE` | Rows, and which definitions each is made of (`AT-20`) |
| `WP-27` | `Stage 2 / Track E` | `TIER-H` | `src/arith/dual_simplex.npk` | `PORT-01, PORT-04, PORT-08, WP-26 -> NONE` | Doc 02 §3 with the table of multipliers (`AT-20`) |
| `WP-28` | `Stage 2 / Track E` | `TIER-H` | `src/arith/lia_cuts_bnb.npk` | `PORT-01, PORT-04, PORT-08, WP-27 -> NONE` | `round`, cuts, `split` (`AT-21`) |
| `WP-29` | `Stage 2 / Track E` | `TIER-H` | `src/arith/nia_sdiv.npk` | `PORT-01, PORT-04, PORT-05, PORT-08 -> NONE` | Doc 02 §5 (`AT-22`) |
| `WP-30` | `Stage 2 / Track E` | `TIER-H` | `src/arith/lia_solver.npk` | `PORT-03, PORT-04, PORT-05, PORT-08, WP-25, WP-28, WP-29 -> PORT-10` | The theory of numbers behind `PORT-03` (`AT-19`..`AT-22`) |
| `WP-31` | `Stage 3 / Track F` | `TIER-H` | `src/bv/rewrite_rules.npk`, `src/kernel/bit_rules.npk` | `PORT-01, PORT-04, PORT-05 -> NONE` | The rules for bits, and the checker's steps for them (`AT-23`) |
| `WP-32` | `Stage 3 / Track F` | `TIER-H` | `src/bv/known_bits.npk` | `PORT-01, PORT-05, PORT-08 -> NONE` | Doc 03 §3 (`AT-23`) |
| `WP-33` | `Stage 5` | `TIER-H` | `src/bv/prop_search.npk` | `PORT-01, PORT-03, PORT-05, PORT-13 -> NONE` | Local search for assignments. Only finds `sat`; each is evaluated (`AT-24`) |
| `WP-34` | `Stage 3 / Track F` | `TIER-H` | `src/bv/gates.npk` | `PORT-01, PORT-04, PORT-07 -> NONE` | Doc 03 §2 (`AT-25`) |
| `WP-35` | `Stage 3 / Track F` | `TIER-H` | `src/bv/wide_ops.npk` | `PORT-01, PORT-05, PORT-07, WP-34 -> NONE` | Doc 03 §4 (`AT-25`) |
| `WP-36` | `Stage 3 / Track F` | `TIER-H` | `src/bv/int_bv_bridge.npk` | `PORT-04, PORT-05, PORT-10 -> NONE` | Doc 03 §5 (`AT-26`) |
| `WP-37` | `Stage 3 / Track F` | `TIER-H` | `src/bv/bv_solver.npk` | `PORT-03, PORT-04, PORT-05, PORT-07, PORT-10, WP-31, WP-32, WP-35, WP-36 -> PORT-11` | Bits behind `PORT-03` (`AT-23`, `AT-25`, `AT-26`) |
| `WP-38` | `Stage 4 / Track G` | `TIER-M` | `src/theories/lazy_arrays.npk` | `PORT-03, PORT-04, PORT-05, PORT-09 -> NONE` | Doc 03 §7, when there's a user (`AT-27`) |
| `WP-39` | `Stage 4 / Track G` | `TIER-H` | `src/theories/floats.npk` | `PORT-03, PORT-05, PORT-10, PORT-11 -> NONE` | Doc 03 §6 (`AT-28`) |
| `WP-40` | `Stage 4 / Track G` | `TIER-H` | `src/theories/quantifiers.npk` | `PORT-03, PORT-05, PORT-07, PORT-09 -> NONE` | Doc 03 §8, when there's a user (`AT-29`) |
| `WP-41` | `Stage 4 / Track G` | `TIER-M` | `src/theories/combined_theories.npk` | `PORT-09, PORT-10, PORT-11, WP-38, WP-39, WP-40 -> PORT-12` | The three registered with the search (`AT-28`) |
| `WP-42` | `Stage 2 / Track C` | `TIER-H` | `src/dpll_t/model_auditor.npk` | `PORT-05, PORT-08 -> NONE` | The evaluator on the terms as read; tables for functions and for division by 0 (`AT-30`) |
| `WP-43` | `Stage 2 / Track C` | `TIER-H` | `src/dpll_t/orchestrator.npk` | `PORT-03, PORT-04, PORT-07, PORT-09, PORT-10, WP-42 -> PORT-13` | Doc 02 §4; the one place that prints a verdict, after the check (`AT-18`, `AT-30`) |
| `WP-44` | `Stage 6` | `TIER-H` | `src/bmc/mem_obj_model.npk`, `src/bmc/ssa_unwind.npk` | `PORT-05, PORT-13 -> NONE` | Doc 04 §2, after its input document (`AT-31`) |
| `WP-45` | `Stage 6` | `TIER-H` | `src/bmc/kinduction.npk`, `src/bmc/nikos_seed.npk` | `PORT-05, PORT-13 -> NONE` | Doc 04 §1 (`AT-31`) |
| `WP-46` | `Stage 6` | `TIER-H` | `src/bmc/pdr_mbp.npk`, `src/bmc/bmc_pdr.npk` | `PORT-04, PORT-10, PORT-13, WP-45 -> PORT-14` | Doc 04 §3 (`AT-32`) |
| `WP-47` | `Stage 6` | `TIER-H` | `src/equiv/llvm_ir_reader.npk`, `src/equiv/poison_domain.npk` | `PORT-05, PORT-11, PORT-13 -> NONE` | Doc 04 §4.1 (`AT-33`) |
| `WP-48` | `Stage 6` | `TIER-H` | `src/equiv/llvm_refinement.npk` | `PORT-11, PORT-13, WP-47 -> PORT-15` | Doc 04 §4.2 (`AT-33`) |
| `WP-49` | `Stage 6` | `TIER-H` | `src/nlean/tactic_bridge.npk` | `PORT-04, PORT-10, PORT-11, PORT-13 -> PORT-16` | Doc 04 §5, once there's something to build a bridge to (`AT-34`) |
| `WP-50` | `Stage 0` | `TIER-M` | `src/bin/npkprove_main.npk` | `PORT-01, PORT-02, PORT-03, WP-00, WP-01 -> NONE` | The thin path (§1); later the whole program (`AT-37`) |
| `WP-51` | `Stage 2 / Track B` | `TIER-M` | `tests/sat_lrat_corpus.py`, `tests/opfuzz_storm_fuzzer.py`, `tests/planted/` | `PORT-04, PORT-07 -> NONE` | Rung 1; doc 05 §4 (`AT-35`) |
| `WP-52` | `Stage 2 / Track B` | `TIER-M` | `tests/mariposa_stability.py` | `PORT-05, PORT-13 -> NONE` | Doc 05 §3 (`AT-08`, `AT-35`) |
| `WP-53` | `Stage 2 / Track B` | `TIER-H` | `src/arbiter/shadow_runner.npk`, `tests/nitpick_full_corpus.py` | `PORT-06, PORT-13, WP-10 -> NONE` | `arbiter`; rungs 2 and 3, later 5 (`AT-36`) |
| `WP-54` | `Stage 7` | `TIER-H` | `scripts/prove_the_prover.sh` | `PORT-04, PORT-06, PORT-13 -> NONE` | Rung 4 (`AT-39`) |
| `WP-55` | `Stage 7` | `TIER-M` | `scripts/rehearse_npkg.sh`, `docs/OPERATOR-MANUAL.md` | `PORT-06, PORT-13, WP-53, WP-54 -> NONE` | Rung 6: a rehearsal and its report. It changes nothing in Nitpick (`AT-40`) |
| `WP-56` | `Stage 1` | `TIER-H` | `src/kernel/query.npk` | `PORT-01, PORT-02 -> NONE` | The checker's own reader of a question, for what Nitpick writes (`AT-05`, `AT-38`) |
| `WP-57` | `Stage 1` | `TIER-M` | `src/kernel/int.npk` | `PORT-01 -> NONE` | The checker's own whole numbers (`AT-05`, `AT-15`) |
| `WP-58` | `Stage 1` | `TIER-M` | `tests/slow_kernel.py`, `tests/bad_proofs/` | `PORT-03 -> NONE` | The second checker, written from doc 01 §4 by somebody else (`AT-05`) |

## 3. Gates (`AT-01`..`AT-40`)

A gate counts from the stage it names.

| Gate | From | Passes when | Where the answer comes from |
| :--- | :---: | :--- | :--- |
| `AT-01` | 0 | The builder, run in two directories, gives the same seed program, and its output and exit code are those of §6, with `-O0` and `-O2`. | Pinned tools; expected text |
| `AT-02` | 0 | Kinds, verdicts and exit codes against `npkc`'s own list; each packed handle at both ends of its range and one beyond; ticks at 0, at the limit and at 2^62. | `smt_kinds.npk` of the pinned Nitpick; doc 01 §2 and §3 |
| `AT-03` | 0 | NIKOS ran on the seed, reached the functions that are named, and gave no warning. If it can't run, the gate fails. | NIKOS's own report, kept |
| `AT-04` | 1 | For the checker: no `open` row without a written reason, NIKOS without a warning, the list of functions reached. Its size is reported. | `npkg`, NIKOS |
| `AT-05` | 1 | The good and bad proofs of doc 01 §4.6, with the right reason for each refusal; 10,000 changed proofs judged alike by both checkers. | By hand; the slow checker |
| `AT-06` | 2 | Every file of the inventory is read; terms 100,000 deep; 60 files with one thing that isn't supported, each named rightly. | The inventory; by hand |
| `AT-07` | 2 | 2^4095, 2^4096 and 2^4096 − 1; names with spaces and brackets in bars; `let` that hides a name; what's read and written again has the same terms. | Python; by hand |
| `AT-08` | 2 | 500 questions with all names replaced: equal traces. | The run before |
| `AT-09` | 2 | `npkg`'s own way of calling: one line for each question, nothing else on standard output; wrong options; a file cut in half gives no line. | `npkg/verify.npk` of the pinned Nitpick |
| `AT-10` | 2 | 20 small Nitpick programs with a planted fault: the function, the kind, and values under which it fails when the program is run with them. | The program's own trap |
| `AT-11` | 2 | All formulas with 3 variables and up to 4 clauses; 200 listed ones. | Tried one by one; CaDiCaL |
| `AT-12` | 2 | Full traces of 100 questions with `-O0` and `-O2` are equal; the solver's LLVM text has no floating-point instruction. | Each other; a reader of the text, not `grep` |
| `AT-13` | 2 | Every learned clause of rung 1's formulas checks as soon as it's made; the foreign checker accepts the LRAT files. | Our checker and the pinned one |
| `AT-14` | 5 | As `AT-11` and `AT-13`, with 200 files of `push` and `pop` in turn, and variables that come back after they were eliminated. | A run without the feature |
| `AT-15` | 1 | 100,000 operations with numbers around 2^31, 2^62, 2^63, 2^64, 2^128 and 2^4096, zero and negative ones; both the solver's and the checker's code. | Python |
| `AT-16` | 2 | How many questions of the inventory never need a large number, and the times. A report without a limit. | — |
| `AT-17` | 2 | Doc 02 §2: chains, a second path between two terms, undoing; all questions with 3 constants and one function over 3 values. | Tried one by one |
| `AT-18` | 2 | Integers with functions: `f(x) != f(y)`, `x <= y`, `y <= x`; and `1 <= x <= 2`, `f(x)` different from `f(1)` and `f(2)`. | By hand: both `unsat`; the second needs the either-or |
| `AT-19` | 2 | Cycles by hand and 1,000 random graphs. | Python |
| `AT-20` | 2 | Rows below and above their bounds, negative coefficients, strict bounds, numbers of 200 digits; the known example where a plain rule goes in a circle. | By hand; Python's fractions |
| `AT-21` | 2 | `2x = 1`; `x/2 <= -1/2` keeps −1; all integer points of a box for 2,000 random questions. | Tried one by one |
| `AT-22` | 2 | The four product lemmas for −6 to 6; `npk_sdiv`, `npk_srem`, `div`, `mod` for −8 to 8 with zero. | Tried one by one; the definitions in the files |
| `AT-23` | 3 | Each rule and each step for bits for all values of widths 1 to 4, all pairs to 6; known bits never exclude a true value. | Python; tried one by one |
| `AT-24` | 5 | Local search: each assignment evaluated; conditions for an inverse tried in full for widths 1 to 4, and at 64 bits at the ends and at random. | Tried one by one; a sample, and called so |
| `AT-25` | 3 | The table of doc 03 §4 as there; 500 listed questions. | Python; known answers of SMT-LIB's library |
| `AT-26` | 3 | −1 and 17 with width 4; a bit and its number that differ are found; the `bv` rows as doc 05 §2. | By hand; the manifest |
| `AT-27` | 4 | Reading, writing, and arrays that differ in one place; the clause about an index that's in use is refused. | By hand |
| `AT-28` | 4 | Each operation against the machine and Python; 3 and 2 for `fmod` and `fp.rem`; the `fp` rows as doc 05 §2. | Hardware; Python; the manifest |
| `AT-29` | 4 | Finite domains in full; a loop of instances ends at the limit. | Tried one by one |
| `AT-30` | 2 | With each planted fault of the solver no wrong line is printed, on any road; an assignment that's wrong for the terms as read isn't printed. | The planted faults |
| `AT-31` | 6 | Doc 04 §1 with its known answers, zero steps among them, and the random systems. | States listed one by one |
| `AT-32` | 6 | Doc 04 §3: the invariant by three separate questions; a cube without a predecessor and one with. | States listed one by one |
| `AT-33` | 6 | The known answers of doc 04 §4.2, then the pinned tests. | By hand; Alive2, pinned |
| `AT-34` | 6 | Theorems accepted and refused in the assistant's own kernel. | That kernel |
| `AT-35` | 2 | Rung 1, the planted faults, the made-up questions for 24 hours on a named machine, and the report of doc 05 §3. | Doc 05 |
| `AT-36` | 2 | Rungs 2 and 3; from Stage 4 rung 5. | The manifests; a person for each contradiction |
| `AT-37` | 0 | **The thin path** (§1). | By hand |
| `AT-38` | 1 | Both readers give the same active assertions for every question of the inventory, and agree on 100,000 damaged files. | Each other |
| `AT-39` | 7 | Rung 4. | Doc 05 §5 |
| `AT-40` | 7 | Rung 6: the report is written, and the way back was tried. | Doc 05 §5 |

## 4. Who waits for whom

- **Stage 1** first, for everybody: a producer of proofs without a checker writes proofs that nobody has read.
- **Track A** (reader, terms) and **D's numbers** (`WP-19`..`WP-21`) and **Track C's SAT** (`WP-13`..`WP-15`, `WP-18`) can work at the same time.
- **D's functions** (`WP-22`..`WP-24`) need A's terms. **Track E** needs the numbers and, for `WP-29` and `WP-30`, the terms.
- `WP-42` and `WP-43` come last in the solver: they need C, D and E. **Track B** reads files as soon as A is done; `arbiter` needs `WP-43`.
- A theory sees only `PORT-03`. So integers don't wait for bits: where bits would help with a product, the interface lets a later theory offer it, and until then the answer is `unknown`.
- **Stage 3** needs all of Stage 2. Inside it: 31, 32, 34, then 35 and 36, then 37.

So three can work at the same time at most, and often two. It isn't eight.

## 5. Open points

| | Question | Proposal |
| :--- | :--- | :--- |
| 1 | Is 0.1.0 the cut in §1: a second opinion on integer rows, and no word about replacing Z3? | Yes. It's of use by itself, and it's what the later goals need anyway. |
| 2 | May `npkg` call another solver than the pinned Z3, beside it or instead? | Not now. Decide it after rung 6, with its report. Then `nitpick.toml` names the solver, its version and digest, and no program says that it's Z3. |
| 3 | Can `npkc` write file, line and column for each row? | It should, in a file of its own beside `rows.txt`, so that the row's form stays. |
| 4 | What is `nlean`? Is there a document of its language, kernel and interface? | If there's none, take `WP-49` and `PORT-16` out, and state doc 01 §4's rules in Lean 4 instead. |

## 6. The seed

The seed program isn't part of this plan's text. What it owes before `AT-01` to `AT-03` count:

- a build directory that the script makes itself, and removes only if it made it;
- the pinned tools, with their versions asserted, and no search of `PATH` or of a home directory;
- exact output and exit code for both builds, both checked to be static, and a NIKOS step that fails when it can't run;
- literals and variables outside their range refused and not cut to 30 bits;
- its function for one clause named for what it does (one clause, two variables), and besides a whole small refutation with its empty clause, that's refused with a wrong hint, for another formula, and without its last line;
- the summary of its sum rule put right: the sum gives `0 <= c` with `c < 0`;
- ticks that never go down, with a stated limit, and Luby's sequence near the end of its range;
- a line of output that says what was tested. It doesn't say "formal soundness".
