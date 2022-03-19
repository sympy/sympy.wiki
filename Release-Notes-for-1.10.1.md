These are the release notes for SymPy 1.10.1. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.10.1 has not been released yet.

This version of SymPy has been tested on Python 3.7, 3.8, 3.9, 3.10 and
PyPy 3.8. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Note in particular that SymPy 1.5.1 was the last release to support Python 2.7. SymPy 1.10.1 will not work on Python 2.7. Python 2.7 users should install SymPy 1.5.1 and will not be able to install any further SymPy updates without updating to Python 3.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are not many changes in 1.10.1 (see below).

## Changes

* core
  * Fixed a bug that prevented unpickling pickles created with older sympy versions. ([#23259](https://github.com/sympy/sympy/pull/23259) by [@oscarbenjamin](https://github.com/oscarbenjamin))

  * The `.diff` method accepts string arguments again (fixing a regression in 1.10). ([#23235](https://github.com/sympy/sympy/pull/23235) by [@oscarbenjamin](https://github.com/oscarbenjamin) and [@ThePauliPrinciple](https://github.com/ThePauliPrinciple))

## Authors

The following people contributed at least one patch to this release (names are
given in alphabetical order by last name). A total of 68 people
contributed to this release. People with a * by their names contributed a
patch for the first time for this release; 33 people contributed
for the first time for this release.
