This report summarizes the work done in my GSoC 2020 project, **Implementation of Vector Integration** with SymPy.  Blog posts with step by step development of the project are available at [friyaz.github.io](https://friyaz.github.io).

## About Me
I am Faisal Riyaz and I have completed my third year of B.Tech in Computer Engineering student from Aligarh Muslim University.

## Overview
The goal of the project is to add functions and class structure to support the integration of scalar and vector fields over curves, surfaces, and volumes. My mentors were [Francesco Bonazzi](https://github.com/Upabjojr) (Primary) and [Divyanshu Thakur](https://github.com/divyanshu132).

I think I realized many of the goals that I described in my proposal, though there were some major differences in the plan and actual implementation.

## Work Completed
Here is a list of PRs which were opened during the span of GSoC:
* [#19472](https://github.com/sympy/sympy/pull/19472)

* [#19539](https://github.com/sympy/sympy/pull/19539)

* [#19580](https://github.com/sympy/sympy/pull/19580)

* [#19650](https://github.com/sympy/sympy/pull/19650)

* [#19681](https://github.com/sympy/sympy/pull/19681)

* [#19807](https://github.com/sympy/sympy/pull/19807)

* [#20000](https://github.com/sympy/sympy/pull/20000)

* [#19883](https://github.com/sympy/sympy/pull/19883)

Issue [#19320](https://github.com/sympy/sympy/issues/19320)

### Defining Regions with their parametric equations 
```python
>>> from sympy.vector import CoordSys3D, ParametricRegion
>>> from sympy.abc import r, theta, phi, t, x, y, z
>>> from sympy import pi, sin, cos

>>> circle = ParametricRegion((4*cos(theta), 4*sin(theta)), (theta, 0, 2*pi))
>>> disc = ParametricRegion((r*cos(theta), r*sin(theta)), (r, 0, 4), (theta, 0, 2*pi))

>>> box = ParametricRegion((x, y, z), (x, 0, 1), (y, -1, 1), (z, 0, 2))
>>> vector_integrate(1, box)
4
>>> vector_integrate(1, circle)
8*pi
>>> vector_integrate(1, disc)
16*pi
```
### Integration over objects of `geometry` module
```python 
>>> from sympy.geometry import Segment, Polygon
>>> triangle = Polygon((0, 0), (1, 0), (1, 1))
>>> circle2 = Circle(Point(2, 3), 6)
>>> s = Segment(Point(4, 3, 9), Point(1, 1, 7))
```
### Implictly defined Regions
```python
>>> circle1 = ImplicitRegion((x, y), (x-2)**2 + (y+3)**2 - 4)
>>> parabola = ImplicitRegion((x, y), (y - 3)**2 - 4*(x + 6))
>>> ellipse = ImplicitRegion((x, y), (x**2/4 + y**2/16 - 1))
>>> rect_hyperbola = ImplicitRegion((x, y), x*y - 1)
>>> sphere = ImplicitRegion((x, y, z), Eq(x**2 + y**2 + z**2, 2*x))
```