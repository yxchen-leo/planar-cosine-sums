# Verification record

Revision 1.1.0 · [Manifest and environment](manifest.json) · [SHA-256 inventory](SHA256SUMS)

| Check | Recorded result |
| --- | --- |
| [Lean reconstruction](lean.log) | 19 project modules built from source with the pinned dependencies |
| Axiom audit | 50 declarations using only `Classical.choice`, `Quot.sound` and `propext` |
| Independent interface | 10 statements and their referenced definitions matched in `Lake.Check` |
| Kernel | `leanchecker --from-export` accepted the solution with all audited declarations and their dependencies |
| [Exact examples](computations.log) | All recorded values reproduced |
| [Manuscript](paper.log) | Tectonic built the paper directly and again after ZIP extraction |

The 10 `sorry` placeholders belong exclusively to the deliberately separate challenge module. The proof modules contain none. The recorded comparison used the public Lake libraries on Windows. The optional Linux command has its own CI output.

An additional local check exported the same 50 declarations from a separate build. Both nanoda and leanchecker-paranoid returned exit code zero. The [manifest](manifest.json) records the export digest and the executable digests. These optional checks are separate from the required repository checks. They do not constitute external review.

The rational computation verifies the scalar comparisons, including Bernstein coefficients on 64 subintervals and a short lattice-vector enumeration. Lean proves the inequalities without consuming this Python output. The limits of the formalization are documented in the [theorem map](../docs/theorem-map.md). The logs describe local checks. No priority determination or external mathematical review is implied.

Run `python scripts/verify_release.py` to verify the checkout. The manifest covers the material and logs. The checksum list additionally covers the manifest and excludes itself. A digest confirms consistency with this version. The [reproduction guide](../docs/reproducibility.md) explains how to rerun the checks.

The deterministic source bundle `PlanarCosineSums-arXiv.zip` has 49 entries. Recreate it with `python scripts/package_arxiv.py --test`. Its SHA-256 digest is

```text
e484f791465e4ee5a12b95bd6fc90d2ce39f0d76dd1d5e1055312133c7addc17
```
