These are the release notes for SymPy 1.12. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.12 has not been released yet.

This version of SymPy has been tested on Python 3.8, 3.9, 3.10, 3.11, and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are many changes in 1.12 (see below).

## Backwards compatibility breaks and deprecations


## Changes


* printing
  * `preview` now supports a `viewer=system_default_viewer` argument, which is now the default on windows and used as a final fallback on all platforms. ([#19867](https://github.com/sympy/sympy/pull/19867) by [@eric-wieser](https://github.com/eric-wieser))

* series
  * Implemented taylor_term method for asec, acsc, asech, acsch functions. ([#23715](https://github.com/sympy/sympy/pull/23715) by [@anutosh491](https://github.com/anutosh491))

  * Refactored leading term methods for all inverse hyperbolic functions. ([#23715](https://github.com/sympy/sympy/pull/23715) by [@anutosh491](https://github.com/anutosh491))

  * Fixes bi-directional limits for acot, asec, acsc, acoth, asech, acsch. ([#23715](https://github.com/sympy/sympy/pull/23715) by [@anutosh491](https://github.com/anutosh491))

  * Fixes Float handling for pow._eval_nseries. ([#23715](https://github.com/sympy/sympy/pull/23715) by [@anutosh491](https://github.com/anutosh491))

  * Fixes branch cut handling for pow._eval_as_leading_term and pow._eval_nseries method where new direction (ndir) being calculated with respect to base of the pow expression is real. ([#23715](https://github.com/sympy/sympy/pull/23715) by [@anutosh491](https://github.com/anutosh491))

* other
  - Clean up the top-level organization in the documentation. ([#23669](https://github.com/sympy/sympy/pull/23669) by [@asmeurer](https://github.com/asmeurer))

## Authors
