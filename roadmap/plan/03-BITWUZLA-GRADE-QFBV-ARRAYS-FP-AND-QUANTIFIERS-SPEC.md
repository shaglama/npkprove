# 03 — Terms, Bits, Floats, Arrays & Quantifiers

§1 belongs to the first release. §2 to §5 are Stage 3, §6 to §8 Stage 4.

## 1. Terms

### 1.1 One table, and few changes

Equal terms are one entry. The term as it was read is kept for the evaluator. A change of a term before solving is a **rule of a closed list**, with a number, its exact meaning in one line, and a test that tries it on all values of small widths or a range of integers. The checker knows the same list and does the change itself (`rewrite` in doc 01 §4.2). The first release has about 30 rules: constants worked out, `true` and `false` in `and`, `or`, `ite`; `not not`; sums and multiples brought to one form; `let` and `define-fun` opened. Rules for bits come with Stage 3. A rule that the checker doesn't have isn't used.

### 1.2 Names and order

Solving shouldn't depend on names, or on the order of assertions. How far that's true is measured (doc 05 §3), and only this much is promised:

- **Names:** the solver works with numbers given by position in the file and never compares names. So renaming changes nothing: not the answer, the trace or the ticks. That's tested as an equality.
- **Order:** with `--canonicalize` the assertions and the arguments of commutative operators are sorted by a digest of their structure, in which a variable counts by how it's used and not by its name or number: three rounds in which each variable's digest is made anew from the digests of the terms that it's in. Equal digests are compared by structure, and if they're still equal the file's order decides. So for questions with two parts of the same shape, order can still change the trace. Numbering variables by first visit alone wouldn't do: `P(a)`, `Q(b)` and `Q(b)`, `P(a)` give `a` and `b` different numbers.

The option is off in `-smt2` and `arbiter` until it's measured.

## 2. Bits: from terms to gates

Each term of width W becomes W Booleans, and each operation its gates: `and`, `or`, `not`, `xor`; ripple-carry sums; shifts by stages; products and quotients by rows. Both directions of each gate are in the clauses, so any part of the proof may use either. A step `bit` in the proof is one clause of one gate, from a closed list that's tried on all inputs.

Meaning, by SMT-LIB: `bvudiv x 0` is all ones; `bvurem x 0` is `x`; `bvsdiv x 0` is 1 for negative `x` and all ones otherwise; `bvsrem x 0` is `x`; a shift by W or more gives 0, or all copies of the sign for `bvashr`.

## 3. Known bits and ranges

For each term: which bits are known, an unsigned range and a signed range, each with low <= high, and **a separate mark for "impossible"**. A range that goes over the end isn't kept as low > high; it's widened to everything. So low > high never means two things.

Passes go from arguments to results and back until nothing changes, at most 8 times over the terms that changed; the ticks count bits and edges. A known bit used in the search has to come with its proof: the pass asks for it by unit propagation on the gates, and a bit that isn't found that way isn't used. This makes the pass weaker and keeps it honest.

## 4. Wide products and quotients

Gates for a product of 64 bits are thousands of clauses. For `bvmul`, `bvudiv`, `bvurem`, `bvsdiv` and `bvsrem` of width 33 and more, the result is first a free variable with facts, and the gates of one operation are added when a solution is wrong there. "Refuted without the gates" is right only if every fact holds of the true operation, zero and signs included. These are the facts, for all widths W >= 1:

| Operation | Facts |
| :--- | :--- |
| `q = bvudiv x y`, `r = bvurem x y` | `y = 0`: `q` is all ones, `r = x`. `y != 0`: `r < y`, `q <= x`, `q * y + r = x`. Always `r <= x`. |
| the same with constant `y = 2^k` | `q = x >> k`, `r` = the low k bits of `x` |
| `Q = bvsdiv x y`, `R = bvsrem x y` | `y = 0`: `R = x`, `Q` as in §2. `y != 0`: `Q * y + R = x` mod 2^W, abs(R) < abs(y), `R` is 0 or has `x`'s sign |
| the same with constant `y = 2^k`, `0 < k < W - 1` | `Q = (x + ((x >>s (W-1)) >>u (W-k))) >>s k`. **Not** `x >>s k`: for −3 and 2 that gives −2, and the quotient is −1. |
| `bvmul x y` | zero, one, minus one; `y = 2^k` is a shift; the lowest bit is the product of the lowest bits |

All of them were tried for each pair of values with widths 1 to 6, 5,460 pairs: none failed. The package repeats this, and tries widths 32, 33 and 64 at the ends (0, 1, −1, the least and greatest value) and at random. In the proof a fact is a consequence of gates: the checker gets the gates' clauses and `rup` steps for small widths, and for wide ones a rule of its own with this table as its content.

## 5. Between integers and bits

`((_ int2bv W) x)` is `x mod 2^W`, for negative `x` too: −1 with W = 4 is 15, and 17 is 1. `(bv2nat b)` is the unsigned value.

The link for `v = bv2nat(b)`: `v = sum 2^k * t_k` with an integer `t_k` for each bit `b_k`, and for each: (`b_k` or `t_k <= 0`), (not `b_k` or `t_k >= 1`), `0 <= t_k <= 1`. **The two middle clauses matter**: with the limits alone, `t_k` could be 1 while `b_k` is false. For `int2bv`: `x = v + 2^W * q` with an integer `q`, and `q` drops out when the bounds of `x` allow only one value.

In Nitpick's manifest 133 to 135 rows are of this kind, and about four in ten of them were answered `sat`.

## 6. Floats

- Stage 4 takes `Float32` and `Float64` apart into gates: class, sign, exponent, significand with one leading digit, for the operations that Nitpick's encoder writes. Each is compared with the machine's own result and with an exact calculation in Python, at all rounding modes used, for subnormals, both zeros, infinities and NaN.
- **`fp.to_real`.** For a finite `x` it's an exact number, for both zeros it's 0, and for infinities and NaN SMT-LIB doesn't say what it is: it's treated as an unknown that's the same for the same argument. For a symbolic `x` it's a product of an unknown significand and an unknown power of two, and so **no linear expression**. The linear solver may use only: bounds that follow from the class and the range of the exponent, and that `x <= y` for finite floats goes with `<=` of the reals. A question that needs more is `unknown`. Case by case over the exponents is possible where the question leaves few of them.
- **`fmod` isn't `fp.rem`.** For 3 and 2, C's `fmod` is 1 and SMT-LIB's `fp.rem` is −1, because it rounds the quotient to the nearest even number. Which one a question means is what its text says; nothing is replaced by the other.
- The second questions (`.t2.smt2`) are about reals with products and squares. Their form is Nitpick's to answer for. Here they're real arithmetic with the `product` step, and mostly `unknown` at first.

## 7. Arrays

Nitpick's questions have none, so this waits for a user. The rules are: reading what was written; reading elsewhere; and for `a != b` a **new** constant `k` with `a[k] != b[k]`. New means that it occurs nowhere before in the proof. A clause of this kind about an index that already occurs would be false for arrays that differ somewhere else.

## 8. Quantifiers

Nitpick's questions have none. When a user needs them: an instance of a `forall` is a consequence of it, with the terms named; an `exists` gets a new function of the variables around it, once. `unsat` can come from instances. `sat` under a quantifier is printed only for a finite domain that was tried in full; else `unknown`.
