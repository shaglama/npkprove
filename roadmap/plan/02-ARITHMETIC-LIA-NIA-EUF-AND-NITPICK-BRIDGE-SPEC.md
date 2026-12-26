# 02 — Exact Numbers, Functions, Integers, Products & Nitpick's Files

## 1. Exact numbers

- **Small:** a numerator and a denominator in `int64`, reduced, denominator positive, both between −2^62 and 2^62. Sums and products are made in `int128`, reduced and tested. If the result doesn't fit, the large form is used, and an `int64` never wraps.
- **Large:** a sign and 32-bit limbs in one array, for whole numbers and pairs of them. The greatest common divisor is found by shifts and subtraction. A limit of 1,048,576 bits for one number; beyond it, `unknown`, reason `resource`.
- A number knows which form it has by a tag of its own, and not by a denominator of 0.
- For strict inequalities over `Real` a value is `q + e * delta` with `delta` a positive number smaller than any that matters. After a model is found, a real `delta` is worked out, so that the evaluator can test plain numbers.
- The checker has its own code for whole numbers, small and slow (`src/kernel/int.npk`).

## 2. Functions and equality

- Terms `f(a, b)` are entries `(f, class of a, class of b)`. A table finds two entries that are equal after a merge. Classes are joined by size with a list of what was changed; undoing a level takes the list back. Paths aren't shortened, so there's nothing hidden to undo.
- For each merge an edge says why: an assertion's literal, or two entries with equal arguments. The explanation of `a = b` walks the edges to where the two paths meet, and gives `trans` and `cong` steps. It's **an** explanation: every edge in it is needed for this path, and another path can be shorter.
- Known answer: `a = b`, `f(a) != f(b)`: one `cong` step and one `rup`.

## 3. Real and integer linear questions

**Rows.** Each different sum in the question gets a name `s = sum a_j * x_j`; bounds are on names and variables only. The rows stay when the search goes back; bounds are taken back.

**Finding a solution of the bounds** (Dutertre and de Moura). A basic variable outside its bounds is chosen, and with it a non-basic one in its row that can move the right way.
- For the first 64 exchanges of a call the basic variable that's furthest out is chosen; after that Bland's rule for **both** choices: the smallest variable among the basic ones outside their bounds, and the smallest among the non-basic ones that can move. Bland's rule on both sides is what ends the walk; on one side it isn't enough.
- An integer `x < c` is written as `x <= c - 1`, with `c` rounded up first.

**A row that can't be mended is a refutation.** Say the basic `s` is below its lower bound `l`, and `s = sum A_j x_j`, where each `x_j` with `A_j > 0` is at its upper bound `u_j` and each with `A_j < 0` at its lower bound `l_j`. The `linear` step has these premises, brought to `<= 0`:

| Premise | Multiplier |
| :--- | :---: |
| `l - s <= 0` | 1 |
| `s - sum A_j x_j = 0` (the row) | 1 |
| `x_j - u_j <= 0`, for `A_j > 0` | `A_j` |
| `l_j - x_j <= 0`, for `A_j < 0` | `-A_j` |

The multipliers of the inequalities are never negative. For an `s` above its upper bound the signs of the row and of the cases change. The row itself comes from the definitions of the names by adding multiples of them, so the solver keeps for each row which definitions it's made of, or works it out when it's needed. Both roads are tested, with negative `A_j`, strict bounds and 200-digit numbers.

**Integers.** When the solution has a fraction where an integer is due, in this order:
1. **A row with only integer variables, fixed ones put in,** whose equality has coefficients with `g` not dividing the constant: `round` in both directions and `linear`. A row that's all zeros needs no rounding: `linear` alone.
2. **Cuts.** A cut is a sum of premises with multipliers that aren't negative, followed by `round`. It's used only when the solver has those multipliers and the sum has integer coefficients over integer variables. The textbook's fractional cut in the names of the simplex is turned into this form by putting the bounds in; if that doesn't work out, the cut isn't used. At most 8 for a node, and none with numbers over 256 bits.
3. **Split:** `x <= floor(v)` or `x >= floor(v) + 1`, the step `split`.

Splitting may go on forever where no bound holds a variable. The limit on ticks then gives `unknown`. So `QF_LIA` isn't decided completely here, and the documents don't say so.

**Differences.** When all rows are `x - y <= c`, a search for a negative cycle comes first. Its proof is `linear` with all multipliers 1. Known answer: `x - y <= 0`, `y - x <= -1`.

## 4. Integers and functions together

Nitpick's `QF_UFLIA` and `QF_UFNIA` have functions with integer arguments and results. The two solvers share the integer terms that occur in both ("shared terms").

- Each solver takes the equalities between shared terms that the other finds. Integers can also force an "either or", so exchange isn't enough: **for two shared terms with equal values in the integer solution, the search decides `t1 = t2` or `t1 < t2` or `t1 > t2`** before it says `sat`.
- This is enough for integers with free functions, since both have infinite models of the needed kind. It isn't claimed for bits, which have finitely many values, or for the conversions between integers and bits. Those have their own link (doc 03 §5), and with them a `sat` stands only because the assignment is evaluated.
- The model has a number for each integer, a truth value for each Boolean, and for each function a finite table and a value for everything else. Division by 0 is such a table too: the same dividend gives the same result.

## 5. Products and Nitpick's division

- A product with a constant is linear.
- `x * y` is a new integer term `m` for the linear solver. If the solution has `m` different from `x * y`, a lemma that this solution breaks is added: zero (`x = 0` or `y = 0` exactly when `m = 0`), signs, `|m| >= |x|` for `y != 0`, and the four `product` steps at the present values of `x` and `y`. All are the `product` step with suitable `a` and `b`, or follow from it.
- Known answer for the step: doc 01 §4.3. With the condition "on matching signs" of `x` and `y`, as an earlier text of this plan had it, `x = 3, y = 1` would have been lost at `a = b = 2`.
- After 64 rounds: `unknown`. There's no complete method for products of integers, and a time limit doesn't make one.
- **`npk_sdiv`, `npk_srem`.** The files define them with `define-fun`, by `ite` over `div`. They're expanded, and the steps for `div` and `mod` do the rest. The meaning is taken from the file and never assumed. The test has all pairs from −8 to 8 and says what's due for a divisor of 0 as the definition has it.
- **Bits for bounded products** wait for Stage 3. When both factors have bounds from the question, the product has bounds too, in general twice as many bits; the width is worked out for each step of the calculation before anything is turned into bits.

## 6. Nitpick's files

**`-smt2`.** Files, words and lines as in doc 00 §1.2. Options are read as follows:

| Option | |
| :--- | :--- |
| `rlimit=N` | Ticks for each question (doc 01 §3). 20,000,000 ticks aren't 20,000,000 of Z3's units. |
| `smt.random_seed=N`, `sat.random_seed=N` | Accepted. There's no randomness in the first release, so they change nothing. |
| `lp.dio=false` | Accepted, changes nothing. |
| `timeout=`, `-T:`, `-t:` | Refused, as `npkg` refuses them |
| Any other | Refused by name, exit 2 |

A file with a command, sort or function that isn't supported: the questions that don't have it active are answered, the others are `unknown`. Text that isn't SMT-LIB: exit 2 and **no line at all** on standard output, so that nobody counts lines of a file that was read by half.

**`--explain`'s commands**, for the one question of such a file, after its `(check-sat)` and before its `(pop)`: `(get-model)` after `sat`; `(get-unsat-core)` after `unsat`: the named assertions that the checked proof uses, which is enough for the refutation and maybe not the smallest set; `(get-info :reason-unknown)` after `unknown`. Each in the wrong place is an `(error "...")` line, as SMT-LIB says.

**`arbiter`.** It reads `index.txt` and `rows.txt`, compares their counts, and answers every file. For each row it looks up the hash in the manifest:

| `npkprove` | Manifest | Result |
| :--- | :--- | :--- |
| `unsat`, proof checked | `discharged` | agrees |
| `sat`, evaluated | `open` | agrees |
| `unsat`, proof checked | `open` | **contradiction**, exit 4 |
| `sat`, evaluated | `discharged` | **contradiction**, exit 4: a run-time check was perhaps taken out wrongly |
| `unknown` | anything | not decided, with the reason; counted |
| `unsat` or `sat` | `budget` | decided more than Z3 did |
| anything | hash isn't there | the manifest is of another program: error, exit 2 |

A second question of a float row (`.t2.smt2`) counts only as `npkg` counts it: asked where the first was `unknown`, and only `unsat` means anything.

A contradiction isn't blamed on anybody by the program. It writes the file cut down to that question, both answers, the proof or assignment, the versions and digests of all programs. Then a person looks: at the checker's rule, the evaluator, the reader, Z3, the encoder, and whether the two were really asked the same.

**Rows without a question** (`unencoded`, `checker`, `stack-depth`) are counted and left alone.
