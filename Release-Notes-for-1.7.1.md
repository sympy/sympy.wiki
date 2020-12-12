These are the release notes for SymPy 1.7.1. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.7.1 has not been released yet.

This version of SymPy has been tested on Python 3.6, 3.7, 3.8, 3.9 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are not many changes in 1.7.1 (see below).

## Backwards compatibility breaks and deprecations

There are no known backward compatibility breaks or deprecations in this release.

## Changes


* series
  * Fixed lazy iteration of series with `expr.series(x, n=None)` which was broken in the 1.7 release. ([#20589](https://github.com/sympy/sympy/pull/20589) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@sachin-4099](https://github.com/sachin-4099))

* stats
  * Updated documentation for `sympy.stats.sample` for `seed` argument. ([#20555](https://github.com/sympy/sympy/pull/20555) by [@czgdp1807](https://github.com/czgdp1807))

  * `sympy.stats.sample` now has an optional `seed` argument. ([#20528](https://github.com/sympy/sympy/pull/20528) by [@czgdp1807](https://github.com/czgdp1807))
  * Random failures with `sympy.stats.sample` have now been fixed. ([#20527](https://github.com/sympy/sympy/pull/20527) by [@czgdp1807](https://github.com/czgdp1807))

## Authors
