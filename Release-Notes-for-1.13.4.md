These are the release notes for SymPy 1.13.4. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.13.4 was released on March ?, 2025.

This version of SymPy has been tested on Python 3.8, 3.9, 3.10, 3.11, 3.12 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

The changes in 1.13.4 are minor changes to improve mypy, formatting, and pickling. (see below).

## Changes

* core
  * Fixed type-checking issue in `decompose_power_rat` by ensuring non-rational exponents are handled properly. ([#27162](https://github.com/sympy/sympy/pull/27162) by [@BorekSaheli](https://github.com/BorekSaheli))

* combinatorics
  * Add support for pickling `FreeGroup` -- the class wasn't pickleable because it is lacking the [__getnewargs__](https://docs.python.org/2/library/pickle.html#object.__getnewargs__) method that is used for protocol 2. ([#27044](https://github.com/sympy/sympy/pull/27044) by [@amirebrahimi](https://github.com/amirebrahimi))

* printing
  * Fixed the printing of Julia sinc expressions ([#27308](https://github.com/sympy/sympy/pull/27308) by [@kjakatter](https://github.com/kjakatter))
  * Fixed the argument order when printing a two-argument ArcTan Mathematica expression ([#27307](https://github.com/sympy/sympy/pull/27307) by [@kjakatter](https://github.com/kjakatter))
  * Fixed errors of `NumPyPrinter` from printing `Array` with more than 2 dimensions. For example, `NumPyPrinter().doprint(Array([[[1, 2, 3]]]))`. ([#27153](https://github.com/sympy/sympy/pull/27153) by [@sylee957](https://github.com/sylee957))
  * Fixed issues that `NumPyPrinter` prints arrays with wrong shape for `Array` with some `0` in the shape. For example, `NumPyPrinter().doprint(Array([], (0, 1)))`. ([#27153](https://github.com/sympy/sympy/pull/27153) by [@sylee957](https://github.com/sylee957))
  * Fixed issues that `sstr` gives errors for `Array` with some `0` in the shape. For example, `sstr(Array([], (0, 1)))`. ([#27153](https://github.com/sympy/sympy/pull/27153) by [@sylee957](https://github.com/sylee957))
  * Replaced deprecated `mfenced` for MathML printer. ([#27137](https://github.com/sympy/sympy/pull/27137) by [@sylee957](https://github.com/sylee957))
  * Replaced deprecated `fraktur` attribute for MathML printer. ([#27137](https://github.com/sympy/sympy/pull/27137) by [@sylee957](https://github.com/sylee957))

* utilities
  * It is now possible to pickle expressions containing undefined functions (like `Function('f')`). Previously trying to pickle such expressions would fail with an exception. ([#26881](https://github.com/sympy/sympy/pull/26881) by [@oscarbenjamin](https://github.com/oscarbenjamin))

## Authors

