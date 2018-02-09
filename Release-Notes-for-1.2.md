These are the release notes for SymPy 1.2.

SymPy 1.2 has not been released yet. 

This version of SymPy has been tested on Python 2.7, 3.4, 3.5, 3.6 and
PyPy.

Install SymPy with 

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Major changes

As a 1.2 release, there are some major changes, many of which are
breaking. See also the "backwards compatibility breaks and deprecations"
section below.

* Python 3.3 is no longer supported. If you require Python 3.3 support, use SymPy 1.1.1. 

## Backwards compatibility breaks and deprecations

*

## New features

* Second moment of area of a two-dimensional polygon:
  
  * Second moment and product moment of area of a two-dimensional polygon can now be computed. [#13939](https://github.com/sympy/sympy/pull/13939) by [Keshri Kumar Rushyam](https://github.com/rushyam).

* series:

  * Bidirectional limits can now be computed by passing dir=+- argument to `limits.limit` function. [#11694](https://github.com/sympy/sympy/issue/11694) by [Gaurav Dhingra](https://github.com/gxyd).

* sets:
  * Ordinals can now be represented in Cantor normal form, and arithmetics can be performed which includes addition, multiplication, and basic exponentiation. [#13682](https://github.com/sympy/sympy/pull/13682) by 
[Ashish Kumar Gaurav](https://github.com/ashishkg0022)

* interpolation
  * A spline of given degree that interpolates given data points can be constructed with `interpolating_spline`. [#13829](https://github.com/sympy/sympy/pull/13829) by [Jashan](https://github.com/jashan498).

* probability
  * The characteristic function of a probability distribution can be computed with `characteristic_function`. [#13851](https://github.com/sympy/sympy/pull/13851) by [Ethan Ward](https://github.com/ethankward).

* solveset
  * Solveset now supports exponential equations with negative base.
[#13923](https://github.com/sympy/sympy/pull/13923) by [Yathartha Joshi](https://github.com/Yathartha22)

## Minor changes

* `free_symbols` and `find_dynamicsymbols` methods now available for vectors directly, if accompanied by a reference frame argument. [#13549](https://github.com/sympy/sympy/pull/13549) by [Saloni Jain](https://github.com/tosalonijain)

## Authors
