This report provides an overview of my contributions to the project titled **Improving Polynomial GCD** as part of my participation in Google Summer of Code 2023 with SymPy.

## About Me

I'm Abhishek Patidar, a third-year undergraduate. I am passionate about open-source projects and am eager to contribute to any projects involving scientific or mathematical computations.

## Project Synopsis

The project aims to add new algorithms for computing the greatest common divisor (GCD)
of polynomials in the sparse representation in order to improve the speed of many parts of
SymPy such as matrices, solvers, integration, and simplification functions. Currently, the slow
speed of polynomial GCD impacts many operations in SymPy, leading to heavy performance
penalties and avoiding the use of domain elements in some algorithms. By improving the
speed of polynomial GCD algorithms, many parts of SymPy could become faster, and the use
of GCD could become more widespread. This project could significantly enhance the overall
performance and usability of SymPy.
Here's a list of all the Pull Requests I've opened over the past three months:

- [#25278](https://github.com/sympy/sympy/pull/25278): In this pull request, I introduced several `PolyElement` methods to enhance sparse representation. These include the addition of pseudo remainder, pseudo division, and pseudo exact quotient, along with a method called coeff_wrt that provides coefficient values with respect to degree and symbol. These methods play a crucial role in upcoming stages.

Here are the descriptions of the methods:

1. `coeff_wrt`: This method calculates the coefficient of `p` concerning `x**deg`. It treats `p` as a univariate polynomial in `x` and determines the coefficient of `x**deg` as a polynomial in the other generators.

2. `prem`: Computes the pseudo-remainder of the polynomial `f` concerning `g`. The pseudo-quotient `q` and pseudo-remainder `r` with respect to `z` when dividing `f` by `g` satisfy the equation `m*f = g*q + r`, where `deg(r,z) < deg(g,z)` and `m = LC(g,z)**(deg(f,z) - deg(g,z)+1)`.

3. `pdiv`: Calculates the pseudo-division of the polynomial `f` concerning `g`. The pseudo-division algorithm is used to find the pseudo-quotient `q` and pseudo-remainder `r` such that `m*f = g*q + r`, where `m` represents the multiplier and `f` is the dividend polynomial. The pseudo-quotient `q` and pseudo-remainder `r` are polynomials in the variable `x`, with the degree of `r` with respect to `x` strictly less than the degree of `g` with respect to `x`.

4. `pquo`: Computes the polynomial pseudo-quotient in a multivariate polynomial ring.

5. `pexquo`: Computes the polynomial exact pseudo-quotient in a multivariate polynomial ring.

- [#89](https://github.com/sympy/sympy_benchmarks/pull/89): In this pull request, I included benchmarks in the `sympy/sympy_benchmarks` repository for the `pseudo remainder` method mentioned above. These benchmarks illustrate the performance difference between the new method using sparse representation and the old method using dense representation.

- [#25371](https://github.com/sympy/sympy/pull/25371): In this pull request, I added the subresultant PRS method using sparse representations, which computes the subresultant PRS of two polynomials, namely `f` and `g`. This method proves valuable for the subsequent steps.

- [#94](https://github.com/sympy/sympy_benchmarks/pull/94): In this pull request, I've added benchmarks to the `sympy/sympy_benchmarks` repository for the `subresultant PRS` method mentioned earlier. These benchmarks explore various cases of polynomials to assess performance.

