# `npkprove` — SMT Solver with Checked Proofs, Written in Nitpick (`Master Blueprint`)

- **Repository**: `https://github.com/shaglama/npkprove`, Apache-2.0
- **Language**: `--extra-picky=no-wildx` Nitpick (`.npk`), two static programs without libc: `npkprove` and `npkprove-kernel`
- **Toolchain**: LLVM `20.1.8` (`x86_64-unknown-linux-gnu`); Z3 `4.16.0` for comparison
- **Order of values**: `safety > correctness > performance > all else`

Nitpick's compiler writes questions about programs, such as "can this sum overflow?", and Z3 answers them. Where Z3 says that it can't, the verified build leaves out the run-time check. So a wrong answer there takes out a check that was needed, and today nobody looks over Z3's shoulder.

**`npkprove` is a second opinion with evidence.** To each question it answers

- `unsat`, with a proof that a small separate program has checked against the question's own file; or
- `sat`, with an assignment that was tried on the question as it was read; or
- `unknown`.

Its answers are compared with Z3's, row by row. The first release does this for the integer questions, which are 98% of those that Nitpick asks. Bits and floats follow. Whether Nitpick should one day run `npkprove` beside Z3 or instead of it is for Nitpick's owners to decide, with the report that this plan ends in (doc 05, rung 6).

## 1. Blueprint Manifest & Reading Order

| File | Scope & Engineering Purpose |
| :--- | :--- |
| [`00-ARCHITECTURE-LANDSCAPE-AND-NITPICK-AUDIT.md`](./00-ARCHITECTURE-LANDSCAPE-AND-NITPICK-AUDIT.md) | What Nitpick asks, counted; the files and the protocol; goals, rules, what's trusted; the **16 ports**. |
| [`01-CDCL-SAT-CORE-AND-LRAT-KERNEL-SPEC.md`](./01-CDCL-SAT-CORE-AND-LRAT-KERNEL-SPEC.md) | The search over Booleans, and **the proof format with the meaning of each step**. |
| [`02-ARITHMETIC-LIA-NIA-EUF-AND-NITPICK-BRIDGE-SPEC.md`](./02-ARITHMETIC-LIA-NIA-EUF-AND-NITPICK-BRIDGE-SPEC.md) | Exact numbers, functions, integers, products, and the comparison with a manifest. |
| [`03-BITWUZLA-GRADE-QFBV-ARRAYS-FP-AND-QUANTIFIERS-SPEC.md`](./03-BITWUZLA-GRADE-QFBV-ARRAYS-FP-AND-QUANTIFIERS-SPEC.md) | Terms; then bits, their link to integers, floats, arrays, quantifiers. |
| [`04-BEYOND-Z3-ESBMC-LEAN-BMC-KINDUCTION-PDR-ALIVE2-SPEC.md`](./04-BEYOND-Z3-ESBMC-LEAN-BMC-KINDUCTION-PDR-ALIVE2-SPEC.md) | Later engines, and the exact questions that each must ask. |
| [`05-VERIFICATION-ORACLES-AND-6-RUNG-TROPHY-LADDER.md`](./05-VERIFICATION-ORACLES-AND-6-RUNG-TROPHY-LADDER.md) | Where right answers come from, what's due for each class of question, and the **6-rung ladder**. |
| [`06-MASTER-GRANULAR-EXECUTION-PLAN.md`](./06-MASTER-GRANULAR-EXECUTION-PLAN.md) | Stages, **59 work packages**, 40 gates with their answers, who waits for whom, and the open points. |
| [`npkprove-contracts.schema.json`](./npkprove-contracts.schema.json) | JSON Schema (2020-12) with three entry points: `ArbiterReportV1`, `CheckReportV1` and `WorkspaceConfigV1`. |
| [`npkprove-workspace.toml`](./npkprove-workspace.toml) | Reference TOML 1.0 configuration. |

The file names are those of the first text of this plan and say more than the documents now do.

## 2. Status

This is a plan. Nothing in it is built. The counts and the protocol were read from Nitpick's committed manifests and source. Each lemma that's called "tried" was tried by a small program for all values of the range that's named; that finds a wrong lemma and proves none. What the plan says that Z3, NIKOS or Nitpick will do with `npkprove`'s code is a task with a gate, and not a result.
