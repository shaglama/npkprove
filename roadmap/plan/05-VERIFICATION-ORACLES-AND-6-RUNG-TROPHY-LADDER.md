# 05 — Tests, Comparison & the 6-Rung Ladder

## 1. Where the right answers come from

| Source | Judges | Doesn't judge |
| :--- | :--- | :--- |
| Small questions worked out by hand, and all questions over a few values tried one by one | both answers | large questions |
| The checker, and the evaluator | each single `unsat` and `sat` | themselves |
| A second checker in Python, slow, written from doc 01 §4 by somebody who doesn't write the first | the checker | |
| CaDiCaL and a published LRAT checker, pinned | the SAT part and its proofs | arithmetic |
| Z3 4.16.0, pinned; the committed manifests | `npkprove`'s answers, where they differ | who's right |
| cvc5 or another solver, where two differ | as a third voice | |
| Python's whole numbers and fractions | numbers | |

"No fault was found" is what a finished test run says. It isn't "there's none".

## 2. The questions

`tests/corpus/inventory.toml` lists every file by SHA-256, the revision of Nitpick and of its compiler that wrote it, and for each question its hash, kind, logic, tier, and Z3's answer. Nothing is counted against a corpus that isn't in the list. For the manifest at the revision in doc 00 §1, what's due is:

| Class | Rows | Due in the first release |
| :--- | ---: | :--- |
| `int`, `discharged` | 4,680 | `unsat` with a checked proof, or `unknown`. How many is measured. Never `sat`. |
| `int`, `open` | 3,453 | `sat` with an evaluated assignment, or `unknown`. **Never `unsat`.** |
| `bv` | 135 | `unknown`, reason "not supported yet"; from Stage 3 as above |
| no question | 2,197 | counted, not touched |
| the floor's `int` | 378 | as `int` |
| the floor's `bv` and `fp` | 30 | `unknown` until Stages 3 and 4 |

A manifest merges equal rows, so the number of `(check-sat)` lines is larger than that of rows. `WP-12` counts it.

**Measured, with a goal and no gate:** the share of the 4,680 that are proved. The proposal for calling the first release useful is 90%, and the list of the others by reason.

## 3. Does the answer depend on the wrapping?

`tests/mariposa_stability.py`, on 500 questions chosen once by a stated rule:

| Change | Due |
| :--- | :--- |
| all names replaced | the same trace, tick for tick (doc 03 §1.2) |
| order of assertions; sides of `+`, `*`, `and`, `or`, `=` | a pair of `unsat` and `sat` never. How often an answer becomes `unknown` or the reverse is measured, with and without `--canonicalize`. |
| the tick limit halved and doubled | the same |

The same changes are given to the pinned Z3 with its own limit on the same machine, and both results are printed side by side. A number from a paper isn't put beside them: other questions, other limits.

## 4. Made-up questions and broken programs

- **Made-up:** random questions of each logic whose answer is known because they were built around an assignment, or because all values of a small range are tried. Mutated questions from the corpus: two solvers are asked, and the proof and assignment judge ours.
- **Damaged input:** 100,000 changed files for the reader of the solver and that of the checker, 5 seconds and 1 GiB each. The two readers must agree on what the active assertions are, or both refuse.
- **Planted faults:** at least 40, kept as patches, each found by the suite: every lemma of docs 02 and 03 with a condition removed (the sign of a difference, `y != 0`, the rounding of a signed quotient, a link of a bit to its integer, the freshness of a name); `<` taken for `<=`; a popped assertion kept; a negative multiplier let through; the evaluator asked about the changed terms; `unsat` printed although the checker said no; a limit answered with `sat`; and so on.

A planted fault in the **solver** must lead to `unknown` or exit 3 and never to a wrong line. A planted fault in the **checker** must be found by its bad proofs.

## 5. The ladder

| Rung | Target | What Must Pass |
| :--- | :--- | :--- |
| **Rung 1** | **SAT and its proofs** | 300 listed formulas, satisfiable and not, small and middle-sized: the answers of the pinned CaDiCaL, or `unknown` within the limit; each proof accepted by our checker and by the pinned foreign one; the bad proofs of doc 01 §4.6 refused. |
| **Rung 2** | **The run-time floor's integer rows** | 373 rows with checked proofs as far as they go, the 5 that Z3 left at its limit without any demand; no contradiction. |
| **Rung 3** | **Nitpick's manifest** | §2's table, with **no contradiction**, or each one cleared up by a person in writing. Then the questions of `npkasm`, `npkld`, `npkmake` and `npkcee`, when they have some. |
| **Rung 4** | **`npkprove`'s own questions** | `npkc`'s questions for `npkprove-kernel` and `npkprove` answered as in §2. For the checker every row that's `open` is explained; NIKOS reports no warning and lists the functions it reached. This shows that the programs don't fault, and not that the checker's rules are right. |
| **Rung 5** | **Bits and floats** | The `bv` and `fp` rows of both manifests as in §2; 1,000 listed questions from SMT-LIB's library with known answers. |
| **Rung 6** | **The choice about `npkg`** | A rehearsal on a copy: `npkg verify` with `npkprove` beside Z3, and alone, on the whole manifest. The list of rows that would go from `discharged` to `budget`, and so keep a check that they lose now, with the cost in time. A way back in one step. **Nitpick's owners decide on it**; no rung does. |

The engines of doc 04 aren't on the ladder. Each has its known answers there, and a rung of its own when it's started.
