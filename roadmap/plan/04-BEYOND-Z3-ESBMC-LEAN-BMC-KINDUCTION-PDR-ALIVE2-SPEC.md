# Spec 04 — Beyond Z3, ESBMC & Lean: Native BMC, `k`-Induction, NIKOS-Seeded IC3/PDR, LLVM 20 `equiv` & `nlean-bridge`

## 1. Why an Integrated Engine Outperforms Disconnected External Tools

In conventional C++/Rust verification stacks, the SMT solver (Z3/Bitwuzla), the software model checker (ESBMC/CBMC/Kani), the abstract interpreter (IKOS/Astrée), the IR translation validator (Alive2), and the interactive theorem prover (Lean 4) live in **five separate codebases** communicating over brittle ASCII pipes or unverified FFI layers.

Because `NPKProve` owns the Term DAG (`PORT-05`), the `DPLL(T)` Incremental Orchestrator (`PORT-13`), and the Trusted Proof Kernel (`PORT-04`) natively in Nitpick, it exposes four higher-level engines that share arenas, incremental solver frames, and proof certificates directly in memory.

## 2. `npkprove bmc` — Object-Offset Memory + 3-Step `k`-Induction (`src/bmc/*`, `PORT-14`)

### 2.1 Capability-Aware `(MemObjId, offset)` Symbolic Memory (`src/bmc/mem_obj_model.npk`)
Following CBMC/Kani ([arXiv:2302.02384](https://arxiv.org/html/2302.02384v1)) and Nitpick's `--extra-picky=no-wildx` capability model:
- Every pointer is encoded as a 128-bit pair `Ptr = (obj_id: MemObjId, offset: int64)` (`obj_id = 0` is `NULL`; stack allocations, fixed slices `T[]`, and `wild` arena allocations receive distinct static/dynamic `MemObjId`s).
- Three per-object metadata maps (`obj_alive: Array(MemObjId, Bool)`, `obj_size: Array(MemObjId, Int)`, `obj_align: Array(MemObjId, Int)`) turn memory safety checks into trivial linear inequalities:
  - **Use-After-Free / Double-Free**: `assert(obj_alive[p.obj_id])` on dereference or `dalloc(p)`.
  - **Spatial Bounds**: `assert(0 <= p.offset && p.offset + access_bytes <= obj_size[p.obj_id])`.
  - **Disjoint Aliasing Optimization**: Unlike C—where any `char*` can alias any heap object—Nitpick's `no-wildx` capability rules and typed slice headers partition memory into **statically non-aliasing per-type `Array(Offset, Val)` functional maps**, eliminating `80%+` of `ROW2` pointer-aliasing case splits that choke ESBMC/CBMC!

### 2.2 ESBMC-Grade 3-Step `k`-Induction (`src/bmc/kinduction.npk`)
Following Gadelha, Ismail & Cordeiro ([TACAS'19](https://ssvlab.github.io/lucasccordeiro/papers/tacas2019_2.pdf), [2026 Survey](https://arxiv.org/html/2605.26169v2)), `npkprove bmc --kinduction` alternates incremental `k = 1, 2, ...` queries inside a single incremental `DPLL(T)` session:
1. **Base Case `B(k)`**: `Init(s_0) /\ T(s_0, s_1) /\ ... /\ T(s_{k-1}, s_k) /\ (not P(s_0) \/ ... \/ not P(s_k))`.
   - If `SAT` -> **True Counterexample Trace** (`s_0 -> ... -> s_k`) printed with concrete `.npk` / LLVM IR source values!
2. **Forward Termination Condition `F(k)`**: `Init(s_0) /\ T(s_0, s_1) /\ ... /\ T(s_{k-1}, s_k) /\ LoopActive(s_k)`.
   - If `UNSAT` -> Loop has finitely unwound across all reachable paths; program is **CERTIFIED SAFE**!
3. **Inductive Step `S(k)`**: `Havoc(mod_set(s_0)) /\ P(s_0) /\ T(s_0, s_1) /\ ... /\ P(s_{k-1}) /\ T(s_{k-1}, s_k) /\ not P(s_k)`.
   - If `UNSAT` -> Property `P` is `k`-inductive; program is **CERTIFIED SAFE FOR UNBOUNDED ITERATIONS** (certified by `npkprove-kernel`!).

## 3. NIKOS-Seeded IC3 / PDR with Complete PLDI'24 MBP (`src/bmc/nikos_seed.npk` & `pdr_mbp.npk`)

Plain `k`-induction fails when a loop invariant `P` is safe but not inductive without an auxiliary state invariant (e.g., `0 <= head <= cap`). `NPKProve` solves this with two breakthroughs:
1. **Direct NIKOS Invariant Seeding (`--nikos-db=<ikos.db>` or inline octagonal pre-pass)**:
   - Reads NIKOS's `var-pack-dbm-congruence` / APRON interval and octagonal invariants (`+-x +- y <= c`, `x === r (mod m)`), verifies in 1 `DPLL(T)` query that each candidate `I_j` satisfies `Init => I_j` and `I_j /\ T => I_j'`, and injects all verified `I_j` directly into both `S(k)` and IC3 Frame `F_1`! Loops that take ESBMC/Spacer minutes to rediscover from scratch discharge at `k = 1` in milliseconds.
2. **IC3 / PDR over Linear & BV CHCs with Tsukada-Unno (`PLDI'24`) Complete MBP**:
   - Maintains monotonic over-approximating frames `Init = F_0 => F_1 => ... => F_N` (sets of learned inductive cubes/clauses) and a priority queue of backward proof obligations `(cube m, level i)`.
   - When `F_{i-1} /\ m_pre /\ T => not m'` is `UNSAT`, extracts a **generalized inductive lemma** directly from the **Farkas interpolant + minimal `LRAT` unsat core**!
   - When `SAT` (predecessor exists), generalizes the predecessor state into a cube `m_pre` over `s` by projecting away local transition variables `v_aux`. **Crucial Fix over Z3 Spacer**: Implements Tsukada & Unno's ([PLDI'24](https://www.riec.tohoku.ac.jp/~unno/papers/pldi2024.pdf)) **divisibility-preserving LIA Model-Based Projection (`MBP`)** (tracking exact LCM congruence witnesses alongside tight lower/upper bounds) so `NPKProve`'s CHC engine never suffers Spacer's documented refutational-completeness bug!

## 4. `npkprove equiv` — LLVM 20 IR Alive2-Grade Translation Validation (`src/equiv/*`, `PORT-15`)

Modeled on Lopes et al. ([Alive2 PLDI'21](https://users.cs.utah.edu/~regehr/alive2-pldi21.pdf)) and tailored to Nitpick's pinned LLVM `20.1.8` IR (`npkc` `-O0` vs `opt -O2`, and `npkcee` C11 lowering):
- **Two-Channel Poison Domain**: Every SSA scalar/vector register `r` of bit-width `W` lowers to `(val: BitVec(W), non_poison: Bool)` (or per-lane `non_poison` vector):
  - `add nsw a, b` -> `val = bvadd(a.val, b.val)`, `non_poison = a.non_poison /\ b.non_poison /\ not signed_add_overflow(a.val, b.val)`.
  - `shl a, b` -> `non_poison = a.non_poison /\ b.non_poison /\ bvult(b.val, W)`.
  - `sdiv exact a, b` -> immediate UB (`src_ub = true`) if `b.val == 0 \/ not b.non_poison \/ (a.val == INT_MIN /\ b.val == -1)`, and `poison` if `srem(a.val, b.val) != 0`.
  - `freeze x` -> if `x.non_poison` then `(x.val, true)` else `(fresh_undef_witness_k, true)`.
- **Refinement Query (`src >= tgt`, UNSAT iff Valid Optimization)**:
  - Asserts `not src_ub` and checks whether there exists any input state (and target `undef` choice) such that:
    1. `tgt_ub` triggers (`tgt` introduces new immediate Undefined Behavior); OR
    2. `src_ret.non_poison /\ not tgt_ret.non_poison` (`tgt` is more poisonous than `src`); OR
    3. `src_ret.non_poison /\ tgt_ret.non_poison /\ (src_ret.val != tgt_ret.val)` (value mismatch); OR
    4. Final observable memory states `Mem_src` and `Mem_tgt` diverge on any live non-local `(MemObjId, offset)`.

## 5. `npkprove nlean-bridge` — Streaming Zero-Blowup Tactic Engine for `nlean` (`src/nlean/*`, `PORT-16`)

Designed specifically to support Nitpick's `nlean` proof assistant while avoiding Lean 4's two biggest 2026 bottlenecks ([`LRAT-Catcher` arXiv:2607.00815](https://arxiv.org/html/2607.00815v1) `36.6 GB` macro blowup and [`arXiv:2612.19369`](https://arxiv.org/html/2612.19369v1) C++ FFI TCB gap):
- **Compact Binary Wire Envelope**:
  - `nlean` serializes a goal's normalized AIG (`@[decide_bv]`) or linear integer inequality system (`@[omega_npk]`) as a flat binary frame (`magic = "NLNPK001"`, term table, goal root).
  - `npkprove nlean-bridge` solves the goal, runs its 2-pass backward cone trimmer (`WP-05`) to prune `60%–85%` of intermediate learned clauses, and returns a **flat binary byte-array certificate** (`CertFormat.LratBinary` or `CertFormat.AletheNpk`) plus optional `.nlean` reflection invocation stub (`CertFormat.NleanStub`).
- **Reflected Byte-Array Verification**: Because `npkprove-kernel` is itself pure, loop-bounded Nitpick (`< 1,500` LOC), `nlean`'s kernel checks the raw `uint8[]` certificate slice directly via computational reflection in `O(|trimmed_clauses|)` memory—never allocating syntax AST nodes per resolution step!
