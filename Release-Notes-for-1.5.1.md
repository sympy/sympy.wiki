These are the release notes for SymPy 1.5.1.

SymPy 1.5.1 has not been released yet.

This version of SymPy has been tested on Python 2.7, 3.4, 3.5, 3.6, 3.7 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.
SymPy 1.4 will be the last version of SymPy to support Python 3.4, which has
reached its [end of
life](https://devguide.python.org/#status-of-python-branches).

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are many changes in 1.5.1 (see below). Some of the highlights are

**Please feel free to manually add any major changes for this release here, in
addition to the automatic change listed below.**

## Backwards compatibility breaks and deprecations
**Please manually add any backwards compatibility breaks or
[deprecations](https://github.com/sympy/sympy/wiki/Deprecating-policy) here,
in addition to the automatic listing below.**


## Changes

* core
  - Fix a regression in 1.5 that allowed expressions to compare equal to strings, and caused `==` to call `str()` on the other object. ([#18063](https://github.com/sympy/sympy/pull/18063) by [@asmeurer](https://github.com/asmeurer) and [@oscarbenjamin](https://github.com/oscarbenjamin))

* utilities
  - lambdify: avoid using scipy versions of numpy functions, which are deprecated, in lambdify. ([#18084](https://github.com/sympy/sympy/pull/18084) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@sylee957](https://github.com/sylee957))

## Authors

The following people contributed at least one patch to this release (names are
given in alphabetical order by last name). A total of 104 people
contributed to this release. People with a * by their names contributed a
patch for the first time for this release; 66 people contributed
for the first time for this release.

Thanks to everyone who contributed to this release!

