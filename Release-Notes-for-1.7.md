These are the release notes for SymPy 1.7. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.7 has not been released yet.

This version of SymPy has been tested on Python 3.5, 3.6, 3.7, 3.8 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Note in particular that SymPy 1.5.1 was the last release to support Python 2.7. SymPy 1.7 will not work on Python 2.7. Python 2.7 users should install SymPy 1.5.1 and will not be able to install any further SymPy updates without updating to Python 3.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are many changes in 1.7 (see below).

## Backwards compatibility breaks and deprecations

**Please manually add any backwards compatibility breaks or
[deprecations](https://github.com/sympy/sympy/wiki/Deprecating-policy) here,
in addition to the automatic listing below.**

There are no known backward compatibility breaks or deprecations in this release.

## Changes

* functions
  * bsplines are more robust in terms of handling symbolic knots ([#19272](https://github.com/sympy/sympy/pull/19272) by [@smichr](https://github.com/smichr))

* plotting
  - Fixed `plot3d_parametric_line` plotting curves out of the box. ([#19252](https://github.com/sympy/sympy/pull/19252) by [@sylee957](https://github.com/sylee957))

* polys
  * improvement of `dup_zz_mignotte_bound(f, K)` by Knuth-Cohen bound ([#19254](https://github.com/sympy/sympy/pull/19254) by [@lagamura](https://github.com/lagamura))

* series
  * Adds a condition to `limitinf() function of gruntz.py` resolving incorrect limit evaluations ([#19292](https://github.com/sympy/sympy/pull/19292) by [@sachin-4099](https://github.com/sachin-4099))

* stats
  * Added Lomax and Bounded pareto distribution ([#19273](https://github.com/sympy/sympy/pull/19273) by [@Smit-create](https://github.com/Smit-create))

  * Added sampling methods for continuous variables ([#18754](https://github.com/sympy/sympy/pull/18754) by [@Smit-create](https://github.com/Smit-create))

  * Added `library` option in `sample` ([#18754](https://github.com/sympy/sympy/pull/18754) by [@Smit-create](https://github.com/Smit-create))

  *  `sample` returns an iterator object since version 1.7 ([#18754](https://github.com/sympy/sympy/pull/18754) by [@Smit-create](https://github.com/Smit-create))

## Authors
