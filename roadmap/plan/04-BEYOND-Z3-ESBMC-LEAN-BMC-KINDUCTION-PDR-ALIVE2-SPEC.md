# 04 — Later Engines: Bounded Checking, Induction, PDR, LLVM Refinement & a Proof Assistant

This is Stage 6. None of it is in the first two releases, none of it is needed by Nitpick's `npkg`, and each engine can be built or left out by itself. What's here is the logic that each must have, since a wrong query proves false things quickly. Before one is started, its input language gets a document of its own (§2, §4.1).

## 1. Systems and their answers

A system is a set of states, a condition `Init(s)`, a relation `T(s, s')` and a property `P(s)`.

**Every state has a next state.** A state in which the program has ended, or has failed, gets a step to itself. Without that, a program that fails before its first step would have no path of length 1, and every question about paths of length 1 would be refuted.

| Answer | What's needed |
| :--- | :--- |
| `unsafe`, with a trace | `Base(k)` is `sat`, and the trace was replayed by a small interpreter of the input |
| `safe up to k` | `Base(k)` refuted, proof checked. Says nothing about longer runs. |
| `safe` | `Base(k)` refuted **and** (`Done(k)` or `Step(k)` refuted), with all proofs checked |
| `unknown` | everything else |

- `Base(k)`: `Init(s0)`, `T` from s0 to sk, and not `P` in **one of s0 to sk**. k begins at 0.
- `Done(k)`: `Init(s0)`, `T` from s0 to sk, and sk isn't an end state.
- `Step(k)`: any s0, `T` from s0 to s(k+1), `P` in s0 to sk, not `P` in s(k+1).

`Step` alone proves nothing: a property may keep itself up and be false at the start.

**Known answers:** a system that fails in its first state: `unsafe` at k = 0. A counter from 0 to 3 that stops, with `x <= 3`: `safe` by `Done(3)`, or by `Step(0)`. A property that's inductive and false at the start: `unsafe`. Besides, 1,000 random systems with up to 256 states, whose reachable states are listed one by one.

## 2. Memory

Before this can start, a document says which LLVM instructions are read, and refuses the rest by name. The model:

- A pointer is an object's number and an offset, a whole number. Address arithmetic of the machine is modelled with its width, so that wrapping is seen.
- An object has a size, an alignment, a state (alive, freed, never made) and its **own** bytes. A freed number isn't given out again.
- An access is good if the object is alive, not null, `0 <= offset` and `offset + size <= object's size`, and the alignment fits. Freeing needs offset 0, an object from that allocator, alive.
- Two pointers with different types may name the same bytes in LLVM's language. Splitting memory by type is allowed only where Nitpick's rules are shown to forbid it, with a reference to the rule, and never for C.
- Threads, `asm` and calls to unknown functions: `unknown`.

Invariants from NIKOS may be used as guesses. Each is proved like any other (`Init` gives it, `T` keeps it) before it helps.

## 3. PDR

Frames F0 = `Init`, F1, F2, … each a set of clauses, each true in all states reached in that many steps.

**To exclude a cube `m` from frame i** (i >= 1), two questions must be refuted:
1. `Init(s)` and `m(s)`;
2. `F(i-1)(s)` and not `m(s)` and `T(s, s')` and `m(s')`.

The second has `m` itself after the step. (With "not m" after the step, the question would be satisfiable just when the cube has no predecessor.) If it's `sat`, the state found is a predecessor, and is excluded from frame i − 1 first; at frame 0 it's the start of a counterexample.

A cube may be made larger by dropping parts, if both questions stay refuted. The parts to drop are guessed from the assertions that the proof used.

**The end:** two frames with the same clauses. Then the invariant `I` is that frame, and it counts only after three separate refutations with checked proofs: `Init` and not `I`; `I(s)`, `T(s, s')`, not `I(s')`; `I` and not `P`. How `I` was found then doesn't matter.

Over integers PDR may run forever, whatever projection it uses. The projection for linear integers keeps the conditions on divisibility; what's proved about it in the literature is for its own procedure, and no promise is taken from it.

## 4. Refinement of LLVM functions (`equiv`)

### 4.1 What's read

First: functions without loops, calls and memory, over integers up to 64 bits and vectors of them; `add sub mul` with `nsw nuw`, `udiv sdiv urem srem` with `exact`, shifts, `and or xor`, `icmp`, `select`, `trunc zext sext`, `freeze`, `phi` and `br` without cycles. **An `undef` in the text or an argument that may be `undef` is refused**; arguments may be `poison`. The rest is refused by name. Loops and memory come later or never.

### 4.2 The question

A value is a number and a mark `poison`. A run has a mark `ub`. `freeze` of a value that isn't poison is that value. `freeze` of poison is **one choice** for that instruction in that run: every use of its result sees the same number.

The target is good if for every input **and every choice of the target there is a choice of the source** such that: the source has `ub`; or neither has `ub`, and the source's result is poison, or both aren't poison and equal.

So a wrong target is: an input and target choices, such that **for all** source choices this fails. The source's choices stand under "for all". If they were free beside the target's, the function `freeze(poison)` compared with itself would be called wrong, since the solver would pick two different numbers.

- If the source has no `freeze` of a value that may be poison, there's nothing to choose, and it's a question without quantifiers.
- Otherwise up to 8 bits of choices are written out one by one, and beyond that the answer is `unknown`.

**Known answers:** each function against itself, `freeze(poison)` among them: good. `freeze(poison)` to `0`: good. `0` to `freeze(poison)`: wrong. `add nsw x, 1 > x` to `true`: good; without `nsw`: wrong. `shl x, 32` for 32 bits: poison. `x sdiv -1` for the least value: `ub`. Then LLVM's own tests of InstCombine that Alive2 judged, at the pinned version of both.

## 5. A bridge to a proof assistant

A solver's answer in a proof assistant is worth something if the assistant's own kernel is convinced. That needs: the statement in the assistant's language; a function there that checks `npkp-1`; and **a theorem, proved there, that this function's yes makes the statement true**. That Nitpick's compiler accepts the checker's code, and NIKOS too, says that the code doesn't fault, and nothing about what it accepts.

`nlean` isn't described in a document that this plan could read: no syntax, kernel or format. So this part has no work packages that can be judged, and `WP-49` is a place for them (doc 06 §5). Until then an existing assistant can serve: the rules of doc 01 §4 can be stated and proved in Lean 4 as they stand, and that's the first thing to do for the second claim of doc 00 §2.2.
