# GSoC 2026 Application — Meer Patel
## Improving SymPy's Limits, Series and Solvers

**Name:** Meer Patel  
**University:** Nirma University, Ahmedabad, India  
**Degree:** B.Tech in Electrical Engineering, Minor in Data Science (3rd Year)  
**Email:** meerpatel1314@gmail.com  
**GitHub:** [TheMS1314](https://github.com/TheMS1314)  
**Project Size:** Large (350 hours)  
**Timezone:** IST (UTC+5:30)

## About Me

I'm a third-year Electrical Engineering student from Ahmedabad with a minor in Data Science. I have been obsessed with mathematics and physics since childhood — not because of school, but because I genuinely find them beautiful. When I first encountered symbolic computation, it immediately felt like the place where both come alive together: a system that doesn't approximate, it reasons. That's what pulled me into SymPy.

Outside of university, I spend most of my time building ML and DL systems, studying LLMs and autonomous agents, and contributing to open source. My long-term goal is to build systems that are mathematically rigorous and practically impactful — and SymPy is one of the most direct embodiments of that goal I've found.

## Technical Background

Python is my main language. I've built end-to-end ML pipelines — a multi-class chest disease detection system using DenseNet/ResNet with Grad-CAM explainability, an electricity demand forecasting model, a transmission line fault detection classifier, and full-stack web applications. I understand how Python works under the hood — metaclasses, descriptors, the data model — not just how to use it.

My favourite SymPy feature is the limit function — specifically the fact that it uses the Gruntz algorithm to compute exact symbolic limits, not numerical approximations:
```python
from sympy import *
x = symbols('x')
limit((exp(x) - 1 - x - x**2/2) / x**3, x, 0)  # 1/6
limit(exp(-1/x**2), x, 0)  # 0
f = Piecewise((1, x < 0), (-1, True))
limit(f, x, 0, '+')  # -1
limit(f, x, 0, '-')  # 1
```

## SymPy Contributions

| PR | Title | Status |
|---|---|---|
| [#29538](https://github.com/sympy/sympy/pull/29538) | Fix directional limits of Piecewise at discontinuities | Open — 44/44 CI checks passing |
| [#29501](https://github.com/sympy/sympy/pull/29501) | Add type annotations to sympy/solvers/deutils.py | Open — reviewer feedback addressed |
| [#29440](https://github.com/sympy/sympy/pull/29440) | Add test for solving polynomial system with rational conversion | Closed |

### PR #29538 — Piecewise Limits Fix (Primary Contribution)

This PR fixes three open issues (#27236, #23836, #26313) by correcting a bug in `Piecewise._eval_as_leading_term` where the `cdir` parameter was completely ignored. I traced the bug five layers deep: `limit()` → `Limit.doit()` → `leadterm()` → `as_leading_term()` → `_eval_as_leading_term()`. The fix uses `Rational(1, 10000)` as a test point rather than `S.One`. All 241 tests pass with 44/44 CI checks green.

### PR #29501 — Type Annotations for solvers/deutils.py

Added proper type annotations to `_preprocess`, `ode_order`, and `_desolve`. Rather than suppressing mypy errors with `type: ignore`, I investigated each error properly — fixing the `AppliedUndef` Sphinx reference issue by adding it to `nitpick_ignore` in `conf.py`, resolving `retdict` type declarations, and pre-declaring variables to eliminate `UnboundLocalError`. Responded to detailed feedback from core developer Oscarbenjamin.

## The Project

### Stream 1 — Limits and Series

- Extend PR #29538 to handle `And`/`Or` compound conditions, symbolic boundary points, and nested Piecewise expressions
- Fix `_eval_nseries` for Piecewise to respect direction of approach
- Fix limits with `positive=True`/`integer=True` symbolic assumptions (issue #22893)
- Systematic fix of limits returning `nan` or `NotImplementedError` incorrectly — 5–8 open issues
- Limits involving special functions (Bessel, gamma) where `_eval_as_leading_term` is not implemented

### Stream 2 — Type Annotations (Solvers)

- Continue from PR #29501 — extend to other files in `sympy/solvers/`
- Work through issue #28806 systematically — each file as a separate PR

## Week-by-Week Schedule

| Weeks | Tasks | Deliverable |
|---|---|---|
| 1–2 | Community bonding, triage open limits issues, discuss scope with mentor | Triage doc + plan |
| 3–4 | Extend Piecewise limit fix: And/Or, symbolic boundaries, nested Piecewise | PR extending #29538 |
| 5 | Fix `_eval_nseries` for Piecewise direction-awareness | PR with tests |
| 6–7 | Type annotations — 2–3 solver files from issue #28806 | 2–3 annotation PRs |
| 8–9 | Fix limits with symbolic assumptions (#22893 and related) | PR with regression tests |
| 10–11 | Fix nan/NotImplementedError limits — systematic sweep | PR fixing 5+ issues |
| 12 | Limits of special functions — Bessel, gamma | PR with tests |
| 13 | Type annotations — remaining solver files, buffer | PR(s) |
| 14 | Documentation, docstring updates, final review, blog summary | Final report |

Every phase ends in a self-contained PR with full tests. No end-of-summer code dump. Weekly blog updates throughout.

## Why Me

I'm not applying because it looks good. I'm applying because I've already spent weeks inside this codebase understanding it at a level most applicants haven't. I traced a bug five layers deep, identified the root cause, caught a regression I introduced, fixed that too, and ended up with 241 passing tests and 44/44 CI checks green. The limits work is where my mathematical interest is real, not performed.

## References

1. Gruntz, D. (1996). On Computing Limits in a Symbolic Manipulation System. PhD Thesis, ETH Zurich.
2. SymPy Issue #27236 — https://github.com/sympy/sympy/issues/27236
3. SymPy Issue #23836 — https://github.com/sympy/sympy/issues/23836
4. SymPy Issue #26313 — https://github.com/sympy/sympy/issues/26313
5. SymPy Issue #22893 — https://github.com/sympy/sympy/issues/22893
6. SymPy Issue #28806 — https://github.com/sympy/sympy/issues/28806
7. SymPy PR #29538 — https://github.com/sympy/sympy/pull/29538
8. SymPy PR #29501 — https://github.com/sympy/sympy/pull/29501