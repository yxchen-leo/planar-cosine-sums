# Exact computations

The polynomial test converts five polynomials to Bernstein form on 64 equal intervals and checks a cubic quotient for the directional cosine sum. Its integer outputs are floors in millionths. The scalar test recomputes the derivative, enumerates the short lattice vectors, and checks the trigonometric and quadratic comparisons with rational endpoints. See Section 7. All computations use the standard library. The Lean proof makes its own comparisons.

From the repository root, use a regular Python interpreter with assertions enabled.

```sh
python -B scripts/check_computations.py
```

The script runs `finite.py` from this directory and compares its entire output with `expected.txt`.

## How the table is checked twice

Python translates the five polynomials on each of 64 subintervals, converts them to the Bernstein basis and takes the least coefficient. For the cubic there is one interval. The six floors after multiplication by one million are 622878, 3930, 72, 6306, 12687 and 2099342, in order.

The supplementary Lean file starts with integer numerators in increasing degree. Horner's rule gives a recurrence for the Bernstein coefficients. For degree n, the integer scale is the product of the polynomial denominator, the interval denominator raised to n and n factorial. The proof shows how to evaluate the resulting row, checks the least floor and exhibits a coefficient below the next millionth. It imports no output from Python.

Use `python scripts/check_lean.py` from the repository root to run this proof with the dependency and kernel checks. The primary proofs of the polynomial inequalities use their own subdivisions. The table is an independent check of the numbers printed in Section 7.
