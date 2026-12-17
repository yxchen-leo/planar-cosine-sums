# Theorem map

[Manuscript](../output/pdf/PlanarCosineSums.pdf) · [Lean project](../lean/README.md) · [Machine-readable map](../formalization.yaml)

Theorem 1.1 compares every wave to the minimum of the hexagonal wave at an actual point. An optimal infimum is attained. Remark 1.2 exhibits a different, admissible wave with no minimum. Corollaries 1.3 and 1.4 concern spatial moments and one representative of each conjugate Fourier pair.

## Independent targets

[Challenge.lean](../lean/Challenge.lean) imports Mathlib alone. [Solution.lean](../lean/Solution.lean) proves all ten statements independently of the challenge. The [comparator](../lean/comparator.json) allows no definition replacements. The first four statements retain the original interface.

| Paper statement or proof step | Declaration and source |
| --- | --- |
| Theorem 1.1, optimal infimum at each allowed number of terms | [`PlanarCosineSumsClaim.optimum`](../lean/Solution.lean#L33) |
| Section 1, exact minimum of the hexagonal wave | [`PlanarCosineSumsClaim.hexagon`](../lean/Solution.lean#L36) |
| Corollary 1.3, two spatial limits and inequality | [`PlanarCosineSumsClaim.second_moment`](../lean/Solution.lean#L39) |
| Remark 1.2, example without a minimum | [`PlanarCosineSumsClaim.no_minimum`](../lean/Solution.lean#L47) |
| Theorem 1.1, actual point at or below the sharp level | [`PlanarCosineSumsClaim.pointwise`](../lean/Solution.lean#L57) |
| Theorem 1.1, every wave with optimal infimum attains it | [`PlanarCosineSumsClaim.attainment`](../lean/Solution.lean#L62) |
| Theorem 1.1, admissible hexagon and comparison against every hexagon value | [`PlanarCosineSumsClaim.comparison`](../lean/Solution.lean#L68) |
| Theorem 1.1, maximum over attained minima | [`PlanarCosineSumsClaim.max_of_minima`](../lean/Solution.lean#L78) |
| Section 1, largest pointwise guaranteed lower bound | [`PlanarCosineSumsClaim.max_guarantee`](../lean/Solution.lean#L84) |
| Corollary 1.4, sharp one-sided Fourier bound at unit mean square | [`PlanarCosineSumsClaim.fourier_share`](../lean/Solution.lean#L90) |

## Other audited declarations

The checker reports axioms and exports proof dependencies for these 40 additional declarations. Section references indicate the corresponding argument. The names in the two interfaces and the implementation namespaces are distinct.

| Paper statement or proof step | Declaration and source |
| --- | --- |
| Theorem 1.1, original benchmark with infima | [`OMA.S_mo_209236.main`](../lean/PlanarCosineSums/Hexagon.lean#L227) |
| Section 2, gradient estimate with a uniform margin | [`HexWave.gradient`](../lean/PlanarCosineSums/Gradient.lean#L268) |
| Section 3, short vectors in the period calculation | [`HexWave.small_pair`](../lean/PlanarCosineSums/PeriodLattice.lean#L102) |
| Sections 4 and 7, positivity of the auxiliary cubic | [`HexWave.cubic_pos`](../lean/PlanarCosineSums/Displacements.lean#L215) |
| Section 4, directional cosine estimate | [`HexWave.dir_mean`](../lean/PlanarCosineSums/Displacements.lean#L245) |
| Sections 4 and 5, minimum of the two remaining terms | [`HexWave.min_two`](../lean/PlanarCosineSums/Orbits.lean#L87) |
| Sections 4 to 6, score bound for a small class | [`HexWave.class_small`](../lean/PlanarCosineSums/Orbits.lean#L252) |
| Sections 5 and 6, class estimate with a maximal coefficient | [`HexWave.max_score`](../lean/PlanarCosineSums/SharpBound.lean#L90) |
| Sections 5 and 6, bound applied to every class | [`HexWave.all_score`](../lean/PlanarCosineSums/SharpBound.lean#L106) |
| Section 6, normalized lower bounds cannot exceed minus one | [`HexWave.wave_bound`](../lean/PlanarCosineSums/SharpBound.lean#L141) |
| Theorem 1.1, upper bound for every infimum | [`HexWave.bottom_bound`](../lean/PlanarCosineSums/Hexagon.lean#L191) |
| Section 1, hexagonal lower bound | [`HexWave.hex_low`](../lean/PlanarCosineSums/Hexagon.lean#L197) |
| Section 1, sharpness of the hexagonal example | [`HexWave.hex_best`](../lean/PlanarCosineSums/Hexagon.lean#L209) |
| Theorem 1.1, maximum of the infima at fixed N | [`HexWave.Example.optimum`](../lean/PlanarCosineSums/Optimum.lean#L98) |
| Remark 1.2, valid parameters | [`NonattainingWave.admissible`](../lean/PlanarCosineSums/NoMinimum.lean#L27) |
| Remark 1.2, exact infimum of the example | [`NonattainingWave.infimum`](../lean/PlanarCosineSums/NoMinimum.lean#L104) |
| Remark 1.2, absence of a minimizer | [`NonattainingWave.no_minimum`](../lean/PlanarCosineSums/NoMinimum.lean#L120) |
| Corollary 1.3, vanishing mean of the wave | [`SquareWave.mean_wave`](../lean/PlanarCosineSums/SecondMoment.lean#L35) |
| Corollary 1.3, mean of the squared wave | [`SquareWave.mean_square`](../lean/PlanarCosineSums/SecondMoment.lean#L60) |
| Corollary 1.3, identities for shifts and scalings | [`SquareWave.moments`](../lean/PlanarCosineSums/SecondMoment.lean#L77) |
| Corollary 1.3, spatial second-moment bound | [`SquareWave.sharp_bound`](../lean/PlanarCosineSums/SecondMoment.lean#L115) |
| Corollary 1.3, realization of equality | [`SquareWave.equality`](../lean/PlanarCosineSums/SecondMoment.lean#L146) |
| Section 2, endpoint gradient estimate by scaling | [`HexWave.gradient_weak`](../lean/PlanarCosineSums/Gradient.lean#L332) |
| Section 6, a point at level at most minus one for the normalized wave | [`HexWave.wave_point`](../lean/PlanarCosineSums/SharpBound.lean#L125) |
| Theorem 1.1, comparison at an actual point | [`HexWave.exists_point`](../lean/PlanarCosineSums/Hexagon.lean#L158) |
| Theorem 1.1, attainment from an optimal pointwise lower bound | [`HexWave.optimizer_attains`](../lean/PlanarCosineSums/Hexagon.lean#L171) |
| Theorem 1.1, attainment from the optimal infimum | [`HexWave.inf_eq_implies_minimum`](../lean/PlanarCosineSums/Hexagon.lean#L182) |
| Theorem 1.1, realization by padding with zero coefficients | [`HexWave.Example.realization`](../lean/PlanarCosineSums/Optimum.lean#L89) |
| Theorem 1.1, comparison without an infimum operator | [`HexWave.original_comparison`](../lean/PlanarCosineSums/Attainment.lean#L25) |
| Theorem 1.1, best attained minimum | [`HexWave.max_of_minima`](../lean/PlanarCosineSums/Attainment.lean#L50) |
| Section 1, optimal guaranteed level | [`HexWave.max_guarantee`](../lean/PlanarCosineSums/Attainment.lean#L60) |
| Section 1, comparison with any positive tolerance | [`HexWave.near_upper_bound`](../lean/PlanarCosineSums/Attainment.lean#L69) |
| Section 4, obstruction for two balanced classes of equal mass | [`HexWave.two_class_test`](../lean/PlanarCosineSums/Attainment.lean#L79) |
| Section 1, value of the hexagonal wave at the origin | [`HexWave.hex_origin`](../lean/PlanarCosineSums/Attainment.lean#L86) |
| Section 1, lack of sign symmetry of the range | [`HexWave.hex_not_sign_symmetric`](../lean/PlanarCosineSums/Attainment.lean#L89) |
| Section 1, two explicit periods of the hexagonal wave | [`HexWave.hex_periods`](../lean/PlanarCosineSums/Attainment.lean#L96) |
| Corollary 1.4, squared amplitudes of one representative per pair | [`HexWave.SingleRing.exact_share`](../lean/PlanarCosineSums/FourierShare.lean#L24) |
| Corollary 1.4, upper bound under the mean-square normalization | [`HexWave.SingleRing.share_bound`](../lean/PlanarCosineSums/FourierShare.lean#L35) |
| Corollary 1.4, maximum and equality at each prescribed size | [`HexWave.SingleRing.optimal_share`](../lean/PlanarCosineSums/FourierShare.lean#L49) |
| Corollary 1.3, recovering the infimum bound from the shifted inequality | [`SquareWave.recover`](../lean/PlanarCosineSums/SecondMoment.lean#L125) |

## Scope and separate calculations

The benchmark uses an infimum for competitors. The direct comparison says that for each wave there exists a single point whose value is no greater than **every** value of the admissible hexagon. It applies whether or not the competitor has a minimum. The explicit upper bound and the attainment implication also allow unrestricted phases. The optimization statements use the original phase interval and signed coefficients.

The mean-square hypothesis in the Fourier statement is expressed as the scalar identity proved for spatial means in Corollary 1.3. The squared moduli exclude the constant and count each conjugate pair once. The result is restricted to a single frequency circle. Uniqueness of maximizers is outside the claim.

| Paper material | How to check it |
| --- | --- |
| Section 7, independent arithmetic | The Python calculations are separate checks. The formal development proves its scalar comparisons within Lean. |

The rational computation verifies the scalar comparisons, including Bernstein coefficients on 64 subintervals and a short lattice-vector enumeration. Lean proves the inequalities without consuming this Python output.

See [computation notes](../computations/README.md) and the [verification record](../verification/README.md).
