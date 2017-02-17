# Major Changes

# Backwards compatibility breaks and deprecations

- `lambdify` now uses `modules='numpy'` by default if NumPy is installed. Previously it used `modules=['math', 'numpy', 'mpmath', 'sympy']`.  It still uses `modules=['math', 'mpmath', 'sympy']` if NumPy is not installed, although this may change in a future version. If you relied on the old behavior of mixing NumPy and non-NumPy functions, you should explicitly pass the `modules` argument of `lambdify` (the third argument). ([#11468](https://github.com/sympy/sympy/pull/11468))
- `as_finite_diff` is now deprecated. Users are encouraged to use `Derivative.as_finite_difference` instead.
A new helper function called `differentiate_finite` helps the user to differentiate an expression and replace
`Derivative` instances with finite difference approximations.
- `nsolve` now returns `Float` and `Matrix` objects (it previously returned `mpmath.mpf` and `mpmath.matrix` objects). 

# New features

- Tensorflow support in lambdify ([#11439](https://github.com/sympy/sympy/pull/11439))
- ReferenceFrame.orient() accepts rotation matrices manually ([#11552](https://github.com/sympy/sympy/pull/11552))
- Solutions to radical equations that return a ComplementSet no longer raise an error and solutions to the same which cannot be affirmatively verified to be solutions are returned in a ConditionSet ([#11537](https://github.com/sympy/sympy/pull/11537))
- SymEngine can be used as the symbolic core in `sympy.physics.mechanics` by setting the environment variable `USE_SYMENGINE=1`. ([#11002](https://github.com/sympy/sympy/pull/11002))
- Support for holonomic functions. ([#10793](https://github.com/sympy/sympy/pull/10793))
- Support for Singularity Functions and 2D Beam Problem Solver.
- Implementation of finitely presented groups. Todd-Coxeter algorithm for coset enumeration. Reidemeister-Schreier presentation. ([#11140](https://github.com/sympy/sympy/pull/11140))

- `nsolve` now has a `prec` option, which can be used to set the number of digits of precision of the result. To facilitate this change, `nsolve` now returns `Float` objects (see above).

- support for symbolic probability expressions (symbolically express probability, expectation, variance and covariance) and some rewriting rules to switch from one to the other or getting the equivalent integral/summation form. ([#10247](https://github.com/sympy/sympy/pull/10247), [#11160](https://github.com/sympy/sympy/pull/11160))
- more work on _N_-dimensional arrays (axes permutation, derivatives by other arrays).
- matrices can now have symbolic indices. ([#11748](https://github.com/sympy/sympy/pull/11748))
- matrix symbols can (in some cases) now be derived [#11571](https://github.com/sympy/sympy/pull/11571).
- indexed symbols can now be derived, example: `A[i].diff(A[j])` giving `KroneckerDelta(i, j)` ([#11144](https://github.com/sympy/sympy/pull/11144)).