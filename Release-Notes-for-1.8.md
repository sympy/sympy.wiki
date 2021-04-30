These are the release notes for SymPy 1.8. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.8 was released on 9th April 2021.

This version of SymPy has been tested on Python 3.6, 3.7, 3.8, 3.9, and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Note in particular that SymPy 1.5.1 was the last release to support Python 2.7. SymPy 1.8 will not work on Python 2.7. Python 2.7 users should install SymPy 1.5.1 and will not be able to install any further SymPy updates without updating to Python 3.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are many changes in 1.8 (see below).

## Backwards compatibility breaks and deprecations

**Please manually add any backwards compatibility breaks or
[deprecations](https://github.com/sympy/sympy/wiki/Deprecating-policy) here,
in addition to the automatic listing below.**

* assumptions
  - `AskHandler()`, `register_handler()` and `remove_handler()` are deprecated. Handler now must be multipledispatch instance. ([#20835](https://github.com/sympy/sympy/pull/20835) by [@JSS95](https://github.com/JSS95))

* parsing
  - Parsing of "Q" returns `AssumptionKeys` instance in `assumptions` module. This means that `sympify("Q")` will no longer return a symbol. ([#21152](https://github.com/sympy/sympy/pull/21152) by [@JSS95](https://github.com/JSS95))

## Changes


* assumptions
  - `Q.infinite` now correctly evaluates to `True` for `oo`, `-oo`, and `zoo`. ([#21242](https://github.com/sympy/sympy/pull/21242) by [@JSS95](https://github.com/JSS95))

  - Assumption predicates now correctly evaluates to `None` for `S.NaN`. ([#21242](https://github.com/sympy/sympy/pull/21242) by [@JSS95](https://github.com/JSS95))

  * Relational objects do not need to be wrapped by `Q.is_true` to be asked or refined anymore ([#21198](https://github.com/sympy/sympy/pull/21198) by [@JSS95](https://github.com/JSS95))

  * `Q.is_true` wrapping over `AppliedPredicate` now just return the argument. ([#21152](https://github.com/sympy/sympy/pull/21152) by [@JSS95](https://github.com/JSS95))

  * refine arg(x) when x is real and nonzero ([#21055](https://github.com/sympy/sympy/pull/21055) by [@zanzibar7](https://github.com/zanzibar7))

  - `assumptions/relation` module is introduced. This module implements binary relation as predicate. ([#20965](https://github.com/sympy/sympy/pull/20965) by [@JSS95](https://github.com/JSS95))

  - `AskHandler()`, `register_handler()` and `remove_handler()` are deprecated. Handler now must be multipledispatch instance. ([#20835](https://github.com/sympy/sympy/pull/20835) by [@JSS95](https://github.com/JSS95))

  - `Predicate` now uses a single handler which is multipledispatch instance. ([#20656](https://github.com/sympy/sympy/pull/20656) by [@JSS95](https://github.com/JSS95) and [@YounghyeonKim](https://github.com/YounghyeonKim))

  - `Predicate` can now take multiple arguments. ([#20656](https://github.com/sympy/sympy/pull/20656) by [@JSS95](https://github.com/JSS95) and [@YounghyeonKim](https://github.com/YounghyeonKim))

  - `Predicate("...")` now returns `UndefinedPredicate` instance. To define a predicate, you must make a subclass of `Predicate`. ([#20656](https://github.com/sympy/sympy/pull/20656) by [@JSS95](https://github.com/JSS95) and [@YounghyeonKim](https://github.com/YounghyeonKim))

* calculus
  * Using `maximum` with a piecewise expression over a domain no longer fails due to a bug fix in `Piecewise.as_expr_set_pairs`. ([#20121](https://github.com/sympy/sympy/pull/20121) by [@Maelstrom6](https://github.com/Maelstrom6))

* codegen
  * allowing for multi-dimensional arrays as arguments/locals in c code generation ([#21190](https://github.com/sympy/sympy/pull/21190) by [@rols121](https://github.com/rols121))

  * create_expand_pow_optimization is now customizable with respect to requirement on base. ([#20788](https://github.com/sympy/sympy/pull/20788) by [@bjodah](https://github.com/bjodah))

  * Support flattening of elementwise additions of array expressions. ([#20841](https://github.com/sympy/sympy/pull/20841) by [@Upabjojr](https://github.com/Upabjojr))

  * Fixes to array-expressions in order to properly work with ZeroArray and ZeroMatrix. ([#20834](https://github.com/sympy/sympy/pull/20834) by [@Upabjojr](https://github.com/Upabjojr))

  * Fixing matrix expression recognition from array-expressions. ([#20834](https://github.com/sympy/sympy/pull/20834) by [@Upabjojr](https://github.com/Upabjojr))

  * Minor fixes to the way the AST of array expressions is built ([#20826](https://github.com/sympy/sympy/pull/20826) by [@Upabjojr](https://github.com/Upabjojr))

  * Add normalization of CodegenArrayDiagonal when it's nested with CodegenArrayPermuteDims and CodegenArrayContraction. ([#20627](https://github.com/sympy/sympy/pull/20627) by [@Upabjojr](https://github.com/Upabjojr))

  * Increased support for the normalization of array expressions and permutations of indices. ([#20203](https://github.com/sympy/sympy/pull/20203) by [@Upabjojr](https://github.com/Upabjojr))

  * parse_matrix_expression( ) is now able to parse traces of matrices. ([#20193](https://github.com/sympy/sympy/pull/20193) by [@Upabjojr](https://github.com/Upabjojr))

* combinatorics
  * Added a section to the permutation docs about containment in permutation groups. ([#20480](https://github.com/sympy/sympy/pull/20480) by [@wsdookadr](https://github.com/wsdookadr))

* concrete
  - Improved infinite summation capability by adding residue formula. ([#21178](https://github.com/sympy/sympy/pull/21178) by [@sylee957](https://github.com/sylee957))

  * A bug leading to incorrect evaluation of a summation of an exponential function was fixed. ([#20531](https://github.com/sympy/sympy/pull/20531) by [@BhaskarJoshi-01](https://github.com/BhaskarJoshi-01) and [@oscarbenjamin](https://github.com/oscarbenjamin))

* core
  * Fixed a bug in `Pow._eval_nseries` that added `Order` terms to exact expansions ([#21078](https://github.com/sympy/sympy/pull/21078) by [@0sidharth](https://github.com/0sidharth))

  * Fixed a bug in `Expr.round` that could lead to infinite recursion in `integrate`. ([#21053](https://github.com/sympy/sympy/pull/21053) by [@Nisarg-Chaudhari](https://github.com/Nisarg-Chaudhari))

  * Removed deprecated `ClassRegistry` ([#20896](https://github.com/sympy/sympy/pull/20896) by [@0sidharth](https://github.com/0sidharth))

  * `get_integer_part` no longer has a threshold on the approximation to closest integer based on difference, allowing `floor` to give more accurate results for smaller `evalf` precisions also ([#20863](https://github.com/sympy/sympy/pull/20863) by [@0sidharth](https://github.com/0sidharth))

  * A bug causing `match` to fail for expressions with different signs was fixed. Previously this resulted in `solve` raising an exception for some inputs. ([#20842](https://github.com/sympy/sympy/pull/20842) by [@hailcpy](https://github.com/hailcpy))

  * Make S(0.0) == S.false return False ([#20801](https://github.com/sympy/sympy/pull/20801) by [@AaronStiff](https://github.com/AaronStiff))

  - `.refine()` method is moved from `Expr` to `Basic`. ([#20763](https://github.com/sympy/sympy/pull/20763) by [@JSS95](https://github.com/JSS95))

  * gcd correctly handles unevaluated Mul ([#20700](https://github.com/sympy/sympy/pull/20700) by [@AaronStiff](https://github.com/AaronStiff))

  * Fixed a bug leading to infinite recursion in the old assumptions under `evaluate(False)`. ([#20721](https://github.com/sympy/sympy/pull/20721) by [@0sidharth](https://github.com/0sidharth))

  * Fixed `_eval_is_zero()` functionality when imaginary numbers are involved. ([#20663](https://github.com/sympy/sympy/pull/20663) by [@prince776](https://github.com/prince776))

  - Kind classification of objects is introduced. This feature is experimental, and can be replaced or deleted in the future. ([#20549](https://github.com/sympy/sympy/pull/20549) by [@JSS95](https://github.com/JSS95))

  * Make class Eq with sets as arguments work with simplify(). ([#20438](https://github.com/sympy/sympy/pull/20438) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@sidhu1012](https://github.com/sidhu1012))

  * Fixed a few broken cases of expr.is_integer ([#20322](https://github.com/sympy/sympy/pull/20322) by [@coproc](https://github.com/coproc))

* functions
  * Implemented Riemann Xi function ([#18483](https://github.com/sympy/sympy/pull/18483) by [@abh2k](https://github.com/abh2k))

  * riemaan xi function ([#20901](https://github.com/sympy/sympy/pull/20901) by [@abh2k](https://github.com/abh2k) and [@mayankray2020](https://github.com/mayankray2020))

  * Added `nseries` expansion for besselj and bessely ([#20886](https://github.com/sympy/sympy/pull/20886) by [@0sidharth](https://github.com/0sidharth))

  *  Fixed leading term calculation of `sin` functions to handle angles outside `(-pi, pi)` ([#21042](https://github.com/sympy/sympy/pull/21042) by [@0sidharth](https://github.com/0sidharth))

  * Added `aseries` expansion to error functions ([#20888](https://github.com/sympy/sympy/pull/20888) by [@0sidharth](https://github.com/0sidharth))

  * Changes `_eval_nseries` of `Abs` to no longer return a `Piecewise` ([#20754](https://github.com/sympy/sympy/pull/20754) by [@0sidharth](https://github.com/0sidharth))

  * Modified `_eval_nseries` to handle infinity and added `_eval_as_leading_term` in `floor` and `ceiling` ([#20803](https://github.com/sympy/sympy/pull/20803) by [@0sidharth](https://github.com/0sidharth))

  * Added Generalized Incomplete, Generalized Regularized and Central Beta functions ([#20569](https://github.com/sympy/sympy/pull/20569) by [@naveensaigit](https://github.com/naveensaigit))

  * Added `_eval_nseries` support to `sign` ([#20775](https://github.com/sympy/sympy/pull/20775) by [@0sidharth](https://github.com/0sidharth))

  - Fixed assumption `is_algebraic` for exponentials with rational multiples of `I*pi` to be `True`. ([#20618](https://github.com/sympy/sympy/pull/20618) by [@sylee957](https://github.com/sylee957))

* geometry
  * Fix `AssertError` for vertical tangent ([#21221](https://github.com/sympy/sympy/pull/21221) by [@hirenchalodiya1](https://github.com/hirenchalodiya1))

  - Geometric entities with symbolic coordinates will not be printed in SVG. ([#20601](https://github.com/sympy/sympy/pull/20601) by [@sylee957](https://github.com/sylee957))

* integrals
  * Fixed a bug that led to `RecursionError` in integrals involving hyperbolic functions. ([#21250](https://github.com/sympy/sympy/pull/21250) by [@akshanshbhatt](https://github.com/akshanshbhatt))

  * The heurisch integration method was made faster by improvements in the sparse linear systems solver. ([#20989](https://github.com/sympy/sympy/pull/20989) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A bug leading to incorrect results when integrating Piecewise expressions where a condition simplifies to True was fixed. ([#20518](https://github.com/sympy/sympy/pull/20518) by [@kc611](https://github.com/kc611))

* logic
  * `simplify_logic` faster in most cases, especially for larger expressions. ([#20245](https://github.com/sympy/sympy/pull/20245) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@oscargus](https://github.com/oscargus))

  - `refine()` on `Boolean` objects reduces them to `true` or `false` if the truth value can be determined.([#20763](https://github.com/sympy/sympy/pull/20763) by [@JSS95](https://github.com/JSS95))

* matrices
  * Fixed a bug that led to the wrong derivative result in matrix expressions. ([#21208](https://github.com/sympy/sympy/pull/21208) by [@akshanshbhatt](https://github.com/akshanshbhatt))

  * The eye and zero functions have been made much faster for large matrices. ([#21006](https://github.com/sympy/sympy/pull/21006) by [@hyadav2k](https://github.com/hyadav2k))

  * Added two new functions upper_triangular and lower_triangular, that return upper and lower triangular parts of a matrix. ([#20911](https://github.com/sympy/sympy/pull/20911) by [@ks147](https://github.com/ks147))

  * Minus one, integers, rational numbers multiplied with MatAdd is automatically distributed. ([#20741](https://github.com/sympy/sympy/pull/20741) by [@sidhu1012](https://github.com/sidhu1012))

  * Added function returning Wilkinson matrix ([#20922](https://github.com/sympy/sympy/pull/20922) by [@ks147](https://github.com/ks147))

  * Implemented Singular Value decomposition for matrices ([#20761](https://github.com/sympy/sympy/pull/20761) by [@ks147](https://github.com/ks147))

  * Implemented Upper Hessenberg Decomposition for a matrix ([#20829](https://github.com/sympy/sympy/pull/20829) by [@ks147](https://github.com/ks147))

  - `eigenvals, eigenvects` without radical solution will be returned as `CRootOf` ([#20614](https://github.com/sympy/sympy/pull/20614) by [@sylee957](https://github.com/sylee957))

  * Added function to calculate Generalized Schur Complement for Block Matrices ([#20406](https://github.com/sympy/sympy/pull/20406) by [@naveensaigit](https://github.com/naveensaigit))

  * Added functions to compute LDU, UDL and LU decompositions for Block Matrices ([#20406](https://github.com/sympy/sympy/pull/20406) by [@naveensaigit](https://github.com/naveensaigit))

  - Fixed issues with dot product for `Matrix.orthogonalize` with complex vectors. ([#20342](https://github.com/sympy/sympy/pull/20342) by [@sylee957](https://github.com/sylee957))

  - Fixed zero division issues for `Matrix.QRdecomposition` with zero columns coming first than nonzero columns. ([#20342](https://github.com/sympy/sympy/pull/20342) by [@sylee957](https://github.com/sylee957))

  * Added a function to compute the permanent of a matrix ([#20377](https://github.com/sympy/sympy/pull/20377) by [@naveensaigit](https://github.com/naveensaigit))

  -  Changed behaviour of __eq__() of class DenseMatrix ([#20175](https://github.com/sympy/sympy/pull/20175) by [@sidhu1012](https://github.com/sidhu1012))

  - `det` has a new option `'gauss-ge'` which is much faster in many cases ([#21052](https://github.com/sympy/sympy/pull/21052) by [@hyadav2k](https://github.com/hyadav2k))

* ntheory
  * Added documentation of ecm and qs functions ([#20820](https://github.com/sympy/sympy/pull/20820) by [@abh2k](https://github.com/abh2k) and [@mayankray2020](https://github.com/mayankray2020))

  * Fixed a bug in the `is_gaussian_prime` function for python complex numbers (e.g. `1+1j`). ([#20912](https://github.com/sympy/sympy/pull/20912) by [@techiepriyansh](https://github.com/techiepriyansh))

  * `primerange` now accepts a single argument i.e., `primerange(input_arg)` is valid and is same as `primerange(2, input_arg)`. ([#20807](https://github.com/sympy/sympy/pull/20807) by [@mayankray2020](https://github.com/mayankray2020))

  * Added motzkin numbers ([#20670](https://github.com/sympy/sympy/pull/20670) by [@abh2k](https://github.com/abh2k) and [@mayankray2020](https://github.com/mayankray2020))

* parsing
  * Fixed issue with parsing logarithm bases without curly braces ([#21068](https://github.com/sympy/sympy/pull/21068) by [@rodluger](https://github.com/rodluger))

  - Fix `parse_expr` parsing of expressions with methods when using the `implicit_multiplications` transformation. ([#21021](https://github.com/sympy/sympy/pull/21021) by [@asmeurer](https://github.com/asmeurer))

  - Include the transformed code in the error message when the evaluation in `parse_expr` fails. ([#21021](https://github.com/sympy/sympy/pull/21021) by [@asmeurer](https://github.com/asmeurer))

  * Extended the LaTeX parser with support for complex conjugates (via `\overline{...}`). ([#20900](https://github.com/sympy/sympy/pull/20900) by [@costika1234](https://github.com/costika1234))

  * Latex parser does not evaluate `sqrt` expressions anymore. ([#20497](https://github.com/sympy/sympy/pull/20497) by [@kristianmitk](https://github.com/kristianmitk) and [@taskbase](https://github.com/taskbase))

* physics.continuum_mechanics
  * make beam module compute correctly internal forces ([#20431](https://github.com/sympy/sympy/pull/20431) by [@nopria](https://github.com/nopria))

* physics.optics
  * Fixed bugs related to basic operations on `TWave` ([#20967](https://github.com/sympy/sympy/pull/20967) by [@0sidharth](https://github.com/0sidharth))

* physics.quantum
  * WignerD now evaluates to KroneckerDelta in some cases. ([#20844](https://github.com/sympy/sympy/pull/20844) by [@VBhat97](https://github.com/VBhat97))

* physics.units
  * Fix bug when input argument to a function is an integer ([#21089](https://github.com/sympy/sympy/pull/21089) by [@mgreminger](https://github.com/mgreminger))

  * Change default behavior for functions (all function arguments must be dimensionless by default) ([#21089](https://github.com/sympy/sympy/pull/21089) by [@mgreminger](https://github.com/mgreminger))

  * sin, cos, tan, cot, sec, and csc functions may have a dimensionless or angle input argument ([#21089](https://github.com/sympy/sympy/pull/21089) by [@mgreminger](https://github.com/mgreminger))

  * Exponents must now be dimensionless ([#21089](https://github.com/sympy/sympy/pull/21089) by [@mgreminger](https://github.com/mgreminger))

  * Constants such as pi and E are now treated as dimensionless (raised exception previously) ([#21089](https://github.com/sympy/sympy/pull/21089) by [@mgreminger](https://github.com/mgreminger))

  * Numbers with an imaginary component are now treated as dimensionless (raised exception previously) ([#21089](https://github.com/sympy/sympy/pull/21089) by [@mgreminger](https://github.com/mgreminger))

  * Fixed a bug with derived units and dimensions in check_dimensions. ([#20301](https://github.com/sympy/sympy/pull/20301) by [@schymans](https://github.com/schymans))

  * Fix bug in convert_to returning wrong units in some cases where the linear equation system between canonical units is unsolvable. ([#20442](https://github.com/sympy/sympy/pull/20442) by [@Upabjojr](https://github.com/Upabjojr))

* physics.vector
  * Fix documentation for v1pt_theory ([#21050](https://github.com/sympy/sympy/pull/21050) by [@oliverlee](https://github.com/oliverlee))

  - Introduced new methods on ReferenceFrame: `.orient_axis()`, `.orient_explicit()`, `.orient_body_fixed()`, `.orient_space_fixed()`, and `.orient_quaternion()`. `.orient()` calls out to each new method and it is recommended to use the new methods. ([#20318](https://github.com/sympy/sympy/pull/20318) by [@moorepants](https://github.com/moorepants), [@sidhu1012](https://github.com/sidhu1012), and [@sksingh1202](https://github.com/sksingh1202))

  * Added .xreplace() to Vector Class. ([#20446](https://github.com/sympy/sympy/pull/20446) by [@sidhu1012](https://github.com/sidhu1012))

  * Added .xreplace() to Dyadic Class. ([#20446](https://github.com/sympy/sympy/pull/20446) by [@sidhu1012](https://github.com/sidhu1012))

  - Added .evalf() to Vector class ([#20396](https://github.com/sympy/sympy/pull/20396) by [@oscarbenjamin](https://github.com/oscarbenjamin), [@Saanidhyavats](https://github.com/Saanidhyavats), and [@sidhu1012](https://github.com/sidhu1012))

  - Added .evalf() to Dyadic class ([#20396](https://github.com/sympy/sympy/pull/20396) by [@oscarbenjamin](https://github.com/oscarbenjamin), [@Saanidhyavats](https://github.com/Saanidhyavats), and [@sidhu1012](https://github.com/sidhu1012))

* plotting
  * Added handling for `OverflowError` (when plotting functions like `exp(1/x)`). ([#20939](https://github.com/sympy/sympy/pull/20939) by [@techiepriyansh](https://github.com/techiepriyansh))

* polys
  * Added internal representation as both dense and sparse matrix ([#21146](https://github.com/sympy/sympy/pull/21146) by [@ks147](https://github.com/ks147) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Added docstrings for Domain Matrix class ([#20992](https://github.com/sympy/sympy/pull/20992) by [@ks147](https://github.com/ks147))

  * Add zeros method to DomainMatrix ([#21015](https://github.com/sympy/sympy/pull/21015) by [@ks147](https://github.com/ks147))

  * A new sparse implementation of DomainMatrix is added. ([#20780](https://github.com/sympy/sympy/pull/20780) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * make is_disjoint strict so that inequalities evaluated with solve() return consistent results ([#20906](https://github.com/sympy/sympy/pull/20906) by [@AaronStiff](https://github.com/AaronStiff))

  * The DomainMatrix class has moved from `sympy.polys.domainmatrix` to `sympy.polys.matrices` and should now be imported as `from sympy.polys.matrices import DomainMatrix`. ([#20759](https://github.com/sympy/sympy/pull/20759) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A new polys FiniteExtension domain is added. ([#20631](https://github.com/sympy/sympy/pull/20631) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - numberfields: implemented new algorithm for `primitive_element` in case `ex=True`. ([#20274](https://github.com/sympy/sympy/pull/20274) by [@jksuom](https://github.com/jksuom) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * added boilerplate index method for FracField ([#20503](https://github.com/sympy/sympy/pull/20503) by [@wsdookadr](https://github.com/wsdookadr))

  * Solved bug in Poly.replace ([#20387](https://github.com/sympy/sympy/pull/20387) by [@jmgc](https://github.com/jmgc))

  * Solve a bug in polytools.degree. ([#20390](https://github.com/sympy/sympy/pull/20390) by [@jmgc](https://github.com/jmgc))

  * Use assumption system instead of structural equality check in `__bool__` method of `Expression` domain element (fixing cases where `Poly(...).is_zero` would incorrectly return `False`) ([#20428](https://github.com/sympy/sympy/pull/20428) by [@ehren](https://github.com/ehren))

* printing
  * The pretty printer was made faster when printing large sequences (e.g. tuples, sets etc). ([#21169](https://github.com/sympy/sympy/pull/21169) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed a bug which led to latex printing error in singularity function expressions. ([#21171](https://github.com/sympy/sympy/pull/21171) by [@akshanshbhatt](https://github.com/akshanshbhatt) and [@moorepants](https://github.com/moorepants))

  * Replaced the Theano printer with an Aesara printer ([#21087](https://github.com/sympy/sympy/pull/21087) by [@brandonwillard](https://github.com/brandonwillard))

  - Symbols with Unicode character names and no underscores, like `ω0` now properly pretty print subscripts. ([#20916](https://github.com/sympy/sympy/pull/20916) by [@costika1234](https://github.com/costika1234))

  - Fix the printing of the vertical bar in `ImageSet`, `ConditionSet`, and `ComplexRegion` so that it is the full height in the pretty and LaTeX printers. ([#20868](https://github.com/sympy/sympy/pull/20868) by [@asmeurer](https://github.com/asmeurer))

  - Fix the tag for the degree of a root with a rational base in MathML output. ([#18699](https://github.com/sympy/sympy/pull/18699) by [@czgdp1807](https://github.com/czgdp1807) and [@wyattpeak](https://github.com/wyattpeak))

  * irrational powers are no longer printed with square root sign, they are printed as fractional powers ([#20639](https://github.com/sympy/sympy/pull/20639) by [@0sidharth](https://github.com/0sidharth))

  * Allow spreading assignments across multiple symbols when printing multi-member objects. ([#19973](https://github.com/sympy/sympy/pull/19973) by [@micahscopes](https://github.com/micahscopes))

  * Support various array constructor types when printing arrays to GLSL. ([#19973](https://github.com/sympy/sympy/pull/19973) by [@micahscopes](https://github.com/micahscopes))

  * Fixes a bug when printing negative expressions to GLSL with operators printed as functions. ([#19973](https://github.com/sympy/sympy/pull/19973) by [@micahscopes](https://github.com/micahscopes))

  * Support a custom `0` substitution for printing expressions representing various GLSL types. ([#19973](https://github.com/sympy/sympy/pull/19973) by [@micahscopes](https://github.com/micahscopes))

  * make cxxcode correctly print the first argument of Min/Max functions ([#20558](https://github.com/sympy/sympy/pull/20558) by [@FFroehlich](https://github.com/FFroehlich))

* sets
  * Added basic denesting functionaility for sets of the form `ConditionSet(x, Contains(x, ...))`. ([#20121](https://github.com/sympy/sympy/pull/20121) by [@Maelstrom6](https://github.com/Maelstrom6))

  * `ConditionSet.contains(x)` now returns `False` if `x` is not in the base set (even if its substitution into the condition will cause an error). ([#20121](https://github.com/sympy/sympy/pull/20121) by [@Maelstrom6](https://github.com/Maelstrom6))

  * `FiniteSet.evalf` with a subs argument now does the substitution. Previously, the argument was ignored. ([#20321](https://github.com/sympy/sympy/pull/20321) by [@Maelstrom6](https://github.com/Maelstrom6))

  * Add `.simplify` to `FiniteSet`. ([#20666](https://github.com/sympy/sympy/pull/20666) by [@sidhu1012](https://github.com/sidhu1012))

  * Make 'is_subset' work for ProductSet ([#20438](https://github.com/sympy/sympy/pull/20438) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@sidhu1012](https://github.com/sidhu1012))

  * changed behavior of Rationals.contains(float) to indeterminate ([#20565](https://github.com/sympy/sympy/pull/20565) by [@gopalamn](https://github.com/gopalamn))

  * tests modified to include new behavior ([#20565](https://github.com/sympy/sympy/pull/20565) by [@gopalamn](https://github.com/gopalamn))

  * `.evalf()` precisions with `x` and `FiniteSet(x)`  is same now. ([#20451](https://github.com/sympy/sympy/pull/20451) by [@sidhu1012](https://github.com/sidhu1012))

* simplify
  * Fix simplify calls sympify without rational parameter ([#21019](https://github.com/sympy/sympy/pull/21019) by [@eagleoflqj](https://github.com/eagleoflqj))

  - TRmorrie now takes powers of cos terms into account ([#20476](https://github.com/sympy/sympy/pull/20476) by [@kc611](https://github.com/kc611))

* solvers
  * Fixed a bug in `solve` that expanded hyperbolic function constants to equivalent `exp` form. ([#21250](https://github.com/sympy/sympy/pull/21250) by [@akshanshbhatt](https://github.com/akshanshbhatt))

  * Handle x**r=0 case in invert_complex ([#21071](https://github.com/sympy/sympy/pull/21071) by [@eagleoflqj](https://github.com/eagleoflqj))

  * Fixed a bug in solveset, which led to infinite recursion for solving some expressions involving radicals. ([#21032](https://github.com/sympy/sympy/pull/21032) by [@almighty123789](https://github.com/almighty123789))

  * The new sparse DomainMatrix implementation is used in linsolve to make it much faster when solving large sparse systems of linear equations. ([#20780](https://github.com/sympy/sympy/pull/20780) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Modified symbols sorting in solvers._solve_system to ensure solve and linsolve solve the same way ([#20928](https://github.com/sympy/sympy/pull/20928) by [@AaronStiff](https://github.com/AaronStiff))

  * Added solver for 2nd order nonlinear autonomous ODE. ([#20696](https://github.com/sympy/sympy/pull/20696) by [@naveensaigit](https://github.com/naveensaigit))

  * speed improvement in a substep of rsolve_hyper (when computing constant solutions to constant coefficient recurrences). ([#20426](https://github.com/sympy/sympy/pull/20426) by [@ehren](https://github.com/ehren))

  * Fixed incorrect solutions from rsolve for higher order recurrences ([#20440](https://github.com/sympy/sympy/pull/20440) by [@naveensaigit](https://github.com/naveensaigit))

* stats
  - Refactory and simplification of sampling backends for random variables. ([#20494](https://github.com/sympy/sympy/pull/20494) by [@czgdp1807](https://github.com/czgdp1807) and [@Upabjojr](https://github.com/Upabjojr))

  - Expectation can now be calculated across multiple Uniform RVs evaluating to zero ([#20771](https://github.com/sympy/sympy/pull/20771) by [@kc611](https://github.com/kc611) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Implemented Matrix Student's t-distribution ([#20651](https://github.com/sympy/sympy/pull/20651) by [@ks147](https://github.com/ks147))

  * Fixed simplification bug in Stochastic Processes by introducing abstract Distribution class ([#20626](https://github.com/sympy/sympy/pull/20626) by [@0sidharth](https://github.com/0sidharth) and [@czgdp1807](https://github.com/czgdp1807))

  * API changed for `StochasticProcess.distribution` which now expects a timestamp argument instead of `RandomIndexedSymbol` object. ([#20626](https://github.com/sympy/sympy/pull/20626) by [@0sidharth](https://github.com/0sidharth) and [@czgdp1807](https://github.com/czgdp1807))

  * Implemented FlorySchulz Distribution ([#20619](https://github.com/sympy/sympy/pull/20619) by [@mayankray2020](https://github.com/mayankray2020))

  * implemented LogCauchy Distribution ([#20632](https://github.com/sympy/sympy/pull/20632) by [@mayankray2020](https://github.com/mayankray2020))

  * Implemented Logit-Normal probability distribution ([#20607](https://github.com/sympy/sympy/pull/20607) by [@ks147](https://github.com/ks147))

  * Fixes `cdf` computation of Discrete random variables by using integer limits ([#20055](https://github.com/sympy/sympy/pull/20055) by [@abhaydhiman](https://github.com/abhaydhiman) and [@czgdp1807](https://github.com/czgdp1807))

  * Added 2 new distributions in frv_types. ([#20514](https://github.com/sympy/sympy/pull/20514) by [@naveensaigit](https://github.com/naveensaigit))

  * added support for fundamental matrix for regular markov chains ([#20190](https://github.com/sympy/sympy/pull/20190) by [@czgdp1807](https://github.com/czgdp1807) and [@povinsahu1909](https://github.com/povinsahu1909))

  * Added support for multiple RandomIndexedSymbols in DiscreteMarkovChain ([#20213](https://github.com/sympy/sympy/pull/20213) by [@naveensaigit](https://github.com/naveensaigit))

* tensor
  * Introduced objects ArraySymbol and ArrayElement for array expressions equivalent to MatrixSymbol and MatrixElement in the matrix expression module. ([#20943](https://github.com/sympy/sympy/pull/20943) by [@Upabjojr](https://github.com/Upabjojr))

  - `shape()` function is introduced in array module. ([#20791](https://github.com/sympy/sympy/pull/20791) by [@JSS95](https://github.com/JSS95))

  * Add class ZeroArray for array expressions of zero-valued elements. ([#20827](https://github.com/sympy/sympy/pull/20827) by [@Upabjojr](https://github.com/Upabjojr))

  * Make Array differentiation(`derive_by_array`) work with non sympy expressions. ([#20676](https://github.com/sympy/sympy/pull/20676) by [@sidhu1012](https://github.com/sidhu1012))

  * Added tensordiagonal( ) function to perform diagonalization of array expressions. ([#20465](https://github.com/sympy/sympy/pull/20465) by [@Upabjojr](https://github.com/Upabjojr))

  -  Adding an array with any other type now consistently gives NotImplemented. ([#20223](https://github.com/sympy/sympy/pull/20223) by [@sidhu1012](https://github.com/sidhu1012))

* utilities
  * Added official support for using CuPy to GPU accelerate lambdify functions. ([#21155](https://github.com/sympy/sympy/pull/21155) by [@thomasaarholt](https://github.com/thomasaarholt))

  * Added Replacer class to simplify the creation of replacement expressions with MatchPy. ([#20794](https://github.com/sympy/sympy/pull/20794) by [@Upabjojr](https://github.com/Upabjojr))

  * Added tests for optional parameter in MatchPy patterns. ([#20751](https://github.com/sympy/sympy/pull/20751) by [@Upabjojr](https://github.com/Upabjojr))

  * Added string printers for MatchPy-compatible wildcards in sympy.utilities.matchpy_connector ([#20649](https://github.com/sympy/sympy/pull/20649) by [@Upabjojr](https://github.com/Upabjojr))

  * Added WildDot, WildPlus and WildStar classes to MatchPy connector. These classes correspond to the dot, dot-plut and dot-star expressions in regular expression, but operate on SymPy expression trees and are aware of associative and commutative properties, features supported through the MatchPy library. ([#20612](https://github.com/sympy/sympy/pull/20612) by [@Upabjojr](https://github.com/Upabjojr))

  * minlex no longer accepts is_set or small arguments ([#20433](https://github.com/sympy/sympy/pull/20433) by [@MarkCBell](https://github.com/MarkCBell))

  * minlex and least_rotation now accept `key=` arguments similar to `sorted`. ([#20433](https://github.com/sympy/sympy/pull/20433) by [@MarkCBell](https://github.com/MarkCBell))

* vector
  - Fixed a bug with integral over ImplicitRegion objects ([#20867](https://github.com/sympy/sympy/pull/20867) by [@almighty123789](https://github.com/almighty123789))

* other
  * Expanding documentation to include all class members with docstrings ([#20984](https://github.com/sympy/sympy/pull/20984) by [@paulmand3l](https://github.com/paulmand3l))

## Authors
