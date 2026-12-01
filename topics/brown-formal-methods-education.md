# Formal methods education at Brown CS

Brown introduces formal methods gradually. Introductory courses teach property-based, model-based, and mutation testing, with some exposure to Z3 and Lean. CSCI 0320 builds on these testing practices, and CSCI 0220 introduces machine-checked proofs through Lean.

| Course | Focus |
| --- | --- |
| CSCI 1710 · Logic for Systems | Model finding with SAT/SMT solvers, model checking, and verification-aware languages |
| CSCI 1715 · Formal Proof and Verification | Proof construction in Lean, often applied to program semantics |
| CSCI 1730 · Programming Languages | Semantics and types, with course material adapted for agentic code generation |
| CSCI 1951Q | Static analysis and symbolic execution |

A useful progression is to write properties and look for counterexamples, then learn to prove the properties that need stronger guarantees. The [Redpanda R2 note](redpanda-r2.md) gives an industry example of mixing simulation, model checking, and proof.

## Resources

- [Brown PLT curriculum overview](https://blog.brownplt.org/2026/11/25/fm-edu.html)
- [Logic for Systems](https://forge-fm.github.io/)
- [Programming Languages: Application and Interpretation](https://www.plai.org/)
