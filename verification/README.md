# Verification record

Version 1.2.0 · [Manifest](manifest.json) · [SHA-256 inventory](SHA256SUMS) · [How to reproduce the checks](../docs/reproducibility.md)

| Check | Result |
| --- | --- |
| [Fresh build](lean.log) | 19 project modules and the supplementary PaperChecks module built from source with pinned dependencies |
| Axiom audit | 323 declarations, with no axioms beyond `Classical.choice`, `Quot.sound` and `propext` |
| Independent comparison | `Lake.Check` matched the 10 selected statements and their referenced definitions |
| Kernel replay | `leanchecker --from-export` accepted the solution with all audited declarations and their dependencies |
| [Exact computations](computations.log) | The independent programs checked all six coefficient floors, the short lattice vectors and the scalar estimates in Sections 2 to 7 |
| [Manuscript](paper.log) | Tectonic compiled the manuscript from source and again from a fresh extraction |
| [Margins](../scripts/check_pdf.py) | All 11 pages passed the one-inch check, including running heads and page numbers |

The separate `Challenge.lean` file contains 10 deliberate placeholders. The solution imports none of them. The comparison used the public Lake libraries and Lean kernel on Windows. The optional Linux comparator has its own CI output. The [theorem map](../docs/theorem-map.md) describes the relation of the formal statements to the mathematics in the paper.

Run `python scripts/verify_release.py` to check the file inventory. The manifest covers the source files, PDF and logs. The checksum list also covers the manifest and excludes itself. Checksums establish file identity. They make no claim about mathematical novelty or peer review.

## Two source archives

The release attachment `paper-source.zip` contains the TeX sources for the article. Its digest is `e5037d7d0c0f26af0b0ac3574c11d26233a35c7e658455def40f24db3f2e67b4`.

Running `python scripts/package_arxiv.py --test` also includes the Lean library, verification scripts and programs for the examples. The resulting `PlanarCosineSums-arXiv.zip` has 51 files. Its SHA-256 is `a06facc489c3fcc03fb6422bd5bba3d1aca6b6104cbd4def2938acc3499795db`.
