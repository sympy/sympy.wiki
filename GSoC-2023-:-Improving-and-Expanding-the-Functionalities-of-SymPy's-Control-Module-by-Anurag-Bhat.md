This report summarizes my work during GSoC 2023, on the project **Improving and Expanding the Functionalities of SymPy's Control Module**. A step by step, weekly development of the project can be found at [https://faze-geek.github.io](https://faze-geek.github.io)

## About Me

I am [Anurag Bhat](https://github.com/faze-geek), a fourth-year undergraduate student pursuing a major in Computer Science from the Indian Institute of Technology (IIT) Jodhpur. I'm particularly interested in the fields of mathematics, algorithms and fast computations.
I usually work on open source PyData repositories and would love to contribute and collaborate on more interesting projects.

## Project Outline

The project plan was focused on multiple areas of control theory that were required to be added to `sympy.control`. \
For an in depth understanding of the proposed plan, you can go through my submitted [proposal](https://docs.google.com/document/d/1yPIbFQub1PL5mzDvOCP-upbApmy6PrTAJ9SL6DA5KM0/edit?pli=1).


1. **Community Bonding**
* Go through the codebase and understand files relevant to my project.
* Set up documentation pages which were not required during the contributing phase.
* Investigate the code for small scale optimisations, mistakes and redundant code.
2. **Phase 1**
* Addition of online illustrations and textbook examples solved using SymPy's control package.
* Addition of plots - Root Locus plot, Nichols plot and Nyquist plot.
3. **Phase 2**
* Burn down bugs identified and mentioned in the proposal.
* Compare functions with other Control System Toolkits like `MATLAB` and `python-control` and implement them after discussions.
4. **Phase 3**
* Add a symbolic State Space model.
* Attempt to add online illustrations and textbook examples.

## Phase by Phase Synopsis

### Community Bonding
#### Pull Requests
* [#25147](https://github.com/sympy/sympy/pull/25147) : Minor Change in Control Plots Documentation. This PR corrects the `See Also` docstring of the `ramp_response_plot`.

* [#25161](https://github.com/sympy/sympy/pull/25161) : Remove unused test variable from `test_control_plots`.

### Phase 1
#### Pull Requests
* [#25227](https://github.com/sympy/sympy/pull/25227) : Add Examples in the Control System Package. This PR adds 5 textbook examples to `doc/src/guides/physics/control_problems.rst` on topics of **Transfer Function**, **Transfer Function Matrix**, **Laplace Transform**, **Configurations** and **Plots**.

* [#25251](https://github.com/sympy/sympy/pull/25251) : Add Root Locus and Nichols plot in control plots. This PR added the above mentioned plots. The results were pretty consistent with `MATLAB`, but it had dependencies on **numpy** and **matplotlib**. I learned how to make sampling of points efficient and accurate.

* [#25287](https://github.com/sympy/sympy/pull/25287) : Add Instantiation methods for Transfer Functions. This PR adds methods `from_coeff_lists` and `from_zpk` to instantiate Transfer Functions.

* [#25305](https://github.com/sympy/sympy/pull/25305) : Refactor Pole Zero Plot to use Algebraic methods. This PR replaces the numerical methods from **numpy** with algebraic methods from **sympy**. 

* [#25575](https://github.com/sympy/sympy/pull/25575) : Implementation of the Nyquist Plot. This PR adds the above mentioned plot, which is still a work in progress as it has a dependency on **matplotlib**.
 
#### Issues
* [#25234](https://github.com/sympy/sympy/issues/25234) : Adjust Scale of Pole Zero Plot for better understanding of poles and zeros. This issue points out how the current plot is misleading due to the `1e-5` range of the imaginary axis.

* [#25235](https://github.com/sympy/sympy/issues/25235) : Shift physics example files to `guides\physics\`. This issue suggests that the example `.rst` files of all physics modules must be shifted to `guides\physics-guides\` for better categorization and access by users.

* [#25236](https://github.com/sympy/sympy/issues/25236) : Better representation of Transfer Function expressions. This issue asks for suggestions from the community, about visual improvements in complex **Series**, **Parallel** or **Feedback** systems.

* [#25304](https://github.com/sympy/sympy/issues/25304) : Refactoring Control Plots: Replace Numerical methods with Algebraic methods as much as possible. This issue is a check for all 7 plots currently present in `physics/control/control_plots.py`, which are implemented using **numpy**. To complete this issue, **sympy** would need to support the `scatter` plot from **matplotlib**.

* [#25471](https://github.com/sympy/sympy/issues/25471) : Status of the Nyquist Frequency Plot. This issue mentions the blockers stalling the Nyquist plot.

* [#25576](https://github.com/sympy/sympy/issues/25576) : Feature Request : Support for Arrows in Sympy's plotting module. This issue is a request for arrows so that the trajectory of the frequency plot can be drawn.

### Phase 2
#### Pull Requests
* [#25239](https://github.com/sympy/sympy/pull/25329) : Handle the division of Transfer Function instances. This PR implements division `/` similar to multiplication and returns a **Series** object.

* [#25335](https://github.com/sympy/sympy/pull/25335) : Add method to evaluate system response of Transfer Functions. This PR adds `evalfr`, which returns the system response at any point on the real or complex plane.

* [#25418](https://github.com/sympy/sympy/pull/25418) : Add System Margins for Transfer Functions. This PR adds `phase_margin` and `gain_margin` and supports tests from `MATLAB`. 

* [#25463](https://github.com/sympy/sympy/pull/25463) : Support phase unwrapping in frequency response. This PR adds the `phase_unwrap` argument in the `bode_plot` to correct the discontinuities caused when phase angle reached **-180** or **+180**.

* [#25555](https://github.com/sympy/sympy/pull/25555) : Update implementation to evaluate system response at given frequency. This PR rectified certain mistakes like naming and return format, in the previous implementation of `eval_frequency`.

#### Issues
* [#25308](https://github.com/sympy/sympy/issues/25308) : How should division of Transfer Functions be handled? This issue discusses if the **ValueError** should be replaced by a **Series** object.

* [#25315](https://github.com/sympy/sympy/issues/25315) : How should `subs()` be handled for Transfer Functions? This issue discusses if it should be supported as it is common to evaluate an input transfer function at a particular frequency `jw`.

* [#25326](https://github.com/sympy/sympy/issues/25326) : Restrict Inputs to only valid Transfer Functions. This issue suggests that any symbolic input should not be allowed as a transfer function. If **sympy** wants to allow time delay terms, there could be some kind of heuristics to check if that input could possibly be a valid output from a Laplace transform.

* [#25340](https://github.com/sympy/sympy/issues/25340) : Use of Minimal Realization. This issue proves that some functions should output the object in a minimal format, to avoid inaccurate results as the order of the input increases.

* [#25347](https://github.com/sympy/sympy/issues/25347) : Printing Improvement: Is it possible to print an expression in specific order of a variable. This issue discusses various methods, so that the Transfer Function can be expressed in descending orders of powers of s (the complex variable of the system).

### Phase 3
#### Pull Requests
* [#25473](https://github.com/sympy/sympy/pull/25473) : Add StateSpace class for control package. This PR adds the State Space model to `lti.py`.

#### Issues
* [#25502](https://github.com/sympy/sympy/issues/25502) : Solved Problems to tackle using State Space class. This issue has documented the examples with should be added to `doc/src/guides/physics/control_problems.rst`.

* [#25635](https://github.com/sympy/sympy/issues/25635) : Planner on future implementations in the State Space Class. This issue documents all the implementations that were planned but could not be completed due to lack of time.

## Future Work
* Refactor the old plots - All the plots that were implemented previously namely - **Pole Zero**, **Step Response**, **Impulse Response**, **Ramp Response**, **Bode Magnitude** and **Bode Phase** plot use `numpy` and `matplotlib`. The numerical methods were used for speed but they sacrifice on precision. Sympy's symbolic methods are used in the first place to the precision they provide, hence these numerical methods should be replaced by algebraic methods. \
[Davide](https://github.com/Davide-sd), a fellow contributor has been revamping the plotting module. I would like to point out this [roadmap](https://github.com/sympy/sympy/issues/19263#issuecomment-1685859671), according to which `SymPy` will soon have it's own `plot_list` function after which this refactoring could be done with ease.

* Complete newly implemented plots - The plots added in this GSoC project namely - **Root Locus**, **Nichols** and **Nyquist** plot are draft pull requests. The have clear ideas to follow and some comments which can be addressed once `SymPy` no longer depends upon `matplotlib` and `numpy`.

* Implementations for the `StateSpace` class - 
    1. Solve examples mentioned in [#25502](https://github.com/sympy/sympy/issues/25502) and add them to the `control_problems` file . The required functionality is already supported in the pull request.
    2. Add a symbolic solver (and a numeric solver if required) with the help of the ODE module to solve `x' = Ax + Bu` form.

    Make the class more feature rich:
    1. Read about Laub's or Horner's method to evaluate system transfer function at complex frequency. This will be the equivalent of `eval_frequency` for Transfer Functions.
    2. Add Feedback interconnection between 2 state space LTI systems.
    3. Other features can be picked up on comparison with `MATLAB` and `python-control`.

* Adding a **Discrete time model** - A Discrete-time `TransferFunction` and Discrete-time `StateSpace` model. Discussing the API and making things compatible with the current implementation is a challenging task. It has already been a component of the `MATLAB` CST package from the beginning. As a control module, we have to realize that all signals in practical real life use are always discrete in nature. This is my motivation for wanting this model, so that users can have extensive use of `SymPy’s` CST package in their projects.

## Conclusion
I am quite satisfied with the current state of the control module right now. A good number of issues which were looming since previous GSoC's have now been resolved. My overall target of developing a robust control module by the end of this summer seems closer than ever. The next phase of development should target heavy testing of added implementations and discussions towards the unresolved issues.

I had been hearing amazing things about GSoC since the past 2 years and my tenure lived upto its expectation. I had an amazing experience past summer working for **SymPy**. Apart from improving my coding skills, I got a feel of how documentation and testing driven software development works. I am thankful to **SymPy** for this experience.

I am highly grateful to my mentors, [Nikhil Maan](https://github.com/Sc0rpi0n101) and [Smit Lunagariya](https://github.com/Smit-create) for always being there whenever I was stuck and have guided me in every possible way. I would also like to thank the org admins like [Oscar Benjamin](https://github.com/oscarbenjamin) for being readily available throughout the summer and pitching in for code reviews whenever they had time.

I plan to keep contributing to **SymPy**, trying to finish the work proposed in the **Future Work**. I would also like to pitch in as a co-mentor for modules such as the control, series and calculus module for GSoC 2024 if required.


