# 00 — `npkprove` Architecture, What Nitpick Asks, and What's Promised

## 1. What Nitpick really asks

Counted from the two committed manifests at the revision that this plan was written against (`3f8b455`), and again on Nitpick's main on 2026-12-26. A manifest has one row for each distinct obligation.

| `nitpick.obligations` | At `3f8b455` | On main, 2026-12-26 |
| :--- | ---: | ---: |
| All rows | 10,465 | 10,432 |
| tier `int`, `discharged` | 4,680 | 4,670 |
| tier `int`, `open` | 3,453 | 3,413 |
| tier `bv`, `discharged` | 76 | 76 |
| tier `bv`, `open` | 58 | 57 |
| tier `bv`, `budget` | 1 | 0 |
| no tier: `unencoded` (no question was written) | 1,985 | 2,003 |
| no tier: `stack-depth`, `discharged` | 58 | 58 |
| no tier: `stack-depth`, `open` | 148 | 149 |
| no tier: `checker` (the compiler decided it) | 6 | 6 |

The run-time floor has its own manifest:

| `runtime/npkrt.obligations`, the same at both | Rows |
| :--- | ---: |
| `int`: 373 `discharged`, 5 `budget` | 378 |
| `bv`: 14 `discharged`, 2 `budget` | 16 |
| `fp`: 14 `discharged` | 14 |

So 8,268 of the first manifest's rows at `3f8b455` were asked of the solver, and 8,133 of those (98.4%) are about integers. A `stack-depth` row isn't asked: `npkg` works it out from other rows.

### 1.1 `open` means that the solver found a counterexample

`npkg` reads the solver's three words like this (`npkg/verify.npk`):

| The solver says | The row becomes | Meaning |
| :--- | :--- | :--- |
| `unsat` | `discharged` | The claim holds. |
| `sat` | `open` | There's an assignment under which the claim fails, as the question was put. The run-time check stays. |
| `unknown` | `budget` | The limit was reached. The check stays. |

**3,511 questions were answered `sat`.** A solver that "discharges" one of them would be wrong. So "100% of the obligations proved" isn't a goal of any kind, and the reviewed plan's last gate could only have been passed by an unsound program. The goals are in §2.

### 1.2 The files and the protocol

| File in the `--obligations` directory | Content |
| :--- | :--- |
| `NNNN.smt2` | One for each function with questions |
| `index.txt` | `NNNN`, symbol, number of checks, recursion group, whether a measure is stated; tabs between |
| `rows.txt` | Twelve fields with tabs: `NNNN`, `k`, kind, hash, `encoded` (`1`, `0`, `c` or `d`), symbol, site, role, group, traps, tier, clause context |
| `NNNN.t2.smt2`, `index.t2.txt` | Second questions over the reals for float rows; asked only where the first answer was `unknown` |

`rows.txt` has no file name, line or column: the site is a number inside the compiler. So a message at `file.npk:line:column` needs an addition to `npkc` (doc 06 §5). Without it, reports name the function, the kind and the hash.

The logics that the compiler writes are `QF_LIA`, `QF_NIA`, `QF_UFLIA`, `QF_UFNIA`, and `ALL` where bits or floats occur. There are no arrays and no quantifiers in them.

**The questions:** commands `set-logic`, `declare-const` or `declare-fun`, `define-fun`, `assert`, `push`, `check-sat`, `pop`; `:named` on assertions; symbols in `|...|`; numerals up to 2^4096; `(_ int2bv W)` and `bv2nat` in Z3's spelling. `WP-12` takes the complete list from the writer's source and from the files of the pinned Nitpick.

**The answers:** `npkg` starts `z3 <options> -smt2 <file>` once for a file and reads standard output. It wants exactly one line `unsat`, `sat` or `unknown` for each `(check-sat)`. Empty lines are skipped, and any other text fails the run. It has a wall-clock limit that's never a verdict.

**The solver is pinned:** `npkg` runs `z3 -version`, looks for the text `Z3 version`, and compares the version and the SHA-256 of the program with `nitpick.toml`. So no other program can take Z3's place through the command line alone, unless it says that it's Z3. `npkprove` never does. Its use inside `npkg` needs a change there, which is somebody else's decision (doc 06 §5).

## 2. What `npkprove` is for

Three goals. Each is of use without the next.

1. **A second opinion with evidence.** For each question of Nitpick's, `npkprove` answers `unsat` with a proof that a small separate program has checked, or `sat` with an assignment that was tried on the question itself, or `unknown`. The answers are compared with those that Z3 gave. This finds errors in Z3, in Nitpick's encoder and in `npkprove`.
2. **More rows with evidence.** Bits, floats, more nonlinear questions; and questions from other Nitpick programs.
3. **A choice.** When goal 1 has held for the whole manifest for a while, Nitpick's owners can choose what `npkg` runs: Z3, `npkprove`, or both with agreement required. This plan makes the choice possible and doesn't make it.

### 2.1 The rules

| Rule | |
| :--- | :--- |
| **No `unsat` without a checked proof.** | On every road, `-smt2` too. A question that was refuted without a proof that checks is `unknown`, with the reason. |
| **No `sat` without a checked assignment.** | It's evaluated on the question as it was read, before any change. |
| **`unknown` is always allowed.** | A limit, a feature that isn't supported, a proof that doesn't check. Never a guess. |
| **What isn't supported is named.** | By command, sort, function and position. It never leads to `unsat` or `sat`. |
| **The checker reads the question itself.** | Not a digest or a translation that the solver hands over (doc 01 §4). |

### 2.2 What this gives, and what it doesn't

Three different claims, which nothing here mixes:

- **The checker is free of run-time faults**: shown by Nitpick's own proofs and by NIKOS, for the checker's code.
- **The checker's rules are sound**: each rule has its meaning and a written proof in doc 01 §4. A machine-checked proof is a later goal, and needs a proof assistant (doc 06 §5).
- **The question says what the program does**: that's Nitpick's encoder, and `npkprove` can't see it.

Trusted, then: the checker's rules and code, its reader, and the `npkc` and LLVM that built it. Not trusted: the solver.

## 3. The parts

```
file.smt2 -> reader -> terms -> solver (SAT + integers + functions, later bits, floats)
                                   |                         |
                                 proof                   assignment
                                   v                         v
file.smt2 -> the checker's own reader -> checks proof    evaluator on the unchanged terms
                                   |                         |
                                 unsat        unknown       sat
```

Two programs: `npkprove`, and `npkprove-kernel`, which has its own reader and its own integer arithmetic and shares no code with the solver besides the types of `src/contracts/`. The solver uses the same checker as a part of itself before it prints `unsat`.

| Command | Release | |
| :--- | :--- | :--- |
| `npkprove -smt2 FILE` | 1 | One line for each `(check-sat)`, as in §1.2. Options `rlimit=N` and seeds are read (doc 02 §6). |
| `npkprove -version` | 1 | `npkprove <version>`, and nothing that looks like Z3's line |
| `npkprove arbiter DIR --manifest FILE` | 1 | Answers all questions of a directory and compares with the manifest, row by row and by hash. With `--z3 PATH` it asks Z3 as well. |
| `npkprove-kernel FILE K PROOF` | 1 | Is `PROOF` a refutation of the `K`-th question in `FILE`? |
| `npkprove dimacs FILE.cnf [PROOF]` | 1 | SAT alone, with an LRAT proof. For tests. |
| `npkprove equiv`, `bmc` | later | Doc 04 |
| `npkprove nlean-bridge` | later | Doc 04 §5, open |

**Exit codes.** 0: every question got an answer, whatever it was. 1: `arbiter` found a difference that isn't a contradiction; `npkprove-kernel` refused the proof. 2: the command line, a file, or text that isn't SMT-LIB. 3: a defect in `npkprove`, among them its own proof refused by its own checker. 4: `arbiter` found a **contradiction**: `sat` against `unsat`.

## 4. The work of others, and what's taken from it

This says what's used. It doesn't rank tools: numbers of speed from papers were measured on other questions with other settings, and `npkprove` has none yet.

| Idea | From | Where |
| :--- | :--- | :--- |
| Conflict-driven search with watched literals, one learned clause per conflict | MiniSat, CaDiCaL | doc 01 |
| Proof lines with hints, checked in one pass | LRAT; Pollitt, Fleury and Biere (SAT 2023) | doc 01 §4 |
| Exact simplex with bounds | Dutertre and de Moura (CAV 2006) | doc 02 |
| Congruence with explanations | Nieuwenhuis and Oliveras | doc 02 |
| Products by lemmas on demand | Cimatti and others; cvc5 | doc 02 §5 |
| Bits as gates, wide products on demand | Bitwuzla (CAV 2024) | doc 03 |
| Changing a question without changing its meaning to see whether the answer stays | Mariposa (FMCAD 2023) | doc 05 |
| Mutating questions | OpFuzz, STORM | doc 05 |
| Refinement of LLVM functions | Alive2 (PLDI 2021) | doc 04 |

## 5. Frozen `16`-Port Interface Contract Table (`PORT-01`..`PORT-16`)

"Frozen" begins for `PORT-01` to `PORT-03` when the thin path runs (`AT-37`), and for each other port when its first user passes its gate. A theory doesn't know the other theories: it's called through the interface in `PORT-03`, so the integers don't wait for the bits.

| Port ID | Subsystem Boundary | Owner WP | Contract Surface (`src/` Path) |
| :--- | :--- | :--- | :--- |
| `PORT-01` | Handles and their ranges, ticks | `WP-02` | `src/contracts/handles.npk` |
| `PORT-02` | Obligation kinds, verdicts, reasons, exit codes, diagnostics | `WP-03` | `src/contracts/nitpick_obls.npk` |
| `PORT-03` | Literals, clauses, proof steps, **the interface of a theory** | `WP-04` | `src/contracts/theory_api.npk` |
| `PORT-04` | The checker (doc 01 §4) | `WP-05` | `src/kernel/kernel_api.npk` |
| `PORT-05` | Terms, their reader | `WP-09` | `src/smt2/ast_dag.npk` |
| `PORT-06` | `index.txt`, `rows.txt`, the twins, the manifest | `WP-12` | `src/nitpick/obl_manifest.npk` |
| `PORT-07` | SAT with a theory | `WP-18` | `src/sat/cdcl_solver.npk` |
| `PORT-08` | Exact numbers | `WP-21` | `src/bigint/rationals.npk` |
| `PORT-09` | Functions and equality | `WP-24` | `src/euf/cc_solver.npk` |
| `PORT-10` | Integers and reals | `WP-30` | `src/arith/lia_solver.npk` |
| `PORT-11` | Bits | `WP-37` | `src/bv/bv_solver.npk` |
| `PORT-12` | Floats, arrays, quantifiers | `WP-41` | `src/theories/combined_theories.npk` |
| `PORT-13` | The search over all theories, the check of answers | `WP-43` | `src/dpll_t/orchestrator.npk` |
| `PORT-14` | Bounded checking, induction, PDR | `WP-46` | `src/bmc/bmc_pdr.npk` |
| `PORT-15` | Refinement of LLVM functions | `WP-48` | `src/equiv/llvm_refinement.npk` |
| `PORT-16` | Bridge to a proof assistant | `WP-49` | `src/nlean/tactic_bridge.npk` |
