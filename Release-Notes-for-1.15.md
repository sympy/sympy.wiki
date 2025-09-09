These are the release notes for SymPy 1.15.0. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.15.0 has not been released yet.

This version of SymPy has been tested on Python 3.9, 3.10, 3.11, 3.12, 3.13 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are many changes in 1.15.0 (see below).

## Backwards compatibility breaks and deprecations

## Changes

* assumptions
  * `ask` can identify some known transcendental expressions. ([#28017](https://github.com/sympy/sympy/pull/28017) by [@NicoSantamaria](https://github.com/NicoSantamaria), [@prady0t](https://github.com/prady0t), and [@TiloRC](https://github.com/TiloRC))

  * `ask` now returns `None` for queries about algebraic and transcendental expressions with float arguments. ([#28017](https://github.com/sympy/sympy/pull/28017) by [@NicoSantamaria](https://github.com/NicoSantamaria), [@prady0t](https://github.com/prady0t), and [@TiloRC](https://github.com/TiloRC))

* codegen
  * Fixed a bug in the reshape function where the order parameter was incorrectly conditioned on the pad parameter. ([#28081](https://github.com/sympy/sympy/pull/28081) by [@meatulbisht](https://github.com/meatulbisht))

* combinatorics
  * Fix data corruption bug in coset_transversal(). ([#28334](https://github.com/sympy/sympy/pull/28334) by [@rbrijder](https://github.com/rbrijder))

* concrete
  * Added logic for handling summations of rational functions over the interval [-∞, k] ([#27827](https://github.com/sympy/sympy/pull/27827) by [@oscarbenjamin](https://github.com/oscarbenjamin), [@smichr](https://github.com/smichr), and [@t-sibiraj](https://github.com/t-sibiraj))

* core
  * Improved typing of as_coeff_Mul using @overload and Literal, so that calls with rational=True now correctly infer Rational coefficients instead of generic Number. ([#28383](https://github.com/sympy/sympy/pull/28383) by [@merintheres](https://github.com/merintheres))

  * Added `__format__` to the Rational class in core. (#28217). This new functionality would only work on Python versions >= 3.12 ([#28235](https://github.com/sympy/sympy/pull/28235) by [@SujalKumar06](https://github.com/SujalKumar06))

  * Rounding an expression to an int with `int(expr)` uses more robust numeric evaluation to avoid using slower symbolic simplification more often. ([#28307](https://github.com/sympy/sympy/pull/28307) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Merged non-return type annotations from ``microsoft/python-type-stubs`` ([#28267](https://github.com/sympy/sympy/pull/28267) by [@Avasam](https://github.com/Avasam))

  * Extend `as_independent` method to handle subclasses of `Add` or `Mul`, ([#28248](https://github.com/sympy/sympy/pull/28248) by [@JDBetteridge](https://github.com/JDBetteridge) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The hermitian and antihermitian predicates are no longer part of the old assumption system so for example `Symbol('x', hermitian=True)` does not make a symbol with `x.is_hermitian -> True`. The `x.is_hermitian` property is still available on all expressions though and should behave as before. ([#27997](https://github.com/sympy/sympy/pull/27997) by [@mathiscr](https://github.com/mathiscr) and [@TiloRC](https://github.com/TiloRC))

* functions
  * Fixed a bug where `atanh(tanh(x))` was not simplifying for real number inputs. ([#28382](https://github.com/sympy/sympy/pull/28382) by [@cp50](https://github.com/cp50))

  * `atan(zoo)` no longer evaluates to `AccumBounds`. This fixed a bug causing incorrect limit evaluations. ([#28361](https://github.com/sympy/sympy/pull/28361) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed a bug where `erfcinv` is not evaluated numerically when using `evalf` ([#28090](https://github.com/sympy/sympy/pull/28090) by [@APN-Pucky](https://github.com/APN-Pucky))

* geometry
  * Fixed incorrect excenter calculations in `Triangle.excenters` by correcting operator precedence, side length assignments, and adding a reference to the correct formula. Updated docstring example to reflect accurate output. ([#28262](https://github.com/sympy/sympy/pull/28262) by [@AcceleratorHTH](https://github.com/AcceleratorHTH))

* integrals
  * Extend support for products involving special functions. ([#28351](https://github.com/sympy/sympy/pull/28351) by [@salastro](https://github.com/salastro))

  * Add support for products of error functions with logarithms. ([#28350](https://github.com/sympy/sympy/pull/28350) by [@salastro](https://github.com/salastro))

  * Improved manual integrate to handle cases like `exp(a*x)*cos(b*x)/x` and `exp(a*x)*sinh(b*x)/x`, returning results in terms of Ei. ([#28345](https://github.com/sympy/sympy/pull/28345) by [@salastro](https://github.com/salastro))

  * Added support for combinations of error functions and trigonometric/hyperbolic functions. ([#28295](https://github.com/sympy/sympy/pull/28295) by [@salastro](https://github.com/salastro))

  * `manualintegrate`: more support for exponential-error function products. ([#27863](https://github.com/sympy/sympy/pull/27863) by [@salastro](https://github.com/salastro))

  * Some integrals involving `erf(x)` are now handled by manualintegrate. ([#27862](https://github.com/sympy/sympy/pull/27862) by [@salastro](https://github.com/salastro))

  * Added `powsimp_rule` to simplify exponent expressions in manual integration. ([#27839](https://github.com/sympy/sympy/pull/27839) by [@salastro](https://github.com/salastro))

  * A bug in ratint was fixed. Previously integrate would give incorrect results for many integrals of rational functions with coefficients that involve symbols with the real=True assumption. ([#28189](https://github.com/sympy/sympy/pull/28189) by [@oscarbenjamin](https://github.com/oscarbenjamin))

* logic
  - Fixed an issue that `evaluate=False` is not working for `And`, `Or`, `Xor`, `Equivalent`. ([#28062](https://github.com/sympy/sympy/pull/28062) by [@sylee957](https://github.com/sylee957))

  * Fixed a bug in `LRASolver.reset_bounds()` where the `upper_from_neg` flag was not being properly reset. ([#28075](https://github.com/sympy/sympy/pull/28075) by [@meatulbisht](https://github.com/meatulbisht) and [@TiloRC](https://github.com/TiloRC))

* matrices
  * Fixed inverse_GE for noncommutative elements. ([#28294](https://github.com/sympy/sympy/pull/28294) by [@CerebralPaulZ](https://github.com/CerebralPaulZ))

* parsing
  * The parse_latex function now raises a more informative error message when it encounters the unsupported LaTeX cases environment. ([#28257](https://github.com/sympy/sympy/pull/28257) by [@kaxuya](https://github.com/kaxuya))

  - Fixed an issue that `parse_expr` with `evaluate=False` gives syntax error for keyword argument being duplicated. For example: `parse_expr("1 < sin(x) < 2", evaluate=False)`. ([#28197](https://github.com/sympy/sympy/pull/28197) by [@sylee957](https://github.com/sylee957))

  * Allowed the mathematica parser to accept general Unicode variable names ([#28155](https://github.com/sympy/sympy/pull/28155) by [@moble](https://github.com/moble) and [@octomaanav](https://github.com/octomaanav))

  * Added the function `mathematica.named_characters_to_unicode` to convert Mathematica's
    named characters into Unicode equivalents, when possible. ([#28155](https://github.com/sympy/sympy/pull/28155) by [@moble](https://github.com/moble) and [@octomaanav](https://github.com/octomaanav))

  * `mathematica.parse_mathematica` now automatically converts named characters before
    trying to parse. ([#28155](https://github.com/sympy/sympy/pull/28155) by [@moble](https://github.com/moble) and [@octomaanav](https://github.com/octomaanav))

* physics.continuum_mechanics
  * Updated the module to make it user friendly and to avoid passing support symbols to solve_for_reaction_loads() ([#28263](https://github.com/sympy/sympy/pull/28263) by [@saiudayagiri](https://github.com/saiudayagiri))

  * Renamed `deflection()` in the `Column` module to `extension()` to clearly indicate it calculates axial displacement. ([#28304](https://github.com/sympy/sympy/pull/28304) by [@saiudayagiri](https://github.com/saiudayagiri))

  * Added support for manual definition of supports using `apply_load()` and explicit boundary conditions, alongside the existing `apply_support()` method. ([#28305](https://github.com/sympy/sympy/pull/28305) by [@saiudayagiri](https://github.com/saiudayagiri))

  * Fixed incorrect point_cflexure() that can now handle zero or constant over regions and strictly checks the sign change across the points ([#28143](https://github.com/sympy/sympy/pull/28143) by [@saiudayagiri](https://github.com/saiudayagiri))

  * Added basic checks to handle input types better for apply_support(), join functionalities. ([#28194](https://github.com/sympy/sympy/pull/28194) by [@saiudayagiri](https://github.com/saiudayagiri))

  * Added a new `Column` class for modeling axially loaded structural elements, similar in structure to the `Beam` class. ([#28138](https://github.com/sympy/sympy/pull/28138) by [@lfverlaan](https://github.com/lfverlaan) and [@Tom-van-Woudenberg](https://github.com/Tom-van-Woudenberg))

  * Supports applying axial point loads and fixed horizontal supports using singularity functions. ([#28138](https://github.com/sympy/sympy/pull/28138) by [@lfverlaan](https://github.com/lfverlaan) and [@Tom-van-Woudenberg](https://github.com/Tom-van-Woudenberg))

  * Implemented support for distributed axial loads (with optional `end` location) via singularity function expansion. ([#28138](https://github.com/sympy/sympy/pull/28138) by [@lfverlaan](https://github.com/lfverlaan) and [@Tom-van-Woudenberg](https://github.com/Tom-van-Woudenberg))

  * Added functionality to remove previously applied loads (`remove_load`), updating the internal load equation accordingly. ([#28138](https://github.com/sympy/sympy/pull/28138) by [@lfverlaan](https://github.com/lfverlaan) and [@Tom-van-Woudenberg](https://github.com/Tom-van-Woudenberg))

  * Automatically assembles the total axial load equation symbolically using singularity functions. ([#28138](https://github.com/sympy/sympy/pull/28138) by [@lfverlaan](https://github.com/lfverlaan) and [@Tom-van-Woudenberg](https://github.com/Tom-van-Woudenberg))

  * Introduced a solver method (`solve_for_reaction_loads`) to compute unknown reaction forces by applying equilibrium and boundary conditions. ([#28138](https://github.com/sympy/sympy/pull/28138) by [@lfverlaan](https://github.com/lfverlaan) and [@Tom-van-Woudenberg](https://github.com/Tom-van-Woudenberg))

  * Added support for telescope hinges, allowing displacement in the axial direction. ([#28138](https://github.com/sympy/sympy/pull/28138) by [@lfverlaan](https://github.com/lfverlaan) and [@Tom-van-Woudenberg](https://github.com/Tom-van-Woudenberg))

  * Enabled definition and symbolic solution of axial force and deflection functions. ([#28138](https://github.com/sympy/sympy/pull/28138) by [@lfverlaan](https://github.com/lfverlaan) and [@Tom-van-Woudenberg](https://github.com/Tom-van-Woudenberg))

  * Added plotting capabilities for axial force and deflection diagrams, supporting visualization of internal responses along the column. ([#28138](https://github.com/sympy/sympy/pull/28138) by [@lfverlaan](https://github.com/lfverlaan) and [@Tom-van-Woudenberg](https://github.com/Tom-van-Woudenberg))

* physics.control
  * Fixed a bug with `Series.doit()` in state space objects. ([#28336](https://github.com/sympy/sympy/pull/28336) by [@leomanga](https://github.com/leomanga))

  * Added a new class for discrete time transfer functions. ([#28318](https://github.com/sympy/sympy/pull/28318) by [@leomanga](https://github.com/leomanga))

  * Added a general method for creating both discrete-time and continuous-time transfer functions ([#28318](https://github.com/sympy/sympy/pull/28318) by [@leomanga](https://github.com/leomanga))

  * Added observable, controllable decompositions and the `apply_similarity_transform` function to the `StateSpace` class. ([#27986](https://github.com/sympy/sympy/pull/27986) by [@leomanga](https://github.com/leomanga))

  * (Fixed a bug) Fixed the way to compute the observable subspace. ([#27986](https://github.com/sympy/sympy/pull/27986) by [@leomanga](https://github.com/leomanga))

  * Changed the output of the methods `is_observable()` and `is_controllable()` to return `None` in symbolic cases, instead of returning `True`, which was not generally correct. ([#27986](https://github.com/sympy/sympy/pull/27986) by [@leomanga](https://github.com/leomanga))

  * Added the `RouthHurwitz` class to compute the Routh-Hurwitz table. ([#27717](https://github.com/sympy/sympy/pull/27717) by [@leomanga](https://github.com/leomanga))

  * Introduced a function to derive inequalities on symbolic coefficients for analyzing asymptotic stability in `physics.control.TransferFunction` and `physics.control.StateSpace` objects. ([#27717](https://github.com/sympy/sympy/pull/27717) by [@leomanga](https://github.com/leomanga))

  * Introduced a function to retrieve a `physics.control.TransferFunction` in its standard form. ([#27717](https://github.com/sympy/sympy/pull/27717) by [@leomanga](https://github.com/leomanga))

* physics.hydrogen
  * Added the spherical harmonic function Y_lm() to sympy.physics.hydrogen.py ([#28188](https://github.com/sympy/sympy/pull/28188) by [@weisscharlesj](https://github.com/weisscharlesj))

* physics.quantum
  * Fixed a bug in the handling of kinds with tensor products that was causing problems with powers of tensor products. ([#28366](https://github.com/sympy/sympy/pull/28366) by [@ellisonbg](https://github.com/ellisonbg))

  * Simplify tensor product printing for bras and kets ([#28335](https://github.com/sympy/sympy/pull/28335) by [@ellisonbg](https://github.com/ellisonbg))

  * Documented previously omitted modules `pauli`, `boson`, `fermion` ([#28057](https://github.com/sympy/sympy/pull/28057) by [@akhmerov](https://github.com/akhmerov))

  * Defined `is_annihilation` attribute on `pauli.SigmaPlus` and `pauli.SigmaMinus`. ([#28063](https://github.com/sympy/sympy/pull/28063) by [@akhmerov](https://github.com/akhmerov))

* physics.wigner
  * Improve the speed of Clebsch-Gordan coefficients and Wigner symbols. ([#27974](https://github.com/sympy/sympy/pull/27974) by [@0382](https://github.com/0382))

* polys
  * Some polys functions such as `dmp_zero`, `dmp_ground`, `dmp_strip`, and `dup_strip` now take a domain argument. For compatibility this parameter is optional but it may become required in future. ([#28355](https://github.com/sympy/sympy/pull/28355) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A new Power Series module (polys/series) introduces **PowerSeriesRing** for working with univariate power series truncated to finite precision. It provides two ring types: ([#28325](https://github.com/sympy/sympy/pull/28325) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * **PowerSeriesRingRing** for ring domains such as ZZ, and ([#28325](https://github.com/sympy/sympy/pull/28325) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * **PowerSeriesRingField** for field domains such as QQ. 	Current implementation for QQ supports Taylor expansions at `x = 0` for functions such as exp, log, sin, cos, and others with well-defined series of rational coefficients. ([#28325](https://github.com/sympy/sympy/pull/28325) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * A helper function power_series_ring automatically selects the appropriate series ring based on the ground domain. ([#28325](https://github.com/sympy/sympy/pull/28325) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * The internal functions `dup_to_dict`, `dup_to_raw_dict` and `dmp_to_dict` are changed to no longer have a zero parameter that changes how the zero polynomial is handled. Also the domain parameter is now required and is no longer an optional parameter. ([#28291](https://github.com/sympy/sympy/pull/28291) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Type annotations have been added so internal code in the polys module in galoistools. ([#28344](https://github.com/sympy/sympy/pull/28344) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * New method for computing routh hurwitz conditions is added in `Poly`. ([#28265](https://github.com/sympy/sympy/pull/28265) by [@leomanga](https://github.com/leomanga))

  * An abstract RingExtension domain class was added that incorporates polynomial rings and algebraic fields. ([#28319](https://github.com/sympy/sympy/pull/28319) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Type annotations are added for more internal functions in the polys module. ([#28292](https://github.com/sympy/sympy/pull/28292) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Added `dup_series_sqr` to square dense poly to modulo `x**n`. ([#28293](https://github.com/sympy/sympy/pull/28293) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * The `dup_from_dict` function now only accepts a dict with tuple keys rather than a dict that could have int or tuple keys. The `DMP.from_dict` function also now requires tuple keys and a `DMP.from_raw_dict` method is added that allows a function with `int` keys. The `Poly.from_dict` function still accepts both kinds of input. ([#28271](https://github.com/sympy/sympy/pull/28271) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed: rs_cosh(0) now correctly returns 1 instead of 0. ([#28283](https://github.com/sympy/sympy/pull/28283) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * Added `dup_pretty`, a utility function that returns a pretty string representation of a dense univariate polynomial(dup). ([#28272](https://github.com/sympy/sympy/pull/28272) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * The functions `dup_degree`, `dmp_degree`, etc now return `-1` for the zero polynomial rather than `float('-inf')`. Also the `DMP` class methods such as `degree` not return `-1` as well. This ensures that all of these functions have the well-defined return type `int` rather than `int | float`. ([#28250](https://github.com/sympy/sympy/pull/28250) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Added a new `series` module supporting truncated power series ring operation over **ZZ** and **QQ**, with both pure Python and FLINT-based backends. ([#28109](https://github.com/sympy/sympy/pull/28109) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * Type annotations have been added in some internal functions in the polys module. ([#28236](https://github.com/sympy/sympy/pull/28236) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Type annotations have been added to some parts of the domain system. The Domain class is now a generic type Domain[E] where E is the type of the domain elements. Other types like PolyElement that use domains are also generically typed as well now. ([#28177](https://github.com/sympy/sympy/pull/28177) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The roots function was changed (roots_binomial) so that coputing roots of binomials like `x**n - a` factorises the base `a` to avoid introducing radicals when possible. This leads to simpler expressions from roots in some case and from many operations that use roots internally. ([#28189](https://github.com/sympy/sympy/pull/28189) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Added dup_series_reversion, dup_series_compose in `densetools.py`. ([#28208](https://github.com/sympy/sympy/pull/28208) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * Added dup_series_mul, dup_series_pow in `densearith.py`. ([#28208](https://github.com/sympy/sympy/pull/28208) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * Added dup_truncate, dup_from_list, dup_print in `densebasic.py`. ([#28208](https://github.com/sympy/sympy/pull/28208) by [@Jatinbhardwaj-093](https://github.com/Jatinbhardwaj-093))

  * `PolyRing.index` now raises a `ValueError` for nonpositive or out-of-range integer generator indices. Previously, this method accepted negative indices as well, which is not intuitive or useful and is now disallowed. ([#28207](https://github.com/sympy/sympy/pull/28207) by [@aasim-maverick](https://github.com/aasim-maverick))

  * Fixed normalization issue in ANP class where polynomial representations were not properly reduced modulo their modulus ([#28183](https://github.com/sympy/sympy/pull/28183) by [@ForeverHaibara](https://github.com/ForeverHaibara))

  * Fixed a Flint TypeError when working with fmpz_mod_poly rep. ([#28157](https://github.com/sympy/sympy/pull/28157) by [@J08nY](https://github.com/J08nY))

  * Fixed  a bug in DomainMatrix subtraction by implementing __pos__ ([#28099](https://github.com/sympy/sympy/pull/28099) by [@vprayag2005](https://github.com/vprayag2005))

  * Added functions `gcdex_steps`, `_gcdex_steps_domain`, and `_gcdex_steps_polynomial`. `gcdex_steps(p, q)` returns all intermediate steps of the extended euclidean algorithm for the given `p` and `q`. If $p$ and `q` are convertible to polynomials, then `_gcdex_steps_polynomial` is called and if they are not convertible to polynomials (e.g. if `p` and `q` are integers) then the euclidean algorithm is attempted with`_gcdex_steps_domain`. `gcdex_steps` is used internally by `pade_approximants_gcdex`. ([#27671](https://github.com/sympy/sympy/pull/27671) by [@LylePoley](https://github.com/LylePoley) and [@oscarbenjamin](https://github.com/oscarbenjamin))

* printing
  * Fixed handling of assignments from Piecewise expressions in PythonCodePrinter ([#28371](https://github.com/sympy/sympy/pull/28371) by [@ccam80](https://github.com/ccam80))

  * Fix a bug where logarithm's base is not correctly printed in Latex. ([#28238](https://github.com/sympy/sympy/pull/28238) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@sskserk](https://github.com/sskserk))

  * `srepr` no longer sorts the arguments of `Add` and `Mul` and instead displays them in the same order that they appear in the internal representation. The order setting to the printer is now ignored. ([#28253](https://github.com/sympy/sympy/pull/28253) by [@kaxuya](https://github.com/kaxuya))

  * Fixed a bug in `PythonCodePrinter` when printing `Indexed` expressions. ([#28251](https://github.com/sympy/sympy/pull/28251) by [@Teskann](https://github.com/Teskann))

* series
  * Fixed incorrect result for `limit(2**x, x, -oo)` which previously returned `oo` instead of `0`. ([#28148](https://github.com/sympy/sympy/pull/28148) by [@jatingaur18](https://github.com/jatingaur18))

  * Added functions `pade_approximant`, `pade_approximants_gcdex`, and `pade_approximant_gcdex`. `pade_approximant(f, x, x0, m, n)` computes the `[m/n]` pade approximant to the expression `f(x)` around the point `x0`.  `pade_approximant_gcdex` does the same for polynomials and `pade_approximants_gcdex` computes all pade approximants to a certain order for a given polynomial. `pade_approximants_gcdex` is used internally by `pade_approximant_gcdex`, and `pade_approximant_gcdex` is used internally by `pade_approximant`. ([#27671](https://github.com/sympy/sympy/pull/27671) by [@LylePoley](https://github.com/LylePoley) and [@oscarbenjamin](https://github.com/oscarbenjamin))

* sets
  * The `Set.is_subset` handling routine no longer calls `Set.intersect`. Additional direct handlers have been added for `is_subset` to make this not necessary any more. ([#26872](https://github.com/sympy/sympy/pull/26872) by [@oscarbenjamin](https://github.com/oscarbenjamin))

* simplify
  * Fixed nc_simplify() incorrectly simplifying expressions involving powers of adjoint(). ([#28137](https://github.com/sympy/sympy/pull/28137) by [@rosborn](https://github.com/rosborn))

* solvers
  * Fix simplex method bug causing infinite loops and impossible solutions on some infeasible LPs. ([#28105](https://github.com/sympy/sympy/pull/28105) by [@TiloRC](https://github.com/TiloRC))

  * Fix bug where `lpmax`/`lpmin` sometimes returned solutions with native Python `int` 0 instead of `S.Zero`. ([#28105](https://github.com/sympy/sympy/pull/28105) by [@TiloRC](https://github.com/TiloRC))

* tensor
  * Fix incorrect index permutation in tensor contraction with metric ([#28240](https://github.com/sympy/sympy/pull/28240) by [@arkadiusz-trawinski](https://github.com/arkadiusz-trawinski))

* utilities
  * A bug in lambdify for the torch backend was fixed. Previously incorrect code was generated for the Max and Min functions. ([#28079](https://github.com/sympy/sympy/pull/28079) by [@eliegoudout](https://github.com/eliegoudout))

* other
  - The "show source" link at the top of the documentation now links to GitHub. ([#28288](https://github.com/sympy/sympy/pull/28288) by [@asmeurer](https://github.com/asmeurer))

## Authors
