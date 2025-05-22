These are the release notes for SymPy 1.15.0. You can also find release notes for
[[previous versions|https://github.com/sympy/sympy/wiki/Release-Notes]].

SymPy 1.15.0 has not been released yet.

This version of SymPy has been tested on Python 3.9, 3.10, 3.11, 3.12, 3.13 and
PyPy. See our [Python version support
policy](https://github.com/sympy/sympy/wiki/Python-version-support-policy) for
more information on when we plan to drop support for older Python versions.

Install SymPy with

    pip install -U sympy

or if you use Anaconda

    conda install sympy

## Highlights

There are many changes in 1.15.0 (see below).

## Backwards compatibility breaks and deprecations

## Changes

* assumptions
  * `ask` can identify some known transcendental expressions. ([#28017](https://github.com/sympy/sympy/pull/28017) by [@NicoSantamaria](https://github.com/NicoSantamaria), [@prady0t](https://github.com/prady0t), and [@TiloRC](https://github.com/TiloRC))

  * `ask` now returns `None` for queries about algebraic and transcendental expressions with float arguments. ([#28017](https://github.com/sympy/sympy/pull/28017) by [@NicoSantamaria](https://github.com/NicoSantamaria), [@prady0t](https://github.com/prady0t), and [@TiloRC](https://github.com/TiloRC))

* core
  * The hermitian and antihermitian predicates are no longer part of the old assumption system so for example `Symbol('x', hermitian=True)` does not make a symbol with `x.is_hermitian -> True`. The `x.is_hermitian` property is still available on all expressions though and should behave as before. ([#27997](https://github.com/sympy/sympy/pull/27997) by [@mathiscr](https://github.com/mathiscr) and [@TiloRC](https://github.com/TiloRC))

* logic
  - Fixed an issue that `evaluate=False` is not working for `And`, `Or`, `Xor`, `Equivalent`. ([#28062](https://github.com/sympy/sympy/pull/28062) by [@sylee957](https://github.com/sylee957))

  * Fixed a bug in `LRASolver.reset_bounds()` where the `upper_from_neg` flag was not being properly reset. ([#28075](https://github.com/sympy/sympy/pull/28075) by [@meatulbisht](https://github.com/meatulbisht) and [@TiloRC](https://github.com/TiloRC))

* physics.control
  * Added the `RouthHurwitz` class to compute the Routh-Hurwitz table. ([#27717](https://github.com/sympy/sympy/pull/27717) by [@leomanga](https://github.com/leomanga))

  * Introduced a function to derive inequalities on symbolic coefficients for analyzing asymptotic stability in `physics.control.TransferFunction` and `physics.control.StateSpace` objects. ([#27717](https://github.com/sympy/sympy/pull/27717) by [@leomanga](https://github.com/leomanga))

  * Introduced a function to retrieve a `physics.control.TransferFunction` in its standard form. ([#27717](https://github.com/sympy/sympy/pull/27717) by [@leomanga](https://github.com/leomanga))

* physics.quantum
  * Documented previously omitted modules `pauli`, `boson`, `fermion` ([#28057](https://github.com/sympy/sympy/pull/28057) by [@akhmerov](https://github.com/akhmerov))

  * Defined `is_annihilation` attribute on `pauli.SigmaPlus` and `pauli.SigmaMinus`. ([#28063](https://github.com/sympy/sympy/pull/28063) by [@akhmerov](https://github.com/akhmerov))

* physics.wigner
  * Improve the speed of Clebsch-Gordan coefficients and Wigner symbols. ([#27974](https://github.com/sympy/sympy/pull/27974) by [@0382](https://github.com/0382))

* utilities
  * A bug in lambdify for the torch backend was fixed. Previously incorrect code was generated for the Max and Min functions. ([#28079](https://github.com/sympy/sympy/pull/28079) by [@eliegoudout](https://github.com/eliegoudout))

## Authors
