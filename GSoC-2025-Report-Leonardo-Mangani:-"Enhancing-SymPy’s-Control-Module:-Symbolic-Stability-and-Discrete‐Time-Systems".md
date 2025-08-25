## Project Overview

SymPy's `physics/control` is a useful tool, which permits to model and analyze symbolic control systems.

Previously, users were limited to working with continuous-time systems and could only check the stability of small, numerical models. This severely restricted the analysis of more complex, symbolic systems, which are common in research and advanced engineering.

Having planned to solve the existing stability issues before the GSoC began, my initial goals were to extend the module for discrete-time systems by expanding its classes and implementing the [Z-transform](https://en.wikipedia.org/wiki/Z-transform). However, I soon realized the stability work required a much deeper effort than anticipated. After discussing with my mentors, we agreed to prioritize stability and postpone the Z-transform.

For a more detailed overview of my journey, you can visit [my project blog](https://leomanga.github.io/).

## My contributions

### Symbolic stability

As mentioned above, SymPy provided only numerical checks for stability of continuous-time systems, i.e. it tries to calculate the roots of the denominator (poles) and checks if all of them have a negative real part.

The old implementation had two main problems:
- it was based on the function `roots`, which barely can be fully evaluated in a system represented by a denominator of degree >= 5, forcing the stability method returning `None` in most cases.
- There was no way to check the stability of symbolic systems in general.

I tried to solve these problems and, before the GSoC started my PR [#27717](https://github.com/sympy/sympy/pull/27717) was merged, enriching the classes `TransferFunction` and `StateSpace` with the function `get_asymptotical_stability_conditions()`.
This PR was my first attempt to include symbolic stability checks using the [Routh-Hurwitz criterion](https://en.wikipedia.org/wiki/Routh%E2%80%93Hurwitz_stability_criterion).

However, it was not complete, as there were some edge cases due to the construction of the Routh-Hurwitz table in which the conditions were wrong or impossible to determine.

I fixed that issue with PR [#28021](https://github.com/sympy/sympy/pull/28021), using the theory of the paper [1]; developing an algorithm with no edge cases and no divisions.

This new algorithm, though, generated exponentially growing conditions, which were barely usable in cases with a lot of symbols.
For this reason, I opened PR [#28265](https://github.com/sympy/sympy/pull/28265), in which most of my effort was spent in reducing the conditions growth, simplifying factors with odd exponent and clearing, if possible, even factors.

In this PR, different approaches have been used, based on the domain of the polynomial of which we want to check the stability.

The base domains of SymPy (`RR`, `QQ`, `ZZ`, `PoynomialRing`, `FractionField`) use the same algorithm, which significantly reduces the conditions growth, but needs a good amount of computational power in order to work with big systems.

All the other domains (apart from complex domains), work with an algorithm based on the expression domain `EXRAW`, which doesn't ensure the full possible simplification, but it works well with big systems.

Another difference between the two versions is that the first one is much more resistant to numerical erasure, thanks to the specific low level representation of numbers in such domains and the good reduction in growth of conditions.

At the end of the work, SymPy has the function `hurwitz_conditions` which works as it follows:

```python
In [1]: a, b, c, d, e = symbols('a:e')
In [2]: s = symbols('s')
In [3]: hurwitz_conditions(a*s**2 + b*s + c, s)
Out[3]: [a⋅b, a⋅c]
```
The system will be stable if the symbols satisfy `a*b > 0` and `a*c > 0`.
We can see that, in this specific case, like the [Descartes' rule of signs](https://en.wikipedia.org/wiki/Descartes%27_rule_of_signs) says, the coefficients need to have the same sign.

### Discrete-Time Systems
With the big PR [#28318](https://github.com/sympy/sympy/pull/28318) I fully extended the `TransferFunction` class, developing the `DiscreteTransferFunction`.
They have the same functionalities apart from the new added function `get_asymptotical_stability_conditions()`.
Plus, it integrates some discretization methods like `from_forward_diff` and `from_bilinear_diff`.

I also modified all the interconnections classes (`Series`, `Parallel`, `Feedback` and the corresponding `MIMO`) to make them work with discrete systems, and developed the basis for the planned discrete counterpart of `StateSpace`.

Here a simple example of usage:
```python
In [1]: import sympy.physics.control as cn
In [2]: z, k, T = symbols("z k T")
In [3]: dtf = cn.DiscreteTransferFunction(z, z-k, z, sampling_time = T)
In [3]: fbk = cn.DiscreteTransferFunction(1, k, z, sampling_time = T)
In [4]: cn.Feedback(dtf, fbk).doit().to_standard_form(cancel_poles_zeros = True)
Out[4]:
      k⋅z
──────────────── -> sampling time: T
   2
- k  + z⋅(k + 1)
```

After that, I opened the PR [#28326](https://github.com/sympy/sympy/pull/28326) which implements `DiscreteStateSpace`.
It needs some minor fixes, but should be ready soon.


### Other work
During the project I also opened some issues, finished some old PRs and fixed a bug.

Here the list of the most valuable:
- [PR #27986](https://github.com/sympy/sympy/pull/27986) Add methods for state space transformations
- [Issue #28220](https://github.com/sympy/sympy/issues/28220) Bug in Series.doit()
- [PR #28336](https://github.com/sympy/sympy/pull/28336) Fix bug in Series.doit()
- [Issue #28232 (Open)](https://github.com/sympy/sympy/issues/28232) Add method in Matrix for full rank conditions

## Future work
As I said above, the symbolic stability conditions are only developed for continuous-time systems.
The next step will be to extend this concept to the discrete-time case.
Let's suppose `z` is the complex variable representing the discrete-time system in the z-domain. A good idea would be to map `z = (1+s)/(1-s)` and run the continuous-time stability function [2].

In order to reach the complete "discretization" of the physics.control module, we would also need the Z-transform and extend the PIDController class using its proper definition for discrete-time [3].

## Conclusion
This project has been crucial for my personal and technical growth.
I had the opportunity to work in a beautiful community, full of talented and supportive people.

I want to thank my mentors Jason (@moorepants) and Francesco (@Upabjojr) for guiding me during this project.

Another special thanks goes to Oscar (@oscarbenjamin), who reviewed and helped me doing better anytime; he spent a significant amount of time searching the best solution of the problems with me.

This project wouldn't have been the same without them.
I hope I will be able to give back to the community what I learned and have the one percent of the impact they had on me.

## References
- [1] G. Meinsma: Elementary proof of the Routh-Hurwitz test.
    Systems & Control Letters, Volume 25, Issue 4, 1995, Pages 237-242,
    https://courses.washington.edu/mengr471/resources/Routh_Hurwitz_Proof.pdf

- [2] faculty.washington.edu, https://faculty.washington.edu/chx/teaching/me547/2_1_stability.pdf#:~:text=2.6%20Routh,plane%20Real

- [3] mathworks.com,
    https://mathworks.com/help/control/ug/discrete-time-proportional-integral-derivative-pid-controller.html