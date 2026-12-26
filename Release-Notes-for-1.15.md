These are the release notes for SymPy 1.15.0. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.15.0 has not been released yet.

This version of SymPy has been tested on Python 3.10, 3.11, 3.12, 3.13, 3.14, 3.15 and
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

* algebras
  * Fixed quaternion logarithms for negative real inputs by defining a consistent imaginary branch. ([#31566](https://github.com/sympy/sympy/pull/31566) by [@RFT-SIRM](https://github.com/RFT-SIRM))

  * Fixed `Quaternion.from_rotation_matrix` returning zero quaternion for 180-degree rotation matrices and eliminated premature branching using algebraic sign selection. ([#31132](https://github.com/sympy/sympy/pull/31132) by [@hardikkaurani](https://github.com/hardikkaurani))

  * `Quaternion.exp()` no longer returns `nan` vector components when vector norm is 0. ([#30141](https://github.com/sympy/sympy/pull/30141) by [@Sanjays2402](https://github.com/Sanjays2402) and [@smichr](https://github.com/smichr))

  * `sinc` is used in the exp() expression so symbolic values replaced with 0 to not produce `nan` ([#30141](https://github.com/sympy/sympy/pull/30141) by [@Sanjays2402](https://github.com/Sanjays2402) and [@smichr](https://github.com/smichr))

  * Fixed [Quaternion.log()](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/algebras/quaternion.py:1019:4-1049:37) returning `nan` for purely real quaternions like [Quaternion(1, 0, 0, 0)](cci:2://file:///Users/ayushkumarjha/Desktop/sympy/sympy/algebras/quaternion.py:65:0-1720:30) (#28556 by @jhaayushkumar). ([#28565](https://github.com/sympy/sympy/pull/28565) by [@jhaayushkumar](https://github.com/jhaayushkumar))

* assumptions
  * Integral.is_zero no longer infers a nonzero result solely fron nonzero integrand involving the integration variable ([#31809](https://github.com/sympy/sympy/pull/31809) by [@smichr](https://github.com/smichr))

  * Fixed exponential CNF clause blowup in the `Mul` SAT handler for `Q.imaginary`. ([#31611](https://github.com/sympy/sympy/pull/31611) by [@mohamedalkon98](https://github.com/mohamedalkon98))

  * Removed the invalid inference that orthogonal matrices are positive definite. ([#31609](https://github.com/sympy/sympy/pull/31609) by [@arnavarya001](https://github.com/arnavarya001))

  * Fixed an `AttributeError` crash in `refine_Pow` when simplifying `(-1)**(...)` evaluates to a non-`Pow` expression. ([#31385](https://github.com/sympy/sympy/pull/31385) by [@mohamedalkon98](https://github.com/mohamedalkon98))

  * parity of a power now depends on the base being recognized as integer ([#31446](https://github.com/sympy/sympy/pull/31446) by [@smichr](https://github.com/smichr))

  * rationality of irrational base raised to integer exponent is now None for all non-zero exponents except for -1 (in which case it is False) ([#31446](https://github.com/sympy/sympy/pull/31446) by [@smichr](https://github.com/smichr))

  * Fixed `Q.hermitian` and `Q.antihermitian` on non-square matrices to evaluate to `False` instead of erroneously returning `True` (for tall matrices) or raising `IndexError` (for wide matrices). ([#31303](https://github.com/sympy/sympy/pull/31303) by [@vyassoham](https://github.com/vyassoham))

  * Fixed `AttributeError` when evaluating predicates on radical roots whose symbolic components evaluate to complex expressions. ([#31147](https://github.com/sympy/sympy/pull/31147) by [@pranjal9091](https://github.com/pranjal9091))

  * Fixed (b*I).is_real and (b*I).is_integer returning False instead of None when b is a non-real symbol. ([#30808](https://github.com/sympy/sympy/pull/30808) by [@knowprasad](https://github.com/knowprasad))

  * Fixed `refine` to simplify `Abs(z)**k` to `(-1)**(k/2) * z**k` for even exponent `k` under `Q.imaginary(z)`. ([#30476](https://github.com/sympy/sympy/pull/30476) by [@sonusharma6-dsa](https://github.com/sonusharma6-dsa))

  * Fixed design flaw with `ask` that made all queries roughly twice as slow. As an unfortunate consequence of this fix, some queries now give `None` instead of correctly giving `True` or `False`. For example, `ask(Q.infinite(x / y), Q.infinite(x) & Q.finite(y) & ~Q.zero(y))` now gives `None` even though it previously gave `True`. ([#29921](https://github.com/sympy/sympy/pull/29921) by [@TiloRC](https://github.com/TiloRC))

  * Enable `refine` to perform simplifications of `exp` expressions. ([#29592](https://github.com/sympy/sympy/pull/29592) by [@guaguajinchina-ai](https://github.com/guaguajinchina-ai))

  * Fixed `ask` wrongly raising `inconsistent assumptions` when evaluating expressions multiplied by zero (e.g. `0*pi`) ([#29457](https://github.com/sympy/sympy/pull/29457) by [@SujalKumar06](https://github.com/SujalKumar06))

  * Added `refine` support for `Heaviside`. ([#29325](https://github.com/sympy/sympy/pull/29325) by [@tharu-jwd](https://github.com/tharu-jwd))

  * `refine`: Added `refine_floor_ceiling` function (e.g., `refine(floor(x), Q.integer(x))` -> `x`). ([#29174](https://github.com/sympy/sympy/pull/29174) by [@SirMarcoss](https://github.com/SirMarcoss))

  *  **BREAKING CHANGE**: The deprecated `AskHandler` class and the `add_handler()`/`remove_handler()` functions have been removed. Custom predicates must now be defined by subclassing `Predicate` and registered using the `@Q.predicate.register(Type)` decorator. See the second example in the [documentation page for the Predicate class](https://docs.sympy.org/latest/modules/assumptions/index.html#predicate) for more information for how to define custom predicates the new way. ([#29100](https://github.com/sympy/sympy/pull/29100) by [@TiloRC](https://github.com/TiloRC))

  * `ask` can identify some known transcendental expressions. ([#28017](https://github.com/sympy/sympy/pull/28017) by [@NicoSantamaria](https://github.com/NicoSantamaria), [@prady0t](https://github.com/prady0t), and [@TiloRC](https://github.com/TiloRC))

  * `ask` now returns `None` for queries about algebraic and transcendental expressions with float arguments. ([#28017](https://github.com/sympy/sympy/pull/28017) by [@NicoSantamaria](https://github.com/NicoSantamaria), [@prady0t](https://github.com/prady0t), and [@TiloRC](https://github.com/TiloRC))

  * Correct `ask(Q.real(sqrt(x)), Q.real(x))` into giving `None` instead of `True`. ([#29200](https://github.com/sympy/sympy/pull/29200) by [@SujalKumar06](https://github.com/SujalKumar06))

  * Enable `refine` to perform simplifications of sin and cos functions. ([#28873](https://github.com/sympy/sympy/pull/28873) by [@SujalKumar06](https://github.com/SujalKumar06))

  * Fix expr.is_integer reporting true for even integer numerators in some cases. ([#28442](https://github.com/sympy/sympy/pull/28442) by [@isuruf](https://github.com/isuruf))

  * ```ask(Q.positive(a**b), Q.nonzero(a) & Q.even(b))``` now returns ```True``` instead of ```None```. ([#27679](https://github.com/sympy/sympy/pull/27679) by [@krishnavbajoria02](https://github.com/krishnavbajoria02))

  * `ask` query time no longer increases exponentially with the number of variables in an expression. ([#27492](https://github.com/sympy/sympy/pull/27492) by [@TiloRC](https://github.com/TiloRC))


* calculus
  * `is_convex` can now resolve nonconvexity in some cases which formerly gave NotImplementedError ([#31875](https://github.com/sympy/sympy/pull/31875) by [@smichr](https://github.com/smichr))

  * Fixed `singularities()` on `0**exp` for bounded and disconnected domains, and detect poles for variable-exponent powers. ([#30841](https://github.com/sympy/sympy/pull/30841) by [@Nabhag2507](https://github.com/Nabhag2507) and [@smichr](https://github.com/smichr))

  * Fixed `function_range` hanging for composed functions such as `sin(exp(x))`. ([#30515](https://github.com/sympy/sympy/pull/30515) by [@navya-141811](https://github.com/navya-141811))

  * Fixed `function_range` omitting values evaluated at isolated domain points with step discontinuities. ([#30511](https://github.com/sympy/sympy/pull/30511) by [@sonusharma6-dsa](https://github.com/sonusharma6-dsa))

  * Corrected `domain` and return type annotations from `Interval` to `Set` in `continuous_domain` and `function_range` docstrings. ([#30525](https://github.com/sympy/sympy/pull/30525) by [@sonusharma6-dsa](https://github.com/sonusharma6-dsa))

  * Fixed apply_finite_diff raising TypeError when x_list or y_list
    is a map object or other non-list iterable. ([#30385](https://github.com/sympy/sympy/pull/30385) by [@shkusaid](https://github.com/shkusaid))

  * Use the intermediate value theorem in `function_range`. ([#30371](https://github.com/sympy/sympy/pull/30371) by [@11350613](https://github.com/11350613))

  * util.py have additional RootOf object handler. ([#29085](https://github.com/sympy/sympy/pull/29085) by [@shahid-rahaman](https://github.com/shahid-rahaman))

  * Fixed [is_monotonic](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/calculus/singularities.py:362:0-430:62) and related functions to verify continuity before checking monotonicity. Functions with poles or discontinuities now correctly return `False`. ([#28590](https://github.com/sympy/sympy/pull/28590) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fix `AccumBounds.intersection`, it obeys commutativity when the two intervals share the same upper bound but differ on the lower bound now. ([#28611](https://github.com/sympy/sympy/pull/28611) by [@T90REAL](https://github.com/T90REAL))

  * Fixes singularity detection in case of $f(t) \propto 0^t$. ([#28402](https://github.com/sympy/sympy/pull/28402) by [@klimanek](https://github.com/klimanek))

  * Fixes therefore domains of continuity. ([#28402](https://github.com/sympy/sympy/pull/28402) by [@klimanek](https://github.com/klimanek))

* codegen
  * Fixed numerical evaluation of `log2`, `logaddexp`, `logaddexp2`, `cosm1`, and `powm1` treating binary precision as decimal digits and computing at unnecessarily high precision. ([#30963](https://github.com/sympy/sympy/pull/30963) by [@raman118](https://github.com/raman118))

  * Fixed a bug in the reshape function where the order parameter was incorrectly conditioned on the pad parameter. ([#28081](https://github.com/sympy/sympy/pull/28081) by [@meatulbisht](https://github.com/meatulbisht))

* combinatorics
  * Improved the efficiency of free-group subword slicing and searching by operating directly on the compressed word representation. ([#31728](https://github.com/sympy/sympy/pull/31728) by [@smichr](https://github.com/smichr))

  * Corrected `eliminate_word` missing inverse occurrences and failing to respect `inverse=False`. ([#31728](https://github.com/sympy/sympy/pull/31728) by [@smichr](https://github.com/smichr))

  * Corrected polycyclic word collection for power relations involving multiple generators. ([#31728](https://github.com/sympy/sympy/pull/31728) by [@smichr](https://github.com/smichr))

  * Fixed a `KeyError` in polycyclic group construction caused by redundant generators in derived subgroups. ([#31728](https://github.com/sympy/sympy/pull/31728) by [@smichr](https://github.com/smichr))

  * increased efficiency of `collected_word` by eliminating a duplicate search ([#31728](https://github.com/sympy/sympy/pull/31728) by [@smichr](https://github.com/smichr))

  * Correct rounding errors in the calculation of the number of
    Schur subsets. ([#31626](https://github.com/sympy/sympy/pull/31626) by [@smichr](https://github.com/smichr))

  * Fixed incorrect equality results after calling `make_confluent()` on finitely presented groups. ([#31297](https://github.com/sympy/sympy/pull/31297) by [@Zihao-Qi](https://github.com/Zihao-Qi))

  * Fixed `FpSubgroup.to_FpGroup()` raising `TypeError` when converting subgroups of finitely presented groups, with or without a cached coset table. ([#30955](https://github.com/sympy/sympy/pull/30955) by [@raman118](https://github.com/raman118))

  * Fixed `get_symmetric_group_sgs(0)` returning empty generators, allowing zero-rank tensor symmetry groups to be used in direct products and `TensorSymmetry` construction. ([#30957](https://github.com/sympy/sympy/pull/30957) by [@raman118](https://github.com/raman118))

  * Implemented Murnaghan-Nakayama rule to compute the character table of a symmetric group efficiently. ([#30266](https://github.com/sympy/sympy/pull/30266) by [@ForeverHaibara](https://github.com/ForeverHaibara))

  * Fixed the order of a PermutationGroup to always return a Python integer instead of a SymPy integer. ([#30267](https://github.com/sympy/sympy/pull/30267) by [@ForeverHaibara](https://github.com/ForeverHaibara))

  * Added the `CharacterTable` class and supports for computing character tables of permutation groups using Dixon's algorithm. Permutation groups now have a `character_table` method to return this. ([#30109](https://github.com/sympy/sympy/pull/30109) by [@ForeverHaibara](https://github.com/ForeverHaibara))

  * Fixed several aliasing bugs ([#29492](https://github.com/sympy/sympy/pull/29492) by [@bilichboris](https://github.com/bilichboris))

  * Kernel computation now works for all group homomorphisms with domain of finite index. ([#29375](https://github.com/sympy/sympy/pull/29375) by [@bilichboris](https://github.com/bilichboris))

  * Fixed that `PermutationGroup.is_normal` always returned true for abelian subgroup ([#29366](https://github.com/sympy/sympy/pull/29366) by [@bilichboris](https://github.com/bilichboris))

  * Clean up `Permutation.cyclic_form` by removing unnecessary assertions and sorting ([#29365](https://github.com/sympy/sympy/pull/29365) by [@bilichboris](https://github.com/bilichboris))

  * Fix data corruption bug in coset_transversal(). ([#28334](https://github.com/sympy/sympy/pull/28334) by [@rbrijder](https://github.com/rbrijder))

  * Added Molien series computation for permutation groups. ([#29134](https://github.com/sympy/sympy/pull/29134) by [@bilichboris](https://github.com/bilichboris))

  * Optimized `FreeGroupElement.__pow__` which is now up to 20x faster. ([#29112](https://github.com/sympy/sympy/pull/29112) by [@bilichboris](https://github.com/bilichboris))

  * Added `FreeGroupElement.prod` method to efficiently compute the product of a list of group elements. ([#29112](https://github.com/sympy/sympy/pull/29112) by [@bilichboris](https://github.com/bilichboris))

  * `nP()` now raises `ValueError` for negative `k`, consistent with `nC()` behavior. ([#29119](https://github.com/sympy/sympy/pull/29119) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Implemented `GroupHomomorphism.kernel` for homomorphisms to `FpGroup` with image of finite index. ([#29106](https://github.com/sympy/sympy/pull/29106) by [@bilichboris](https://github.com/bilichboris))

  * Added `GroupHomomorphism.factor` method, which produces a factorization into injective and surjective homomorphisms. ([#29106](https://github.com/sympy/sympy/pull/29106) by [@bilichboris](https://github.com/bilichboris))

  * Implemented `GroupHomomorphism.is_surjective` for infinite groups. ([#29106](https://github.com/sympy/sympy/pull/29106) by [@bilichboris](https://github.com/bilichboris))

  * Implement kernel computation for surjective homomorphisms of `FpGroup`s. ([#29093](https://github.com/sympy/sympy/pull/29093) by [@bilichboris](https://github.com/bilichboris))

  * Added quotient group method `FpGroup.quotient`. ([#29067](https://github.com/sympy/sympy/pull/29067) by [@bilichboris](https://github.com/bilichboris))

  * Improved `FpSubgroup.__contains__` for normal subgroups. ([#29067](https://github.com/sympy/sympy/pull/29067) by [@bilichboris](https://github.com/bilichboris))

  * Fixed how cyclic operations of `FreeGroupElement` treat identity. ([#29055](https://github.com/sympy/sympy/pull/29055) by [@bilichboris](https://github.com/bilichboris))

  * Fixed hash collisions for elements of free groups. ([#29052](https://github.com/sympy/sympy/pull/29052) by [@bilichboris](https://github.com/bilichboris))

  * Ensure that a `FreeGroupElement` is stored in reduced form. ([#29033](https://github.com/sympy/sympy/pull/29033) by [@bilichboris](https://github.com/bilichboris))

  * Fixed `PermutationGroup` initialization to correctly handle multiple identity generators when `dups=False`. ([#29021](https://github.com/sympy/sympy/pull/29021) by [@bilichboris](https://github.com/bilichboris))

  * Fixed an off-by-one error in `Permutation.__call__` so that applying a permutation to an index equal to its size raises `TypeError` instead of `IndexError`. ([#29018](https://github.com/sympy/sympy/pull/29018) by [@bilichboris](https://github.com/bilichboris))

  * Rewrote `FpSubgroup.__contains__` using the Stallings foldings algorithm to correctly handle subgroup membership testing in free groups. ([#29017](https://github.com/sympy/sympy/pull/29017) by [@bilichboris](https://github.com/bilichboris))

  * Changed the group isomorphism algorithm so that it only checks mappings that match elements of the same order to improve its speed. ([#28795](https://github.com/sympy/sympy/pull/28795) by [@luca-berton1](https://github.com/luca-berton1))

  * implementation of quotient_group method for permutation groups. ([#28626](https://github.com/sympy/sympy/pull/28626) by [@luca-berton1](https://github.com/luca-berton1))

  * Fixed `collector.induced_pcgs()`dropping generators whose depth equals the length of the PC sequence, which caused `constructive_membership_test()` to incorrectly return `False` for valid group elements. ([#28651](https://github.com/sympy/sympy/pull/28651) by [@adarsh-priydarshi-5646](https://github.com/adarsh-priydarshi-5646))

  * Alternating group of order 2 was instantiated as the identity permutation on one element, now it is instantiated as the identity permutation on 2 elements as it should. ([#28638](https://github.com/sympy/sympy/pull/28638) by [@luca-berton1](https://github.com/luca-berton1))

  * Invert method for homomorphisms is rewritten for the case of Fp groups, since it wasn't consistent mathematically and crashed with key errors. In addition, an image membership test is added to invert. ([#28662](https://github.com/sympy/sympy/pull/28662) by [@luca-berton1](https://github.com/luca-berton1))

  * Fixed [Cycle().list(size=0)](cci:2://file:///Users/ayushkumarjha/Desktop/sympy/sympy/combinatorics/permutations.py:243:0-469:26) to return `[]` instead of `[0]`, ensuring consistency with [Permutation](cci:2://file:///Users/ayushkumarjha/Desktop/sympy/sympy/combinatorics/permutations.py:472:0-3027:23) behavior. ([#28661](https://github.com/sympy/sympy/pull/28661) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Corrected the initialization of the Extended Todd-Coxeter algorithm (useful for the rewriting of a Fp group element in terms of a chosen set of generators) : previously modified_coset_enumeration_r failed with a key error when it handled certain (non trivial) Fp groups, now it correctly returns the extended coset table. ([#28653](https://github.com/sympy/sympy/pull/28653) by [@luca-berton1](https://github.com/luca-berton1))

  * Fixed [AbelianGroup(1).random()](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/combinatorics/named_groups.py:7:0-52:12) crash. Trivial groups now correctly return identity element. ([#28639](https://github.com/sympy/sympy/pull/28639) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed a wrong implementation of group isomorphisms. ([#28570](https://github.com/sympy/sympy/pull/28570) by [@luca-berton1](https://github.com/luca-berton1))


* concrete
  * Fixed `guess` using more iterations than requested when extra variables are supplied. ([#31600](https://github.com/sympy/sympy/pull/31600) by [@arnavarya001](https://github.com/arnavarya001) and [@smichr](https://github.com/smichr))

  * Fixed incorrect definite sums in Gosper's algorithm by cancelling removable singularities at summation endpoints. ([#31371](https://github.com/sympy/sympy/pull/31371) by [@smichr](https://github.com/smichr))

  * `find_simple_recurrence_vector` now uses the Berlekamp-Massey algorithm, reducing from $O(n^2o)$ to $O(no)$ arithmetic operations; in practice, the difference in time is somewhat greater still. ([#31443](https://github.com/sympy/sympy/pull/31443) by [@DroneBetter](https://github.com/DroneBetter))

  * The ``Product`` docstring now describes the product convention using
    inclusive limit notation, consistent with the ``Sum`` docstring. ([#29916](https://github.com/sympy/sympy/pull/29916) by [@vaibhav-patel](https://github.com/vaibhav-patel))

  * Added logic for handling summations of rational functions over the interval [-∞, k] ([#27827](https://github.com/sympy/sympy/pull/27827) by [@oscarbenjamin](https://github.com/oscarbenjamin), [@smichr](https://github.com/smichr), and [@t-sibiraj](https://github.com/t-sibiraj))

  * Fixed a bug where matrix summation over a null range returned Zero instead of ZeroMatrix. ([#28738](https://github.com/sympy/sympy/pull/28738) by [@rishabhc33](https://github.com/rishabhc33))


* core
  * Fixed incorrect zero remainders in Float modulo operations, e.g. `Float(1e20) % Float(3)` now returns `1.0` instead of zero. ([#31806](https://github.com/sympy/sympy/pull/31806) by [@smichr](https://github.com/smichr))

  * `evalf_pow` now discards low-accuracy imaginary parts on symbolically real bases and exponents, preventing spurious imaginary terms and branch-cut sign flips. ([#31658](https://github.com/sympy/sympy/pull/31658) by [@aryan105825](https://github.com/aryan105825))

  * `Tuple` now supports `evalf()` and `n()`, which evaluate each element numerically. ([#31625](https://github.com/sympy/sympy/pull/31625) by [@goul4rt](https://github.com/goul4rt))

  * Improve the efficiency and robustness of `integer_log` by correcting floating-point estimates in both directions. ([#31626](https://github.com/sympy/sympy/pull/31626) by [@smichr](https://github.com/smichr))

  * Fixed `args_cnc()` misclassifying commutative factors that follow noncommutative factors in unevaluated products. ([#31682](https://github.com/sympy/sympy/pull/31682) by [@raman118](https://github.com/raman118))

  * Fixed incorrect constancy detection for expressions containing floating-point numbers. ([#31679](https://github.com/sympy/sympy/pull/31679) by [@raman118](https://github.com/raman118))

  * Improved the performance of `Expr.expand()` for multinomial powers and products of independent binomials. ([#31343](https://github.com/sympy/sympy/pull/31343) by [@drjamesneiman-eagle](https://github.com/drjamesneiman-eagle))

  * Fixed `round()` of negative numbers returning a zero Float such as `-0.e-1` when rounding to one significant digit. ([#31612](https://github.com/sympy/sympy/pull/31612) by [@ANIRUDDH-001](https://github.com/ANIRUDDH-001) and [@smichr](https://github.com/smichr))

  * Correct handling of bound and free variables in `Subs` by `as_dummy`, `has_free` and `has_xfree`, also correcting results from routines that depend on them. ([#31560](https://github.com/sympy/sympy/pull/31560) by [@smichr](https://github.com/smichr))

  * Fixed `zoo**oo` evaluating to `0` instead of `zoo` in `ComplexInfinity._eval_power`. ([#31502](https://github.com/sympy/sympy/pull/31502) by [@jeethgame](https://github.com/jeethgame))

  * `_mask_nc` no longer recurses into nodes that are not `Add`/`Mul`/`Pow`, fixing `factor()` silently dropping terms from expressions containing `F(Not(...))`. ([#31411](https://github.com/sympy/sympy/pull/31411) by [@A2wkiller](https://github.com/A2wkiller) and [@smichr](https://github.com/smichr))

  * Fixed `Number.__divmod__` and `Integer // Rational` returning an off-by-one quotient and non-zero remainder when the exact quotient is a negative integer. ([#31328](https://github.com/sympy/sympy/pull/31328) by [@anjalimishra-0007](https://github.com/anjalimishra-0007) and [@smichr](https://github.com/smichr))

  * Stopped ``from sympy import *`` from importing the ``evalf`` and ``release`` modules. ([#31436](https://github.com/sympy/sympy/pull/31436) by [@akashdeep62992-star](https://github.com/akashdeep62992-star))

  * Numerical evaluation of nested products is now faster and less
    susceptible to premature loss of small factors when using
    `evalf(chop=True)`. ([#31448](https://github.com/sympy/sympy/pull/31448) by [@smichr](https://github.com/smichr))

  * Improved `equals` to correctly compare series containing equivalent finite parts and identical Order terms. ([#31372](https://github.com/sympy/sympy/pull/31372) by [@smichr](https://github.com/smichr))

  * Type annotations on `Basic.replace`. ([#31121](https://github.com/sympy/sympy/pull/31121) by [@hunterhogan](https://github.com/hunterhogan))

  * Type annotations on `Expr.as_ordered_terms` and `Expr.diff`. ([#31070](https://github.com/sympy/sympy/pull/31070) by [@hunterhogan](https://github.com/hunterhogan))

  * Fixed the cache wrapper replacing `TypeError` exceptions with an unrelated `AttributeError` when their messages are not strings. ([#31125](https://github.com/sympy/sympy/pull/31125) by [@raman118](https://github.com/raman118))

  * `gcd_terms` and `factor_terms` are faster because `Factors` no longer sympifies its dict argument. ([#31057](https://github.com/sympy/sympy/pull/31057) by [@deadstrobe5](https://github.com/deadstrobe5) and [@smichr](https://github.com/smichr))

  * Annotate `Expr.coeff` signature. ([#31091](https://github.com/sympy/sympy/pull/31091) by [@hunterhogan](https://github.com/hunterhogan))

  * evaluation of Mod upon instantiation has been improved wrt Float and Rational coefficients ([#31042](https://github.com/sympy/sympy/pull/31042) by [@smichr](https://github.com/smichr))

  * Fixed unintended free symbols introduced when differentiating undefined functions with composite arguments. ([#31087](https://github.com/sympy/sympy/pull/31087) by [@Cypher-Monarch](https://github.com/Cypher-Monarch))

  * Annotate signatures of Basic.doit, Atom.doit, and Expr.doit ([#31074](https://github.com/sympy/sympy/pull/31074) by [@hunterhogan](https://github.com/hunterhogan))

  * Added type annotations for `xreplace`. ([#30990](https://github.com/sympy/sympy/pull/30990) by [@hunterhogan](https://github.com/hunterhogan))

  * Removed the unused `hack2` keyword argument from `Atom.xreplace`. ([#30990](https://github.com/sympy/sympy/pull/30990) by [@hunterhogan](https://github.com/hunterhogan))

  * singleton: Add 8 more types ([#31027](https://github.com/sympy/sympy/pull/31027) by [@hunterhogan](https://github.com/hunterhogan))

  * Annotations for `Basic.has`. ([#31068](https://github.com/sympy/sympy/pull/31068) by [@hunterhogan](https://github.com/hunterhogan))

  * mod(a,b) with a/b < 0 now correctly computes value for symbolic a and b (and numeric a/b) ([#31051](https://github.com/sympy/sympy/pull/31051) by [@smichr](https://github.com/smichr))

  * `subs` is faster, up to 5x for substitutions with large dicts, because `Basic.is_same` no longer walks identical or differently typed subtrees. ([#31019](https://github.com/sympy/sympy/pull/31019) by [@deadstrobe5](https://github.com/deadstrobe5) and [@smichr](https://github.com/smichr))

  * mul ([#31024](https://github.com/sympy/sympy/pull/31024) by [@hunterhogan](https://github.com/hunterhogan))

  * Add types to 3 Mul attributes ([#31024](https://github.com/sympy/sympy/pull/31024) by [@hunterhogan](https://github.com/hunterhogan))

  * Improved numerical evaluation of square roots to avoid incorrect branch selection caused by spurious imaginary components. ([#31032](https://github.com/sympy/sympy/pull/31032) by [@smichr](https://github.com/smichr))

  * as_terms no longer uses evaluation to order terms by their numerical coefficients ([#30918](https://github.com/sympy/sympy/pull/30918) by [@smichr](https://github.com/smichr))

  * fixed a condition that allowed a hollow multiplication by 1 to remain in a final expression ([#31007](https://github.com/sympy/sympy/pull/31007) by [@smichr](https://github.com/smichr))

  * Restricted nonpolynomial sign inference to affine transformations of `exp`, `log`, and `sqrt` with univariate affine arguments and appropriate domain restrictions, while preserving existing polynomial inference. This prevents incorrect sign assumptions for discontinuous expressions over integer domains. ([#30986](https://github.com/sympy/sympy/pull/30986) by [@smichr](https://github.com/smichr))

  * Removed workarounds in Basic.xreplace, Basic.subs, Basic.replace, Basic.sort_key, and Basic.doit that allowed non-Basic objects in the args of a Basic instance. Downstream Basic subclasses that have non-Basic args may now raise errors in these methods (they should be fixed so that all args are Basic). ([#30994](https://github.com/sympy/sympy/pull/30994) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed recursion when numerically evaluating a complex absolute value with evaluation disabled. ([#30950](https://github.com/sympy/sympy/pull/30950) by [@raman118](https://github.com/raman118) and [@smichr](https://github.com/smichr))

  * improved accuracy of the evaluation (evalf) of products ([#30924](https://github.com/sympy/sympy/pull/30924) by [@smichr](https://github.com/smichr))

  * eliminated condition that caused recursion error when printing an evaluated expression in an evaluate(False) environment ([#30924](https://github.com/sympy/sympy/pull/30924) by [@smichr](https://github.com/smichr))

  * Fixed `.copy()` on symbols and other atoms to return the immutable atom itself instead of failing when reconstructing it from empty arguments. ([#30959](https://github.com/sympy/sympy/pull/30959) by [@raman118](https://github.com/raman118))

  * `count_ops` should be faster since it now relies on structural information and avoids inference ([#30941](https://github.com/sympy/sympy/pull/30941) by [@smichr](https://github.com/smichr))

  * `Lambda.subs` no longer replaces an expression that contains a bound variable. Formerly, `Lambda(x, x**2).subs(x**2, z)` incorrectly gave `Lambda(x, z)`; now it gives the unchanged `Lambda(x, x**2)` ([#30910](https://github.com/sympy/sympy/pull/30910) by [@tqa236](https://github.com/tqa236))

  * Fixed `Dummy` equality when `dummy_index` is a SymPy `Integer`, so that `sympify(srepr(expr))` keeps `Dummy` symbols intact. ([#30929](https://github.com/sympy/sympy/pull/30929) by [@Dengzi555](https://github.com/Dengzi555))

  * handling of fractions in relationals like `1/pos_int <= 1` is improved ([#30754](https://github.com/sympy/sympy/pull/30754) by [@smichr](https://github.com/smichr))

  * the constant portion of Add now analyzed in assumptions includes all extended real terms, not only Rational ([#30882](https://github.com/sympy/sympy/pull/30882) by [@smichr](https://github.com/smichr))

  * improved assumption checking for monotonic univariate expressions (like `log(Dummy(odd=True,prime=True))>1`) ([#30882](https://github.com/sympy/sympy/pull/30882) by [@smichr](https://github.com/smichr))

  * `as_terms` correctly accumulates exponents of repeated bases that appear in unevaluated Mul ([#30815](https://github.com/sympy/sympy/pull/30815) by [@smichr](https://github.com/smichr))

  * fixed `as_dummy` to preserve variable scoping in nested expressions with bound symbols. ([#30781](https://github.com/sympy/sympy/pull/30781) by [@smichr](https://github.com/smichr))

  * Ensure `__floor__`, `__ceil__`, and `__trunc__` return standard Python `int` to conform with PEP 3141. ([#30768](https://github.com/sympy/sympy/pull/30768) by [@rishiiicreates](https://github.com/rishiiicreates))

  * as_base_exp output is now literally (self.base, self.exp) ([#26912](https://github.com/sympy/sympy/pull/26912) by [@smichr](https://github.com/smichr))

  * Fixed `is_algebraic` returning `False` for an unevaluated `Pow` with an
    infinite base and a negative exponent, such as
    `Pow(Pow(0, -1, evaluate=False), -1, evaluate=False)`. ([#30667](https://github.com/sympy/sympy/pull/30667) by [@Yi-111-a](https://github.com/Yi-111-a))

  * improved assumption evaluation for expressions involving signed sums. ([#30636](https://github.com/sympy/sympy/pull/30636) by [@smichr](https://github.com/smichr))

  * Fixed a bug in `is_eq` function ([#30642](https://github.com/sympy/sympy/pull/30642) by [@ameyakhyati](https://github.com/ameyakhyati))

  * ``arity()`` now returns proper sets (``Naturals``, ``Range``) for functions with ``*args`` instead of ``None``. ([#30453](https://github.com/sympy/sympy/pull/30453) by [@utsab345](https://github.com/utsab345))

  * Fixed `evalf` of hypergeometric sums (e.g. `Sum(1.9**x/factorial(x), (x, 0, oo))`) giving a wrong value because `hypsum` truncated a non-integral term ratio to an integer. ([#30591](https://github.com/sympy/sympy/pull/30591) by [@logoshopper](https://github.com/logoshopper) and [@Yi-111-a](https://github.com/Yi-111-a))

  * Fixed the algebraicity check for powers with a zero base so that negative powers of zero are no longer incorrectly classified as algebraic. ([#30523](https://github.com/sympy/sympy/pull/30523) by [@Sunt-ing](https://github.com/Sunt-ing))

  * Added curry() method to Lambda ([#29997](https://github.com/sympy/sympy/pull/29997) by [@JosephMehdiyev](https://github.com/JosephMehdiyev) and [@krishnavbajoria02](https://github.com/krishnavbajoria02))

  * Improved type checker inference for arithmetic and relational operations with Expr and Number types. ([#29822](https://github.com/sympy/sympy/pull/29822) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed a bug on modulo of multiplications. Sometimes the result could be bigger than the modulus. ([#29769](https://github.com/sympy/sympy/pull/29769) by [@JosephMehdiyev](https://github.com/JosephMehdiyev))

  * Improved typing of as_coeff_Mul using @overload and Literal, so that calls with rational=True now correctly infer Rational coefficients instead of generic Number. ([#28383](https://github.com/sympy/sympy/pull/28383) by [@merintheres](https://github.com/merintheres))

  * Added `__format__` to the Rational class in core. (#28217). This new functionality would only work on Python versions >= 3.12 ([#28235](https://github.com/sympy/sympy/pull/28235) by [@SujalKumar06](https://github.com/SujalKumar06))

  * Rounding an expression to an int with `int(expr)` uses more robust numeric evaluation to avoid using slower symbolic simplification more often. ([#28307](https://github.com/sympy/sympy/pull/28307) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Merged non-return type annotations from ``microsoft/python-type-stubs`` ([#28267](https://github.com/sympy/sympy/pull/28267) by [@Avasam](https://github.com/Avasam))

  * Extend `as_independent` method to handle subclasses of `Add` or `Mul`, ([#28248](https://github.com/sympy/sympy/pull/28248) by [@JDBetteridge](https://github.com/JDBetteridge) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The hermitian and antihermitian predicates are no longer part of the old assumption system so for example `Symbol('x', hermitian=True)` does not make a symbol with `x.is_hermitian -> True`. The `x.is_hermitian` property is still available on all expressions though and should behave as before. ([#27997](https://github.com/sympy/sympy/pull/27997) by [@mathiscr](https://github.com/mathiscr) and [@TiloRC](https://github.com/TiloRC))

  * Added a non private variable (`all_assumptions`) that exposes the full list of asumptions predicates in the core assumptions. ([#29022](https://github.com/sympy/sympy/pull/29022) by [@SujalKumar06](https://github.com/SujalKumar06))

  * Fixed `Pow.as_real_imag` to correctly return `(nan, nan)` instead of `(zoo, 0)` when the base is zero. ([#28956](https://github.com/sympy/sympy/pull/28956) by [@harshgupta2125](https://github.com/harshgupta2125))

  * reduce overhead from typing imports. ([#28920](https://github.com/sympy/sympy/pull/28920) by [@Skylion007](https://github.com/Skylion007))

  * Derivatives of powers of commutative expressions are no unevaluated rather than incorrectly applying the commutative differentiation rule for powers. ([#28893](https://github.com/sympy/sympy/pull/28893) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed precision loss in evalf for log arguments extremely close to 1 (e.g., log(1 + 10**-10)). ([#28790](https://github.com/sympy/sympy/pull/28790) by [@ANAS727189](https://github.com/ANAS727189))

  * fixed bug in modulo evaluation that resulted in spurious squaring of terms when integer assumptions were on. ([#28759](https://github.com/sympy/sympy/pull/28759) by [@harsh-nod](https://github.com/harsh-nod))

  * Add back the py.typed file to expose sympy's type annotations. ([#28716](https://github.com/sympy/sympy/pull/28716) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Removed legacy Python 2 `__cmp__` methods from `logic.py` and `entity.py`, replaced with Python 3 comparison operators. ([#28484](https://github.com/sympy/sympy/pull/28484) by [@merintheres](https://github.com/merintheres))

  * Fixed `Mul.is_zero` returning `False` instead of `None` for products created with `evaluate=False`. ([#28122](https://github.com/sympy/sympy/pull/28122) by [@rosborn](https://github.com/rosborn))


* discrete
  * convolution functions no longer return [0] or raise an error when one input is empty. ([#31022](https://github.com/sympy/sympy/pull/31022) by [@smichr](https://github.com/smichr) and [@suchishah2807](https://github.com/suchishah2807))

  * Added type annotations to discrete transform functions and their helpers. ([#28817](https://github.com/sympy/sympy/pull/28817) by [@lejonck](https://github.com/lejonck) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * `convolution()` SymPy Integer inputs now get int processing and avoid numerical artifacts from the FFT fallback ([#29504](https://github.com/sympy/sympy/pull/29504) by [@jmnu4245](https://github.com/jmnu4245) and [@smichr](https://github.com/smichr))

  * `convolution` now preserves trailing 0s when Python ints are used ([#30771](https://github.com/sympy/sympy/pull/30771) by [@smichr](https://github.com/smichr))

* external
  * FIX: ``PythonMPQ`` now implements ``__floor__`` and ``__ceil__`` exactly, so ``math.floor`` and ``math.ceil`` no longer lose precision on large rationals. ([#31481](https://github.com/sympy/sympy/pull/31481) by [@1915rising](https://github.com/1915rising))

  * In almost all places local mpmath contexts are now used for internal calculations in place of using mpmath's global context (which was previously unsafe if the global context is manipulated as well as not working correctly in multithreaded code). ([#28765](https://github.com/sympy/sympy/pull/28765) by [@oscarbenjamin](https://github.com/oscarbenjamin))

* functions
  * Fixed `rewrite(exp, deep=False)` for trigonometric functions (`sin`, `cos`, `tan`, `cot`, `sec`, `csc`) so nested trigonometric and hyperbolic arguments are no longer rewritten when `deep=False`. ([#31921](https://github.com/sympy/sympy/pull/31921) by [@Aarush2099](https://github.com/Aarush2099))

  * Fixed `Piecewise` restricting a symbol to the reals when simplifying `Eq` and `Ne` conditions, which gave wrong results for e.g. `integrate(y**x, (x, 0, 2))` with `y <= 0`. ([#31192](https://github.com/sympy/sympy/pull/31192) by [@ishan-one8](https://github.com/ishan-one8))

  * Improved B-spline basis set construction by sharing intermediate polynomial calculations between adjacent splines. ([#31644](https://github.com/sympy/sympy/pull/31644) by [@smichr](https://github.com/smichr))

  * Support closed form for `exp(a*x + b).diff((x, n))` when the slope is provably nonzero. ([#31071](https://github.com/sympy/sympy/pull/31071) by [@11350613](https://github.com/11350613))

  * Fixed a precision-loss regression in B-spline construction with mixed rational and floating-point knots. ([#31642](https://github.com/sympy/sympy/pull/31642) by [@smichr](https://github.com/smichr))

  * Significantly improved B-spline construction performance by performing arithmetic directly on polynomial pieces. ([#31618](https://github.com/sympy/sympy/pull/31618) by [@smichr](https://github.com/smichr))

  * `subfactorial` is approximately 3 times faster, by using $!n=n\cdot!(n-1)+(-1)^n$ instead of $!n=(n-1)\cdot(!(n-1)+!(n-2))$. ([#31513](https://github.com/sympy/sympy/pull/31513) by [@DroneBetter](https://github.com/DroneBetter))

  * Optimise `harmonic.eval(n,m)`; it now computes the sum via binary splitting on each of a sequence of Fenwick trees when `n,m` are both positive integers. ([#30451](https://github.com/sympy/sympy/pull/30451) by [@DroneBetter](https://github.com/DroneBetter))

  * Fixed `SingularityFunction._eval_nseries` ignoring the requested series order (the exponent shadowed it), which gave wrong series expansions and could cause a nonterminating leading-term calculation. ([#31583](https://github.com/sympy/sympy/pull/31583) by [@A2wkiller](https://github.com/A2wkiller))

  * Corrected Fibonacci and Lucas closed-form rewrites for non-integer real and complex arguments. ([#31563](https://github.com/sympy/sympy/pull/31563) by [@RFT-SIRM](https://github.com/RFT-SIRM))

  * Fixed incorrect results from Motzkin number helper methods for large integers. ([#31516](https://github.com/sympy/sympy/pull/31516) by [@smichr](https://github.com/smichr))

  * Fixed the derivative of `assoc_laguerre` with respect to `alpha`. ([#31525](https://github.com/sympy/sympy/pull/31525) by [@0xeriiic](https://github.com/0xeriiic))

  * `riemann_xi` no longer returns `nan` at negative even integers. ([#31528](https://github.com/sympy/sympy/pull/31528) by [@0xeriiic](https://github.com/0xeriiic))

  * Fixed the complex conjugate of `hn1` and `hn2`. ([#31529](https://github.com/sympy/sympy/pull/31529) by [@0xeriiic](https://github.com/0xeriiic))

  * `mobius` no longer evaluates to a wrong value for products with symbolic factors such as `mobius(2*m)`. ([#31527](https://github.com/sympy/sympy/pull/31527) by [@0xeriiic](https://github.com/0xeriiic))

  * `mobius(n**2)` for a positive integer symbol `n` is no longer evaluated to 0, since it is 1 for n = 1. ([#31527](https://github.com/sympy/sympy/pull/31527) by [@0xeriiic](https://github.com/0xeriiic))

  * Fixed `motzkin(n)`, which returned the (n-1)-th Motzkin number. ([#31526](https://github.com/sympy/sympy/pull/31526) by [@0xeriiic](https://github.com/0xeriiic) and [@smichr](https://github.com/smichr))

  * Fixed the propagation of series expansion direction to Piecewise branches. ([#31376](https://github.com/sympy/sympy/pull/31376) by [@smichr](https://github.com/smichr))

  * Added type annotations for `Piecewise`, `ExprCondPair`, and `piecewise_fold`. ([#30965](https://github.com/sympy/sympy/pull/30965) by [@hunterhogan](https://github.com/hunterhogan))

  * Compute `stirling(n,k)` by performing the recurrence in a parallelogram instead of a trapezoid; this is about twice as fast at generating full rows, and saves about a linear factor for small/fixed `n-k`. ([#30695](https://github.com/sympy/sympy/pull/30695) by [@DroneBetter](https://github.com/DroneBetter))

  * `tribonacci(n)` now uses Karatsuba's method for `n<16384` and Toom-Cook thereafter, reducing multiplications from 9 to 6 and 5 respectively, making it about 1.8× faster for large `n`. ([#30541](https://github.com/sympy/sympy/pull/30541) by [@DroneBetter](https://github.com/DroneBetter) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * `expand_power_base` no longer treats `exp_polar` factors in a power's base like ordinary non-real factors. ([#30883](https://github.com/sympy/sympy/pull/30883) by [@smichr](https://github.com/smichr))

  * Fixed finite binomial sums with symbolic integer parameters. ([#30716](https://github.com/sympy/sympy/pull/30716) by [@tanush78](https://github.com/tanush78))

  * Fixed `log(x).is_finite` returning `True` when `x` could be zero. ([#30752](https://github.com/sympy/sympy/pull/30752) by [@utsab345](https://github.com/utsab345))

  * `bell(n,x)` now uses only `bell(n-1,x)` instead of all `n` preceding outputs; it is about 2^18 times faster at generating the first 512 terms. ([#30687](https://github.com/sympy/sympy/pull/30687) by [@DroneBetter](https://github.com/DroneBetter))

  * Fixed `acot(-x)` and `acoth(-x)` being rewritten to `-acot(x)` and `-acoth(x)`, which gave an incorrect result after substituting `x = 0`. ([#30590](https://github.com/sympy/sympy/pull/30590) by [@logoshopper](https://github.com/logoshopper) and [@Yi-111-a](https://github.com/Yi-111-a))

  * Fixed a bug where expansion variable was overwritten by argument when calculating series for sinc ([#30562](https://github.com/sympy/sympy/pull/30562) by [@cclaesson](https://github.com/cclaesson))

  * Switch Fibonacci polynomials and Tribonacci numbers/polynomials from direct recurrence to polynomial exponentiation by squaring ([#30452](https://github.com/sympy/sympy/pull/30452) by [@DroneBetter](https://github.com/DroneBetter))

  * `_bell_poly` (univariate Bell/Touchard polynomial) in `functions.combinatorial.numbers.bell` now performs its recurrence on lists instead of expressions. (This is about 100 times faster for `bell(192,x)`.) ([#30478](https://github.com/sympy/sympy/pull/30478) by [@DroneBetter](https://github.com/DroneBetter))

  * The derivative of ``asech(x)`` is now correct for ``x < -1`` and matches the derivative of ``acosh(1/x)``. ([#30454](https://github.com/sympy/sympy/pull/30454) by [@utsab345](https://github.com/utsab345))

  - Added Jacobi theta functions with symbolic differentiation and mpmath-backed numerical evaluation. ([#30205](https://github.com/sympy/sympy/pull/30205) by [@HeskethGD](https://github.com/HeskethGD))

  * Fixed incorrect signs in ``li(z).rewrite(Shi)``, ``li(z).rewrite(Chi)``, and ``erfi(z).rewrite(expint)``. ([#30353](https://github.com/sympy/sympy/pull/30353) by [@SaxdaAnhalta](https://github.com/SaxdaAnhalta))

  * Refined numerical calculation for owens_t and Li in cases of strong cancellation where loss of accuracy can become significant. ([#30347](https://github.com/sympy/sympy/pull/30347) by [@kadirb4rut](https://github.com/kadirb4rut))

  * Fixed the order of `besseli` in `airyaiprime(z).rewrite(besseli)` for generic arguments (was `-1/3` instead of `-2/3`). ([#30350](https://github.com/sympy/sympy/pull/30350) by [@SaxdaAnhalta](https://github.com/SaxdaAnhalta))

  * Add `owens_t` function. ([#30143](https://github.com/sympy/sympy/pull/30143) by [@salastro](https://github.com/salastro))

  * Sped up Max/Min by pruning the number of pairwise comparisons between arguments ([#30182](https://github.com/sympy/sympy/pull/30182) by [@cckolon](https://github.com/cckolon))

  * Fixed a bug where expressions like `asec(-csc(e))` evaluated incorrectly as `asec(csc(e))`. ([#29711](https://github.com/sympy/sympy/pull/29711) by [@mncrftfrcnm](https://github.com/mncrftfrcnm))

  * Enabled closed-form expressions for the n-th derivatives of `sin`, `cos`, `sinh`, `cosh`, and `log`. ([#29394](https://github.com/sympy/sympy/pull/29394) by [@haru-44](https://github.com/haru-44))

  * Fixed a bug where `atanh(tanh(x))` was not simplifying for real number inputs. ([#28382](https://github.com/sympy/sympy/pull/28382) by [@cp50](https://github.com/cp50))

  * `atan(zoo)` no longer evaluates to `AccumBounds`. This fixed a bug causing incorrect limit evaluations. ([#28361](https://github.com/sympy/sympy/pull/28361) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed a bug where `erfcinv` is not evaluated numerically when using `evalf` ([#28090](https://github.com/sympy/sympy/pull/28090) by [@APN-Pucky](https://github.com/APN-Pucky))

  * Fixed a bug with multiple nested integrals of a piecewise function. ([#28511](https://github.com/sympy/sympy/pull/28511) by [@luca-berton1](https://github.com/luca-berton1))


* geometry
  * Fixed incorrect results in `closest_points()` and `farthest_points()` caused by floating-point rounding when comparing distances between points with exact rational or integer coordinates. ([#31896](https://github.com/sympy/sympy/pull/31896) by [@Anuragluck](https://github.com/Anuragluck) and [@smichr](https://github.com/smichr))

  * Added `Polygon.as_curve()` to parameterize a polygon boundary by side index. ([#31689](https://github.com/sympy/sympy/pull/31689) by [@raman118](https://github.com/raman118) and [@smichr](https://github.com/smichr))

  * Fixed `RegularPolygon.vertices` to traverse vertices in the reversed direction when the radius is negative, matching `RegularPolygon.area` and `RegularPolygon.reflect`. ([#31704](https://github.com/sympy/sympy/pull/31704) by [@Hiak-Harsha](https://github.com/Hiak-Harsha))

  * Fixed negative triangle inradii and exradii for clockwise vertex order and corrected the side associated with each excenter. ([#31672](https://github.com/sympy/sympy/pull/31672) by [@raman118](https://github.com/raman118))

  * Fixed boundary distances for intersecting and nested convex polygons. ([#31672](https://github.com/sympy/sympy/pull/31672) by [@raman118](https://github.com/raman118))

  * Added a `normalize=True` option to `Curve.arbitrary_point()` that maps 0 and 1 to the endpoints of a finite curve. ([#31212](https://github.com/sympy/sympy/pull/31212) by [@raman118](https://github.com/raman118) and [@smichr](https://github.com/smichr))

  * `centroid` now accepts `Ellipse` (including `Circle`) objects, alone or mixed with `Polygon`, weighting each by its signed area. ([#31568](https://github.com/sympy/sympy/pull/31568) by [@A2wkiller](https://github.com/A2wkiller))

  * A simpler symbolic form is returned for the distance from a 3D line to a point. ([#31519](https://github.com/sympy/sympy/pull/31519) by [@smichr](https://github.com/smichr))

  * Distance between two 2D lines is now supported, including cases of symbolically undecidable parallelism. ([#31519](https://github.com/sympy/sympy/pull/31519) by [@smichr](https://github.com/smichr))

  * Distances from points to rays and segments can now be calculated with symbolic coordinates without requiring decidable inequalities. ([#31520](https://github.com/sympy/sympy/pull/31520) by [@smichr](https://github.com/smichr))

  * Ray.distance(Plane) and Segment.distance(Plane) are now implemented. ([#31520](https://github.com/sympy/sympy/pull/31520) by [@smichr](https://github.com/smichr))

  * Clarified the signed-area semantics of `centroid()`, including how oppositely oriented polygons can represent holes. ([#31564](https://github.com/sympy/sympy/pull/31564) by [@RFT-SIRM](https://github.com/RFT-SIRM))

  * A simpler symbolic form is returned (and more quickly) for the distance from a 2D line to a point. ([#31507](https://github.com/sympy/sympy/pull/31507) by [@smichr](https://github.com/smichr))

  * `Polygon.arbitrary_point` now accepts the parameter value 1, returning the polygon's first vertex instead of `nan` ([#31514](https://github.com/sympy/sympy/issues/31514) by [@A2wkiller](https://github.com/A2wkiller)) ([#31517](https://github.com/sympy/sympy/pull/31517) by [@A2wkiller](https://github.com/A2wkiller))

  * Fix collinear point reduction in \Triangle\ to always return the full segment regardless of vertex order. ([#31270](https://github.com/sympy/sympy/pull/31270) by [@Ganesh1729-ui](https://github.com/Ganesh1729-ui) and [@Ganesh172919](https://github.com/Ganesh172919))

  * Use \Abs\ in \Ellipse.evolute()\ to ensure valid centers of curvature with negative coordinates evaluate to 0 instead of yielding complex branches. ([#31268](https://github.com/sympy/sympy/pull/31268) by [@Ganesh1729-ui](https://github.com/Ganesh1729-ui) and [@Ganesh172919](https://github.com/Ganesh172919))

  * Updated `Plane.distance` to use direct closed-form symbolic formulas for `Point3D`, `LinearEntity3D` (`Segment3D`, `Ray3D`, `Line3D`), and `Plane`, enabling exact evaluation on symbolic coordinates without `Undecidable` errors. ([#30827](https://github.com/sympy/sympy/pull/30827) by [@knowprasad](https://github.com/knowprasad))

  * Fixed `Plane.distance()` raising `ValueError` when passed parallel `Segment3D` or `Ray3D` objects. ([#30779](https://github.com/sympy/sympy/pull/30779) by [@knowprasad](https://github.com/knowprasad))

  * Corrected typos and invalid attribute references in Polygon docstrings. ([#30734](https://github.com/sympy/sympy/pull/30734) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed incorrect excenter calculations in `Triangle.excenters` by correcting operator precedence, side length assignments, and adding a reference to the correct formula. Updated docstring example to reflect accurate output. ([#28262](https://github.com/sympy/sympy/pull/28262) by [@AcceleratorHTH](https://github.com/AcceleratorHTH))

  * Raised an error when `Plane.equation` would create a symbol clash. ([#29172](https://github.com/sympy/sympy/pull/29172) by [@adityap-codes07](https://github.com/adityap-codes07))

  * Fix RecursionError in GeometryEntity.subs when substituting Points. ([#29044](https://github.com/sympy/sympy/pull/29044) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed Polygon.centroid returns nan coordinates for zero area polygon. ([#29088](https://github.com/sympy/sympy/pull/29088) by [@IronwallxR5](https://github.com/IronwallxR5))

  * Fixed `UnboundLocalError` in centroid() when processing mixed geometry types (e.g. Points and Segments together). ([#29077](https://github.com/sympy/sympy/pull/29077) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed `Line.is_parallel`, `Line.is_perpendicular`, `Line.angle_between`, and `Line.smallest_angle_between` raising `AttributeError` instead of `TypeError` when passed invalid arguments. ([#29032](https://github.com/sympy/sympy/pull/29032) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed `IndexError` in `Plane.projection()` for planes with zero normal vector components. ([#28613](https://github.com/sympy/sympy/pull/28613) by [@adarsh-priydarshi-5646](https://github.com/adarsh-priydarshi-5646))


* integrals
  * Some integrals with piecewise functions having periodic conditions that previously returned wrong results have been fixed so that they either do not evaluate or evaluate correctly. ([#31822](https://github.com/sympy/sympy/pull/31822) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed incorrect antiderivatives and exceptions arising from partial Risch integration of hyperexponential expressions. ([#31439](https://github.com/sympy/sympy/pull/31439) by [@smichr](https://github.com/smichr))

  * Integration hints are now respected when evaluating nonelementary residuals returned by the Risch algorithm. ([#31439](https://github.com/sympy/sympy/pull/31439) by [@smichr](https://github.com/smichr))

  * Fixed polytope_integrate for nonconvex polygons with clockwise=True, polyhedra whose faces begin with collinear vertices, and hyperplane representations supplied with Python integer offsets. ([#31780](https://github.com/sympy/sympy/pull/31780) by [@smichr](https://github.com/smichr))

  * Improved the performance of polynomial integration over polygons and polyhedra by avoiding redundant geometric calculations and simplifying the recursive integration process. ([#31780](https://github.com/sympy/sympy/pull/31780) by [@smichr](https://github.com/smichr))

  * Fixed incorrect results from `polytope_integrate` for factored polynomials and polynomials with symbolic coefficients. ([#31224](https://github.com/sympy/sympy/pull/31224) by [@raman118](https://github.com/raman118) and [@smichr](https://github.com/smichr))

  * Improved generator selection in the heuristic Risch integrator,
    reducing expensive unsuccessful integration attempts and restoring
    support for certain integrands involving derivatives of undefined
    functions. ([#31637](https://github.com/sympy/sympy/pull/31637) by [@smichr](https://github.com/smichr))

  - transforms: Two small errors fixed in laplace.py ([#31277](https://github.com/sympy/sympy/pull/31277) by [@hanspi42](https://github.com/hanspi42))

  * Fixed crash when calling `integrate` on products of exponentials with transcendental bases. ([#30886](https://github.com/sympy/sympy/pull/30886) by [@aarav570](https://github.com/aarav570) and [@smichr](https://github.com/smichr))

  * Fixed `free_symbols` of unevaluated integral transforms whose transform variable is an expression. Formerly, `LaplaceTransform(f(t), t, 2*s).diff(s)` incorrectly gave `0`, and `inverse_laplace_transform(LaplaceTransform(f(t), t, s - 2), s, t)` incorrectly gave `0`. ([#30895](https://github.com/sympy/sympy/pull/30895) by [@maaz7409](https://github.com/maaz7409))

  * Fixed the sign in the frequency-shift rule of `inverse_laplace_transform`. Formerly, `inverse_laplace_transform(F(s - 2), s, t)` for an undefined function `F` incorrectly gave `exp(-2*t)` times the inverse transform of `F(s)` instead of `exp(2*t)`. ([#30888](https://github.com/sympy/sympy/pull/30888) by [@maaz7409](https://github.com/maaz7409))

  * Added `Integral.reverse_limits` to swap integration limits with a compensating sign change. ([#30776](https://github.com/sympy/sympy/pull/30776) by [@mirajcs](https://github.com/mirajcs) and [@smichr](https://github.com/smichr))

  - Improve the code that fixes discontinuities of integrals containing `tan` or `cot`, fixing several definite integral wrong results. ([#30558](https://github.com/sympy/sympy/pull/30558) by [@asmeurer](https://github.com/asmeurer))

  * Fixed an infinite recursion bug in `manualintegrate` when integrating quotients of logarithmic and trigonometric functions. ([#30682](https://github.com/sympy/sympy/pull/30682) by [@ChanchalSh2005](https://github.com/ChanchalSh2005))

  * Add new `max_depth` option to `integral_steps` to cap depth reached in subintegrals steps. ([#30311](https://github.com/sympy/sympy/pull/30311) by [@salastro](https://github.com/salastro) and [@Upabjojr](https://github.com/Upabjojr))

  * Add new `branch` option to `integral_steps` to toggle the exploration of branching alternatives. ([#30311](https://github.com/sympy/sympy/pull/30311) by [@salastro](https://github.com/salastro) and [@Upabjojr](https://github.com/Upabjojr))

  * Added support for integrals of the forms `p(x)*sin/cos(q(x))` and `p(x)*sin(q(x))*cos(r(x))`; where `p(x)` is a polynomial, and `q(x)` and `r(x)` are polynomial of the second degree. ([#30311](https://github.com/sympy/sympy/pull/30311) by [@salastro](https://github.com/salastro) and [@Upabjojr](https://github.com/Upabjojr))

  * Fixed a bug where `manualintegrate` could hang indefinitely on integrands combining `exp` with trig/hyperbolic functions having quadratic arguments. ([#30311](https://github.com/sympy/sympy/pull/30311) by [@salastro](https://github.com/salastro) and [@Upabjojr](https://github.com/Upabjojr))

  * Recognize additional u-substitution opportunities of linear expressions. ([#30311](https://github.com/sympy/sympy/pull/30311) by [@salastro](https://github.com/salastro) and [@Upabjojr](https://github.com/Upabjojr))

  * Fixed a bug where `manualintegrate` could hang indefinitely on integrands of rational functions of exponentials. ([#30311](https://github.com/sympy/sympy/pull/30311) by [@salastro](https://github.com/salastro) and [@Upabjojr](https://github.com/Upabjojr))

  * Improved ``manualintegrate`` support for rational trigonometric integrals using Bioche substitutions. ([#30323](https://github.com/sympy/sympy/pull/30323) by [@Woodman04](https://github.com/Woodman04))

  * Added support for multiple-angle arguments, commensurable frequencies and phases, and a tangent half-angle fallback. ([#30323](https://github.com/sympy/sympy/pull/30323) by [@Woodman04](https://github.com/Woodman04))

  * Added Weierstrass, sine, cosine, and tangent substitutions for integrating rational functions of trigonometric expressions. ([#30172](https://github.com/sympy/sympy/pull/30172) by [@Woodman04](https://github.com/Woodman04))

  * Add piecewise degenerate cases for special functions. ([#30165](https://github.com/sympy/sympy/pull/30165) by [@salastro](https://github.com/salastro))

  * Add integral related to Owen's T function. ([#30143](https://github.com/sympy/sympy/pull/30143) by [@salastro](https://github.com/salastro))

  * Improved manual integration of trigonometric powers and products, including affine arguments and higher powers of tangent and cotangent. ([#30301](https://github.com/sympy/sympy/pull/30301) by [@asmeurer](https://github.com/asmeurer) and [@Woodman04](https://github.com/Woodman04))

  * Fixed incorrect trigonometric rewrites and improved performance for large trigonometric products. ([#30301](https://github.com/sympy/sympy/pull/30301) by [@asmeurer](https://github.com/asmeurer) and [@Woodman04](https://github.com/Woodman04))

  - Fix a crash when integrating `diff(exp(1/log(x))/log(x))` ([#30180](https://github.com/sympy/sympy/pull/30180) by [@asmeurer](https://github.com/asmeurer))

  * Added support for Chebyshev binomial differentials in `manualintegrate`. ([#30161](https://github.com/sympy/sympy/pull/30161) by [@Woodman04](https://github.com/Woodman04))

  * Fixed a bug where `manualintegrate` could hang indefinitely on integrands combining `exp` with trig/hyperbolic functions having quadratic arguments. ([#30079](https://github.com/sympy/sympy/pull/30079) by [@salastro](https://github.com/salastro))

  * Improved `manualintegrate` by adding Euler substitution support for expressions involving quadratic radicals. ([#29829](https://github.com/sympy/sympy/pull/29829) by [@Woodman04](https://github.com/Woodman04))

  * Improved `manualintegrate` by using `ratint` as a fallback when partial fraction decomposition cannot proceed further. ([#30144](https://github.com/sympy/sympy/pull/30144) by [@Woodman04](https://github.com/Woodman04))

  * Improved `manualintegrate` for rational functions with quadratic denominators ([#30037](https://github.com/sympy/sympy/pull/30037) by [@asmeurer](https://github.com/asmeurer) and [@Woodman04](https://github.com/Woodman04))

  * Add manual rules debugging ([#30042](https://github.com/sympy/sympy/pull/30042) by [@salastro](https://github.com/salastro))

  * Integration by parts can now recognize additional integrands by selecting directly integrable `dv` terms such as `x*exp(-x**2)` and `x*sin(x**2)`. ([#29988](https://github.com/sympy/sympy/pull/29988) by [@salastro](https://github.com/salastro))

  * Improved `manualintegrate` to apply integration by parts directly to the special error functions by treating them analogously to logarithmic and inverse trigonometric functions. ([#29963](https://github.com/sympy/sympy/pull/29963) by [@salastro](https://github.com/salastro))

  * Fixed a case where repeated integration by parts could end in a `DontKnowRule` even though the remaining integral was solvable by another integration technique. ([#29963](https://github.com/sympy/sympy/pull/29963) by [@salastro](https://github.com/salastro))

  * Improved `manualintegrate` for products of polynomial numerators and negative odd powers of square roots of quadratic polynomials. ([#29798](https://github.com/sympy/sympy/pull/29798) by [@Woodman04](https://github.com/Woodman04))

  * add support for product of a error special function, an exponential, and a polynomial integrands e.g. `erf(x)*exp(x)*x` ([#29960](https://github.com/sympy/sympy/pull/29960) by [@salastro](https://github.com/salastro))

  * Fixed a bug where the integration-by-parts rule could swap one special error function for another in the subintegral. ([#29959](https://github.com/sympy/sympy/pull/29959) by [@salastro](https://github.com/salastro))

  * Add documentation of design decisions and implementation details of `laplace.py` ([#28938](https://github.com/sympy/sympy/pull/28938) by [@hanspi42](https://github.com/hanspi42))

  * Improved Piecewise handling in manualintegrate to avoid redundant branches and simplify results. ([#29329](https://github.com/sympy/sympy/pull/29329) by [@Woodman04](https://github.com/Woodman04))

  * Extended `manualintegrate` to handle sqrt fractional linear integrals. ([#29263](https://github.com/sympy/sympy/pull/29263) by [@Woodman04](https://github.com/Woodman04))

  * Extend support for products involving special functions. ([#28351](https://github.com/sympy/sympy/pull/28351) by [@salastro](https://github.com/salastro))

  * Add support for products of error functions with logarithms. ([#28350](https://github.com/sympy/sympy/pull/28350) by [@salastro](https://github.com/salastro))

  * Improved manual integrate to handle cases like `exp(a*x)*cos(b*x)/x` and `exp(a*x)*sinh(b*x)/x`, returning results in terms of Ei. ([#28345](https://github.com/sympy/sympy/pull/28345) by [@salastro](https://github.com/salastro))

  * Added support for combinations of error functions and trigonometric/hyperbolic functions. ([#28295](https://github.com/sympy/sympy/pull/28295) by [@salastro](https://github.com/salastro))

  * `manualintegrate`: more support for exponential-error function products. ([#27863](https://github.com/sympy/sympy/pull/27863) by [@salastro](https://github.com/salastro))

  * Some integrals involving `erf(x)` are now handled by manualintegrate. ([#27862](https://github.com/sympy/sympy/pull/27862) by [@salastro](https://github.com/salastro))

  * Added `powsimp_rule` to simplify exponent expressions in manual integration. ([#27839](https://github.com/sympy/sympy/pull/27839) by [@salastro](https://github.com/salastro))

  * A bug in ratint was fixed. Previously integrate would give incorrect results for many integrals of rational functions with coefficients that involve symbols with the real=True assumption. ([#28189](https://github.com/sympy/sympy/pull/28189) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Import time was made faster by not using dataclasses in manualintegrate. ([#28921](https://github.com/sympy/sympy/pull/28921) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Added reduction rule for quadratic forms `(ax^2 + bx + c)**(n/2)` where `n` is an odd integer < -1 (e.g. -3, -5), allowing `manualintegrate` to handle these recursive cases. ([#28914](https://github.com/sympy/sympy/pull/28914) by [@ayush-bothra](https://github.com/ayush-bothra))

  * Added a test for the hypertangent case for Risch Differential Equations. ([#28904](https://github.com/sympy/sympy/pull/28904) by [@ayush-bothra](https://github.com/ayush-bothra))

  * Added a regression test for a Gaussian integral that previously caused infinite recursion. ([#28780](https://github.com/sympy/sympy/pull/28780) by [@ANAS727189](https://github.com/ANAS727189))

  * transforms: LaplaceTransform: ILT(LT(f(t), t, s), s, t) now returns f(t)*Heaviside(t). ([#28726](https://github.com/sympy/sympy/pull/28726) by [@hanspi42](https://github.com/hanspi42))

  * LaplaceTransform: correction of a sign error in one of the simple rules. ([#28691](https://github.com/sympy/sympy/pull/28691) by [@hanspi42](https://github.com/hanspi42))

  * Some improvements to the Risch algorithm that makes some integrals involving exponentials work now. ([#28428](https://github.com/sympy/sympy/pull/28428) by [@asmeurer](https://github.com/asmeurer))


* interactive
  * Fixed IPython pretty printing of Python-backed modular integers after `init_printing()`. ([#31229](https://github.com/sympy/sympy/pull/31229) by [@Shakestein](https://github.com/Shakestein))

  * Fixed `isympy -I` padding the IPython input history with spaces and storing the transformed code instead of the original input. Automatic int to `Integer` conversion now also works in Jupyter. ([#30684](https://github.com/sympy/sympy/pull/30684) by [@Upabjojr](https://github.com/Upabjojr))

  * Fixed unapplied `FunctionClass` objects not being recognized by `_can_print` in interactive printing. ([#30471](https://github.com/sympy/sympy/pull/30471) by [@sonusharma6-dsa](https://github.com/sonusharma6-dsa))

* liealgebras
  * fixed incorrect simple_roots of CartanType (F4, E6, E7, E8) (ordering did not produce proper Cartan matrix) ([#31193](https://github.com/sympy/sympy/pull/31193) by [@MajesticSlacks](https://github.com/MajesticSlacks) and [@npapapietro](https://github.com/npapapietro))

  * Fixed incorrect positive roots of G2 ([#31193](https://github.com/sympy/sympy/pull/31193) by [@MajesticSlacks](https://github.com/MajesticSlacks) and [@npapapietro](https://github.com/npapapietro))

  * Fixed incorrect reflection matrices for Bn and E8 ([#31193](https://github.com/sympy/sympy/pull/31193) by [@MajesticSlacks](https://github.com/MajesticSlacks) and [@npapapietro](https://github.com/npapapietro))

  * Fixed bugs where Lie groups of rank>9 did not work with `WeylGroup` ([#31193](https://github.com/sympy/sympy/pull/31193) by [@MajesticSlacks](https://github.com/MajesticSlacks) and [@npapapietro](https://github.com/npapapietro))

  * All roots are returned as `Matrix` ([#31193](https://github.com/sympy/sympy/pull/31193) by [@MajesticSlacks](https://github.com/MajesticSlacks) and [@npapapietro](https://github.com/npapapietro))

  * BREAKING CHANGE: Positive roots are returns as a` list` rather than a `dict` ([#31193](https://github.com/sympy/sympy/pull/31193) by [@MajesticSlacks](https://github.com/MajesticSlacks) and [@npapapietro](https://github.com/npapapietro))

  * Added `highest_root` and `fundamental_weight` methods to Cartan types ([#31193](https://github.com/sympy/sympy/pull/31193) by [@MajesticSlacks](https://github.com/MajesticSlacks) and [@npapapietro](https://github.com/npapapietro))

* logic
  - Fixed exponential blowup in `to_dnf` for negated `Xor` expressions (`Not(Xor(...))`) by honoring `form='dnf'` in `Not.to_nnf`. ([#31765](https://github.com/sympy/sympy/pull/31765) by [@mohamedalkon98](https://github.com/mohamedalkon98))

  * conversion of `ITE` expressions to algebraic normal form is available through `to_anf` function or method. ([#31743](https://github.com/sympy/sympy/pull/31743) by [@smichr](https://github.com/smichr))

  - Fixed a `KeyError` in `Xor` when three or more relationals have the same or negated canonical form. ([#31435](https://github.com/sympy/sympy/pull/31435) by [@mohamedalkon98](https://github.com/mohamedalkon98) and [@smichr](https://github.com/smichr))

  - Fixed a bug in `Equivalent` where duplicate canonically equivalent relationals caused incorrect evaluation or raised a `KeyError`. ([#31413](https://github.com/sympy/sympy/pull/31413) by [@mohamedalkon98](https://github.com/mohamedalkon98) and [@smichr](https://github.com/smichr))

  * Fixed `AttributeError` in `Xor.simplify()` when simplified arguments collapse `Xor` to a non-`Xor` expression such as a Boolean constant or symbol. ([#31540](https://github.com/sympy/sympy/pull/31540) by [@hardikkaurani](https://github.com/hardikkaurani) and [@smichr](https://github.com/smichr))

  * Fixed a RuntimeError when exhausting the Minisat22 solution generator. ([#31374](https://github.com/sympy/sympy/pull/31374) by [@smichr](https://github.com/smichr))

  * Fixed `simplify` giving wrong endpoint inclusion for some univariate boolean conditions, e.g. `simplify(~((x > 2) & (x < 5)))` gave `(x >= 5) | (x < 2)` instead of `(x >= 5) | (x <= 2)`. ([#30885](https://github.com/sympy/sympy/pull/30885) by [@OriRothClassiq](https://github.com/OriRothClassiq))

  * Fixed handling of Boolean constants in `satisfiable` across SAT backends, preventing incorrect models and ensuring consistent results for trivially true and false expressions. ([#30715](https://github.com/sympy/sympy/pull/30715) by [@sonusharma6-dsa](https://github.com/sonusharma6-dsa))

  * improved simplification of Relationals whether they are linear or not ([#30589](https://github.com/sympy/sympy/pull/30589) by [@smichr](https://github.com/smichr))

  * preserving potentially indeterminate additive groups during simplification ([#30589](https://github.com/sympy/sympy/pull/30589) by [@smichr](https://github.com/smichr))

  * Fixed incorrect predicate encoding in the Z3 satisfiability backend that could produce invalid satisfiable models. ([#29858](https://github.com/sympy/sympy/pull/29858) by [@Shubhankar-Joshi2489](https://github.com/Shubhankar-Joshi2489), [@SujalKumar06](https://github.com/SujalKumar06), and [@TiloRC](https://github.com/TiloRC))

  * Fixed `IndexError` bug with `satisfiable` when `use_lra_theory` was set to True. ([#29729](https://github.com/sympy/sympy/pull/29729) by [@TiloRC](https://github.com/TiloRC))

  - Fixed an issue that `evaluate=False` is not working for `And`, `Or`, `Xor`, `Equivalent`. ([#28062](https://github.com/sympy/sympy/pull/28062) by [@sylee957](https://github.com/sylee957))

  * Fixed a bug in `LRASolver.reset_bounds()` where the `upper_from_neg` flag was not being properly reset. ([#28075](https://github.com/sympy/sympy/pull/28075) by [@meatulbisht](https://github.com/meatulbisht) and [@TiloRC](https://github.com/TiloRC))

  * Added type hints to the `Boolean` class interface. ([#29135](https://github.com/sympy/sympy/pull/29135) by [@saikiranp-24](https://github.com/saikiranp-24))

  * Fixed simplify_logic ignoring dontcare argument when input is already in the requested form or is a simple symbol. ([#28842](https://github.com/sympy/sympy/pull/28842) by [@abhiskp](https://github.com/abhiskp))

  * Fixes #28369. ([#28842](https://github.com/sympy/sympy/pull/28842) by [@abhiskp](https://github.com/abhiskp))

  * Fixed Python 3.9 compatibility in `_get_odd_parity_terms` and `_get_even_parity_terms` by replacing `bit_count()` with version aware `_bit_count`. ([#28609](https://github.com/sympy/sympy/pull/28609) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed performance issue where [to_dnf(Xor(...))](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/logic/boolalg.py:1760:0-1797:39) was exponentially slower than [to_cnf(Xor(...))](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/logic/boolalg.py:1718:0-1757:14). Added `form` parameter to [to_nnf](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/logic/boolalg.py:1681:0-1715:43) pipeline to generate optimal normal form directly, improving performance from 100+ seconds to ~0.09 seconds for XOR with 10 variables. ([#28591](https://github.com/sympy/sympy/pull/28591) by [@jhaayushkumar](https://github.com/jhaayushkumar))


* matrices
  * Fixed `KroneckerProduct._eval_determinant` returning `nan` instead of `1` when a factor has shape `(0, 0)`. ([#31929](https://github.com/sympy/sympy/pull/31929) by [@emrealtindag](https://github.com/emrealtindag))

  * Fixed `MatrixSet.is_empty` to return `True` for positive-dimension matrix sets over an empty element set. ([#31931](https://github.com/sympy/sympy/pull/31931) by [@emrealtindag](https://github.com/emrealtindag))

  * Fixed `inverse_LU` and `inverse_BLOCK` ignoring the `iszerofunc` parameter. ([#31911](https://github.com/sympy/sympy/pull/31911) by [@emrealtindag](https://github.com/emrealtindag))

  * Improved Jordan form computation by rationalizing each distinct floating-point value only once. ([#31511](https://github.com/sympy/sympy/pull/31511) by [@smichr](https://github.com/smichr))

  * Improved the performance of Laplace expansion for matrices containing zeros. ([#31559](https://github.com/sympy/sympy/pull/31559) by [@smichr](https://github.com/smichr))

  * Fixed `inv(method='DMNC')` so that cancellation is not performed. ([#31559](https://github.com/sympy/sympy/pull/31559) by [@smichr](https://github.com/smichr))

  - Fixed `ImmutableMatrix` and `ImmutableSparseMatrix` returning different hashes for equal matrices. ([#31321](https://github.com/sympy/sympy/pull/31321) by [@mohamedalkon98](https://github.com/mohamedalkon98))

  * Raised ``ValueError`` in ``Inverse`` when exponent is not -1. ([#31351](https://github.com/sympy/sympy/pull/31351) by [@ish1416](https://github.com/ish1416))

  * Implemented ``kind`` property for ``Trace`` and ``Permanent`` and ``is_commutative`` for ``Permanent``. ([#31339](https://github.com/sympy/sympy/pull/31339) by [@ish1416](https://github.com/ish1416))

  * Implemented algebraic evaluation methods (`_eval_trace`, `_eval_determinant`, `_eval_power`, `_eval_inverse`, `_eval_conjugate`, `_eval_adjoint`) for `DiagMatrix` and `DiagonalMatrix`. ([#31317](https://github.com/sympy/sympy/pull/31317) by [@vyassoham](https://github.com/vyassoham))

  * Registered `DiagMatrix` and `DiagonalMatrix` in matrix assumption predicates (`symmetric`, `upper_triangular`, `lower_triangular`, `integer_elements`, `real_elements`, `complex_elements`). ([#31317](https://github.com/sympy/sympy/pull/31317) by [@vyassoham](https://github.com/vyassoham))

  * Fixed dimension type handling in `DiagonalMatrix` and `DiagonalOf`, and `DiagMatrix.doit()` on empty vectors. ([#31317](https://github.com/sympy/sympy/pull/31317) by [@vyassoham](https://github.com/vyassoham))

  * Fixed `HadamardProduct.doit()` crash when combining symbolic-shape matrix expressions with explicit matrices. ([#31324](https://github.com/sympy/sympy/pull/31324) by [@ish1416](https://github.com/ish1416))

  * Fixes incorrect results from the diagonalization-based pseudoinverse for matrices with repeated eigenvalues. ([#31248](https://github.com/sympy/sympy/pull/31248) by [@jiyakaushik26](https://github.com/jiyakaushik26))

  * Fixed `PermutationMatrix._eval_power` to return unevaluated `MatPow` for non-integer and symbolic exponents instead of returning `Identity` or raising `TypeError`. ([#31311](https://github.com/sympy/sympy/pull/31311) by [@vyassoham](https://github.com/vyassoham))

  * Fixed `DiagMatrix.doit()` returning non-square zero vectors instead of square zero matrices for zero-matrix inputs. ([#31312](https://github.com/sympy/sympy/pull/31312) by [@ish1416](https://github.com/ish1416))

  * Fixed transpose evaluation for `HadamardPower` with matrix exponents. ([#31299](https://github.com/sympy/sympy/pull/31299) by [@dearPriyank](https://github.com/dearPriyank))

  * Implemented `_eval_power` for `KroneckerProduct` to distribute integer powers over square constituent factors. ([#31284](https://github.com/sympy/sympy/pull/31284) by [@vyassoham](https://github.com/vyassoham))

  * Add type checker support for comparing all MatrixBase subclasses for equality. ([#31238](https://github.com/sympy/sympy/pull/31238) by [@pallosp](https://github.com/pallosp))

  * Fixed `SparseMatrix.applyfunc` to apply the function to zero entries when `f(0) != 0`, matching `DenseMatrix.applyfunc`. ([#31226](https://github.com/sympy/sympy/pull/31226) by [@tharunikasriv](https://github.com/tharunikasriv))

  * Fixed determinant and inverse evaluation for 0x0 `ZeroMatrix` and `OneMatrix`. ([#31231](https://github.com/sympy/sympy/pull/31231) by [@ish1416](https://github.com/ish1416))

  * Fixed `SparseMatrix.solve_least_squares` to use the conjugate transpose (`self.H`) instead of `self.T` for complex matrices. ([#31221](https://github.com/sympy/sympy/pull/31221) by [@tharunikasriv](https://github.com/tharunikasriv))

  * Fixed `KroneckerProduct` canonicalization when arguments contain `ZeroMatrix` and added `is_ZeroMatrix` property. ([#31207](https://github.com/sympy/sympy/pull/31207) by [@vyassoham](https://github.com/vyassoham))

  * Fixed `block_collapse()` silently dropping `Inverse` on `BlockDiagMatrix` (returning `M` instead of `M**(-1)`) in `bc_inverse()`. ([#31182](https://github.com/sympy/sympy/pull/31182) by [@hardikkaurani](https://github.com/hardikkaurani))

  * Refined unitary matrix inverse to `Adjoint` and simplified unitary matrix products with adjoints. ([#31077](https://github.com/sympy/sympy/pull/31077) by [@ish1416](https://github.com/ish1416))

  * Fixed `QRsolve` and `A.inv(method='QR')` returning incorrect results for complex matrices by using `Q.H` instead of `Q.T`. ([#31097](https://github.com/sympy/sympy/pull/31097) by [@hardikkaurani](https://github.com/hardikkaurani))

  * Decoupled `MatrixExpr._eval_derivative` by defining independent derivative methods in `MatAdd` and `MatMul`. ([#31056](https://github.com/sympy/sympy/pull/31056) by [@ish1416](https://github.com/ish1416))

  * Fixed `Trace(MatrixUnit(...))` evaluating to 0 for diagonal matrix units larger than 1x1. ([#31010](https://github.com/sympy/sympy/pull/31010) by [@vyassoham](https://github.com/vyassoham))

  * Fixed `MatrixUnit.is_square` returning a SymPy boolean atom instead of a Python boolean. ([#31010](https://github.com/sympy/sympy/pull/31010) by [@vyassoham](https://github.com/vyassoham))

  * Fixed `trace()` crashing with `NonSquareMatrixError` on a `KroneckerProduct` of rectangular factors that has a square shape. ([#31011](https://github.com/sympy/sympy/pull/31011) by [@vyassoham](https://github.com/vyassoham))

  * Added scalar derivative for `Inverse` and safe dispatch in `Trace._eval_derivative`. ([#31004](https://github.com/sympy/sympy/pull/31004) by [@ish1416](https://github.com/ish1416))

  * Implemented `Conjugate(MatrixExpr)` for complex matrix conjugation, resolving #16498 and fixing regression #30900. ([#31021](https://github.com/sympy/sympy/pull/31021) by [@ish1416](https://github.com/ish1416))

  * Implemented complete symbolic formula for `MatrixSlice` supporting negative steps, out-of-bounds clipping, and negative index normalization. However, because symbolic expressions are allowed to handle generic cases, the expression can be complicated for matrix shape for generic matrices without sufficient assumptions. Users are encouraged to use assumptions (such as is_integer, is_positive, is_nonnegative) such that evaluation of shape, or MatrixElement can simplify better. ([#31006](https://github.com/sympy/sympy/pull/31006) by [@ish1416](https://github.com/ish1416))

  * Restricted `MatPow._eval_adjoint` and `MatPow._eval_conjugate` to non-negative integer exponents, avoiding invalid evaluation for non-integers on branch cuts and undefined powers of singular matrices. ([#30983](https://github.com/sympy/sympy/pull/30983) by [@ish1416](https://github.com/ish1416))

  * Fixed `MatrixSlice.shape` to use `ceiling` instead of `floor` for slices with step > 1. ([#30984](https://github.com/sympy/sympy/pull/30984) by [@ish1416](https://github.com/ish1416) and [@smichr](https://github.com/smichr))

  * Fixed an issue where differentiating a `Transpose` expression with respect to a scalar or matrix element dropped the transpose operation. ([#30966](https://github.com/sympy/sympy/pull/30966) by [@ish1416](https://github.com/ish1416))

  * Annotate `MatrixBase.LUsolve` and declare `MatrixBase.__iter__` for type checkers. ([#30947](https://github.com/sympy/sympy/pull/30947) by [@hunterhogan](https://github.com/hunterhogan))

  * charpoly() no longer supplies the lambda generator; use charpoly('lamda') ([#30741](https://github.com/sympy/sympy/pull/30741) by [@smichr](https://github.com/smichr))

  * Use direct full-rank pseudoinverse formula for row and column vectors in `_pinv_rank_decomposition`, avoiding artificial division-by-zero singularities in symbolic row vectors. ([#30780](https://github.com/sympy/sympy/pull/30780) by [@knowprasad](https://github.com/knowprasad))

  * Fixed `combine_kronecker`, which produced mathematically wrong results for sums of Kronecker products by merging every factor at once; sums are now combined only when the factors coincide in all slots except at most one, and scalar multiples of Kronecker products are merged as well. ([#30273](https://github.com/sympy/sympy/pull/30273) by [@Upabjojr](https://github.com/Upabjojr))

  * Implemented extraction of a scalar factor from MatMul powers, similar to Mul. ([#29774](https://github.com/sympy/sympy/pull/29774) by [@akhmerov](https://github.com/akhmerov))

  * Fixed inverse_GE for noncommutative elements. ([#28294](https://github.com/sympy/sympy/pull/28294) by [@CerebralPaulZ](https://github.com/CerebralPaulZ))

  * Fix how QR decomposition handles rank of matrix with symbols. ([#29040](https://github.com/sympy/sympy/pull/29040) by [@bilichboris](https://github.com/bilichboris))

  * A bug in eigenvals was fixed where it might sometimes compute equivalent but non-identical expressions for a repeated eigenvalue in matrices with block structure. The bug could lead to incorrect results from eigenvects and jordan_form because although the expressions returned are correct eigenvalue expressions the multiplicity was not reognised. ([#28805](https://github.com/sympy/sympy/pull/28805) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Removed the unnecessary and expensive _verify_invertible check from LU inversion, improving performance for large symbolic matrices. ([#28750](https://github.com/sympy/sympy/pull/28750) by [@Prajwal712](https://github.com/Prajwal712))

  * Improve Performance of jordan_form(Rational Matrix). ([#28195](https://github.com/sympy/sympy/pull/28195) by [@vprayag2005](https://github.com/vprayag2005))

  * Optimize eigenvals() for CRootOf eigenvalues. ([#28432](https://github.com/sympy/sympy/pull/28432) by [@vprayag2005](https://github.com/vprayag2005))


* ntheory
  * Compute the stage-one exponent in elliptic curve factorization
    using exact integer arithmetic. ([#31626](https://github.com/sympy/sympy/pull/31626) by [@smichr](https://github.com/smichr))

  * Fixed a recursion error when computing long Egyptian fraction expansions with the Golomb algorithm. ([#31675](https://github.com/sympy/sympy/pull/31675) by [@raman118](https://github.com/raman118))

  * Fixed `symmetric_residue` returning values outside half the modulus for inputs not already reduced mod m. ([#31621](https://github.com/sympy/sympy/pull/31621) by [@A2wkiller](https://github.com/A2wkiller))

  * Fixed `primefactors` returning composite cofactors smaller than the largest returned factor when `limit` stops factorization early. ([#31576](https://github.com/sympy/sympy/pull/31576) by [@SHANNWD](https://github.com/SHANNWD) and [@smichr](https://github.com/smichr))

  * Fixed `pollard_pm1` missing factors when a prime power exactly equals the smoothness bound (e.g. `B=243 = 3**5`). ([#31616](https://github.com/sympy/sympy/pull/31616) by [@A2wkiller](https://github.com/A2wkiller) and [@smichr](https://github.com/smichr))

  * `perfect_power` now ignores candidate exponents less than 2 for rational numbers. ([#31534](https://github.com/sympy/sympy/pull/31534) by [@0xeriiic](https://github.com/0xeriiic))

  * `quadratic_congruence` and `polynomial_congruence` now return sorted solutions when the leading coefficient vanishes modulo `n`. ([#31539](https://github.com/sympy/sympy/pull/31539) by [@0xeriiic](https://github.com/0xeriiic) and [@smichr](https://github.com/smichr))

  * Fixed `multiplicity(1/q, n)` ignoring the numerator of `n`. ([#31532](https://github.com/sympy/sympy/pull/31532) by [@0xeriiic](https://github.com/0xeriiic))

  * continued_fraction_convergents now supports generalized continued fractions. ([#31416](https://github.com/sympy/sympy/pull/31416) by [@clsn](https://github.com/clsn))

  * Fixed `is_fermat_pseudoprime(n, 1)` and `is_euler_jacobi_pseudoprime(n, 1)` to return `False` for `n = 1` and raise `ValueError` for `n < 1`. ([#31379](https://github.com/sympy/sympy/pull/31379) by [@sumitkhond111-del](https://github.com/sumitkhond111-del))

  * Fixed `crt()` silently returning an incorrect residue and modulus (`prod(m)` instead of `lcm(m)`) for non-coprime moduli when `gf_crt()` happened to satisfy all input congruences. ([#31181](https://github.com/sympy/sympy/pull/31181) by [@hardikkaurani](https://github.com/hardikkaurani) and [@smichr](https://github.com/smichr))

  * Some function in the ntheory module were made thread-safe. These functions are indirectly used by other top-level sympy functions such as factorial so this change prevents e.g. factorial from returning incorrect results when used under high contention multithreading. ([#28769](https://github.com/sympy/sympy/pull/28769) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed logic in _lucas_extrastrong_params to prevent implicit None return. ([#28831](https://github.com/sympy/sympy/pull/28831) by [@tiennguyen2310](https://github.com/tiennguyen2310))

  * Added type annotations to functions in generate module. ([#28813](https://github.com/sympy/sympy/pull/28813) by [@isrqh](https://github.com/isrqh))

  * Added type annotations to `digits`, `count_digits`, and `is_palindromic` functions. ([#28807](https://github.com/sympy/sympy/pull/28807) by [@isrqh](https://github.com/isrqh))

  * We fixed an issue where `factorint` could fail when the `limit` option was specified. ([#28624](https://github.com/sympy/sympy/pull/28624) by [@haru-44](https://github.com/haru-44))

  * Fixed [EllipticCurvePoint.__neg__](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/ntheory/elliptic_curve.py:353:4-356:114) to return canonical infinity point `(0, 1, 0)` instead of `(0, -1, 0)`. ([#28567](https://github.com/sympy/sympy/pull/28567) by [@jhaayushkumar](https://github.com/jhaayushkumar))

* parsing
  * Updated the Lark LaTeX parser so that `x!!` and `x! !` parse to `factorial2(x)` instead of nested factorials. ([#30550](https://github.com/sympy/sympy/pull/30550) by [@Sunt-ing](https://github.com/Sunt-ing))

  - The Lark-based LaTeX parser now parses expressions with `\leqq` and `\geqq`. ([#31100](https://github.com/sympy/sympy/pull/31100) by [@wermos](https://github.com/wermos))

  * With `evaluate=False`, sympification now represents fractions as `Rational` objects when possible, and otherwise preserves their unevaluated form and appearance. ([#30800](https://github.com/sympy/sympy/pull/30800) by [@smichr](https://github.com/smichr))

  * Remove math and numpy imports from autolev parser output. ([#30797](https://github.com/sympy/sympy/pull/30797) by [@VaishnaviMishra9](https://github.com/VaishnaviMishra9))

  * The Lark LaTeX parser now supports `\operatorname`, chained relations, `x \in \mathbb{R}`, higher order derivatives in Leibniz notation, implicit products after groups, roots, absolute values and factorials, subscripts with several characters and all the Greek letters. `\pi` and `\mathrm{e}` are parsed as the constants. ([#30571](https://github.com/sympy/sympy/pull/30571) by [@Upabjojr](https://github.com/Upabjojr))

  * Changed the reading of function arguments in the Lark LaTeX parser: a function command followed by several factors, like `\ln xy`, now returns two readings, the function of all the factors and the function of the first one alone, and an argument in parentheses ends at the closing parenthesis, so `\sin(x) y` is `sin(x)*y`. ([#30571](https://github.com/sympy/sympy/pull/30571) by [@Upabjojr](https://github.com/Upabjojr))

  * Added `parse_latex_lark_all`, returning the list of the readings of an ambiguous input, and the `locals` argument of `parse_latex_lark` and `parse_latex_lark_all` to choose how constants and functions are read. ([#30571](https://github.com/sympy/sympy/pull/30571) by [@Upabjojr](https://github.com/Upabjojr))

  * The Lark LaTeX parser raises `LaTeXParsingError` for every input it does not understand, instead of a Lark exception. Delimited expressions like roots and absolute values can be factors of a function argument, so `\sin 2\sqrt{x}` is `sin(2*sqrt(x))`, and a power after a bare argument belongs to the argument, so `\sin x^2` is `sin(x**2)`. ([#30571](https://github.com/sympy/sympy/pull/30571) by [@Upabjojr](https://github.com/Upabjojr))

  * Added support for ast.Sub and ast.Pow nodes when EvaluateFalseTransformer visits ast.USub. ([#30296](https://github.com/sympy/sympy/pull/30296) by [@SimonAllais](https://github.com/SimonAllais))

  * Implemented a new lark-based SMT-LIB parser. ([#29928](https://github.com/sympy/sympy/pull/29928) by [@asmeurer](https://github.com/asmeurer) and [@SujalKumar06](https://github.com/SujalKumar06))

  * Fixed a bug in the lark LaTeX parser where implicit multiplication
    after a superscript expression raised an UnexpectedCharacters error. ([#29712](https://github.com/sympy/sympy/pull/29712) by [@K1ngHungry](https://github.com/K1ngHungry))

  * Fixed a bug in the LaTeX lark parser where ``\left`` was incorrectly
    tokenized as LTE due to ``\le`` being a prefix of ``\left``. ([#29489](https://github.com/sympy/sympy/pull/29489) by [@suraj5030](https://github.com/suraj5030) and [@wermos](https://github.com/wermos))

  * Fixed a bug in the Lark LaTeX parser where `\negthinspace`, `\negmedspace`, and `\negthickspace` spacing tokens were incorrectly parsed as the NOT_EQUAL relation (`\ne`/`\neq`) due to greedy prefix matching. ([#29479](https://github.com/sympy/sympy/pull/29479) by [@IronwallxR5](https://github.com/IronwallxR5))

  * Added support for `circ` in Lark LaTeX parsing. ([#29283](https://github.com/sympy/sympy/pull/29283) by [@saikiranp-24](https://github.com/saikiranp-24))

  * The parse_latex function now raises a more informative error message when it encounters the unsupported LaTeX cases environment. ([#28257](https://github.com/sympy/sympy/pull/28257) by [@kaxuya](https://github.com/kaxuya))

  - Fixed an issue that `parse_expr` with `evaluate=False` gives syntax error for keyword argument being duplicated. For example: `parse_expr("1 < sin(x) < 2", evaluate=False)`. ([#28197](https://github.com/sympy/sympy/pull/28197) by [@sylee957](https://github.com/sylee957))

  * Allowed the mathematica parser to accept general Unicode variable names ([#28155](https://github.com/sympy/sympy/pull/28155) by [@moble](https://github.com/moble) and [@octomaanav](https://github.com/octomaanav))

  * Added the function `mathematica.named_characters_to_unicode` to convert Mathematica's
    named characters into Unicode equivalents, when possible. ([#28155](https://github.com/sympy/sympy/pull/28155) by [@moble](https://github.com/moble) and [@octomaanav](https://github.com/octomaanav))

  * `mathematica.parse_mathematica` now automatically converts named characters before
    trying to parse. ([#28155](https://github.com/sympy/sympy/pull/28155) by [@moble](https://github.com/moble) and [@octomaanav](https://github.com/octomaanav))

  * Improved error reporting on mismatched closing parentheses in `implicit_multiplication_assumption`. ([#29167](https://github.com/sympy/sympy/pull/29167) by [@steven-wolfman](https://github.com/steven-wolfman))

  * Fixed a bug where an extra `1` was included in unevaluated fractions. ([#28967](https://github.com/sympy/sympy/pull/28967) by [@SujalKumar06](https://github.com/SujalKumar06))

  * Fixed `parse_latex_lark` so it accepts square-bracket and literal-curly grouped factors in multiplication (for example, `[x+y]z` and `\{x+y\}z`), matching `parse_latex` behavior. ([#28965](https://github.com/sympy/sympy/pull/28965) by [@vedant3642](https://github.com/vedant3642))

  * Fixed `KeyError` when parsing Mathematica `Not` (`!`) operator in `parse_mathematica`. ([#28492](https://github.com/sympy/sympy/pull/28492) by [@utam-1](https://github.com/utam-1))

  * Added proper conversion for postfix factorial (`x!`) to map to SymPy’s `factorial(x)`. ([#28492](https://github.com/sympy/sympy/pull/28492) by [@utam-1](https://github.com/utam-1))

  * Fixed a bug encountered in function `parse_expr` when parsing the Xor operator `^` with `evaluation=False`. ([#27966](https://github.com/sympy/sympy/pull/27966) by [@pasqo](https://github.com/pasqo))


* physics.biomechanics
  * Fixes a bunch of small documentation errors in "Introduction to Biomechanical Modeling" ([#30504](https://github.com/sympy/sympy/pull/30504) by [@chr0nikler](https://github.com/chr0nikler))

  * Fixed incorrect rigid tendon dynamics equation when assuming $\alpha_{opt} = 0$ ([#30465](https://github.com/sympy/sympy/pull/30465) by [@chr0nikler](https://github.com/chr0nikler))

* physics.continuum_mechanics
  * `Beam.max_shear_force()` and `Beam.max_bmoment()` are much faster: extrema are found from polynomial spans instead of restricted `Piecewise` expressions and one-sided limits. ([#31580](https://github.com/sympy/sympy/pull/31580) by [@A2wkiller](https://github.com/A2wkiller) and [@smichr](https://github.com/smichr))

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

  * Fixed incorrect handling of reversed loads (when start > end) in `Beam.apply_load`. Now such loads are correctly applied with appropriate load distribution. ([#28185](https://github.com/sympy/sympy/pull/28185) by [@jatingaur18](https://github.com/jatingaur18))


* physics.control
  * Improved robustness of Bode magnitude's numerical data generation ([#29550](https://github.com/sympy/sympy/pull/29550) by [@Davide-sd](https://github.com/Davide-sd))

  * Fixed a bug with `Series.doit()` in state space objects. ([#28336](https://github.com/sympy/sympy/pull/28336) by [@leomanga](https://github.com/leomanga))

  * Added a new class for discrete time transfer functions. ([#28318](https://github.com/sympy/sympy/pull/28318) by [@leomanga](https://github.com/leomanga))

  * Added a general method for creating both discrete-time and continuous-time transfer functions ([#28318](https://github.com/sympy/sympy/pull/28318) by [@leomanga](https://github.com/leomanga))

  * Added observable, controllable decompositions and the `apply_similarity_transform` function to the `StateSpace` class. ([#27986](https://github.com/sympy/sympy/pull/27986) by [@leomanga](https://github.com/leomanga))

  * (Fixed a bug) Fixed the way to compute the observable subspace. ([#27986](https://github.com/sympy/sympy/pull/27986) by [@leomanga](https://github.com/leomanga))

  * Changed the output of the methods `is_observable()` and `is_controllable()` to return `None` in symbolic cases, instead of returning `True`, which was not generally correct. ([#27986](https://github.com/sympy/sympy/pull/27986) by [@leomanga](https://github.com/leomanga))

  * Added the `RouthHurwitz` class to compute the Routh-Hurwitz table. ([#27717](https://github.com/sympy/sympy/pull/27717) by [@leomanga](https://github.com/leomanga))

  * Introduced a function to derive inequalities on symbolic coefficients for analyzing asymptotic stability in `physics.control.TransferFunction` and `physics.control.StateSpace` objects. ([#27717](https://github.com/sympy/sympy/pull/27717) by [@leomanga](https://github.com/leomanga))

  * Introduced a function to retrieve a `physics.control.TransferFunction` in its standard form. ([#27717](https://github.com/sympy/sympy/pull/27717) by [@leomanga](https://github.com/leomanga))

  * fixed an issue in incorrect conversion of transfer function to statespace. ([#27651](https://github.com/sympy/sympy/pull/27651) by [@RaMathuZen](https://github.com/RaMathuZen))

  * Extend `get_asymptotic_stability_conditions` to discrete systems. ([#28429](https://github.com/sympy/sympy/pull/28429) by [@leomanga](https://github.com/leomanga))

  * Added a new class for discrete time state spaces. ([#28326](https://github.com/sympy/sympy/pull/28326) by [@leomanga](https://github.com/leomanga))

  * Added a general method for creating both discrete-time and continuous-time state spaces. ([#28326](https://github.com/sympy/sympy/pull/28326) by [@leomanga](https://github.com/leomanga))


* physics.hydrogen
  * Added the spherical harmonic function Y_lm() to sympy.physics.hydrogen.py ([#28188](https://github.com/sympy/sympy/pull/28188) by [@weisscharlesj](https://github.com/weisscharlesj))

* physics.mechanics
  * Fixed incorrect reference frame handling in ``Body.kinetic_energy()``. ([#31986](https://github.com/sympy/sympy/pull/31986) by [@Ridima28](https://github.com/Ridima28))

  * Added a an explanation why Ars of kane.py may be singular even if the velocity constraints are linearly independent. ([#30337](https://github.com/sympy/sympy/pull/30337) by [@Peter230655](https://github.com/Peter230655))

  * Improved the computational efficiency of forming the equations of motion in `LagrangesMethod`. ([#29830](https://github.com/sympy/sympy/pull/29830) by [@moorepants](https://github.com/moorepants))

  * Introduced a new `MethodBase` abstract base class (moved from private). ([#29815](https://github.com/sympy/sympy/pull/29815) by [@moorepants](https://github.com/moorepants))

  * Added common attributes to all subclasses of `MethodBase`:  frame, holonomic_constraints, nonholomic_constraints, velocity_constraints, acceleration_constraints, bodies, loads, constraints_jacobian ([#29815](https://github.com/sympy/sympy/pull/29815) by [@moorepants](https://github.com/moorepants))

  * Deprecated `forcelist` and `bodylist` attributes from `KanesMethod` and `LagrangesMethod`. ([#29815](https://github.com/sympy/sympy/pull/29815) by [@moorepants](https://github.com/moorepants))

  * Improved docstring attributes sections of all `Methods` classes. ([#29815](https://github.com/sympy/sympy/pull/29815) by [@moorepants](https://github.com/moorepants))

* physics.optics
  * Fixed expression growth during successive Gaussian beam transformations by using exact intermediate arithmetic. ([#31815](https://github.com/sympy/sympy/pull/31815) by [@smichr](https://github.com/smichr))

  * Added `RayTransferMatrix.apply_beam` with optional precision control, preserving exact results for exact inputs and automatically determining output precision for Float inputs. ([#31815](https://github.com/sympy/sympy/pull/31815) by [@smichr](https://github.com/smichr))

  * The ABCD matrix determinant is used to correctly propagated the refractive index through optical transformations. ([#31815](https://github.com/sympy/sympy/pull/31815) by [@smichr](https://github.com/smichr))

  * Fixed `TWave.__add__` dropping the medium refractive index `n`, which caused chained wave additions to fail. ([#31157](https://github.com/sympy/sympy/pull/31157) by [@hardikkaurani](https://github.com/hardikkaurani))

* physics.quantum
  * Fixed cyclic permutation and equality of traces when products simplify to non-Mul expressions. ([#31617](https://github.com/sympy/sympy/pull/31617) by [@smichr](https://github.com/smichr))

  * Fixed the str, pretty and LaTeX printing of a `TensorProduct` of a ket or bra with an operator or with a state of the other kind, which left out the tensor product symbol. ([#31189](https://github.com/sympy/sympy/pull/31189) by [@ishan-one8](https://github.com/ishan-one8))

  * BREAKING: Operations in physics.quantum that previously returned SciPy sparse matrices now return SciPy sparse arrays. ([#30204](https://github.com/sympy/sympy/pull/30204) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed a bug in the handling of kinds with tensor products that was causing problems with powers of tensor products. ([#28366](https://github.com/sympy/sympy/pull/28366) by [@ellisonbg](https://github.com/ellisonbg))

  * Simplify tensor product printing for bras and kets ([#28335](https://github.com/sympy/sympy/pull/28335) by [@ellisonbg](https://github.com/ellisonbg))

  * Documented previously omitted modules `pauli`, `boson`, `fermion` ([#28057](https://github.com/sympy/sympy/pull/28057) by [@akhmerov](https://github.com/akhmerov))

  * Defined `is_annihilation` attribute on `pauli.SigmaPlus` and `pauli.SigmaMinus`. ([#28063](https://github.com/sympy/sympy/pull/28063) by [@akhmerov](https://github.com/akhmerov))

* physics.units
  * Print prefixes using their names like `"kilo"` instead of `"Prefix('kilo', 'k', 3)"`. ([#29384](https://github.com/sympy/sympy/pull/29384) by [@joliss](https://github.com/joliss))

  * Fixed incorrect scale factors for multiplied and powered units like ft**2. ([#27821](https://github.com/sympy/sympy/pull/27821) by [@t-sibiraj](https://github.com/t-sibiraj))

* physics.vector
  * Dividing Dyadic by an integer no longer casts that integer to float. ([#29532](https://github.com/sympy/sympy/pull/29532) by [@jesseli2002](https://github.com/jesseli2002))

  * Fixed a bug with vector dyadic printing incorrectly when fractions were involved. ([#28736](https://github.com/sympy/sympy/pull/28736) by [@wonsik99](https://github.com/wonsik99))

* physics.wigner
  * Improve the speed of Clebsch-Gordan coefficients and Wigner symbols. ([#27974](https://github.com/sympy/sympy/pull/27974) by [@0382](https://github.com/0382))

* plotting
  * Fixed `PygletPlot.__iter__` raising `AttributeError` on Python 3. ([#29886](https://github.com/sympy/sympy/pull/29886) by [@eendebakpt](https://github.com/eendebakpt))

  * Refactored adaptive sampling logic into a reusable generic function. ([#29061](https://github.com/sympy/sympy/pull/29061) by [@akshaytheflash](https://github.com/akshaytheflash))

  * Fixed `NaN` handling in adaptive sampling to robustly handle discontinuities. ([#29061](https://github.com/sympy/sympy/pull/29061) by [@akshaytheflash](https://github.com/akshaytheflash))

  * Enabled adaptive sampling for 3D parametric lines. ([#29061](https://github.com/sympy/sympy/pull/29061) by [@akshaytheflash](https://github.com/akshaytheflash))

  * Added `Plot` return type annotation to `plot` functions. ([#28733](https://github.com/sympy/sympy/pull/28733) by [@joliss](https://github.com/joliss))

* polys
  * Fixed incorrect results in `symmetrize()` when input generators collide with the formal symmetric symbols. Replacements now use `xreplace()` to avoid modifying expressions introduced by earlier substitutions. ([#31695](https://github.com/sympy/sympy/pull/31695) by [@Davda-James](https://github.com/Davda-James) and [@smichr](https://github.com/smichr))

  * Fixed `sqf_list()` raising `AssertionError` for polynomials that are zero modulo a prime `p`. ([#31946](https://github.com/sympy/sympy/pull/31946) by [@naina-sriv](https://github.com/naina-sriv))

  * `interpolate()` no longer raises a `ValueError` when evaluating at a Float equal to an interpolation node. ([#31700](https://github.com/sympy/sympy/pull/31700) by [@Davda-James](https://github.com/Davda-James) and [@smichr](https://github.com/smichr))

  * `interpolatingpoly` raises a ValueError if any difference in X values is zero ([#31700](https://github.com/sympy/sympy/pull/31700) by [@Davda-James](https://github.com/Davda-James) and [@smichr](https://github.com/smichr))

  * Use exact integer arithmetic for,
    polynomial lifting bounds, series inversion iteration counts
    and inverse totient bounds. ([#31626](https://github.com/sympy/sympy/pull/31626) by [@smichr](https://github.com/smichr))

  * removed ZZ.log ([#31626](https://github.com/sympy/sympy/pull/31626) by [@smichr](https://github.com/smichr))

  * `minimal_polynomial` now supports `sec`, `csc` and `cot` at rational multiples of `pi`. ([#31647](https://github.com/sympy/sympy/pull/31647) by [@raman118](https://github.com/raman118))

  * Added type hints to `DomainMatrix.from_list_sympy`, `from_dict_sympy`, `from_Matrix`, `rref` and `rank`. ([#31346](https://github.com/sympy/sympy/pull/31346) by [@hunterhogan](https://github.com/hunterhogan))

  * Smith normal decomposition now consistently uses elements of the declared domain when constructing intermediate matrices. ([#31636](https://github.com/sympy/sympy/pull/31636) by [@smichr](https://github.com/smichr))

  * Fixed `roots` applying `filter` and `predicate` to temporary Dummy-substituted roots of binomials instead of the restored roots. ([#31622](https://github.com/sympy/sympy/pull/31622) by [@A2wkiller](https://github.com/A2wkiller) and [@smichr](https://github.com/smichr))

  * Fixed `roots(..., multiple=True)` raising `AttributeError` for binomials whose constant term is a power of a sum. ([#31604](https://github.com/sympy/sympy/pull/31604) by [@hunterhogan](https://github.com/hunterhogan))

  * `minimal_polynomial` now handles unevaluated conjugates of `AlgebraicNumber` expressions, fixing conjugation in certain algebraic fields. ([#31504](https://github.com/sympy/sympy/pull/31504) by [@smichr](https://github.com/smichr))

  * `AlgebraicNumber` now evaluates complex conjugation directly. ([#31504](https://github.com/sympy/sympy/pull/31504) by [@smichr](https://github.com/smichr))

  * Fixed dense polynomial arithmetic, square-free tests, discriminants, resultants, and finite-field factor sorting. ([#31295](https://github.com/sympy/sympy/pull/31295) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed a prime decomposition hang and several domain conversion and arithmetic bugs. ([#31295](https://github.com/sympy/sympy/pull/31295) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed sparse matrix zero handling, denominator cancellation, mixed-format LU solves, and polynomial Smith normal forms. ([#31295](https://github.com/sympy/sympy/pull/31295) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Added direct division-free discriminant formulas for degrees 1 to 4 in `dup_discriminant` and `dmp_discriminant`, speeding up `Poly.discriminant()` over exact composite and multivariate domains. ([#31565](https://github.com/sympy/sympy/pull/31565) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@xiex16070-jpg](https://github.com/xiex16070-jpg))

  * `linear_congruence` now generates solutions in ascending order. ([#31539](https://github.com/sympy/sympy/pull/31539) by [@0xeriiic](https://github.com/0xeriiic) and [@smichr](https://github.com/smichr))

  * Fixed incorrect results in ``RootSum`` caused by internal symbols clashing with user-defined symbols. ([#31500](https://github.com/sympy/sympy/pull/31500) by [@1915rising](https://github.com/1915rising) and [@smichr](https://github.com/smichr))

  * Fixed: an empty extension list now raises an OptionError instead of crashing ([#31472](https://github.com/sympy/sympy/pull/31472) by [@TravisSaper](https://github.com/TravisSaper))

  * `polys.ring_series.rs_LambertW` now takes 1 fewer `rs_mul`. This makes it between 9% and 17% faster, depending on the ring being operated over. ([#31471](https://github.com/sympy/sympy/pull/31471) by [@DroneBetter](https://github.com/DroneBetter))

  * Fixed: `itermonomials` with no variables with `min_degree >= 1` used to return 1 but now it returns nothing ([#31444](https://github.com/sympy/sympy/pull/31444) by [@TravisSaper](https://github.com/TravisSaper))

  * Fixed: Orthogonal polynomials now raise `ValueError` for non-integer degrees instead of silently truncating them ([#31445](https://github.com/sympy/sympy/pull/31445) by [@TravisSaper](https://github.com/TravisSaper))

  * Fixed: Dividing a `DMP` by a number with `/` multiplied instead of divided ([#31432](https://github.com/sympy/sympy/pull/31432) by [@TravisSaper](https://github.com/TravisSaper))

  * Fixed `minpoly` returning a reducible polynomial for products such as `2*(-1)**Rational(1, 3)`. ([#31407](https://github.com/sympy/sympy/pull/31407) by [@Zihao-Qi](https://github.com/Zihao-Qi))

  * Fixed `RecursionError` in `horner` when generators are passed via the `gens` keyword argument. ([#31335](https://github.com/sympy/sympy/pull/31335) by [@hardikkaurani](https://github.com/hardikkaurani))

  * `overload` annotations on `construct_domain` allow accurate static type checking on the returned `tuple`. ([#31168](https://github.com/sympy/sympy/pull/31168) by [@hunterhogan](https://github.com/hunterhogan))

  * Add type annotations to DomainMatrix, DDM, SDM, DFM, and DomainScalar ([#31138](https://github.com/sympy/sympy/pull/31138) by [@hunterhogan](https://github.com/hunterhogan))

  * modified factor sorting in `factor_list` and `sqf_list` to accommodate factors non-numeric exponents. ([#31197](https://github.com/sympy/sympy/pull/31197) by [@smichr](https://github.com/smichr))

  * domains `frac_field` and `poly_ring` are made explicit when necessary to allow copy-paste of string ([#30805](https://github.com/sympy/sympy/pull/30805) by [@smichr](https://github.com/smichr))

  * evaluating a PurePoly at one of its roots, expressed as RootOf, yields 0 ([#30807](https://github.com/sympy/sympy/pull/30807) by [@smichr](https://github.com/smichr))

  * AlgebraicField.discriminant is fixed for some cases. Previously it raised an exception for some fields or in some cases might return a wrong result. ([#30726](https://github.com/sympy/sympy/pull/30726) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * `construct_domain([S.Infinity], composite=True)` now returns `(EX, [EX(oo)])`. ([#30765](https://github.com/sympy/sympy/pull/30765) by [@11350613](https://github.com/11350613))

  * Fixed infinite recursion in `FracField.from_expr()` when using EXRAW domains with plain integer arguments. ([#30803](https://github.com/sympy/sympy/pull/30803) by [@cklb](https://github.com/cklb) and [@zzy-git](https://github.com/zzy-git))

  * PurePoly shows and stores canonical generators for a given input ([#30741](https://github.com/sympy/sympy/pull/30741) by [@smichr](https://github.com/smichr))

  * PurePoly(x) != Poly(x) ([#30741](https://github.com/sympy/sympy/pull/30741) by [@smichr](https://github.com/smichr))

  * PurePoly instance with different domains now compare as unequal ([#30741](https://github.com/sympy/sympy/pull/30741) by [@smichr](https://github.com/smichr))

  * Fixed `swinnerton_dyer_poly`: the `x` argument is now actually sympified (previously discarded, causing `TypeError` for string inputs) and non-integer `n` raises a `ValueError` instead of `UnboundLocalError`. ([#30748](https://github.com/sympy/sympy/pull/30748) by [@hardik0903](https://github.com/hardik0903) and [@smichr](https://github.com/smichr))

  * `polys=True` now returns a `Poly` when `x` is given and a `PurePoly` otherwise (docstring corrected to match). ([#30748](https://github.com/sympy/sympy/pull/30748) by [@hardik0903](https://github.com/hardik0903) and [@smichr](https://github.com/smichr))

  * Fixed `rs_pow` precision calculation for fractional powers of series with non-zero valuation, ensuring terms below the requested precision are retained. ([#30711](https://github.com/sympy/sympy/pull/30711) by [@sonusharma6-dsa](https://github.com/sonusharma6-dsa))

  * Fixed `rs_pow` precision calculation for negative powers of series with non-zero valuation, ensuring terms below requested precision are retained. ([#30706](https://github.com/sympy/sympy/pull/30706) by [@sonusharma6-dsa](https://github.com/sonusharma6-dsa))

  * Fixed `rs_nth_root` precision handling when the leading power is
    factored out, so terms below the requested precision are no longer
    dropped. ([#30699](https://github.com/sympy/sympy/pull/30699) by [@sonusharma6-dsa](https://github.com/sonusharma6-dsa))

  * `lcm(0, 0)` now returns 0 instead of raising `ZeroDivisionError` with the pure-Python polynomial backend ([#30680](https://github.com/sympy/sympy/pull/30680) by [@Mrun25](https://github.com/Mrun25))

  * Poly.nth (via dmp_ground_nth) now strictly enforces the int requirement for N values ([#30673](https://github.com/sympy/sympy/pull/30673) by [@smichr](https://github.com/smichr))

  * Poly.nth no longer returns a result when any exponent in N is invalid. ([#30673](https://github.com/sympy/sympy/pull/30673) by [@smichr](https://github.com/smichr))

  * Fixed a crash (``TypeError: Invalid NaN comparison``) in ``subresultants_pg`` and ``modified_subresultants_pg`` for polynomials having a common factor. ([#30331](https://github.com/sympy/sympy/pull/30331) by [@morluto](https://github.com/morluto))

  * Added Zippel's GCD algorithm for sparse polynomials. ([#30227](https://github.com/sympy/sympy/pull/30227) by [@luca-berton1](https://github.com/luca-berton1))

  * Refactor the prs related methods in rings.py to work on dictionaries rather than on PolyElement objects ([#30237](https://github.com/sympy/sympy/pull/30237) by [@luca-berton1](https://github.com/luca-berton1))

  * When `n = 2`, `rs_nth_root` (which usually computes the inverse `n`th root then reciprocates) now multiplies the inverse by the original instead of reciprocating. ([#30288](https://github.com/sympy/sympy/pull/30288) by [@DroneBetter](https://github.com/DroneBetter))

  * refactor the heuristicgcd algorithm so that it works on the smp data structure, and not on PolyElement objects ([#30242](https://github.com/sympy/sympy/pull/30242) by [@luca-berton1](https://github.com/luca-berton1))

  * The PolyElement and sparse polynomial code was entirely refactored into a functional layer that the existing object oriented interface is now built on top of. ([#30049](https://github.com/sympy/sympy/pull/30049) by [@luca-berton1](https://github.com/luca-berton1))

  * Improve computational efficiency of zero terms in _lin_eq2dict and thus linear_eq_to_matrix. ([#29830](https://github.com/sympy/sympy/pull/29830) by [@moorepants](https://github.com/moorepants))

  * `rs_cosh_sinh(R(0), x, 5)` now returns `(1, 0)`. ([#30103](https://github.com/sympy/sympy/pull/30103) by [@11350613](https://github.com/11350613))

  * `rs_cos_sin(R(0), x, 5)` now returns `(1, 0)`. ([#30100](https://github.com/sympy/sympy/pull/30100) by [@11350613](https://github.com/11350613))

  * Implemented `conjugate` and `adjoint` for `DDM`, `SDM`, `DFM`, `DomainMatrix`. ([#30012](https://github.com/sympy/sympy/pull/30012) by [@ForeverHaibara](https://github.com/ForeverHaibara))

  * Implemented the CyclotomicField class. Calling `cyclotomic_field` on `ZZ` or `QQ` now returns a CyclotomicField. The order of the defining root of unity can now be accessed via the `zeta_order` property. ([#30011](https://github.com/sympy/sympy/pull/30011) by [@ForeverHaibara](https://github.com/ForeverHaibara))

  * Set the paramter `ss` to True by default for the constructor `cyclotomic_field, and removed the `gen` parameter. ([#30011](https://github.com/sympy/sympy/pull/30011) by [@ForeverHaibara](https://github.com/ForeverHaibara))

  * `construct_domain([S.Infinity])` now returns `(EX, [EX(oo)])`. ([#30015](https://github.com/sympy/sympy/pull/30015) by [@11350613](https://github.com/11350613))

  * Implemented `ground_eigenvals` and `ground_eigenvects` for `DomainMatrix` to compute the eigenvalues or eigenvectors over the matrix domain. ([#29984](https://github.com/sympy/sympy/pull/29984) by [@ForeverHaibara](https://github.com/ForeverHaibara))

  * Created new file zippel.py and moved functions used by Zippel's algorithm from modulargcd.py to zippel.py. Added new tests and docstrings to the functions that didn't have any. ([#29936](https://github.com/sympy/sympy/pull/29936) by [@luca-berton1](https://github.com/luca-berton1))

  * Added a `ConjugateDomain` and `Domain.conjugate` method for domains supporting complex conjugation. ([#29877](https://github.com/sympy/sympy/pull/29877) by [@ForeverHaibara](https://github.com/ForeverHaibara))

  * Fixed a bug in `GroebnerBasis.reduce` that cause 'AttributeError' when raw python integers were passed to the function. ([#29896](https://github.com/sympy/sympy/pull/29896) by [@Prajwal712](https://github.com/Prajwal712))

  * `invariant_factors(DomainMatrix.zeros((1, 1), QQ.algebraic_field(sqrt(2)))) == (QQ.algebraic_field(sqrt(2)).zero,)` now returns `True`. ([#29859](https://github.com/sympy/sympy/pull/29859) by [@11350613](https://github.com/11350613))

  * `nonlinsolve([2 * s * c - 2 * sqrt(3) * c**2 + sqrt(3) * s - 3 * c, s**2 + c**2 - 1], [s, c])` now returns `{(-1/2, -sqrt(3)/2), (1/2, -sqrt(3)/2), (-sqrt(3)/2, -1/2), (sqrt(3)/2, 1/2)}`. ([#29780](https://github.com/sympy/sympy/pull/29780) by [@11350613](https://github.com/11350613))

  * Fixed bug in `dmp_mul_ground` that caused production of noncanonical zero when
     the multiplier is zero in a FF. ([#29719](https://github.com/sympy/sympy/pull/29719) by [@aasim-maverick](https://github.com/aasim-maverick))

  * Fixed a crash in `ideal.contains()` when the ideal generators included zero. ([#29587](https://github.com/sympy/sympy/pull/29587) by [@megapteranovaeangliae](https://github.com/megapteranovaeangliae))

  * A bug in PuiseuxPoly was fixed. Previously some operations might fail with an exception. ([#29370](https://github.com/sympy/sympy/pull/29370) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fix type annotations for python-flint 0.8.0 ([#29127](https://github.com/sympy/sympy/pull/29127) by [@oscarbenjamin](https://github.com/oscarbenjamin))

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

  * degree() function only allows gen to be an int if f is a Poly or is a polynomial expression expressed in a single Atom. ([#29098](https://github.com/sympy/sympy/pull/29098) by [@mdumr4](https://github.com/mdumr4))

  * Correctly annotate optional gmpy/flint imports to fix a mypy type‑checking error (no runtime changes; tests and mypy pass). ([#28887](https://github.com/sympy/sympy/pull/28887) by [@vedantdusane](https://github.com/vedantdusane))

  * The `all_roots` function was made faster for polynomials with algebraic coefficients. ([#28645](https://github.com/sympy/sympy/pull/28645) by [@vprayag2005](https://github.com/vprayag2005))

  * Address some mypy errors on some imports in polys folder. ([#28877](https://github.com/sympy/sympy/pull/28877) by [@ctrl-Alex-Sun](https://github.com/ctrl-Alex-Sun))

  * RootOf now uses an internal dummy symbol so that all instances will display using the symbol "x". This fixes some bugs where code involving RootOf would get confused if mixed with the symbol that was used to create the RootOf. ([#28683](https://github.com/sympy/sympy/pull/28683) by [@vprayag2005](https://github.com/vprayag2005))

  * The nroots function no longer messes with mpmath's global context precision. ([#28764](https://github.com/sympy/sympy/pull/28764) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Some internal polys code now uses `dup_exquo_ground` or `dmp_exquo_ground` instead of `dup_quo_ground` or `dmp_quo_ground` meaning that it checks for errors if a division is inexaxct. ([#28399](https://github.com/sympy/sympy/pull/28399) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * New method for computing schur conditions is added in `Poly`. ([#28429](https://github.com/sympy/sympy/pull/28429) by [@leomanga](https://github.com/leomanga))

  * Computing roots of a polynomial over ZZ_I or QQ_I with real_roots or all_roots now handles the special case of purely real or purely imaginary coefficients more efficiently. ([#28491](https://github.com/sympy/sympy/pull/28491) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Scalar multiplication for sparse matrices (`SDM`) now correctly computes results involving infinities. Expressions like `0 * oo`, which previously resulted in `0`, now correctly evaluate to `nan`. ([#28454](https://github.com/sympy/sympy/pull/28454) by [@ghost](https://github.com/ghost))

  * Elementwise multiplication for sparce matrices (`SDM`) had bugs which were fixed.. ([#28454](https://github.com/sympy/sympy/pull/28454) by [@ghost](https://github.com/ghost))

  * Scalar multiplication of 0 with domainmatrix now correctly computes results involving infinities. ([#28454](https://github.com/sympy/sympy/pull/28454) by [@ghost](https://github.com/ghost))


* printing
  * Fixed invalid LaTeX output when raising a primed symbol to a power. ([#31688](https://github.com/sympy/sympy/pull/31688) by [@raman118](https://github.com/raman118))

  * `smtlib_code` type inference for symbol-to-symbol equality chains is now order-independent, so generated declarations no longer mix incompatible sorts (e.g. `Real` with `Bool`) that strict SMT solvers reject. ([#31495](https://github.com/sympy/sympy/pull/31495) by [@A2wkiller](https://github.com/A2wkiller) and [@smichr](https://github.com/smichr))

  * Fixed Rust code generation for arithmetic involving floor and ceiling by correctly printing floating-point literals. ([#31375](https://github.com/sympy/sympy/pull/31375) by [@smichr](https://github.com/smichr))

  * Fixed a typo in `sympy.printing.cxx.reserved['C++98']` so `catch` is treated as a reserved word in C++ code printers. ([#31332](https://github.com/sympy/sympy/pull/31332) by [@Ojasva03](https://github.com/Ojasva03))

  * Treat JavaScript keywords as reserved words in `jscode` / `JavascriptCodePrinter`. ([#31331](https://github.com/sympy/sympy/pull/31331) by [@Ojasva03](https://github.com/Ojasva03))

  * negated UnevaluatedExpr containing Add is now show with surrounding parentheses. ([#31290](https://github.com/sympy/sympy/pull/31290) by [@smichr](https://github.com/smichr))

  * Supported multivariable and mixed derivatives in `maple_code`. ([#31308](https://github.com/sympy/sympy/pull/31308) by [@Ojasva03](https://github.com/Ojasva03))

  * Negative products are now parenthesized correctly in LaTeX printing, e.g. `latex(Mod(-x, y))` no longer prints the same as `latex(-Mod(x, y))`. ([#30932](https://github.com/sympy/sympy/pull/30932) by [@Viranshul-P](https://github.com/Viranshul-P))

  * Fixed duplicate minus signs in LaTeX output for polynomials with negative rational constant terms. ([#31223](https://github.com/sympy/sympy/pull/31223) by [@raman118](https://github.com/raman118))

  * Fixed the pretty printer dropping the plus sign before a matrix term with a sum as coefficient, e.g. `(1 - x)*A + (1 - y)*B`. ([#31187](https://github.com/sympy/sympy/pull/31187) by [@ishan-one8](https://github.com/ishan-one8) and [@smichr](https://github.com/smichr))

  * Fixed Rust code printing for `Max` and `Min` to use `.max()` / `.min()` method calls. ([#31026](https://github.com/sympy/sympy/pull/31026) by [@Roshanraj2580](https://github.com/Roshanraj2580) and [@smichr](https://github.com/smichr))

  * Corrected presentation MathML for higher-order derivatives so denominator powers apply to differentiation variables instead of differential symbols. ([#31175](https://github.com/sympy/sympy/pull/31175) by [@Ojasva03](https://github.com/Ojasva03))

  * Fixed the pretty printer printing a nested `Complement` without parentheses. ([#31188](https://github.com/sympy/sympy/pull/31188) by [@ishan-one8](https://github.com/ishan-one8) and [@smichr](https://github.com/smichr))

  * Fixed missing parentheses around negated and subtracted sums in presentation MathML output. ([#31167](https://github.com/sympy/sympy/pull/31167) by [@Ojasva03](https://github.com/Ojasva03))

  * Fix Boolean `Not` printing in `SymPyPrinter` to generate valid Python code and avoid errors in `lambdify` with the `sympy` module. ([#31203](https://github.com/sympy/sympy/pull/31203) by [@ThatKJ](https://github.com/ThatKJ))

  * Support printing `nan` as `NaN` in JavaScript code generation. ([#31195](https://github.com/sympy/sympy/pull/31195) by [@ThatKJ](https://github.com/ThatKJ))

  * Fixed malformed presentation MathML XML for strict less-than comparisons. ([#31191](https://github.com/sympy/sympy/pull/31191) by [@Ojasva03](https://github.com/Ojasva03))

  * Fixed invalid generated Python for symbols named `async` or `await`. ([#31171](https://github.com/sympy/sympy/pull/31171) by [@Ojasva03](https://github.com/Ojasva03))

  * Fixed JavaScript code generation to use lowercase boolean literals instead of Python boolean names. ([#31172](https://github.com/sympy/sympy/pull/31172) by [@Ojasva03](https://github.com/Ojasva03))

  * Fixed invalid LaTeX for fractional powers of floats in scientific notation when `fold_frac_powers=True`. ([#31166](https://github.com/sympy/sympy/pull/31166) by [@Ojasva03](https://github.com/Ojasva03))

  * Fixed missing multiplication operators between repeated factors in presentation MathML output. ([#31165](https://github.com/sympy/sympy/pull/31165) by [@Ojasva03](https://github.com/Ojasva03))

  * BREAKING CHANGE: `print_gtk` is deprecated. Use `preview` or `print_mathml(expr, printer='presentation')` instead. ([#31038](https://github.com/sympy/sympy/pull/31038) by [@asmeurer](https://github.com/asmeurer))

  * Fixed duplicated addends in content MathML output for unevaluated sums. ([#31140](https://github.com/sympy/sympy/pull/31140) by [@Ojasva03](https://github.com/Ojasva03))

  * Fixed `IndexError` when calling `latex()` or `pretty()` on an `NDimArray` with a zero dimension (e.g. `Array([], (0, 2))`). ([#31148](https://github.com/sympy/sympy/pull/31148) by [@tusharcancodehere](https://github.com/tusharcancodehere))

  * Fixed incorrect grouping of nested reciprocals in code printers. ([#31103](https://github.com/sympy/sympy/pull/31103) by [@smichr](https://github.com/smichr))

  * `OrdinalZero()` now prints as `"0"` instead of `"ord0"`. ([#29487](https://github.com/sympy/sympy/pull/29487) by [@MajesticSlacks](https://github.com/MajesticSlacks))

  * Fixed a `RecursionError` when printing floating-point constants with `CmathPrinter`, including when using `lambdify` with the `"cmath"` module. ([#31075](https://github.com/sympy/sympy/pull/31075) by [@raman118](https://github.com/raman118))

  * Fixed a `RecursionError` when printing floating-point constants with `CmathPrinter`, including when using `lambdify` with the `"cmath"` module. ([#31072](https://github.com/sympy/sympy/pull/31072) by [@raman118](https://github.com/raman118))

  * Fixed missing parentheses around additive modulo divisors in pretty printing. ([#31060](https://github.com/sympy/sympy/pull/31060) by [@Shakestein](https://github.com/Shakestein) and [@sylee957](https://github.com/sylee957))

  * Fixed ambiguous LaTeX output for derivatives of products by parenthesizing the differentiated expression. ([#31063](https://github.com/sympy/sympy/pull/31063) by [@raman118](https://github.com/raman118))

  * Fixed incorrect results for powers and reciprocals of `log2` in generated mpmath code. ([#31066](https://github.com/sympy/sympy/pull/31066) by [@raman118](https://github.com/raman118))

  * Removed duplicate denominator parentheses when printing unevaluated fractions as strings. ([#31061](https://github.com/sympy/sympy/pull/31061) by [@Shakestein](https://github.com/Shakestein))

  * rules for printing 2-term expressions have been improved to favor z - x over -x + z ([#30918](https://github.com/sympy/sympy/pull/30918) by [@smichr](https://github.com/smichr))

  * Parenthesize `Relational` and `Contains` arguments of `Not` in LaTeX, Pretty, and MathML printers. ([#30982](https://github.com/sympy/sympy/pull/30982) by [@knowprasad](https://github.com/knowprasad))

  * Fixed rcode output for For loops, which was missing a closing parenthesis and produced invalid R code. ([#30991](https://github.com/sympy/sympy/pull/30991) by [@Swayam-27](https://github.com/Swayam-27))

  * Fixed LaTeX rendering of bounded indices in notebook renderers that do not support `\nobreak`. ([#30977](https://github.com/sympy/sympy/pull/30977) by [@raman118](https://github.com/raman118))

  * Fixed pretty-printing sequences with symbolic bounds by displaying their constructor notation instead of raising `NotImplementedError`. ([#30972](https://github.com/sympy/sympy/pull/30972) by [@raman118](https://github.com/raman118))

  * Fixed `pycode` and `lambdify` with the `math` module giving wrong results for expressions containing `frac`, such as `2*frac(x)`, which was printed as `2*x % 1`. ([#30905](https://github.com/sympy/sympy/pull/30905) by [@Aryapatel-007](https://github.com/Aryapatel-007))

  * Added class docstrings to `sympy.printing.llvmjitcode` for Sphinx documentation. ([#30735](https://github.com/sympy/sympy/pull/30735) by [@kumaranurag00748-byte](https://github.com/kumaranurag00748-byte))

  * Fixed the column spec in the LaTeX output of `Array`, which was built from the number of rows instead of the number of columns. ([#30872](https://github.com/sympy/sympy/pull/30872) by [@Viranshul-P](https://github.com/Viranshul-P))

  * Fixed LaTeX printing of `Feedback` when `sys1` is a `Series` and `sys2` is a non-unity `TransferFunction`. ([#30868](https://github.com/sympy/sympy/pull/30868) by [@Swayam-27](https://github.com/Swayam-27))

  * Added `_print_conjugate` to `PythonCodePrinter` and `NumPyPrinter` so that `sympy.conjugate` can be printed to Python/NumPy code. ([#29763](https://github.com/sympy/sympy/pull/29763) by [@krokosik](https://github.com/krokosik))

  * Fixed a crash in `pretty(Add(S.NaN, x, evaluate=False))`. ([#30229](https://github.com/sympy/sympy/pull/30229) by [@11350613](https://github.com/11350613))

  * Fixed Heaviside and DiracDelta formatting in mathematica_code. ([#30851](https://github.com/sympy/sympy/pull/30851) by [@saiyam-jain-dev](https://github.com/saiyam-jain-dev))

  * Corrected elliptic_f mapping to EllipticF in Mathematica printer. ([#30851](https://github.com/sympy/sympy/pull/30851) by [@saiyam-jain-dev](https://github.com/saiyam-jain-dev))

  * Fixed the C, C++, JavaScript and Python code printers dropping parentheses around `Mod` inside a negated product, so that `-2*Mod(p, q)` generated `-2*p % q` instead of `-2*(p % q)`. ([#30428](https://github.com/sympy/sympy/pull/30428) by [@amannx21](https://github.com/amannx21))

  * Fixed the same printers dropping parentheses around the second argument of `Mod` when it is a reciprocal, so that `Mod(1, 1/x)` generated `1 % 1/x` instead of `1 % (1/x)`. ([#30428](https://github.com/sympy/sympy/pull/30428) by [@amannx21](https://github.com/amannx21))

  * A negated product containing a rational number is now printed with the rational parenthesized, e.g. `-(1.0/2.0)*Z` instead of `-1.0/2.0*Z`, matching how the positive form was already printed. ([#30428](https://github.com/sympy/sympy/pull/30428) by [@amannx21](https://github.com/amannx21))

  * Fixed a regression in the NumPy, JAX, TensorFlow and PyTorch printers where assignments of purely scalar expressions were printed with array operators or failed to print when they contained functions. `ArrayElementwiseApplyFunc` is now printable by these printers. ([#30396](https://github.com/sympy/sympy/pull/30396) by [@Upabjojr](https://github.com/Upabjojr))

  * Elementwise function application of matrix and array expressions is printed as `f` with a ring subscript, e.g. `exp_o(A)`, instead of a lambda. ([#30572](https://github.com/sympy/sympy/pull/30572) by [@Upabjojr](https://github.com/Upabjojr))

  * folded function bases in Fortran powers which evaluate to a negative number are now parenthesized ([#30514](https://github.com/sympy/sympy/pull/30514) by [@utsab345](https://github.com/utsab345))

  * `ArrayTensorProduct` and `ArrayAdd` are now printed with tensor-product notation (`A \boxtimes B` in LaTeX, `A⊠B` in unicode pretty printing) instead of raw functional form. ([#30274](https://github.com/sympy/sympy/pull/30274) by [@Upabjojr](https://github.com/Upabjojr))

  - Fix a crash that could happen printing expressions with `nan`. ([#30344](https://github.com/sympy/sympy/pull/30344) by [@asmeurer](https://github.com/asmeurer))

  * Fixed the Mathematica code printer to translate ``lerchphi`` to ``HurwitzLerchPhi`` instead of ``LerchPhi``. ([#29981](https://github.com/sympy/sympy/pull/29981) by [@Sreekant13](https://github.com/Sreekant13))

  * Added new options to `latex` customizing interval delimiters. ([#29953](https://github.com/sympy/sympy/pull/29953) by [@SimonAllais](https://github.com/SimonAllais))

  * Corrected space typographical mistakes in the docstring of `latex`. ([#29953](https://github.com/sympy/sympy/pull/29953) by [@SimonAllais](https://github.com/SimonAllais))

  * Fixed compatibility with llvmlite version 0.48 ([#30006](https://github.com/sympy/sympy/pull/30006) by [@musicinmybrain](https://github.com/musicinmybrain))

  * Fixed a bug with the LaTeX printer for ordinals. Previously, `omega*2` incorrectly printed as `2 \omega`. ([#29474](https://github.com/sympy/sympy/pull/29474) by [@MajesticSlacks](https://github.com/MajesticSlacks))

  * Fixed improper printing of UnevaluatedExpr objects. ([#29400](https://github.com/sympy/sympy/pull/29400) by [@Davide-sd](https://github.com/Davide-sd))

  * Fixed handling of assignments from Piecewise expressions in PythonCodePrinter ([#28371](https://github.com/sympy/sympy/pull/28371) by [@ccam80](https://github.com/ccam80))

  * Fix a bug where logarithm's base is not correctly printed in Latex. ([#28238](https://github.com/sympy/sympy/pull/28238) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@sskserk](https://github.com/sskserk))

  * `srepr` no longer sorts the arguments of `Add` and `Mul` and instead displays them in the same order that they appear in the internal representation. The order setting to the printer is now ignored. ([#28253](https://github.com/sympy/sympy/pull/28253) by [@kaxuya](https://github.com/kaxuya))

  * Fixed a bug in `PythonCodePrinter` when printing `Indexed` expressions. ([#28251](https://github.com/sympy/sympy/pull/28251) by [@Teskann](https://github.com/Teskann))

  * Implemented `latex` for `FreeGroupElements`. ([#29160](https://github.com/sympy/sympy/pull/29160) by [@ForeverHaibara](https://github.com/ForeverHaibara))

  * Added support for Contains(x, S.Integers) in lambdify with the NumPy backend. ([#28993](https://github.com/sympy/sympy/pull/28993) by [@harshgupta2125](https://github.com/harshgupta2125))

  * Fixed a recursion error when printing unevaluated negative powers. ([#28696](https://github.com/sympy/sympy/pull/28696) by [@rishabhc33](https://github.com/rishabhc33))

  * In LaTeX output, parenthesize derivatives of products like `d/dx (f(x) * g(x))` when `mul_symbol` is given. ([#28524](https://github.com/sympy/sympy/pull/28524) by [@joliss](https://github.com/joliss))

  * Added support for llvmlite >= 0.45. ([#28472](https://github.com/sympy/sympy/pull/28472) by [@moorepants](https://github.com/moorepants))

  * Fixed a bug in `rust_code` that generated syntactically incorrect code for expressions involving mixed arithmetic with floats, due to incorrect parenthesization. ([#28467](https://github.com/sympy/sympy/pull/28467) by [@phprestes](https://github.com/phprestes))

  * Enabled pretty-printing for tensor heads. ([#28406](https://github.com/sympy/sympy/pull/28406) by [@phipf](https://github.com/phipf))


* series
  - Added `bound_symbols` property to `Limit`. ([#30914](https://github.com/sympy/sympy/pull/30914) by [@Nabhag2507](https://github.com/Nabhag2507))

  * Fixed limit evaluation for expressions containing `Min` and `Max`. ([#30569](https://github.com/sympy/sympy/pull/30569) by [@sonusharma6-dsa](https://github.com/sonusharma6-dsa))

  * Fixed scaling of Landau `Order` terms under multiplication expansion around non-zero expansion points `x0 != 0`. ([#30575](https://github.com/sympy/sympy/pull/30575) by [@bansal-ishaan](https://github.com/bansal-ishaan) and [@smichr](https://github.com/smichr))

  * Fixed incorrect result for `limit(2**x, x, -oo)` which previously returned `oo` instead of `0`. ([#28148](https://github.com/sympy/sympy/pull/28148) by [@jatingaur18](https://github.com/jatingaur18))

  * Added functions `pade_approximant`, `pade_approximants_gcdex`, and `pade_approximant_gcdex`. `pade_approximant(f, x, x0, m, n)` computes the `[m/n]` pade approximant to the expression `f(x)` around the point `x0`.  `pade_approximant_gcdex` does the same for polynomials and `pade_approximants_gcdex` computes all pade approximants to a certain order for a given polynomial. `pade_approximants_gcdex` is used internally by `pade_approximant_gcdex`, and `pade_approximant_gcdex` is used internally by `pade_approximant`. ([#27671](https://github.com/sympy/sympy/pull/27671) by [@LylePoley](https://github.com/LylePoley) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed the type of `RecursiveSeq.interval`. ([#29029](https://github.com/sympy/sympy/pull/29029) by [@bilichboris](https://github.com/bilichboris))

  * Refactor `SeqPer` multiplication and addition operations to work correctly when two sequences have different variables. ([#29030](https://github.com/sympy/sympy/pull/29030) by [@bilichboris](https://github.com/bilichboris))

  * Fixed direction handling in `pow_heuristics` while evaluating limit of `pow` functions. ([#28978](https://github.com/sympy/sympy/pull/28978) by [@SujalKumar06](https://github.com/SujalKumar06))

  * Fixed a TypeError in [Limit.doit()](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/core/expr.py:4119:4-4123:31) where [_eval_nseries()](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/core/expr.py:3484:4-3498:22) was called without the required `cdir` parameter in the gruntz algorithm. ([#28562](https://github.com/sympy/sympy/pull/28562) by [@jhaayushkumar](https://github.com/jhaayushkumar))


* sets
  * Improved performance of emptiness checks for symbolic Range objects. ([#31508](https://github.com/sympy/sympy/pull/31508) by [@smichr](https://github.com/smichr))

  * Fixed `Range.__getitem__` raising `IndexError` on positive indices >= 1 for right-infinite ranges and accepting `i == len(r)` on finite or partially bounded symbolic ranges. ([#31334](https://github.com/sympy/sympy/pull/31334) by [@hardikkaurani](https://github.com/hardikkaurani))

  * Fixed `ConditionSet._eval_subs` to evaluate `cond` before `base` and return `S.EmptySet` when `cond` is `False`. ([#31215](https://github.com/sympy/sympy/pull/31215) by [@Roshanraj2580](https://github.com/Roshanraj2580))

  * ordinals: fixed a bug where `Ordinal` could produce non-canonical outputs. ([#31141](https://github.com/sympy/sympy/pull/31141) by [@MajesticSlacks](https://github.com/MajesticSlacks))

  * Fixed interval unions raising a `TypeError` when one open endpoint is known to belong to the other set but membership of the opposite endpoint is undecidable. ([#31134](https://github.com/sympy/sympy/pull/31134) by [@raman118](https://github.com/raman118))

  *  `Ordinal()` now returns ord0. ([#29487](https://github.com/sympy/sympy/pull/29487) by [@MajesticSlacks](https://github.com/MajesticSlacks))

  * `OrdinalOmega()` can now be imported as `w`. ([#29487](https://github.com/sympy/sympy/pull/29487) by [@MajesticSlacks](https://github.com/MajesticSlacks))

  * add signatures to methods in `Set` and `Union`. ([#31073](https://github.com/sympy/sympy/pull/31073) by [@hunterhogan](https://github.com/hunterhogan))

  * Implement exponentiation for ordinals. ([#29422](https://github.com/sympy/sympy/pull/29422) by [@MajesticSlacks](https://github.com/MajesticSlacks) and [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed interval measure calculation for symbolic endpoints to use `Max(0, end - start)` instead of returning a negative measure or a complex `Piecewise` expression. ([#31037](https://github.com/sympy/sympy/pull/31037) by [@Hirata-Origami](https://github.com/Hirata-Origami))

  * fixed bug where `OrdinalZero` could be incorrectly supplied with args ([#29754](https://github.com/sympy/sympy/pull/29754) by [@MajesticSlacks](https://github.com/MajesticSlacks))

  * Improved evaluation of `sin` and `cos` on `SetExpr` intervals. ([#30988](https://github.com/sympy/sympy/pull/30988) by [@smichr](https://github.com/smichr))

  * Corrected endpoint inclusion in interval image calculations. ([#30988](https://github.com/sympy/sympy/pull/30988) by [@smichr](https://github.com/smichr))

  * Prevented enumeration of infinite singularity sets in `imageset`. ([#30988](https://github.com/sympy/sympy/pull/30988) by [@smichr](https://github.com/smichr))

  * SetExpr operations (addition, multiplication) with scalar and infinite values have been improved ([#30971](https://github.com/sympy/sympy/pull/30971) by [@smichr](https://github.com/smichr))

  * SetExpr now sympifies a passed set ([#30971](https://github.com/sympy/sympy/pull/30971) by [@smichr](https://github.com/smichr))

  * Fixed interval addition with positive or negative infinity producing nested singleton sets in `SetExpr`. ([#30961](https://github.com/sympy/sympy/pull/30961) by [@raman118](https://github.com/raman118))

  * Invalid comparisons between FiniteSet and non-set objects now follow Python's standard unsupported-comparison behavior. ([#29788](https://github.com/sympy/sympy/pull/29788) by [@bobu-putheeckal](https://github.com/bobu-putheeckal))

  * The `Set.is_subset` handling routine no longer calls `Set.intersect`. Additional direct handlers have been added for `is_subset` to make this not necessary any more. ([#26872](https://github.com/sympy/sympy/pull/26872) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed `FiniteSet.compare()` to return -1, 0, or 1 instead of raw hash differences, ensuring deterministic ordering in Add expressions with commutative functions wrapping sets. ([#28712](https://github.com/sympy/sympy/pull/28712) by [@adarsh-priydarshi-5646](https://github.com/adarsh-priydarshi-5646))


* simplify
  * Preserved finite terms when expanding convergent hypergeometric series at the principal argument one. ([#30535](https://github.com/sympy/sympy/pull/30535) by [@Sunt-ing](https://github.com/Sunt-ing))

  * Preserve noncommutative factor order in combsimp. ([#31764](https://github.com/sympy/sympy/pull/31764) by [@ducnt3](https://github.com/ducnt3))

  * Fixed `TR16` calling `TR15` instead of `TR16` for odd powers of `cos`. ([#31796](https://github.com/sympy/sympy/pull/31796) by [@MilindLate](https://github.com/MilindLate))

  * fix incorrect results in `lambdify` with `cse=True` where bound variables were extracted from their scope ([#31614](https://github.com/sympy/sympy/pull/31614) by [@smichr](https://github.com/smichr))

  * Fixed incorrect extraction of common factors from unevaluated products in `cse`. ([#31617](https://github.com/sympy/sympy/pull/31617) by [@smichr](https://github.com/smichr))

  * Fixed a sign error in `powsimp` when combining complex exponentials with automatic distribution disabled. ([#31510](https://github.com/sympy/sympy/pull/31510) by [@smichr](https://github.com/smichr))

  * `hyper_as_trig` no longer leaks internal dummy variables into the restored expression. ([#31506](https://github.com/sympy/sympy/pull/31506) by [@smichr](https://github.com/smichr))

  * Improved recognition of hypergeometric terms with symbolic exponents and gamma arguments. ([#31371](https://github.com/sympy/sympy/pull/31371) by [@smichr](https://github.com/smichr))

  * Fixed `product_simplify()` dropping factors when combining three or more `Product` terms with shared limits or contiguous bounds. ([#31333](https://github.com/sympy/sympy/pull/31333) by [@hardikkaurani](https://github.com/hardikkaurani) and [@smichr](https://github.com/smichr))

  * Add type annotations to `nsimplify` ([#31318](https://github.com/sympy/sympy/pull/31318) by [@hunterhogan](https://github.com/hunterhogan))

  * Fixed `hyperexpand` incorrectly returning zero for Meijer G functions at one when the continuity condition is false. ([#31209](https://github.com/sympy/sympy/pull/31209) by [@raman118](https://github.com/raman118))

  * Fixed a `PolificationFailed` error in `trigsimp` when using the `groebner` or `combined` methods on expressions without polynomial generators. ([#31105](https://github.com/sympy/sympy/pull/31105) by [@jiyakaushik26](https://github.com/jiyakaushik26))

  * radsimp: Add types to `fraction` ([#31025](https://github.com/sympy/sympy/pull/31025) by [@hunterhogan](https://github.com/hunterhogan))

  * cse post-processor `cse_to_functions` is now available ([#31003](https://github.com/sympy/sympy/pull/31003) by [@smichr](https://github.com/smichr))

  * an inadvertent rebuild of an UnevaluateExpr is now avoided ([#31001](https://github.com/sympy/sympy/pull/31001) by [@smichr](https://github.com/smichr))

  * `fraction` with the `exact=True` setting interprets an expression structurally, without inference ([#30941](https://github.com/sympy/sympy/pull/30941) by [@smichr](https://github.com/smichr))

  * `ratsimp` is now applied to bases and exponents of powers during simplification ([#30854](https://github.com/sympy/sympy/pull/30854) by [@smichr](https://github.com/smichr))

  * `exptrigsimp` tries rewrite to sin, not only cos, now ([#30854](https://github.com/sympy/sympy/pull/30854) by [@smichr](https://github.com/smichr))

  * ``trigsimp`` now more actively avoids modifying terms unrelated to its transformations. ([#30605](https://github.com/sympy/sympy/pull/30605) by [@smichr](https://github.com/smichr))

  * Avoided constructing large intermediate integer powers when combining logarithms under a rational factor. ([#30534](https://github.com/sympy/sympy/pull/30534) by [@Sunt-ing](https://github.com/Sunt-ing))

  * Fixed a bug with fraction of unevaluated negative powers : they were evaluated when strict=True. ([#29915](https://github.com/sympy/sympy/pull/29915) by [@SimonAllais](https://github.com/SimonAllais))

  * Fixed nc_simplify() incorrectly simplifying expressions involving powers of adjoint(). ([#28137](https://github.com/sympy/sympy/pull/28137) by [@rosborn](https://github.com/rosborn))

  * Fixed a bug where dummy variables were left over when simplifying hyperbolic expressions. ([#29121](https://github.com/sympy/sympy/pull/29121) by [@musabkas](https://github.com/musabkas))

  * String integers passed to `nsimplify()` no longer arbitrarily result in large, fractional outputs due to raising an Exception in the integer shortcut which wasn't intended for strings. ([#28844](https://github.com/sympy/sympy/pull/28844) by [@rfordyce](https://github.com/rfordyce))

  * Improved hyperexpand g-function documentation by adding links to the corresponding special-function documentation. ([#28761](https://github.com/sympy/sympy/pull/28761) by [@Kiwi-520](https://github.com/Kiwi-520))


* solvers
  * solve() now rejects invalid solutions with non-real values for real or imaginary parts and returns an empty list when no valid solutions exist ([#31938](https://github.com/sympy/sympy/pull/31938) by [@smichr](https://github.com/smichr) and [@tanishkakumra](https://github.com/tanishkakumra))

  * fixed checks for non evaluated checks so solve function keeps inverse functions solutions.(#31949 by @weedywhy) ([#31949](https://github.com/sympy/sympy/pull/31949) by [@weedywhy](https://github.com/weedywhy))

  * solve_univariate_inequality now rejects inequalities involving periodic trig functions. ([#31822](https://github.com/sympy/sympy/pull/31822) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fixed missing/wrong solutions to trigonometric equations when using tangent substitution, which also caused incorrect results from function_range. ([#30655](https://github.com/sympy/sympy/pull/30655) by [@smichr](https://github.com/smichr) and [@thebondo](https://github.com/thebondo))

  * Fixed `solveset` returning no solutions for rational identities with removable singularities. ([#30744](https://github.com/sympy/sympy/pull/30744) by [@utsab345](https://github.com/utsab345))

  * `solve_linear_system` now raises a `ValueError` with a clear message when the input matrix has an incorrect number of columns. ([#31696](https://github.com/sympy/sympy/pull/31696) by [@akashdeep62992-star](https://github.com/akashdeep62992-star))

  * `diophantine()` raises `ValueError` when the `syms` argument does not include all free symbols ([#29272](https://github.com/sympy/sympy/pull/29272) by [@IronwallxR5](https://github.com/IronwallxR5) and [@smichr](https://github.com/smichr))

  * Fixed `rsolve` returning 0 for recurrences whose solutions need a non-linear factor of the coefficients, e.g. `(n + 1)**2*y(n + 1) - y(n)`. ([#31190](https://github.com/sympy/sympy/pull/31190) by [@ishan-one8](https://github.com/ishan-one8) and [@smichr](https://github.com/smichr))

  * Fixed PDE separation when the substituted expression is not an Add or the divisors cancel. ([#31617](https://github.com/sympy/sympy/pull/31617) by [@smichr](https://github.com/smichr))

  * `constantsimp` can now absorb radical coefficients into arbitrary constants in ODE solutions, e.g. `sqrt(2)*sqrt(C1 + x)` becomes `sqrt(C1 + 2*x)`. ([#31512](https://github.com/sympy/sympy/pull/31512) by [@smichr](https://github.com/smichr))

  * Corrected the determinant base cases in `det_perm` and `det_minor`, fixing inversion of small symbolic matrices with `inv_quick`. ([#31559](https://github.com/sympy/sympy/pull/31559) by [@smichr](https://github.com/smichr))

  * Enabled `rsolve_hyper` to solve additional recurrence equations through improved hypergeometric term recognition. ([#31371](https://github.com/sympy/sympy/pull/31371) by [@smichr](https://github.com/smichr))

  * `nsolve` now raises a `TypeError` when an unevaluated SymPy `Expr` (such as `pi` or `E`) is passed as an initial guess instead of a `Number` or Python number ([#31090](https://github.com/sympy/sympy/pull/31090) by [@zorgonk](https://github.com/zorgonk))

  * Improved `solveset` for modular powers using cycle detection; handle non-coprime bases and possible exponent expansion. ([#31043](https://github.com/sympy/sympy/pull/31043) by [@smichr](https://github.com/smichr))

  * Fixed wrong results from `solveset` for `Mod(b**x, m) = r` when `b` shares a factor with `m`; these are now left unevaluated. ([#31016](https://github.com/sympy/sympy/pull/31016) by [@adityaanikam](https://github.com/adityaanikam) and [@smichr](https://github.com/smichr))

  * Fixed `IndexError` in `_solve_system` when solving constant systems with empty `symbols`. ([#30886](https://github.com/sympy/sympy/pull/30886) by [@aarav570](https://github.com/aarav570) and [@smichr](https://github.com/smichr))

  * Fixed an `Invalid NaN comparison` `TypeError` in `checksol` when a candidate solution evaluates to `NaN`. ([#30866](https://github.com/sympy/sympy/pull/30866) by [@Rishiii57](https://github.com/Rishiii57))

  * fixed a bug in documentation/doctest pde.py::pde_1st_linear_variable_coeff ([#30892](https://github.com/sympy/sympy/pull/30892) by [@tapir442](https://github.com/tapir442))

  * Handled unexpected exceptions(TypeError/KeyError/UnboundLocalError, and hint='default' and hint='all') in `infinitesimals()` for Lie group ODE heuristics. ([#30646](https://github.com/sympy/sympy/pull/30646) by [@ChanchalSh2005](https://github.com/ChanchalSh2005) and [@smichr](https://github.com/smichr))

  * `solve()` now rejects non-finite candidate factor solutions for product expressions (e.g. `solve(x*log(x))` correctly returns `[1]` instead of `[0, 1]`). ([#30775](https://github.com/sympy/sympy/pull/30775) by [@knowprasad](https://github.com/knowprasad))

  * Removed redundant constant solutions from ODE results after applying initial conditions. ([#30702](https://github.com/sympy/sympy/pull/30702) by [@smichr](https://github.com/smichr))

  * Fixed `solveset` handling of relational expressions that are independent of the solving symbol. ([#30596](https://github.com/sympy/sympy/pull/30596) by [@paumartin2407](https://github.com/paumartin2407))

  * singularities are properly excluded when using `reduce_inequalities` and `reduce_rational_inequalities` ([#30530](https://github.com/sympy/sympy/pull/30530) by [@smichr](https://github.com/smichr))

  * `solve_univariate_inequality` now handles non-`Symbol` generators consistently ([#30530](https://github.com/sympy/sympy/pull/30530) by [@smichr](https://github.com/smichr))

  * `solve` no longer returns solutions that are outside the domain of a captured denominator, e.g. `solve(x/log(x), x)` now returns `[]` ([#30567](https://github.com/sympy/sympy/pull/30567) by [@5h4d0wn1k](https://github.com/5h4d0wn1k))

  * Fixed `nonlinsolve` dropping denominator restrictions from parametric solutions of rational systems. ([#30540](https://github.com/sympy/sympy/pull/30540) by [@paumartin2407](https://github.com/paumartin2407))

  * A bug in dsolve's Riccati solver was fixed. Previously incorrect results might be returned for some degenerate cases of Riccati equations. ([#30512](https://github.com/sympy/sympy/pull/30512) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Removed the deprecated ``sympy.polys.solvers.RawMatrix`` ([#29887](https://github.com/sympy/sympy/pull/29887) by [@eendebakpt](https://github.com/eendebakpt))

  * Fixed attribute error when calling solve_linear with a plain python int. ([#29996](https://github.com/sympy/sympy/pull/29996) by [@piyush-003](https://github.com/piyush-003))

  * Addressed the issue where `dsolve` misses constant solutions. ([#29848](https://github.com/sympy/sympy/pull/29848) by [@haru-44](https://github.com/haru-44))

  * Fixed a SympifyError in show_linprog when A_eq is not provided. ([#29577](https://github.com/sympy/sympy/pull/29577) by [@asthapaikacse](https://github.com/asthapaikacse) and [@smichr](https://github.com/smichr))

  * Fixed linprog(c) raising ValueError: must give A and B instead of correct behavior when called without A and B. ([#29369](https://github.com/sympy/sympy/pull/29369) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Removed dead code in reduce_rational_inequalities where `exclude` was always `S.EmptySet`. ([#29379](https://github.com/sympy/sympy/pull/29379) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fix simplex method bug causing infinite loops and impossible solutions on some infeasible LPs. ([#28105](https://github.com/sympy/sympy/pull/28105) by [@TiloRC](https://github.com/TiloRC))

  * Fix bug where `lpmax`/`lpmin` sometimes returned solutions with native Python `int` 0 instead of `S.Zero`. ([#28105](https://github.com/sympy/sympy/pull/28105) by [@TiloRC](https://github.com/TiloRC))

  * solveset returns CRootOf object for cubic (casus irreducibilis) polynomials. ([#29085](https://github.com/sympy/sympy/pull/29085) by [@shahid-rahaman](https://github.com/shahid-rahaman))

  * odesimp no longer accepts a list of equations. ([#28981](https://github.com/sympy/sympy/pull/28981) by [@shahid-rahaman](https://github.com/shahid-rahaman))

  * _get_general_solution method of HomogeneousCoeffBest class returns list[Eq] consistently. ([#28981](https://github.com/sympy/sympy/pull/28981) by [@shahid-rahaman](https://github.com/shahid-rahaman))

  * Fixed a bug in nonlinsolve where systems involving functions returning intervals (like sign(x)) would crash with TypeError. Now properly raises NotImplementedError. ([#28985](https://github.com/sympy/sympy/pull/28985) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed [nonlinsolve](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/solvers/solveset.py:3905:0-4138:27) returning incorrect parametric solutions for systems containing `Abs` functions. Now correctly returns concrete solutions when both `Abs` and linear equations are present. ([#28773](https://github.com/sympy/sympy/pull/28773) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed [nonlinsolve](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/solvers/solveset.py:3898:0-4142:27) returning incorrect results for non-zero constant equations. Now correctly returns `EmptySet` for equations like `5 = 0`. ([#28714](https://github.com/sympy/sympy/pull/28714) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed `KeyError` in [nonlinsolve()](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/solvers/solveset.py:3898:0-4130:27) when given trivially true equations with multiple variables. Now returns correct solution set. ([#28707](https://github.com/sympy/sympy/pull/28707) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed a bug where nonlinsolve would fail with an exception for some systems of polynomial equations that mix floats and surds. ([#28664](https://github.com/sympy/sympy/pull/28664) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * Fixed TypeError for 2nd-order ODEs with symbolic exponents. Added SecondLinearBesselTransform solver for y'' + Ax^ky = 0 (k symbolic), with Bessel function solutions. ([#28450](https://github.com/sympy/sympy/pull/28450) by [@utam-1](https://github.com/utam-1))

  * Sympy.solve now rewrites Max/Min functions as piecewise functions prior to solving. ([#28435](https://github.com/sympy/sympy/pull/28435) by [@Aydenalv6282](https://github.com/Aydenalv6282))

  * Bug fix: Resolved ```RecursionError``` in ODE solver when using Float coefficients. Equations like Eq(diff(u, x, x) * Float(4000), Float(1)) can now be solved without errors. ([#27686](https://github.com/sympy/sympy/pull/27686) by [@krishnavbajoria02](https://github.com/krishnavbajoria02))


* stats
  * Fixed probability calculations for inequalities that evaluate to Boolean values or have empty complementary domains. ([#31617](https://github.com/sympy/sympy/pull/31617) by [@smichr](https://github.com/smichr))

  * Fixed `E` and `variance` of the `Zeta` and `YuleSimon` distributions returning finite values for divergent moments. ([#31440](https://github.com/sympy/sympy/pull/31440) by [@anshurajbisoyi98-ctrl](https://github.com/anshurajbisoyi98-ctrl))

  * Improved discrete expectation evaluation by falling back to summation when the moment-generating function cannot be expanded, including cases with divergent moments. ([#31377](https://github.com/sympy/sympy/pull/31377) by [@smichr](https://github.com/smichr))

  * Fixed an bug where CTMC limiting distributions were defined by an incorrect equation. ([#30981](https://github.com/sympy/sympy/pull/30981) by [@bwalker1](https://github.com/bwalker1))

  * Added the `SkewNormal` distribution, with `pdf` given in terms of
    `erf` and `_cdf` given in terms of Owen's T function (`owens_t`). ([#30304](https://github.com/sympy/sympy/pull/30304) by [@salastro](https://github.com/salastro))

  * Removed XFAIL decorator from test_samplingE in stats/tests/test_rv.py. ([#27976](https://github.com/sympy/sympy/pull/27976) by [@vprayag2005](https://github.com/vprayag2005))

* tensor
  * Annotate TensAdd.doit ([#31074](https://github.com/sympy/sympy/pull/31074) by [@hunterhogan](https://github.com/hunterhogan))

  * Support `array_derive` for `OneArray`. ([#30973](https://github.com/sympy/sympy/pull/30973) by [@Roshanraj2580](https://github.com/Roshanraj2580))

  * Fixed `HadamardProduct` derivatives raising `NotImplementedError` instead of using the generic array-expression fallback. ([#31013](https://github.com/sympy/sympy/pull/31013) by [@rynwang](https://github.com/rynwang))

  * `ArrayAdd` no longer accepts scalar arguments. ([#30600](https://github.com/sympy/sympy/pull/30600) by [@Upabjojr](https://github.com/Upabjojr))

  * `ArrayTensorProduct` now extracts the scalar coefficients of its `MatrixExpr` arguments into a leading scalar argument, e.g. `ArrayTensorProduct(2*M, N)` becomes `ArrayTensorProduct(2, M, N)`; `convert_array_to_matrix` absorbs such coefficients back into the matrix expressions it recognizes. ([#30392](https://github.com/sympy/sympy/pull/30392) by [@Upabjojr](https://github.com/Upabjojr))

  * `ArrayAdd.doit()` now collects addends that are equal up to a scalar coefficient (e.g. `T + T` becomes `2*T`, cancelling terms give `ZeroArray`). ([#30276](https://github.com/sympy/sympy/pull/30276) by [@Upabjojr](https://github.com/Upabjojr))

  * Added `collect_tensor_products()`, which collects sums of tensor products differing in a single factor by multilinearity (`A⊗B + A⊗C` becomes `A⊗(B + C)`). ([#30276](https://github.com/sympy/sympy/pull/30276) by [@Upabjojr](https://github.com/Upabjojr))

  * Fixed `ArrayTensorProduct` silently computing a wrong shape when an argument was a `Mul` containing an array factor (e.g. `2*ArraySymbol(...)`); such arguments are now split into scalar coefficient and array part. ([#30275](https://github.com/sympy/sympy/pull/30275) by [@Upabjojr](https://github.com/Upabjojr))

  * `ArrayTensorProduct.doit()` now merges scalar (rank-0) arguments into a single leading scalar factor, returning `ZeroArray` for a zero coefficient. ([#30275](https://github.com/sympy/sympy/pull/30275) by [@Upabjojr](https://github.com/Upabjojr))

  * `TensAdd.doit` now returns `Add` if none of the arguments are `TensExpr`. ([#29573](https://github.com/sympy/sympy/pull/29573) by [@Kishore96in](https://github.com/Kishore96in))

  * Fixed issue where `TensMul.doit` would sometimes need to be called twice to obtain a stable form. ([#29575](https://github.com/sympy/sympy/pull/29575) by [@Kishore96in](https://github.com/Kishore96in))

  * Fix incorrect index permutation in tensor contraction with metric ([#28240](https://github.com/sympy/sympy/pull/28240) by [@arkadiusz-trawinski](https://github.com/arkadiusz-trawinski))

  * Fixed the `_op_priority` mechanism for `TensExpr`. ([#28406](https://github.com/sympy/sympy/pull/28406) by [@phipf](https://github.com/phipf))


* testing
  * ellipses can now be used in doctest expectations; if they are, then any visible Floats must match exactly. ([#30997](https://github.com/sympy/sympy/pull/30997) by [@smichr](https://github.com/smichr))

  * Float delimiters in expectations were extended to include `()[]{}` and `:=/`. ([#30997](https://github.com/sympy/sympy/pull/30997) by [@smichr](https://github.com/smichr))

  * runtests_pytest now ignores patterns unless they match file or directory ([#30903](https://github.com/sympy/sympy/pull/30903) by [@smichr](https://github.com/smichr))

  * use explicit UTF-8 encoding for file I/O in `strip_whitespace`, `coverage_doctest.py`, and `ask_update.py` ([#30903](https://github.com/sympy/sympy/pull/30903) by [@smichr](https://github.com/smichr))

  * check executable shebangs as bytes rather than decoding the files ([#30903](https://github.com/sympy/sympy/pull/30903) by [@smichr](https://github.com/smichr))

  * `bin/test` now matches only module-level functions beginning with `def test_` ([#30772](https://github.com/sympy/sympy/pull/30772) by [@smichr](https://github.com/smichr))

  * `bin/test` no longer runs the entire test suite when no functions match ([#30772](https://github.com/sympy/sympy/pull/30772) by [@smichr](https://github.com/smichr))

  * Restore biomechanics documentation doctest coverage by correcting outdated paths ([#30701](https://github.com/sympy/sympy/pull/30701) by [@smichr](https://github.com/smichr))

  * Normalize test paths across platforms to ensure consistent blacklist handling and test selection. ([#30701](https://github.com/sympy/sympy/pull/30701) by [@smichr](https://github.com/smichr))

  * Update biomechanics doctests expectations to match current results. ([#30701](https://github.com/sympy/sympy/pull/30701) by [@smichr](https://github.com/smichr))

  * paths are now normalized when running doctests ([#30693](https://github.com/sympy/sympy/pull/30693) by [@Viranshul-P](https://github.com/Viranshul-P))

  * Added regression test for the Issue #16878. ([#28743](https://github.com/sympy/sympy/pull/28743) by [@leastloris](https://github.com/leastloris))

  * Fixed a bug of tests not working on windows environment. ([#28536](https://github.com/sympy/sympy/pull/28536) by [@luca-berton1](https://github.com/luca-berton1))

* utilities
  * Fixed `replace()` and `translate()` to match longer replacement keys before shorter ones regardless of input order. ([#31940](https://github.com/sympy/sympy/pull/31940) by [@naina-sriv](https://github.com/naina-sriv))

  * `translate()` no longer mutates a passed dictionary ([#31940](https://github.com/sympy/sympy/pull/31940) by [@naina-sriv](https://github.com/naina-sriv))

  * `multiset_combinations` now raises `ValueError` for negative `n` instead of returning spurious empty combinations. ([#31733](https://github.com/sympy/sympy/pull/31733) by [@jayaprajapatii](https://github.com/jayaprajapatii))

  * BREAKING CHANGE: The functions `c2p`, `apply_xsl`, and `add_mathml_headers` in `sympy.utilities.mathml` are deprecated. Use `mathml(expr, printer='presentation')` to
  get presentation MathML for a SymPy expression. ([#31038](https://github.com/sympy/sympy/pull/31038) by [@asmeurer](https://github.com/asmeurer))

  * Fixed `reshape` to reject negative counts and nonpositive total template sizes with `ValueError`, while supporting nested zero-size groups in templates with a positive total size. ([#30952](https://github.com/sympy/sympy/pull/30952) by [@raman118](https://github.com/raman118))

  * Added `__slots__ = ()` to `NotIterable` to prevent unintended `__dict__` creation in slotted subclasses. ([#30809](https://github.com/sympy/sympy/pull/30809) by [@Mitesh-V-Chauhan](https://github.com/Mitesh-V-Chauhan))

  * BREAKING: `lambdify(..., modules="scipy")` now returns a SciPy sparse array instead of a sparse matrix when lambdifying a SymPy SparseMatrix or ImmutableSparseMatrix. This follows SciPy’s deprecation of sparse matrix classes in favor of sparse arrays. ([#30204](https://github.com/sympy/sympy/pull/30204) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * A bug in lambdify for the torch backend was fixed. Previously incorrect code was generated for the Max and Min functions. ([#28079](https://github.com/sympy/sympy/pull/28079) by [@eliegoudout](https://github.com/eliegoudout))

  * Add type annotations to the internal helper function `_iproduct2` This change does not affect runtime behavior. ([#28878](https://github.com/sympy/sympy/pull/28878) by [@vedantdusane](https://github.com/vedantdusane))

  * Add type annotation to `func_name` in `sympy.utilities.misc`. ([#28872](https://github.com/sympy/sympy/pull/28872) by [@vedantdusane](https://github.com/vedantdusane))

  * Fixed infinite recursion in `lambdify` with objects like `JointRandomSymbol` that have `__getitem__` but aren't meant to be iterated over. ([#28846](https://github.com/sympy/sympy/pull/28846) by [@isrqh](https://github.com/isrqh))

  * Added type annotations to `is_palindromic` and `multiset` functions in iterables module. ([#28807](https://github.com/sympy/sympy/pull/28807) by [@isrqh](https://github.com/isrqh))

  * added `umath` and `unumpy` as possible modules value to `lambdify`, which uses a combination of the standard python math package and the `uncertainties.umath/unumpy` package as a backend, when chosen. ([#28032](https://github.com/sympy/sympy/pull/28032) by [@zarstensen](https://github.com/zarstensen))

  * Removed XFAIL decorator from test_printing3 in utilities/tests/test_pickling.py. ([#27976](https://github.com/sympy/sympy/pull/27976) by [@vprayag2005](https://github.com/vprayag2005))

  * Removed XFAIL decorator from test_N7 in utilities/tests/test_wester.py. ([#27976](https://github.com/sympy/sympy/pull/27976) by [@vprayag2005](https://github.com/vprayag2005))


* vector
  * Direct construction of `Vector` now raises a helpful `TypeError` instead of creating an invalid object that can cause infinite recursion during scalar multiplication. ([#30954](https://github.com/sympy/sympy/pull/30954) by [@raman118](https://github.com/raman118))

  * Fixed `CoordSys3D` so rigid transformations passed as `(rotation_matrix, location)` or `[rotation_matrix, location]` are normalized correctly instead of falling through to the generic transformation path. ([#29651](https://github.com/sympy/sympy/pull/29651) by [@CAIMEOX](https://github.com/CAIMEOX))

* other
  * Fixed handling of identity quaternions in `Quaternion.to_axis_angle()`. ([#31800](https://github.com/sympy/sympy/pull/31800) by [@Ridima28](https://github.com/Ridima28) and [@smichr](https://github.com/smichr))

  * SymPy no longer uses setup.py and now uses pyproject.toml per PEP 517. ([#30940](https://github.com/sympy/sympy/pull/30940) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fix typo ([#30985](https://github.com/sympy/sympy/pull/30985) by [@hunterhogan](https://github.com/hunterhogan))

  * Fixed Docker HTML documentation build missing logo. ([#30602](https://github.com/sympy/sympy/pull/30602) by [@ChanchalSh2005](https://github.com/ChanchalSh2005))

  * SymPy is now compatible with mpmath 1.4 ([#29250](https://github.com/sympy/sympy/pull/29250) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  - The "show source" link at the top of the documentation now links to GitHub. ([#28288](https://github.com/sympy/sympy/pull/28288) by [@asmeurer](https://github.com/asmeurer))

  * Enabled E711 check in `pyproject.toml` and fixed all violations (comparison to None should be `is None`). ([#28826](https://github.com/sympy/sympy/pull/28826) by [@saikiranp-24](https://github.com/saikiranp-24))

  * Replaced insecure http link for MiniSat with official GitHub repository. ([#28796](https://github.com/sympy/sympy/pull/28796) by [@saikiranp-24](https://github.com/saikiranp-24))

  * Now when run command `isympy -c bpython`, if `bpython` is properly installed, it will run a `bpython` REPR session with predefined symbols and imports included. ([#27376](https://github.com/sympy/sympy/pull/27376) by [@stevenleeS0ht](https://github.com/stevenleeS0ht))

  * And now, instead of boolean `is_ipython` value, it is a `Enum` named `ConsoleBackend`, and in the future more REPL environment can be supported. ([#27376](https://github.com/sympy/sympy/pull/27376) by [@stevenleeS0ht](https://github.com/stevenleeS0ht))


* vector
  * Implemented gradient of a vector field, which allows the correct computation of curl, divergence, laplacian and directional derivatives in curvilinear systems. ([#28946](https://github.com/sympy/sympy/pull/28946) by [@Davide-sd](https://github.com/Davide-sd))

  * Implemented nice latex/pretty rendering of base scalars for curvilinear coordinate system. ([#28869](https://github.com/sympy/sympy/pull/28869) by [@Davide-sd](https://github.com/Davide-sd))

  * Fixed Latex representation of dyadics for them to be rendered by MathJax. ([#28863](https://github.com/sympy/sympy/pull/28863) by [@Davide-sd](https://github.com/Davide-sd))

  * Fixed TypeError when simplifying vector expressions. VectorMul objects are now preserved during simplification. ([#28749](https://github.com/sympy/sympy/pull/28749) by [@jhaayushkumar](https://github.com/jhaayushkumar))

  * added support for curvilinear coordinate transformation in the `express` function. ([#28787](https://github.com/sympy/sympy/pull/28787) by [@Davide-sd](https://github.com/Davide-sd))

  * Fixed a bug which caused the computation of wrong transformation equations for a rotated Cartesian system. ([#28771](https://github.com/sympy/sympy/pull/28771) by [@Davide-sd](https://github.com/Davide-sd))

  * Fixed a bug where [simplify()](cci:1://file:///Users/ayushkumarjha/Desktop/sympy/sympy/core/expr.py:93:8-94:15) on derivatives involving [CoordSys3D](cci:2://file:///Users/ayushkumarjha/Desktop/sympy/sympy/vector/coordsysrect.py:24:0-1020:45) coordinates with transformations would incorrectly return 0. ([#28564](https://github.com/sympy/sympy/pull/28564) by [@jhaayushkumar](https://github.com/jhaayushkumar))

## Authors
