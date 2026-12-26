# Spec 02 — Exact `BigInt`/`SafeRat`, `QF_UF`, Certified `QF_LIA`/`QF_NIA` & Nitpick Bridge

## 1. Why Arithmetic Is Priority #1 for Nitpick

As established in Spec 00, **`8,133` of `8,268` (`98.3%`)** encoded rows in `nitpick.obligations` and **`373` of `408` (`91.4%`)** rows in `runtime/npkrt.obligations` are integer arithmetic (`QF_LIA`, `QF_NIA`, `QF_UFLIA`), featuring:
- Exact decimal `2^n` range guards up to **`4,096` bits** (`smt_writer.npk:pow2_dec`);
- Truncating signed division and remainder helpers (`npk_sdiv`, `npk_srem`);
- Loop termination (`decreases`), slice bounds (`0 <= idx < slice.len`), `limit` / `limit-subsume` contract implications, and `stack-depth` call-graph sums.

`NPKProve` solves this workload with **zero floating-point Simplex rounding** (unlike GLPK/SOPLEX approximations) and **zero `libgmp` C dependency**.

## 2. 3-Tier Exact Rational Arithmetic (`src/bigint/*`, `PORT-08`)

1. **Tier-A Fast Path — Inline `SafeI64` / `SmallRat`**:
   - Every rational scalar `q` is a 16-byte value `{ int64:num; int64:den; }`:
     - When `den > 0`: **Inline `SmallRat`** representing `num / den` in lowest terms (`gcd(|num|, den) == 1`).
     - Arithmetic (`add`, `sub`, `mul`, `div`, `cmp`) widens intermediates to `int128` inside Nitpick (`(a.num => int128) * (b.den => int128)`), checks if the reduced result fits in `[-2^62, 2^62 - 1]`, and returns inline with **zero heap traffic**. On `99%+` of Nitpick `overflow`/`bounds`/`terminate` rows, **not a single `BigInt` limb is allocated**!
     - When `den == 0`: `num` holds a `BigRatId` index (`>= 1`) into the `Session` `BigInt` limb arena.
2. **Tier-B Overflow Fallback — Arena `BigInt` & `BigRat`**:
   - Magnitude stored in little-endian `uint32[]` limb slices inside an append-only scratch/epoch arena (`sign: int8`, `offset: uint32`, `len: uint32`), supporting arbitrary-precision decimals up to and beyond `4,096` bits (`128` `uint32` limbs).
   - Exact GCD normalization uses **iterative Stein binary GCD** (`decreases` measure on bit-length sum), avoiding slow multi-word Euclidean division inside inner Simplex pivots.

## 3. Proof-Producing `QF_UF` Congruence Closure (`src/euf/*`, `PORT-09`)

1. **Curried Binary Application Graph + Flat Union-Find**:
   - Arbitrary `k`-ary uninterpreted applications `f(t_1, ..., t_k)` are curried into binary `App(a, b)` nodes (`EufNodeId`), keeping signature table entries fixed-size (`16` bytes: `(rep(a), rep(b)) -> EufNodeId`).
2. **Directed Proof-Forest `explain(u, v)` (Nieuwenhuis & Oliveras)**:
   - Union-find merges compress `rep[]` for `O(alpha(n))` lookups, while a separate **uncompressed proof tree** stores exact oriented justification edges: either a direct literal `Lit` (`x = y` asserted on the SAT trail) or a `Congruence(App(a_1, b_1), App(a_2, b_2))` record.
   - When a disequality `u != v` conflicts with `rep(u) == rep(v)`, an iterative Lowest Common Ancestor (`LCA`) worklist walks the proof forest, collects the minimal set of SAT trail equality literals, and emits **both** the DPLL(T) conflict clause and its `RULE_EUF_CONG` certificate for `npkprove-kernel`!

## 4. Certified Dual Simplex (`QF_LRA`) & Exact Integer Closure (`QF_LIA`, `PORT-10`)

### 4.1 Dutertre & de Moura (`CAV'06`) Dual Simplex (`src/arith/dual_simplex.npk`)
- **Canonical Tableau Separation**:
  - Every linear term `sum a_j x_j` is slack-named `s_i = sum a_j x_j` so **all bounds (`l_k <= v_k <= u_k`) live strictly on single variables** (basic `B` and non-basic `N`), and the tableau `s_i = sum_{j in N} A_{ij} x_j` remains invariant across incremental `(push)`/`(pop)` scopes!
  - Strict inequalities `t < c` over `Int` normalize immediately to `t <= c - 1`; over `Real` (Tier-2 `.t2.smt2`), values use symbolic infinitesimals `Val = (q: SafeRat, eps: SafeRat)` (`q + eps * delta`), handled natively in `SafeRat` pairs.
- **Anti-Cycling & Tick Accounting**:
  - Uses steepest-slack basic variable selection for the first `64` pivots of a `check()`, switching deterministically to **Bland's smallest-`VarId` rule** thereafter so termination is mathematically guaranteed (`decreases` bounded by finite basis count, charging `1` tick per sparse row operation).
- **Zero-Search Exact Farkas Certificate Extraction**:
  - When basic variable `x_i` violates its upper bound (`val(x_i) > u_i`, or `val(x_i) < l_i`) and **no non-basic variable `x_j` in row `i` has slack to improve `x_i`**:
    - Row `i` itself (`x_i - sum_{j in N} A_{ij} x_j = 0`) provides the **exact rational Farkas multipliers**!
    - Specifically, setting `lambda_i = 1` on `x_i >= l_i` (or `-1` on `x_i <= u_i`) and `lambda_j = A_{ij}` across the active upper/lower bound literals of `x_j in N` yields `sum lambda_k * bound_k <=> 0 <= negative_slack`. Clearing denominators produces an integer `RULE_FARKAS` step verified in `O(row_nnz)` time by `npkprove-kernel`!

### 4.2 `QF_LIA` Integer Closure without Floating-Point Soundness Bugs (`src/arith/lia_cuts_bnb.npk`)
1. **Row GCD Infeasibility Pre-Check (`lp.dio` Parity)**:
   - For any equality row `sum_{k} c_k x_k = b` over integer variables (after clearing `SafeRat` denominators), compute `g = gcd(|c_1|, ..., |c_m|)`. If `g` does not divide `b`, emit a 1-step `RULE_LIA_CEIL_DIV` UNSAT certificate immediately!
2. **Exact `SafeRat` Gomory Mixed-Integer Cuts + Branch-and-Bound**:
   - When Simplex finds a rational model where integer variable `x_i` has fractional assignment `v_i = p / q` (`q > 1`):
     - First check if row `i` contains only integer variables; if so, construct the **exact `SafeRat` fractional Gomory cut** (zero IEEE-754 float operations, eliminating the entire class of STORM Z3/cvc5 soundness bugs) and certify it via `RULE_FARKAS` + `RULE_LIA_CEIL_DIV` (`sum floor(A_{ij}) x_j <= floor(rhs)`).
     - After `max_cuts_per_node = 8` (or large limb growth `> 256` bits), split via DPLL(T) **Theory Branch-and-Bound** lemma `(x_i <= floor(v_i)) \/ (x_i >= ceil(v_i))` (a tautology over `Int`, certified directly as an `Alethe-NPK` `lia_split` axiom!).
3. **Difference-Logic (`QF_IDL`) Fast-Path (`src/arith/idl_bellman.npk`)**:
   - Over `60%` of Nitpick's `bounds` and `terminate` obligations have purely difference-logic atoms (`x - y <= c`, `i < len`, `0 <= i`). When the parser detects `QF_IDL`, `NPKProve` runs a specialized Bellman-Ford / negative-cycle shortest-path detector first: any negative cycle `x_0 - x_1 <= c_1, ..., x_k - x_0 <= c_{k+1}` with `sum c_r < 0` yields `lambda = (1, 1, ..., 1)` (`RULE_FARKAS`) in microseconds without building a Simplex tableau!

## 5. `QF_NIA` & Native `npk_sdiv` / `npk_srem` Lowering (`src/arith/nia_sdiv.npk`)

Nitpick's `smt_writer.npk` emits nonlinear integer terms primarily for variable-by-variable multiplication (`x * y`) and truncating signed division/remainder (`npk_sdiv`, `npk_srem`):
1. **Constant & Power-of-Two Exact Rewriting**: Multiplications/divisions by constants (including `4,096`-bit `2^n` range guards) lower directly to linear `QF_LIA` rows + exact floor/quotient constraints (`a = b * q + r`, `0 <= |r| < |b|`, sign-agreement with dividend `a`).
2. **Incremental Linearization (cvc5 / MathSAT CEGAR Schema)**:
   - Replace `m = x * y` with uninterpreted `UF` variable `m_xy` + eager zero/unit/sign axioms (`x = 0 => m_xy = 0`, `(x > 0 /\ y > 0) => m_xy > 0`).
   - Whenever `QF_LIA` proposes a model `(x_0, y_0, m_0)` with `m_0 != x_0 * y_0`, refine via **exact tangent-plane lemmas** (`m_xy >= y_0 * x + x_0 * y - x_0 * y_0` on matching signs) and monotonicity lemmas.
3. **Bounded-Width Bit-Blast Escalation**:
   - Because Nitpick variables carry explicit type range assertions (`-2^63 <= x < 2^63`), if `QF_NIA` linearization exceeds `512` ticks and operand intervals fit within `<= 64` bits, `NPKProve` automatically dispatches the nonlinear cone to `PORT-11` (`QF_BV` carry-save multiplier/divider + `>=33`-bit CEGAR) with certified bit-blast equivalence!

## 6. Drop-In Nitpick Bridge, `arbiter` & `.npk` Counterexample Explainer (`src/nitpick/*`, `PORT-06`)

- **P-7 Drop-In `-smt2` Driver**: Matches `npkg/verify.npk` & `npkg/toolchain.npk` down to `-version` output format, `rlimit=<N>` -> `max_ticks = N`, `lp.dio=false` toggle, and strict 1-line-per-`(check-sat)` stdout.
- **Native `npkprove nitpick <obls_dir>` & Source-Mapped Explainer**:
  - Reads `index.txt` and all 12 columns of `rows.txt` (`idx, fn, file, line, col, kind, role, domain, tier, smt_file, label, detail`).
  - Automatically pairs Tier-1 `NNNN.smt2` obligations that return `unknown`/`sat` on floating-point approximations with their Tier-2 `NNNN.t2.smt2` `Real`-interval twins (`npkg` Tier-2 parity).
  - On any unproved `open` obligation (`sat` on `not <goal>`), strips internal SSA `.k` suffixes (`|i.3|` -> `i = 9223372036854775807`), highlights the exact `.npk` expression at `file:line:col`, and prints a concrete Nitpick contract suggestion (e.g., `requires (n < 9223372036854775807i64)` or `invariant (0i64 <= i && i <= buf.len)`).
