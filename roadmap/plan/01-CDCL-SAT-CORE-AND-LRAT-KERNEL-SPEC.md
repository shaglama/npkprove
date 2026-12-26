# Spec 01 — Zero-Float CDCL SAT Core & Streaming `<1,500`-LOC `LRAT` Kernel

## 1. Design Philosophy: CaDiCaL 2.x + Kissat 4.x Power, Zero Floating Point, Native `LRAT`

`NPKProve`'s propositional engine (`src/sat/*`) and its standalone proof checker (`src/kernel/*`) are co-designed from line 1:
1. **Strict Zero-Float Determinism**: Every score, decay factor, LBD moving average, phase-switch interval, and `TickBudget` counter is represented in `int64` / `uint64` arithmetic. Given identical input (or alpha-equivalent input under `--canonicalize`), `npkprove` executes the **exact same sequence of decisions, propagations, conflicts, and clause deletions** on every OS, CPU microarchitecture, and compiler optimization level (`-O0` vs `-O2`).
2. **Always-On Zero-Allocation `LRAT` Hint Chains**: Following Pollitt, Fleury & Biere ([SAT'23](https://m-fleury.github.io/ox-hugo/PolittFleuryBiere-SAT2023.pdf)) and CaDiCaL 2.0 ([CAV'24](https://cca.informatik.uni-freiburg.de/papers/BiereFallerFazekasFleuryFroleyksPollitt-CAV24.pdf)), every original, theory-lemma, and learned clause receives a monotonic 64-bit `LratId` (`1..M`). Because `1-UIP` conflict analysis, minimization, `OTFS`, vivification, and `BVE` already traverse the antecedent clauses that justify each derived clause, recording their `LratId` chain in a flat ring arena adds `< 4%` runtime overhead while enabling linear-time RUP verification without post-hoc DRAT backward search!

## 2. Memory Layout & Cache-Line Engineering (`src/sat/clause_arena.npk` & `watcher.npk`)

- **Literal Encoding (`Lit`)**: `code = (var_idx << 1) | sign_bit` (`var_idx >= 1`; `code ^ 1` negates in 1 cycle; `code >> 1` recovers `var_idx`).
- **Flat Word Clause Arena (`uint32[]`)**:
  - No per-clause heap pointers (`alloc` is called only for geometric growth of flat `Session` arenas). Each `ClauseId` is a `uint32` word offset into `clause_db: uint32[]`:
    - `word[0]`: `[redundant:1 | tier:2 | vivified:1 | reason_lock:1 | garbage:1 | used:2 | lbd:12 | searched_pos:12]`
    - `word[1]`: `size: uint32` (number of literals `>= 3`; binary clauses never enter `clause_db`!)
    - `word[2..3]`: `lrat_id_lo`, `lrat_id_hi` (`uint64` monotonic `LratId`)
    - `word[4 .. 4 + size - 1]`: `lits[0 .. size - 1]`, maintaining the classic invariant that `lits[0]` and `lits[1]` are the two watched literals.
- **Inline Binary Watch Fast-Path + Blocking Literal (`WatchEntry`)**:
  - Over `70%` of BCP (Boolean Constraint Propagation) traversals inspect binary clauses or already-satisfied long clauses. Each entry in `watches[lit.code]` is a 16-byte struct `{ Lit:blocker; int32:tag_or_cid; int64:bin_lrat_id; }`:
    - If `tag_or_cid < 0`: **Inline Binary Clause** `(lit, blocker)` with `LratId = bin_lrat_id` — propagated immediately in L1 cache without touching `clause_db`!
    - If `tag_or_cid > 0`: Long clause at `ClauseId = tag_or_cid`. If `value(blocker) == TRUE`, BCP skips loading `clause_db[cid]` completely!
    - Every watch-list inspection charges `1` tick to `TickBudget` (matching Kissat's `mems` determinism metric).

## 3. Conflict Analysis, Minimization, `OTFS` & `LSCB` (`src/sat/analyze_1uip.npk`)

1. **Iterative `1-UIP` Resolution + Ordered `LRAT` Chain**:
   - Walking the trail backward from the falsified conflict clause `C_conflict`, resolve literals at the conflict level `lvl_c` until exactly one literal at `lvl_c` remains (the First Unique Implication Point, `uip_lit`).
   - Append each resolved reason clause's `LratId` to `proof_chain[]`. Note: in `LRAT`, unit propagation hints are listed in **propagation order** (reverse of resolution order, or topological dependency order when minimizing).
2. **Iterative Stamp-Based Clause Minimization (Zero Recursion)**:
   - For each non-UIP literal `q` at decision level `< lvl_c` in the tentative learned clause, run an explicit stack DFS over `reason(var(q))` using 4-state `stamp[v]` (`UNSEEN`, `REMOVABLE`, `POISON`, `KEEP`) bounded by a level bitmask (`abstract_level_mask`). Every eliminated literal prepends its reason's `LratId` in topological order so the minimized clause remains a **single valid RUP step** (`1` LRAT addition line, no auxiliary clauses needed!).
3. **On-The-Fly Self-Subsumption (`OTFS`)**:
   - If resolving `C` with reason `R` produces a resolvent of size `|C| - 1` that subsumes `C`, strengthen `C` in-place, emit a `1`-step LRAT addition `LratId_new` + deletion of `LratId_old`, and continue.
4. **Lazy Strong Chronological Backtracking (`LSCB`, [SAT'24](https://arxiv.org/html/2501.07457v1))**:
   - When `conflict_level - backtrack_level > chrono_threshold` (default `100`), backtrack chronologically to `conflict_level - 1` while lazily re-assigning out-of-order trail literals cleanly so `2-watched-literal` invariants and DPLL(T) theory-trail sync markers remain 100% sound.

## 4. Focused/Stable Alternation, Zero-Float `Q32.32` EMAs & Decision Queues (`src/sat/decide_phases.npk`)

Following Biere & Fleury ([POS'20](https://fmv.jku.at/papers/BiereFleury-POS20.pdf)), `NPKProve` alternates Tick-budgeted **Focused Mode** (fast clause learning & local refutation) and **Stable Mode** (global model finding & satisfiable branch stabilization):

- **Focused Mode**:
  - **Queue**: **VMTF** (Variable Move-To-Front) array-backed doubly-linked list ordered by integer `btab[v]` conflict timestamps (`O(1)` bump, `O(1)` amortized unassigned cursor update on backtrack).
  - **Restarts**: Zero-float `Q32.32` Glucose dual-EMA (`src/contracts/cdcl_types.npk`):
    - `fast_ema` (`shift_k = 5`, i.e., `alpha = 1/32`) vs `slow_ema` (`shift_k = 14`, i.e., `alpha = 1/16384`).
    - Restart triggers iff `fast_ema * 100 > slow_ema * 125` (with trail-reuse saving decisions whose score exceeds the top unassigned VMTF variable).
- **Stable Mode**:
  - **Heap**: Binary max-heap indexed by `int64` **Fixed-Point EVSIDS** activity (`act[v]` starts at `0`, bumps by `inc` where `inc` scales via integer `(inc * 20) / 19`—i.e., decay `0.95`—and rescales `act[v] >>= 30`, `inc >>= 30` whenever `act[v] > (1 << 58)`, **zero `double` floats!**).
  - **Restarts**: Reluctant-doubling integer **Luby** sequence (`luby_next` `{u, v}` * `base_conflicts = 512`).
  - **Phases**: **Target Phases** + **Best Phases** (recording the deepest conflict-free partial assignment ever reached) + periodic `WalkSAT` local-search rephasing every `32,768` conflicts.

## 5. Proof-Producing Inprocessing & Incremental `constrain()` (`src/sat/tier_reduce.npk`, `vivify.npk`, `bve_probe.npk`)

1. **3-Tier Clause Database Management**:
   - `CORE` (`LBD <= 2`, kept permanently unless subsumed), `TIER1` (`3 <= LBD <= 6`, promoted on second conflict use, demoted to `TIER2` if unused across 2 reductions), and `TIER2` (`LBD >= 7`, sorted by `(used, -lbd, -size)` and pruned by 50% every `2,000 + 500 * k` conflicts, emitting explicit `LRAT` `d <id1> <id2> ... 0` deletion records so `npkprove-kernel` reclaims memory in lockstep!).
2. **Multi-Tier Vivification ([Kissat POS'25](https://cca.informatik.uni-freiburg.de/biere/talks/Biere-POS25-talk.pdf))**:
   - Temporarily decides `!l_1, !l_2, ...` of candidate `TIER1`/`CORE` clauses at level 0+: if BCP hits a conflict or implies `l_k` early, the clause is shortened in-place and its `LRAT` RUP hint list is extracted directly from the temporary conflict trail.
3. **Bounded Variable Elimination (`BVE`) & Failed-Literal Probing**:
   - Eliminates variables with `|pos_occs| * |neg_occs| <= |pos_occs| + |neg_occs| + bound` that are **not** frozen by incremental `push`/`pop` frames or DPLL(T) theory atoms, recording RAT witness literals in `LRAT` + reconstruction stack entries for `sat` model extension.
4. **Incremental `push` / `pop` & CaDiCaL 2.0 `constrain()`**:
   - Nitpick's `NNNN.smt2` files execute dozens of `(push)` / `(assert (! ... :named o_k))` / `(check-sat)` / `(pop)` scopes per module. `NPKProve` compiles each scope `s` via a frame-selector literal `sel_s` (passed as an assumption or temporary `constrain` clause), retaining all globally valid `CORE`/`TIER1` learned clauses across obligations in the same function while retiring `sel_s` cleanly upon `(pop)` and extracting minimal unsat cores straight from the final conflict clause over `{sel_s, named_h_i}`!

## 6. The Trusted Kernel (`npkprove-kernel`, `src/kernel/*`, `< 1,500` LOC)

`npkprove-kernel` is a standalone, single-purpose Nitpick executable (and embeddable library module `PORT-04`) obeying **four ironclad TCB rules**:
1. **Under `1,500` lines of `.npk`**, `0` unsafe casts, `0` recursion, `100%` of loops annotated with `decreases`, and **`100%` proven `SAFE` by both `npkc --obligations` and `NIKOS` (`0` warnings, `0` open obligations)**.
2. **Dual Proof Formats**:
   - **Standard `LRAT` (ASCII & Binary LEB128)**: Compatible 1-for-1 with `cake_lpr` and Lean 4 `BVDecide.LRAT.Checker` (`'a'`/`0x61` addition + signed varint literals + `0` + signed varint RUP/RAT hints + `0`; `'d'`/`0x64` deletion + varint IDs + `0`).
   - **`Alethe-NPK` (Theory-Extended `LRAT`)**: Adds **4 small, self-contained theory-axiom validators** that certify non-propositional leaf clauses before feeding their `LratId` into the `LRAT` RUP checker:
     1. **`RULE_FARKAS`**: Exact `BigInt`/`SafeRat` linear combination `sum_{j=1}^m lambda_j * (a_j^T x <= b_j)` (`lambda_j >= 0`, strict `<` tracking) yielding `0^T x <= c` with `c < 0` (or `0 < 0`), plus **`RULE_LIA_CEIL_DIV`** (`d * a^T x <= b` with `d > 0`, `d | a` => `a^T x <= floor(b / d)`).
     2. **`RULE_EUF_CONG`**: Transitivity chain `t_0 = t_1, ..., t_{k-1} = t_k => t_0 = t_k` and functional congruence `a_1 = b_1, ..., a_r = b_r => f(a_1..a_r) = f(b_1..b_r)`.
     3. **`RULE_BV_BLAST`**: Local gate-level equisatisfiability rules for bit-vector Tseitin definitions (`and`, `or`, `xor`, `full_adder_sum`, `full_adder_carry`, `ult_stage`, `mux`, `int2bv_bit`).
     4. **`RULE_ARRAY_AX`**: Direct syntactic check of `ROW1` (`select(store(a, i, v), i) = v`), `ROW2` (`i = j \/ select(store(a, i, v), j) = select(a, j)`), and `EXT` (`a = b \/ select(a, sk_ab) != select(b, sk_ab)`).
3. **Streaming `O(|active_clauses|)` Forward Mode + Optional 2-Pass Backward Cone Trimming**:
   - In live in-memory mode and streaming file mode, `npkprove-kernel` maintains only currently active (undeleted) clauses in a flat arena (`d` steps immediately mark slots free), avoiding `LRAT-Catcher`'s documented `36.6 GB` syntax-tree trap. For offline `nlean` export, an optional 2-pass backward cone-of-influence pass strips every unused learned clause before emitting the final trimmed certificate.
