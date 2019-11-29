These are the release notes for SymPy 1.6.

SymPy 1.6 has not been released yet.

This version of SymPy has been tested on Python 2.7, 3.5, 3.6, 3.7, 3.8 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are many changes in 1.6 (see below). Some of the highlights are

**Please feel free to manually add any major changes for this release here, in
addition to the automatic change listed below.**

## Backwards compatibility breaks and deprecations

**Please manually add any backwards compatibility breaks or
[deprecations](https://github.com/sympy/sympy/wiki/Deprecating-policy) here,
in addition to the automatic listing below.**

## Changes

* combinatorics
  * Cycle class is no longer mutable and can be regarded as a sparse representation of a permutation ([#17973](https://github.com/sympy/sympy/pull/17973) by [@sachin-4099](https://github.com/sachin-4099))

* functions
  - Copy edited the Special submodule to reflect the style guide for Google Season of Docs. ([#17844](https://github.com/sympy/sympy/pull/17844) by [@lglattly](https://github.com/lglattly))

* matrices
  - Cleaned up unnecessary slowdown for `MatMul.doit` when it contains explicit matrices. ([#17872](https://github.com/sympy/sympy/pull/17872) by [@sylee957](https://github.com/sylee957))

  - Fixed `MatPow(Inverse(A), 3)` and `Inverse(MatPow(A, 3))` canonicalized into different objects. ([#17872](https://github.com/sympy/sympy/pull/17872) by [@sylee957](https://github.com/sylee957))

* parsing
  * updated use of Call() to work in Python >=3.5 by reformatting arguments ([#17875](https://github.com/sympy/sympy/pull/17875) by [@czgdp1807](https://github.com/czgdp1807) and [@gregmedlock](https://github.com/gregmedlock))

* solvers
  - Copy edited solvers.py to reflect the style guide for Google Season of Docs. ([#17921](https://github.com/sympy/sympy/pull/17921) by [@lglattly](https://github.com/lglattly))

* tensor
  - `.dummy_fmt` changed to `.dummy_name` ([#17518](https://github.com/sympy/sympy/pull/17518) by [@drybalka](https://github.com/drybalka))

  - `metric` parameter for TensorIndexType is now split into 2 optional parameters `metric_name` and `metric_symmetry` ([#17518](https://github.com/sympy/sympy/pull/17518) by [@drybalka](https://github.com/drybalka))

  - `TensorIndexType.dim` is now a symbol and not `None` ([#17518](https://github.com/sympy/sympy/pull/17518) by [@drybalka](https://github.com/drybalka))

* other
  - updated the README.rst and doc/README.rst with links to the SymPy Documentation Style
    Guide. ([#17922](https://github.com/sympy/sympy/pull/17922) by [@lglattly](https://github.com/lglattly))

## Authors
