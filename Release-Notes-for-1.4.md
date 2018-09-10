These are the release notes for SymPy 1.4.

SymPy 1.4 has not been released yet.

This version of SymPy has been tested on Python 2.7, 3.4, 3.5, 3.6, 3.7 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are many changes in 1.4 (see below). Some of the highlights are

**Please feel free to manually add any major changes for this release here, in
addition to the automatic change listed below.**

## Backwards compatibility breaks and deprecations

**Please manually add any backwards compatibility breaks or
[deprecations](https://github.com/sympy/sympy/wiki/Deprecating-policy) here,
in addition to the automatic listing below.**

## Major Changes

* printing
  * Added `squeeze=False` option to `theanocode.theano_function` to give more consistent sequence-in-sequence-out behavior, keep old behavior as default for now but deprecate it. ([#14949](https://github.com/sympy/sympy/pull/14949) by [@jlumpe](https://github.com/jlumpe))

  * Added `scalar=True` option to `theanocode.theano_function` to create a function which returns scalars instead of 0-dimensional arrays. ([#14949](https://github.com/sympy/sympy/pull/14949) by [@jlumpe](https://github.com/jlumpe))

* series
  * implemented expression-based recursive sequence class ([#15184](https://github.com/sympy/sympy/pull/15184) by [@rwbogl](https://github.com/rwbogl))

## Authors
