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

There are not many changes in 1.13.4 (see below).

## Changes

* combinatorics
  * Add support for pickling FreeGroup.`FreeGroup` class wasn't pickleable because it is lacking the [__getnewargs__](https://docs.python.org/2/library/pickle.html#object.__getnewargs__) method that is used for protocol 2. ([#27044](https://github.com/sympy/sympy/pull/27044) by [@amirebrahimi](https://github.com/amirebrahimi))


## Authors
