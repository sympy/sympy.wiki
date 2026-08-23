## Project Overview

The purpose of this 175-hour project is to improve the capabilities of SymPy's `manualintegrate` module, with a particular focus on algebraic and trigonometric functions, namely areas where the algorithms currently implemented in SymPy, such as Risch, are weaker. This has made it possible to solve several new families of integrals and, in many cases, to produce simpler outputs more quickly.

Initially, the proposal also included the creation of a new module for contour integration. However, together with the mentors, it was decided to keep the work focused on `manualintegrate`. Handling the family of integrals that can be solved symbolically in this way would have required relying on functions such as `solve`, which can become computationally expensive and difficult to handle reliably for general symbolic expressions. It would also have implied changes to the integral dispatching algorithm, which already requires refactoring, as pointed out in various discussions and issues.

## My Contributions

### Algebraic functions

First, SymPy's capabilities for handling algebraic functions were improved. This work had already started before GSoC, with the generalization of `sqrt_linear_rule` into `sqrt_fractional_linear_rule` in [PR #29263](https://github.com/sympy/sympy/pull/29263).

#### 1. Added reductions to `sqrt_quadratic_rule`

In [PR #29798](https://github.com/sympy/sympy/pull/29798), I extended the capabilities of `sqrt_quadratic_rule`. This made it possible to handle the complete family of integrals of the form

```math
\int f(x)\left(a+bx+cx^2\right)^{n/2}\,dx,
\qquad f(x)\text{ polynomial},\quad n\text{ odd}
```

In particular, the new reduction handles the previously unsupported case $n < -1$. The polynomial $f$ is divided by the quadratic term, reducing the integral recursively by increasing the exponent by 2 until one of the already supported cases is reached. The remaining linear term can then be handled directly or reduced to the existing constant case.

In addition, the rest of the rule was adjusted to correctly handle all the required `Piecewise` conditions.


#### 2. Implemented Euler substitutions

Next, in [PR #29829](https://github.com/sympy/sympy/pull/29829), Euler substitution was implemented in a generalized form to handle coefficients in all cases, including over the complex domain. This made it possible to solve integrals of the form

```math
\int R\left(x,\sqrt{a+bx+cx^2}\right)\,dx
```

where $R$ is a rational function in $x$ and in the quadratic radical. This extended `manualintegrate` to a general family of algebraic integrals that was previously not handled.

In the same PR, the existing pattern matching in `sqrt_quadratic_rule` was also improved, together with its early-stop conditions. This resulted in a significant performance improvement, reducing the execution time of both regular and slow tests by more than 25%.

#### 3. Implemented Chebyshev substitutions

In [PR #30161](https://github.com/sympy/sympy/pull/30161), Chebyshev substitutions were implemented. These make it possible to handle integrals of the form

```math
\int x^m\left(a+b x^n\right)^p\,dx
```

when at least one of the following quantities is an integer:

```math
p,\qquad \frac{m+1}{n},\qquad \frac{m+1}{n}+p
```

For these cases, the substitution can reduce the integral to a rational one and therefore, when the Chebyshev conditions are satisfied, produce an elementary antiderivative. Previously, some of these integrals were either left unevaluated or expressed in terms of Meijer G functions instead.

### Rational functions

#### 1. Improved the existing rational integration in `manualintegrate`

First, the existing rational integration in `manualintegrate` was improved. In [PR #30037](https://github.com/sympy/sympy/pull/30037), the pre-existing functions were first cleaned up and refactored, also adding support for degenerate `Piecewise` cases that were previously not handled correctly.

Then, support was extended to integrals of the form

```math
\int \frac{Ax+B}{(ax^2+bx+c)^n}\,dx,\qquad n\in\mathbb{Z}_{>0}
```

while previously `manualintegrate` mainly handled the case $n=1$. This allows more rational integrals to be solved directly and avoids expensive trigonometric substitutions in several cases, making the integration significantly faster. The pattern matching was also improved by extracting the coefficients of the quadratic denominator directly, avoiding unnecessary `expand` and `cancel` operations and fixing some previously unsupported cases such as a zero constant term in the numerator.


All these changes, together with the Euler substitutions, made it possible to remove and replace the deprecated `trig_substitution_rule` in [PR #30250](https://github.com/sympy/sympy/pull/30250), which, as highlighted in [issue #29895](https://github.com/sympy/sympy/issues/29895), had several problems. This further improved the performance of the `manualintegrate` module, preventing some integrals from getting stuck during integration.

#### 2. Added `ratint` as a fallback in `manualintegrate`

Since `manualintegrate` now includes several rationalizing substitutions, which make it possible to solve integrals that were previously left unevaluated, support for calling `ratint` as a fallback was added in [PR #30144](https://github.com/sympy/sympy/pull/30144). This allows rational integrals produced by these substitutions to be handled directly when the existing manual rules cannot proceed further.

#### 3. Improved `ratint` performance

In [PR #30321](https://github.com/sympy/sympy/pull/30321), a small change was introduced to significantly speed up `ratint` for several rational integrals. In particular, an obsolete option that forced polynomial computations to use the slower `EX` domain was removed, allowing SymPy to rely on its current domain inference instead. This can substantially reduce the integration time for expressions with symbolic coefficients.

### Trigonometric functions

#### 1. Improved `trig_powers_products_rule`

With [PR #30301](https://github.com/sympy/sympy/pull/30301), `trig_powers_products_rule` was significantly improved. This rule handles families of integrals involving products and powers of trigonometric functions, such as

```math
\int \sin(ax+b)^m\cos(ax+b)^n\,dx
```

and the corresponding families involving powers of `tan`/`sec` and `cot`/`csc`.

In particular, the pattern matching was generalized to support affine arguments and a wider range of powers, while invalid or unnecessary rewrites were removed. The rule was also extended to expand some trigonometric products into sums when this gives a simpler integration path, a transformation that was previously missing. In addition, it was moved outside `alternatives`, so these integrals no longer pass through expensive trigonometric expansions before reaching the specialized rule. This considerably improved both performance and output: for example, some already supported integrals went from about 1.15 s to 55 ms, while other cases that previously produced very large expressions or could even get stuck are now integrated quickly with much cleaner results.

#### 2. Implemented Bioche substitutions

With [PR #30323](https://github.com/sympy/sympy/pull/30323), Bioche substitutions were implemented and extended in `manualintegrate`. These make it possible to solve new families of rational trigonometric integrals of the form

```math
\int R\left(\sin(a_1x+b_1),\cos(a_1x+b_1),\ldots,\sin(a_nx+b_n),\cos(a_nx+b_n)\right)\,dx
```

where $R$ is a rational function and the trigonometric arguments have commensurable frequencies and phases. Many of these integrals were previously left unevaluated or could time out after expensive rewrites in `heurisch`.

The implementation normalizes the affine trigonometric arguments to a common frequency, expands multiple angles, and first tries the lower-degree Bioche substitutions, using the tangent half-angle substitution only as a fallback. It also supports one independent residual phase, which is rationally parametrized when necessary. Several optimizations were added to keep the expressions passed to `ratint` small: the affine argument is chosen to reduce the size of trigonometric expansions, cheaper parametrizations are preferred before the general half-angle substitution, and cases that would introduce excessively complex coefficient domains are rejected early. Together with the `ratint` domain improvements from [PR #30321](https://github.com/sympy/sympy/pull/30321), this substantially reduces the cost of rational integration for these expressions.

## Future work

Among the possible future improvements, a reorganization of the integration algorithms would be very useful. In particular:

- **Reorganizing the integration algorithms.** Currently, `manualintegrate` is much faster than `heurisch` at integrating rational functions of sine and cosine. This is because, after a failed attempt, `heurisch` retries the integration by rewriting functions such as `sin`, `cos`, and `cot` in terms of `tan`. These rewrites can become very expensive and, in some cases, cause the integration to stall for a long time. Moving these cases more systematically to `manualintegrate` could therefore further improve the integration pipeline.

- **Handling spurious discontinuities directly in `manualintegrate`.** At the moment, discontinuity corrections are applied afterwards, at a higher level in the integration code. A better approach would be to move this logic directly into the Bioche/Weierstrass substitution in `manualintegrate`, applying the correction described by David J. Jeffrey and Albert D. Rich in *The Evaluation of Trigonometric Integrals Avoiding Spurious Discontinuities* (1994). In this way, the correction would be performed exactly where the discontinuity is introduced, rather than as a later heuristic patch. This problem and a possible implementation are discussed in [issue #30084](https://github.com/sympy/sympy/issues/30084).

- **Extending the new rules to hyperbolic functions.** Finally, the Bioche substitutions and the trigonometric reductions implemented in `trig_powers_products_rule` could be implemented in an equivalent form for hyperbolic functions, extending the same approach to a new family of integrals.