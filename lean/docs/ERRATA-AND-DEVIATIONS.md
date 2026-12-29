# Errata and deviations

This record compares the formalization with Samuil Petkov’s *A Sharp Rank Bound for the Matrix LASSO*, dated 29 December 2026. A false assertion in the paper would count as an erratum. A change of representation or a different proof of the same claim counts as a deviation. Each item below counts once, including all its occurrences.

| Source | Known errata | Deviations |
| --- | ---: | ---: |
| *A Sharp Rank Bound for the Matrix LASSO* | 0 | 4 |

## Theorem 1.1 and Corollary 5.1

### Errata

None identified. The principal declarations are `RipMeasurements.measured_rank_bound_iff` and `RipFiniteCondition.condition_jump_iff`. Their reported axiom dependencies are `propext`, `Classical.choice` and `Quot.sound`.

### Deviations

1. **Section 1.1, measurements and norms.** The paper uses real rectangular matrices in coordinates. Lean uses linear maps between finite-dimensional real inner product spaces. The Frobenius pairing is computed using a finite Parseval frame, a family of vectors whose outer products sum to the identity. Taking the standard orthonormal basis recovers the matrix formulas. The nuclear norm is defined as the supremum of the pairing over operator norm contractions. The equality of this dual description with the sum of singular values is a standard mathematical identification external to the proof.
2. **Theorem 1.1, distortion and noise.** Lean calls the noise allowance `η` and writes the threshold after squaring and clearing its positive denominator. The norm bound on the normalized adjoint noise is a pointwise inequality on each vector. The assumptions retain the closed endpoint of the isometry bound and the strict upper limit on the noise.
3. **Sections 2 and 3, rank exclusion.** The paper expresses contact through singular values and estimates the displacement using a singular value inequality. Lean measures saturation by the kernel of the defect of a contraction, and uses the dual description of the nuclear norm and subspace decompositions. The formal theorem proves the rank and uniqueness conclusion independently of those intermediate inequalities.
4. **Section 4 and Corollary 5.1, sharpness.** The paper realizes the positive definite operator using a square root and describes endpoint attainment with eigenvalues. Lean constructs the finite measurements by factoring the quadratic form, and encodes spectral bounds and their attainment as quadratic inequalities and equalities on nonzero vectors. For a finite-dimensional self-adjoint operator, attainment of the extreme Rayleigh quotients gives the extreme eigenvalues. Both expressions keep the same strict threshold for a rank jump.
