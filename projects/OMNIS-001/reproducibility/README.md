# OMNIS-001 — Reproducibility Guide

This directory is intended to make computational results inspectable and repeatable. It is a documentation scaffold, not evidence that any calculation has already been reproduced.

## Required record for each numerical result

Create a separate, clearly named record for each calculation. Include:

1. **Purpose:** The exact mathematical question being evaluated.
2. **Equation:** The equation as derived, with definitions, units and sign/convention choices. Link to the derivation that justifies using it.
3. **Inputs:** Parameter values, domains, boundary conditions and source of each value.
4. **Environment:** Language and version, operating system where relevant, library names and exact versions.
5. **Method:** Algorithm, initial guesses or brackets, precision, tolerances and stopping criteria.
6. **Output:** Full-precision result, not only a rounded headline value.
7. **Checks:** Residuals, convergence tests, conditioning or sensitivity checks, and comparison with an independent method where feasible.
8. **Limitations:** What the computation does not establish, including any gap between a reduced mathematical equation and the physical model.
9. **Reproduction command:** Exact commands needed to run the calculation from a clean environment.
10. **Attribution:** Author, date, sources and any AI assistance, including what was independently checked.

## Suggested directory layout

```text
reproducibility/
├── README.md
├── calculations/
│   └── <calculation-name>/
│       ├── README.md
│       ├── source/
│       ├── results/
│       └── environment/
└── review/
    └── <review-name>.md
```

Do not commit generated caches, temporary files, private credentials or large raw datasets without a clear reason. If data are needed, document their source, licence, version and integrity hash where practical.

## Numerical verification checklist

- [ ] The implemented equation matches the documented mathematical equation.
- [ ] All variables and parameter conventions are defined.
- [ ] The computational environment and dependencies are pinned.
- [ ] Precision and solver tolerances are reported.
- [ ] The equation residual is reported at the returned solution.
- [ ] Results are tested for sensitivity to precision, tolerance and initialisation.
- [ ] A second method or independent implementation is used where feasible.
- [ ] Failed runs and contradictory results are retained in the record.
- [ ] The report separates numerical agreement from physical interpretation.

## Claim boundary

A root-finding script can establish a numerical root of the equation supplied to it, within the stated numerical checks. It cannot establish that the equation was correctly derived from the complete Einstein–brane system, that the boundary conditions are physically appropriate, or that a root corresponds to a physical instability. Those require separate analytical and physical arguments.

No result should be labelled independently verified solely because an AI system generated or repeated the calculation.
