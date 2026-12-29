# A Sharp Rank Bound for the Matrix LASSO

Lean formalization of the main results in Samuil Petkov’s *A Sharp Rank Bound for the Matrix LASSO* (2026).

A rank-one matrix is observed without noise. Can adding a nuclear norm penalty to a weighted least-squares loss produce a rank-two estimate? For a positive definite quadratic loss the answer depends on the ratio of the largest weight to the smallest. A rank-two example exists precisely when that ratio exceeds $3+2\sqrt{2}$. The equality case matters.

## Where to start

[`RipMeasurements.lean`](RipMeasurements.lean) contains Theorem 1.1. Search for `measured_rank_bound_iff`. The target has rank $r$ and the rank to exclude is $k$, with $1\le r\lt k$ and $k$ at most the smaller matrix dimension. Write $\varepsilon$ for the operator norm bound on the adjoint noise divided by the penalty, with $0\le\varepsilon\lt1$. Let $\delta\in[0,1)$ bound the relative distortion of **squared** norms on matrices of rank at most $r+k$. The theorem gives a unique minimizer of rank strictly below $k$ for every admissible instance exactly when

$$
\delta^2 \bigl[r(1+\varepsilon)^2 + (k-r)(1-\varepsilon)^2\bigr]
\le (k-r)(1-\varepsilon)^2.
$$

The converse supplies examples with the full ambient number of measurements. The threshold is uniform over the measurement count. The optimal threshold for each fixed smaller count and the smallest sufficient isometry order are separate questions.

## Proof map

1. [Certificates](RipContact.lean) and [continuation](RipContinuation.lean). A single certificate works for all minimizers. Its continuity lets us locate the first time it preserves lengths on a subspace of dimension $k$.
2. [Rank exclusion](RipPathBound.lean) and [noise](RipNoise.lean). The estimate at first contact includes the equality case. The noisy theorem is `RipNoise.noisy_rank_bound`.
3. [Reflections](RipWitness.lean) and [sharp examples](RipSharpness.lean). A reflection prescribes the action of the quadratic loss on the difference between the target and the estimate. `RipSharpness.noisy_rank_bound_iff` gives the sharp statement for a general quadratic loss.
4. [Finite measurements](RipMeasurements.lean). `RipMeasurements.measured_rank_bound` and `RipMeasurements.measured_rank_sharp` give the two directions of Theorem 1.1. The source uses `η` for the paper’s $\varepsilon$.
5. [Condition numbers](RipFiniteCondition.lean). Corollary 5.1 corresponds to `RipFiniteCondition.rank_bound_of_band` and `RipFiniteCondition.condition_jump_iff`. Setting the noise to zero in `RipFiniteCondition.noiseless_condition_jump_iff` and taking $r=1$, $k=2$ gives the opening example by elementary algebra.

## Build and verification

Install Lean via elan. The [toolchain](lean-toolchain) selects Lean 4.37.0. The [manifest](lake-manifest.json) pins [mathlib](https://github.com/leanprover-community/mathlib4/tree/b19a33db3379b26e9dd8e640ee93c4f0548fca0a) and all its dependencies. Run these commands from this directory.

```sh
lake exe cache get
lake build
lake env lean Audit.lean
lake env leanchecker --verbose RipContact RipContinuation RipPathBound RipNoise RipWitness RipSharpness RipMeasurements RipFiniteCondition
```

The first command downloads cached mathlib artifacts. To build the dependencies locally, omit that command. The default library target includes all eight proof modules. [Audit.lean](Audit.lean) separately prints the axiom dependencies of 75 public declarations, including 56 lemmas and theorems. Expected dependencies are contained in `propext`, `Classical.choice` and `Quot.sound`. The last command asks Lean’s kernel to replay the declarations from each of the eight modules against their imports. It relies on the imported libraries and does not rebuild all of mathlib.

## Errata and deviations

The [comparison with the manuscript](docs/ERRATA-AND-DEVIATIONS.md) records zero known errata and four differences in representation or proof method. In particular, Lean defines the nuclear norm by duality. The familiar equality with the sum of singular values is outside the formalization.

## Citation

Please cite Samuil Petkov, *A Sharp Rank Bound for the Matrix LASSO* (2026), Theorem 1.1 and Corollary 5.1, and identify the revision of the formalization used. Mathlib supplies the underlying real linear algebra, topology and analysis. Dependency licenses remain with their respective projects.
