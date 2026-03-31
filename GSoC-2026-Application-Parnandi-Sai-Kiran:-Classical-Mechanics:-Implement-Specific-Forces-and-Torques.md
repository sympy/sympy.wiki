# About Me
| **Heading** | **Details** |
|---|---|
| **Name** | Parnandi Sai Kiran |
| **Email** | parnandi.saikiran@gmail.com |
| **University/College** | [Mahatma Gandhi Institute of Technology, India](https://mgit.ac.in/) |
| **GitHub profile** | [saikiranp-24](https://github.com/saikiranp-24) |
| **Time zone** | IST (UTC + 5:30) |

# Personal Background
I am Parnandi Sai Kiran, a second-year Computer Science and Engineering undergraduate from Mahatma Gandhi Institute of Technology, Hyderabad, India. My interest in computer science started in high school when I began experimenting with an old PC at home, trying to understand how software actually works.

This curiosity gradually led me to start learning programming as I found it interesting to solve problems through code.

# Programming Details
I started programming in 12th Grade (2023) with C and later learned Java, Python and C++. To improve my problem-solving skills and efficiency, I solved around 500–600 problems across HackerRank ([profile](https://www.hackerrank.com/profile/saikiran24)), CodeChef, and GeeksforGeeks.

I build web applications with a Python backend and CLI tools for workflow automation as personal projects. I primarily use Visual Studio Code and Git for version control.

# Favorite features in Python and SymPy
### Python:
I like the rich standard library of Python. Decorators are the most advanced feature I used, particularly in Flask for route handling and access control. I also like Python’s data model, especially the flexibility provided by dunder methods.

### SymPy:
I like how the assumptions in SymPy work.

```python
from sympy import symbols, sqrt

x = symbols('x')
print(sqrt(x**2))  # Output: sqrt(x**2)

y = symbols('y', real=True, positive=True)
print(sqrt(y**2))  # Output: y
```

It avoids unsafe simplifications and only simplifies expressions when enough information is provided. This makes the behavior predictable and gives more control over the expressions, which I find very useful when working with symbolic expressions.

## Contributions to SymPy
[#28796: Doc: Replace insecure MiniSat link and register author](https://github.com/sympy/sympy/pull/28796) [MERGED]: Fixed a link in the dependencies
file as my first PR.

[#28820: Doc: Add examples to Permutation.mul_inv](https://github.com/sympy/sympy/pull/28820) [OPEN]: Added an example to Permutation.mul_inv( ) as it
had none

[#28826: MAINT: Enable E711 globally and autofix violations](https://github.com/sympy/sympy/pull/28826) [MERGED]: Enabled PEP-8 E711 linting rule for linters.

[#29111: FIX: Implement C code printing for KroneckerDelta](https://github.com/sympy/sympy/pull/29111) [OPEN]: Added a missing method implementation
in C code printing to print `KroneckerDelta`.

[#29135: typ: Add type hints to Boolean class interface](https://github.com/sympy/sympy/pull/29135) [MERGED]: Implemented a typing protocol for
covariance in sympy/core/basic.py and added type hints to boolean class in logic module.

[#29283: Add support for \circ in lark LaTeX parsing](https://github.com/sympy/sympy/pull/29283) [MERGED]: Added a missing implementation where the
Lark parser raises an exception while parsing `\circ`.

[#29408: Fix system-dependent kinetic energy test in physics.mechanics](https://github.com/sympy/sympy/pull/29408) [OPEN]: Modified a test case to
resolve a TODO where the result varies on different environments and has a hard-coded check.


# The Project
### Overview and Motivation:
As mentioned, I’ve been interested in computer science since high school.
Later, while preparing for my engineering entrance exams, I ended up spending months studying physics and was specifically drawn towards Classical Mechanics. I really enjoyed solving mechanics problems, but I always wanted to find a practical way to combine this physics knowledge with my programming skills.

This is why I am drawn to the project **"Classical Mechanics: Implement Specific Forces and Torques"** from the project ideas list. It gives me a direct opportunity to apply my understanding of dynamics and write code that models physical systems.

After learning about `sympy.physics.mechanics`, I explored parts of the module and started solving example problems. Based on my exploration, I selected a few force and contact models to implement. These are:

- `PointPlaneContact`
- `LinearNormalContact`
- `KelvinVoigtContact`
- `PowerLawDamper`
- `QuadraticDamper`
- `LinearDragForce`
- `QuadraticDragForce`

Optional Extensions:

- `HuntCrossleyContact`
- `LinearDragTorque`

I am aware that `PointPlaneContact` here is not a contact model, but it will be useful as a piece of reusable contact kinematics abstraction used to calculate penetration, gap, contact normal and relative normal velocity. One or more of these needs to be computed in `LinearNormalContact`, `KelvinVoigtContact` and also in the optional `HuntCrossleyContact`. So, I feel it would be better to implement this, as it can also be used in other Hertz-type contact variants.

Based on my current understanding of the module, the suggested models will likely follow the existing class structure in the following way:

- `LinearNormalContact`, `KelvinVoigtContact`, `HuntCrossleyContact` would subclass `ActuatorBase`.
- `PowerLawDamper` and `QuadraticDamper` would subclass `ForceActuator`.
- `ActuatorBase` would also be a base class for the mentioned Aerodynamic Models `LinearDragForce`, `QuadraticDragForce`, since these models compute drag directly from relative velocity rather than acting along a pathway like springs and dampers.

## Timeline
**Project Size: Medium ( 175 hours )**

**Availability**: 
I expect to spend around 20 hours per week on the project during the coding period. During my semester-end examinations from June 22 to July 4, my availability will reduce to around 10-15 hours per week. I have kept the project within the 175-hour scope, so that enough time is available for implementation, discussions with mentors, revisions, testing and documentation. I am not participating in any other summer programs or internships, so I will be able to dedicate the time to this project without interruptions.

The timeline I drafted for this project is as follows:

**Community Bonding Period: May 1, 2026 - May 24, 2026:**

During the community bonding period, I plan to focus on the design and architecture of the models to be implemented by discussing with mentors and the community. I will dive deeper into `sympy.physics.mechanics` architecture, particularly `Force`, `Torque`, `ActuatorBase`, `ForceActuator`, pathways, `System`, and the related tests. I’ll then finalize the API and discuss the pull request plan with mentors.

**Phase 1: Contact Foundations and Core Contact Models**
May 25, 2026 - June 21, 2026

**Week 1: May 25 - May 31**
- Implement `PointPlaneContact`
- Add unit tests for gap, penetration, contact normal, and relative normal velocity
- Draft initial docstrings and usage examples
- Open first PR for feedback

**Week 2: June 1 - June 7**
- Work on feedback on `PointPlaneContact`
- Implement `LinearNormalContact`
- Add tests for unilateral contact behavior and symbolic force expressions
- Refine API details if needed based on review

**Week 3: June 8 - June 14**
- Implement `KelvinVoigtContact`
- Add tests for spring-damper contact behavior and simple bounce-like examples
- Open or update the next PR(s)

**Week 4: June 15 - June 21**
- Focus on review-driven improvements for the contact models
- Improve consistency of API, validation, and documentation
- Strengthen tests

**Phase 2: Reduced-Load Period and Midterm Preparation**  
June 22, 2026 - July 10, 2026

I have my semester-end examinations scheduled in this phase, which spans two weeks from June 22nd. During this time, I will be able to allocate 10-15 hours per week and focus mostly on addressing reviews and improvements. I will begin the implementation of ‘PowerLawDamper’ in this phase, aiming to complete in the same phase or early in the following week.

**Week 5: June 22 - June 28**
- Respond to mentor/reviewer feedback on contact-related PRs
- Improve tests and documentation
- Begin implementing `PowerLawDamper`

**Week 6: June 29 - July 5**
- Continue and complete `PowerLawDamper`
- Add unit tests and documentation
- Keep workload intentionally moderate during exams

**Week 7: July 6 - July 10**
- Finalize work for the midterm evaluation
- Resolve any review comments
- Ensure that the completed work is in a stable, reviewable state for evaluation

**Expected midterm status**
- `PointPlaneContact`
- `LinearNormalContact`
- `KelvinVoigtContact`
- `PowerLawDamper`
- associated tests and documentation in progress or completed
- active review participation

**Phase 3: Nonlinear Damping and Aerodynamic Models**
July 11, 2026 - August 2, 2026

With exams completed, I will return to my normal working pace.

**Week 8: July 11 - July 19**
- Implement `QuadraticDamper`
- Add tests and example usage
- Refine the nonlinear damping API for consistency with existing mechanics actuator patterns

**Week 9: July 20 - July 26**
- Implement `LinearDragForce`
- Add tests for direction, zero-relative-velocity cases, and compatibility with mechanics workflows
- Open or update the drag-related PR

**Week 10: July 27 - August 2**
- Implement `QuadraticDragForce`
- Add tests for magnitude and direction behavior
- Refactor any shared drag-related logic if appropriate
- Address review comments across damping and drag PRs

**Phase 4: Stabilization, Documentation, and Stretch Goals**
August 3, 2026 - August 16, 2026

**Week 11: August 3 - August 9**
- Focus on documentation and examples for all implemented models
- Add or improve regression tests
- Work on mentor feedback on open PRs
- Polish API consistency, validation, and error messages

**Week 12: August 10 - August 16**
- Final cleanup and review-driven stabilization
- If the core deliverables are already in good state, I’ll begin implementing one optional extension.

**Final Submission Period: August 17, 2026 - August 24, 2026**
- Finalize documentation and project summary
- Submit the final work
- Address any last review-driven fixes
- Ensure the completed work is organized and documented

This is the expected timeline, in case of any interruptions to this, I’ll make sure to inform mentors in advance and compensate in before or later weeks. Mostly, there wouldn’t be any disturbances to this timeline and I would be able to spend the mentioned amount of time for this project.

## References
1. [GSoC 2025 Proposals on SymPy wiki](https://github.com/sympy/sympy/wiki/GSoC-2025-Current-Applications)
2. [Learn Multibody Dynamics by Jason Moore](https://moorepants.github.io/learn-multibody-dynamics/)
3. [Drag Force and Terminal Speed on OpenStax](https://openstax.org/books/university-physics-volume-1/pages/6-4-drag-force-and-terminal-speed)
4. [MIT OpenCourseWare Dynamics and Control 1 Lecture notes](https://ocw.mit.edu/courses/2-003j-dynamics-and-control-i-spring-2007/pages/lecture-notes/)
