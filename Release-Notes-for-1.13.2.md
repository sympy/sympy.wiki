These are the release notes for SymPy 1.13.2. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.13.2 was released on the 11th August 2024.

This version of SymPy has been tested on Python 3.8, 3.9, 3.10, 3.11, 3.12 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are not many changes in 1.13.2 (see below).

## Changes

* core
  * An inconsistency in Float/Rational comparisons was fixed. SymPy 1.13 made it so that `Rational(n) != Float(n)` but this was inconsistent in the case of `Rational(0) == Float(0)` and `Float(0) == Rational(0)` which gave different results. Now both give `False`. ([#26948](https://github.com/sympy/sympy/pull/26948) by [@oscarbenjamin](https://github.com/oscarbenjamin))

* functions
  * Fixed a bug that caused `LambertW` to hang on specific inputs. ([#26841](https://github.com/sympy/sympy/pull/26841) by [@haru-44](https://github.com/haru-44))

* integrals
  * A regression introduced in SymPy 1.13 in the heurisch integration routine was fixed. The regression prevented some integrals from being evaluated. ([#26940](https://github.com/sympy/sympy/pull/26940) by [@oscarbenjamin](https://github.com/oscarbenjamin), [@smichr](https://github.com/smichr), and [@sylee957](https://github.com/sylee957))

## Authors
