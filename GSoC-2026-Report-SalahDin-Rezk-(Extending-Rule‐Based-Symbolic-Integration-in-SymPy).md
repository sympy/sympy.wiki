## Project overview

This project extended `manualintegrate` with a focus on special functions: error functions, Fresnel integrals, exponential and logarithmic integrals. Correctness bugs and hangs that turned up along the way got fixed too. Some of this work had already started before GSoC, with the first rules for `erf` in integration by parts in [PR #27839](https://github.com/sympy/sympy/pull/27839), [PR #27862](https://github.com/sympy/sympy/pull/27862) and [PR #27863](https://github.com/sympy/sympy/pull/27863).

The initially proposed timeline started with refactoring the code into a more well-designed architecture. However, at the time it was rather difficult due to my lack of fluency in the codebase. Additionally, it was not obvious how **exactly** should be the new architecture. Nevertheless, as it became more apparent what, why, and where should we refactor, it was carried out at the end of my work.

## My contributions

### Error and special functions in integration by parts

`manualintegrate` picks which factor of a product to integrate (`dv`) and which to differentiate (`u`) using a LIATE-style heuristic. Before GSoC, `erf` and its relatives were essentially invisible to this heuristic, so whole families of integrals were left unevaluated even though `manualintegrate` already had the pieces needed to solve them:

$$
\int \text{erf}(ax+b)\sin(cx+d) dx, \qquad \int \text{Ei}(ax+b)\log(cx+d) dx.
$$

Once GSoC started, this same family of rules kept surfacing regressions and gaps as more integrals were tried against it:

- Products of a Gaussian with a transcendental factor, such as

$$
\int \ln(ax)e^{bx^2+c} dx
$$

  regressed once `special_error_functions` was added to `liate_rule`: integration by parts started picking a `u` whose sub-integral introduced a *different*, unrelated special function instead of making progress, so the recursion into that sub-integral could not resolve. [PR #29959](https://github.com/sympy/sympy/pull/29959) rejects any `u` whose sub-integral introduces a special function not already present in the original integrand. `manualintegrate` on its own still leaves

$$
\int \frac{\text{erf}(x\sqrt{b})}{x} dx
$$

  unresolved, but the fix lets it stop there cleanly instead of looping; the top-level `integrate()` then delegates that residual to Meijer G integration, which does have a closed form for it in terms of a hypergeometric function, so the whole integral now evaluates.

- Products of a polynomial with an exponential and an error function, such as

$$
\int p(x) e^{ax+b} \text{erf}(cx+d) dx
$$

  carries out substeps involving a product of two exponentials sharing a base but not an exponent,

$$
\int x^\gamma k^{\alpha x^2}k^{\beta x} dx.
$$

  These integrals were invisible to `heurisch` because `exp(-x**2)*exp(x)` was never folded into a single `exp(-x**2+x)`. [PR #29960](https://github.com/sympy/sympy/pull/29960) generalizes the exponent-combining preprocessing, `powsimp_rule` (since renamed `combine_power_rule`), to the family `f(x)*k**(a*x**2) k**(b*x)`, combining it into `f(x)*k**(a*x**2+b*x)` before the residual is handed off to heuristic Risch integration.

- Integrating a special function on its own,

$$
\int \text{erf}(ax+b) dx, \qquad \int \text{Ci}(ax+b) dx
$$

  already worked at the top level through `integrate`. [PR #29963](https://github.com/sympy/sympy/pull/29963) makes `manualintegrate` itself treat `erf`, `erfc`, `erfi`, the Fresnel integrals, `Ci`, `Chi`, `Si`, `Shi`, `Ei` and `li` the same way it already treats `log` and inverse trig functions (`dv = 1`). No delegation is needed here; the point is for `manualintegrate` to resolve these steps itself when they occur nested inside a larger by-hand derivation.

- Triple products with an extra polynomial factor, such as

$$
x^n e^{ax^2+b}\ln(x), \qquad x^n\sin(ax^2+b)\ln(x), \qquad x^n\cos(ax^2+b)\ln(x); \qquad n \in \mathbb{Z}
$$

  were unreachable because `parts_rule` only pattern-matched the whole expression i.e. the exact expression tree, not subexpressions i.e. parts of the expression tree. [PR #29988](https://github.com/sympy/sympy/pull/29988)  adds a `pull_out_dv` rule that, ahead of the ordinary LIATE choice, pulls `x*f(...)` out as `dv` instead of `f(...)` alone, for example `x*exp(-x**2)` instead of `exp(-x**2)`. This is helpful because we know in fact how to integrate `x*exp(-x**2)`, which for these cases will result in a terminating integration by parts in contrast to `exp(-x**2)`. As such, this rule only matches for `f(x**2)` instead of generic `f(x)`.


- `manualintegrate` had no rule at all for the polygamma function (digamma being `polygamma(0, x)`), so

$$
\int \psi^{(n)}(x)dx, \qquad \int \log\Gamma(x)\,dx
$$

  are unevaluated. [PR #30417](https://github.com/sympy/sympy/pull/30417) adds a direct rule

$$
\int \psi^{(n)}(x)dx = \psi^{(n-1)}(x),
$$

  and extends integration by parts to take `u` algebraic and `dv=polygamma`:

$$
\int x\psi^{(n)}(x)dx = x\psi^{(n-1)}(x) - \psi^{(n-2)}(x).
$$

  Extending this to `loggamma` itself wasn't possible: SymPy's rewrite system loops `loggamma` back to itself instead of expressing it in terms of `polygamma`, so that half of the issue is still open.

### Owen's T function and the SkewNormal distribution

Integrals of the form

$$
\int e^{-x^2} \text{erf}(ax) dx
$$

have a closed form in terms of Owen's T function, `T(h,a)`, which SymPy did not implement at all. This was solved in two steps:

- [PR #30137](https://github.com/sympy/sympy/pull/30137) added `owens_t` to `sympy.functions.special.error_functions`.

$$
    T(h, a) = \frac{1}{2\pi} \int_{0}^{a} \frac{e^{-\frac{1}{2}h^2(1+t^2)}}{1+t^2} dt
$$

- [PR #30143](https://github.com/sympy/sympy/pull/30143), depending on the former, added an `OwenTRule` to `manualintegrate` implementing

$$
\int e^{-x^2} \text{erf}(ax) dx = -2\sqrt{\pi} T\left(\sqrt{2}x, a\right) + C
$$

- Special-function integrals whose closed form only holds for a nonzero leading coefficient, such as

$$
\int e^{t + x^2 y + xz} dx
$$

  assumed `y != 0` and returned the generic result even when $y$ could be zero, instead of a `Piecewise`. [PR #30165](https://github.com/sympy/sympy/pull/30165) extends the special-function rule with degenerate branches: when $y=0$ it recurses into the now-linear reduced case instead of dividing by it. This is a correctness fix inside the rule itself.

- [PR #30312](https://github.com/sympy/sympy/pull/30312) updated the `owens_t` test cases for the extended `Piecewise` conditions from the two PRs above.

- `owens_t` also turned out to be the prerequisite for a distribution `sympy.stats` was missing:

$$
F(x) = \Phi(x) - 2 T(x\;\alpha)
$$

is the CDF of the skew-normal distribution, so [PR #30304](https://github.com/sympy/sympy/pull/30304) added `SkewNormal` to `sympy.stats`, with an elementary `pdf` (in terms of `erf`/`exp`, following `NormalDistribution`) and a `_cdf` in terms of `owens_t`.

### Trigonometric and exponential integrals

- Products of an exponential with trig functions whose argument is quadratic, such as

$$
\int e^{\alpha x^2+\beta x}\sin(ax^2+bx+c)\cos(dx+e) dx
$$

hung indefinitely without returning any solution even though existing rules should be able to target it. `trig_cmplx_exp_rule` needed to rewrite the trig factors as complex exponentials, but its pattern only matched linear trigonometric arguments, so it never fired on a quadratic argument, and the solver kept retrying other rules forever. [PR #30079](https://github.com/sympy/sympy/pull/30079) extends the detection logic to quadratic arguments, so `manualintegrate` now returns a real-valued result in terms of `erfi` directly. This PR was actually later reverted because it slowed down some cases in the test suite significantly. Hence, it was essential to find a way to speed up such slow integrals, which was later done in the aforementioned rearchitecture.

- Rules for polynomials times trig functions with a quadratic phase, such as

$$
\int p(x)\sin(q(x)) dx, \qquad \int p(x)\cos(q(x)) dx, \qquad \int p(x)\sin(q(x))\cos(r(x)) dx;
$$

  where `p`, `q`, and `r` are polynomials and `q`, `r` are utmost of the 2nd degree. By completing the square and reusing `CompleteSquareRule` and together with a new `pull_out_dv` integration-by-parts heuristic, it is possible to solve only the single trigonometric function integrands. Adding trigonometric product-to-sum identities and double-angle identities solve the two or more integrands. [PR #30065](https://github.com/sympy/sympy/pull/30065) implemented this. However, it was found that some integrals halt forever because of infinite regression onto the same subintegrals. Therefore, a cache memoization for subexpressions was needed, yet the current architecture made this hard to carry out, or at least hard to without employing global variables (as mentioned before, architecturally unsound). As such, it was closed and rewritten on top of the new solver architecture.

### Improving u-substitution

- Extending `find_substitutions` to solve a linear candidate substitution `u=a*x+b` for `x` and back-substitute when the substituted integrand still contains `x`, turning integrals such as

$$
\int \frac{e^{x}}{ax+b} dx
$$

  into a solvable `e**((u-b)/a)/u`. Such change overgeneralizes easily to integrals that do not necessarily need it, and to avoid such behaviour we need to try to integrate the substitutions that produces the least number of expression operations, hence optimizing the selection. [PR #30001](https://github.com/sympy/sympy/pull/30001) implemented this. However, due to the aforementioned overgeneralizability many integrals became exponentially slower (as they get more complicated and as the number of substeps increase) that they timed out in the test suite. The only viable method to solve this exponential slowdown was to limit branching of `alternatives` node to avoid redundant work. And again, due to the architecture limitations, this had to get implemented in the new solver architecture.

- Recognizing `W(x)` (`LambertW`) itself as a valid substitution target: `manual_subs` in `substitution_rule` never tried `u=W(x)`, so integrals such as

$$
\int p(x)W(x)dx, \qquad \int \frac{p(x)}{W(x)^n}dx, \qquad \int \frac{p(x)}{W(x)+y}dx,
$$

  with `p` a polynomial and `n` is an integer, were left unevaluated. [PR #30416](https://github.com/sympy/sympy/pull/30416) extends the substitution search to try it. SymPy's simplifier cannot yet reduce `W(x)*e**W(x)=x`, so some intermediate results come out unsimplified compared to what `heurisch` would give directly, though this doesn't change `integrate()`'s final answer since `heurisch` already runs before `manualintegrate` for these cases while extending solutions to integrals `heurisch` cannot tackle.

### `manualintegrate` new stateful solver generator-based architecture

- This is where the attempt at rearchitecting `manualintegrate` actually started, well before there was any clear vision of what the new design should look like. Rather than a rewrite, the first instinct was to poke at the existing `alternatives` combinator directly to see whether it could be made to prune its exhaustive search cheaply. [PR #29958](https://github.com/sympy/sympy/pull/29958) reordered candidate rules with a weighted best-first (beam) search instead of source-code order; [PR #29964](https://github.com/sympy/sympy/pull/29964) replaced `alternatives` with sequential `do_one` dispatch that stops at the first result without a `DontKnowRule`. Both measurably cut runtime, but review on the latter found a concrete case, `(x+1)*Ei(x)`, where stopping early actually returned a less complete answer than exhaustive search would have. That was the point it became clear the problem wasn't the search heuristic: pruning the search safely needs the solver to track, per goal, what has already been tried and how good it was, state the old recursive-call combinator never kept, and no amount of tuning `alternatives` from the outside could add that. Neither PR was merged as such.

- [PR #30043](https://github.com/sympy/sympy/pull/30043) added a `branch` flag that makes the exhaustive `alternatives`/`substitution_rule` branching optional, defaulting to off outside `integral_steps`'s public API. Benchmarked on `test_manual.py`, this cut the fast suite from 39.9 s to 27.3 s (**1.46x faster**) and the slow suite from 198.0 s to 57.4 s (**3.45x faster**), with no loss of coverage. However, it was not merged because it needed to use global variables with thread-safe `ContextVar`, which is architecturally not sound. Therefore, it was obvious we needed to work on a more general architecture design.

- Two design prototypes explored how far to take this, both discussed in [issue #30087](https://github.com/sympy/sympy/issues/30087).

  [PR #30195](https://github.com/sympy/sympy/pull/30195) `[PROTOTYPE]` reworked loop detection and by-parts bookkeeping into an AND-OR hypergraph with an `AO*`-style search. Each canonical goal moves between `OPEN`, `SOLVED`, and `FAILED`; if a recursive `solve()` call reaches a goal already on the current `open_path`, that path fails without touching the goal's overall status, so the solver tries another candidate rule instead of looping forever:

  ![AND-OR search goal states and cycle guard](https://github.com/user-attachments/assets/2b9faa34-85d7-4044-9c99-ba321618c51b)

  [PR #30261](https://github.com/sympy/sympy/pull/30261) `[PROTOTYPE]` went further, replacing the whole combinator pipeline with a goal-directed `Rule`/`Proposer`/`ManualSolver` system. A goal enters the solver as an `IntegralInfo(f, x)`, proposers generate a list of candidate `Rule`s (an OR-branch), and `ManualSolver.solve()` tries each one, recursively solving its subgoals (an AND-branch), before a winning rule's `eval()` combines them into the result:

  ![Manual integration solver pipeline](https://github.com/user-attachments/assets/3ef1ec3d-42cf-4a18-8884-235f6a32d3a1)

  Subgoals didn't all have to be declared upfront either: a rule could expand incrementally as earlier subgoals resolved. For `x*sin(x)`, `PartsRule` first declares only `v_goal = sin(x)` as a subgoal; once that resolves to `-cos(x)`, `expand()` computes the second subgoal `du*v` and hands it back, and only once both are resolved does `eval()` combine them into `uv - integrate(du*v)`:

<p align="center">
<img height="500" alt="PartsRule dynamic subgoal expansion for x times sin(x)" src="https://github.com/user-attachments/assets/d34224b9-3ef3-4a70-8d35-17bd3a5f6925" />
</p>

- The aforementioned architectures were "correct" but insanely invasive. They required deep rewrites of the current conceptual model, can cause regressions, and would make it hard to merge pre-refactor work. So instead Francesco proposed a generator-based architecture that uses `yield` statements to send back the subintegrals to a main manual integrator class that drive steps conditionally. [PR #30311](https://github.com/sympy/sympy/pull/30311) (merged) carried that design through to completion. `manualintegrate` now runs on an explicit `IntegrationSolver` with a bounded `max_depth`, memoization keyed by canonicalized goals, and an opt-in `branch` mode, replacing the old combinator pipeline. Its state is a single small class:

<p align="center">
  <img height="400" alt="IntegrationSolver class diagram" src="https://github.com/user-attachments/assets/2460c330-2188-4b0a-8f5e-f5ced83e24ff" />
</p>

  `solve(integrand, symbol)` is the entry point everything else calls back into: it hashes the integrand into a cache key, returns early on a cache hit, refuses to recurse past `max_depth`, refuses to re-enter a goal already in `_active` (the cycle guard), and only then actually runs the rule strategy, memoizing the result unless the subtree was starved by the depth budget:

<p align="center">
  <img height="800" alt="IntegrationSolver.solve() flowchart" src="https://github.com/user-attachments/assets/e0d4be3b-ab66-499f-905f-d0c9625e1932" />
</p>

  Collapsing that flowchart down to just the states a goal passes through gives the same lifecycle as the earlier AND-OR prototype, but now backed by concrete fields on `IntegrationSolver` instead of module-level globals: a goal moves from `Not started` to `Active` while it's in `_active`, and from there to `Solved` (cached in `_solved`) or `Unsolved` (left out of the cache) once its subtree is starved, a depth or cycle limit is hit, or a later cache hit resolves it without ever running:

<p align="center">
  <img height="600" alt="IntegrationSolver goal-state FSM" src="https://github.com/user-attachments/assets/dfd0c368-840d-4d90-b0de-611aee690992" />
</p>

- Adopting this architecture opened the door to fixing several long-standing bugs at once ([#30223](https://github.com/sympy/sympy/issues/30223), [#30087](https://github.com/sympy/sympy/issues/30087), [#30014](https://github.com/sympy/sympy/issues/30014), [#30064](https://github.com/sympy/sympy/issues/30064), [#30070](https://github.com/sympy/sympy/issues/30070), [#30071](https://github.com/sympy/sympy/issues/30071), [#29999](https://github.com/sympy/sympy/issues/29999)) on the new PR. It took four rounds of review, each improving it ever so slightly, including a differential test against 14,613 RUBI integrals: the new architecture solved them in 6,730 seconds of CPU time against 9,027 seconds on the old one, 1.34x faster, with only one remaining timeout instead of seven. The project's ASV benchmark suite, comparing master (`481e67f7`) against the PR (`406f4e59`), shows the same pattern in more detail:

  | Integral | Order / family | Before | After | Improvement |
  |---|---|---|---|---|
  | $x^n\cos(x)e^{x/4}$ | $n=2$ | 274±3ms | 139±1ms | 1.97x faster |
  | $x^n\cos(x)e^{x/4}$ | $n=3$ | 381±2ms | 173±1ms | 2.20x faster |
  | $e^x\cos(x^2)^n$ | $n=2$ | 13.0±0.2ms | 463±3ms | 35.6x slower |
  | $e^x\cos(x^2)^n$ | $n=3$ | 13.0±0.2ms | 715±8ms | 55.0x slower |
  | $e^x\cos(x^2)^n$ | $n=4$ | 15.1±0.1ms | 935±20ms | 61.9x slower |
  | $x\,P_n(2x+1)$ | Chebyshev T | 48.8±0.2ms | 97.5±0.5ms | 2.00x slower |
  | $x\,P_n(2x+1)$ | Chebyshev U | 37.7±0.1ms | 82.1±0.4ms | 2.18x slower |
  | $x\,P_n(2x+1)$ | Jacobi | 51.3±0.1ms | 105±0.8ms | 2.05x slower |
  | $P_n(x)$ | Associated Laguerre | 77.0±1μs | 211±7μs | 2.74x slower |
  | $P_n(x)$ | Chebyshev U | 222±3μs | 337±10μs | 1.52x slower |
  | $P_n(x)$ | Gegenbauer | 142±10μs | 272±10μs | 1.92x slower |
  | $P_n(x)$ | Hermite | 73.7±0.6μs | 202±9μs | 2.74x slower |
  | $P_n(x)$ | Laguerre | 74.5±0.6μs | 202±4μs | 2.71x slower |
  | $P_n(x)$ | Legendre | 88.3±3μs | 234±2μs | 2.65x slower |

  | Integral | Before | After | Improvement |
  |---|---|---|---|
  | $\mathrm{Chi}(x)\mathrm{Shi}(x)$ | 1.31±0.01s | 522±6ms | 2.51x faster |
  | $\mathrm{Ci}(x)\mathrm{Si}(x)$ | 908±3ms | 419±3ms | 2.17x faster |
  | $\mathrm{Ei}(x)\mathrm{Shi}(x)$ | 9.22±0.04s | 623±7ms | 14.8x faster |
  | $\mathrm{Ei}(x)\mathrm{Si}(x)$ | 43.5±0.03s | 1.08±0.01s | 40.3x faster |
  | $\mathrm{erf}(x)\log(x)$ | 2.16±0.01s | 196±3ms | 11.0x faster |
  | $x(\cos(x^2)+1)e^{\cos(x^2)}\sin(x^2)$ | 854±10ms | 58.7±1ms | 14.5x faster |
  | $x^3(x^4+1)^2 e^{-x^4}$ | 1.28±0.01s | 135±3ms | 9.48x faster |

  Most of the table is dominated by two changes landing together: `branch` defaulting to off (so `alternatives` and `substitution` no longer explores every candidate) and the new per-goal memoization caching sub-integral results instead of recomputing them. That's what drives the cyclic integration by parts, special functions, and substitution search rows down by 2 to 50 times. The two exceptions seemingly regressions but aren't: `OrthogonalPoly` cases were already fast (tens of microseconds to milliseconds) and simply absorb the fixed per-call overhead of the new solver more visibly than slower cases do, and `ExpTrigPow` only looks 35 to 62 times slower because on master those integrals weren't evaluated at all, they failed fast (13 to 15ms) with a `DontKnowRule`, while the new architecture actually solves them, at an actual but real cost.

### Testing and maintenance

- All PRs mentioned had unit tests for the range of cases they cover.

- [PR #129](https://github.com/sympy/sympy_benchmarks/pull/129) on `sympy_benchmarks` (merged) added the `manualintegrate` benchmark suite used for the ASV table above: ten classes, deliberately heavier and more adversarial than the corresponding unit tests, targeting distinct parts of the rule dispatcher (cyclic-parts IBP, high trig powers, symbolic quadratic denominators forcing full `Piecewise` branching, special-function products via nested IBP, all eight orthogonal polynomial families at symbolic degree, substitution-search stress cases, and more), each with a `teardown` that differentiates the result back against the integrand so a fast but wrong answer can't pass without notice.

- [PR #30042](https://github.com/sympy/sympy/pull/30042) added structured debug tracing through every `AtomicRule` and `RewriteRule`, needed to make sense of deeply nested rule calls once regressions started showing up in the rewrite above.

- [PR #30044](https://github.com/sympy/sympy/pull/30044) removed `XFAIL` markers from tests that were passing again after the fixes above, closing four stale issues ([#14709](https://github.com/sympy/sympy/issues/14709), [#7147](https://github.com/sympy/sympy/issues/7147), [#26808](https://github.com/sympy/sympy/issues/26808), [#21057](https://github.com/sympy/sympy/issues/21057)).

## Abandoned work

Not everything attempted made it into `master`. Each PR had its own unique reasons for why it did not fit.

### New rules

- **Dilogarithm support** ([PR #28370](https://github.com/sympy/sympy/pull/28370)) extended partial fraction integration to produce dilogarithm results.

$$
\int \frac{\log(a-bx^n)}{x} dx = \log(a)\log(|x|) - \frac{\text{Li}_2(\frac{bx^{n}}{a})}{n}
$$

My code turned out to be poorly implemented: a more general implementation, partial-fraction handling plus a dedicated `DilogRule`, was later contributed independently in [PR #29654](https://github.com/sympy/sympy/pull/29654) by Eduardo (a fellow GSoC contributor this year), superseding it. Nevertheless, even that work was not merged for a number of reasons concerning branch-cut correctness, performance, and architecture.

- **Perfect-square radicands** ([PR #30258](https://github.com/sympy/sympy/pull/30258)) added a rule for

$$
\int \frac{H(z)}{\sqrt{G(z)}} dz; \quad z \in \mathbb{C},
$$

using the square-free factorization of `G`

$$
G(z) = F(z)^2 R(z),
$$

and the fact that

$$
\frac{d}{dz} \frac{F(z)\sqrt{R(z)}}{\sqrt{G(z)}} = 0,
$$

to simplify the integrand into a known form. Review found it raised `PolynomialError` on radicands with reciprocal symbolic coefficients; the fix wasn't ready in time, so the rule was dropped from the merged code and the PR closed pending a follow-up rewrite.

### Reimplementation of outside integrators

- **Singularity function and Dirac delta rules** ([PR #29867](https://github.com/sympy/sympy/pull/29867)) added a rule for `SingularityFunction`/`Heaviside` and extended `DiracDelta` handling.

$$
\int \theta(x) dx, \quad \int \delta (x) dx, \quad \int \langle x-a \rangle^n dx
$$

Unrelated `doc/` doctest failures surfaced during CI and were never chased down. Main goal was to decrease dependency on external `deltaintegrate` such that `manualintegrate` can make better use of other u-sub/ibp rules in combination with such rules. It was decided that it is better to abandon this because such discontinuous functions do not behave nicely with the current rules and it would result in wrong definite integrals.

- **`sin(ax+b)**n*cos(ax+b)**m`** ([PR #29894](https://github.com/sympy/sympy/pull/29894)) started as a more performant implementation of `trigintegrate`, yet it quickly grew to also cover powers and products of `sin`/`cos` with an affine argument. Review showed the existing `trig_powers_products_rule` already covered the same integrals more generally, in a style that composes with other rules instead of RUBI style, so it was closed in favor of fixing that rule instead, tracked in [issue #30290](https://github.com/sympy/sympy/issues/30290). Eduardo picked that effort up and merged it in [PR #30301](https://github.com/sympy/sympy/pull/30301).

$$
\int \sin(x)^n \cos(x)^m dx
$$

| Case | Result |
|---|---|
| $n$ odd | $\displaystyle -\sum_{k=0}^{s}(-1)^k\binom{s}{k}\frac{\cos^{m+2k+1}(x)}{m+2k+1}+C$ |
| $m$ odd | $\displaystyle \sum_{k=0}^{r}(-1)^k\binom{r}{k}\frac{\sin^{n+2k+1}(x)}{n+2k+1}+C$ |
| $n$ and $m$ both even | $\displaystyle A_0 x+\sum_{j=1}^{r+s}A_j\frac{\sin(2jx)}{2j}+C$ |
| otherwise (non-integer $n$, $m$) | $\displaystyle \frac{\cos^{m-1}(x)\cos^2(x)^{\frac{1}{2}-\frac{m}{2}}\sin^{n+1}(x) {}_2F_1\left(\frac{1-m}{2},\frac{n+1}{2};\frac{n+3}{2};\sin^2(x)\right)}{n+1}$ |

where

$$
A_j = \frac{1}{2^{2r+2s}}\sum_{a=0}^{r}\sum_{b=0}^{s}(-1)^b\binom{r}{a}\binom{s}{b}\left[\binom{a+b}{\frac{a+b-j}{2}}+\binom{a+b}{\frac{a+b+j}{2}}\right].
$$

The current works do not include the hypergeometric formula yet, as it causes some definite integrals to collapse to zero because of branch cuts. Future work may be able to tackle this case.

### Misc

- **RUBI test suite** ([PR #30174](https://github.com/sympy/sympy/pull/30174)) imported the roughly 10,000-case Rubi integration test corpus into `sympy/integrals/tests/`. Given the number and size of the added files, this was judged better suited to a separate repository than to SymPy's own test tree, and was closed for that reason. Francesco (mentor) continued this work in another branch, [PR #30197](https://github.com/sympy/sympy/pull/30197). He noted that SymPy **will never** be able to pass the whole RUBI test tree, so instead we should use it as a survey for every a couple of major development points.

- **Removing `factor()` from the top-level integrator** ([PR #30263](https://github.com/sympy/sympy/pull/30263) and [PR #30308](https://github.com/sympy/sympy/pull/30308)) targeted `integrate()`'s internal `factor()`/`factor_terms()` calls, which pre-emptively factor the integrand before handing it to the integrators, affecting which rule can match and, for radicands, which changed branch behaviour in the complex domain. #30263 patched a specific regression this caused for radicals, but review concluded the calls should be removed altogether rather than patched around; #30308 then removed all three `factor()` calls in `Integral.doit()`, which surfaced a further, unresolved correctness question about nested integrals that are constant in an outer variable. This work seemed to introduce regressions without really offering solutions to the targeted issues. Neither PR merged, and the question got tracked in [issue #30382](https://github.com/sympy/sympy/issues/30382).

```python
In [1]: integrate(sqrt(144*sin(x)**4*cos(x)**2 + 144*sin(x)**2*cos(x)**4), (x, 0, pi/6))
Out[1]: 3/2

In [2]: integrate(12*sqrt(sin(x)**4*cos(x)**2 + sin(x)**2*cos(x)**4), (x, 0, pi/6))
Out[2]:
   π
   ─
   6
   ⌠
   ⎮    ___________________
   ⎮   ╱    2         2
12⋅⎮ ╲╱  sin (x) + cos (x) ⋅│sin(x)│⋅│cos(x)│ dx
   ⌡
   0
```

## Side projects

Two personal tools, outside the `sympy/sympy` repository, grew out of debugging needs during this project.

**[sympy_integral_steps_graph](https://github.com/salastro/sympy_integral_steps_graph)** is a script that turns the nested `Rule` objects returned by `integral_steps`, or a saved `repr()` of one, into a Graphviz tree, optionally rendered as SVG/PNG/PDF or exported as Mermaid/JSON. `manualintegrate`'s rule trees are otherwise only readable as deeply nested `repr()` text, which becomes unmanageable a few levels of substeps in. This tool made it much faster to see which sub-rule was failing or producing a bad substitution while working on the rule and architecture changes above. It turned out to be genuinely useful, and it's still the tool used to inspect rule trees for debugging.

**[sympy_integral_steps_reorder_opt](https://github.com/salastro/sympy_integral_steps_reorder_opt)** is a statistical (Optuna/TPE) search over the argument order of the five `do_one(...)` call sites in `manualintegrate.py`, following up on a note left in [PR #29958](https://github.com/sympy/sympy/pull/29958) that rule order affects which rule wins and how much work `do_one`'s short-circuiting does. It's a proper harness: AST-based site location so it survives edits to the file, a staged correctness gate (doctests, then the fast test subset, then the full suite) before any timing is trusted, hard per-trial timeouts, and a pinned `PYTHONHASHSEED` for reproducible trials, all built to search for a wall-clock-optimal ordering of `test_manual.py`. In the end, the search did not yield any significant results. It was unclear whether this was because the optimizer design was not suitable for the targeted problem or whether because such changes introduce no significant speedups.

## Bugs found

While extending `manualintegrate`, the following gaps and bugs in integration were found and reported. These remain open.

- [#29836](https://github.com/sympy/sympy/issues/29836): `integrate(sin(x)**n*cos(x)**m, x)` stalls for symbolic integer exponents.
- [#29882](https://github.com/sympy/sympy/issues/29882): `sin(x)**n * cos(x)**m` is not integrated for non-integer exponents, despite having an elementary or hypergeometric antiderivative.
- [#30136](https://github.com/sympy/sympy/issues/30136): `integrate(ln(1+exp(2*x)), x)` leaves a residual unevaluated integral instead of a closed form.
- [#30163](https://github.com/sympy/sympy/issues/30163): `integrate(1/sqrt(-z*sin(x)**2), x)` unevaluated.
- [#30167](https://github.com/sympy/sympy/issues/30167): `integrate(x/(exp(x)-1), x)` unevaluated.
- [#30260](https://github.com/sympy/sympy/issues/30260): `integrate(x/sin(x), x)` unevaluated.
- [#30374](https://github.com/sympy/sympy/issues/30374): `integrate(1/sqrt(x+1/x), x)` unevaluated, even though rationalizing the radicand reduces it to a solvable form.

## Future work

- One of the main points of the original proposal were to tackle post-processing and integral result normalization. Currently tracked in [issue #30375](https://github.com/sympy/sympy/issues/30375). My suggested approach for such problem under the new architecture is to introduce a new generator `RuleFlag`, then `IntegrationSolver` keeps track of such flags in `self.flags` that gets returned to `manualintegrate` through `self.get_flag` method for it to perform the post-processing normalization accordingly.

  ![RuleFlag and IntegrationSolver class relationship](https://github.com/user-attachments/assets/6ddb4113-b353-4ae7-979b-7b30513e1169)

  ![RuleFlag data flow from a rule through IntegrationSolver to the caller](https://github.com/user-attachments/assets/c7a5efb1-b032-4913-8c32-cce70abe7e7f)

  This is intended to avoid the current ad-hoc factoring `erf(x)*sin(x)`-style expanded products back together that could miss some cases and target irrelevant ones. It is more robust to **only** fire some specific post-processing normalization on rule calls (`trig_cmplx_exp_rule` in this case).

- **Continuing the implementation of abandoned work,** [PR #30311](https://github.com/sympy/sympy/pull/30311) replaced the core combinator pipeline, but `perfect_square_radicand_rule` had to be dropped for a `PolynomialError` regression, `trigintegrate` still can't be removed without breaking a handful of `Piecewise`-related tests.

- **Removing `factor()`/`factor_terms()` from `Integral.doit()`.** As discussed in [issue #30382](https://github.com/sympy/sympy/issues/30382), the top-level `integrate()` still pre-factors the integrand in a few places, which changes which rule matches and can affect correctness for radicals in the complex domain. A clean removal is blocked on a handful of tests, and on correctly computing inner integrals that are constant with respect to an outer integration variable.

- **The special-function integrals still open.** Several of the issues above (`x/sin(x)`, `1/sqrt(x+1/x)`, loggamma) have a known reduction to a solvable form but no rule implementing it yet.

- **Rule ordering is still probably not optimal.** It could be more useful to use the RUBI survey coverage as a loss function instead of time taken on the test suite for "statical rule reordering".

## References

- Baader, F., & Nipkow, T. (1998). *Term rewriting and all that*. Cambridge University Press.

- Brychkov, Y. A., & Savischenko, N. V. (2015). Some properties of the Owen T-function. *Integral Transforms and Special Functions*. Advance online publication. <https://doi.org/10.1080/10652469.2015.1111889>

- Fitting, M. (1996). *First-order logic and automated theorem proving* (2nd ed.). Springer.

- National Institute of Standards and Technology. (2010). *NIST digital library of mathematical functions*. Retrieved September 5, 2026, from <https://dlmf.nist.gov>

- Ng, E. W., & Geller, M. (1969). A table of integrals of the error functions. *Journal of Research of the National Bureau of Standards, Section B: Mathematical Sciences, 73B*(1). <https://nvlpubs.nist.gov/nistpubs/jres/73b/jresv73bn1p1_a1b.pdf>

- Rich, A., Scheibe, P., & Abbasi, N. M. (2018). Rule-based integration: An extensive system of symbolic integration rules. *Journal of Open Source Software, 3*(32), 1073. <https://doi.org/10.21105/joss.01073>

- Weisstein, E. W. (1999). *Wolfram MathWorld*. Wolfram Research. Retrieved September 5, 2026, from <https://mathworld.wolfram.com>