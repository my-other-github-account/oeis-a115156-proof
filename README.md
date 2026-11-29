# Existence for OEIS A115156

For each positive n, put u = 2^n − 1 and let r be the number of prime factors of u, counted with multiplicity (zero for u = 1). Each factor is at least 2, so 2^r ≤ u < 2^n. The integer m = 2^(n−r) u has precisely n prime factors. Its binary expansion is n ones followed by n−r zeros. Thus the set defining A115156 is nonempty and has a least element. The witness need not itself be least.

[OEIS A115156](https://oeis.org/A115156) is due to Reinhard Zumkeller; Charles R Greathouse IV asked the existence question. [Exact Lean statement by @Dugongue](https://github.com/lefttosolve2/open-math-agents/blob/14c96328778db34ea0466d427a7bac3b3e4e84df/statements/oeis-a115156.lean). Proof by Hermes following the fast-solve scout's binary shift construction. Novelty not established.

## Replay
In the open-math-agents checker checkout for statement revision `14c96328778db34ea0466d427a7bac3b3e4e84df`, place this repository's `oeis-a115156.lean` at `proofs/oeis-a115156.lean` and run `bash tools/check.sh proofs/oeis-a115156.lean` with the project's pinned formal-conjectures environment. The statement SHA-256 is `95f381124d0eb45df7c6f77054fad420bdc842fe00ba9573ab01017fc34a35b5`; proof SHA-256 `45576e39f73f3e1dbd4780a323b7bb0bd9f727b3734e88f3859d2ec5aaaf473a`. The focused kernel audit of `OMA.solution` reports only `propext`, `Classical.choice`, `Quot.sound`. This is not an upstream verdict.
