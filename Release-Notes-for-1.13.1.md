These are the release notes for SymPy 1.13.1. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.13.1 has not been released yet.

This version of SymPy has been tested on Python 3.8, 3.9, 3.10, 3.11, 3.12 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are not many changes in 1.13.1 (see below).

## Changes

* matrices
  * Matrix.inv() now uses exact rational coefficients internally for matrices of polynomials or rational functions if the matrix has symbolic expressions with float coefficients. This fixes an issue first seen in SymPy 1.13.0 where unnecessarily large floats were present in the expressions for the matrix inverse (https://github.com/sympy/sympy/issues/26821) and likely also prevents Matrix.inv from returning some inaccurate results for some matrices containing floats. ([#26833](https://github.com/sympy/sympy/pull/26833) by [@oscarbenjamin](https://github.com/oscarbenjamin))

* physics.vector
  * A bug in pretty printing of vectors was fixed. A regression in 1.13.0 means that an exception would be raised when printing the zero vector. ([#26805](https://github.com/sympy/sympy/pull/26805) by [@oscarbenjamin](https://github.com/oscarbenjamin))

* polys
  * Fix GF with Integer argument. A regression in 1.13.0 meant that when the ground types are flint GF(3)(Integer(2)) would raise an exception. ([#26802](https://github.com/sympy/sympy/pull/26802) by [@J08nY](https://github.com/J08nY) and [@oscarbenjamin](https://github.com/oscarbenjamin))
