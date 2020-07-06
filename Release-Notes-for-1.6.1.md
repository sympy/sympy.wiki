These are the release notes for SymPy 1.6.1. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.6.1 was released on 2nd July 2020.

This version of SymPy has been tested on Python 3.5, 3.6, 3.7, 3.8 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Note in particular that SymPy 1.5.1 was the last release to support Python 2.7. SymPy 1.6.1 will not work on Python 2.7. Python 2.7 users should install SymPy 1.5.1 and will not be able to install any further SymPy updates without updating to Python 3.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are not many changes in 1.6.1 (see below).

## Backwards compatibility breaks and deprecations

There are no known backward compatibility breaks or deprecations in this release.

## Changes

* functions
  * Fixes `AttributeError` in limit evaluation ([#19604](https://github.com/sympy/sympy/pull/19604) by [@sachin-4099](https://github.com/sachin-4099))

* matrices
  * Disabled default matrix intermediate product simplification and changed it to enable via context manager. ([#19612](https://github.com/sympy/sympy/pull/19612) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@Pristine-Cat](https://github.com/Pristine-Cat))

* simplify
  * Fixes a bug in collect when collected symbols appear in the factorized expression. ([#19601](https://github.com/sympy/sympy/pull/19601) by [@mloubout](https://github.com/mloubout) and [@oscarbenjamin](https://github.com/oscarbenjamin))

* solvers
  * Fixed exception handling in `solveset`'s secondary trigonometric solver. ([#19602](https://github.com/sympy/sympy/pull/19602) by [@gschintgen](https://github.com/gschintgen) and [@oscarbenjamin](https://github.com/oscarbenjamin))

* other
  * SymPy is importable again in Python 3.5.1 (imports of typing.Type are removed) ([#19620](https://github.com/sympy/sympy/pull/19620) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * Fix the sphinx docs build for sphinx 3.1.1 ([#19598](https://github.com/sympy/sympy/pull/19598) by [@oscarbenjamin](https://github.com/oscarbenjamin))

## Authors

The following people contributed at least one patch to this release (names are
given in alphabetical order by last name). A total of 7 people
contributed to this release. People with a * by their names contributed a
patch for the first time for this release; 2 people contributed
for the first time for this release.

Thanks to everyone who contributed to this release!

- Sachin Agarwal
- Oscar Benjamin
- Mathias Louboutin*
- Tomasz Pytel
- Gilles Schintgen
- Kalevi Suominen
- w495*