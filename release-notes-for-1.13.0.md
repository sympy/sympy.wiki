These are the release notes for SymPy 1.13. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.13.0 was released on the 8th July 2024.

This version of SymPy has been tested on Python 3.8, 3.9, 3.10, 3.11, and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are many changes in 1.13 (see below).

## Backwards compatibility breaks and deprecations

## Changes

* algebras
  * Renamed the Quaternion logarithm from `_ln` to `log`. ([#26597](https://github.com/sympy/sympy/pull/26597) by [@jpreiss](https://github.com/jpreiss))

  * Fixed unexpected errors for quaternion substitution. ([#26429](https://github.com/sympy/sympy/pull/26429) by [@Abhishekjsr283204](https://github.com/Abhishekjsr283204) and [@sylee957](https://github.com/sylee957))

  * Fixed definition of Quaternion angle method. ([#24926](https://github.com/sympy/sympy/pull/24926) by [@evbernardes](https://github.com/evbernardes))

* assumptions
  * Linear inequalities and equalities with real variables and rational coefficients are now understood by `ask`. For example,  queries like `ask(x > 1, x> 0)` will no longer return None. However, x needs to be initialized as a real variable like this: `x = symbols("x", real=True)`. ([#25544](https://github.com/sympy/sympy/pull/25544) by [@smichr](https://github.com/smichr), [@TiloRC](https://github.com/TiloRC), and [@Upabjojr](https://github.com/Upabjojr))

  * Make `ask(Q.transcendental(x), Q.algebraic(x) | (0 > y))` give None, not False ([#25246](https://github.com/sympy/sympy/pull/25246) by [@TiloRC](https://github.com/TiloRC))

* calculus
  * Added convexity check for multivariate functions ([#26450](https://github.com/sympy/sympy/pull/26450) by [@Emilius12](https://github.com/Emilius12) and [@smichr](https://github.com/smichr))

  * Added support for trigonometric and hyperbolic functions and their inverses in `continuous_domain()` and `singularities()`. ([#25948](https://github.com/sympy/sympy/pull/25948) by [@gschintgen](https://github.com/gschintgen))

  * Improve handling of powers in `continuous_domain()`. ([#25948](https://github.com/sympy/sympy/pull/25948) by [@gschintgen](https://github.com/gschintgen))

* codegen
  * Implemented diff support for `MatrixSolve`. ([#24865](https://github.com/sympy/sympy/pull/24865) by [@TJStienstra](https://github.com/TJStienstra))

* combinatorics
  * Changed the behavior of `PermutationGroup.elements` to output a list of all elements rather than a set. It now caches the result in the `self._elements` attribute. Note that `PermutationGroup._elements` is no longer a property but has been changed to an attribute (which is set to an empty list on initialization). ([#26455](https://github.com/sympy/sympy/pull/26455) by [@AlexisSchotte](https://github.com/AlexisSchotte))

  * `PermutationGroup.center()` now caches its result in `self._center` . ([#26455](https://github.com/sympy/sympy/pull/26455) by [@AlexisSchotte](https://github.com/AlexisSchotte))

  * Fixed a bug with the simplification of group presentations. ([#26185](https://github.com/sympy/sympy/pull/26185) by [@AlexisSchotte](https://github.com/AlexisSchotte))

  * Removed `_simplification_technique_1` function and moved its content to `_simplify_relators` ([#26185](https://github.com/sympy/sympy/pull/26185) by [@AlexisSchotte](https://github.com/AlexisSchotte))

  * Added `groups_count` function to count the number of groups of order n ([#25947](https://github.com/sympy/sympy/pull/25947) by [@haru-44](https://github.com/haru-44))

* core
  * Improve the assumptions system by assuming roots of non-real expressions to be non-real themselves ([#26546](https://github.com/sympy/sympy/pull/26546) by [@lorenzwinkler1](https://github.com/lorenzwinkler1))

  * expand will now accept the hint `exact` which  may be useful when trying to expand the numerator of a fraction having a power like `x**-y` which is to be kept in the numerator instead of defaulting to the denominator ([#26347](https://github.com/sympy/sympy/pull/26347) by [@smichr](https://github.com/smichr))

  * Conversion from numpy types like float64 has been changed for compatibility with numpy 2.0. ([#26112](https://github.com/sympy/sympy/pull/26112) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * minor changes in mod as mentioned in [commnet](https://github.com/sympy/sympy/issues/26016#issuecomment-1873374064) ([#26031](https://github.com/sympy/sympy/pull/26031) by [@harshkasat](https://github.com/harshkasat))

  - `Float.is_integer` is now `None` except for `0.0` and `Floats` with a non-zero fraction. Previously, only `Float(0)` was True ([#25875](https://github.com/sympy/sympy/pull/25875) by [@smichr](https://github.com/smichr))

  - Fixed Eq incorrectly evaluating to `False` in some cases with floats. ([#25875](https://github.com/sympy/sympy/pull/25875) by [@smichr](https://github.com/smichr))

  * a condition that would lead to an infinite loop while flattening a product has been corrected ([#25844](https://github.com/sympy/sympy/pull/25844) by [@smichr](https://github.com/smichr))

  * `expand_log` now detects the ratio `log(a)/log(b)` and will simplify if `a == c*b**m` ([#25751](https://github.com/sympy/sympy/pull/25751) by [@smichr](https://github.com/smichr))

  * BREAKING CHANGE: The `sympify` function previously would fall back to converting an object to a string with `str(obj)` and then parsing that string with `parse_expr`. This behaviour was already deprecated and had been giving a SymPyDeprecationWarning since SymPy 1.6. As of SymPy 1.13 this string parsing fallback is now removed and in the situations where it might have previously been used SympifyError will be raised instead. Keeping this behaviour even in deprecated form is problematic because it leads to warnings in situations that should just give TypeError so the behaviour is now fully removed. ([#25761](https://github.com/sympy/sympy/pull/25761) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * BREAKING CHANGE `eq.rewrite(Add)` should be replaced with `eq.lhs - eq.rhs` ([#25706](https://github.com/sympy/sympy/pull/25706) by [@smichr](https://github.com/smichr))

  * fixed off-by-one error when calculating `int(n)` when `n` is a numerical expression that almost evaluates to an integer ([#25704](https://github.com/sympy/sympy/pull/25704) by [@platypus999](https://github.com/platypus999) and [@smichr](https://github.com/smichr))

  * BREAKING CHANGE: Float and Integer/Rational no longer compare equal with `a == b`. From now on `Float(2.0) != Integer(2)`. Previously expressions involving `Float` would compare unequal e.g. `x*2.0 != x*2` but an individual `Float` would compare equal to an `Integer`. In SymPy 1.7 a `Float` will always compare unequal to an `Integer` even if they have the same "value". Use `sympy.numbers.int_valued(number)` to test if a number is a concrete number with no decimal part. ([#25614](https://github.com/sympy/sympy/pull/25614) by [@smichr](https://github.com/smichr))

  * BREAKING CHANGE: Floats with different precision no longer compare equal with `a == b`. From now on `Float(2.0, 10) != Float(2.0, 5)`. Previously expressions involving `Float` with different precision would compare equal although they would have different hashes. Now expressions compared with `a == b` involving Floats respect structural equality since Floats of differing precision are not interchangeable. ([#25614](https://github.com/sympy/sympy/pull/25614) by [@smichr](https://github.com/smichr))

  * The hash function for Floats and expressions involving Float now respects the hash invariant that if `a == b` then `hash(a) == hash(b)`. This ensures that it is possible to use such expressions in a guaranteed deterministic way in Python's core `set` and `dict` data structures. It is however not recommended to mix up sympy `Basic` objects with non-sympy number types such as core Python's `float` or `int` in the same `set/dict`. ([#25614](https://github.com/sympy/sympy/pull/25614) by [@smichr](https://github.com/smichr))

  * It is now possible to replace `Float` with `Integer` in an expression using the `Basic.replace` method. ([#25614](https://github.com/sympy/sympy/pull/25614) by [@smichr](https://github.com/smichr))

  * Basic.is_same(a, b) returns True only if all classes are exactly the same; has option to test numbers with custom rule ([#25614](https://github.com/sympy/sympy/pull/25614) by [@smichr](https://github.com/smichr))

  * divmod(a,b) now gives i, r with abs(r) < abs(b) when a*b is a negative float, e.g. `divmod(S(4), S(-2.0)) -> (-2, 0.0)` ([#25648](https://github.com/sympy/sympy/pull/25648) by [@smichr](https://github.com/smichr))

  * added `int_valued` function to sympy/core/numbers.py for testing whether an expression is a literal number with no decimal portion ([#25640](https://github.com/sympy/sympy/pull/25640) by [@smichr](https://github.com/smichr))

  * Some fixes were made for compatibility with recent changes in mpmath (since mpmath's 1.3 release). SymPy versions `<=1.12` may be incompatible with mpmath versions `>1.3`. ([#25290](https://github.com/sympy/sympy/pull/25290) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@smichr](https://github.com/smichr))

  * Float is more strict about the use of underscore when parsing numbers: an underscore must be surrounded by one or more digits. ([#25290](https://github.com/sympy/sympy/pull/25290) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@smichr](https://github.com/smichr))

  - Fixed issue of `Basic` not subclassable with `Generic` by multiple inheritance. ([#25557](https://github.com/sympy/sympy/pull/25557) by [@sylee957](https://github.com/sylee957))

  * new file `intfunc.py` was added and is not the place to import new function `num_digits`: returns number of digits in a number in a given base (e.g. `ndigits(100,10) == 3`) ([#25534](https://github.com/sympy/sympy/pull/25534) by [@smichr](https://github.com/smichr))

  * files moved to `intfunc` from `power` (isqrt, integer_log and integer_nthroot) and from `numbers` (igcd, igcd2, igcd_lehmer, ilcm, igcdex, and mod_inverse) ([#25534](https://github.com/sympy/sympy/pull/25534) by [@smichr](https://github.com/smichr))

  * `ilcm` now returns an int, not an Integer ([#25096](https://github.com/sympy/sympy/pull/25096) by [@haru-44](https://github.com/haru-44) and [@smichr](https://github.com/smichr))

  - The `evaluate` context manager is now reentrant and reusable. ([#25000](https://github.com/sympy/sympy/pull/25000) by [@asmeurer](https://github.com/asmeurer))

  * A bug preventing the use of the old assumptions under `evaluate(False)` was fixed. ([#23693](https://github.com/sympy/sympy/pull/23693) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A rare bug from using Symbol in multithreaded code was fixed. Previously an exception might be raised when comparing two symbols while querying an assumption in a parallel thread. ([#24882](https://github.com/sympy/sympy/pull/24882) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Symbols with assumptions are now encoded more efficiently in pickles reducing the number of bytes needed for each symbol. ([#24882](https://github.com/sympy/sympy/pull/24882) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Multiplication of large expressions was made faster by reducing unnecessary assumptions queries. ([#24884](https://github.com/sympy/sympy/pull/24884) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fix `as_coeff_Mul` to return `(0.0, 1)` for `Float(0.0)` ([#24772](https://github.com/sympy/sympy/pull/24772) by [@meganly](https://github.com/meganly))

* discrete
  * Use int packing to compute `convolution` when inputs consist of integers ([#25018](https://github.com/sympy/sympy/pull/25018) by [@LaurenceWarne](https://github.com/LaurenceWarne) and [@smichr](https://github.com/smichr))

* functions
  * Defined singularity functions for exponents -3 and -4. ([#26576](https://github.com/sympy/sympy/pull/26576) by [@mvg2002](https://github.com/mvg2002))

  * Fixed a bug with log of integers. Formerly, `log(-x)` incorrectly gave `-log(x)`. ([#26444](https://github.com/sympy/sympy/pull/26444) by [@samuelard7](https://github.com/samuelard7))

  * DEPRECATION : moved `is_carmichael` from `functions` to `ntheory`. The code `from sympy import carmichael; carmichael.is_carmichael(1)` or `from sympy.functions import carmichael; carmichael.is_carmichael(1)` needs to be modified to `from sympy import is_carmichael; is_carmichael(1)`. ([#26050](https://github.com/sympy/sympy/pull/26050) by [@haru-44](https://github.com/haru-44))

  * DEPRECATION : moved `find_carmichael_numbers_in_range`, `find_first_n_carmichaels` from `functions` to `ntheory`. The code `from sympy import carmichael; carmichael.find_carmichael_numbers_in_range(1, 2)` or `from sympy.functions import carmichael; carmichael.find_carmichael_numbers_in_range(1, 2)` needs to be modified to `from sympy.ntheory.factor_ import find_carmichael_numbers_in_range; find_carmichael_numbers_in_range(1, 2)`. ([#26050](https://github.com/sympy/sympy/pull/26050) by [@haru-44](https://github.com/haru-44))

  * Add new function `kronecker_symbol` ([#26050](https://github.com/sympy/sympy/pull/26050) by [@haru-44](https://github.com/haru-44))

  * Fixes for order and missing terms in trigonometric integrals in error functions ([#26290](https://github.com/sympy/sympy/pull/26290) by [@arnabnandikgp](https://github.com/arnabnandikgp))

  * A bug in series involving hypergeometric functions of functions has been fixed. Previously incorrect series forms were returned in some cases leading to wrong results also for some limits involving hypergeometric functions. ([#26264](https://github.com/sympy/sympy/pull/26264) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Added tests for assoc_legendre to verify its numerical evaluation with non-integer arguments ([#26247](https://github.com/sympy/sympy/pull/26247) by [@mohakmalviya](https://github.com/mohakmalviya))

  * Implemented the asymptotic series expansion of Ci(x) at -oo, including the I*pi term ([#26233](https://github.com/sympy/sympy/pull/26233) by [@mohakmalviya](https://github.com/mohakmalviya))

  * Fixed usage of visually same variable when converting to integral in error functions. ([#26165](https://github.com/sympy/sympy/pull/26165) by [@abhiphile](https://github.com/abhiphile))

  * Corrected the code for unique visibility of variable of integration. ([#26147](https://github.com/sympy/sympy/pull/26147) by [@abhiphile](https://github.com/abhiphile))

  * Fixed usage of visually same variable when converting to integral in beta functions. ([#26159](https://github.com/sympy/sympy/pull/26159) by [@abhiphile](https://github.com/abhiphile))

  * Fixed usage of visually same variable when converting to integral in elliptical functions. ([#26152](https://github.com/sympy/sympy/pull/26152) by [@shishir-11](https://github.com/shishir-11))

  * `_eval_rewrite_as_Integral` method was added for error functions like Si, Ci, FresnelS, FresnelC and Ei ([#26148](https://github.com/sympy/sympy/pull/26148) by [@arnabnandikgp](https://github.com/arnabnandikgp))

  * support expint rewrite as integral. ([#26135](https://github.com/sympy/sympy/pull/26135) by [@Ravindu-Hirimuthugoda](https://github.com/Ravindu-Hirimuthugoda))

  * `.doit` method of limit now better handles expressions that have exponents in their leading term. ([#26075](https://github.com/sympy/sympy/pull/26075) by [@arnabnandikgp](https://github.com/arnabnandikgp))

  * I made a change in the ceiling as [mentioned ](https://github.com/sympy/sympy/issues/25965#issuecomment-1873359863) in the issue ([#26033](https://github.com/sympy/sympy/pull/26033) by [@harshkasat](https://github.com/harshkasat))

  - Fixed incorrect limit of Fibonacci ratio to properly converge to the Golden Ratio ([#26027](https://github.com/sympy/sympy/pull/26027) by [@saicharan2804](https://github.com/saicharan2804))

  * Expanding sin and cos no longer rewrites using radical formulae. ([#25994](https://github.com/sympy/sympy/pull/25994) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Trig functions can now rewrite to besselj e.g. `sin(x).rewrite(besselj)`. ([#25950](https://github.com/sympy/sympy/pull/25950) by [@harshkasat](https://github.com/harshkasat))

  * Added conditions for correct handling of imaginary exponents for different bases in _eval_nseries method of Exponential class ([#25943](https://github.com/sympy/sympy/pull/25943) by [@arnabnandikgp](https://github.com/arnabnandikgp))

  * Improved automatic evaluation of `arg(exp())`. ([#25953](https://github.com/sympy/sympy/pull/25953) by [@gschintgen](https://github.com/gschintgen))

  * fixed the eval_aseries method for atan and acot in order to ensure their correct working at the branch cuts. ([#25852](https://github.com/sympy/sympy/pull/25852) by [@arnabnandikgp](https://github.com/arnabnandikgp))

  * added extra condition to recognize infinite exponent in `mrv` when base tends to 1 ([#25862](https://github.com/sympy/sympy/pull/25862) by [@arnabnandikgp](https://github.com/arnabnandikgp))

  * ceiling and floor recognize Float that are integers so `ceiling(x + 1.0) as 1 + ceiling(x)` as the exact symbolic answer ([#25872](https://github.com/sympy/sympy/pull/25872) by [@smichr](https://github.com/smichr))

  - Improved the _eval_as_leading_term method for inverse trigonometric and hyperbolic functions, ensuring correct behavior when dealing with `NaN` and infinite values. ([#25850](https://github.com/sympy/sympy/pull/25850) by [@saicharan2804](https://github.com/saicharan2804))

  * Solved bug with atan when solving a left inf limit ([#25763](https://github.com/sympy/sympy/pull/25763) by [@borgesaugusto](https://github.com/borgesaugusto))

  * Updated pow function in the Quaternion class for improved efficiency and handling of negative powers. ([#25385](https://github.com/sympy/sympy/pull/25385) by [@mohammedouahman](https://github.com/mohammedouahman) and [@smichr](https://github.com/smichr))

  * a logical error in Piecewise simplification was corrected ([#25649](https://github.com/sympy/sympy/pull/25649) by [@geetHonve](https://github.com/geetHonve) and [@smichr](https://github.com/smichr))

  * hyper and meijerg function now return canonically ordered tuples; hyper will automatically remove redundant args ([#25641](https://github.com/sympy/sympy/pull/25641) by [@smichr](https://github.com/smichr))

  * Implemented reality checks for Inverse Hyperbolic functions ([#25608](https://github.com/sympy/sympy/pull/25608) by [@HarryMountain](https://github.com/HarryMountain))

  * Fixed a bug in RkGate function of qft.py which coused wrong result of inverse quantum Fourier transformation with a decomposition ([#25585](https://github.com/sympy/sympy/pull/25585) by [@maremnev](https://github.com/maremnev) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * SingularityFunction(x,0,n) now returns `x**n*Heaviside(x, 1)` instead of `x**n*Heaviside(x)` ([#25570](https://github.com/sympy/sympy/pull/25570) by [@smichr](https://github.com/smichr))

  * SingularityFunction(x, a, n).rewrite(Piecewise) will now evaluate to 1 if x = a and n = 0 ([#25570](https://github.com/sympy/sympy/pull/25570) by [@smichr](https://github.com/smichr))

  * Fixed noncommutative exponents being incorrectly put in denominators of expressions. ([#25110](https://github.com/sympy/sympy/pull/25110) by [@akhmerov](https://github.com/akhmerov))

  - Hyperbolic function rewrites now correctly disable evaluation in cases where they would just rewrite back to another expression. ([#25000](https://github.com/sympy/sympy/pull/25000) by [@asmeurer](https://github.com/asmeurer))

  * Use Lucas' Theorem Generalization to calculate binomial coefficients modulo `n`. ([#24891](https://github.com/sympy/sympy/pull/24891) by [@LaurenceWarne](https://github.com/LaurenceWarne))

* geometry
  * segments and rays touching an ellipse, contained in a line tangent to the ellipse are now considered as being tangents ([#26365](https://github.com/sympy/sympy/pull/26365) by [@smichr](https://github.com/smichr))

  * Computes the correct intersection result when using floats. ([#25425](https://github.com/sympy/sympy/pull/25425) by [@codecruisedor](https://github.com/codecruisedor) and [@smichr](https://github.com/smichr))

  * Added a distance method to Line3D that supports Plane, Line3D and Point3D. ([#25156](https://github.com/sympy/sympy/pull/25156) by [@manns](https://github.com/manns))

  * Fixed a bug with Polygon.angles. Formerly, incorrectly gave conjugates of interior angles for edge cases. ([#24960](https://github.com/sympy/sympy/pull/24960) by [@smichr](https://github.com/smichr) and [@TiloRC](https://github.com/TiloRC))

* integrals
  * Fix missing special case in manualintegrate quadratic denom rule ([#26496](https://github.com/sympy/sympy/pull/26496) by [@ehren](https://github.com/ehren) and [@smichr](https://github.com/smichr))

  * fixed the handling of mappings in heurisch to avoid returning false solutions (e.g. for `integrate(exp(-I*r**2/2), (r, 0, 1))`) ([#26358](https://github.com/sympy/sympy/pull/26358) by [@smichr](https://github.com/smichr))

  * Added tests that could close the related issues. ([#26195](https://github.com/sympy/sympy/pull/26195) by [@abhiphile](https://github.com/abhiphile))

  * Fixed a bug with integrating over negative real numbers using meijerint algorithm. Formerly, `integrate(exp(-x**2), (x,-5,0), meijerg=True)` incorrectly gave `-sqrt(pi)/2 * erf(5)` instead of `sqrt(pi)/2 * erf(5)`. ([#26173](https://github.com/sympy/sympy/pull/26173) by [@maliesen](https://github.com/maliesen))

  - several small changes and error corrections in laplace_transform ([#25755](https://github.com/sympy/sympy/pull/25755) by [@hanspi42](https://github.com/hanspi42))

  * fixed bug in log_to_real which caused only the log part to be returned ([#25900](https://github.com/sympy/sympy/pull/25900) by [@smichr](https://github.com/smichr))

  - Fixed series expansion of integral left with dummy variable ([#25843](https://github.com/sympy/sympy/pull/25843) by [@saicharan2804](https://github.com/saicharan2804))

  * The Laplace transform can now parse and directly transform the functions Piecewise and SingularityFunction. ([#25647](https://github.com/sympy/sympy/pull/25647) by [@hanspi42](https://github.com/hanspi42))

  * The Laplace transform can now deal better with expressions that contain products of `sin(t)/t` and `DiracDelta(t)` with arbitrary time shifts. ([#25633](https://github.com/sympy/sympy/pull/25633) by [@hanspi42](https://github.com/hanspi42))

  * Rules for the inverse Laplace transform of differentiation, frequency shift, and irrational algebraic functions have been added ([#24847](https://github.com/sympy/sympy/pull/24847) by [@hanspi42](https://github.com/hanspi42))

  * Fixed bug with `sqrt(a)` factors in Erf/Fresnel rules to give correct result for negative `a` ([#25098](https://github.com/sympy/sympy/pull/25098) by [@sebtiburzio](https://github.com/sebtiburzio))

  * A keyword `fdict` is added to `laplace_transform` and `inverse_laplace_transform` that makes it possible to simplify unevaluated transforms. ([#24799](https://github.com/sympy/sympy/pull/24799) by [@hanspi42](https://github.com/hanspi42))

* logic
  * Fixed a bug which shows wrong result in computing anf. ([#26183](https://github.com/sympy/sympy/pull/26183) by [@abhiphile](https://github.com/abhiphile))

  *  The dpll2 algorithm now has the option to use an LRA theory solver. ([#25544](https://github.com/sympy/sympy/pull/25544) by [@smichr](https://github.com/smichr), [@TiloRC](https://github.com/TiloRC), and [@Upabjojr](https://github.com/Upabjojr))

  * Added Z3 Theorem Prover as an optional algorithm for `satisfiable`. Can be used to handle linear and nonlinear inequalities. ([#25436](https://github.com/sympy/sympy/pull/25436) by [@TiloRC](https://github.com/TiloRC))

  * Improved handling of logical simplification involving binary symbols like `Eq` ([#25528](https://github.com/sympy/sympy/pull/25528) by [@sahinfalcon](https://github.com/sahinfalcon))

* matrices
  * Two new Matrix methods `iter_values` and `iter_items` are added for lazy iteration over the nonzero elements of a `Matrix`. A Matrix method `from_dok` is added for efficient direct construction of sparse matrices. Some basic matrix operations are made faster by using these methods. ([#26674](https://github.com/sympy/sympy/pull/26674) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * fixed matrix constructor ([#26605](https://github.com/sympy/sympy/pull/26605) by [@AlbertoJimenezRuiz](https://github.com/AlbertoJimenezRuiz))

  * Delegate analytic_func to mutable matrix in ImmutableMatrix ([#26559](https://github.com/sympy/sympy/pull/26559) by [@Abhishekjsr283204](https://github.com/Abhishekjsr283204))

  * A DomainMatrix.clear_denoms_rowwise() method was added. ([#25996](https://github.com/sympy/sympy/pull/25996) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * DEPRECATION: The superclasses of Matrix are mostly merged together into a single class `MatrixBase`. The classes `MatrixRequired`, `MatrixShaping`, `MatrixSpecial`, `MatrixOperations`, `MatrixArithmetic`, `MatrixCommon`, `MatrixDeterminant`, `MatrixReductions`, `MatrixSuspaces`, `MatrixEigen`, `MatrixCalculus` and `MatrixDeprecated` are all now deprecated. These classes will be removed in a future release. For now they remain in case downstream code is subclassing them to make different matrix types. However these types are not superclasses of `Matrix` anymore so e.g. `isinstance(Matrix([[1]]]), MatrixCommon)` will now return `False`. The modules `sympy.matrices.common` and `sympy.matrices.matrices` are now deprecated and anything imported from there should either not be used or should be imported from somewhere else. All matrix exception types like `ShapeError` etc have been moved from `sympy.matrices.common` to a new `sympy.matrices.exceptions` module and should now be imported from there instead, ([#25911](https://github.com/sympy/sympy/pull/25911) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The Matrix.inv_mod method was made significantly faster by using DomainMatrix and the GF(p) domain. ([#25902](https://github.com/sympy/sympy/pull/25902) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A Matrix.lll method was added for the LLL algorithm. ([#25880](https://github.com/sympy/sympy/pull/25880) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The `Matrix.inv()` method now uses DomainMatrix by default when a suitable domain can be found for the elements of a matrix. This makes computing matrix inverses enormously faster for common cases like a matrix with polynomial or rational function entries or Gaussian integers etc. Many matrix inverses that would previously take effectively forever to compute can now be computed in a reasonable amount of time. ([#25452](https://github.com/sympy/sympy/pull/25452) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * `A.rref_rhs(b)` will return rref of A and resulting form of b without reducing b; pivots are returned as 3rd arg ([#25687](https://github.com/sympy/sympy/pull/25687) by [@smichr](https://github.com/smichr))

  - Fixed `Matrix.diff` ignoring the `evaluate=False` option. ([#25619](https://github.com/sympy/sympy/pull/25619) by [@sylee957](https://github.com/sylee957))

  * added row_add and row_mult methods to MutableRepMatrix. ([#25596](https://github.com/sympy/sympy/pull/25596) by [@philwillnyc](https://github.com/philwillnyc))

  * Fixed Determinant.doit() ([#25201](https://github.com/sympy/sympy/pull/25201) by [@mrettl](https://github.com/mrettl))

  - Fixed `block_collapse` giving wrong result for `Inverse` ([#24738](https://github.com/sympy/sympy/pull/24738) by [@sylee957](https://github.com/sylee957))

  - Fixed an issue of `adjoint`, `transpose`, `conjugate` not commuting with `inverse` for matrix expressions. For example, `A.transpose().inverse()` and `A.inverse().transpose()` will give same result. ([#24738](https://github.com/sympy/sympy/pull/24738) by [@sylee957](https://github.com/sylee957))

  * Matrix.charpoly() now uses DomainMatrix to compute the characteristic polynomial of a matrix making it a lot faster. For dense integer matrices charpoly is now about 10x faster. For more complicated symbolic matrices (e.g. with polynomial entries) it is much, much faster so some calculations that would have effectively taken forever can now be completed in reasonable time. ([#25458](https://github.com/sympy/sympy/pull/25458) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The dense implementation of DomainMatrix will now use python-flint matrices for matrices over ZZ and QQ if `SYMPY_GROUND_TYPES=flint` and python-flint is installed. A new low-level matrix type `DFM` is added to be a wrapper for dense flint matrices. `DomainMatrix` will use this internally by default for dense matrices when the ground types are `flint`. This makes many operations with dense DomainMatrix much faster although for now to test this you need to explicitly choose to use the dense implementation by doing e.g. `M = Matrix([[1, 2], [3, 4]]).to_DM().to_dense()` to get a matrix that has a flint matrix as its internal representation. ([#25495](https://github.com/sympy/sympy/pull/25495) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The DomainMatrix.rref and rref_den methods have been optimised for the ZZ and QQ domains. The new methods for ZZ select between using division or fraction-free Gauss-Jordan elimination depending on sparseness, bit counts, and matrix dimensions. For QQ the denominators  are checked to consider whether to clear denominators and use ZZ or otherwise use division over QQ. ([#25443](https://github.com/sympy/sympy/pull/25443) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * `Matrix.rref` now uses `DomainMatrix.rref` when the matrix consists only of integers or rational numbers. This makes the `rref` operation a lot faster and speeds up many other matrix operations that use `rref` such as computing a matrix inverse, nullspace or solving a matrix equation. The exact timing difference depends on a number of factors and is larger for larger matrices. As an example computing the inverse of a dense 19x19 matrix of integers values between 0 and 100 is about 10000x faster. The speed difference is bigger if gmpy2 is installed since that speeds up elementary integer and rational arithmetic and will now be used by `Matrix.rref` when possible. ([#25443](https://github.com/sympy/sympy/pull/25443) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A fraction-free sparse RREF method was added to DomainMatrix. This makes it possible to use fraction-free methods with `rref_den` to solve equations and compute nullspaces efficiently with large sparse matrices. ([#25395](https://github.com/sympy/sympy/pull/25395) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The `DomainMatrix.nullspace()` method is now extended to non field rings so that the nullspace can be computed for e.g. a matrix of polynomials without using division. ([#25395](https://github.com/sympy/sympy/pull/25395) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * DomainMatrix methods `charpoly_factor_list` and `charpoly_factor_blocks` are add in addition to the existing `charpoly` method. These are used to compute factorisation of the characteristic polynomial more efficiently if the matrix can be permuted into block triangular form. Also the DomainMatrix `charpoly` method was made faster in the case of such matrices. ([#25369](https://github.com/sympy/sympy/pull/25369) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * decompositions: fixed svd. ([#25389](https://github.com/sympy/sympy/pull/25389) by [@DarkNisa](https://github.com/DarkNisa))

  * DomainMatrix methods are added for extracting gcd and cancelling factors between a matrix and a denominator. These are useful for simplifying the output of fraction free solvers like `solve_den` as a step towards converting the output back to ordinary sympy expressions. A method `cancel_denom` is added to cancel common factors between a matrix and a scalar denominator. A method `cancel_denom_elementwise` is added for fully reducing all elements of a matrix over a denominator. Methods `content` and `primitive` are added to compute and factor out the gcd of a matrix. ([#25367](https://github.com/sympy/sympy/pull/25367) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A number of fraction-free and division free methods for matrix inverse, RREF and solving matrix equations are added to DomainMatrix. These methods are much faster than approaches based on field division for e.g. solving a system of linear equations where the coefficients are polynomial expressions. Also documentation was added for many DomainMatrix methods and for related classes and functions. ([#25346](https://github.com/sympy/sympy/pull/25346) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - `DomainMatrix.rref_den`: A fraction-free method for computing the reduced row echelon form (RREF) with denominator was added. ([#25346](https://github.com/sympy/sympy/pull/25346) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - `DomainMatrix.adj_det`: A division-free method for computing the adjugate and determinant of a square matrix was added. ([#25346](https://github.com/sympy/sympy/pull/25346) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - `DomainMatrix.adjugate`: A division-free method for computing the adjugate of a square matrix was added. ([#25346](https://github.com/sympy/sympy/pull/25346) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - `DomainMatrix.inv_den`: Fraction-free or division-free method for computing the inverse of a matrix with denominator was added. ([#25346](https://github.com/sympy/sympy/pull/25346) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - `DomainMatrix.solve_den`: Fraction-free or division-free method for solving a matrix equation `A*x = b` was added ([#25346](https://github.com/sympy/sympy/pull/25346) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - `DomainMatrix.adj_poly_det`: A method for computing the polynomial `p` such that `p(A) = adjugate(A)` was added. ([#25346](https://github.com/sympy/sympy/pull/25346) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - `DomainMatrix.eval_poly`: A method for evaluating a polynomial function of a matrix `p(A)` was added. ([#25346](https://github.com/sympy/sympy/pull/25346) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - `DomainMatrix.eval_poly_mul`: A method for effciently evaluating a polynomial matrix product `p(A)*b` was added. ([#25346](https://github.com/sympy/sympy/pull/25346) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Matrix now has a `to_DM()` method for converting a `Matrix` into the lower-level `DomainMatrix` type which can be faster for many operations and can also do things like working over finite fields. ([#25336](https://github.com/sympy/sympy/pull/25336) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A method `clear_denoms` is added to `DomainMatrix` which can factor out a common denominator from a matrix like the `Poly.clear_denoms` method. ([#25336](https://github.com/sympy/sympy/pull/25336) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Various conversion methods `from_dok`, `from_flat_list` etc have been added to `DomainMatrix` and related classes for a more complete set of conversions. ([#25336](https://github.com/sympy/sympy/pull/25336) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A `DomainMatrix.choose_domain` method was added to choose a domain based in the expressions in a matrix. This is analogous to the `Poly.retract` method. ([#25336](https://github.com/sympy/sympy/pull/25336) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - Fixed some corner cases when `Matrix.eigenvals` gives wrong result when `multiplicity=False`. ([#25283](https://github.com/sympy/sympy/pull/25283) by [@sylee957](https://github.com/sylee957))

  * Fixed bug where LUsolve() ignored the iszerofunc kwarg. ([#24950](https://github.com/sympy/sympy/pull/24950) by [@moorepants](https://github.com/moorepants))

  * Implemented diff support for `BlockMatrix`. ([#24866](https://github.com/sympy/sympy/pull/24866) by [@TJStienstra](https://github.com/TJStienstra))

  * Implemented `hat` and `vee` operations for matrices. ([#24825](https://github.com/sympy/sympy/pull/24825) by [@evbernardes](https://github.com/evbernardes))

* ntheory
  * Added index calculus as a new method for discrete_log ([#26488](https://github.com/sympy/sympy/pull/26488) by [@teschlg](https://github.com/teschlg))

  * Fixed outputs for floating point number for isprime ([#26516](https://github.com/sympy/sympy/pull/26516) by [@shishir-11](https://github.com/shishir-11))

  * .discrete_log now computes the order and its factorization in one pass ([#26487](https://github.com/sympy/sympy/pull/26487) by [@teschlg](https://github.com/teschlg))

  * DEPRECATION : moved `primenu`, `primeomega`, `totient`, `reduce_totient`, `divisor_sigma`, `primepi`, `npartitions`, `legendre_symbol`, `jacobi_symbol` from `ntheory` to `functions`. Code that imports these functions from top-level like ``from sympy import mobius`` will continue to work fine. However code that imports these from the fully qualified module like ``from sympy.ntheory import mobius`` or ``from sympy.ntheory.residue_ntheory import mobius`` will now see a deprecation warning. The new location for these functions is in ``sympy.functions`` but the intended way to import them is still from top-level like ``from sympy import mobius``. ([#26050](https://github.com/sympy/sympy/pull/26050) by [@haru-44](https://github.com/haru-44))

  * DEPRECATION : moved `udivisor_sigma` from `ntheory` to `functions`. The code `from sympy.ntheory.factor_ import udivisor_sigma` needs to be modified to `from sympy.functions import udivisor_sigma`. ([#26050](https://github.com/sympy/sympy/pull/26050) by [@haru-44](https://github.com/haru-44))

  * BREAKING CHANGE : moved `mobius` from `nthoey` to `functions` ([#26042](https://github.com/sympy/sympy/pull/26042) by [@haru-44](https://github.com/haru-44))

  * Made cycle_length docs and behaviour consistent with each other and with cited
  Wikipedia description of Brent's method ([#25923](https://github.com/sympy/sympy/pull/25923) by [@coreycerovsek](https://github.com/coreycerovsek))

  * Moved `is_mersenne_prime` from `factor_` to `primetest` ([#25905](https://github.com/sympy/sympy/pull/25905) by [@haru-44](https://github.com/haru-44))

  * Added `primetest.proth_test` ([#25898](https://github.com/sympy/sympy/pull/25898) by [@haru-44](https://github.com/haru-44))

  * Removed `_ismersenneprime` and `_isperfect`. ([#25881](https://github.com/sympy/sympy/pull/25881) by [@haru-44](https://github.com/haru-44) and [@smichr](https://github.com/smichr))

  * fixes the numerical evaluation of `npartitions`. ([#24293](https://github.com/sympy/sympy/pull/24293) by [@maciejskorski](https://github.com/maciejskorski) and [@smichr](https://github.com/smichr))

  * Moved `_lucas_sequence` from `ntheory.primetest` to `external.ntheory`. And removed `primetest._lucas_selfridge_params`. ([#25826](https://github.com/sympy/sympy/pull/25826) by [@haru-44](https://github.com/haru-44))

  * Changed `quadratic_congruence` argument name from `p` to `n` ([#25689](https://github.com/sympy/sympy/pull/25689) by [@haru-44](https://github.com/haru-44))

  * Add `is_fermat_pseudoprime` and `is_euler_jacobi_pseudoprime` functions ([#25671](https://github.com/sympy/sympy/pull/25671) by [@haru-44](https://github.com/haru-44))

  * The behavior of `is_euler_pseudoprime` has changed. Composite numbers that used to return `False` may now also return `True`. ([#25629](https://github.com/sympy/sympy/pull/25629) by [@haru-44](https://github.com/haru-44) and [@smichr](https://github.com/smichr))

  * Speed up `totientrange`. ([#25631](https://github.com/sympy/sympy/pull/25631) by [@yuanyelele](https://github.com/yuanyelele))

  * removed `_product` ([#25598](https://github.com/sympy/sympy/pull/25598) by [@haru-44](https://github.com/haru-44))

  * files moved to `intfunc` from `factor_` (trailing) ([#25534](https://github.com/sympy/sympy/pull/25534) by [@smichr](https://github.com/smichr))

  * Arguments of `factorint` can now be added to the arguments of `primefactors`. ([#25284](https://github.com/sympy/sympy/pull/25284) by [@haru-44](https://github.com/haru-44))

  * `nthroot_mod` output when `all_roots=False` is not an int or None ([#25269](https://github.com/sympy/sympy/pull/25269) by [@haru-44](https://github.com/haru-44))

  * Add new function `kronecker_symbol` ([#25299](https://github.com/sympy/sympy/pull/25299) by [@haru-44](https://github.com/haru-44))

  * Added `sieve_interval` option to `Sieve` ([#25204](https://github.com/sympy/sympy/pull/25204) by [@haru-44](https://github.com/haru-44))

  * Corrected modular arithmetic for elliptic curves. ([#25141](https://github.com/sympy/sympy/pull/25141) by [@DarkNisa](https://github.com/DarkNisa) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Let `continued_fraction_convergents` accept standard representation of periodic continued fractions as such might be returned by `continued_fraction` and `continued_fraction_periodic`. ([#25063](https://github.com/sympy/sympy/pull/25063) by [@cai-lw](https://github.com/cai-lw))

  * Added `smallest` option to `primitive_root` ([#24883](https://github.com/sympy/sympy/pull/24883) by [@haru-44](https://github.com/haru-44) and [@smichr](https://github.com/smichr))

  * removed `_is_nthpow_residue_bign` ([#25045](https://github.com/sympy/sympy/pull/25045) by [@haru-44](https://github.com/haru-44))

  * removed `_polynomial_congruence_prime`, `_diff_poly`, `_val_poly` ([#25039](https://github.com/sympy/sympy/pull/25039) by [@haru-44](https://github.com/haru-44))

  * removed `_nthroot_mod2` ([#25036](https://github.com/sympy/sympy/pull/25036) by [@haru-44](https://github.com/haru-44))

  * Created functions `binomial_mod` and `_binomial_mod_prime_power` which can
    be used to calculate large binomial coefficients modulo arbitrary numbers ([#24891](https://github.com/sympy/sympy/pull/24891) by [@LaurenceWarne](https://github.com/LaurenceWarne))

* parsing
  * Replaced 3 assert statements with if statements that throw exceptions. ([#26536](https://github.com/sympy/sympy/pull/26536) by [@ethandeguire](https://github.com/ethandeguire))

  * Python 3.13 compatibility ([#26386](https://github.com/sympy/sympy/pull/26386) by [@jamesjer](https://github.com/jamesjer))

  * Fixed a bug in the Mathematica parser parsing rational objects Rational[p,q]. ([#25717](https://github.com/sympy/sympy/pull/25717) by [@jcwhitehead](https://github.com/jcwhitehead))

  * The Lark-based parser now allows customizability by allowing the user to specify their own LaTeX grammar file. ([#25634](https://github.com/sympy/sympy/pull/25634) by [@wermos](https://github.com/wermos))

  * The Lark-based LaTeX parser now supports parsing derivative-related expressions. ([#25626](https://github.com/sympy/sympy/pull/25626) by [@wermos](https://github.com/wermos))

  * `parse_latex_lark` is now visible from `sympy.parsing.latex`. ([#25535](https://github.com/sympy/sympy/pull/25535) by [@wermos](https://github.com/wermos))

  * The Lark-based parser now supports Min, Max, and Bra and Ket. ([#25552](https://github.com/sympy/sympy/pull/25552) by [@wermos](https://github.com/wermos))

  * The Lark-based LaTeX parser now evaluates the input string and returns the result. For example, `"\sqrt{\frac{12}{6}}"` will re turn `\sqrt(2)` now. The previous behavior can achieved by using the `evaluate(False)` context manager. ([#25515](https://github.com/sympy/sympy/pull/25515) by [@wermos](https://github.com/wermos))

  * Added a Lark-based LaTeX parser. ([#25324](https://github.com/sympy/sympy/pull/25324) by [@Upabjojr](https://github.com/Upabjojr) and [@wermos](https://github.com/wermos))

  * The 'strict' parameter is introduced as an additional option in the parse_latex. When set to true, it throws exceptions for invalid formulas. ([#25168](https://github.com/sympy/sympy/pull/25168) by [@zzc0430](https://github.com/zzc0430))

* physics.biomechanics
  * Added biomechanical modeling introduction and model example tutorials. ([#25525](https://github.com/sympy/sympy/pull/25525) by [@brocksam](https://github.com/brocksam) and [@moorepants](https://github.com/moorepants))

  * Created a new module that acts to extend physics.mechanics with biomechanical modelling functionality. ([#25772](https://github.com/sympy/sympy/pull/25772) by [@brocksam](https://github.com/brocksam))

  * Implemented musculotendon characteristic curves for tendon and muscle fiber force-length and force-velocity relationships based on De Groote et al., 2016. ([#25772](https://github.com/sympy/sympy/pull/25772) by [@brocksam](https://github.com/brocksam))

  * Implemented classes for modeling activation dynamics, including first-order activation dynamics based on De Groote et al., 2016. ([#25772](https://github.com/sympy/sympy/pull/25772) by [@brocksam](https://github.com/brocksam))

  * Implemented classes for modeling musculotendons with both rigid and elastic tendon musculotendon dynamics. ([#25772](https://github.com/sympy/sympy/pull/25772) by [@brocksam](https://github.com/brocksam))

  * Symengine backend support removed. ([#25617](https://github.com/sympy/sympy/pull/25617) by [@moorepants](https://github.com/moorepants))

* physics.continuum_mechanics
  * solve method implemented in the cable class ([#25461](https://github.com/sympy/sympy/pull/25461) by [@Ishanned](https://github.com/Ishanned) and [@shishir-11](https://github.com/shishir-11))

  * Changed `apply_support()` to prevent having to create unknown reaction symbols. ([#26569](https://github.com/sympy/sympy/pull/26569) by [@mvg2002](https://github.com/mvg2002))

  * Improved the schematic view produced by the `Beam.draw` method. ([#24073](https://github.com/sympy/sympy/pull/24073) by [@Davide-sd](https://github.com/Davide-sd) and [@smichr](https://github.com/smichr))

  * fixed doctests in `beam.py` and `truss.py` ([#25478](https://github.com/sympy/sympy/pull/25478) by [@Davide-sd](https://github.com/Davide-sd))

  * Methods of Truss class now accept multiple inputs ([#25171](https://github.com/sympy/sympy/pull/25171) by [@Ishanned](https://github.com/Ishanned))

  * Implemented the cable class, along with methods to add/remove/change supports and loads ([#25272](https://github.com/sympy/sympy/pull/25272) by [@Ishanned](https://github.com/Ishanned))

* physics.control
  * Added support for using Feedback as a TransferFunction. ([#26293](https://github.com/sympy/sympy/pull/26293) by [@abhiphile](https://github.com/abhiphile))

  * Added methods to get the numerator and denominator of TransferFunction. ([#26293](https://github.com/sympy/sympy/pull/26293) by [@abhiphile](https://github.com/abhiphile))

  * Added function to get the expression for the Feedback object. ([#26293](https://github.com/sympy/sympy/pull/26293) by [@abhiphile](https://github.com/abhiphile))

  * Added support for using Feedback as a TransferFunction. ([#26228](https://github.com/sympy/sympy/pull/26228) by [@abhiphile](https://github.com/abhiphile))

  * Added the state space model ([#25473](https://github.com/sympy/sympy/pull/25473) by [@anutosh491](https://github.com/anutosh491) and [@faze-geek](https://github.com/faze-geek))

  * Added eval_frequency method to TransferFunction and TransferFunctionMatrix class. ([#25555](https://github.com/sympy/sympy/pull/25555) by [@faze-geek](https://github.com/faze-geek))

  * Added phase and gain margins for transfer functions. ([#25418](https://github.com/sympy/sympy/pull/25418) by [@faze-geek](https://github.com/faze-geek))

  * Modified the behavior of division of Transfer Functions. ([#25329](https://github.com/sympy/sympy/pull/25329) by [@faze-geek](https://github.com/faze-geek) and [@smichr](https://github.com/smichr))

  * Added support for phase unwrap in bode plot ([#25463](https://github.com/sympy/sympy/pull/25463) by [@faze-geek](https://github.com/faze-geek))

  *  XXX: REMOVE BOTH RELEASE NOTES LATER. Reverted evalfr method to TransferFunction and TransferFunctionMatrix class. ([#25409](https://github.com/sympy/sympy/pull/25409) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@sympy](https://github.com/sympy))

  * Added evalfr method to TransferFunction and TransferFunctionMatrix class. ([#25335](https://github.com/sympy/sympy/pull/25335) by [@faze-geek](https://github.com/faze-geek))

  * Added Instantiation methods for Transfer Functions ([#25287](https://github.com/sympy/sympy/pull/25287) by [@faze-geek](https://github.com/faze-geek))

  * Add gbt and forware_diff in Control API ([#24984](https://github.com/sympy/sympy/pull/24984) by [@bugmaker2](https://github.com/bugmaker2))

* physics.mechanics
  * implemented `DuffingSpring` to model the force exerted by a nonlinear spring, based on the Duffing equation ([#26438](https://github.com/sympy/sympy/pull/26438) by [@eh111eh](https://github.com/eh111eh))

  * Implemented System.velocity_constraints to allow overwriting the automatically computed velocity constraints. ([#26374](https://github.com/sympy/sympy/pull/26374) by [@tjstienstra](https://github.com/tjstienstra))

  * BREAKING CHANGE: Deprecate Body class ([#26179](https://github.com/sympy/sympy/pull/26179) by [@tjstienstra](https://github.com/tjstienstra))

  * BREAKING CHANGE: Deprecate JointsMethod ([#26179](https://github.com/sympy/sympy/pull/26179) by [@tjstienstra](https://github.com/tjstienstra))

  * Improve `Point.vel` warning message. ([#25708](https://github.com/sympy/sympy/pull/25708) by [@TJStienstra](https://github.com/TJStienstra))

  * Symengine backend support removed. ([#25617](https://github.com/sympy/sympy/pull/25617) by [@moorepants](https://github.com/moorepants))

  * Adds an actuator module that provides an actuator base class and four specific implementations: ForceActuator, LinearSpring, LinearDamper, TorqueAcutator. ([#25518](https://github.com/sympy/sympy/pull/25518) by [@brocksam](https://github.com/brocksam) and [@moorepants](https://github.com/moorepants))

  * Adds module for constructing force pathways to physics.mechanics. Includes a linear pathway and wrapping pathway. ([#25511](https://github.com/sympy/sympy/pull/25511) by [@brocksam](https://github.com/brocksam) and [@moorepants](https://github.com/moorepants))

  * Wrapping geometry module with a Sphere and Cylinder added for facilitating eventual force actuator wrapping needs. ([#25510](https://github.com/sympy/sympy/pull/25510) by [@brocksam](https://github.com/brocksam) and [@moorepants](https://github.com/moorepants))

  * Added a `linear_solver` kwarg to `Linearizer` and then `KanesMethod` and `LagrangesMethod` allowing users to supply alternative linear equation solvers. This is necessary to avoid divide-by-zero in more complicated symbolic expressions. ([#24896](https://github.com/sympy/sympy/pull/24896) by [@moorepants](https://github.com/moorepants))

  * Fixed test_kane3.py (bicycle example) and re-enabled in the test suite. ([#24896](https://github.com/sympy/sympy/pull/24896) by [@moorepants](https://github.com/moorepants))

  * Implemented a new `System` object to do the book-keeping of all your mechanics objects. ([#24962](https://github.com/sympy/sympy/pull/24962) by [@TJStienstra](https://github.com/TJStienstra))

  * Implemented `Force` and `Torque` objects to store the location and vector of the load. ([#24924](https://github.com/sympy/sympy/pull/24924) by [@smichr](https://github.com/smichr) and [@TJStienstra](https://github.com/TJStienstra))

  * BREAKING: moved the gravity function from `physics.mechanics.functions.py` to `physics.mechanics.loads.py` ([#24924](https://github.com/sympy/sympy/pull/24924) by [@smichr](https://github.com/smichr) and [@TJStienstra](https://github.com/TJStienstra))

  * Implemented `Inertia`, an object to store the quantity and reference of an inertia. ([#24889](https://github.com/sympy/sympy/pull/24889) by [@TJStienstra](https://github.com/TJStienstra))

  * BREAKING: moved the inertia functions from `physics.mechanics.functions.py` to `physics.mechanics.inertia.py` ([#24889](https://github.com/sympy/sympy/pull/24889) by [@TJStienstra](https://github.com/TJStienstra))

  * Added the option to specify the linear solvers used in `KanesMethod` ([#24905](https://github.com/sympy/sympy/pull/24905) by [@TJStienstra](https://github.com/TJStienstra))

  * Fixed a bug with `KanesMethod.forcing`, which could formerly contain derivatives of the generalized coordinates. ([#24890](https://github.com/sympy/sympy/pull/24890) by [@TJStienstra](https://github.com/TJStienstra))

  * Make `Particle` and `RigidBody` compatible with the joints framework. ([#24830](https://github.com/sympy/sympy/pull/24830) by [@TJStienstra](https://github.com/TJStienstra))

* physics.quantum
  * Change the baseclass of `IdentityOperator` from `Operator` to `HermitianOperator` and `UnitaryOperator` ([#24910](https://github.com/sympy/sympy/pull/24910) by [@vtomole](https://github.com/vtomole))

  * Allowed `Dagger` to treat unrecognized inputs and stay unevaluated. ([#24850](https://github.com/sympy/sympy/pull/24850) by [@akhmerov](https://github.com/akhmerov))

  * Implemented fermion exponentiation. ([#25072](https://github.com/sympy/sympy/pull/25072) by [@iarayad](https://github.com/iarayad))

  * Fix normal_ordered_form of multiple fermions ([#25074](https://github.com/sympy/sympy/pull/25074) by [@iarayad](https://github.com/iarayad))

  * TensorProduct now processes immutable matrices and mutable matrices alike. Fixed a bug that TensorProduct didn't compute the result matrix if the argument matrices were immutable. ([#24993](https://github.com/sympy/sympy/pull/24993) by [@Costor](https://github.com/Costor))

* physics.units
  * Fixed a bug with convert_to function. ([#26612](https://github.com/sympy/sympy/pull/26612) by [@JotacBravo](https://github.com/JotacBravo) and [@smichr](https://github.com/smichr))

  * Fixed a bug with convert_to function. ([#26423](https://github.com/sympy/sympy/pull/26423) by [@Henrique-S123](https://github.com/Henrique-S123))

  * Added kilonewtons and meganewtons to the physics submodule ([#25976](https://github.com/sympy/sympy/pull/25976) by [@PascalGitz](https://github.com/PascalGitz))

  * Fix incorrect cancellation of dimensions when performing substitutions with negative coefficients ([#25382](https://github.com/sympy/sympy/pull/25382) by [@mgreminger](https://github.com/mgreminger))

  * Corrected the bug in multiplication between prefix and quantity, e.g. milli * W = 1 which should be W/1000. ([#24909](https://github.com/sympy/sympy/pull/24909) by [@HieuLCM](https://github.com/HieuLCM))

* physics.vector
  * Improved speed of Point/Frame partial_velocity methods ([#26384](https://github.com/sympy/sympy/pull/26384) by [@ricdigi](https://github.com/ricdigi))

  * Improved speed of partial_velocity() ([#26367](https://github.com/sympy/sympy/pull/26367) by [@ricdigi](https://github.com/ricdigi))

  * Implemented `ReferenceFrame.orient_dcm` to match the direction `ReferenceFrame.dcm`. ([#25916](https://github.com/sympy/sympy/pull/25916) by [@harshkasat](https://github.com/harshkasat) and [@TJStienstra](https://github.com/TJStienstra))

  * Symengine backend support removed. ([#25617](https://github.com/sympy/sympy/pull/25617) by [@moorepants](https://github.com/moorepants))

  * Removed use of Vector.simp in the documentation and unit tests. ([#24977](https://github.com/sympy/sympy/pull/24977) by [@moorepants](https://github.com/moorepants) and [@TJStienstra](https://github.com/TJStienstra))

  * Added access to unit dyads and unit dyadic directly from ReferenceFrame objects. ([#24974](https://github.com/sympy/sympy/pull/24974) by [@kostas-rigan](https://github.com/kostas-rigan))

* physics.wigner
  * Modify the behavior of  `physics.wigner.wigner_3j` ([#26654](https://github.com/sympy/sympy/pull/26654) by [@xzdlj](https://github.com/xzdlj))

  * Fixed a bug with the `wigner_d_small` function. ([#25611](https://github.com/sympy/sympy/pull/25611) by [@gnrraphi](https://github.com/gnrraphi))

* plotting
  * Fixed an issue which caused plotting using backend='text' to error. ([#26484](https://github.com/sympy/sympy/pull/26484) by [@SamLubelsky](https://github.com/SamLubelsky))

  * Add 'sign' sympy-to-numpy same function ([#25729](https://github.com/sympy/sympy/pull/25729) by [@satels](https://github.com/satels))

  * Improved support for custom labels and rendering options in plotting functions ([#25531](https://github.com/sympy/sympy/pull/25531) by [@Davide-sd](https://github.com/Davide-sd))

  * Refactoring of  `*Series` classes of the plotting module in order to enable interactive-widgets plots. ([#25469](https://github.com/sympy/sympy/pull/25469) by [@Davide-sd](https://github.com/Davide-sd))

  * Moved plotting `*Backend` classes from `sympy.plotting.plot` to new submodule `sympy.plotting.backends`. ([#25462](https://github.com/sympy/sympy/pull/25462) by [@Davide-sd](https://github.com/Davide-sd))

  * Moved all plotting `*Series` classes from `sympy.plotting.plot` to `sympy.plotting.series`. ([#25427](https://github.com/sympy/sympy/pull/25427) by [@Davide-sd](https://github.com/Davide-sd))

  * Implementing the `get_data` method for plotting series. ([#25414](https://github.com/sympy/sympy/pull/25414) by [@Davide-sd](https://github.com/Davide-sd) and [@smichr](https://github.com/smichr))

  * BREAKING CHANGE: Changed relationship between `Plot` and `*Backend` classes. Moving from composition to inheritance. ([#25132](https://github.com/sympy/sympy/pull/25132) by [@Davide-sd](https://github.com/Davide-sd))

  * DEPRECATION: Deprecating `markers`, `annotations`, `fill`, `rectangles` properties of the `Plot` class. These can still be provided as keyword arguments to the `plot` function but setting the attributes on the returned `Plot` object is now deprecated. ([#25117](https://github.com/sympy/sympy/pull/25117) by [@Davide-sd](https://github.com/Davide-sd))

  * Replacing `nb_of_points_*` keyword arguments of plotting module ([#25120](https://github.com/sympy/sympy/pull/25120) by [@Davide-sd](https://github.com/Davide-sd))

* polys
  * python-flint versions 0.6.0-0.9.0 will be used automatically for the ground types. It is still possible to force the use of other versions of python-flint by setting `SYMPY_GROUND_TYPES=flint`. ([#26759](https://github.com/sympy/sympy/pull/26759) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The galois_resolvents.py file is now only imported when needed which prevents hitting the RecursionLimit during `import sympy` under debug builds of CPython. Fixes gh-26692. ([#26755](https://github.com/sympy/sympy/pull/26755) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A bug in `poly(expr)` involving mixed integer and rational coefficients was fixed. This indirectly fixes some other things like `solve` for some inputs where previously an exception was raised. ([#26669](https://github.com/sympy/sympy/pull/26669) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A bug in `apart(full=True)` was fixed. Previously incorrect results might be returned if the expression contained floats. ([#26649](https://github.com/sympy/sympy/pull/26649) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A serious bug in factorisation of multivariate polynomials over extension fields was fixed. Previously, incorrect results were returned in some cases. The bug would most likely manifest when calling `factor` on an expression with more than one symbol and the complex unit `I`. ([#26515](https://github.com/sympy/sympy/pull/26515) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A bug in the Poly method `is_sqf` was fixed. Previously some multivariate polynomials were incorrectly reported as being square-free. ([#26515](https://github.com/sympy/sympy/pull/26515) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * BREAKING CHANGE: The `sqf_norm` function and `Poly.sqf_norm` functions are now changed to return a list of integer shifts instead of a single integer shift. This is not a backwards compatible change but is needed because in general in the multivariate case different shifts are needed for each variable. ([#26515](https://github.com/sympy/sympy/pull/26515) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A new `shift_list` method is added to `Poly` and other polynomial types for computing shifts of multivariate polynomials. ([#26515](https://github.com/sympy/sympy/pull/26515) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Some documentation was added for internal routines in the polys module. ([#26515](https://github.com/sympy/sympy/pull/26515) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The ground types will use python-flint by default if it is installed and the version of python-flint is `0.6.*`. The `SYMPY_GROUND_TYPES` environment variable can be used to choose alternative ground types (`python` or `gmpy2`) even if python-flint is installed or to force the use of python-flint even if it has a different version (set `SYMPY_GROUND_TYPES=flint` explicitly). By default if available then the python-flint ground types will be preferred over gmpy2 ground types. A warning will be emitted during the import of sympy if a non-matching version of python-flint is installed. ([#26550](https://github.com/sympy/sympy/pull/26550) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * `chebyshevt_poly(n, x)` was made faster for large `n`. ([#26548](https://github.com/sympy/sympy/pull/26548) by [@haru-44](https://github.com/haru-44))

  * A bug in `sqf` was fixed. Previously incorrect results were returned in some cases when computing the square free factorisation of multivariate polynomials. ([#26514](https://github.com/sympy/sympy/pull/26514) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Improved `dup_clear_denoms` function's efficiency in symbolic computations. ([#26180](https://github.com/sympy/sympy/pull/26180) by [@mohakmalviya](https://github.com/mohakmalviya) and [@sylee957](https://github.com/sylee957))

  * Fixed a bug which gives incorrect results in finding sqf_list for polynomials. ([#26182](https://github.com/sympy/sympy/pull/26182) by [@abhiphile](https://github.com/abhiphile))

  * The domain is_Exact and get_exact methods now correctly handle composite domains like polynomial rings and `CC.get_exact()` now gives `QQ_I`. ([#25982](https://github.com/sympy/sympy/pull/25982) by [@gschintgen](https://github.com/gschintgen) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Missing conversion methods were added for the EX domain. This fixes a bug when integrating expressions involving complex numbers and floats. ([#25889](https://github.com/sympy/sympy/pull/25889) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The `GF(p)` domains will now use python-flint's nmod or `fmpz_mod` implementation with `GROUND_TYPES=flint`. This makes calculations with `GF(p)` significantly faster. ([#25663](https://github.com/sympy/sympy/pull/25663) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * DEPRECATION: Ordered comparisons like `a < b` with elements of `GF(p)` are now deprecated. When the ground types are `flint` a comparison such as `a < b` will give TypeError but if the ground types are not `flint` then a deprecation warning will be emitted. Also elements of `GF(p)` do not have a `.val` attribute when the ground types are `flint`. ([#25663](https://github.com/sympy/sympy/pull/25663) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The low-level polynomial implementations such as the polynomial domains and types like DMP now return `float('-inf')` rather than SymPy's symbolic `-oo` for `degree(0)`. This is because using `-oo` was making many operations slow e.g. this change made factorisation over the `ZZ_I` or `QQ_I` domains 4x faster for one case. ([#25784](https://github.com/sympy/sympy/pull/25784) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The ANP class which is used to represent elements of an algebraic field is now built on top of the DMP class which is used to represent dense polynomials. This means that algebraic number fields like `QQ<sqrt(2)>` can benefit from the speed improvements of python-flint when the ground types are set to flint. ([#25764](https://github.com/sympy/sympy/pull/25764) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * When the ground types are set to flint, python-flint's univariate integer and rational polynomials will be used which can speed up most operations with Poly as well as high-level functions like factor that use Poly internally. ([#25722](https://github.com/sympy/sympy/pull/25722) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * fixed bug in dup_zz_heu_gcd and dmp_zz_heu_gcd ([#25725](https://github.com/sympy/sympy/pull/25725) by [@smichr](https://github.com/smichr))

  * BREAKING CHANGE: Unification of domains like `GF(p)` with `ZZ` or other domains would previously result in `ZZ` (or any other domain). This now results in a UnificationFailed error. Previously unification like e.g. `GF(2).unify(GF(3))` would unify to the large characteristic but this now results in UnificationFailed. ([#25666](https://github.com/sympy/sympy/pull/25666) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * DEPRECATED: The `.to_int()` method of `GF(p)` elements is moved to the domain rather than being a method of the elements and element method is deprecated.  Previously you could do `K = GF(3); a = K(2); ai = a.to_int()`. Now `a.to_int()` is deprecated and it should be `ai = K.to_int(a)`. The purpose of this change is that limiting the behaviour that is expected directly from the elements of `GF(p)` makes it possible to swap in the more efficient implementation provided by python-flint's `nmod`. See the deprecation docs for more explanation. ([#25652](https://github.com/sympy/sympy/pull/25652) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * BREAKING CHANGE: The `__int__` method of `GF(p)` elements is now changed so that `int(a)` always returns the value of `a` as an integer mod `p` rather than the symmetric version that sometimes returns negative numbers. Use `K.to_int(a)` for the symmetric version. The purpose of this change is that limiting the behaviour that is expected directly from the elements of `GF(p)` makes it possible to swap in the more efficient implementation provided by python-flint's `nmod`. See the deprecation docs for more explanation. ([#25652](https://github.com/sympy/sympy/pull/25652) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A new ground type option is added to use python-flint for the ground types rather than Python or gmpy2. For now this is experimental and is not used by default but can be enabled by installing `python-flint` and setting the environment variable `SYMPY_GROUND_TYPES=flint` before importing SymPy. With `GROUND_TYPES=flint` the `ZZ` and `QQ` poly domains will use `flint.fmpz` and `flint.fmpq` rather than `gmpy2.mpz` and `gmpy2.mpq`. This should not lead to any noticeable difference in behaviour for ordinary usage of SymPy but might have an effect on performance in some cases. Both `gmpy2` and `python-flint` use GMP internally so for pure integer/rational arithmetic they should mostly have comparable performance. Adding `GROUND_TYPES=flint` lays the ground work for adding other flint types that gmpy2 does not have such as polynomials and matrices in future which will bring significant future speedups for SymPy. ([#25474](https://github.com/sympy/sympy/pull/25474) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A top-level function `all_roots` is added as a shorthand for calling the `Poly.all_roots` method. ([#25330](https://github.com/sympy/sympy/pull/25330) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Added `is_square` and `exsqrt` methods for abstract `Domain` and `ZZ`, `QQ`, `RR`, `CC,` `FF`. ([#25095](https://github.com/sympy/sympy/pull/25095) by [@cai-lw](https://github.com/cai-lw))

  * Fixed a bug where `CRootOf` raised `KeyError` on irreducibles with negative lead coeff. ([#24979](https://github.com/sympy/sympy/pull/24979) by [@skieffer](https://github.com/skieffer))

  * A bug in factor_list was fixed. Previously factor_list might fail with an exception when factoring over EX e.g. an expression involving radicals like `sqrt(2)`. This was causing some integral computations to fail with the same exception. ([#24958](https://github.com/sympy/sympy/pull/24958) by [@oscarbenjamin](https://github.com/oscarbenjamin))

* printing
  * Fixed issue with printing latex of `Array`. ([#26656](https://github.com/sympy/sympy/pull/26656) by [@xzdlj](https://github.com/xzdlj))

  * Fixed issue with latex output for unevaluated Mul. ([#26558](https://github.com/sympy/sympy/pull/26558) by [@xzdlj](https://github.com/xzdlj))

  * fixed a bug in printing the boolean operators with the maple printer ([#26426](https://github.com/sympy/sympy/pull/26426) by [@voffch](https://github.com/voffch))

  * Raise ValueError if Symbol does not print to valid C variable name. ([#26360](https://github.com/sympy/sympy/pull/26360) by [@moorepants](https://github.com/moorepants))

  * Added options for printing adjoint symbol in latex. ([#26339](https://github.com/sympy/sympy/pull/26339) by [@mohamedrezk122](https://github.com/mohamedrezk122))

  - Fixed LaTeX printing of matrix elements of subscripted matrix symbol giving LaTeX with parsing errors. For example, `X_a[0, 0]` will print as `{X_{a}}_{0,0}` ([#26201](https://github.com/sympy/sympy/pull/26201) by [@sylee957](https://github.com/sylee957))

  *  Fix issues of `Min` and `Max` generating wrong code for `jax`. ([#26149](https://github.com/sympy/sympy/pull/26149) by [@virajvekaria](https://github.com/virajvekaria))

  * Code printers for numpy no longer use np.PINF or np.NINF which will be removed in numpy 2.0. ([#26112](https://github.com/sympy/sympy/pull/26112) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * CodePrinter got a new option "strict" (default is generally "True") to raise an exception, instead of generating comments, upon encountering unsupported constructs in a target language. ([#25913](https://github.com/sympy/sympy/pull/25913) by [@bjodah](https://github.com/bjodah))

  * The `parse_latex` function now supports `backend` as a keyword argument. The two backends that are currently available are `ANTLR` and `Lark`. ([#25733](https://github.com/sympy/sympy/pull/25733) by [@smichr](https://github.com/smichr) and [@wermos](https://github.com/wermos))

  * Added a rule in `CodePrinter` to rewrite `SingularityFunction` as `Piecewise` ([#25677](https://github.com/sympy/sympy/pull/25677) by [@Davide-sd](https://github.com/Davide-sd) and [@smichr](https://github.com/smichr))

  * pretty: use combining mark aware centering for equalLengths and stack ([#25673](https://github.com/sympy/sympy/pull/25673) by [@smichr](https://github.com/smichr))

  * pretty: use combining mark aware wrapping ([#25673](https://github.com/sympy/sympy/pull/25673) by [@smichr](https://github.com/smichr))

  * Fixed a bug with printing of expint and polylog. ([#25599](https://github.com/sympy/sympy/pull/25599) by [@bsach64](https://github.com/bsach64))

  * `smtlib_code(Float(0))` now gives `'0.0'` instead of `''` and `smtlib_code(.00003)` gives `'(* 3.0 (^ 10 -5))'` instead of '3.00000000000000e-5'. ([#25524](https://github.com/sympy/sympy/pull/25524) by [@TiloRC](https://github.com/TiloRC))

  * Fix cases where NumPyPrinter CodePrinter generates code with incorrect precedence when rewriting functions. ([#25514](https://github.com/sympy/sympy/pull/25514) by [@mgreminger](https://github.com/mgreminger))

  * Fixed a bug that prohibited users from defining custom JAX printing for custom classes, which can now be done by defining a `_jaxcode` method. ([#25439](https://github.com/sympy/sympy/pull/25439) by [@brocksam](https://github.com/brocksam))

  * make SMT-Lib printer handle some predicates from the new assumptions ([#25245](https://github.com/sympy/sympy/pull/25245) by [@TiloRC](https://github.com/TiloRC))

  * Fixed a bug with printing Lambdas. Formerly, the signature was printed incorrectly as `<tuple>`. ([#25062](https://github.com/sympy/sympy/pull/25062) by [@dweindl](https://github.com/dweindl))

* series
  * Implemented _eval_as_leading_term function for Si function and added tests for the same. ([#26209](https://github.com/sympy/sympy/pull/26209) by [@anutosh491](https://github.com/anutosh491))

  * Added leading term and nseries methods for Mod Class. ([#25279](https://github.com/sympy/sympy/pull/25279) by [@anutosh491](https://github.com/anutosh491))

* sets
  * interval intersection will keep Float boundaries in preference to Rational if the underlying values are the same ([#25662](https://github.com/sympy/sympy/pull/25662) by [@smichr](https://github.com/smichr))

  * `Intersection.__new__` now accepts only an explicit keyword-only argument `evaluate` rather than `**kwargs`. ([#24794](https://github.com/sympy/sympy/pull/24794) by [@Jay-Patankar](https://github.com/Jay-Patankar) and [@oscarbenjamin](https://github.com/oscarbenjamin))

* simplify
  * Prevent RecursionError when simplifying expressions with floating-point coefficients on a non-commutative symbol ([#26557](https://github.com/sympy/sympy/pull/26557) by [@rrodenbusch](https://github.com/rrodenbusch))

  * TR3 and TR4 of fu will now work with unevaluated numbers in trig functions; previously such numbers were unchanged ([#26390](https://github.com/sympy/sympy/pull/26390) by [@smichr](https://github.com/smichr))

  - Fixed an issue where noncommutative symbols with trigonometric functions would give incorrect simplification results. For example, `simplify(2*cos(x)*sin(x)*B*A + cos(x)**2)` ([#25595](https://github.com/sympy/sympy/pull/25595) by [@sylee957](https://github.com/sylee957))

  * Fixed a bug where cse adds temporary variables sharing names with symbols already in the expression. ([#25248](https://github.com/sympy/sympy/pull/25248) by [@jokasimr](https://github.com/jokasimr))

  * Fix parsing of factorial syntax for Python 3.12 ([#25224](https://github.com/sympy/sympy/pull/25224) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@pablogsal](https://github.com/pablogsal))

* solvers
  * Added a new solver for logarithmic equations. ([#26444](https://github.com/sympy/sympy/pull/26444) by [@samuelard7](https://github.com/samuelard7))

  * The internal function `cornacchia` in the `sympy.solvers.diophantine.diophantine`, which returned `None` when no solution exists, has been changed to return `set()`. ([#26314](https://github.com/sympy/sympy/pull/26314) by [@haru-44](https://github.com/haru-44))

  * The function `gaussian_reduce` which is an internal helper used by `diophantine` was refactored and its own internal helper functions `dot` and `norm` were removed from the `sympy.solvers.diophantine.diophantine` module. ([#26282](https://github.com/sympy/sympy/pull/26282) by [@haru-44](https://github.com/haru-44))

  -   `dsolve()` can solve BDE when division appears. ([#26122](https://github.com/sympy/sympy/pull/26122) by [@hacquees](https://github.com/hacquees))

  * A bug in `solveset` due to incorrect handling of Dummy symbols was fixed. Previously the `stationary_points` function might return incorrect results or raise an error due to this bug. ([#26089](https://github.com/sympy/sympy/pull/26089) by [@Ravindu-Hirimuthugoda](https://github.com/Ravindu-Hirimuthugoda))

  * Implemented `invert`ing of complex-valued trigonometric or hyperbolic functions. ([#26004](https://github.com/sympy/sympy/pull/26004) by [@gschintgen](https://github.com/gschintgen))

  * Improved `solveset` by using the inverter more often for trigonometric or hyperbolic equations. ([#26004](https://github.com/sympy/sympy/pull/26004) by [@gschintgen](https://github.com/gschintgen))

  * Added domain checking to the real-valued trigonometric inverter used by `solveset`. ([#26004](https://github.com/sympy/sympy/pull/26004) by [@gschintgen](https://github.com/gschintgen))

  * nonlinsolve: Fix two bugs related to solving systems involving trigonometric functions. (Wrong results fixed.) ([#26004](https://github.com/sympy/sympy/pull/26004) by [@gschintgen](https://github.com/gschintgen))

  * Correct the erroneous result generated by `reduce_inequalities` and make the necessary adjustments. ([#25989](https://github.com/sympy/sympy/pull/25989) by [@Ravindu-Hirimuthugoda](https://github.com/Ravindu-Hirimuthugoda))

  * Implemented solving by inverting of hyperbolic equations over the reals in `solveset`. ([#25977](https://github.com/sympy/sympy/pull/25977) by [@gschintgen](https://github.com/gschintgen))

  * `sum_of_squares(n,k)` will exit more quickly when there are many factors of 4 in n and k is 3 ([#25967](https://github.com/sympy/sympy/pull/25967) by [@haru-44](https://github.com/haru-44) and [@smichr](https://github.com/smichr))

  * other special cases (when `k==3` or `k==4`) will more also return None more quickly ([#25967](https://github.com/sympy/sympy/pull/25967) by [@haru-44](https://github.com/haru-44) and [@smichr](https://github.com/smichr))

  - Fix some incorrect results from solveset solving equations with Mod. ([#25884](https://github.com/sympy/sympy/pull/25884) by [@asmeurer](https://github.com/asmeurer))

  * DiophantineSolutionSet now makes solution tuples canonical wrt sign ([#25830](https://github.com/sympy/sympy/pull/25830) by [@smichr](https://github.com/smichr))

  * `linear_eq_to_matrix` now raises TypeError when passing unordered symbols ([#25814](https://github.com/sympy/sympy/pull/25814) by [@haileyHaii](https://github.com/haileyHaii) and [@smichr](https://github.com/smichr))

  * solution no longer dropped for equations involving `x**a = x**b` when `a` and `b` have term or factor in common ([#25803](https://github.com/sympy/sympy/pull/25803) by [@smichr](https://github.com/smichr))

  * `reduce_inequalities` bug fixed so inequalities with non-Rational numbers are handled correctly ([#25766](https://github.com/sympy/sympy/pull/25766) by [@smichr](https://github.com/smichr))

  * `solve_univariate_inequality` is less likely to get hung up on expressions because of inability to verify a solution ([#25758](https://github.com/sympy/sympy/pull/25758) by [@smichr](https://github.com/smichr))

  * improve recognition of sytems involving algebraic trigonometric relationships so algebraic solutions are returned ([#25686](https://github.com/sympy/sympy/pull/25686) by [@smichr](https://github.com/smichr))

  * fewer periodic solutions are returned as solutions to equations like `cos(300*x) - cos(600*x)` ([#25686](https://github.com/sympy/sympy/pull/25686) by [@smichr](https://github.com/smichr))

  * when an expression in Piecewise is 0, solve will attempt to simplify it away before raising an error ([#25570](https://github.com/sympy/sympy/pull/25570) by [@smichr](https://github.com/smichr))

  * `linear_programming` function added. ([#21687](https://github.com/sympy/sympy/pull/21687) by [@orielmalihi](https://github.com/orielmalihi) and [@smichr](https://github.com/smichr))

  * simplex module added with public functions `lpmin`, `lpmax` and `linprog` for dealing with linear optimization ([#25440](https://github.com/sympy/sympy/pull/25440) by [@orielmalihi](https://github.com/orielmalihi), [@smichr](https://github.com/smichr), and [@TiloRC](https://github.com/TiloRC))

  - Fix a recursion error when solving some modular equations. ([#24999](https://github.com/sympy/sympy/pull/24999) by [@asmeurer](https://github.com/asmeurer))

* stats
  - The `compute_density` function adheres to the Abel-Ruffini theorem, raising a ValueError. ([#26095](https://github.com/sympy/sympy/pull/26095) by [@hacquees](https://github.com/hacquees))

  * Corrected minor errors in error messages of hypergeometric ([#25823](https://github.com/sympy/sympy/pull/25823) by [@PabloRuizCuevas](https://github.com/PabloRuizCuevas))

  * Adds the Davis distribution to the pre-built continuous random variables, incuding documentation and tests. ([#24976](https://github.com/sympy/sympy/pull/24976) by [@jremes-foss](https://github.com/jremes-foss))

  - The (internal) `for_rewrite` flag has been renamed to `evaluate`. ([#25000](https://github.com/sympy/sympy/pull/25000) by [@asmeurer](https://github.com/asmeurer))

* tensor
  * Calling match on Tensor instances now accounts for index symmetries ([#26335](https://github.com/sympy/sympy/pull/26335) by [@Kishore96in](https://github.com/Kishore96in))

  * Fixed wrong results of `IndexedBase` with assumptions `commutative=False` and `commutative=True` multiplied together. For example, `u = IndexedBase('u', commutative=False)` and `v = IndexedBase('v')` should work as `t[0]*v[0] == v[0]*t[0]`. ([#26192](https://github.com/sympy/sympy/pull/26192) by [@shishir-11](https://github.com/shishir-11))

  *  Fixed the issue that `commutative=False` assumption is not working with `IndexedBase`. For example, if `t` and `u` are `IndexedBase` with `commutative=False`, `u[0]*t[0]` should not simplify to `u[0]*t[0]`. ([#26051](https://github.com/sympy/sympy/pull/26051) by [@harshkasat](https://github.com/harshkasat), and [@sylee957](https://github.com/sylee957))

  * Substituting a Tensor into a Mul now produces a TensMul as expected. ([#25056](https://github.com/sympy/sympy/pull/25056) by [@Kishore96in](https://github.com/Kishore96in))

  * fix bug in array_derivatives dispatch logic that prevented simplification of array exprs. ([#24854](https://github.com/sympy/sympy/pull/24854) by [@Skylion007](https://github.com/Skylion007))

* utilities
  * Fixed previously incorrect mapping of sympy spherical bessel function to normal scipy bessel function ([#26643](https://github.com/sympy/sympy/pull/26643) by [@deanrp2](https://github.com/deanrp2))

  * Fix bug that caused lambdify to crash on empty tuples. ([#26125](https://github.com/sympy/sympy/pull/26125) by [@mohakmalviya](https://github.com/mohakmalviya))

  * return values are now unique for `signed_permutations` when elements are identical in passed arg ([#25966](https://github.com/sympy/sympy/pull/25966) by [@smichr](https://github.com/smichr))

  * DEPRECATION: The sympy.utilities.pkgdata module is deprecated and will be removed. This module was never really useful and is no longer used in SymPy itself. The stdlib importlib.resources module should be used instead. ([#25753](https://github.com/sympy/sympy/pull/25753) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - Fixed XXE security vulnerability for mathml parsers `mathml.apply_xsl, mathml.c2p`. ([#25007](https://github.com/sympy/sympy/pull/25007) by [@sylee957](https://github.com/sylee957))

* other
  * Slotscheck work fine without extra arguements ([#26225](https://github.com/sympy/sympy/pull/26225) by [@shishir-11](https://github.com/shishir-11))

  - Add a "best practices" page to the documentation. ([#25512](https://github.com/sympy/sympy/pull/25512) by [@asmeurer](https://github.com/asmeurer))

  - Move the development workflow page from the wiki to the contributing section of the documentation. ([#23879](https://github.com/sympy/sympy/pull/23879) by [@asmeurer](https://github.com/asmeurer) and [@oscarbenjamin](https://github.com/oscarbenjamin))

## Authors

## Authors

The following people contributed at least one patch to this release (names are
given in alphabetical order by last name). A total of 147 people
contributed to this release. People with a * by their names contributed a
patch for the first time for this release; 101 people contributed
for the first time for this release.

Thanks to everyone who contributed to this release!
- Daan Koning (he/him)*
- Anton Akhmerov
- Han Wei Ang*
- anutosh491
- Isidora Araya*
- atharvParlikar*
- Oscar Benjamin
- Evandro Bernardes
- Anurag Bhat
- Francesco Bonazzi
- Augusto Borges*
- João Bravo*
- Sam Brockie
- Pontus von Brömssen
- Steven Burns*
- Liwei Cai*
- Corey Cerovsek*
- HeeJae Chang*
- Abhishek Chaudhary*
- Abhinav Cillanki*
- codecruisader*
- Costor
- Björn Dahlgren
- Saikat Das*
- Ethan DeGuire*
- Theodore Dias*
- dodo*
- fazledyn-or*
- Emile Fourcini*
- Mark van Gelder*
- Riccardo Di Girolamo*
- Pascal Gitz*
- Aaron Gokaslan
- Kishore Gopalakrishnan
- Michael Greminger
- Oscar Gustafsson
- Nick Harder*
- Zac Hatfield-Dodds*
- Le Cong Minh Hieu*
- Warren Jacinto*
- Jerry James
- Hwayeon Kang*
- Samith Karunathilake*
- Harsh Kasat*
- Johannes Kasimir*
- Kaustubh*
- Hugo Kerstens*
- Steve Kieffer
- Evelyn King
- Matthias Köppe
- K. Kraus*
- Abhishek Kumar*
- Abhishek kumar*
- Shishir Kushwaha*
- S.Y. Lee
- Raphael Lehner*
- Matthias Liesenfeld*
- Qijia Liu
- Sam Lubelsky
- Fabio Luporini*
- Megan Ly
- Nikhil Maan
- Colin B. Macdonald
- Oriel Malihi*
- Mohak Malviya*
- Martin Manns*
- Tirthankar Mazumder
- Ehren Metcalfe
- Aaron Meurer
- mohammedouahman*
- Lukas Molleman*
- John Möller*
- Suman mondal*
- Jason Moore
- Harry Mountain*
- Arnab Nandi*
- Harrison Oates*
- omahs*
- Victory Omole*
- Julien Palard
- Bobby Palmer*
- Ishan Pandhare
- Jay Patankar*
- Prey Patel*
- Abhishek Patidar
- Idan Pazi*
- Ivan Petukhov*
- philwillnyc*
- George Pittock*
- platypus*
- Advait Pote
- James A. Preiss*
- Dean Price*
- Psycho-Pirate
- Sophia Pustova*
- Baiyuan Qiu*
- Ravindu-Hirimuthugoda*
- Juha Remes
- Mikhail Remnev*
- Tilo Reneau-Cardoso*
- Matthias Rettl*
- Mohamed Rezk*
- Konstantinos Riganas*
- Sam Ritchie*
- Richard Rodenbusch*
- Pedro Rosa*
- Alberto Jiménez Ruiz*
- Bhavik Sachdev*
- Taylan Sahin*
- Saicharan
- Pablo Galindo Salgado
- Richard Samuel*
- Davide Sandonà
- Raj Sapale
- Gilles Schintgen
- Nico Schlömer
- Hanspeter Schmid
- Alexis Schotte*
- Vladimir Sereda*
- Ankit Kumar Singh*
- Sachin Singh*
- Maciej Skórski*
- Chris Smith
- Henrique Soares*
- Vivek Soni*
- Timo Stienstra
- Grace Su*
- Kalevi Suominen
- Daiki Takahashi
- Diane Tchuindjo
- Gerald Teschl*
- Seb Tiburzio*
- Tommaso Vaccari*
- Geetika Vadali*
- Viraj Vekaria*
- Laurence Warne*
- Daniel Weindl*
- James Whitehead*
- Lorenz Winkler*
- Congxu Yang*
- 袁野 (Yuan Ye)*
- Lauren Yim*
- Zedmat*
- Shuai Zhou*
- Zhenxu Zhu*
- Alexander Zhura*
- zzc*

## SHA256 hashes

3b6af8f4d008b9a1a6a4268b335b984b23835f26d1d60b0526ebc71d48a25f57	sympy-1.13.0.tar.gz
6b0b32a4673fb91bd3cac3b55406c8e01d53ae22780be467301cc452f6680c92	sympy-1.13.0-py3-none-any.whl
3addadf7b806e94477f0371c5781a5f2cd300b7768cae022a327e72994d6ab53	sympy-docs-html-1.13.0.zip
58c1025c8bf3cf2ee9eaa731764a80f96fe296c171fb69ccc6842fdf404f1051	sympy-docs-pdf-1.13.0.pdf