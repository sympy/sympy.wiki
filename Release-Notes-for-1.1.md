# Major Changes

# Backwards compatibility breaks and deprecations

- `lambdify` now uses `modules='numpy'` by default if NumPy is installed. Previously it used `modules=['math', 'numpy', 'mpmath', 'sympy']`.  It still uses `modules=['math', 'mpmath', 'sympy']` if NumPy is not installed, although this may change in a future version. If you relied on the old behavior of mixing NumPy and non-NumPy functions, you should explicitly pass the `modules` argument of `lambdify` (the third argument). ([#11468](https://github.com/sympy/sympy/pull/11468))
- `as_finite_diff` is now deprecated. Users are encouraged to use `Derivative.as_finite_difference` instead.
A new helper function called `differentiate_finite` helps the user to differentiate an expression and replace
`Derivative` instances with finite difference approximations.
- `nsolve` now returns `Float` and `Matrix` objects (it previously returned `mpmath.mpf` and `mpmath.matrix` objects). 
- Using `prec=XX` to denote number of decimal digits in constructing a `Float` is now deprecated.Use `dps=XX` instead for decimal precision, and `precision=XX` for binary precision.If no precision argument is supplied default `dps=15`/`precision=53` is used.([#12227](https://github.com/sympy/sympy/pull/12227))  
- `CCodePrinter` is now deprecated. Users are encouraged to use `C89CodePrinter` or `C99CodePrinter`.
- `ImmutableMatrix`: The base class for `ImmutableMatrix` is now `ImmutableDenseMatrix`.  `ImmutableMatrix` is maintained an alias for `ImmutableDenseMatrix`
- `Matrix` deprecations: the `'bareis'`keyword is now `'bareiss'` in all locations. The functions `berkowitz_charpoly`, `berkowitz_det`, `berkowitz_eigenvals`, `berkowitz_minors`, `berkowitz`, `cofactorMatrix`, `det_bareis`, `det_bareiss`, `det_LU_decomposition`, `minorEntry`, `minorMatrix`, `permuteBkwd`, `permuteFwd` have all be deprecated in favor of pythonic and consolidated names ([#12389](https://github.com/sympy/sympy/issues/12389))
- `has_Field` and `has_Ring` attributes for domains are now deprecated and replaced with `is_Field` and `is_Ring` ([#12719](https://github.com/sympy/sympy/pull/12719)).

# New features

- Tensorflow support in lambdify ([#11439](https://github.com/sympy/sympy/pull/11439))
- Code-generation for C++ enabled by `cxxcode` and the classes `CXX98CodePrinter` & `CXX11CodePrinter`.
- `ccode` now takes a kwarg `standard` (either `c89` or `c99`) and can now print `Min` & `Max`.
- New module `sympy.codegen.cfunctions` with support classes for C99 math functions (`expm1`, `log1p`, `exp2`, `log2`).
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
- matrices now use *smart pivoting* when row reducing.  This means, when looking for a pivot in a column, first `sympy` looks for an entry that can be quickly proved to be non-zero.  If this fails, it tries more sophisticated methods to prove an element is non-zero.  If this fails, it looks for an element that wasn't proved to be zero.  This fixes many row reduction errors, but slows down row reduction for matrices with `symbols` as entries (since they cannot be proved to be non-zero). [#11554](https://github.com/sympy/sympy/pull/11554)
- matrix symbols can (in some cases) now be derived [#11571](https://github.com/sympy/sympy/pull/11571).
- indexed symbols can now be derived, example: `A[i].diff(A[j])` giving `KroneckerDelta(i, j)` ([#11144](https://github.com/sympy/sympy/pull/11144)).