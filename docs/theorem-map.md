# Theorem map

[Manuscript](../output/pdf/PlanarCosineSums.pdf) · [Lean project](../lean/README.md) · [Machine-readable map](../formalization.yaml)

Theorem 1.1 compares every wave to the minimum of the hexagonal wave at an actual point. An optimal infimum is attained. Remark 1.2 exhibits a different, admissible wave with no minimum. Corollaries 1.3 and 1.4 concern spatial moments and one representative of each conjugate Fourier pair.

## Independent targets

[Challenge.lean](../lean/Challenge.lean) imports Mathlib alone. [Solution.lean](../lean/Solution.lean) proves all ten statements independently of the challenge. The [comparator](../lean/comparator.json) allows no definition replacements. The first four statements retain the original interface. All ten were registered in [Palomar v2](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000034&version=2) from this [Lean snapshot](https://github.com/yxchen-leo/planar-cosine-sums/tree/dd49e9ccb1340bb855366490bc9fb0c9cfb0f6c5/lean). The supplementary checks in this release are outside that registration.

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

## From the original question to the Lean statements

[MO 209236](https://mathoverflow.net/questions/209236) asks for a maximizing configuration. Its minimum need not exist for an arbitrary competing sum. The [catalogue statement](https://github.com/lefttosolve2/open-math-agents/blob/44e598383c204f7f0f25bf5d6ae087f4bd23889d/statements/mo-209236.lean) and [merged proof](https://github.com/lefttosolve2/open-math-agents/blob/44e598383c204f7f0f25bf5d6ae087f4bd23889d/proofs/mo-209236.lean) use the infimum of each competitor. They pair that inequality with a proof that the hexagon attains the proposed minimum. This allows a competitor to approach the threshold strictly from above.

The comparison in Theorem 1.1 rules out exactly that possibility. It realizes the hexagon at each allowed size and supplies **one point for the competitor that works against every point for the hexagon**. Taking the infimum on the competitor's side recovers the catalogue inequality. If that infimum already equals the threshold, the witness realizes it. In particular the proof covers all competitors with minima as well as those without. Zero coefficients are allowed. No uniqueness assertion is needed.

The Fourier statement uses the scalar identity for the spatial mean square proved in Corollary 1.3. Its sum excludes the constant term and counts each conjugate pair once. Only a single frequency circle is considered.

## Forty selected steps in the Lean project

These are the additional declarations in [audit.json](../lean/audit.json). They include the original benchmark, the moment estimates and the argument for attainment. Section numbers indicate mathematical correspondence. The proof can use a different calculation.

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

## Supplementary manuscript checks

The function [`reduce_phases`](../scripts/PaperChecks.lean#L35) gives a single new coefficient vector and phase vector for the entire sum. It preserves the wave and the norm constraint. The two periods in Section 1 were already proved in the library. The supplement reuses that result and checks the determinant. The strict estimates in Sections 5 and 6 follow from the indicated scalar hypotheses. The library only needs the corresponding weak estimates to obtain the contradiction.

For Section 7, the six polynomial identities connect integer data with the real polynomials in the proof. The integer recurrence gives scaled Bernstein coefficients on each interval. The last four lemmas prove its interpretation and the tests on the floors. The kernel checks the six concrete floor tests. The separate [Python programs](../computations/README.md) use the change of variables in the article.

| Paper statement or proof step | Declaration and source |
| --- | --- |
| Section 1, phase reduction for a single term with preservation of squared amplitude | [`PlanarAudit.phase`](../scripts/PaperChecks.lean#L19) |
| Section 1, simultaneous phase reduction preserving the whole wave and coefficient norm | [`PlanarAudit.reduce_phases`](../scripts/PaperChecks.lean#L35) |
| Section 1, two periods of the hexagonal sum and their nonzero determinant | [`PlanarAudit.independent_periods`](../scripts/PaperChecks.lean#L45) |
| Section 5, strict exclusion of a class with x at least 4/5 under the scalar hypotheses | [`PlanarAudit.class_large_strict`](../scripts/PaperChecks.lean#L57) |
| Section 6, strict upper bound 159/200 for the majorant J | [`PlanarAudit.strict_majorant`](../scripts/PaperChecks.lean#L74) |
| Section 6, strict upper bound 159/200 for the class contribution per unit mass | [`PlanarAudit.class_small_strict`](../scripts/PaperChecks.lean#L103) |
| Section 7, integer numerator for q | [`PlanarAudit.rowQ_eq`](../scripts/PaperChecks.lean#L121) |
| Section 7, integer numerator for the contact polynomial D | [`PlanarAudit.rowD_eq`](../scripts/PaperChecks.lean#L131) |
| Section 7, integer numerator for h | [`PlanarAudit.rowH_eq`](../scripts/PaperChecks.lean#L139) |
| Section 7, integer numerator for the lower bound on the moment expression | [`PlanarAudit.rowGap_eq`](../scripts/PaperChecks.lean#L149) |
| Section 7, integer numerator for the quotient in the upper bound on G | [`PlanarAudit.rowBound_eq`](../scripts/PaperChecks.lean#L157) |
| Section 7, integer numerator for the cubic quotient in the displacement estimate | [`PlanarAudit.rowCubic_eq`](../scripts/PaperChecks.lean#L166) |
| Section 7, least floor for the cubic on the unit interval, 2099342 | [`PlanarAudit.cubic_floor`](../scripts/PaperChecks.lean#L198) |
| Section 7, first table row, 622878 | [`PlanarAudit.q_floor`](../scripts/PaperChecks.lean#L202) |
| Section 7, second table row, 3930 | [`PlanarAudit.contact_floor`](../scripts/PaperChecks.lean#L206) |
| Section 7, third table row, 72 | [`PlanarAudit.h_floor`](../scripts/PaperChecks.lean#L210) |
| Section 7, fourth table row, 6306 | [`PlanarAudit.gap_floor`](../scripts/PaperChecks.lean#L214) |
| Section 7, fifth table row, 12687 | [`PlanarAudit.bnd_floor`](../scripts/PaperChecks.lean#L218) |
| Section 7, Bernstein basis functions sum to one | [`PlanarAudit.weight_sum`](../scripts/PaperChecks.lean#L225) |
| Section 7, degree elevation by the left endpoint factor | [`PlanarAudit.weight_left`](../scripts/PaperChecks.lean#L235) |
| Section 7, degree elevation by the right endpoint factor | [`PlanarAudit.weight_right`](../scripts/PaperChecks.lean#L245) |
| Section 7, left endpoint term of the integer recurrence | [`PlanarAudit.left_value`](../scripts/PaperChecks.lean#L256) |
| Section 7, right endpoint term of the integer recurrence | [`PlanarAudit.right_value`](../scripts/PaperChecks.lean#L268) |
| Section 7, one Horner step in the Bernstein basis | [`PlanarAudit.value_step`](../scripts/PaperChecks.lean#L279) |
| Section 7, interpretation of the scaled integer recurrence at every degree | [`PlanarAudit.horner_correct`](../scripts/PaperChecks.lean#L305) |
| Section 7, length and least element test for the list of floors | [`PlanarAudit.least_floor`](../scripts/PaperChecks.lean#L320) |
| Section 7, lower bound for every coefficient and a witness below the next millionth | [`PlanarAudit.floor_bounds`](../scripts/PaperChecks.lean#L330) |
| Section 7, evaluation of the original rational polynomial after rescaling | [`PlanarAudit.interval_correct`](../scripts/PaperChecks.lean#L354) |

## Further steps in the library

The remaining 245 lemmas and the 28 supplementary results are listed in [paper-audit.json](../scripts/paper-audit.json). All 323 named results are checked for axioms and included in the replay. Only the first ten have independent specifications. The proof uses finite averages for the pointwise comparison. Sections 2 and 3 also describe proofs with limits of averages. The estimates and conclusions are checked, without an assertion that every intermediate display uses the same limiting argument. The convergence results for spatial means in Corollary 1.3 are proved directly.

### Sections 1 and 3, rotations, chords and characters

[`HexWave.rt_sq`](../lean/PlanarCosineSums/Directions.lean#L68) · [`HexWave.rt_lo`](../lean/PlanarCosineSums/Directions.lean#L69) · [`HexWave.rt_hi`](../lean/PlanarCosineSums/Directions.lean#L70) · [`HexWave.dot_sym`](../lean/PlanarCosineSums/Directions.lean#L72) · [`HexWave.dot_add`](../lean/PlanarCosineSums/Directions.lean#L73) · [`HexWave.add_dot`](../lean/PlanarCosineSums/Directions.lean#L76) · [`HexWave.dot_smul`](../lean/PlanarCosineSums/Directions.lean#L78) · [`HexWave.smul_dot`](../lean/PlanarCosineSums/Directions.lean#L80) · [`HexWave.dot_neg`](../lean/PlanarCosineSums/Directions.lean#L82) · [`HexWave.neg_dot`](../lean/PlanarCosineSums/Directions.lean#L83) · [`HexWave.dot_zero`](../lean/PlanarCosineSums/Directions.lean#L84) · [`HexWave.zero_dot`](../lean/PlanarCosineSums/Directions.lean#L85) · [`HexWave.dot_nn`](../lean/PlanarCosineSums/Directions.lean#L86) · [`HexWave.dot_eq`](../lean/PlanarCosineSums/Directions.lean#L87) · [`HexWave.dot_unit`](../lean/PlanarCosineSums/Directions.lean#L90) · [`HexWave.rot_neg`](../lean/PlanarCosineSums/Directions.lean#L94) · [`HexWave.rot_dot`](../lean/PlanarCosineSums/Directions.lean#L97) · [`HexWave.dot_rot`](../lean/PlanarCosineSums/Directions.lean#L101) · [`HexWave.rot2`](../lean/PlanarCosineSums/Directions.lean#L103) · [`HexWave.rot3`](../lean/PlanarCosineSums/Directions.lean#L108) · [`HexWave.rot_total`](../lean/PlanarCosineSums/Directions.lean#L112) · [`HexWave.dot_rot2`](../lean/PlanarCosineSums/Directions.lean#L116) · [`HexWave.rot_inj`](../lean/PlanarCosineSums/Directions.lean#L119) · [`HexWave.dot_lagrange`](../lean/PlanarCosineSums/Directions.lean#L123) · [`HexWave.dot_sq_le`](../lean/PlanarCosineSums/Directions.lean#L128) · [`HexWave.dot_bridge`](../lean/PlanarCosineSums/Directions.lean#L131) · [`HexWave.perp_sq`](../lean/PlanarCosineSums/Directions.lean#L135) · [`HexWave.unit_antipodal`](../lean/PlanarCosineSums/Directions.lean#L139) · [`HexWave.chord`](../lean/PlanarCosineSums/Directions.lean#L144) · [`HexWave.ch_zero`](../lean/PlanarCosineSums/Directions.lean#L184) · [`HexWave.zero_ch`](../lean/PlanarCosineSums/Directions.lean#L185) · [`HexWave.ch_add`](../lean/PlanarCosineSums/Directions.lean#L186) · [`HexWave.add_ch`](../lean/PlanarCosineSums/Directions.lean#L188) · [`HexWave.ch_re`](../lean/PlanarCosineSums/Directions.lean#L190) · [`HexWave.ch_im`](../lean/PlanarCosineSums/Directions.lean#L192) · [`HexWave.neg_ch`](../lean/PlanarCosineSums/Directions.lean#L194) · [`HexWave.ch_neg`](../lean/PlanarCosineSums/Directions.lean#L196) · [`HexWave.ch_norm`](../lean/PlanarCosineSums/Directions.lean#L198) · [`HexWave.ch_neg_add`](../lean/PlanarCosineSums/Directions.lean#L200)

### Sections 2, 3 and 8, positive finite averages that annihilate prescribed characters

[`HexWave.Mean.cst`](../lean/PlanarCosineSums/FiniteMeans.lean#L27) · [`HexWave.Mean.scale`](../lean/PlanarCosineSums/FiniteMeans.lean#L33) · [`HexWave.Mean.sum`](../lean/PlanarCosineSums/FiniteMeans.lean#L36) · [`HexWave.Mean.nn`](../lean/PlanarCosineSums/FiniteMeans.lean#L44) · [`HexWave.nonpos_char`](../lean/PlanarCosineSums/FiniteMeans.lean#L54) · [`HexWave.shiftedMean_ch`](../lean/PlanarCosineSums/FiniteMeans.lean#L80) · [`HexWave.mean_exists`](../lean/PlanarCosineSums/FiniteMeans.lean#L109)

### Sections 2 and 7, polynomial comparisons for the gradient estimate

[`HexWave.q_pos`](../lean/PlanarCosineSums/PolynomialBounds.lean#L36) · [`HexWave.d_pos0`](../lean/PlanarCosineSums/PolynomialBounds.lean#L53) · [`HexWave.d_pos1`](../lean/PlanarCosineSums/PolynomialBounds.lean#L77) · [`HexWave.d_pos2`](../lean/PlanarCosineSums/PolynomialBounds.lean#L101) · [`HexWave.d_pos`](../lean/PlanarCosineSums/PolynomialBounds.lean#L124) · [`HexWave.h_pos0`](../lean/PlanarCosineSums/PolynomialBounds.lean#L133) · [`HexWave.h_pos1`](../lean/PlanarCosineSums/PolynomialBounds.lean#L149) · [`HexWave.h_pos2`](../lean/PlanarCosineSums/PolynomialBounds.lean#L165) · [`HexWave.h_pos`](../lean/PlanarCosineSums/PolynomialBounds.lean#L180) · [`HexWave.gap_pos0`](../lean/PlanarCosineSums/PolynomialBounds.lean#L189) · [`HexWave.gap_pos1`](../lean/PlanarCosineSums/PolynomialBounds.lean#L212) · [`HexWave.gap_pos`](../lean/PlanarCosineSums/PolynomialBounds.lean#L234) · [`HexWave.bnd_pos0`](../lean/PlanarCosineSums/PolynomialBounds.lean#L241) · [`HexWave.bnd_pos1`](../lean/PlanarCosineSums/PolynomialBounds.lean#L259) · [`HexWave.bnd_pos`](../lean/PlanarCosineSums/PolynomialBounds.lean#L276) · [`HexWave.gp_end`](../lean/PlanarCosineSums/PolynomialBounds.lean#L282) · [`HexWave.major_bnd`](../lean/PlanarCosineSums/PolynomialBounds.lean#L285)

### Section 2, contact argument and passage to the endpoint

[`HexWave.major_der`](../lean/PlanarCosineSums/Gradient.lean#L15) · [`HexWave.gp_der`](../lean/PlanarCosineSums/Gradient.lean#L27) · [`HexWave.hpInt_der`](../lean/PlanarCosineSums/Gradient.lean#L38) · [`HexWave.at_max_second`](../lean/PlanarCosineSums/Gradient.lean#L47) · [`HexWave.no_contact`](../lean/PlanarCosineSums/Gradient.lean#L63) · [`HexWave.ch_der`](../lean/PlanarCosineSums/Gradient.lean#L112) · [`HexWave.spec_der`](../lean/PlanarCosineSums/Gradient.lean#L119) · [`HexWave.val_der`](../lean/PlanarCosineSums/Gradient.lean#L130) · [`HexWave.dif_comm`](../lean/PlanarCosineSums/Gradient.lean#L135) · [`HexWave.val_lap`](../lean/PlanarCosineSums/Gradient.lean#L138) · [`HexWave.defect_der`](../lean/PlanarCosineSums/Gradient.lean#L155) · [`HexWave.dd_der`](../lean/PlanarCosineSums/Gradient.lean#L170) · [`HexWave.at_maximum`](../lean/PlanarCosineSums/Gradient.lean#L180) · [`HexWave.hull_compact`](../lean/PlanarCosineSums/Gradient.lean#L219) · [`HexWave.hull_trans`](../lean/PlanarCosineSums/Gradient.lean#L226) · [`HexWave.val_trans`](../lean/PlanarCosineSums/Gradient.lean#L233) · [`HexWave.trans_dif`](../lean/PlanarCosineSums/Gradient.lean#L236) · [`HexWave.trans_smul`](../lean/PlanarCosineSums/Gradient.lean#L242) · [`HexWave.val_scale`](../lean/PlanarCosineSums/Gradient.lean#L247) · [`HexWave.defect_trans`](../lean/PlanarCosineSums/Gradient.lean#L252) · [`HexWave.val_cont`](../lean/PlanarCosineSums/Gradient.lean#L256) · [`HexWave.defect_cont`](../lean/PlanarCosineSums/Gradient.lean#L260)

### Sections 2 and 6, frequency sums, moment identities and lower bound

[`HexWave.shift_index`](../lean/PlanarCosineSums/Moments.lean#L23) · [`HexWave.herm_dif`](../lean/PlanarCosineSums/Moments.lean#L28) · [`HexWave.herm_trans`](../lean/PlanarCosineSums/Moments.lean#L33) · [`HexWave.spec_real`](../lean/PlanarCosineSums/Moments.lean#L38) · [`HexWave.spec_trans`](../lean/PlanarCosineSums/Moments.lean#L50) · [`HexWave.vtrans`](../lean/PlanarCosineSums/Moments.lean#L54) · [`HexWave.mass_dif`](../lean/PlanarCosineSums/Moments.lean#L57) · [`HexWave.mass_trans`](../lean/PlanarCosineSums/Moments.lean#L69) · [`HexWave.mul_neg_herm`](../lean/PlanarCosineSums/Moments.lean#L72) · [`HexWave.norm_neg_herm`](../lean/PlanarCosineSums/Moments.lean#L78) · [`HexWave.orbit_sub`](../lean/PlanarCosineSums/Moments.lean#L81) · [`HexWave.orbit_neg`](../lean/PlanarCosineSums/Moments.lean#L95) · [`HexWave.shell_out`](../lean/PlanarCosineSums/Moments.lean#L99) · [`HexWave.not_opp`](../lean/PlanarCosineSums/Moments.lean#L105) · [`HexWave.sum_orbit`](../lean/PlanarCosineSums/Moments.lean#L115) · [`HexWave.bad_top`](../lean/PlanarCosineSums/Moments.lean#L147) · [`HexWave.Harm.cst`](../lean/PlanarCosineSums/Moments.lean#L158) · [`HexWave.Harm.sub`](../lean/PlanarCosineSums/Moments.lean#L161) · [`HexWave.Harm.chmul`](../lean/PlanarCosineSums/Moments.lean#L164) · [`HexWave.Harm.mul`](../lean/PlanarCosineSums/Moments.lean#L177) · [`HexWave.Harm.pow`](../lean/PlanarCosineSums/Moments.lean#L187) · [`HexWave.Harm.spec`](../lean/PlanarCosineSums/Moments.lean#L194) · [`HexWave.Harm.intPoly`](../lean/PlanarCosineSums/Moments.lean#L202) · [`HexWave.flux_mean`](../lean/PlanarCosineSums/Moments.lean#L213) · [`HexWave.current_harm`](../lean/PlanarCosineSums/Moments.lean#L249) · [`HexWave.current_flux`](../lean/PlanarCosineSums/Moments.lean#L258) · [`HexWave.force_pos`](../lean/PlanarCosineSums/Moments.lean#L270) · [`HexWave.Mean.av_add`](../lean/PlanarCosineSums/Moments.lean#L309) · [`HexWave.Mean.av_sub`](../lean/PlanarCosineSums/Moments.lean#L315) · [`HexWave.Mean.av_const`](../lean/PlanarCosineSums/Moments.lean#L321) · [`HexWave.Mean.av_scale`](../lean/PlanarCosineSums/Moments.lean#L324) · [`HexWave.Mean.av_cong`](../lean/PlanarCosineSums/Moments.lean#L329) · [`HexWave.Mean.av_pos`](../lean/PlanarCosineSums/Moments.lean#L333) · [`HexWave.Mean.av_nn`](../lean/PlanarCosineSums/Moments.lean#L336) · [`HexWave.Mean.av_mono`](../lean/PlanarCosineSums/Moments.lean#L339) · [`HexWave.Mean.mul_spec`](../lean/PlanarCosineSums/Moments.lean#L344) · [`HexWave.Mean.spec_prod`](../lean/PlanarCosineSums/Moments.lean#L358) · [`HexWave.Mean.spec_mul`](../lean/PlanarCosineSums/Moments.lean#L367) · [`HexWave.Mean.mch0`](../lean/PlanarCosineSums/Moments.lean#L372) · [`HexWave.sep_exists`](../lean/PlanarCosineSums/Moments.lean#L379) · [`HexWave.Separated.lin`](../lean/PlanarCosineSums/Moments.lean#L391) · [`HexWave.Separated.bilin`](../lean/PlanarCosineSums/Moments.lean#L397) · [`HexWave.Separated.mean_zero`](../lean/PlanarCosineSums/Moments.lean#L410) · [`HexWave.Separated.mean_prod`](../lean/PlanarCosineSums/Moments.lean#L414) · [`HexWave.Separated.sq_complex`](../lean/PlanarCosineSums/Moments.lean#L418) · [`HexWave.Separated.mean_sq`](../lean/PlanarCosineSums/Moments.lean#L427) · [`HexWave.mem_psums`](../lean/PlanarCosineSums/Moments.lean#L444) · [`HexWave.stage_sep`](../lean/PlanarCosineSums/Moments.lean#L453) · [`HexWave.weighted_pair`](../lean/PlanarCosineSums/Moments.lean#L460) · [`HexWave.mom3`](../lean/PlanarCosineSums/Moments.lean#L508) · [`HexWave.row4`](../lean/PlanarCosineSums/Moments.lean#L532) · [`HexWave.mom4`](../lean/PlanarCosineSums/Moments.lean#L565) · [`HexWave.concentrated`](../lean/PlanarCosineSums/Moments.lean#L588) · [`HexWave.sum_rot`](../lean/PlanarCosineSums/Moments.lean#L614)

### Section 3, period lattice, coset separation and conditional estimates

[`HexWave.period_orbit`](../lean/PlanarCosineSums/PeriodLattice.lean#L28) · [`HexWave.dual_eq`](../lean/PlanarCosineSums/PeriodLattice.lean#L38) · [`HexWave.dual_period`](../lean/PlanarCosineSums/PeriodLattice.lean#L43) · [`HexWave.dot_rot_form`](../lean/PlanarCosineSums/PeriodLattice.lean#L50) · [`HexWave.dual_recover`](../lean/PlanarCosineSums/PeriodLattice.lean#L56) · [`HexWave.lattice`](../lean/PlanarCosineSums/PeriodLattice.lean#L64) · [`HexWave.lattice_norm`](../lean/PlanarCosineSums/PeriodLattice.lean#L77) · [`HexWave.lattice_small`](../lean/PlanarCosineSums/PeriodLattice.lean#L82) · [`HexWave.orbit_unit`](../lean/PlanarCosineSums/PeriodLattice.lean#L129) · [`HexWave.outside_bad`](../lean/PlanarCosineSums/PeriodLattice.lean#L133) · [`HexWave.outside_sep`](../lean/PlanarCosineSums/PeriodLattice.lean#L148) · [`HexWave.Herm.restrict`](../lean/PlanarCosineSums/PeriodLattice.lean#L179) · [`HexWave.split_val`](../lean/PlanarCosineSums/PeriodLattice.lean#L182) · [`HexWave.av_shift`](../lean/PlanarCosineSums/PeriodLattice.lean#L194) · [`HexWave.av_shift_sq`](../lean/PlanarCosineSums/PeriodLattice.lean#L201) · [`HexWave.av_shift_energy`](../lean/PlanarCosineSums/PeriodLattice.lean#L217) · [`HexWave.conditional_low`](../lean/PlanarCosineSums/PeriodLattice.lean#L226) · [`HexWave.shift_prod`](../lean/PlanarCosineSums/PeriodLattice.lean#L248) · [`HexWave.conditional_pair`](../lean/PlanarCosineSums/PeriodLattice.lean#L263) · [`HexWave.mass_out`](../lean/PlanarCosineSums/PeriodLattice.lean#L290)

### Sections 4 and 7, trigonometric bounds for the three displacements

[`HexWave.derive_nn`](../lean/PlanarCosineSums/Displacements.lean#L15) · [`HexWave.err0_nn`](../lean/PlanarCosineSums/Displacements.lean#L26) · [`HexWave.err1_nn`](../lean/PlanarCosineSums/Displacements.lean#L31) · [`HexWave.err2_nn`](../lean/PlanarCosineSums/Displacements.lean#L41) · [`HexWave.err3_nn`](../lean/PlanarCosineSums/Displacements.lean#L52) · [`HexWave.err4_nn`](../lean/PlanarCosineSums/Displacements.lean#L63) · [`HexWave.err5_nn`](../lean/PlanarCosineSums/Displacements.lean#L75) · [`HexWave.err6_nn`](../lean/PlanarCosineSums/Displacements.lean#L87) · [`HexWave.err7_nn`](../lean/PlanarCosineSums/Displacements.lean#L100) · [`HexWave.err8_nn`](../lean/PlanarCosineSums/Displacements.lean#L113) · [`HexWave.err9_nn`](../lean/PlanarCosineSums/Displacements.lean#L127) · [`HexWave.err10_nn`](../lean/PlanarCosineSums/Displacements.lean#L141) · [`HexWave.err11_nn`](../lean/PlanarCosineSums/Displacements.lean#L156) · [`HexWave.err12_nn`](../lean/PlanarCosineSums/Displacements.lean#L171) · [`HexWave.err13_nn`](../lean/PlanarCosineSums/Displacements.lean#L187) · [`HexWave.atR`](../lean/PlanarCosineSums/Displacements.lean#L200) · [`HexWave.dir_cos`](../lean/PlanarCosineSums/Displacements.lean#L230) · [`HexWave.three_cos`](../lean/PlanarCosineSums/Displacements.lean#L261) · [`HexWave.corr_sum`](../lean/PlanarCosineSums/Displacements.lean#L285) · [`HexWave.bounds_R`](../lean/PlanarCosineSums/Displacements.lean#L301) · [`HexWave.angle_cos`](../lean/PlanarCosineSums/Displacements.lean#L319) · [`HexWave.angle_sum`](../lean/PlanarCosineSums/Displacements.lean#L325) · [`HexWave.polar_bnd`](../lean/PlanarCosineSums/Displacements.lean#L334) · [`HexWave.angle_bnd`](../lean/PlanarCosineSums/Displacements.lean#L365)

### Sections 4 to 6, normalized weights, class mass and product bounds

[`HexWave.real_pair`](../lean/PlanarCosineSums/Orbits.lean#L22) · [`HexWave.form_exists`](../lean/PlanarCosineSums/Orbits.lean#L30) · [`HexWave.same_orbit`](../lean/PlanarCosineSums/Orbits.lean#L47) · [`HexWave.orient`](../lean/PlanarCosineSums/Orbits.lean#L52) · [`HexWave.set_pair`](../lean/PlanarCosineSums/Orbits.lean#L68) · [`HexWave.signed_cos`](../lean/PlanarCosineSums/Orbits.lean#L76) · [`HexWave.extreme`](../lean/PlanarCosineSums/Orbits.lean#L103) · [`HexWave.spread`](../lean/PlanarCosineSums/Orbits.lean#L118) · [`HexWave.align`](../lean/PlanarCosineSums/Orbits.lean#L142) · [`HexWave.align_vals`](../lean/PlanarCosineSums/Orbits.lean#L156) · [`HexWave.cor_bound`](../lean/PlanarCosineSums/Orbits.lean#L176) · [`HexWave.agThree`](../lean/PlanarCosineSums/Orbits.lean#L204) · [`HexWave.lBound`](../lean/PlanarCosineSums/Orbits.lean#L209) · [`HexWave.big_lower`](../lean/PlanarCosineSums/Orbits.lean#L279) · [`HexWave.big_spread`](../lean/PlanarCosineSums/Orbits.lean#L318) · [`HexWave.big_deviation`](../lean/PlanarCosineSums/Orbits.lean#L345) · [`HexWave.class_large`](../lean/PlanarCosineSums/Orbits.lean#L368)

### Section 6, summing the class estimates to force a point below or at the threshold

[`HexWave.trivial_score`](../lean/PlanarCosineSums/SharpBound.lean#L21) · [`HexWave.amp_bd`](../lean/PlanarCosineSums/SharpBound.lean#L28) · [`HexWave.best_score`](../lean/PlanarCosineSums/SharpBound.lean#L34) · [`HexWave.rot_score`](../lean/PlanarCosineSums/SharpBound.lean#L98) · [`HexWave.rot_part`](../lean/PlanarCosineSums/SharpBound.lean#L102) · [`HexWave.sum_triple`](../lean/PlanarCosineSums/SharpBound.lean#L120)

### Section 1, planar waves, the extremizing triple and infima

[`HexWave.vec_unit`](../lean/PlanarCosineSums/Hexagon.lean#L20) · [`HexWave.vec_inj`](../lean/PlanarCosineSums/Hexagon.lean#L24) · [`HexWave.vec_neg`](../lean/PlanarCosineSums/Hexagon.lean#L31) · [`HexWave.all_mem`](../lean/PlanarCosineSums/Hexagon.lean#L41) · [`HexWave.shell_all`](../lean/PlanarCosineSums/Hexagon.lean#L44) · [`HexWave.rot_all`](../lean/PlanarCosineSums/Hexagon.lean#L52) · [`HexWave.herm_all`](../lean/PlanarCosineSums/Hexagon.lean#L65) · [`HexWave.coeff_vec`](../lean/PlanarCosineSums/Hexagon.lean#L73) · [`HexWave.coeff_use`](../lean/PlanarCosineSums/Hexagon.lean#L83) · [`HexWave.pol_sq`](../lean/PlanarCosineSums/Hexagon.lean#L93) · [`HexWave.mass_all`](../lean/PlanarCosineSums/Hexagon.lean#L96) · [`HexWave.coeff_val`](../lean/PlanarCosineSums/Hexagon.lean#L120) · [`HexWave.wave_bddBelow`](../lean/PlanarCosineSums/Hexagon.lean#L145)

### Section 1, realizing the triple at each permitted size

[`HexWave.Example.angle_small`](../lean/PlanarCosineSums/Optimum.lean#L27) · [`HexWave.Example.angle_large`](../lean/PlanarCosineSums/Optimum.lean#L34) · [`HexWave.Example.angle_mono`](../lean/PlanarCosineSums/Optimum.lean#L42) · [`HexWave.Example.angles`](../lean/PlanarCosineSums/Optimum.lean#L55) · [`HexWave.Example.norm_eq`](../lean/PlanarCosineSums/Optimum.lean#L60) · [`HexWave.Example.wave_eq`](../lean/PlanarCosineSums/Optimum.lean#L68)

### Remark 1.2, an admissible sum with no minimizing point

[`NonattainingWave.explicit`](../lean/PlanarCosineSums/NoMinimum.lean#L39) · [`NonattainingWave.obstruction`](../lean/PlanarCosineSums/NoMinimum.lean#L44) · [`NonattainingWave.strict`](../lean/PlanarCosineSums/NoMinimum.lean#L61) · [`NonattainingWave.approx`](../lean/PlanarCosineSums/NoMinimum.lean#L71) · [`NonattainingWave.approached`](../lean/PlanarCosineSums/NoMinimum.lean#L84) · [`NonattainingWave.limit`](../lean/PlanarCosineSums/NoMinimum.lean#L93)

### Corollary 1.3, spatial limits over squares for finite frequency sums

[`RectMean.Has.congr`](../lean/PlanarCosineSums/RectMean.lean#L28) · [`RectMean.Has.add`](../lean/PlanarCosineSums/RectMean.lean#L31) · [`RectMean.Has.scale`](../lean/PlanarCosineSums/RectMean.lean#L46) · [`RectMean.cst`](../lean/PlanarCosineSums/RectMean.lean#L52) · [`RectMean.finite`](../lean/PlanarCosineSums/RectMean.lean#L59) · [`RectMean.line`](../lean/PlanarCosineSums/RectMean.lean#L71) · [`RectMean.band_limit`](../lean/PlanarCosineSums/RectMean.lean#L81) · [`RectMean.mean_ray`](../lean/PlanarCosineSums/RectMean.lean#L102) · [`RectMean.plain`](../lean/PlanarCosineSums/RectMean.lean#L112) · [`RectMean.pair`](../lean/PlanarCosineSums/RectMean.lean#L123)

### Corollary 1.3, sharp bounds for nonnegative shifted waves

[`SquareWave.term_zero`](../lean/PlanarCosineSums/SecondMoment.lean#L26) · [`SquareWave.orthogonal`](../lean/PlanarCosineSums/SecondMoment.lean#L44) · [`SquareWave.shift_lower`](../lean/PlanarCosineSums/SecondMoment.lean#L92) · [`SquareWave.scalar_bound`](../lean/PlanarCosineSums/SecondMoment.lean#L108)

[Proof outline](proof-outline.md) · [Verification record](../verification/README.md) · [Reproduction guide](reproducibility.md)
