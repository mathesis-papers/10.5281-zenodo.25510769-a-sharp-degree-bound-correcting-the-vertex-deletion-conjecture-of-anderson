# A sharp degree bound correcting the vertex deletion conjecture of Anderson, Dravec, Johnston and Kuenzel on upper orientable total domination

**Authors:** Haobo Ma, Wenlin Zhang

We refute the vertex deletion bound in Conjecture 2.7 of Anderson, Dravec, Johnston and Kuenzel (arXiv:2311.16307v1, §2, p. 7) by giving a sharp bound via directed path reversals. If deleting a vertex of degree d leaves a connected graph containing a cycle, the largest possible drop in upper orientable total domination is d+1 for d≥2 and one for d=1. Equality occurs even for unicyclic remainders.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25510770](https://doi.org/10.5281/zenodo.25510770)
- Concept DOI: [https://doi.org/10.5281/zenodo.25510769](https://doi.org/10.5281/zenodo.25510769)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [anderson-et-al-2023-orientable-total-domination-conjecture-2-7](https://mathesis-omega-research.apps.chrono-ai.fun/papers/anderson-et-al-2023-orientable-total-domination-conjecture-2-7?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A sharp degree bound correcting the vertex deletion conjecture of Anderson, Dravec, Johnston and Kuenzel on upper orientable total domination. Mathesis, version 2. https://doi.org/10.5281/zenodo.25510770

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/841a70f9d4ad002247562940bc2e10f24200d499/D5/S3/Combinatorics/Graph/Domination/AndersonEtAlOrientableDeletionRefutation.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/841a70f9d4ad002247562940bc2e10f24200d499/D5/S3/Combinatorics/Graph/Domination/AndersonEtAlOrientableDeletionRefutation.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/841a70f9d4ad002247562940bc2e10f24200d499/D5/S3/Combinatorics/Graph/Domination/AndersonEtAlOrientableDeletionRefutation.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
