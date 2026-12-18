# Version history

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
