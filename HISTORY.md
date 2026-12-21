# Version history

## Repository release v1.2.0 · 21 December 2026

- State the comparison with the hexagon for every permitted number of directions. Explain how it strengthens the merged infimum statement and why attaining the sharp value matters.
- Omit zero-mass classes before normalizing their weights. Separate the two averaging arguments, the contradiction hypothesis in Section 5 and the endpoint estimates in Section 6.
- Keep the 19 project modules and the 10 [Palomar v2](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000034&version=2) targets unchanged. Add 28 lemmas in [PaperChecks.lean](scripts/PaperChecks.lean) and extend the local audit from 50 to 323 named results. This includes all 285 named lemmas and theorems supporting the interface, even when the main proof does not need them.
- Verify the six Bernstein coefficient floors by a second method. Include the supplementary checks in the source archive. Give direct links to the [proof declarations](docs/theorem-map.md) and distinguish the registered statements from further checks.

## Repository release v1.1.1 · 18 December 2026

Give the directions, phases and weights of the extremizing wave and link the citation files to the revised PDF. The manuscript and proof sources are unchanged from the 18 December layout update.

## Typesetting update · 18 December 2026

- The 10-page PDF leaves at least one inch of clear space on each side, including above the running title and below the page number. The abstract, notes, running heads and references use 10-point type.
- Added a [page margin check](scripts/check_pdf.py) and refreshed the [verification record](verification/README.md) and source archive digest.
- The manuscript date, mathematical text, numbering, Lean sources and licenses are unchanged.

## 1.1.0 · 17 December 2026

- Strengthened Theorem 1.1 to comparison at an actual point and proved that every optimizer attains its infimum. The competing wave in Remark 1.2 still has no minimum.
- Extended the gradient estimate by passing to unit scale. The moment and lattice estimates now require only pointwise strict positivity. This changes the hypotheses of intermediate lemmas in Moments, PeriodLattice, Orbits and SharpBound.
- Added an explicit comparison with the hexagon, maximum over attained minima, optimal guaranteed level, a test for two balanced classes, and Corollary 1.4 on one-sided Fourier amplitudes.
- Retained all four original comparison targets. Added six targets and expanded the audit to 50 declarations over 19 modules. Updated the manuscript, references, verification scripts and theorem map.

## 1.0.0 · 16 December 2026

First repository edition of *The optimal infimum of a planar cosine sum*.

- Included the article, its TeX sources, bibliography and PDF.
- Reorganized the [standalone version](https://github.com/yxchen-leo/open-math-agents/tree/344f1035f5f452ac63df7271c663255e13bd86f4/research/mo-209236) for Lean 4.35.0 with pinned Mathlib dependencies.
- Separated 4 independently stated proof obligations from the proofs. The [original theorem map](https://github.com/yxchen-leo/planar-cosine-sums/blob/v1.0.0/docs/theorem-map.md) locates 26 audited declarations.
- Added reproducible computations, source packaging, theorem comparison, kernel replay and a GitHub workflow.

The modules exhibit a maximizing configuration for each allowed number of directions, treat an infimum without a minimum, and establish spatial moment limits and equality. The proof of the bound uses exact finite averages. The spatial limit statements use integrals.

See the [earlier platform submission](https://github.com/lefttosolve2/open-math-agents/pull/292928) and the [record of contributions](docs/contributions.md).
