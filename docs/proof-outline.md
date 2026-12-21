# Proof outline

[Read the manuscript](../output/pdf/PlanarCosineSums.pdf) · [Original question](https://mathoverflow.net/questions/209236) · [Declaration index](theorem-map.md)

For each admissible $U$, find an actual point $z$ with $U(z)\le-\sqrt{3}/2$. A hexagonal triple attains this level as its minimum, so a wave with optimal infimum must attain it too. This conclusion is stronger than finding a sequence of points whose values approach the threshold.

## Argument

1. If no such point exists, the normalized wave $f=2U/\sqrt3$ satisfies $f(z)>-1$ for every $z$. Its translates can still have a limit taking the value $-1$. At scale $0\le \rho<1$, all limiting waves are bounded below by $-\rho$. The first-contact argument therefore applies. [Passing to the endpoint](../lean/PlanarCosineSums/Gradient.lean) gives weak gradient and height bounds for $f$.
2. The positive polynomial gap is uniform on the closed range of the estimate. It forces the moment combination in Section 2 above $0.797$. The [finite averages](../lean/PlanarCosineSums/FiniteMeans.lean) preserve pointwise strict positivity even when the infimum gap vanishes.
3. Group directions by angle modulo $\pi/3$ and omit classes with zero mass. A period lattice fixes the chosen class and separates exterior frequencies. When the class has all the mass, its wave is periodic and attains a minimum. Otherwise the exterior mass gives a strict gap in (3.1). The two-point test (4.1) excludes, in particular, the pair of equally weighted balanced classes.
4. The class bounds force the same moment combination below $0.795$. This contradiction gives an [actual point](../lean/PlanarCosineSums/Hexagon.lean) for each competitor. The [attainment argument](../lean/PlanarCosineSums/Attainment.lean) compares it with the hexagonal minimum at each prescribed size.
5. At that point a nonnegative shift $W=b+rU$ with $r\ge0$ satisfies $b\ge r\sqrt3/2$. The mean-square identity gives the factor $5/3$. At unit mean square the sum of one squared modulus per conjugate pair is $r^2/4\le1/5$. The normalized shifted hexagon gives equality.

## Source sections

- [1. The extremal value](../paper/sections/01-extremum.tex)
- [2. A gradient estimate forces a moment inequality](../paper/sections/02-gradient.tex)
- [3. One class of frequencies and its period lattice](../paper/sections/03-period-lattice.tex)
- [4. Two points constrain the mass of each class](../paper/sections/04-two-points.tex)
- [5. Excluding a large class under the contradiction hypothesis](../paper/sections/05-large-class.tex)
- [6. The moment contradiction](../paper/sections/06-moments.tex)
- [7. Exact arithmetic for the analytic estimates](../paper/sections/07-arithmetic.tex)
- [8. Formal verification and provenance](../paper/sections/08-formalization.tex)

## Checking the result

The rational computation verifies the scalar comparisons, including Bernstein coefficients on 64 subintervals and a short lattice-vector enumeration. The [supplement](../scripts/PaperChecks.lean) proves the strict estimates for the class contributions and verifies all six reported floors independently of Python.

Remark 1.2 exhibits a nonoptimal sum without a minimum. Every maximizing sum has a minimum. Signed amplitudes and phases in [0, π) allow arbitrary phases. Extra coefficients may be zero. Uniqueness of the extremizer is outside the claim.

The [replication programs](../computations/README.md) document their inputs and methods. See [reproduction](reproducibility.md) for the checks on the Lean development and manuscript.
