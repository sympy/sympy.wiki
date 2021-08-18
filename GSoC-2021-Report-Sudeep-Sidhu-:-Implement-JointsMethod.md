This report summaries the work I have done during GSoC 2021 for SymPy. The links to the PRs are in chronological order.

## About Me

I'm [Sudeep Sidhu](https://github.com/sidhu1012), a third year undergraduate student majoring in Information Technology from Maharaja Surajmal Institute of Technology, Delhi.

## Project Synopsis

My project was to implement various `Joints` and a `JointsMethod` using which one can formulate systems kinetic differential equations and do all the kinematics by itself. Weekly progress can be tracked on my [blog](https://sidhu1012.github.io).

## Pull Requests

* [#21564](https://github.com/sympy/sympy/pull/21564) : Implement PinJoint and Joint class
* [#21600](https://github.com/sympy/sympy/pull/21600) : Adds angle_between to Physics.vector
* [#21662](https://github.com/sympy/sympy/pull/21662) : Check order of arguments in orient_axis
* [#21674](https://github.com/sympy/sympy/pull/21674) : Implement Sliding Joint
* [#21689](https://github.com/sympy/sympy/pull/21689) : Add new features to class body
* [#21700](https://github.com/sympy/sympy/pull/21700) : Add basis vector to Body
* [#21712](https://github.com/sympy/sympy/pull/21712) : Implement Forces and Torques
* [#21725](https://github.com/sympy/sympy/pull/21725) : Unpin the symengine version
* [#21728](https://github.com/sympy/sympy/pull/21728) : Fix failing master branch
* [#21730](https://github.com/sympy/sympy/pull/21730) : Check if velocity is defined in frame before taking derivative of pos
* [#21778](https://github.com/sympy/sympy/pull/21778) : Add new abstract base class for methods
* [#21749](https://github.com/sympy/sympy/pull/21749) : Add warnings to magnitude and angle_between
* [#21759](https://github.com/sympy/sympy/pull/21759) : JointsMethod

## Future Work

* More joints has to be implemented.
* Make `LagrangesMethod` and `KanesMethod` API synonymous.
* Use images to describe description of `Joints` and `JointsMethod` in docstring.

## Conclusion

This summer has been a great learning experience and has helped me get a good exposure of test-driven development. I plan to continue contributing to SymPy and will also try to help the new contributors. I am grateful to my mentors, [Jason K. Moore](https://github.com/moorepants) and [Nikhil Maan](https://github.com/Sc0rpi0n101) for reviewing my work, giving me valuable suggestions, and being readily available for discussions.
