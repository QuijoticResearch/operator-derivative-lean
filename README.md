# The Operator Derivative in Continuous Stochastic Calculus

Lean 4 / Mathlib formalization of:

> R. Fontes, "The Operator Derivative in Continuous Stochastic Calculus," Quijotic Research, 2026.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18624822.svg)](https://doi.org/10.5281/zenodo.18624822)

**5,184 lines. 0 sorry. 1 axiom** (Bakry-Emery log-Sobolev inequality).

## What This Formalizes

The paper develops a unified framework for stochastic calculus on Hilbert energy spaces, proving:

- **Clark-Ocone factorization**: every centered L2 functional factors through the stochastic integral
- **GKW orthogonal projection**: when PRP fails, the projection onto im(delta) is characterized
- **Leibniz rule**: the operator derivative satisfies the product rule for cylindrical functionals
- **Ito formula**: the chain rule decomposes into predictable and correction terms
- **Stein's lemma**: Gaussian IBP derived from the PDF derivative
- **Complete stochastic calculus**: the capstone theorem assembling the full pipeline

## Architecture

| Layer | Lines | Content |
|-------|-------|---------|
| **Unbounded theory** | ~600 | UnboundedEnergySpace, adjoint via graph closure |
| **Bounded theory** | ~700 | EnergySpace, ContinuousLinearMap.adjoint, PRP, isometry |
| **Cylindrical structure** | ~400 | Leibniz rule, chain rule, Ito correction |
| **Gaussian extension** | ~1500 | IsonormalProcess, Stein's lemma, Malliavin derivative |
| **Concrete calculus** | ~1000 | SimpleProcess, Ito isometry, Skorokhod integral |
| **Capstone** | ~200 | complete_stochastic_calculus theorem |

## Blueprint

The dependency graph is available at: https://quijoticresearch.github.io/operator-derivative-lean/blueprint/

## Building

Requires Lean 4 and Mathlib.

```bash
lake exe cache get
lake build OperatorDerivative
```

## Companion Formalization

The Banach-space generalization ("Operator Factorization Beyond Hilbert Spaces") is formalized separately: https://github.com/QuijoticResearch/banach-levy-lean

## License

Apache 2.0
