# A Sharp Rank Bound for the Matrix LASSO

**Samuil Petkov** · [Hexagon 2612.12070v1](https://hexagonmath.org/2612.12070) · [Read the paper](paper/main.pdf) · [Lean proofs](lean/) · [Proof guide](lean/README.md) · [Manuscript and formalization](lean/docs/ERRATA-AND-DEVIATIONS.md)

Suppose we observe a rank-one matrix without noise. With ordinary least squares, penalizing the sum of the singular values shrinks the one nonzero singular value. The others stay zero. Can giving some directions more weight produce a second nonzero singular value?

Yes. For a positive definite quadratic loss the largest weight must be **more than** $3+2\sqrt{2}$ times the smallest. At equality the rank cannot increase. Above that ratio the paper constructs an example for every choice of the ratio.

## The general bound

Theorem 1.1 asks when every estimate must have rank below a prescribed integer $k$ larger than the target rank $r$. Suppose the measurement map distorts squared lengths of matrices of rank at most $r+k$ by a relative amount at most $\delta$. Write $\varepsilon$ for a bound on the operator norm of the adjoint noise divided by the penalty parameter, with $0\le\varepsilon<1$.

The following condition guarantees a unique minimizer of rank below $k$.

$$
\delta^2 \leq
\frac{(k-r)(1-\varepsilon)^2}
{r(1+\varepsilon)^2+(k-r)(1-\varepsilon)^2}.
$$

With exact data this reduces to $\delta\le\sqrt{1-r/k}$. Section 4 gives a unique minimizer of rank $k$ for every larger admissible distortion. Those examples use a full set of measurements. The best bound for a fixed smaller measurement count remains a separate question.

## Read and reproduce

- [Theorem 1.1](lean/RipMeasurements.lean) treats the measurement problem. [Corollary 5.1](lean/RipFiniteCondition.lean) gives the condition number criterion.
- The [build instructions](lean/README.md) pin Lean 4.37.0 and mathlib. The [audit](lean/Audit.lean) checks axiom dependencies separately. The formalization defines the nuclear norm by duality. Its equivalence with the singular-value formula is external to these proofs.
- To rebuild the [article](paper/main.tex), run `pdflatex -halt-on-error main.tex` twice in `paper/`. The [bibliography](paper/refs.tex) is included.

OpenAI models contributed to the mathematical arguments, the examples, the Lean proofs and the manuscript. Page 7 describes their use.

## Licenses

The [paper and LaTeX sources](paper/) are © 2026 Samuil Petkov, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The Lean code, configuration and supporting documentation are available under the [Apache License 2.0](LICENSE).
