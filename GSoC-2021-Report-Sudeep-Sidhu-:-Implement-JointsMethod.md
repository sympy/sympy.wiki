This report summaries the work I have done during GSoC 2021 for SymPy. The links to the PRs are in chronological order.

## About Me

I'm [Sudeep Sidhu](https://github.com/sidhu1012), a third year undergraduate student majoring in Information Technology from Maharaja Surajmal Institute of Technology, Delhi.

## Project Synopsis

My project was to implement various `Joints` and a `JointsMethod` using which one can formulate systems kinetic differential equations and do all the kinematics by itself. Weekly progress can be tracked on my [blog](https://sidhu1012.github.io).

## Pull Requests

### Major

* [Implement PinJoint and Joint class](https://github.com/sympy/sympy/pull/21564)
* [Adds angle_between to Physics.vector](https://github.com/sympy/sympy/pull/21600)
* [Check order of arguments in orient_axis](https://github.com/sympy/sympy/pull/21662)
* [Implement Sliding Joint](https://github.com/sympy/sympy/pull/21674)
* [Add new features to class body](https://github.com/sympy/sympy/pull/21689)
* [Add basis vector to Body](https://github.com/sympy/sympy/pull/21700)
* [Implement Forces and Torques](https://github.com/sympy/sympy/pull/21712)
* [Unpin the symengine version](https://github.com/sympy/sympy/pull/21725)
* [Fix failing master branch](https://github.com/sympy/sympy/pull/21728)
* [Check if velocity is defined in frame before taking derivative of pos](https://github.com/sympy/sympy/pull/21730)
* [Add new abstract base class for methods](https://github.com/sympy/sympy/pull/21778)
* [Add warnings to magnitude and angle_between](https://github.com/sympy/sympy/pull/21749)
* [JointsMethod](https://github.com/sympy/sympy/pull/21759)

## Future Work

* More joints has to be implemented.
* Make `LagrangesMethod` and `KanesMethod` API synonymous.
* Use images to describe description of `Joints` and `JointsMethod` in docstring.

## Conclusion

This summer has been a great learning experience and has helped me get a good exposure of test-driven development. I plan to continue contributing to SymPy and will also try to help the new contributors. I am grateful to my mentors, [Jason K. Moore](https://github.com/moorepants) and [Nikhil Maan](https://github.com/Sc0rpi0n101) for reviewing my work, giving me valuable suggestions, and being readily available for discussions.
