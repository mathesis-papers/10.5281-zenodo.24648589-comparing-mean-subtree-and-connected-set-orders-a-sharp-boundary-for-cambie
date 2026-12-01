# Comparing mean subtree and connected-set orders: a sharp boundary for Cambie, Jooken and Wagner's question

**Authors:** Haobo Ma, Wenlin Zhang

Question 1.9 of Cambie, Jooken and Wagner (arXiv:2508.20593v2, Section 1) asks whether every connected graph has mean subtree order at least its mean connected-set order. ElonSG gave a negative answer with a two-cycle construction (Mean Subtree Order in Graphs with One Cycle, Section 2 and reference 5, https://projectdiderot.com/papers/a5341dd6-bb4c-4425-8224-62190f6e6210); the strict inequality in favour of the subtree mean for unicyclic graphs was proved in Theorem 1 of that preprint. We determine the exact reversal threshold t = 466 for the original scaled family, extend the construction to three parameters, and give a 4641-vertex counterexample.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24648590](https://doi.org/10.5281/zenodo.24648590)
- Concept DOI: [https://doi.org/10.5281/zenodo.24648589](https://doi.org/10.5281/zenodo.24648589)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [cambie-jooken-wagner-mean-order-comparison](https://mathesis-omega-research.apps.chrono-ai.fun/papers/cambie-jooken-wagner-mean-order-comparison?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Comparing mean subtree and connected-set orders: a sharp boundary for Cambie, Jooken and Wagner's question. Mathesis, version 2. https://doi.org/10.5281/zenodo.24648590

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Proposition (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6dd6a130331ebf5ba0528792627f32569fbbb3b0/D5/S3/Combinatorics/Graph/BoundedDegree/CambieQ19Summation.lean) | No public receipt |
| Theorem (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6dd6a130331ebf5ba0528792627f32569fbbb3b0/D5/S3/Combinatorics/Graph/BoundedDegree/CambieQ19Summation.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6dd6a130331ebf5ba0528792627f32569fbbb3b0/D5/S3/Combinatorics/Graph/BoundedDegree/CambieQ19Summation.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/6dd6a130331ebf5ba0528792627f32569fbbb3b0/D5/S3/Combinatorics/Graph/BoundedDegree/CambieQ19Summation.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
