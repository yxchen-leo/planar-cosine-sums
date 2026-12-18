# The optimal infimum of a planar cosine sum

**Chen Yanxi** · Revision 1.1.0 · 16 December 2026 · Typeset 18 December 2026 · 10 pages

[Read the paper](output/pdf/PlanarCosineSums.pdf) · [TeX](paper/main.tex) · [Theorem map](docs/theorem-map.md) · [Lean proofs](lean/Solution.lean) · [Verification record](verification/README.md) · [Releases](https://github.com/yxchen-leo/planar-cosine-sums/releases)

Let $U(z)=\sum_i a_i\cos(u_i\cdot z+\phi_i)$ have $N\ge3$ distinct unoriented unit directions in the plane and real coefficients with $\sum_i a_i^2=1$. For every such $U$ there is a point $z$ with

$$
U(z)\le \min_w U_*(w)=-\frac{\sqrt 3}{2}.
$$

The hexagonal triple $U_*$ uses directions at angles $0,\pi/3,2\pi/3$, zero phases and weights $1/\sqrt3$. Any remaining directions have zero weight. Thus the largest infimum and the largest attained minimum are both $-\sqrt3/2$. **Every optimizer attains its minimum.** A different three-term sum has no minimum.

[Original question, MO209236](https://mathoverflow.net/questions/209236) · [Proof outline](docs/proof-outline.md) · [History](HISTORY.md)

## Formal proof and scope

- [Theorem 1.1](paper/sections/01-extremum.tex) gives an actual comparison point. The [direct statement](lean/Solution.lean#L68) realizes the hexagon at every prescribed size and compares each competitor at one point against every value of the hexagon. The [infimum result](lean/Solution.lean#L33) and the [attained-minimum result](lean/Solution.lean#L78) have separate declarations.
- [Remark 1.2](lean/PlanarCosineSums/NoMinimum.lean) explains why attainment cannot be assumed. Signed coefficients allow arbitrary phases after reduction modulo $\pi$. The question asks for one maximizing configuration. We make no uniqueness claim.
- [Corollary 1.3](lean/PlanarCosineSums/SecondMoment.lean) gives two spatial limits and the sharp second-moment factor $5/3$ for nonnegative shifts. [Corollary 1.4](lean/PlanarCosineSums/FourierShare.lean) gives the sharp bound $1/5$ for one squared Fourier amplitude per conjugate pair, summed on a single frequency circle at unit mean square.

The [Lean guide](lean/README.md) explains the separation between [independently stated targets](lean/Challenge.lean) and their [solutions](lean/Solution.lean). The [machine-readable map](formalization.yaml) covers 10 comparison targets and 40 additional audited declarations. The proof modules contain no placeholders.

The rational computation verifies the scalar comparisons, including Bernstein coefficients on 64 subintervals and a short lattice-vector enumeration. Lean proves the inequalities without consuming this Python output.

The [earlier submission](https://github.com/lefttosolve2/open-math-agents/pull/292928) established an infimum bound for general competitors. The present revision adds the pointwise comparison and attainment result. See [sources and contributions](docs/contributions.md) for earlier special cases, moment arguments and lattice observations.

## Reproduce the results

With Git, Python 3.10 or later, elan and either Tectonic or XeLaTeX, run the following from the repository root.

```sh
cd lean
lake exe cache get
cd ..
python scripts/verify_all.py
```

To run just the exact computations, use `python scripts/check_computations.py`. For individual checks, an offline Mathlib checkout or the source package, see the [reproduction guide](docs/reproducibility.md). A PDF build leaves the checked-in manuscript unchanged.

## Attribution and citation

This manuscript and its accompanying formalization used OpenAI Codex (GPT-6) extensively. [Contributions and sources](docs/contributions.md) describes the roles of earlier contributors, the source history and AI assistance. This repository makes no claim of priority or peer review.

For the paper use the [BibTeX entry](citation.bib). The [citation file](CITATION.cff) also identifies the software version. [History](HISTORY.md) records the changes in this edition.

## Rights

The software, including the Lean code, computations, verification scripts and workflow, is distributed under the [Apache License, Version 2.0](LICENSE). The manuscript, its TeX sources and the PDF are © 2026 Chen Yanxi. **All rights reserved for the manuscript.** See [NOTICE](NOTICE) for the boundary and the upstream notices.
