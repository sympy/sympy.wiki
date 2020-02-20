These are the release notes for SymPy 1.5. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.5 was released on 13th December 2019.

This version of SymPy has been tested on Python 2.7, 3.5, 3.6, 3.7, 3.8 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

**Important: SymPy 1.5 will be the last version of SymPy to support Python 2** (with the exception of a possible 1.5.1 release if it is required). Python 2 itself is no longer supported by the core Python developers as of January 1, 2020. If you are still using Python 2, we recommend switching to Python 3. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy).

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are many changes in 1.5 (see below). Some of the highlights are

**Please feel free to manually add any major changes for this release here, in
addition to the automatic change listed below.**

## Backwards compatibility breaks and deprecations

**Please manually add any backwards compatibility breaks or
[deprecations](https://github.com/sympy/sympy/wiki/Deprecating-policy) here,
in addition to the automatic listing below.**

* Deprecate `is_EmptySet` in favor of `is_empty` [#16946](https://github.com/sympy/sympy/issues/16946).

* Lambda now requires a tuple rather than a list for the signature argument (non-tuple iterables are deprecated) ([#17474](https://github.com/sympy/sympy/pull/17474) by [@oscarbenjamin](https://github.com/oscarbenjamin))

* Eq(expr) now raises ValueError. Eq(expr, 0) should be used instead. ([#16567](https://github.com/sympy/sympy/pull/16567) by [@FrackeR011](https://github.com/FrackeR011))

* Refactory of the units module. Scale factors and dimensions are now both global and relative to single unit systems. ([#17766](https://github.com/sympy/sympy/pull/17766) by [@Upabjojr](https://github.com/Upabjojr))

* get_dixon_matrix() now computes only the necessary monomials for the Dixon matrix. ([#17749](https://github.com/sympy/sympy/pull/17749) by [@ctsiagkalis](https://github.com/ctsiagkalis))

* The ProductSet of no sets is no longer the empty set. Instead is the set consisting of the empty tuple. ([#17557](https://github.com/sympy/sympy/pull/17557) by [@oscarbenjamin](https://github.com/oscarbenjamin))

* Deprecated tensorhead() and tensorsymmetry() static methods. ([#17124](https://github.com/sympy/sympy/pull/17124) by [@drybalka](https://github.com/drybalka))

* Rational, irrational, transcendental and algebraic now imply finite in the assumptions system. This means that all symbols declared as rational, integer, odd etc are now automatically assumed finite. ([#16597](https://github.com/sympy/sympy/pull/16597) by [@oscarbenjamin](https://github.com/oscarbenjamin))

* In the (old) assumptions, `complex=True` now implies `finite=True`. Note that the default assumption for Symbol is `complex=None`, which allows for the possibility for it to be infinite. ([#17699](https://github.com/sympy/sympy/pull/17699) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@ShubhamKJha](https://github.com/ShubhamKJha))

* The assumptions system is changed so that only finite numbers can be considered real, positive, negative, nonnegative, nonpositive or nonzero (since nonzero implies real). This means that any symbol declared with e.g. real=True is now automatically considered finite. It also means that infinities can not be considered positive or negative since they are not real (e.g. oo.is_positive is now False). ([#16666](https://github.com/sympy/sympy/pull/16666) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@smichr](https://github.com/smichr))

* New assumptions extended_real, extended_positive etc are added that allow for positive and negative infinity. The equivalent of `Symbol('x', real=True)` in version 1.4 is now `Symbol('x', extended_real=True)`. The equivalent of `Symbol('x', negative=False)` is now `Symbol('x', extended_negative=False)` although it is usually better to use `Symbol('x', nonnegative=True)` (which implies both real=True and finite=True as well). Code that previously checked `if x.is_positive` should now be written as `if x.is_extended_positive` if it is intended that infinities should be allowed. ([#16666](https://github.com/sympy/sympy/pull/16666) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@smichr](https://github.com/smichr))

* Numbers still compare the same as they do in Python (`Float(1) == 1`) except when they appear in an Expression, e.g. `x**2.0 != x**2` ([#16924](https://github.com/sympy/sympy/pull/16924) by [@smichr](https://github.com/smichr))

## Changes

* abc
  * document the `_clash` variables in the sympy.abc docstring ([#17548](https://github.com/sympy/sympy/pull/17548) by [@asmeurer](https://github.com/asmeurer))

* algebras
  * Corrected documentation for Quaternion.rotate_point(). ([#17691](https://github.com/sympy/sympy/pull/17691) by [@supreet11agrawal](https://github.com/supreet11agrawal))

  * Implement division for quaternions and more flexible operations with other expressions. ([#17554](https://github.com/sympy/sympy/pull/17554) by [@maxencemayrand](https://github.com/maxencemayrand))

  * Fix a bug where multiplication of a complex number by a quaternion is performed in the wrong order. ([#17551](https://github.com/sympy/sympy/pull/17551) by [@maxencemayrand](https://github.com/maxencemayrand))

* assumptions
  - `refine` supports `sign` function. ([#17696](https://github.com/sympy/sympy/pull/17696) by [@kmm555](https://github.com/kmm555) and [@sylee957](https://github.com/sylee957))

  - Fixed `refine(re(x), Q.imaginary(x))` giving python zero instead of sympy zero. ([#17700](https://github.com/sympy/sympy/pull/17700) by [@sylee957](https://github.com/sylee957))

  - Fixed `refine(im(x), Q.real(x))` giving python zero instead of sympy zero. ([#17700](https://github.com/sympy/sympy/pull/17700) by [@sylee957](https://github.com/sylee957))

  * Improved the code in sathandlers to speed up satask. ([#17379](https://github.com/sympy/sympy/pull/17379) by [@ShubhamKJha](https://github.com/ShubhamKJha))

  * Queries for properties of matrices have been fixed, like. `Q.hermitian`, etc. ([#17336](https://github.com/sympy/sympy/pull/17336) by [@czgdp1807](https://github.com/czgdp1807))

  * Performance of ask and satask is now improved. ([#17144](https://github.com/sympy/sympy/pull/17144) by [@rlamy](https://github.com/rlamy) and [@ShubhamKJha](https://github.com/ShubhamKJha))

  * Implemented new `cnf.py` to handle logical computations using low-level Python built-ins. ([#17144](https://github.com/sympy/sympy/pull/17144) by [@rlamy](https://github.com/rlamy) and [@ShubhamKJha](https://github.com/ShubhamKJha))

  *  add refine_re() ,  refine_im() ([#17019](https://github.com/sympy/sympy/pull/17019) by [@vighneshq](https://github.com/vighneshq))

  * Rational, irrational, transcendental and algebraic now imply finite in the assumptions system. This means that all symbols declared as rational, integer, odd etc are now automatically assumed finite. ([#16597](https://github.com/sympy/sympy/pull/16597) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Matrix diagonal assumption now matches the identity matrix and diagonalized vectors. ([#16586](https://github.com/sympy/sympy/pull/16586) by [@Upabjojr](https://github.com/Upabjojr))

* calculus
  * Improved finite difference approximation for non-equidistant discretization steps. ([#17248](https://github.com/sympy/sympy/pull/17248) by [@vezeli](https://github.com/vezeli))

  * Added a function `stationary_points` to find stationary points of an expression in a given domain ([#16473](https://github.com/sympy/sympy/pull/16473) by [@supreet11agrawal](https://github.com/supreet11agrawal))

  * Added functions `minimum` and `maximum` to find minimum and maximum values of an expression in a given domain ([#16473](https://github.com/sympy/sympy/pull/16473) by [@supreet11agrawal](https://github.com/supreet11agrawal))

* codegen
  * Fortran code generation now supports complex variables by default (COMPLEX*16) ([#15885](https://github.com/sympy/sympy/pull/15885) by [@oscargus](https://github.com/oscargus))

  * `create_expand_pow_optimization` is now more robust ([#16654](https://github.com/sympy/sympy/pull/16654) by [@bjodah](https://github.com/bjodah) and [@smichr](https://github.com/smichr))

  * some fixes useful for future usages of matrix derivatives. ([#16586](https://github.com/sympy/sympy/pull/16586) by [@Upabjojr](https://github.com/Upabjojr))

  * support for recognizing diagonalized vectors. ([#16549](https://github.com/sympy/sympy/pull/16549) by [@Upabjojr](https://github.com/Upabjojr))

* combinatorics
  - Defined `Eq` for `Permutation` of same degree. ([#17793](https://github.com/sympy/sympy/pull/17793) by [@sylee957](https://github.com/sylee957))

  - Fixed `PermutationGroup.is_cyclic` giving wrong result for the cyclic groups created with explicitly specified generators. ([#17781](https://github.com/sympy/sympy/pull/17781) by [@sylee957](https://github.com/sylee957))

  - `PermutationGroup.is_cyclic` automatically updates the cache for `is_abelian`. ([#17781](https://github.com/sympy/sympy/pull/17781) by [@sylee957](https://github.com/sylee957))

  - Improved the algorithm of `PermutationGroup.is_cyclic` to detect some trivial cases like the group order of `15`, `35`, etc. ([#17781](https://github.com/sympy/sympy/pull/17781) by [@sylee957](https://github.com/sylee957))

  - Added a new predicate `is_symmetric` to test out if a permutation group is a symmetric group. ([#17677](https://github.com/sympy/sympy/pull/17677) by [@sylee957](https://github.com/sylee957))

  - Added a new predicate `is_alternating` to test out if a permutation group is a alternating group. ([#17677](https://github.com/sympy/sympy/pull/17677) by [@sylee957](https://github.com/sylee957))

  - Fixed `PermutationGroup.is_primitive()` giving an error for a group that is not transitive, instead of giving `False`. ([#17680](https://github.com/sympy/sympy/pull/17680) by [@sylee957](https://github.com/sylee957))

  * Reduce sympy import time by 20% by inlining definitions in polyhedron ([#17662](https://github.com/sympy/sympy/pull/17662) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Extended polycyclic group docstrings ([#17476](https://github.com/sympy/sympy/pull/17476) by [@divyanshu132](https://github.com/divyanshu132))

  * added documentation for polycyclic groups ([#17399](https://github.com/sympy/sympy/pull/17399) by [@divyanshu132](https://github.com/divyanshu132))

  * added methods to compute induced-pcgs and exp vector for pc subgroup ([#17317](https://github.com/sympy/sympy/pull/17317) by [@divyanshu132](https://github.com/divyanshu132))

  - `Permutation` will be an instance of `Atom` instead of `Basic`. ([#17340](https://github.com/sympy/sympy/pull/17340) by [@sylee957](https://github.com/sylee957))

  - Fixed `Permutation` raising error when used as an element of `FiniteSet`. ([#17340](https://github.com/sympy/sympy/pull/17340) by [@sylee957](https://github.com/sylee957))

  * added polycyclic group class and methods ([#16991](https://github.com/sympy/sympy/pull/16991) by [@divyanshu132](https://github.com/divyanshu132))

  *  fix check_homomorphism for elements in relator not in generator ([#16394](https://github.com/sympy/sympy/pull/16394) by [@divyanshu132](https://github.com/divyanshu132))

  * added method for Composition-Series computation ([#16881](https://github.com/sympy/sympy/pull/16881) by [@divyanshu132](https://github.com/divyanshu132))

  - Fixed `Partition` raising error when `set`s or `FiniteSet`s are given as arguments. ([#16887](https://github.com/sympy/sympy/pull/16887) by [@smichr](https://github.com/smichr) and [@sylee957](https://github.com/sylee957))

  * added method for Abelian Invariants computation ([#16670](https://github.com/sympy/sympy/pull/16670) by [@divyanshu132](https://github.com/divyanshu132))

  *  added functions is_cyclic and exponent ([#16522](https://github.com/sympy/sympy/pull/16522) by [@divyanshu132](https://github.com/divyanshu132))

  *  Added function for perfect group in perm_groups.py ([#16375](https://github.com/sympy/sympy/pull/16375) by [@divyanshu132](https://github.com/divyanshu132))

  *  To check solvability omit calculation of derived_series() if Order is odd ([#16413](https://github.com/sympy/sympy/pull/16413) by [@divyanshu132](https://github.com/divyanshu132))

* concrete
  * Better assumptions on `Sum` and `Product`. ([#17414](https://github.com/sympy/sympy/pull/17414) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@oscargus](https://github.com/oscargus))

  * Empty summations leads to zero result. ([#17414](https://github.com/sympy/sympy/pull/17414) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@oscargus](https://github.com/oscargus))

  * Faster evaluation of certain summations and products. ([#17259](https://github.com/sympy/sympy/pull/17259) by [@oscargus](https://github.com/oscargus))

  * Direct summation of `Sum` with matrices supported. ([#17259](https://github.com/sympy/sympy/pull/17259) by [@oscargus](https://github.com/oscargus))

  * Summation and product variables inherit properties from their limits. ([#17259](https://github.com/sympy/sympy/pull/17259) by [@oscargus](https://github.com/oscargus))

  * Fixed issue where non-commutativity was not honored in `Sum.doit()`. ([#17259](https://github.com/sympy/sympy/pull/17259) by [@oscargus](https://github.com/oscargus))

  - Fixed `Sum` casting dense matrix into sparse matrix. ([#17241](https://github.com/sympy/sympy/pull/17241) by [@sylee957](https://github.com/sylee957))

  - `Sum` will cast mutable matrices into immutable variant after computation ([#17241](https://github.com/sympy/sympy/pull/17241) by [@sylee957](https://github.com/sylee957))

  * `Range` can be passed as limit to `Sum` ([#16810](https://github.com/sympy/sympy/pull/16810) by [@czgdp1807](https://github.com/czgdp1807) and [@smichr](https://github.com/smichr))

* core
  * `Catalan` now supports `_eval_rewrite_as_Sum` ([#17821](https://github.com/sympy/sympy/pull/17821) by [@cbm755](https://github.com/cbm755) and [@czgdp1807](https://github.com/czgdp1807))

  * fix sympify(evaluate=False) with undefined functions ([#17816](https://github.com/sympy/sympy/pull/17816) by [@ethankward](https://github.com/ethankward))

  - In the (old) assumptions, `complex=True` now implies `finite=True`. Note that the default assumption for Symbol is `complex=None`, which allows for the possibility for it to be infinite. ([#17699](https://github.com/sympy/sympy/pull/17699) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@ShubhamKJha](https://github.com/ShubhamKJha))

  * Some bugs when running without the cache have been fixed. ([#17704](https://github.com/sympy/sympy/pull/17704) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * test_var is using `exec` instead of calling `var` directly ([#17705](https://github.com/sympy/sympy/pull/17705) by [@sachin-4099](https://github.com/sachin-4099))

  * sympy.core.function.nfloat() now handles ExprCondPair expressions, Boolean expressions and expressions that are subclasses of MatrixBase. ([#17706](https://github.com/sympy/sympy/pull/17706) by [@molysgaard](https://github.com/molysgaard) and [@sylee957](https://github.com/sylee957))

  * Fix `get_integer_part` for the case `expr=S(0)`, `return_ints=True` (should return `0,0` instead of `None, None, None, None`) ([#17682](https://github.com/sympy/sympy/pull/17682) by [@theHamsta](https://github.com/theHamsta))

  - Fixed `Mod(Pow(a, b, evaluate=False), c)` returning non-sympified integer output if `a, b, c` are numeric integers. ([#17637](https://github.com/sympy/sympy/pull/17637) by [@sylee957](https://github.com/sylee957))

  - Extended modular exponentiation computation for nested integer powers, so it can efficiently compute the modulus of a tetration. ([#17637](https://github.com/sympy/sympy/pull/17637) by [@sylee957](https://github.com/sylee957))

  - removed match bug ([#17582](https://github.com/sympy/sympy/pull/17582) by [@RituRajSingh878](https://github.com/RituRajSingh878))

  - Fixed `Eq.canonical` and `Ne.canonical` giving error when there are sets. ([#17574](https://github.com/sympy/sympy/pull/17574) by [@sylee957](https://github.com/sylee957))

  * Fixes TypeError: _xreplace error while differentiating function of function ([#17503](https://github.com/sympy/sympy/pull/17503) by [@sachin-4099](https://github.com/sachin-4099))

  * Improved simplification of relations ([#15905](https://github.com/sympy/sympy/pull/15905) by [@oscargus](https://github.com/oscargus))

  * `is_constant` (correctly) returns `None` for cases where it earlier (incorrectly) returned `True`. ([#17448](https://github.com/sympy/sympy/pull/17448) by [@oscargus](https://github.com/oscargus))

  * Fixed issue when doing `xreplace` on an expression with `Range`. ([#17259](https://github.com/sympy/sympy/pull/17259) by [@oscargus](https://github.com/oscargus))

  * improvements to non-commutative matching ([#17223](https://github.com/sympy/sympy/pull/17223) by [@anpandey](https://github.com/anpandey))

  * More cases of relations with `frac`, `ceiling`, and `floor` leads to automatic evaluation. ([#17271](https://github.com/sympy/sympy/pull/17271) by [@oscargus](https://github.com/oscargus))

  * `frac(zoo)` no longer leads to an error. ([#17271](https://github.com/sympy/sympy/pull/17271) by [@oscargus](https://github.com/oscargus))

  * recusion error involving as_real_imag was removed ([#17253](https://github.com/sympy/sympy/pull/17253) by [@smichr](https://github.com/smichr))

  * negation of expressions has been optimized ([#17253](https://github.com/sympy/sympy/pull/17253) by [@smichr](https://github.com/smichr))

  * `extract_multiplicatively` returns a canonical expression ([#17253](https://github.com/sympy/sympy/pull/17253) by [@smichr](https://github.com/smichr))

  - powers with a base that is an Add that contains any Float coefficients are automatically factored to make the largest coefficient 1. ([#16762](https://github.com/sympy/sympy/pull/16762) by [@smichr](https://github.com/smichr))

  * Fixed a bug in the integer square root function for small inputs. ([#17038](https://github.com/sympy/sympy/pull/17038) by [@mdickinson](https://github.com/mdickinson))

  * improved code in Expr.\__lt\__ and other functions. ([#16956](https://github.com/sympy/sympy/pull/16956) by [@ShubhamKJha](https://github.com/ShubhamKJha))

  * added support for inheriting assumptions from symbols to Function ([#17009](https://github.com/sympy/sympy/pull/17009) by [@bsamseth](https://github.com/bsamseth) and [@smichr](https://github.com/smichr))

  - `sympify` will now convert all dict-types input to Dict ([#16963](https://github.com/sympy/sympy/pull/16963) by [@smichr](https://github.com/smichr))

  - `N` now uses `rational=True` which gives the desired precision when evaluating string expressions, treating floats as exact ([#16963](https://github.com/sympy/sympy/pull/16963) by [@smichr](https://github.com/smichr))

  - numbers still compare the same as they do in Python (`Float(1) == 1`) except when they appear in an Expression, e.g. `x**2.0 != x**2` ([#16924](https://github.com/sympy/sympy/pull/16924) by [@smichr](https://github.com/smichr))

  - bugfix to `disambiguate` was made ([#16924](https://github.com/sympy/sympy/pull/16924) by [@smichr](https://github.com/smichr))

  * The assumptions system is changed so that only finite numbers can be considered real, positive, negative, nonnegative, nonpositive or nonzero (since nonzero implies real). This means that any symbol declared with e.g. real=True is now automatically considered finite. It also means that infinities can not be considered positive or negative since they are not real (e.g. oo.is_positive is now False). ([#16666](https://github.com/sympy/sympy/pull/16666) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@smichr](https://github.com/smichr))

  * New assumptions extended_real, extended_positive etc are added that allow for positive and negative infinity. The equivalent of `Symbol('x', real=True)` in version 1.4 is now `Symbol('x', extended_real=True)`. The equivalent of `Symbol('x', negative=False)` is now `Symbol('x', extended_negative=False)` although it is usually better to use `Symbol('x', nonnegative=True)` (which implies both real=True and finite=True as well). Code that previously checked `if x.is_positive` should now be written as `if x.is_extended_positive` if it is intended that infinities should be allowed. ([#16666](https://github.com/sympy/sympy/pull/16666) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@smichr](https://github.com/smichr))

  * A number of corner cases in assumptions (e.g. for Pow.is_zero, Mul.is_positive etc) have been fixed to properly take account of the possibility of infinities. ([#16666](https://github.com/sympy/sympy/pull/16666) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@smichr](https://github.com/smichr))

  - `Mul._combine_inverse` acts when either lhs or rhs are a Mul or Pow and will keep any I
    from combining with powers of -1 ([#16891](https://github.com/sympy/sympy/pull/16891) by [@ritesh99rakesh](https://github.com/ritesh99rakesh) and [@smichr](https://github.com/smichr))

  - (-oo).as_powers_dict now returns {-1:1, oo:1} ([#16891](https://github.com/sympy/sympy/pull/16891) by [@ritesh99rakesh](https://github.com/ritesh99rakesh) and [@smichr](https://github.com/smichr))

  - Mod(a, b).rewrite(floor) is now defined to give `a - b*floor(a/b)` ([#16864](https://github.com/sympy/sympy/pull/16864) by [@smichr](https://github.com/smichr))

  - comparison of Rational and Floats is more accurate ([#16770](https://github.com/sympy/sympy/pull/16770) by [@smichr](https://github.com/smichr))

  - subs involving Float exponents will now retain the float as in `(x**(4.*y)).subs(x**(2.0*y), z) -> z**2.0` instead of `z**2`. ([#16770](https://github.com/sympy/sympy/pull/16770) by [@smichr](https://github.com/smichr))

  - `equals` corrected to not make decisions based on numbers that evaluate without precision; self consistency based on solving for surds and an attempt to find minpoly are now attempted for all numberical expressions ([#16770](https://github.com/sympy/sympy/pull/16770) by [@smichr](https://github.com/smichr))

  - Number can be used to instantiate oo and nan from strings ([#16770](https://github.com/sympy/sympy/pull/16770) by [@smichr](https://github.com/smichr))

  - more stringent checks on the use of underscores in numbers passed as strings to Float are now made ([#16770](https://github.com/sympy/sympy/pull/16770) by [@smichr](https://github.com/smichr))

  - checks for malformed mpf values passed to Float are now made ([#16770](https://github.com/sympy/sympy/pull/16770) by [@smichr](https://github.com/smichr))

  - `1/S(0)` now returns `zoo` ([#16770](https://github.com/sympy/sympy/pull/16770) by [@smichr](https://github.com/smichr))

  - numbers: Integer//d corrected for case when d is not an integer ([#16840](https://github.com/sympy/sympy/pull/16840) by [@smichr](https://github.com/smichr))

  - divmod(a, b) behavior matches Python's when arguments involve oo or nan ([#16840](https://github.com/sympy/sympy/pull/16840) by [@smichr](https://github.com/smichr))

  * Added an `eval_trigsimp` method to relational. ([#16782](https://github.com/sympy/sympy/pull/16782) by [@meganly](https://github.com/meganly))

  * `isinstance` for Python numeric ABCs now works for the basic SymPy number types. ([#16652](https://github.com/sympy/sympy/pull/16652) by [@EasyAsPi23](https://github.com/EasyAsPi23), [@parkereberry1923](https://github.com/parkereberry1923), and [@shivanikohlii](https://github.com/shivanikohlii))

  - replace docstring updated to clarify use of exact flag ([#16785](https://github.com/sympy/sympy/pull/16785) by [@smichr](https://github.com/smichr))

  - nfloat handles containers better ([#16771](https://github.com/sympy/sympy/pull/16771) by [@smichr](https://github.com/smichr))

  * exprtools - factor_terms now factors constants out of Integrals ([#16088](https://github.com/sympy/sympy/pull/16088) by [@RituRajSingh878](https://github.com/RituRajSingh878) and [@smichr](https://github.com/smichr))

  * Rational no longer accepts nan, oo or -oo as input ([#16744](https://github.com/sympy/sympy/pull/16744) by [@smichr](https://github.com/smichr))

  * numbers - Float(oo) now gives oo; inf can be created with float(oo), if needed ([#16727](https://github.com/sympy/sympy/pull/16727) by [@smichr](https://github.com/smichr))

  - round added to compatibility ([#16608](https://github.com/sympy/sympy/pull/16608) by [@smichr](https://github.com/smichr))

  - under Python 3, Number.round == round(Number) ([#16608](https://github.com/sympy/sympy/pull/16608) by [@smichr](https://github.com/smichr))

  - Number.round rounds to even on tie and does so in cases that Python misses, e.g. round(12.345,2) -> 12.35 in Python but 12.34 in SymPy whereas round(4.5) -> 4 in both. ([#16608](https://github.com/sympy/sympy/pull/16608) by [@smichr](https://github.com/smichr))

  - Integer input is now returned as Integer ([#16608](https://github.com/sympy/sympy/pull/16608) by [@smichr](https://github.com/smichr))

  * added new clause `complex  ->   finite | infinite` in `_assume_rules` in assumptions.py. ([#16592](https://github.com/sympy/sympy/pull/16592) by [@ShubhamKJha](https://github.com/ShubhamKJha))

  - Fixed `AssocOp` reversing the order of operands ([#16519](https://github.com/sympy/sympy/pull/16519) by [@smichr](https://github.com/smichr) and [@sylee957](https://github.com/sylee957))

  * sympy.core.exprtools.Factors() now splits each rational factor into a seaprate numerator and denominator ([#16527](https://github.com/sympy/sympy/pull/16527) by [@AnimeshSinha1309](https://github.com/AnimeshSinha1309))

  * removed unused parameter from process_split function ([#16614](https://github.com/sympy/sympy/pull/16614) by [@smellslikekeenspirit](https://github.com/smellslikekeenspirit) and [@smichr](https://github.com/smichr))

  * Eq(expr) now raises ValueError. Eq(expr, 0) should be used instead. ([#16567](https://github.com/sympy/sympy/pull/16567) by [@FrackeR011](https://github.com/FrackeR011))

  * string input to Float with underscores past the decimal and specified precision, e.g. Float('1.234_5', 12), now parsed correctly ([#16437](https://github.com/sympy/sympy/pull/16437) by [@shivanikohlii](https://github.com/shivanikohlii) and [@smichr](https://github.com/smichr))

  * changed mpf(0) in evalf_sum to None ([#16402](https://github.com/sympy/sympy/pull/16402) by [@Naba7](https://github.com/Naba7) and [@smichr](https://github.com/smichr))

* crypto
  * Rail fence cipher has been added to `sympy.crypto.crypto` ([#17617](https://github.com/sympy/sympy/pull/17617) by [@czgdp1807](https://github.com/czgdp1807), [@oscargus](https://github.com/oscargus), [@sylee957](https://github.com/sylee957), and [@yogesh1997](https://github.com/yogesh1997))

  - Extended `rsa_public_key` and `rsa_private_key` to handle any arbitrary multiprime RSA or multipower RSA case. ([#17371](https://github.com/sympy/sympy/pull/17371) by [@hannah-kari](https://github.com/hannah-kari), [@shivanikohlii](https://github.com/shivanikohlii), and [@sylee957](https://github.com/sylee957))

  - Added an optional argument `factors` for `encipher_rsa` and `decipher_rsa`, which allows to use chinese remainder theorem to compute the modulo. ([#17371](https://github.com/sympy/sympy/pull/17371) by [@hannah-kari](https://github.com/hannah-kari), [@shivanikohlii](https://github.com/shivanikohlii), and [@sylee957](https://github.com/sylee957))

  - Added an optional argument `totient` for `rsa_public_key` and `rsa_private_key`, which allows to control the notation of totient to be used. ([#17371](https://github.com/sympy/sympy/pull/17371) by [@hannah-kari](https://github.com/hannah-kari), [@shivanikohlii](https://github.com/shivanikohlii), and [@sylee957](https://github.com/sylee957))

  * Improved documentation. ([#17107](https://github.com/sympy/sympy/pull/17107) by [@oscargus](https://github.com/oscargus))

  - corrected morse encode for 1 in `sympy/crypto/crypto.py` ([#16886](https://github.com/sympy/sympy/pull/16886) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  * added ```rot13``` and ```atbash``` ciphers

    ([#16516](https://github.com/sympy/sympy/pull/16516) by [@znxftw](https://github.com/znxftw))

* external
  * Use `LooseVersion` instead of `StrictVersion` for checking external module dependencies ([#16570](https://github.com/sympy/sympy/pull/16570) by [@mgeier](https://github.com/mgeier))

* functions
  * `sympy.functions.special.bessel.jn` now has `eval` method ([#17849](https://github.com/sympy/sympy/pull/17849) by [@czgdp1807](https://github.com/czgdp1807), [@darknight009](https://github.com/darknight009), and [@gxyd](https://github.com/gxyd))

  * `rewrite(Integral)` has been added to `sympy.functions.special.elliptic_integrals` ([#17806](https://github.com/sympy/sympy/pull/17806) by [@cbm755](https://github.com/cbm755) and [@czgdp1807](https://github.com/czgdp1807))

  * Fixed maximum recursion errors and improved performance for `stirling`. ([#17707](https://github.com/sympy/sympy/pull/17707) by [@sachin-4099](https://github.com/sachin-4099) and [@sylee957](https://github.com/sylee957))

  * made digamma and trigamma into Function subclasses ([#17615](https://github.com/sympy/sympy/pull/17615) by [@arun-y99](https://github.com/arun-y99) and [@sylee957](https://github.com/sylee957))

  * added debug function to capture relevant information. ([#17670](https://github.com/sympy/sympy/pull/17670) by [@kenluck2001](https://github.com/kenluck2001))

  * Fixed conversion of UndefinedFunction to sage ([#13476](https://github.com/sympy/sympy/pull/13476) by [@isuruf](https://github.com/isuruf) and [@rwst](https://github.com/rwst))

  * `hyper` and `appellf1` supports `evaluate` keyword. ([#17510](https://github.com/sympy/sympy/pull/17510) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@oscargus](https://github.com/oscargus))

  * Many functions now use `is_zero` to evaluate which leads to smaller expressions. ([#17510](https://github.com/sympy/sympy/pull/17510) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@oscargus](https://github.com/oscargus))

  * Better `is_zero` check for many functions. ([#17510](https://github.com/sympy/sympy/pull/17510) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@oscargus](https://github.com/oscargus))

  * `beta` evaluates expressions if one of the arguments is `1`. ([#17510](https://github.com/sympy/sympy/pull/17510) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@oscargus](https://github.com/oscargus))

  * `sinc.diff()` now returns a `Piecewise` so it is possible to evaluate at `0`. ([#17539](https://github.com/sympy/sympy/pull/17539) by [@oscargus](https://github.com/oscargus))

  - remove a bug for as_leading_term() for the gamma and factorial functions. ([#17496](https://github.com/sympy/sympy/pull/17496) by [@maurogaravello](https://github.com/maurogaravello))

  * Lambda function signatures are generalised to allow unpacking of tuple arguments. Lambda functions have a new property `signature` to represent the "shape" of the arguments. The `variables` property is now a flattened form of the signature. ([#17474](https://github.com/sympy/sympy/pull/17474) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Lambda now requires a tuple rather than a list for the signature argument (non-tuple iterables are deprecated) ([#17474](https://github.com/sympy/sympy/pull/17474) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - Fixed `H0=Heaviside(0)` making the function to have `Heaviside(0)` as a second argument. ([#16612](https://github.com/sympy/sympy/pull/16612) by [@Sc0rpi0n101](https://github.com/Sc0rpi0n101) and [@sylee957](https://github.com/sylee957))

  - Rewriting `Heaviside` to `sign` will respect the definition of `Heaviside(0)`. Users should manually set `H0=1/2` or substitute the `Heaviside(0)` into a definition to yield previous result. ([#16612](https://github.com/sympy/sympy/pull/16612) by [@Sc0rpi0n101](https://github.com/Sc0rpi0n101) and [@sylee957](https://github.com/sylee957))

  - Rewriting `sign` to `Heaviside` will automatically set `H0=1/2` for `Heaviside` ([#16612](https://github.com/sympy/sympy/pull/16612) by [@Sc0rpi0n101](https://github.com/Sc0rpi0n101) and [@sylee957](https://github.com/sylee957))

  * `atan2(0, x)` is now correct even if `x` is complex. ([#17278](https://github.com/sympy/sympy/pull/17278) by [@oscargus](https://github.com/oscargus))

  * `Piecewise` conditions with `re` or `im` are no longer broken. ([#17278](https://github.com/sympy/sympy/pull/17278) by [@oscargus](https://github.com/oscargus))

  * `Abs` can be rewritten as `conjugate`. ([#17472](https://github.com/sympy/sympy/pull/17472) by [@oscargus](https://github.com/oscargus))

  * Added missing 'return' keyword in sympy.functions.atan2._eval_evalf ([#17469](https://github.com/sympy/sympy/pull/17469) by [@Geektrovert](https://github.com/Geektrovert))

  * Abs(x) for imaginary x can now rewrite as Piecewise. ([#17439](https://github.com/sympy/sympy/pull/17439) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - remove a bug for `as_leading_term()` for exponential functions. ([#17447](https://github.com/sympy/sympy/pull/17447) by [@maurogaravello](https://github.com/maurogaravello))

  * Added Marcum Q-function. ([#17078](https://github.com/sympy/sympy/pull/17078) by [@ethankward](https://github.com/ethankward))

  * atanh(tanh(x)), acosh(cosh(x)) and asinh(sinh(x)) are automatically evaluated ([#17429](https://github.com/sympy/sympy/pull/17429) by [@ethankward](https://github.com/ethankward))

  * floor and ceiling can be evaluated automatically as positive or negative ([#17313](https://github.com/sympy/sympy/pull/17313) by [@ethankward](https://github.com/ethankward))

  * Inequalities with floor and ceiling and integers are automatically simplified ([#17313](https://github.com/sympy/sympy/pull/17313) by [@ethankward](https://github.com/ethankward))

  * Added series expansion for `LambertW`. ([#17390](https://github.com/sympy/sympy/pull/17390) by [@oscargus](https://github.com/oscargus))

  * `Piecewise` with identical conditions bug fixed. ([#17432](https://github.com/sympy/sympy/pull/17432) by [@oscargus](https://github.com/oscargus))

  * Added range assumption for the indices of KroneckerDelta. ([#17433](https://github.com/sympy/sympy/pull/17433) by [@Upabjojr](https://github.com/Upabjojr))

  * exp and log now expand Product and Sum objects. ([#17412](https://github.com/sympy/sympy/pull/17412) by [@Upabjojr](https://github.com/Upabjojr))

  * `beta` can be rewritten as `gamma`. ([#17394](https://github.com/sympy/sympy/pull/17394) by [@oscargus](https://github.com/oscargus))

  * Negative index Laguerre, Legrande, and Chebyshev U polynomials are handled better. ([#17010](https://github.com/sympy/sympy/pull/17010) by [@oscargus](https://github.com/oscargus))

  * Abs will now separate numeric numerator or denominator in a fraction so Abs(2/x) -> 2/Abs(x) ([#17307](https://github.com/sympy/sympy/pull/17307) by [@oscargus](https://github.com/oscargus) and [@smichr](https://github.com/smichr))

  * Added automatic evaluation for `log(exp())`. ([#17301](https://github.com/sympy/sympy/pull/17301) by [@gschintgen](https://github.com/gschintgen))

  * log() now recognizes algebraic values having a complex argument of `I*n*pi/3`, `I*n*pi/4`, `I*n*pi/5`,  `I*n*pi/6`, `I*n*pi/8`, `I*n*pi/10` or `I*n*pi/12` ([#17201](https://github.com/sympy/sympy/pull/17201) by [@gschintgen](https://github.com/gschintgen) and [@smichr](https://github.com/smichr))

  * KroneckerDelta can be rewritten as Piecewise. ([#17215](https://github.com/sympy/sympy/pull/17215) by [@ethankward](https://github.com/ethankward))

  * Piecewise can be rewritten as KroneckerDelta ([#17215](https://github.com/sympy/sympy/pull/17215) by [@ethankward](https://github.com/ethankward))

  * `exp()` now reduces its argument mod `2*pi*I`. ([#17251](https://github.com/sympy/sympy/pull/17251) by [@gschintgen](https://github.com/gschintgen))

  * Improve presentation of some tan, cot values for n * pi/5, n * pi/8, n * pi/10. ([#17196](https://github.com/sympy/sympy/pull/17196) by [@gschintgen](https://github.com/gschintgen))

  * Make asec, acsc recognize exact values resulting in a rational multiple of pi. ([#17196](https://github.com/sympy/sympy/pull/17196) by [@gschintgen](https://github.com/gschintgen))

  * Make asin, acos, atan, acot recognize some additional exact values. ([#17196](https://github.com/sympy/sympy/pull/17196) by [@gschintgen](https://github.com/gschintgen))

  * RisingFactorial(x, k) where k is a noninteger, x is a negative integer automatically evaluates to 0. ([#17173](https://github.com/sympy/sympy/pull/17173) by [@ethankward](https://github.com/ethankward))

  * Changed Piecewise.doit() to avoid recursively evaluating itself. ([#17188](https://github.com/sympy/sympy/pull/17188) by [@Pristine-Cat](https://github.com/Pristine-Cat) and [@smichr](https://github.com/smichr))

  * `acos` with purely imaginary input is automatically rewritten to `asin`. ([#17154](https://github.com/sympy/sympy/pull/17154) by [@oscargus](https://github.com/oscargus))

  - Added `multigamma` function in `sympy/functions/special/gamma_functions.py` ([#16843](https://github.com/sympy/sympy/pull/16843) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  - log bug fixed which generated zoo when a Rational arg contained a power of the Integer base ([#17150](https://github.com/sympy/sympy/pull/17150) by [@smichr](https://github.com/smichr) and [@sympy](https://github.com/sympy))

  * acsc(0) is automatically evaluated ([#17147](https://github.com/sympy/sympy/pull/17147) by [@ethankward](https://github.com/ethankward))

  * `Contains` allowed in `Piecewise` ([#17115](https://github.com/sympy/sympy/pull/17115) by [@czgdp1807](https://github.com/czgdp1807) and [@smichr](https://github.com/smichr))

  * Fixed issue with `as_real_imag()` for Fresnel integrals. ([#16996](https://github.com/sympy/sympy/pull/16996) by [@oscargus](https://github.com/oscargus))

  * Added case for direct evaluation of Gegenbauer polynomials. ([#16996](https://github.com/sympy/sympy/pull/16996) by [@oscargus](https://github.com/oscargus))

  * Associated Laguerre polynomials can now be rewritten as (explicit) polynomials. ([#16996](https://github.com/sympy/sympy/pull/16996) by [@oscargus](https://github.com/oscargus))

  * Corrected error handling of Fibonacci polynomials. ([#17012](https://github.com/sympy/sympy/pull/17012) by [@oscargus](https://github.com/oscargus))

  * log(-oo) now returns complex `oo + I*pi` ([#16745](https://github.com/sympy/sympy/pull/16745) by [@smichr](https://github.com/smichr))

  *  nT function should provide faster partition counting for integers ([#16459](https://github.com/sympy/sympy/pull/16459) by [@abhinav28071999](https://github.com/abhinav28071999) and [@smichr](https://github.com/smichr))

  * nT always returns Integer for integer input ([#16459](https://github.com/sympy/sympy/pull/16459) by [@abhinav28071999](https://github.com/abhinav28071999) and [@smichr](https://github.com/smichr))

  * fixed a bug with eval_rewrite_as_atan ([#16385](https://github.com/sympy/sympy/pull/16385) by [@OrestisVaggelis](https://github.com/OrestisVaggelis) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * special: fix _add_bsplines ([#16359](https://github.com/sympy/sympy/pull/16359) by [@Corwinpro](https://github.com/Corwinpro))

* geometry
  * wrote excenters method to Polygon class. ([#13363](https://github.com/sympy/sympy/pull/13363) by [@czgdp1807](https://github.com/czgdp1807) and [@Newman101](https://github.com/Newman101))

  * Multiplying a factor by point's coordinates has been implemented. ([#17655](https://github.com/sympy/sympy/pull/17655) by [@drnextgis](https://github.com/drnextgis))

  - added methods in the polygon class to calculate section modulus, polar second moment of area and first moment of area of a two-dimensional polygon ([#17153](https://github.com/sympy/sympy/pull/17153) by [@ishanaj](https://github.com/ishanaj))

  - added methods in the ellipse class to calculate section modulus and polar second moment of area of a two-dimensional ellipse ([#17153](https://github.com/sympy/sympy/pull/17153) by [@ishanaj](https://github.com/ishanaj))

  - Added a method `cut_section()` for the Polygon class which returns a segment of the polygon that lies above the given intersecting line. ([#17001](https://github.com/sympy/sympy/pull/17001) by [@ishanaj](https://github.com/ishanaj))

  * Fixed a bug with intersection segment and ray. ([#17159](https://github.com/sympy/sympy/pull/17159) by [@Metloff](https://github.com/Metloff))

  - `ellipse.is_tangent` is more careful about deciding if a line that intersects at two points is not tangent -- it is possible to calculate an intersection as two point that are symbolically different but actually represent the same point in which case the line is tangent ([#16770](https://github.com/sympy/sympy/pull/16770) by [@smichr](https://github.com/smichr))

  - `Point.affine_rank` now uses an `iszerofunc` that assumes numbers less than 1e-12 are zero during rank calculation. ([#16770](https://github.com/sympy/sympy/pull/16770) by [@smichr](https://github.com/smichr))

  - Added Director Circle Feature For Ellipse ([#16560](https://github.com/sympy/sympy/pull/16560) by [@iamrajiv](https://github.com/iamrajiv))

  * improved response time of 2D Line/Segement interactions and Segment containment of Point ([#16668](https://github.com/sympy/sympy/pull/16668) by [@smichr](https://github.com/smichr))

  - `Plane.distance` can now return the minimum distance w.r.t to a `Segment` or a `Ray` ([#16637](https://github.com/sympy/sympy/pull/16637) by [@czgdp1807](https://github.com/czgdp1807) and [@sidhantnagpal](https://github.com/sidhantnagpal))

  - Fixed a bug in `Plane.intersection` which was leading to erroneous intersection points ([#16637](https://github.com/sympy/sympy/pull/16637) by [@czgdp1807](https://github.com/czgdp1807) and [@sidhantnagpal](https://github.com/sidhantnagpal))

  * Fix `p_parameter` for Parabolas with symbolic variables ([#16601](https://github.com/sympy/sympy/pull/16601) by [@jsbarbosa](https://github.com/jsbarbosa) and [@sidhantnagpal](https://github.com/sidhantnagpal))

* integrals
  * Added some documentation on the integration internals to the integration documentation in Sphinx. ([#17698](https://github.com/sympy/sympy/pull/17698) by [@asmeurer](https://github.com/asmeurer))

  * Added an improvement to gather more information to enhance debugging functionality of the integration module. ([#17670](https://github.com/sympy/sympy/pull/17670) by [@kenluck2001](https://github.com/kenluck2001))

  * Refactory of RUBI in order to allow generating a decision tree. ([#17614](https://github.com/sympy/sympy/pull/17614) by [@Upabjojr](https://github.com/Upabjojr))

  * Fixed `integrate` bug which raised an error instead of returning an unevaluated Integral ([#17489](https://github.com/sympy/sympy/pull/17489) by [@sachin-4099](https://github.com/sachin-4099))

  * Integrals with abs, conjugate, re, im, DiracDelta, or sign will not use the `heurisch` step by default. ([#17272](https://github.com/sympy/sympy/pull/17272) by [@oscargus](https://github.com/oscargus))

  * added rules in manualintegrate to cover all cases of rational functions with quadratic denominator ([#17359](https://github.com/sympy/sympy/pull/17359) by [@miguelmarco](https://github.com/miguelmarco))

  * Integration with complex constants works better in some cases. ([#17045](https://github.com/sympy/sympy/pull/17045) by [@oscargus](https://github.com/oscargus))

  - assumptions based upon definite integration limits are automatically applied to integration variables ([#17093](https://github.com/sympy/sympy/pull/17093) by [@smichr](https://github.com/smichr))

  * correcting the documentation link to SymPy's Wiki. ([#17101](https://github.com/sympy/sympy/pull/17101) by [@Upabjojr](https://github.com/Upabjojr))

  * Symbolic bounds do not cause errors when doing variable transformations. ([#16947](https://github.com/sympy/sympy/pull/16947) by [@oscargus](https://github.com/oscargus))

  * `rubi.utility_function`, `exp` is renamed to `rubi_exp` in rubi.py file ([#16548](https://github.com/sympy/sympy/pull/16548) by [@Shekharrajak](https://github.com/Shekharrajak) and [@Upabjojr](https://github.com/Upabjojr))

  * fixing connector to MatchPy to new MatchPy version. ([#16472](https://github.com/sympy/sympy/pull/16472) by [@asmeurer](https://github.com/asmeurer) and [@Upabjojr](https://github.com/Upabjojr))

* interactive
  * Guess the best foreground color for LaTeX rendering if  `None` (new default) is given in `init_printing`. ([#17244](https://github.com/sympy/sympy/pull/17244) by [@oscargus](https://github.com/oscargus))

  * `init_printing(use_latex='svg')` renders an svg which can be useful for some shells. ([#17290](https://github.com/sympy/sympy/pull/17290) by [@oscargus](https://github.com/oscargus))

  * The LaTeX output can be scaled by using `scale` in `init_printing`. ([#17277](https://github.com/sympy/sympy/pull/17277) by [@oscargus](https://github.com/oscargus))

* logic
  * And/Or will supress errors if evaluation of other args during subs gives False/True ([#17534](https://github.com/sympy/sympy/pull/17534) by [@smichr](https://github.com/smichr))

  * Added pycosat as an optional dependency to improve performance while solving SAT problems. ([#17440](https://github.com/sympy/sympy/pull/17440) by [@certik](https://github.com/certik), [@debugger22](https://github.com/debugger22), and [@ShubhamKJha](https://github.com/ShubhamKJha))

  * Fixed bug in simplification. ([#17444](https://github.com/sympy/sympy/pull/17444) by [@oscargus](https://github.com/oscargus))

  - `bool_map` detects different between `Xor(*a)` and `~Xor(*a)` when `len(a) > 2` ([#17176](https://github.com/sympy/sympy/pull/17176) by [@smichr](https://github.com/smichr) and [@sympy](https://github.com/sympy))

  * `And` can be rewritten as `Nor`, `Or` as `Nand`, and `Xor` as either `Or`or `And`. ([#16194](https://github.com/sympy/sympy/pull/16194) by [@oscargus](https://github.com/oscargus) and [@shubhamabhang77](https://github.com/shubhamabhang77))

* matrices
  * fix the problem that Matrix.elementary_row_op() could judge whether col/row is within the valid range wrongly. ([#17831](https://github.com/sympy/sympy/pull/17831) by [@Hou-Rui](https://github.com/Hou-Rui))

  - Fixed `Matrix.gauss_jordan_solve` raising `ShapeError` for immutable matrices. ([#17769](https://github.com/sympy/sympy/pull/17769) by [@sylee957](https://github.com/sylee957))

  - Fixed `Add(ZeroMatrix(2, 2), ZeroMatrix(2, 2))` or other similar expressions giving `S.Zero` instead of `ZeroMatrix`. ([#17630](https://github.com/sympy/sympy/pull/17630) by [@sylee957](https://github.com/sylee957))

  - Fixed `Matrix.orthogonalize` and `Matrix.QRdecomposition` giving wrong result for complex vectors because of using dot without conjugation. ([#17589](https://github.com/sympy/sympy/pull/17589) by [@sylee957](https://github.com/sylee957))

  * more fixes to matrix derivatives and related modules. ([#17583](https://github.com/sympy/sympy/pull/17583) by [@Upabjojr](https://github.com/Upabjojr))

  - `HadamardProduct.as_explicit` now supports matrix to matrix power. ([#16508](https://github.com/sympy/sympy/pull/16508) by [@sylee957](https://github.com/sylee957))

  - Added missing doc for `HadamardProduct` and `HadamardPower`. ([#16508](https://github.com/sympy/sympy/pull/16508) by [@sylee957](https://github.com/sylee957))

  - Make it clear in the FunctionMatrix docstring that it works with symbolic shapes ([#17468](https://github.com/sympy/sympy/pull/17468) by [@asmeurer](https://github.com/asmeurer))

  - `ZeroMatrix`, `OneMatrix`, `Identity`, `DFT`, `FuncMatrix` will give `ValueError` when invalid  dimensions (non-integers or negative or non-real) are given. ([#17314](https://github.com/sympy/sympy/pull/17314) by [@sylee957](https://github.com/sylee957))

  - `FuncMatrix` will only accept SymPy `Lambda` or a string form of python `lambda` ([#17314](https://github.com/sympy/sympy/pull/17314) by [@sylee957](https://github.com/sylee957))

  - Added `Matrix.log` for computing matrix logarithm. ([#17221](https://github.com/sympy/sympy/pull/17221) by [@sylee957](https://github.com/sylee957))

  * Fixed a missing import when calculating smith normal form. ([#17436](https://github.com/sympy/sympy/pull/17436) by [@isuruf](https://github.com/isuruf))

  * Fixing problems related to derivation of matrix expressions by scalars. ([#17413](https://github.com/sympy/sympy/pull/17413) by [@Upabjojr](https://github.com/Upabjojr))

  * Fixing bug preventing the simplification of ElementwiseApplyFunc. ([#17417](https://github.com/sympy/sympy/pull/17417) by [@Upabjojr](https://github.com/Upabjojr))

  * added tests for current matmul failure and inoptimal cases ([#17353](https://github.com/sympy/sympy/pull/17353) by [@Pristine-Cat](https://github.com/Pristine-Cat))

  - Fixed `SparseMatrix.diagonal_solve` only solving the first column of the RHS matrix. ([#17254](https://github.com/sympy/sympy/pull/17254) by [@sylee957](https://github.com/sylee957))

  - Fixed `SparseMatrix.upper_triangular_solve` and `SparseMatrix.lower_triangular_solve` only solving the first column of the RHS matrix. ([#17254](https://github.com/sympy/sympy/pull/17254) by [@sylee957](https://github.com/sylee957))

  - Fixed `SparseMatrix.upper_triangular_solve` and `SparseMatrix.lower_triangular_solve`  not working if RHS is an immutable matrix. ([#17254](https://github.com/sympy/sympy/pull/17254) by [@sylee957](https://github.com/sylee957))

  - Transposing `BlockDiagMatrix` will return `BlockDiagMatrix` instead of `BlockMatrix` ([#17297](https://github.com/sympy/sympy/pull/17297) by [@sylee957](https://github.com/sylee957))

  - Fixed `block_collapse` casting `BlockDiagMatrix` to `BlockMatrix` unnecessarily when matrix-scalar multiplication is distributed, inside an `Inverse` or `Transpose` ([#17297](https://github.com/sympy/sympy/pull/17297) by [@sylee957](https://github.com/sylee957))

  - Fixed `block_collapse` giving `AttributeError` with sparse matrices. ([#17296](https://github.com/sympy/sympy/pull/17296) by [@sylee957](https://github.com/sylee957))

  - Fixed symbolic `DotProduct` multiplied with matrices giving error. ([#17275](https://github.com/sympy/sympy/pull/17275) by [@sylee957](https://github.com/sylee957))

  - `DotProduct` is properly considered a scalar. ([#17275](https://github.com/sympy/sympy/pull/17275) by [@sylee957](https://github.com/sylee957))

  * Fixed MatrixArithmetic.__pow__() to handle neg/num cases correctly. ([#17206](https://github.com/sympy/sympy/pull/17206) by [@Pristine-Cat](https://github.com/Pristine-Cat))

  * Added usage of `_matrix_pow_by_jordan_blocks()` in `MatPow.doit()` where aplicable. ([#17179](https://github.com/sympy/sympy/pull/17179) by [@Pristine-Cat](https://github.com/Pristine-Cat))

  - Added properties `is_positive_definite`, `is_positive_semidefinite`, `is_negative_definite`, `is_negative_semidefinite`, `is_indefinite` for testing out definitiveness of matrix ([#16819](https://github.com/sympy/sympy/pull/16819) by [@sylee957](https://github.com/sylee957))

  - Mutable attributes zero and one added to replace hardcoded S.Zero and S.One ([#16898](https://github.com/sympy/sympy/pull/16898) by [@jksuom](https://github.com/jksuom))

  - `Matrix.pinv` will use rank decomposition by default. ([#16305](https://github.com/sympy/sympy/pull/16305) by [@smichr](https://github.com/smichr) and [@sylee957](https://github.com/sylee957))

  - Added `method` option for `Matrix.pinv` ([#16305](https://github.com/sympy/sympy/pull/16305) by [@smichr](https://github.com/smichr) and [@sylee957](https://github.com/sylee957))

  - `MatAdd` and `MatMul` will use `GenericZeroMatrix` and `GenericIdentity` for `identity` ([#16853](https://github.com/sympy/sympy/pull/16853) by [@sylee957](https://github.com/sylee957))

  - Fix `AttributeError` raised while `Transpose` is applied for matrix-scalar multiplication containing symbolic scalar. ([#16812](https://github.com/sympy/sympy/pull/16812) by [@sylee957](https://github.com/sylee957))

  - Improved canonicalization for `HadamardProduct` ([#16685](https://github.com/sympy/sympy/pull/16685) by [@sylee957](https://github.com/sylee957) and [@Upabjojr](https://github.com/Upabjojr))

  - Deleted `rules` from `matrices.expressions.hadamard` ([#16685](https://github.com/sympy/sympy/pull/16685) by [@sylee957](https://github.com/sylee957) and [@Upabjojr](https://github.com/Upabjojr))

  * Allow matrix expressions to be derived by a scalar. ([#16693](https://github.com/sympy/sympy/pull/16693) by [@Upabjojr](https://github.com/Upabjojr))

  * remove duplicated test. ([#16683](https://github.com/sympy/sympy/pull/16683) by [@Upabjojr](https://github.com/Upabjojr))

  * Added LaTeX and Pretty printers for elementwise function applications. ([#16675](https://github.com/sympy/sympy/pull/16675) by [@sylee957](https://github.com/sylee957) and [@Upabjojr](https://github.com/Upabjojr))

  * Introduction of `OneMatrix`, a matrix symbol representing matrices of only 1 entries. ([#16676](https://github.com/sympy/sympy/pull/16676) by [@Upabjojr](https://github.com/Upabjojr))

  * Add support for derivatives of Hadamard products and powers. ([#16673](https://github.com/sympy/sympy/pull/16673) by [@Upabjojr](https://github.com/Upabjojr))

  * added support for derivative of matrix scalar raised to non-integer powers. ([#16659](https://github.com/sympy/sympy/pull/16659) by [@Sc0rpi0n101](https://github.com/Sc0rpi0n101) and [@Upabjojr](https://github.com/Upabjojr))

  * Matrix expressions expressed as summations will now have differently named dummy variables. ([#16647](https://github.com/sympy/sympy/pull/16647) by [@Upabjojr](https://github.com/Upabjojr))

  * use objects in sympy/codegen/array_utils.py for matrix expression derivatives. ([#16630](https://github.com/sympy/sympy/pull/16630) by [@Upabjojr](https://github.com/Upabjojr))

  - `banded` added to sparsetools.py as a helper to create a banded matrices ([#16452](https://github.com/sympy/sympy/pull/16452) by [@smichr](https://github.com/smichr))

  - matrices comprised of blocks that are not size-symmetry are detected in BlockMatrix and can be handled with Matrix ([#16462](https://github.com/sympy/sympy/pull/16462) by [@smichr](https://github.com/smichr))

  - Matrix creation involving matrices expands the matrices unless evaluate is False ([#16462](https://github.com/sympy/sympy/pull/16462) by [@smichr](https://github.com/smichr))

  * improvements to matrix derivatives, some refactory of the matrix derivative algorithm. ([#16544](https://github.com/sympy/sympy/pull/16544) by [@Upabjojr](https://github.com/Upabjojr))

  - Added a keyword `rankcheck` for orthogonalize. ([#16456](https://github.com/sympy/sympy/pull/16456) by [@sylee957](https://github.com/sylee957))

  * Derivatives of elementwise function applications on matrices are now supported. ([#16442](https://github.com/sympy/sympy/pull/16442) by [@Upabjojr](https://github.com/Upabjojr))

  - Matrix.`__mod__` is now defined so `ones(2) % 2 -> ones(2)` ([#16454](https://github.com/sympy/sympy/pull/16454) by [@smichr](https://github.com/smichr))

  - method `diagonal` extracts the kth diagonal like `row` and `col` extract the kth row or column. ([#16454](https://github.com/sympy/sympy/pull/16454) by [@smichr](https://github.com/smichr))

  * added support for Hadamard (i.e. elementwise) power of matrices. ([#16443](https://github.com/sympy/sympy/pull/16443) by [@Upabjojr](https://github.com/Upabjojr))

  - matrix creation detects singleton lists in matrices so Matrix([1, [2]]) now raises an error ([#16341](https://github.com/sympy/sympy/pull/16341) by [@smichr](https://github.com/smichr))

  - diag matrix shape defaults to square if only rows or cols is given ([#16341](https://github.com/sympy/sympy/pull/16341) by [@smichr](https://github.com/smichr))

  - diag unpacking of lists (conversion of single lists to matrices) can be controlled with keyword `unpack`; dense.diag defaults to True while Matrix.diag (common.diag) defaults to False; `Matrix.diag(*[1, 2, 3]) == Matrix.diag([1, 2, 3], unpack=True)`) ([#16341](https://github.com/sympy/sympy/pull/16341) by [@smichr](https://github.com/smichr))

  - diag accepts variable-length rows if keyword `strict` is set to False ([#16341](https://github.com/sympy/sympy/pull/16341) by [@smichr](https://github.com/smichr))

  - SparseMatrix will accept a list of lists with or without size specified ([#16343](https://github.com/sympy/sympy/pull/16343) by [@smichr](https://github.com/smichr))

  - SparseMatrix values in the instantiation dictionary can now be matrices (or lists that are interpreted like matrices but do not need to contain row x col elements, i.e. a list of ragged lists is acceptable) ([#16343](https://github.com/sympy/sympy/pull/16343) by [@smichr](https://github.com/smichr))

  * fixing bug when deriving a single vector. ([#16401](https://github.com/sympy/sympy/pull/16401) by [@Upabjojr](https://github.com/Upabjojr))

  * fixing bug with derivative in case of scalar multiplying trace. ([#16397](https://github.com/sympy/sympy/pull/16397) by [@Upabjojr](https://github.com/Upabjojr))

  * additions to derivatives of expressions to handle the derivative of the trace of a matrix. ([#15723](https://github.com/sympy/sympy/pull/15723) by [@Upabjojr](https://github.com/Upabjojr))

* ntheory
  * Fixed a bug in factorint() causing wrong answers for certain integers. ([#17720](https://github.com/sympy/sympy/pull/17720) by [@PengningChao](https://github.com/PengningChao))

  - clarify `perfect_power` behavior in docstring and make it strict when candidates are given: return False if exponent of power not in candidates ([#17095](https://github.com/sympy/sympy/pull/17095) by [@smichr](https://github.com/smichr))

  - `continued_fraction` now imports as a function instead of a module; the new function is a high-level interface to `continued_fraction_periodic` that allows the input of valid expressions like `(2 - 3*sqrt(5))/7 -> [-1, 3, [18, 2, 1, 1, 4, 10, 4, 1, 1, 2]]` ([#16923](https://github.com/sympy/sympy/pull/16923) by [@smichr](https://github.com/smichr))

  - `continued_fraction_periodic` no longer returns continued fractions with more than negative number ([#16923](https://github.com/sympy/sympy/pull/16923) by [@smichr](https://github.com/smichr))

* parsing
  * Added a new Parser to parse C source code. ([#16974](https://github.com/sympy/sympy/pull/16974) by [@Sc0rpi0n101](https://github.com/Sc0rpi0n101))

  * Added a new Parser for parsing Fortran source code ([#17356](https://github.com/sympy/sympy/pull/17356) by [@Sc0rpi0n101](https://github.com/Sc0rpi0n101))

  * Added SymPyExpression to handle parsed SymPy expressions ([#17356](https://github.com/sympy/sympy/pull/17356) by [@Sc0rpi0n101](https://github.com/Sc0rpi0n101))

  - Fixed `parse_expr` not correctly parsing numeric strings to numbers if `split_symbols` is configured in  `transformations` ([#16632](https://github.com/sympy/sympy/pull/16632) by [@smichr](https://github.com/smichr) and [@sylee957](https://github.com/sylee957))

  - more user-friendly errors are raised when bad input is given to `parse_expr` ([#16632](https://github.com/sympy/sympy/pull/16632) by [@smichr](https://github.com/smichr) and [@sylee957](https://github.com/sylee957))

  - `split_symbols` transformation will recognize multi-digit integers ([#16632](https://github.com/sympy/sympy/pull/16632) by [@smichr](https://github.com/smichr) and [@sylee957](https://github.com/sylee957))

* physics.continuum_mechanics
  - a new method `draw()` has been added in the beam module which gives functionality to draw the beam diagrams using matplotlib ([#17345](https://github.com/sympy/sympy/pull/17345) by [@ishanaj](https://github.com/ishanaj))

  - Beam class now accepts Geometry object representing the shape of the cross-section ([#17055](https://github.com/sympy/sympy/pull/17055) by [@ishanaj](https://github.com/ishanaj))

  * added a new function polar_moment() ([#16439](https://github.com/sympy/sympy/pull/16439) by [@arooshiverma](https://github.com/arooshiverma) and [@oscargus](https://github.com/oscargus))

  - `plot_loading_results()` now uses sympy's `PlotGrid` class to obtain subplots related to the beam. ([#16636](https://github.com/sympy/sympy/pull/16636) by [@ishanaj](https://github.com/ishanaj))

  * Added plots examples in beam.py ([#16457](https://github.com/sympy/sympy/pull/16457) by [@LilJohny](https://github.com/LilJohny))

* physics.mechanics
  * `parallel_axis` method has been added to `Particle` and `RigidBody`. ([#17783](https://github.com/sympy/sympy/pull/17783) by [@czgdp1807](https://github.com/czgdp1807) and [@moorepants](https://github.com/moorepants))

  * fix typo in physics documentation code snippet ([#17320](https://github.com/sympy/sympy/pull/17320) by [@JosephRedfern](https://github.com/JosephRedfern))

  * Replaces qdots with generalized speeds in force-list ([#16700](https://github.com/sympy/sympy/pull/16700) by [@VirtualAcoustics](https://github.com/VirtualAcoustics))

* physics.optics
  * added module `polarization`. ([#17818](https://github.com/sympy/sympy/pull/17818) by [@oscarlazoarjona](https://github.com/oscarlazoarjona))

  * modified two functions in `physics.optics.utils`, namely: `refraction_angle()` and `deviation()` so they now also accept an angle of incidence. This is useful if the user wants to work the angles instead of inputting ray-like objects. ([#16512](https://github.com/sympy/sympy/pull/16512) by [@Trave11er](https://github.com/Trave11er))

* physics.quantum
  * Pow expressions handled in Commutator expansion ([#16423](https://github.com/sympy/sympy/pull/16423) by [@versusvoid](https://github.com/versusvoid))

* physics.secondquant
  * Added `FockStateFermionBra` and `FockStateFermionKet` to `sympy.physics.secondquant.__all__`. ([#17698](https://github.com/sympy/sympy/pull/17698) by [@asmeurer](https://github.com/asmeurer))

  * Fixed bug in `NO.get_subNO`. ([#17475](https://github.com/sympy/sympy/pull/17475) by [@oscargus](https://github.com/oscargus))

* physics.units
  * Added Gaussian CGS units to the Units module. ([#17842](https://github.com/sympy/sympy/pull/17842) by [@Upabjojr](https://github.com/Upabjojr))

  * Refactory of the units module. Scale factors and dimensions are now both global and relative to single unit systems. ([#17766](https://github.com/sympy/sympy/pull/17766) by [@Upabjojr](https://github.com/Upabjojr))

  * Updated the values of physical constants (such as Planck's constant) to reflect the current [2018 CODATA values](https://physics.nist.gov/cuu/pdf/wallet_2018.pdf). ([#17273](https://github.com/sympy/sympy/pull/17273) by [@CameronKing](https://github.com/CameronKing))

  * More physical constant are derived from their fundamental definitions. ([#17273](https://github.com/sympy/sympy/pull/17273) by [@CameronKing](https://github.com/CameronKing))

  - gram is the reference unit for scale factors. ([#16650](https://github.com/sympy/sympy/pull/16650) by [@sympy](https://github.com/sympy) and [@Upabjojr](https://github.com/Upabjojr))

* physics.vector
  * fix ReferenceFrame ```_w_diff_dcm``` method ([#16828](https://github.com/sympy/sympy/pull/16828) by [@zhouzq-thu](https://github.com/zhouzq-thu))

* physics.wigner
  * added functions `wigner_d_small` and `wigner_d`. ([#12767](https://github.com/sympy/sympy/pull/12767) by [@czgdp1807](https://github.com/czgdp1807) and [@oscarlazoarjona](https://github.com/oscarlazoarjona))

* plotting
  - Fixed `plot_implicit` for composite boolean regions like `(y > 2) & (y > x)` ([#17711](https://github.com/sympy/sympy/pull/17711) by [@sylee957](https://github.com/sylee957))

  - `textplot` correctly handles the singularities and imaginary values encountered in plot ([#17727](https://github.com/sympy/sympy/pull/17727) by [@sylee957](https://github.com/sylee957))

  - Fixed misaligned x-axes labeling in `textplot` ([#17727](https://github.com/sympy/sympy/pull/17727) by [@sylee957](https://github.com/sylee957))

  -  functionalities of adding markers, annotations, rectangles, filling color in a plot have been added to the matplotlib backend of the plotting module ([#17345](https://github.com/sympy/sympy/pull/17345) by [@ishanaj](https://github.com/ishanaj))

  * Plotting of `Piecewise` with `Eq` or `Ne` works. ([#17460](https://github.com/sympy/sympy/pull/17460) by [@oscargus](https://github.com/oscargus))

  * Plots with fractional exponents and negative base values works again. ([#17409](https://github.com/sympy/sympy/pull/17409) by [@oscargus](https://github.com/oscargus))

  * Fixed `ValueError` raising when using `Plot.show()` with Matplotlib backend. ([#17352](https://github.com/sympy/sympy/pull/17352) by [@oscargus](https://github.com/oscargus))

  * Fixed error for `plot`, `plot3d`, `plot_parametric`, `plot3d_parametric_line`, `plot3d_parametric_surface` when showing empty plot using Matplotlib backend. ([#17352](https://github.com/sympy/sympy/pull/17352) by [@oscargus](https://github.com/oscargus))

  * Fixed issue with x-axis log scale range. ([#16796](https://github.com/sympy/sympy/pull/16796) by [@oscargus](https://github.com/oscargus))

  - plotting module can now create subplots i.e can plot more than one plot in a single figure using `PlotGrid` ([#16276](https://github.com/sympy/sympy/pull/16276) by [@ishanaj](https://github.com/ishanaj))

* polys
  * get_dixon_matrix() now computes only the necessary monomials for the Dixon matrix. ([#17749](https://github.com/sympy/sympy/pull/17749) by [@ctsiagkalis](https://github.com/ctsiagkalis))

  * Poly(domain='RR[x, y]') now works ([#14396](https://github.com/sympy/sympy/pull/14396) by [@3nr1c](https://github.com/3nr1c))

  * The zero roots are added after non-trivial roots have been translated ([#17200](https://github.com/sympy/sympy/pull/17200) by [@aaditkamat](https://github.com/aaditkamat))

  * itermonomials is now a generator. ([#16561](https://github.com/sympy/sympy/pull/16561) by [@ctsiagkalis](https://github.com/ctsiagkalis))

  * itermonomials now accepts (besides the list of variables) either a list of degrees (one degree for each variable) or an integer (same degree for all the variables) for either the `min_degrees` and `max_degrees` parameters. `min_degrees` can also be omitted, in which case it corresponds to a 0 (single int) or a list of 0's. ([#16561](https://github.com/sympy/sympy/pull/16561) by [@ctsiagkalis](https://github.com/ctsiagkalis))

  * corrects `itermonomials` by replacing max with sum ([#16657](https://github.com/sympy/sympy/pull/16657) by [@czgdp1807](https://github.com/czgdp1807))

  - Remove leading term created by rounding error in long division ([#16596](https://github.com/sympy/sympy/pull/16596) by [@jksuom](https://github.com/jksuom))

  - Define is_Exact and get_exact methods for FractionField ([#16596](https://github.com/sympy/sympy/pull/16596) by [@jksuom](https://github.com/jksuom))

* printing
  * Fixed a bug with rational number set latex printing ([#17984](https://github.com/sympy/sympy/pull/17984) by [@jgulian](https://github.com/jgulian))

  * combining accents do no longer count in pretty printing leading to that right hand brackets are not messed up ([#17717](https://github.com/sympy/sympy/pull/17717) by [@czgdp1807](https://github.com/czgdp1807), [@gkorepanov](https://github.com/gkorepanov), and [@oscargus](https://github.com/oscargus))

  - Added constants `S.Exp1`, `S.GoldenRatio`, `S.EulerGamma`, `S.Catalan`, `S.Nan`, `S.Infinity` and `S.NegativeInfinity` for `mpmath` printer. ([#17815](https://github.com/sympy/sympy/pull/17815) by [@sylee957](https://github.com/sylee957))

  - Added constants `S.Exp1`, `S.Pi`, `S.EulerGamma`, `S.Nan`, `S.Infinity` and `S.NegativeInfinity` for `numpy` printer. ([#17815](https://github.com/sympy/sympy/pull/17815) by [@sylee957](https://github.com/sylee957))

  - Added constants `S.GoldenRatio`, `S.Pi` for `scipy` printer. ([#17815](https://github.com/sympy/sympy/pull/17815) by [@sylee957](https://github.com/sylee957))

  - Fixed `scipy` printer printing the wrong constant for `S.Exp1`. ([#17815](https://github.com/sympy/sympy/pull/17815) by [@sylee957](https://github.com/sylee957))

  - Added `tensorflow_version` option for tensorflow code printers. ([#17103](https://github.com/sympy/sympy/pull/17103) by [@czgdp1807](https://github.com/czgdp1807) and [@sylee957](https://github.com/sylee957))

  - Fixed lambdify for tensorflow version >= 2. ([#17103](https://github.com/sympy/sympy/pull/17103) by [@czgdp1807](https://github.com/czgdp1807) and [@sylee957](https://github.com/sylee957))

  * Printing of multivariate ImageSets is fixed. ([#17593](https://github.com/sympy/sympy/pull/17593) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - Fixed `str` to print `Xor` to the python operator `^`. ([#17711](https://github.com/sympy/sympy/pull/17711) by [@sylee957](https://github.com/sylee957))

  * `numexpr` now supports `Piecewise` ([#17673](https://github.com/sympy/sympy/pull/17673) by [@czgdp1807](https://github.com/czgdp1807) and [@louisabraham](https://github.com/louisabraham))

  * `print_gtk` now works with python3. ([#14202](https://github.com/sympy/sympy/pull/14202) by [@oscargus](https://github.com/oscargus) and [@TitanSnow](https://github.com/TitanSnow))

  - Added symbol for printing `ProductSet`. ([#17561](https://github.com/sympy/sympy/pull/17561) by [@sylee957](https://github.com/sylee957))

  - Fixed parenthesis for set operators `Union`, `Intersection`, `SymmetricDifference`, `Complement`, and `ProductSet` for mathml presentation printer. ([#17561](https://github.com/sympy/sympy/pull/17561) by [@sylee957](https://github.com/sylee957))

  * Fixed printing Permutation with srepr ([#17662](https://github.com/sympy/sympy/pull/17662) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * `rust_code` now executes correct method for `MatrixSymbol` elements. ([#17635](https://github.com/sympy/sympy/pull/17635) by [@czgdp1807](https://github.com/czgdp1807))

  * Added a Maple code printer. ([#17266](https://github.com/sympy/sympy/pull/17266) by [@stevenleeS0ht](https://github.com/stevenleeS0ht) and [@sylee957](https://github.com/sylee957))

  - Fixed missing parenthesis for set operators `Union`, `Intersection`, `Complement`, `SymmetricDifference`, `ProductSet` ([#17538](https://github.com/sympy/sympy/pull/17538) by [@sylee957](https://github.com/sylee957))

  - Setting `allow_unknown_functions=True` will not attempt to print in the unsupported form if the rewriting scheme exists. ([#17501](https://github.com/sympy/sympy/pull/17501) by [@sylee957](https://github.com/sylee957))

  - Fixed `pycode(beta(x, y), allow_unknown_functions=True)` printing unsupported function in python `math` module even if the rewriting scheme exists. ([#17501](https://github.com/sympy/sympy/pull/17501) by [@sylee957](https://github.com/sylee957))

  * `str` now gives more copy-paste-friendly code. ([#17295](https://github.com/sympy/sympy/pull/17295) by [@oscargus](https://github.com/oscargus) and [@Upabjojr](https://github.com/Upabjojr))

  * Pretty printing of `HadamardPower`. ([#17295](https://github.com/sympy/sympy/pull/17295) by [@oscargus](https://github.com/oscargus) and [@Upabjojr](https://github.com/Upabjojr))

  * Printer for ElementwiseApplyFunc now uses circle before parenthesis ([#17416](https://github.com/sympy/sympy/pull/17416) by [@Upabjojr](https://github.com/Upabjojr))

  * Add parenthesis before circ in LaTeX printer for Hadamard powers when the precedence of the exponent is lower than the precedence of multiplication. ([#17423](https://github.com/sympy/sympy/pull/17423) by [@Upabjojr](https://github.com/Upabjojr))

  * Added SciPy `lambdify` support for `fresnelc`, `fresnels`, `lowergamma` and `uppergamma`. ([#17394](https://github.com/sympy/sympy/pull/17394) by [@oscargus](https://github.com/oscargus))

  * Added Python code generation support for `beta` (with automatic rewrite to `gamma` if required). ([#17394](https://github.com/sympy/sympy/pull/17394) by [@oscargus](https://github.com/oscargus))

  - Fixed LaTeX printer not printing the second argument of `LambertW`. ([#17398](https://github.com/sympy/sympy/pull/17398) by [@sylee957](https://github.com/sylee957))

  - Fixed Mathematica printer giving error when printing `LambertW` with 2 arguments. ([#17398](https://github.com/sympy/sympy/pull/17398) by [@sylee957](https://github.com/sylee957))

  * Pretty printing of `Sum` and `Product` no longer depends on variable assumptions. ([#17386](https://github.com/sympy/sympy/pull/17386) by [@oscargus](https://github.com/oscargus))

  - Added flag `assumptions` to control verbosity for `print_tree` ([#17361](https://github.com/sympy/sympy/pull/17361) by [@sylee957](https://github.com/sylee957))

  * Added MathML content printing of `Piecewise`. ([#17294](https://github.com/sympy/sympy/pull/17294) by [@gbernardino](https://github.com/gbernardino) and [@oscargus](https://github.com/oscargus))

  * LaTeX printing of non-trivial derivative counts fixed. ([#17298](https://github.com/sympy/sympy/pull/17298) by [@oscargus](https://github.com/oscargus))

  - Mathematica code printer will put an additional parenthesis to the printed result of `TribonacciConstant` to fix the precedence control. ([#17291](https://github.com/sympy/sympy/pull/17291) by [@sylee957](https://github.com/sylee957))

  * Added LaTeX printing for `frac`. ([#17271](https://github.com/sympy/sympy/pull/17271) by [@oscargus](https://github.com/oscargus))

  * Fixed LaTeX printing of `Derivative`when the derivation variable has a superscript. ([#17288](https://github.com/sympy/sympy/pull/17288) by [@oscargus](https://github.com/oscargus))

  * Added LaTeX, pretty and MathML presentation printing of `stieltjes` and Mathieu functions. ([#17074](https://github.com/sympy/sympy/pull/17074) by [@oscargus](https://github.com/oscargus))

  * Improved printing of integer polynomials (`bell(n, x)` etc) for pretty and MathML presentation printers. ([#17074](https://github.com/sympy/sympy/pull/17074) by [@oscargus](https://github.com/oscargus))

  * Added MathML presentation printing of `euler`. ([#17074](https://github.com/sympy/sympy/pull/17074) by [@oscargus](https://github.com/oscargus))

  * NumPy printer now handles identity matrices ([#17022](https://github.com/sympy/sympy/pull/17022) by [@anpandey](https://github.com/anpandey))

  - added relational operator printing for various languages ([#17239](https://github.com/sympy/sympy/pull/17239) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  * Added support for a number of functions and constants to the MathML content printer. ([#17194](https://github.com/sympy/sympy/pull/17194) by [@oscargus](https://github.com/oscargus))

  * `erf2` and `Li` are printed using `erf`and `li`, respectively, if the latter is supported, but not the former for all code printers. ([#17080](https://github.com/sympy/sympy/pull/17080) by [@oscargus](https://github.com/oscargus))

  * Better `LambertW` printing for LaTeX, pretty, and MathML presentation. ([#17080](https://github.com/sympy/sympy/pull/17080) by [@oscargus](https://github.com/oscargus))

  * Mathematica printing for many special functions added. ([#17080](https://github.com/sympy/sympy/pull/17080) by [@oscargus](https://github.com/oscargus))

  * Some functions added to Octave printer. ([#17080](https://github.com/sympy/sympy/pull/17080) by [@oscargus](https://github.com/oscargus))

  * Some functions added to pretty printer. ([#17080](https://github.com/sympy/sympy/pull/17080) by [@oscargus](https://github.com/oscargus))

  * New option decimal_separator added to LaTeX printer which applies to floats and also affects lists, tuples, and sets. ([#16711](https://github.com/sympy/sympy/pull/16711) by [@rimibis](https://github.com/rimibis) and [@rimibiswas](https://github.com/rimibiswas))

  * Added a new argument for latex in latex.py for decimal separator and list, set, and tuple element separator ([#16711](https://github.com/sympy/sympy/pull/16711) by [@rimibis](https://github.com/rimibis) and [@rimibiswas](https://github.com/rimibiswas))

  * print_float in latex.py now has a check to determine what type of decimal separator to print out ([#16711](https://github.com/sympy/sympy/pull/16711) by [@rimibis](https://github.com/rimibis) and [@rimibiswas](https://github.com/rimibiswas))

  * _print in printer.py now has a check to determine what type of decimal separator to print out ([#16711](https://github.com/sympy/sympy/pull/16711) by [@rimibis](https://github.com/rimibis) and [@rimibiswas](https://github.com/rimibiswas))

  * Add support for optimizations to numpy printer. ([#17041](https://github.com/sympy/sympy/pull/17041) by [@anpandey](https://github.com/anpandey))

  * The numpy and octave printers print matrix expressions like `A**-1*x` using a `solve`. ([#17041](https://github.com/sympy/sympy/pull/17041) by [@anpandey](https://github.com/anpandey))

  - Added an option `standard` for python code printers to print rational numbers or print statement with python2 semantics. (May be removed after dropping python 2 compatibility) ([#16901](https://github.com/sympy/sympy/pull/16901) by [@sylee957](https://github.com/sylee957))

  - `MpmathPrinter` will print rational numbers like `mpf(1)/mpf(2)` ([#16901](https://github.com/sympy/sympy/pull/16901) by [@sylee957](https://github.com/sylee957))

  - python code printer will print `sqrt` as `math.sqrt` ([#16901](https://github.com/sympy/sympy/pull/16901) by [@sylee957](https://github.com/sylee957))

  - `NumPyPrinter` will print negative integer powers as negative floating point powers, like `x**(-1.0)` which had caused `ValueError`. And may also resolve some relevant issues in `lambdify` ([#16901](https://github.com/sympy/sympy/pull/16901) by [@sylee957](https://github.com/sylee957))

  * Added MathML presentation printing of some constants and spaces. ([#17075](https://github.com/sympy/sympy/pull/17075) by [@oscargus](https://github.com/oscargus))

  * Added MathML presentation printing of `Contains` and `Dagger`. ([#17075](https://github.com/sympy/sympy/pull/17075) by [@oscargus](https://github.com/oscargus))

  * Mathematica printing of special polynomials. ([#17023](https://github.com/sympy/sympy/pull/17023) by [@oscargus](https://github.com/oscargus))

  * Mathematica printing of missing trigonometric functions. ([#17023](https://github.com/sympy/sympy/pull/17023) by [@oscargus](https://github.com/oscargus))

  * Corrected LaTeX printing of Bell, Bernoulli, Fibonacci, and Tribonacci polynomials. ([#17012](https://github.com/sympy/sympy/pull/17012) by [@oscargus](https://github.com/oscargus))

  * fixed bug of display of parentheses in `mathml` ([#16985](https://github.com/sympy/sympy/pull/16985) by [@pekochun](https://github.com/pekochun))

  * Mathematica printing support for numerous functions related to special integrals and factorials added. ([#16921](https://github.com/sympy/sympy/pull/16921) by [@oscargus](https://github.com/oscargus))

  * Added printing of OneMatrix to latex, str, pretty, and MathML presentation printers. ([#16906](https://github.com/sympy/sympy/pull/16906) by [@oscargus](https://github.com/oscargus) and [@smichr](https://github.com/smichr))

  - dot should be faster at generating output and now respects commutativity ([#16781](https://github.com/sympy/sympy/pull/16781) by [@Shekharrajak](https://github.com/Shekharrajak), [@smichr](https://github.com/smichr), and [@sylee957](https://github.com/sylee957))

  * Added function to print out Indexed ([#16766](https://github.com/sympy/sympy/pull/16766) by [@kangzhiq](https://github.com/kangzhiq))

  * New function `multiline_latex` which simplifies generating code for long expressions ([#15944](https://github.com/sympy/sympy/pull/15944) by [@oscargus](https://github.com/oscargus))

  * Theano printing now supports complex variables, conjugates and constant functions ([#15885](https://github.com/sympy/sympy/pull/15885) by [@oscargus](https://github.com/oscargus))

  * Added printing of `UniversalSet()` for LaTeX ,pretty, MathML presentation, and str printers. ([#16631](https://github.com/sympy/sympy/pull/16631) by [@oscargus](https://github.com/oscargus))

  * added LaTeX printers for class `OneMatrix`. ([#16692](https://github.com/sympy/sympy/pull/16692) by [@Upabjojr](https://github.com/Upabjojr))

  - Added support for `HadamardPower` in latex printer. ([#16474](https://github.com/sympy/sympy/pull/16474) by [@sylee957](https://github.com/sylee957) and [@Upabjojr](https://github.com/Upabjojr))

  * Fixed alignment of expressions inside sums in pretty printer ([#16503](https://github.com/sympy/sympy/pull/16503) by [@anpandey](https://github.com/anpandey))

  - Add support for `HadamardProduct` in mathml presentation printer. ([#16483](https://github.com/sympy/sympy/pull/16483) by [@sylee957](https://github.com/sylee957))

  - pretty printing of BaseScalar and BaseVector matches the latex form with CoordSys as subscript ([#16422](https://github.com/sympy/sympy/pull/16422) by [@kangzhiq](https://github.com/kangzhiq) and [@smichr](https://github.com/smichr))

* series
  * Added `FiniteFormalPowerSeries` class in `sympy.series.formal` ([#17134](https://github.com/sympy/sympy/pull/17134) by [@ArighnaIITG](https://github.com/ArighnaIITG))

  * moved implementation of bidirectional limit from limit() to Limit.doit() ([#17326](https://github.com/sympy/sympy/pull/17326) by [@Pristine-Cat](https://github.com/Pristine-Cat))

  * Implemented `aseries` function in `sympy.core.expr` and `sympy.series.aseries`. ([#17167](https://github.com/sympy/sympy/pull/17167) by [@ArighnaIITG](https://github.com/ArighnaIITG))

  * Implemented composition and inversion operation of two formal power series in `sympy.series.formal` ([#17064](https://github.com/sympy/sympy/pull/17064) by [@ArighnaIITG](https://github.com/ArighnaIITG))

  * Implemented convolution operation of two formal power series in `sympy.series.formal` ([#17017](https://github.com/sympy/sympy/pull/17017) by [@ArighnaIITG](https://github.com/ArighnaIITG))

  * Added support for formal power series with symbolic `x**n` terms in `sympy.series.formal` ([#16869](https://github.com/sympy/sympy/pull/16869) by [@ArighnaIITG](https://github.com/ArighnaIITG))

  * series.py ([#16799](https://github.com/sympy/sympy/pull/16799) by [@Naba7](https://github.com/Naba7), [@oscarbenjamin](https://github.com/oscarbenjamin), and [@smichr](https://github.com/smichr))

  * sympy.fps returns a `Formal Power Series` object for `polynomial` functions. ([#16943](https://github.com/sympy/sympy/pull/16943) by [@ArighnaIITG](https://github.com/ArighnaIITG))

  * Added expand method for SeqFormula ([#16368](https://github.com/sympy/sympy/pull/16368) by [@pragyanmehrotra](https://github.com/pragyanmehrotra))

* sets
  * FiniteSets print explicitly as e.g. `FiniteSet(0, 1)` under `str` and `repr`. ([#17845](https://github.com/sympy/sympy/pull/17845) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * EmptySet (as imported from sympy) is now the singleton instance of the empty set rather than the class. ([#17839](https://github.com/sympy/sympy/pull/17839) by [@isuruf](https://github.com/isuruf), [@Naba7](https://github.com/Naba7), and [@oscarbenjamin](https://github.com/oscarbenjamin))

  - `Set.powerset` will return `PowerSet` instead of `None` for infinite sets. ([#17775](https://github.com/sympy/sympy/pull/17775) by [@sylee957](https://github.com/sylee957))

  * ImageSet can now represent sets of nested tuples and can have base sets that are nested ProductSets without flattening. ([#17593](https://github.com/sympy/sympy/pull/17593) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The definition of ImageSet is now tightened so that in `ImageSet(lamda, S1, S2, ...)` the number of set arguments must match the number of arguments accepted by the lamda function. Also `ImageSet` no longer implicitly combines arguments into a flattened `ProductSet` so `ImageSet(lamda, S1*S2, S3)` is not equivalent to `ImageSet(lamda, S1, S2, S2)`. This means that `ImageSet` is well defined in all cases including when mixing sets of tuples and `ProductSet` as base sets: the set `ImageSet(lamda, S1, S2, ...)` always means that set of `lamda(x1, x2, ...)` where `x1` in `S1`, etc. ([#17593](https://github.com/sympy/sympy/pull/17593) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * ImageSet now has attributes base_sets which returns a list of sets and base_pset which returns a ProductSet of the basesets. In the new tighter definition of `ImageSet` these are more useful than the `base_set` attribute. ([#17593](https://github.com/sympy/sympy/pull/17593) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - Added `PowerSet` for representing symbolic power set. ([#17581](https://github.com/sympy/sympy/pull/17581) by [@sylee957](https://github.com/sylee957))

  - Fixed table-of-contents in the set documentation. ([#17581](https://github.com/sympy/sympy/pull/17581) by [@sylee957](https://github.com/sylee957))

  - Added missing documentation about `SymmetricDifference`, `ConditionSet`. ([#17581](https://github.com/sympy/sympy/pull/17581) by [@sylee957](https://github.com/sylee957))

  * Cleaned up inheritance scheme for ComplexRegion and Complexes. ([#17519](https://github.com/sympy/sympy/pull/17519) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - Implemented iteration methods for `Complement`, `SymmetricDifference`. ([#17584](https://github.com/sympy/sympy/pull/17584) by [@sylee957](https://github.com/sylee957))

  - Fixed `is_iterable` for `Complement` and `SymmetricDifference` to give `True` if the predicate can easily be determined. ([#17584](https://github.com/sympy/sympy/pull/17584) by [@sylee957](https://github.com/sylee957))

  * ProductSet no longer automatically flattens its arguments but provides a flatten() method instead. This also means that the Cartesian product of sets is not associative. ([#17557](https://github.com/sympy/sympy/pull/17557) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The ProductSet of no sets is no longer the empty set. Instead is the set consisting of the empty tuple. ([#17557](https://github.com/sympy/sympy/pull/17557) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Passing an iterable argument to ProductSet is now deprecated. An iterable should be unpacked when passed to ProductSet. ([#17557](https://github.com/sympy/sympy/pull/17557) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed printing of unary ProductSets ([#17557](https://github.com/sympy/sympy/pull/17557) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * ProductSet.as_relational always returns relationals ([#17557](https://github.com/sympy/sympy/pull/17557) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Equalities involving Tuples can now evaluate and some bugs for equalities involving FiniteSets are fixed. ([#17557](https://github.com/sympy/sympy/pull/17557) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - Fixed `as_relational` giving error for `Complement` and `SymmetricDifference` ([#17572](https://github.com/sympy/sympy/pull/17572) by [@sylee957](https://github.com/sylee957))

  * Improved handling of intersections involving FiniteSets. Evaluation will only occur when it is generally valid and the result will always return as an Intersection when not fully evaluated. ([#17526](https://github.com/sympy/sympy/pull/17526) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Set.is_subset now returns True, False or None (previously an Intersection was returned instead of None). ([#17526](https://github.com/sympy/sympy/pull/17526) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * FiniteSet._eval_Eq is fixed so that it doesn't evaluate when not possible due to arbitrary symbols in the elements (e.g. Eq(FiniteSet(x, y), FiniteSet(x))). ([#17526](https://github.com/sympy/sympy/pull/17526) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Range accepts symbolic arguments ([#17512](https://github.com/sympy/sympy/pull/17512) by [@smichr](https://github.com/smichr))

  * an infinite step is allowed for Range ([#17512](https://github.com/sympy/sympy/pull/17512) by [@smichr](https://github.com/smichr))

  * all integers can be represented with `Range(-oo, oo)`; for this Range, the step must be 1 ([#17512](https://github.com/sympy/sympy/pull/17512) by [@smichr](https://github.com/smichr))

  * `Range(range(3))` should now be written `sympify(range(3))` ([#17512](https://github.com/sympy/sympy/pull/17512) by [@smichr](https://github.com/smichr))

  * Intervals starting with oo or ending with -oo return an empty set ([#17490](https://github.com/sympy/sympy/pull/17490) by [@smichr](https://github.com/smichr) and [@Soniyanayak51](https://github.com/Soniyanayak51))

  * Added `is_empty` which returns `True`, `False` or `None` and deprecated `is_EmptySet`. ([#17491](https://github.com/sympy/sympy/pull/17491) by [@gschintgen](https://github.com/gschintgen))

  * `as_relational` has been added to `Range`. ([#17145](https://github.com/sympy/sympy/pull/17145) by [@czgdp1807](https://github.com/czgdp1807))

  - Naturals0.intersect(Range) is handled correctly now ([#16995](https://github.com/sympy/sympy/pull/16995) by [@smichr](https://github.com/smichr) and [@sympy](https://github.com/sympy))

  - processing of arguments of an intersection is more canonical ([#16988](https://github.com/sympy/sympy/pull/16988) by [@smichr](https://github.com/smichr))

  - Rationals added to fancysets ([#16896](https://github.com/sympy/sympy/pull/16896) by [@smichr](https://github.com/smichr))

  - interactions between Z, N, N0 and R is improved ([#16896](https://github.com/sympy/sympy/pull/16896) by [@smichr](https://github.com/smichr))

  - `FiniteSet(1) == FiniteSet(1.0)` ([#16924](https://github.com/sympy/sympy/pull/16924) by [@smichr](https://github.com/smichr))

  - containment checks improved, especially for interactions between Integer-types ([#16864](https://github.com/sympy/sympy/pull/16864) by [@smichr](https://github.com/smichr))

  - `imageset` simplifies to Range when possible ([#16864](https://github.com/sympy/sympy/pull/16864) by [@smichr](https://github.com/smichr))

  - `imageset` over integers does not introduce symbolic `Mod` ([#16864](https://github.com/sympy/sympy/pull/16864) by [@smichr](https://github.com/smichr))

  - fancyset Range recognizes null ranges when start or stop is infinite and step is wrong sign ([#16862](https://github.com/sympy/sympy/pull/16862) by [@smichr](https://github.com/smichr))

  - bug fix in ImageSet contains method makes it more robust for multivariate cases ([#16862](https://github.com/sympy/sympy/pull/16862) by [@smichr](https://github.com/smichr))

  - arguments of null Range(0, 0, 1) are now Integers (solves printing problem) ([#16820](https://github.com/sympy/sympy/pull/16820) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  * Added documentation and examples for sympy.sets.fancysets.Reals. ([#16787](https://github.com/sympy/sympy/pull/16787) by [@highpost](https://github.com/highpost))

* simplify
  * The result after `doit()` is only returned if it is smaller than before `doit()`. ([#17259](https://github.com/sympy/sympy/pull/17259) by [@oscargus](https://github.com/oscargus))

  * The content of a `Piecewise` is simplified even when only parts of the expression is a `Piecewise`. ([#17259](https://github.com/sympy/sympy/pull/17259) by [@oscargus](https://github.com/oscargus))

  * removed hyperexpand dependance on return from from matrix multiplication ([#17353](https://github.com/sympy/sympy/pull/17353) by [@Pristine-Cat](https://github.com/Pristine-Cat))

  * `collect_abs` is added to radsimp to put mutliple Abs in a term under a single Abs ([#17307](https://github.com/sympy/sympy/pull/17307) by [@oscargus](https://github.com/oscargus) and [@smichr](https://github.com/smichr))

  * `separatevars` will now separate args of Abs when they are separable ([#17307](https://github.com/sympy/sympy/pull/17307) by [@oscargus](https://github.com/oscargus) and [@smichr](https://github.com/smichr))

  * simplify attempts to simplify expressions containing KroneckerDelta. ([#17215](https://github.com/sympy/sympy/pull/17215) by [@ethankward](https://github.com/ethankward))

  - `simplify` will now apply doit to an expression by default; this can be disabled by passing `doit=False` ([#17164](https://github.com/sympy/sympy/pull/17164) by [@debugger22](https://github.com/debugger22) and [@smichr](https://github.com/smichr))

  - simplify tests for Expr.is_zero ([#17110](https://github.com/sympy/sympy/pull/17110) by [@smichr](https://github.com/smichr))

  - bugfix to TRmorrie in fu.py ([#17067](https://github.com/sympy/sympy/pull/17067) by [@smichr](https://github.com/smichr) and [@sympy](https://github.com/sympy))

  * simplify will now factor constants out of an Integral ([#16088](https://github.com/sympy/sympy/pull/16088) by [@RituRajSingh878](https://github.com/RituRajSingh878) and [@smichr](https://github.com/smichr))

  * Improves the code for posify ([#16450](https://github.com/sympy/sympy/pull/16450) by [@ShubhamKJha](https://github.com/ShubhamKJha))

  * logcombine: log(x) + log(2) will now combine without the use of `force` ([#16429](https://github.com/sympy/sympy/pull/16429) by [@jmig5776](https://github.com/jmig5776) and [@smichr](https://github.com/smichr))

* solvers
  * linear_coeffs gives no longer raises when expr has no symbols of interest ([#17814](https://github.com/sympy/sympy/pull/17814) by [@sachin-4099](https://github.com/sachin-4099))

  * Fixes **NotImplementedError** for an equation containing absolute value in Python 3 ([#17767](https://github.com/sympy/sympy/pull/17767) by [@sachin-4099](https://github.com/sachin-4099))

  - Fixed `linsolve` raising errors for `ImmutableMatrix`. ([#17769](https://github.com/sympy/sympy/pull/17769) by [@sylee957](https://github.com/sylee957))

  - added method in dsolve to solve 2nd order ode in hyper functions ([#17603](https://github.com/sympy/sympy/pull/17603) by [@RituRajSingh878](https://github.com/RituRajSingh878))

  * checkodesol now works for series solutions of ODEs. ([#17588](https://github.com/sympy/sympy/pull/17588) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - `nonlinsolve` will not return unevaluated `ConditionSet` with `FiniteSet` in its `condition` parameter, instead, it will use a relational `And(Eq(...) ...)` for the parameter for depicting the system of unsolved equations. ([#17651](https://github.com/sympy/sympy/pull/17651) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@sylee957](https://github.com/sylee957))

  - Add solvers for Bessel and Airy differential equations in dsolve ([#16581](https://github.com/sympy/sympy/pull/16581) by [@RituRajSingh878](https://github.com/RituRajSingh878))

  - removed bug from factorable ([#17586](https://github.com/sympy/sympy/pull/17586) by [@RituRajSingh878](https://github.com/RituRajSingh878))

  - modify dsolve for the equation having factors ([#17338](https://github.com/sympy/sympy/pull/17338) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@RituRajSingh878](https://github.com/RituRajSingh878))

  - removed lie_group bug ([#17527](https://github.com/sympy/sympy/pull/17527) by [@RituRajSingh878](https://github.com/RituRajSingh878))

  - added a method to dsolve for removing the redundant solution ([#17419](https://github.com/sympy/sympy/pull/17419) by [@RituRajSingh878](https://github.com/RituRajSingh878))

  * Fixes nonlinsolve bug which raised an AttributeError ([#17494](https://github.com/sympy/sympy/pull/17494) by [@sachin-4099](https://github.com/sachin-4099))

  * `equals` is used less often making solution process faster in some cases ([#17477](https://github.com/sympy/sympy/pull/17477) by [@smichr](https://github.com/smichr))

  * added `_solve_modular` to handle equations of type a - mod(b, c) = 0 where b is expr ([#16976](https://github.com/sympy/sympy/pull/16976) by [@jmig5776](https://github.com/jmig5776))

  * the gcd of parameterized ternary solutions is now removed ([#17348](https://github.com/sympy/sympy/pull/17348) by [@smichr](https://github.com/smichr))

  - In checkodesol, added recurrence relation of Bessel function to reduce expression contains Bessel function. ([#16707](https://github.com/sympy/sympy/pull/16707) by [@RituRajSingh878](https://github.com/RituRajSingh878))

  * `solve` will separate `Abs(x/y)` as `Abs(x)/Abs(y)` when solving for `x` if `x` is real so NotImplemented is no longer raised. ([#17307](https://github.com/sympy/sympy/pull/17307) by [@oscargus](https://github.com/oscargus) and [@smichr](https://github.com/smichr))

  * `diop_solve` docstring updated to state that `diophantine()` method is recommended over helper functions. ([#17193](https://github.com/sympy/sympy/pull/17193) by [@Abhi58](https://github.com/Abhi58) and [@smichr](https://github.com/smichr))

  * improved `bivariate` to return all lambert solutions ([#16890](https://github.com/sympy/sympy/pull/16890) by [@jmig5776](https://github.com/jmig5776))

* stats
  - Allow symbolic parameters in `sympy/stats/joint_rv_types` ([#17268](https://github.com/sympy/sympy/pull/17268) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  - Added sample methods for finite RVs under `frv_types.py` ([#17445](https://github.com/sympy/sympy/pull/17445) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  * Circular ensembles have been added in `sympy.stats`. ([#17304](https://github.com/sympy/sympy/pull/17304) by [@czgdp1807](https://github.com/czgdp1807))

  * Matrices with random expressions have been added in `sympy.stats`. ([#17306](https://github.com/sympy/sympy/pull/17306) by [@czgdp1807](https://github.com/czgdp1807))

  * Random matrices have been added to `sympy.stats` ([#17174](https://github.com/sympy/sympy/pull/17174) by [@czgdp1807](https://github.com/czgdp1807))

  - Added factorial moment function under `sympy/stats/rv_interface.py` ([#17077](https://github.com/sympy/sympy/pull/17077) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  - Added `ExponentialPower` distribution to `sympy/stats/crv_types.py` ([#17070](https://github.com/sympy/sympy/pull/17070) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  - Added skellam distribution to `sympy/stats/drv_types.py` ([#17099](https://github.com/sympy/sympy/pull/17099) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  * `ContinuousMarkovChain` have been added to `sympy.stats` ([#17163](https://github.com/sympy/sympy/pull/17163) by [@czgdp1807](https://github.com/czgdp1807))

  - Added  Exponentially modified Gaussian `ExGaussian` distribution to `sympy/stats/crv_types.py` ([#17076](https://github.com/sympy/sympy/pull/17076) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  * `DiscreteMarkovChain` is now able to handle complex queries. ([#17083](https://github.com/sympy/sympy/pull/17083) by [@czgdp1807](https://github.com/czgdp1807))

  * symbolic dimensions allowed for finite distributions ([#16962](https://github.com/sympy/sympy/pull/16962) by [@czgdp1807](https://github.com/czgdp1807))

  - `random_symbols` are now canonically sorted by name ([#16934](https://github.com/sympy/sympy/pull/16934) by [@czgdp1807](https://github.com/czgdp1807))

  * Attributes specific to `DiscreteMarkovChain` have been added like, `is_absorbing_chain`, `fixed_row_vector`, etc. ([#17046](https://github.com/sympy/sympy/pull/17046) by [@czgdp1807](https://github.com/czgdp1807))

  - added check condition for `LogNormal` distribution. ([#17068](https://github.com/sympy/sympy/pull/17068) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  * `joint_distribution` added to `StochasticProcess`. ([#17030](https://github.com/sympy/sympy/pull/17030) by [@czgdp1807](https://github.com/czgdp1807))

  * Gumbel distribution(minimum and maximum) have been added to `sympy.stats` ([#16528](https://github.com/sympy/sympy/pull/16528) by [@czgdp1807](https://github.com/czgdp1807) and [@sylee957](https://github.com/sylee957))

  * `StochasticProcess` and `DiscreteMarkovChain` added to `sympy.stats`. ([#16981](https://github.com/sympy/sympy/pull/16981) by [@czgdp1807](https://github.com/czgdp1807))

  - Added `BetaBinomial` distribution to `sympy.stats.frv_types`. ([#16815](https://github.com/sympy/sympy/pull/16815) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  - added `kurtosis` method ([#16935](https://github.com/sympy/sympy/pull/16935) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  - Added Log-logistic distribution in `sympy/stats/crv_types.py` ([#16848](https://github.com/sympy/sympy/pull/16848) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  - Addition of Inverse Normal distribution to `sympy/stats/crv_types.py` ([#16814](https://github.com/sympy/sympy/pull/16814) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  * joint_rv_types can now be imported with `from sympy.stats import *` ([#16919](https://github.com/sympy/sympy/pull/16919) by [@czgdp1807](https://github.com/czgdp1807))

  - Added missing checks and property `set` for crv_types ([#16858](https://github.com/sympy/sympy/pull/16858) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  - Corrected `_moment_generating_function` for `Gumbel` distribution ([#16858](https://github.com/sympy/sympy/pull/16858) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  * Generalized Multivariate Log Gamma Distribution has been added to `sympy.stats.joint_rv_types` ([#16825](https://github.com/sympy/sympy/pull/16825) by [@czgdp1807](https://github.com/czgdp1807))

  * Refactored sympy.stats.frv_types and sympy.stats.frv ([#16765](https://github.com/sympy/sympy/pull/16765) by [@czgdp1807](https://github.com/czgdp1807))

  * multivariate distributions added to sympy.stats.joint_rv_types ([#16576](https://github.com/sympy/sympy/pull/16576) by [@czgdp1807](https://github.com/czgdp1807))

  - Addition of Noncentral Beta distribution to `sympy/stats/crv_types.py` ([#16827](https://github.com/sympy/sympy/pull/16827) by [@ritesh99rakesh](https://github.com/ritesh99rakesh))

  * Random variable can be used as given_condition ([#15836](https://github.com/sympy/sympy/pull/15836) by [@czgdp1807](https://github.com/czgdp1807))

  * Addition of Multinomial Distribution to `sympy.stats.joint_rv_types` ([#16808](https://github.com/sympy/sympy/pull/16808) by [@czgdp1807](https://github.com/czgdp1807))

  * Added `quantile` function ([#16542](https://github.com/sympy/sympy/pull/16542) by [@supreet11agrawal](https://github.com/supreet11agrawal))

  * Addition of entropy to stats module ([#15693](https://github.com/sympy/sympy/pull/15693) by [@czgdp1807](https://github.com/czgdp1807))

  * removed bug in `marginal_distribution` for joint distributions of three or more variables ([#16574](https://github.com/sympy/sympy/pull/16574) by [@czgdp1807](https://github.com/czgdp1807))

  * Improved paramter handling by F Distribution ([#16312](https://github.com/sympy/sympy/pull/16312) by [@supreet11agrawal](https://github.com/supreet11agrawal))

* tensor
  * fix negative indices access to N-dimensional arrays. ([#17669](https://github.com/sympy/sympy/pull/17669) by [@Upabjojr](https://github.com/Upabjojr) and [@yeshsurya](https://github.com/yeshsurya))

  * Allow construction of `IndexedBase` with subclasses of `Symbol` without upcasting to `Symbol` ([#17653](https://github.com/sympy/sympy/pull/17653) by [@theHamsta](https://github.com/theHamsta))

  - Extended `.substitute_indices()` method for all tensor expressions. ([#17516](https://github.com/sympy/sympy/pull/17516) by [@drybalka](https://github.com/drybalka))

  - Deprecated `.fun_eval()` in favor of `.substitute_indices()`. ([#17516](https://github.com/sympy/sympy/pull/17516) by [@drybalka](https://github.com/drybalka))

  - Deprecated `.__call__()` for all tensor expressions. ([#17516](https://github.com/sympy/sympy/pull/17516) by [@drybalka](https://github.com/drybalka))

  * Enabled lamda expression in ArrayComprehension ([#17408](https://github.com/sympy/sympy/pull/17408) by [@kangzhiq](https://github.com/kangzhiq))

  * FIxed bug of index with slicing ([#17393](https://github.com/sympy/sympy/pull/17393) by [@kangzhiq](https://github.com/kangzhiq))

  * Modified __iter__ function and added new class named nditer ([#17308](https://github.com/sympy/sympy/pull/17308) by [@kangzhiq](https://github.com/kangzhiq))

  - Added .fully_symmetric(), .no_symmetry(), .direct_product(), .riemann() methods for TensorSymmetry generation. ([#17124](https://github.com/sympy/sympy/pull/17124) by [@drybalka](https://github.com/drybalka))

  - Added tensor_heads() static method. ([#17124](https://github.com/sympy/sympy/pull/17124) by [@drybalka](https://github.com/drybalka))

  - Deprecated TensorType class. ([#17124](https://github.com/sympy/sympy/pull/17124) by [@drybalka](https://github.com/drybalka))

  - Deprecated tensorhead() and tensorsymmetry() static methods. ([#17124](https://github.com/sympy/sympy/pull/17124) by [@drybalka](https://github.com/drybalka))

  * Bugfix of `__getitem__` for single item array ([#17282](https://github.com/sympy/sympy/pull/17282) by [@kangzhiq](https://github.com/kangzhiq))

  * Modified the behavior of `__getitem__` on Array to better match NumPy ([#17226](https://github.com/sympy/sympy/pull/17226) by [@kangzhiq](https://github.com/kangzhiq))

  * Added specific cases for sparse array in `permutedims `and tests ([#17035](https://github.com/sympy/sympy/pull/17035) by [@kangzhiq](https://github.com/kangzhiq))

  * Added specific case for sparse array in __div__, __neg__ and tests ([#17026](https://github.com/sympy/sympy/pull/17026) by [@kangzhiq](https://github.com/kangzhiq))

  * Added specific cases for sparse array in tensorproduct and tests ([#17000](https://github.com/sympy/sympy/pull/17000) by [@kangzhiq](https://github.com/kangzhiq))

  * added support for inheriting assumptions from symbols to IndexedBase ([#17009](https://github.com/sympy/sympy/pull/17009) by [@bsamseth](https://github.com/bsamseth) and [@smichr](https://github.com/smichr))

  * Added specific case for sparse array in __mul__, __rmul__ and tests ([#17014](https://github.com/sympy/sympy/pull/17014) by [@kangzhiq](https://github.com/kangzhiq))

  * Added specific case for sparse array in derive_by_array ([#16937](https://github.com/sympy/sympy/pull/16937) by [@kangzhiq](https://github.com/kangzhiq))

  * added support for assumptions on IndexedBase ([#16085](https://github.com/sympy/sympy/pull/16085) by [@bsamseth](https://github.com/bsamseth))

  * Added functions to ArrayComprehension. ([#16969](https://github.com/sympy/sympy/pull/16969) by [@kangzhiq](https://github.com/kangzhiq))

  * Added a new array object ArrayComprehension for list comprehension. ([#16845](https://github.com/sympy/sympy/pull/16845) by [@kangzhiq](https://github.com/kangzhiq))

  * Make the 'indices' parameter in .replace_with_arrays optional. ([#16493](https://github.com/sympy/sympy/pull/16493) by [@kangzhiq](https://github.com/kangzhiq))

* utilities
  - Fixed `beta` function error in `lambdify` with the option `module='math'` ([#17501](https://github.com/sympy/sympy/pull/17501) by [@sylee957](https://github.com/sylee957))

  * Fixed a bug that would crash lambdify if expression contained E with no power. ([#17315](https://github.com/sympy/sympy/pull/17315) by [@johanbluecreek](https://github.com/johanbluecreek))

  -  Using stirling method in multiset_partitions method docstring instead of old S2 manually defined method ([#17191](https://github.com/sympy/sympy/pull/17191) by [@Abhi58](https://github.com/Abhi58))

  * remove `sympy_dir` variable from `sympy.utilities.runtests`. Use `get_sympy_dir()` instead (note that this is not really public API). ([#17180](https://github.com/sympy/sympy/pull/17180) by [@asmeurer](https://github.com/asmeurer))

  - `lambdify` will properly catch up the submodules used in external module import. ([#16933](https://github.com/sympy/sympy/pull/16933) by [@sylee957](https://github.com/sylee957))

  * fixes a bug in generated code with unused array arguments ([#16792](https://github.com/sympy/sympy/pull/16792) by [@spcornelius](https://github.com/spcornelius))

* other
  * Fix various references throughout the docs so that they link properly. ([#17698](https://github.com/sympy/sympy/pull/17698) by [@asmeurer](https://github.com/asmeurer))

  * Added several missing docstrings to the Sphinx documentation. ([#17698](https://github.com/sympy/sympy/pull/17698) by [@asmeurer](https://github.com/asmeurer))

  - Added a new documentation style guide ([#17715](https://github.com/sympy/sympy/pull/17715) by [@lglattly](https://github.com/lglattly))

  * The headers in docstrings for "Examples", "See Also", "References" and so on are now rendered larger in the HTML documentation. ([#17675](https://github.com/sympy/sympy/pull/17675) by [@asmeurer](https://github.com/asmeurer))

  - PyPy 3 is now tested and supported. ([#17607](https://github.com/sympy/sympy/pull/17607) by [@asmeurer](https://github.com/asmeurer) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  - Made `[Source]` from the documentation redirect to the SymPy GitHub repository instead of having a copy of the source code in the documentation files. ([#17504](https://github.com/sympy/sympy/pull/17504) by [@sylee957](https://github.com/sylee957))

  - Edited all the header names of the doc file to match the name of submodule. ([#17499](https://github.com/sympy/sympy/pull/17499) by [@harsh9200](https://github.com/harsh9200))

  - Sorted the Index in alphabetical order. ([#17499](https://github.com/sympy/sympy/pull/17499) by [@harsh9200](https://github.com/harsh9200))

  * it should now be possible to run tests from any directory ([#17410](https://github.com/sympy/sympy/pull/17410) by [@smichr](https://github.com/smichr) and [@Soniyanayak51](https://github.com/Soniyanayak51))

  * Fixed a bug in coverage_doctest ([#16729](https://github.com/sympy/sympy/pull/16729) by [@Bharat123rox](https://github.com/Bharat123rox))

  * Python 3.4 support has been removed. See https://github.com/sympy/sympy/wiki/Python-version-support-policy. ([#16492](https://github.com/sympy/sympy/pull/16492) by [@asmeurer](https://github.com/asmeurer))

## Authors

The following people contributed at least one patch to this release
(names are given in alphabetical order by last name). A total of 132
people contributed to this release. People with a * by their names
contributed a patch for the first time for this release; 68 people
contributed for the first time for this release.

Thanks to everyone who contributed to this release!

- Akash Nagaraj (akasnaga)*
- Shubham Abhang
- Abhi58*
- Louis Abraham*
- Sachin Agarwal
- Harsh Agarwal*
- Supreet Agrawal
- Abhinav Anand*
- Oscar Gerardo Lazo Arjona*
- arooshiverma*
- Juan Barbosa*
- Oscar Benjamin
- Gabriel Bernardino*
- Parker Berry
- Johan Blåbäck
- Francesco Bonazzi
- Ondřej Čertík
- Arighna Chakrabarty
- Pengning Chao*
- Sean P. Cornelius*
- Björn Dahlgren
- Nabanita Dash
- Anway De*
- Gaurav Dhingra
- Mark Dickinson*
- dranknight09*
- Zachariah Etienne
- Isuru Fernando
- Enric Florit*
- Mauro Garavello
- Matthias Geier
- Sourav Ghosh
- Lauren Glattly*
- Christoph Gohle*
- Erik R. Gomez*
- Oscar Gustafsson
- David Hagen*
- hannah-kari*
- Hou-Rui*
- Hugo
- Denis Ivanenko*
- jgulian*
- Shubham Kumar Jha
- Ishan Joshi
- Aadit Kamat*
- kangzhiq
- Hannah Kari*
- Atharva Khare
- Cameron King*
- Shivani Kohli
- George Korepanov*
- Amit Kumar
- Ritesh Kumar
- Petr Kungurtsev*
- Samesh Lakhotia*
- Ronan Lamy
- S.Y. Lee
- Steven Lee*
- Jun Lin*
- luzpaz
- Megan Ly*
- Morten Olsen Lysgaard*
- Nikhil Maan*
- Colin B. Macdonald
- Riccardo Magliocchetti*
- Kirtan Mali*
- Miguel Marco*
- Maxence Mayrand
- Pragyan Mehrotra
- Henry Metlov*
- Aaron Meurer
- Jogi Miglani
- Aaron Miller
- Sudhanshu Mishra
- Yogesh Mishra*
- Jason Moore
- Yeshwanth N*
- Akshay Nagar
- Akash Nagaraj*
- Sidhant Nagpal
- Prionti Nasir*
- Soniya Nayak*
- Abdullah Javed Nesar
- Kenneth Emeka Odoh*
- OrestisVaggelis*
- Ankit Raj Pandey
- pekochun*
- Ruslan Pisarev
- Tomasz Pytel*
- Bharat Raghunathan*
- Samnan Rahee
- Shekhar Prasad Rajak
- Rohit Rango
- Joseph Redfern*
- Juha Remes
- Rimi*
- rimibis*
- Faisal Riyaz
- Martin Roelfs
- Denys Rybalka*
- Denis Rykov*
- Samesh*
- Bendik Samseth*
- Gilles Schintgen*
- Stan Schymanski
- Daniel Sears*
- Stephan Seitz*
- Vighnesh Shenoy*
- Qingsha Shi*
- Rajiv Ranjan Singh
- Gagandeep Singh
- Jashanpreet Singh
- Ritu Raj Singh
- Arun Singh
- Sartaj Singh
- Animesh Sinha
- Gleb Siroki
- Chris Smith
- Ralf Stephan
- Kalevi Suominen
- Divyanshu Thakur
- TitanSnow*
- Ivan Tkachenko*
- Charalampos Tsiagkalis*
- Versus Void*
- Ethan Ward
- Jonathan Warner
- Arun Yeragudipati*
- Srinivasa Arun Yeragudipati*
- Velibor Zeli*
- Zhi-Qiang Zhou
- znxftw*
