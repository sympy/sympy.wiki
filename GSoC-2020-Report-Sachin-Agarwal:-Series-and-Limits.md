This report summarises the work I have done during GSoC 2020 for SymPy. The links to the PRs are in chronological order. For following the progress made during GSoC, see my [blog](https://sachin-4099.github.io/) for the weekly posts.

## About Me

I am, Sachin Agarwal, a third-year Bachelor of Technology student at Indian Institute of Information Technology, Guwahati in the department of Computer Science and Engineering.

## Project Synopsis

My project involved fixing and amending functions related to series expansions and limit evaluation. For further information, my [proposal](https://drive.google.com/file/d/1OgbnWLzQzaLfmmSM-fK09TCJmUzJ6tq4/view) for the project can be referred. 

## Pull Requests

This section describes the actual work done during the coding period in terms of **merged PRs**.

#### Phase 1

- [#19292](https://github.com/sympy/sympy/pull/19292) : This PR added a condition to `limitinf` method of `gruntz.py` resolving incorrect limit evaluations.

- [#19297](https://github.com/sympy/sympy/pull/19297) : This PR replaced `xreplace()` with `subs()` in `rewrite` method of `gruntz.py` resolving incorrect limit evaluations.

- [#19369](https://github.com/sympy/sympy/pull/19369) : This PR fixed `_eval_nseries` method of `mul.py`.

- [#19432](https://github.com/sympy/sympy/pull/19432) : This PR added a functionality to the `doit` method of `limits.py` which uses `is_meromorphic` for limit evaluations.

- [#19461](https://github.com/sympy/sympy/pull/19461) : This PR corrected the `_eval_as_leading_term` method of `tan` and `sec` functions.

- [#19508](https://github.com/sympy/sympy/pull/19508) : This PR fixed `_eval_nseries` method of `power.py`.

- [#19515](https://github.com/sympy/sympy/pull/19515) : This PR added `_eval_rewrite_as_factorial` and `_eval_rewrite_as_gamma` methods to `class subfactorial`.


#### Phase 2

- [#19555](https://github.com/sympy/sympy/pull/19555) : This PR added `cdir` parameter to handle `series expansions` on `branch cuts`.

- [#19646](https://github.com/sympy/sympy/pull/19646) : This PR rectified the `mrv` method of `gruntz.py` and `cancel` method of `polytools.py` resolving `RecursionError` and `Timeout` in limit evaluations.

- [#19680](https://github.com/sympy/sympy/pull/19680) : This PR added `is_Pow` heuristic to `limits.py` to improve the limit evaluations of `Pow objects`.

- [#19697](https://github.com/sympy/sympy/pull/19697) : This PR rectified `_eval_rewrite_as_tractable` method of `class erf`.

- [#19716](https://github.com/sympy/sympy/pull/19716) : This PR added `_singularities` to `LambertW` function.

- [#18696](https://github.com/sympy/sympy/pull/18696) : This PR fixed errors in assumptions when rewriting `RisingFactorial` / `FallingFactorial` as `gamma` or `factorial`.


#### Phase 3

- [#19741](https://github.com/sympy/sympy/pull/19741) : This PR reduced `symbolic multiples of pi` in `trigonometric functions`.

- [#19916](https://github.com/sympy/sympy/pull/19916) : This PR added `_eval_nseries` method to `sin` and `cos`.

- [#19963](https://github.com/sympy/sympy/pull/19963) : This PR added `_eval_is_meromorphic` method to the `class BesselBase`.

- [#18656](https://github.com/sympy/sympy/pull/18656) : This PR added `Raabe's Test` to the `concrete` module.

- [#19990](https://github.com/sympy/sympy/pull/19990) : This PR added `_eval_is_meromorphic` and `_eval_aseries` methods to `class lowergamma`, 
  `_eval_is_meromorphic` and `_eval_rewrite_as_tractable` methods to `class uppergamma` and rectified the `eval` method of `class besselk`.

- [#20002](https://github.com/sympy/sympy/pull/20002) : This PR fixed `_eval_nseries` method of `log`.


## Miscellaneous Work

This section contains some of my PRs related to miscellaneous issues.

- [#19447](https://github.com/sympy/sympy/pull/19447) : This PR added some required testcases to `test_limits.py`.

- [#19537](https://github.com/sympy/sympy/pull/19537) : This PR fixed a minor `performance` issue.

- [#19604](https://github.com/sympy/sympy/pull/19604) : This PR fixed `AttributeError` in limit evaluation.


## Reviewed Work

This section contains some of the PRs which were reviewed by me.

- [#19546](https://github.com/sympy/sympy/pull/19546)
- [#19660](https://github.com/sympy/sympy/pull/19660)
- [#19730](https://github.com/sympy/sympy/pull/19730)
- [#19737](https://github.com/sympy/sympy/pull/19737)
- [#19743](https://github.com/sympy/sympy/pull/19743)
- [#19771](https://github.com/sympy/sympy/pull/19771)
- [#19805](https://github.com/sympy/sympy/pull/19805)
- [#19824](https://github.com/sympy/sympy/pull/19824)
- [#19876](https://github.com/sympy/sympy/pull/19876)
- [#19922](https://github.com/sympy/sympy/pull/19922)
- [#19974](https://github.com/sympy/sympy/pull/19974)

## Issues Opened

This section contains some of the issues which were opened by me.

- [#19670](https://github.com/sympy/sympy/issues/19670) : `Poly(E**100000000)` is slow to create.
- [#19752](https://github.com/sympy/sympy/issues/19752) : `gammasimp` can be improved for `integer` variables.

## Conclusion

This summer has been a great learning experience and has helped me get a good exposure of test-driven development. I plan to continue contributing to SymPy and will also try to help the new contributors. I am grateful to my mentors, [Kalevi Suominen](https://github.com/jksuom) and [Sartaj Singh](https://github.com/leosartaj) for reviewing my work, giving me valuable suggestions, and being readily available for discussions.