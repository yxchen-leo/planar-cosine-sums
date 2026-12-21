# The optimal infimum of a planar cosine sum

**Chen Yanxi** · Revision 1.2.0 · 21 December 2026

[Read the paper](output/pdf/PlanarCosineSums.pdf) · [TeX](paper/main.tex) · [Theorem map](docs/theorem-map.md) · [Lean proofs](lean/Solution.lean) · [Verification record](verification/README.md) · [Releases](https://github.com/yxchen-leo/planar-cosine-sums/releases)

Let $U(z)=\sum_i a_i\cos(u_i\cdot z+\phi_i)$ have $N\ge3$ distinct unoriented unit directions in the plane and real coefficients with $\sum_i a_i^2=1$. For every such $U$ there is a point $z$ with

$$
U(z)\le \min_w U_{\ast}(w)=-\frac{\sqrt 3}{2}.
$$

The hexagonal triple $U_{\ast}$ uses directions at angles $0,\pi/3,2\pi/3$, zero phases and weights $1/\sqrt3$. Any remaining directions have zero weight. Thus the largest infimum and the largest attained minimum are both $-\sqrt3/2$. **Every optimizer attains its minimum.** A different three-term sum has no minimum.

[Original question, MO209236](https://mathoverflow.net/questions/209236) · [Proof outline](docs/proof-outline.md) · [History](HISTORY.md)

## Formal proof and scope

- [Theorem 1.1](paper/sections/01-extremum.tex) gives an actual comparison point. The [direct statement](lean/Solution.lean#L68) realizes the hexagon at every prescribed size and compares each competitor at one point against every value of the hexagon. The [infimum result](lean/Solution.lean#L33) and the [attained-minimum result](lean/Solution.lean#L78) have separate declarations.
- [Remark 1.2](lean/PlanarCosineSums/NoMinimum.lean) explains why attainment cannot be assumed. Signed coefficients allow arbitrary phases after reduction modulo $\pi$. The question asks for one maximizing configuration. We make no uniqueness claim.
- [Corollary 1.3](lean/PlanarCosineSums/SecondMoment.lean) gives two spatial limits and the sharp second-moment factor $5/3$ for nonnegative shifts. [Corollary 1.4](lean/PlanarCosineSums/FourierShare.lean) gives the sharp bound $1/5$ for one squared Fourier amplitude per conjugate pair, summed on a single frequency circle at unit mean square.

The [Lean guide](lean/README.md) explains the separation between [independently stated targets](lean/Challenge.lean) and their [solutions](lean/Solution.lean). The [machine-readable map](formalization.yaml) covers the ten targets, all 285 supporting lemmas and theorems in the project and 28 [supplementary checks](scripts/PaperChecks.lean). Only the independent questions contain placeholders.

[Palomar v2](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000034&version=2) records the ten targets at the [registered commit](https://github.com/yxchen-leo/planar-cosine-sums/tree/dd49e9ccb1340bb855366490bc9fb0c9cfb0f6c5/lean). All 19 modules under `lean/` and their dependency pins are unchanged. The extra manuscript checks belong to this release and are outside the registered snapshot.

The [exact computations](computations/README.md) include Bernstein coefficients on 64 subintervals and a short lattice enumeration. Lean verifies all six coefficient bounds in Section 7 independently. It also verifies phase reduction for the complete wave, independence of the two displayed periods and the strict bounds in Sections 5 and 6.

The [earlier submission](https://github.com/lefttosolve2/open-math-agents/pull/292928) merged on 16 December 2026. The [catalogue statement](https://github.com/lefttosolve2/open-math-agents/blob/44e598383c204f7f0f25bf5d6ae087f4bd23889d/statements/mo-209236.lean) bounds the infimum of every competitor. A sum with no minimum might still stay strictly above its infimum everywhere. The pointwise comparison in this paper excludes that possibility at the optimal level. See [sources and contributions](docs/contributions.md) for earlier special cases, moment arguments and lattice observations.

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

The original work used OpenAI Codex (GPT-6) extensively. OpenAI Codex (gpt-6.3-astra) assisted with the revision, supplementary proofs and verification. [Contributions and sources](docs/contributions.md) describes the roles of earlier contributors, the source history and AI assistance. This repository makes no claim of priority or peer review.

For the paper use the [BibTeX entry](citation.bib). The [citation file](CITATION.cff) also identifies the software version. [History](HISTORY.md) records the changes in this edition.

## Rights

The software, including the Lean code, computations, verification scripts and workflow, is distributed under the [Apache License, Version 2.0](LICENSE). The manuscript, its TeX sources and the PDF are © 2026 Chen Yanxi. **All rights reserved for the manuscript.** See [NOTICE](NOTICE) for the boundary and the upstream notices.
