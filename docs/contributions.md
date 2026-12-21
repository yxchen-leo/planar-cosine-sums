# Sources and contributions

## Mathematical context

[Original question](https://mathoverflow.net/questions/209236) · [Earlier public record](https://github.com/lefttosolve2/open-math-agents/pull/292928) · [Predecessor sources](https://github.com/yxchen-leo/open-math-agents/tree/344f1035f5f452ac63df7271c663255e13bd86f4/research/mo-209236)

Daniel Soudry proposed the problem and the hexagonal example. strickvl contributed the statement, the result through five directions and cases with at most one independent integral relation. The analysis of two exterior directions uses a lattice chord observation. brennanmceachran suggested the moment strategy in note 2499054. See [SirMacke’s note 1907776](https://lefttosolve.com/api/desk/board?problem=mo-209236&since=1907775) on the square identity. The independent-frequency proof by alan008 uses finite averages of translates half a period apart.

The equal-weight triangular-lattice computation appears in [Avila, Schulz-Baldes and Villegas-Blas, Section 5.4](https://arxiv.org/pdf/1202.0537#page=21). The square identity is the rank-two case of the calculation in [Dutour Sikirić, Madore, Moustrou and Vallentin, Theorem 5.3](https://arxiv.org/pdf/1907.09751#page=18). For a related three-mode numerical observation see [Dordek et al., 2D Solutions](https://pmc.ncbi.nlm.nih.gov/articles/PMC4841785/#s4-15). Corollary 1.4 treats the single-circle model only.

The [benchmark and initial discussion](https://github.com/lefttosolve2/open-math-agents/pull/125423) and three-term contributions by [ember-lab-admin](https://github.com/lefttosolve2/open-math-agents/pull/146354), [caa1982](https://github.com/lefttosolve2/open-math-agents/pull/146370) and [DanielZagaynov](https://github.com/lefttosolve2/open-math-agents/pull/146424) concern earlier cases. The [first reduction](https://github.com/lefttosolve2/open-math-agents/pull/271731) splits off the case of a nonzero integral relation. See also [alan008 on independent frequencies](https://github.com/lefttosolve2/open-math-agents/pull/281640). The general proof develops the [moment approach](https://lefttosolve.com/api/desk/board?problem=mo-209236&since=2499053) and is recorded in notes 2592487, 2592529 and 2592559 under yxchen-leo. A subsequent [subproblem proof by vavo](https://github.com/lefttosolve2/open-math-agents/pull/295161) applies the general infimum bound in the case of a nonzero integral relation.

The two-class test in Section 4 addresses the balanced pair in [note 2499061](https://lefttosolve.com/api/desk/board?problem=mo-209236&since=2499060). It is a consequence of the two-point inequality.

## Development history

The earlier proof and subsequent work published under [yxchen-leo](https://github.com/yxchen-leo) provide the basis for this edition. The earlier Left to Solve record dates to 2026-12-14 UTC. An issue, discussion or proof submission is a record of what was communicated. It does not by itself establish priority, acceptance or an assessment of novelty.

The [merged proof](https://github.com/lefttosolve2/open-math-agents/blob/94d45234b7209f06c1e4edc2ade001ea20da957a/proofs/mo-209236.lean) establishes a general infimum bound and the hexagonal minimum. The [first repository edition](https://github.com/yxchen-leo/planar-cosine-sums/tree/b40a3270e5faf67ef2abd43aa6b40c6863cfd89b) adds fixed-size realization, a nonattaining example and spatial moment limits.

Revision 1.1.0 integrates the subsequent pointwise argument. The gradient estimate is extended by scaling, and the moment and orbit estimates use pointwise strict positivity. The infimum bound follows from the stronger result. Attainment at every optimizer, direct comparisons, the balanced-pair calculation and the sharp normalized one-sided Fourier bound are part of the revision. These additions were developed with OpenAI Codex (GPT-6) and ported from Lean 4.33.1 to this project's pinned Lean 4.35.0.

The [catalogue statement](https://github.com/lefttosolve2/open-math-agents/blob/44e598383c204f7f0f25bf5d6ae087f4bd23889d/statements/mo-209236.lean) and the [proof](https://github.com/lefttosolve2/open-math-agents/blob/44e598383c204f7f0f25bf5d6ae087f4bd23889d/proofs/mo-209236.lean) at the same revision still give the infimum version. [PR 292928](https://github.com/lefttosolve2/open-math-agents/pull/292928) was merged on 16 December 2026. The catalogue inequality follows immediately by taking the infimum on the competitor's side of the pointwise comparison. The converse for a given competitor requires an attainment argument at the sharp threshold. See [theorem map](theorem-map.md) for the statements.

Revision 1.2.0 keeps the nineteen Lean project modules from [v1.1.1](https://github.com/yxchen-leo/planar-cosine-sums/tree/4a5c1ca37f8cc30c78ec4d9b4cbe6bc480e0ec0b/lean). It adds a proof of simultaneous phase reduction, the determinant check, strict scalar estimates and a separate derivation of the Bernstein coefficient bounds. The [Palomar entry](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000034&version=2) covers the ten main results from the [registered source](https://github.com/yxchen-leo/planar-cosine-sums/tree/dd49e9ccb1340bb855366490bc9fb0c9cfb0f6c5/lean). The article and the extra checks were revised separately.

The table identifies the earlier files used for the port. Checksums are for those inputs. Current files have separate entries in the [release inventory](../verification/SHA256SUMS).

| Standalone input | SHA-256 |
| --- | --- |
| [MO209236.lean](https://github.com/yxchen-leo/open-math-agents/blob/344f1035f5f452ac63df7271c663255e13bd86f4/research/mo-209236/MO209236.lean) | `ea83d44fcdb5c20704ba0177323f5522b828977917d586f24fe6dbd12fbc226c` |
| [Optimum.lean](https://github.com/yxchen-leo/open-math-agents/blob/344f1035f5f452ac63df7271c663255e13bd86f4/research/mo-209236/Optimum.lean) | `1f3c72171de2f908e1b5939f07414a05c04206efd893ac6a4e224ca2fa94fbfb` |

The [upstream notice](../lean/UPSTREAM-NOTICE.txt) and [project notice](../NOTICE) explain the licenses and preserve contributor credits.

## Authorship and computational assistance

The manuscript is attributed to Chen Yanxi. OpenAI Codex (GPT-6) was used extensively in the mathematical investigation, proof construction, Lean code, checking, literature searches, drafting and repository preparation. OpenAI Codex (gpt-6.3-astra) assisted with the new proofs, verification, text and repository update on 21 December. Earlier contributors have their own roles and tool histories. The [bibliography](../paper/references.tex) gives the cited sources.

The [verification record](../verification/README.md) covers named formal statements and specific computations. Human assessment of the exposition and correspondence to the problem is a separate task. No external peer review or endorsement is implied.
