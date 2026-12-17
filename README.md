# Proof of Erdős Problem 1032 (5-Critical Variant): 5-chromatic critical graphs with linear minimum degree

A complete, self-contained Lean 4 proof of the 5-chromatic variant of Erdős Problem 1032 (FormalConjectures/ErdosProblems/1032.lean, erdos_1032.variants.five), establishing the existence of arbitrarily large 5-chromatic vertex- and edge-critical graphs on n vertices with minimum degree at least n/150. The proof constructs an explicit family on n = 15(3t + 1) vertices from five blocks of odd cycles and independent sets with forced edge-witness colorings guaranteeing criticality and minimum degree at least t - 2 for all t >= 3.

## Verification Details

- **Main declaration:** `Erdos1032.erdos_1032.variants.five`
- **Challenge module:** `ChallengeErdos1032Five.lean`
- **Solution module:** `SolutionErdos1032Five.lean` (implementation in `PresencisProofs/Erdos1032Five.lean`)
- **Comparator config:** `comparator.json`
- **Lean / Mathlib toolchain:** `leanprover/lean4:v4.36.0` / Mathlib `v4.36.0`
- **Axioms:** `propext`, `Classical.choice`, `Quot.sound` only (`0` `sorry`, `0` `native_decide`)
- **License:** Apache-2.0 — Scott Brown (Presencis Ltd)

## Building Locally

```bash
lake exe cache get
lake build
```
