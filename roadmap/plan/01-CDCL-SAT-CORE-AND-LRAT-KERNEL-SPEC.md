# 01 — SAT Core, Proofs & the Checker

## 1. What the first release has

Nitpick's questions are small and mostly about integers. The search over Booleans is the frame around the arithmetic, and it can be plain. So the first release has:

two watched literals; one learned clause for each conflict (first unique implication point) with minimization; a decision heap with integer scores and saved phases; Luby restarts; deletion of learned clauses by use; the interface to theories; a proof line for every learned clause.

And it doesn't have, on purpose: elimination of variables, RAT steps, vivification, on-the-fly strengthening, chronological backtracking, local search, two search modes, keeping learned clauses from one question to the next. Each can change a clause in place, bring back a variable or outlive the assumptions it came from, and each has made mature solvers wrong. They're packages of Stage 5, and each comes with proofs or not at all.

**Each `(check-sat)` is solved from nothing** with the assertions that are active there. A file's questions share the reader's terms and nothing else. So `push` and `pop` need no rules for old clauses, trails or proofs. If time measured on Nitpick's own files asks for more, doc 06's `WP-16` adds it.

## 2. Data and its ranges

| Thing | In memory | Range, and what happens at its end |
| :--- | :--- | :--- |
| Variable | `int64` in interfaces, `uint32` in arrays | 1 to 2^30 − 1. At the end: `unknown`, reason `resource`. Index 2^30 would shift to literal code 0, which means "none". |
| Literal | `uint32`, 2·variable + sign | 2 to 2^31 − 1 |
| Clause | `uint32` index of its first word in one array; public handle `int64` | 1 to 2^31 − 1; index 0 is never given out. The array doesn't grow beyond that: `unknown`. |
| Clause header | three words: length; flags (`learned`, `locked`, `deleted`) and use count (0 to 255, stays at 255); LBD (stays at 2^32 − 1) | No field is squeezed into 12 bits, so a clause may be as long as there are variables. |
| Proof ID | `uint64` in its own array beside the clause | Never used twice within one proof |
| Watch | blocking literal and clause index, 8 bytes | A clause of two literals has its other literal as the blocker and a flag in the index |

A conversion from a public handle to a packed one is a function that checks the range. Sizes of structs are tested against what `npkc` lays out and not taken from this table.

**Clauses at entry.** Repeated literals are dropped, and a clause with `x` and `not x` too. An empty clause ends the search. A clause of one literal is assigned at level 0 and isn't watched.

**Watching.** A clause is in the lists of its first two literals. The list of literal `p` is walked when `p` becomes **false**. After a backtrack a clause may be watched by two literals of which one is false only if the other is true at the same or a lower level.

**Moving the array.** Clauses are moved only at level 0 between conflicts. Then all watches are built anew. A clause that's the reason of an assigned literal is locked and isn't deleted.

## 3. Search

- **Conflict.** The trail is walked back from the conflict until one literal of the present level is left. Literals of lower levels are dropped if their reasons consist of literals that are in the clause or can be dropped themselves; this walk has its own stack. Literals of level 0 are dropped as well.
- **Hints.** The proof line of the learned clause lists the IDs of the clauses that were used, in the order in which a reader who assumes the clause false would find them to be units: first the reasons of the level-0 and minimized literals, oldest first, then the others from old to new, the conflict clause last. Every line is checked by a debug build as soon as it's written.
- **Scores.** `int64`. The increment starts at 2^20 and grows to `inc * 20 / 19` after each conflict. (It mustn't start at 1: `1 * 20 / 19` is 1 forever; 19 is the first number that grows.) When a score would pass 2^58, all scores and the increment are shifted right by 30, and the increment is at least 2^20 afterwards. The heap's order stays, up to equal scores. Ties go to the smaller variable.
- **Restarts.** Luby's sequence times 256 conflicts. The sequence's state is kept in `int64`; at 2^40 it starts again at 1. A restart keeps saved phases.
- **Deletion.** Every 2,000 conflicts and then 300 more each time: of the learned clauses with LBD over 2 that aren't locked, the half that was used least. The proof gets a deletion line.
- **Nothing here uses a floating-point number**, and none is needed. It removes one source of differences between machines. It doesn't make a solver right.

**The same answer each time.** For one build of `npkprove`, one file and one set of options, the answers, the trace and the proof are the same on each run and machine. Between `-O0` and `-O2` too, and `AT-12` compares the full traces. Between releases of `npkprove` they may differ. For questions that were renamed or put in another order, see doc 03 §1.2.

**Ticks.** One counter for the solver's work: watches looked at, words of clauses read, numbers added and multiplied (one for each 32-bit limb), rows and terms visited. Reading the file, writing the proof and checking it aren't counted there and have limits of their own, so a longer name doesn't change an answer. `rlimit=N` sets the limit for each question. `rlimit=0` means no limit, as in Z3; a negative or larger number than 2^62 is refused. The counter stops at the limit and never goes back. A loop that can run without a tick is a defect. The mapping of N to ticks is one to one: the numbers don't mean what Z3's mean, and no result says so.

## 4. The proof and its checker

### 4.1 What a proof says

> The conjunction of the assertions that are active at the `K`-th `(check-sat)` of this file has no model.

`npkprove-kernel` reads **the file itself** with a reader of its own, does `push` and `pop`, and makes the list of active assertions A1, A2, … . The proof's header has the file's SHA-256, the number `K` and the format's version. The digest only gives a better message: what's binding is that every premise of the proof is one of those Ai, taken from the file by number.

### 4.2 Steps

A proof is a list of steps. Each has a number, larger than all before it, and gives a **clause**: a list of formulas over terms, of which at least one holds. A step may use only assertions and earlier steps that weren't deleted. The last step must be the empty clause. A proof that ends without it is refused, however good its steps are.

| Step | Gives | The checker makes sure |
| :--- | :--- | :--- |
| `assert i` | the clause (Ai) | Ai is active at `K` |
| `def n t` | a new name `n` for the Boolean term `t` | `n` was never used; `t` has only older names |
| `gate n` | one of the clauses that say `n = t` for `and`, `or`, `not`, `=>`, `xor`, `ite`, `=` | the clause is in the operator's fixed list |
| `rup C hints` | `C` | assuming all of `C` false, the hints in their order become units and the last one is violated |
| `linear` | (not L1 or … or not Lm) | §4.3 |
| `round` | (not L or L') | §4.3 |
| `split t c` | (t <= c or t >= c + 1) | `t` is an integer term, `c` an integer |
| `product` | §4.3 | the four signs |
| `trans`, `cong` | (not a=b or not b=c or a=c); (not a1=b1 or … or f(a…)=f(b…)) | the terms match, sorts too |
| `rewrite r t` | (t = t') | `t'` is what rule `r` makes of `t`; `r` is in the closed list of doc 03 §1.1 |
| `expand f` | (f(a…) = body with a…) | a `define-fun` of the file |
| `delete` | nothing | the numbers exist and are active |

Later stages add `bit` (gates of bit operations, doc 03 §4) and `array`. An unknown step is a refusal. **The set is closed: there is no step "trust me".** What the solver can't put into these steps, it can't use for `unsat`.

It isn't Alethe, and isn't called so. The part with `rup` and `delete` can be written as LRAT for a question that's only Boolean.

### 4.3 Arithmetic steps

Terms of sort `Int` or `Real` are brought to the form `sum a_j * x_j + d`, with exact numbers and `x_j` any term that isn't a sum or a multiple.

- **`linear`.** Premises are L_i: `p_i <= 0`, `p_i < 0`, or `p_i = 0`. The step gives a multiplier for each: **not negative for the inequalities, any sign for the equalities**. The checker adds them up. All variables must cancel. What's left is a number `c` with `c <= 0` claimed, or `c < 0` if a strict premise has a positive multiplier. The step is good if that's false: `c > 0`, or `c = 0` and strict. A row of the solver's tableau is no premise: it's an equality that follows from the definitions of its slack terms, and those are equalities in the list with their own multipliers.
 **Known answer:** `x - y = 0`, `1 - x <= 0`, `y <= 0` with multipliers 1, 1, 1 give `1 <= 0`.
- **`round`.** From `sum a_j * x_j <= b` with all `a_j` integers, all `x_j` of sort `Int`, and `g` the greatest common divisor of the `a_j`, not 0: `sum (a_j / g) * x_j <= floor(b / g)`. Nothing else is rounded. In particular coefficients aren't rounded one by one: from `x/2 <= -1/2` that would give `0 <= -1`, though `x = -1` is a solution.
 **Known answers:** `2x = 1` gives `x <= 0` and `-x <= -1`, and `linear` ends it. 20,000 random rows were tried against all points of a square and none lost a solution.
- **`product`.** For terms `x`, `y` and numbers `a`, `b`: `(x - a) * (y - b)` isn't negative if both factors have the same sign. So four clauses, each with the two conditions **on the differences from `a` and `b`** and not on the signs of `x` and `y`:
 `x >= a` and `y >= b`, or `x <= a` and `y <= b`: then `x*y >= b*x + a*y - a*b`;
 `x >= a` and `y <= b`, or `x <= a` and `y >= b`: then `x*y <= b*x + a*y - a*b`.
 **Known answer:** at `a = b = 2`, `x = 3`, `y = 1` the first pair's conditions don't hold, and `3 >= 4` isn't claimed. Tried for all of −6 to 6 in four variables.
- **Division.** `div` and `mod` by a term `d`: the clause (`d = 0` or `x = d * div(x,d) + mod(x,d)`), and (`d = 0` or `0 <= mod < |d|`). SMT-LIB's `div` rounds so that the rest isn't negative: `div(-7, -2)` is 4. Division by 0 is a function of the first argument that nothing is known about.

### 4.4 The bytes

`npkp-1`, a binary file. Magic `NPKP0001`; SHA-256 of the question's file, 32 bytes; `K`, then the steps. Unsigned numbers are LEB128 with at most 10 bytes, the shortest form only; signed ones are `2*|n| + (n < 0)`; larger numbers are a length and the bytes. Each step is an opcode byte, its number, a length and its content, so a damaged step is found at its end. Terms have their own table in the proof, which the checker matches with the file's terms by structure and not by name.

Limits: a step 64 MiB, a proof 16 GiB, 2^31 steps, terms 256 deep in the checker's stack-free walk of 2^26 nodes. Beyond them the proof is refused with the reason `limit`, which isn't "wrong".

**LRAT** is written and read for `npkprove dimacs`, so that other people's checkers can judge the SAT part. Its text form: `ID literals 0 hints 0`, and `ID d IDs 0` for deletions. Original clauses have the numbers 1 to m in the file's order. Hints that begin a RAT part are negative: our writer never writes them, and our reader refuses them by name. The binary form isn't one format: CaDiCaL 1.7.3 writes an added clause's own number plainly and the hints doubled (`61 05 05 00 06 08 00` for `5 -2 0 3 4 0`), and other versions differ. So we write it for one pinned checker, with files from that checker as fixtures, and promise nothing about others.

### 4.5 The checker's limits as a program

- Its memory holds the active clauses with their literals, an index from numbers to clauses, the terms, and an assignment. That's in proportion to their total size and not to their number. A deleted clause is freed. The peak is measured and reported.
- It shares no code with the solver, has no recursion, and each loop has a measure. Nitpick's proofs for it have no `open` row that isn't explained one by one, and NIKOS reports no warning, with the list of functions it reached.
- It's as small as it can be. The size is counted and reported, and there's no number that it must stay under: a limit would push checks out of it.

### 4.6 Tests for the checker

`AT-04`, `AT-05`. Good proofs: each step kind by hand, a whole refutation of `(x or y)(not x or y)(x or not y)(not x or not y)`, and 200 from the solver.

Bad proofs, each of which must be refused, and with the right reason: a good proof of **another** file; of another `K` in the same file; an assertion that was popped; a wrong hint; hints in another order that don't become units; a missing last step; a last step that isn't empty; a deleted premise; a name defined twice; each arithmetic step with a multiplier's sign changed, a strict premise taken as not strict, a coefficient that isn't an integer; a number with a longer LEB128 form; a file cut at each byte. A change of a random byte isn't a bad proof by itself: some changes give another good proof. So a changed proof is judged by a second, slow checker in Python that works from this document, and the two must agree.
