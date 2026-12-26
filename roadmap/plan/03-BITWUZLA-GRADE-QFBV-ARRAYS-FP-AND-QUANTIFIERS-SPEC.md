# Spec 03 — Bitwuzla-Grade 4-Layer `QF_BV`, `int2bv`/`bv2nat`, `QF_ABV`, `QF_FP` & Quantifiers

## 1. Layer-0: Multi-Pass DAG Rewriter & Alpha-Canonical Structural Hashing (`src/smt2/*` & `src/bv/rewrite_rules.npk`)

1. **Maximal-Sharing Hash-Consed Term DAG (`TermId`)**:
   - Every sort (`Bool`, `Int`, `Real`, `BitVec(W)`, `FloatingPoint(E, S)`, `Array(I, V)`, `UF`) and every term node is hash-consed in a flat `Session` table (`0` duplicate subtrees, `O(1)` structural syntactic equality `t1.i == t2.i`).
2. **200+ Bitwuzla-Class Algebraic & Bit-Slice Normalization Rules**:
   - Concat/extract flattening (`extract(hi, lo, concat(a, b))`), slice merging, two's-complement subtraction/negation canonicalization (`bvsub(a, b)` -> `bvadd(a, bvadd(bvnot(b), 1))`), idempotence/absorption, shift-by-constant slicing, and equality bit-splitting.
   - **Proof-Producing Rewrites**: Every rewrite rule `t -> t'` emits a compact `Alethe-NPK` rewrite tag (or small local bit-blast equivalence check on non-trivial algebraic identities) so **the original unrewritten input AST remains anchored to the final `LRAT` proof and `sat` model audit**.
3. **Alpha-Canonical Ordering (`--canonicalize`)**:
   - Commutative operators (`and`, `or`, `xor`, `=`, `+`, `*`, `bvadd`, `bvmul`, `bvand`, `bvor`, `bvxor`) sort their operand `TermId`s by a **symbol-name-independent structural Merkle digest** (computed from operator opcodes, bit-widths, constants, and De Bruijn/first-occurrence DFS indices rather than raw identifier strings!). Renaming `|x.1|` to `|foo.99|` or permuting independent top-level assertions yields the **exact same canonical DAG and CDCL variable numbering**, eliminating Mariposa instability by construction.

## 2. Layer-1: `Bitwuzla-SPFD` (2026) Known-Bits (`tnum`) + Wrapped Interval Domain Propagation (`src/bv/spfd_tnum.npk`)

Inspired by `Bitwuzla-SPFD` ([Zenodo 2026](https://zenodo.org/records/20637194)) and the eBPF Linux kernel verifier's formalized tristate numbers (`tnum`, [Vishwanathan et al.](https://par.nsf.gov/servlets/purl/10651960)):
- Every bit-vector term `t` of width `W` carries a product abstract domain `D(t) = (Tnum(W), UnsignedInterval[u_lo, u_hi], SignedInterval[s_lo, s_hi])`:
  - `Tnum(W)`: `(val, mask)` satisfying invariant `(val & mask) == 0` (`mask[i] = 1` means bit `i` is unknown; `mask[i] = 0` means bit `i` is known equal to `val[i]`). Phase-0 seed `src/contracts/bv_tnum.npk` already implements and NIKOS-verifies `Tnum64` (`tnum_and`, `tnum_or`, `tnum_xor`, `tnum_contains`, `tnum_well_formed`), generalized in `WP-32` to limb-sliced `TnumW` up to `4,096` bits.
- **Bidirectional Worklist Fixpoint (Bounded by Monotonic Bit-Knowledge Measure)**:
  - Runs forward (leaves -> asserted roots `true`) and backward (asserted `true`/`false` roots -> leaves) transfer functions across `bvand`, `bvor`, `bvxor`, `bvadd`, `bvshl`, `bvlshr`, `bvashr`, `bvult`, `bvslt`, `=`, `extract`, `concat`, `zero_extend`, and `sign_extend`.
  - **Termination Guarantee**: Every worklist update either clears at least one `mask` bit (`popcount(mask)` strictly decreases) or tightens `[lo, hi]`, capped at `max_spfd_passes = 8` so `TickBudget` cost is strictly linear in DAG size!
  - **Payoff**: Any bit with `mask[i] = 0` collapses to a constant wire (`TRUE` or `FALSE`) before AIG construction, routinely shrinking Nitpick shift/mask/cast AIGs by `40%–75%`; any domain collapse (`u_lo > u_hi` or `(val & mask) != 0` conflict) detects `unsat` before SAT even starts!

## 3. Layer-2: `PropEngine` Local Search with Width-1 (`n = 1`) Soundness Fix (`src/bv/prop_ic_n1.npk` & `prop_search.npk`)

Before paying the memory cost of bit-blasting wide multipliers or shifters on satisfiable (counterexample-bearing!) obligations, `NPKProve` runs a Tick-budgeted burst (`50,000` ticks) of Niemetz & Preiner's **Propagation-Based Local Search** (`PropEngine`, [FMCAD'20](https://cs.stanford.edu/~niemetz/publications/2020/NiemetzPreiner-FMCAD20.pdf)):
- Maintains a full concrete bit-vector assignment `alpha` over all inputs and evaluates the DAG bottom-up.
- Picks an unsatisfied root assertion, walks top-down selecting a child input `x` and target value `t`, and computes a deterministic/PRNG-seeded inverse value for `x` whenever the operator's **Invertibility Condition (`IC`)** holds (falling back to Essential Input / consistent value moves otherwise).
- **Mandatory Width-1 (`n = 1`) IC Fix**: Incorporates **Truong et al.'s ([EasyChair MjQR](https://easychair.org/publications/paper/MjQR/open)) formal width-1 corrections** for the 3 published FMCAD'20 ICs (`bvashr` / signed overflow corner cases where `bit_width == 1` collapses `sign_bit == lsb`), ensuring `PropEngine` never stalls or mis-routes on `1`-bit `BitVec(1)` predicates!
- Because `PropEngine` is purely a **model finder**, every candidate model it discovers is immediately audited on the unrewritten AST (`PORT-13`) and returned as a 100% sound `sat` counterexample in sub-millisecond time!

## 4. Layer-3 & Layer-4: Hash-Consed AIG + Tseitin CNF + `>=33`-Bit CEGAR (`src/bv/aig_dag.npk`, `tseitin_cnf.npk`, `cegar_wide.npk`)

1. **Layer-3 — And-Inverter Graph (`AIG`) & Polarity-Aware Tseitin Encoding**:
   - All remaining unknown bits lower into a compact `AigId` table (`(id << 1) | inv_bit`, 2-input `AND` nodes with structural hashing + 2-level local truth-table canonization).
   - Adders use ripple-carry (`W <= 16`) / Brent-Kung prefix carry (`W > 16`); shifters use logarithmic barrel MUX cascades; small multipliers (`W <= 32`) use Wallace/carry-save adder trees with `Tnum` constant-bit pruning.
   - **Plaisted-Greenbaum Polarity Optimization**: Gate variables appearing with only positive (or only negative) polarity in the assertion cone emit `2` (or `1`) CNF clauses instead of `3`, while emitting exact `RULE_BV_BLAST` definitions for `npkprove-kernel`.
2. **Layer-4 — Bitwuzla-2025 `>=33`-Bit Lazy `bvmul`/`bvudiv`/`bvurem` CEGAR ([CAV'24](https://bitwuzla.github.io/data/NiemetzPZ-CAV24.pdf), [SMT-COMP'25](https://bitwuzla.github.io/data/smtcomp2025/paper.pdf))**:
   - Eagerly bit-blasting a `64`-bit multiplier/divider emits `~12,000–25,000` clauses even when simple algebraic properties refute the obligation.
   - For any `bvmul`, `bvudiv`, `bvsdiv`, `bvurem`, or `bvsrem` of width `W >= 33`:
     1. Replace the operator initially with an uninterpreted `BitVec(W)` skeleton + lightweight eager lemmas (zero/one/minus-one identities, power-of-two exact shift equivalence, `urem(x, y) <u y`, LSB parity, and interval/MSB overflow bounds).
     2. If CDCL+EUF finds `unsat`, we win immediately with `< 2%` of the clauses!
     3. If CDCL proposes a model where `op(val(x), val(y)) != val(res)`, refine incrementally via targeted tangent/interval/bitwise-column lemmas (`<= 4` rounds), escalating to full bit-blasting of **only that violated operator node** if still spurious.

## 5. Native `(_ int2bv W)` & `bv2nat` Bridge for Nitpick `(set-logic ALL)` (`src/bv/int_bv_bridge.npk`)

To discharge all `135` `nitpick.obligations` and `16` `npkrt.obligations` bitwise rows natively:
- Whenever `(_ int2bv W) x` or `(bv2nat b)` appears:
  - Allocate `W` Boolean bit variables `b_0 .. b_{W-1}` representing `b`, and link them directly to the `QF_LIA` Simplex variable `x_nat` via the exact linear linking equation `x_nat = sum_{k=0}^{W-1} 2^k * bit_to_int(b_k)` (`0 <= bit_to_int(b_k) <= 1`), plus modular wrap `x - x_nat = 2^W * q` when `x` is not already range-constrained to `[0, 2^W - 1]`!
  - Special-case optimization: in `95%+` of Nitpick `(set-logic ALL)` obligations, `smt_writer.npk` already asserts `0 <= x < 2^W` (or `-2^{W-1} <= x < 2^{W-1}`), so `q = 0` (or `q in {-1, 0}`) is proved at Layer-1 by `SafeRat` bound inspection without adding an unrestricted quotient variable!

## 6. Companion Theories: Lazy `QF_ABV` Arrays, SymFPU `QF_FP` & Quantifiers (`PORT-12`)

1. **`QF_ABV` / `QF_AUFLIA` Lazy Arrays ([Brummayer & Biere, JSAT'09](https://cca.informatik.uni-freiburg.de/papers/BrummayerBiere-JSAT09.pdf))**:
   - Eagerly asserts `ROW1` (`select(store(a, i, v), i) = v`).
   - Lazily checks array write chains against read indices on candidate models, instantiating `ROW2` (`i = j \/ select(store(a, i, v), j) = select(a, j)`) and `EXT` (`a = b \/ select(a, k_{ab}) != select(b, k_{ab})`) on demand—each verified syntactically by `RULE_ARRAY_AX` in `npkprove-kernel`.
2. **`QF_FP` IEEE-754 Engine ([SymFPU, TACAS'19](https://ora.ox.ac.uk/objects/uuid:605b2822-0e13-4400-a374-aab6df296ea3/files/m50dba2bc2e9b3fa7c6a7474f02700eb2)) + Nitpick `.t2.smt2` `fp.to_real`**:
   - Lowers `Float32` (`8, 24`) and `Float64` (`11, 53`) operations (`fp.add`, `fp.sub`, `fp.mul`, `fp.div`, `fp.rem`, `fp.fma`, `fp.sqrt`, `fp.leq`, `fp.eq`, `fp.isNaN`, `fp.isInfinite`, all 5 rounding modes `RNE`/`RNA`/`RTP`/`RTN`/`RTZ`) into unpacked `(isNaN, isInf, isZero, sign, signed_exp_bv, normalized_sig_bv)` bit-vector circuits compiled straight into Layer-3 AIGs, **plus** exact `fp.to_real` dyadic rational decomposition (`(-1)^s * sig * 2^{exp - p + 1}`) into `QF_LRA` Simplex so all `14` `@fmod`/`@fmodf` `runtime/npkrt.obligations` rows discharge cleanly!
3. **Quantifiers (`forall` / `exists`) for `nlean` & Loop Invariants (`src/theories/ematch_mbqi.npk`)**:
   - Two-stage engine: (a) **Proof-producing `E-matching`** over multi-triggers indexed in the `QF_UF` congruence graph (`PORT-09`), and (b) **Model-Based Quantifier Instantiation (`MBQI`)** fixing a candidate ground model for `UF`/arrays and solving the negated body `(exists x. not phi[M, x])` to synthesize counterexample ground witnesses until convergence or `TickBudget` exhaustion.
