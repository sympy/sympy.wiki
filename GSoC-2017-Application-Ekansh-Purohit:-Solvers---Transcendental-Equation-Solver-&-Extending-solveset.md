**NOTE: This proposal is not yet complete and will be updated soon**
## About Me
### Username and Contact Information

**Name**: Ekansh Purohit

**Age**: 20

**University**: [International Institution of Information Technology, Hyderabad](https://www.iiit.ac.in/)

**E-mail**: ekansh.purohit@research.iiit.ac.in

**IRC handle**: E-DEA

**Github Username**: E-DEA

### Personal background
Hello, I'm Ekansh Purohit, a second year undergraduate student pursuing a degree in (B.Tech + M.S.) in Computer Science at International Institute of Information Technology, Hyderabad, India.

I gained interest in coding and Open Source contribution at the end of my high school and since then then have learned various programming languages which include C, C++, Python and Swift. I have been working in these languages for a year now and have explored them up to a considerable extent and also created many projects based on these like:

1. Meeting Minutes creator(using Web2py)

2. A Tetris Game(using pygame)

3. A custom Brick-Breaker game(using OpenGL3.0)

4. A modified version of game - Bloxorz(called Tumblerz using OpenGL3.0)

5. A mobile application for Fabulyst(on iOS using swift)

Apart from all these, after coming to college I have learned various technologies and frameworks like OpenGL3.0, WebGL, MySQL, Latex etc. to make various kinds of applications or handle data. Also i have learned how to work with various control version systems like Git and Mercurial.

I work on Ubuntu 16.04 LTS with Atom and Sublime Text as my primary text editors. I use this combination of platform and text-editors as they are very user-friendly and powerful with various extensions already available in them and also because of already existing group of developers on various forums where I can get a solution whenever required.

I love working and contributing in python because of it's simple syntax and powerful functions for text and expression processing. It's design philosophy which emphasizes code readability (notably using whitespace indentation to delimit code blocks rather than curly braces or keywords), and a syntax which allows programmers to express concepts in fewer lines of code than possible in languages such as C++ or Java particularly interests me to work in it.

I have been working on sympy for quite some time now and I found these features to be very interesting and are my favorites:

1. Ability to make and use various geometrical objects as variables like a line, ellipse, polygon etc. Also use many such geometrical objects to find intersections, areas of common portion etc. with other objects.

`````
>>> from sympy import *
>>> from sympy.geometry import *
>>> x = Point(0, 0)
>>> y = Point(1, 1)
>>> z = Point(2, 2)
>>> zp = Point(1, 0)
>>> Point.is_collinear(x, y, z)
    True
>>> t = Triangle(zp, y, x)
>>> t.area
    1/2
>>> t.medians[x]
    Segment(Point2D(0, 0), Point2D(1, 1/2))
>>> m = t.medians
>>> intersection(m[x], m[y], m[zp])
    [Point2D(2/3, 1/3)]
>>> c = Circle(x, 5)
>>> l = Line(Point(5, -5), Point(5, 5))
>>> c.is_tangent(l)
    True
>>> l = Line(x, y)
>>> c.is_tangent(l)
    False
>>> intersection(c, l)
    [Point2D(-5*sqrt(2)/2, -5*sqrt(2)/2), Point2D(5*sqrt(2)/2, 5*sqrt(2)/2)]
``````

2. The quantum harmonic oscillator in 3-D in Physics module in which we can find various attributes for a harmonica oscillator like it's energy and radial wave-function.

``````
>> from sympy.physics.sho import E_nl
>>> from sympy import symbols
>>> x, y, z = symbols('x, y, z')
>>> E_nl(x, y, z)
    z*(2*x + y + 3/2)
>>> var("r nu l")
    (r, nu, l)
>>> R_nl(0, 0, 1, r)
    2*2**(3/4)*exp(-r**2)/pi**(1/4)
``````

3. The ability of sympy to solve any recurrence relation using `rsolve` in solvers module.

`````
>>> from sympy import Function, rsolve
>>> from sympy.abc import n
>>> y = Function('y')
>>> f = (n - 1)*y(n + 2) - (n**2 + 3*n - 2)*y(n + 1) + 2*n*(n + 1)*y(n)
>>> rsolve(f, y(n))
    2**n*C0 + C1*factorial(n)
>>> rsolve(f, y(n), { y(0):0, y(1):3 })
    3*2**n - 3*factorial(n)
`````

# Project Overview
## The Problem & Motivation
sympy already has a very powerful `solve` function which takes parameters `(function, symbols, flags)` as input and algebraically solves equations and system of equations.
Currently, the supported types include:

- polynomial
- transcendental
- piecewise combinations of the above
- systems of linear and polynomial equations
- systems containing relational expressions.

The output varies according to the input and can be seen by examples:
- boolean or univariate Relational

````
>>> solve(x < 3)
    (-oo < x) & (x < 3)
````

- single expression and single symbol that is in the expression

````
>>> solve(x - y, x)
    [y]
>>> solve(x - 3, x)
    [3]
>>> solve(Eq(x, 3), x)
    [3]
````

- single expression and more than 1 symbol

````
>>> solve(x - y**2, x, y)
    [{x: y**2}]
>>> solve((a + b)*x - b + 2, a, b)
    {a: -2, b: 2}
>>> solve((a + b)*x - b**2 + 2, a, b, set=True)
    ([a, b], {(-sqrt(2), sqrt(2)), (sqrt(2), -sqrt(2))})
>>> solve(x**2 - y**2/exp(x), y, x)
    [{y: -x*sqrt(exp(x))}, {y: x*sqrt(exp(x))}]
````

- to always get a list of solution mappings, use flag dict=True
````
>>> solve(x - 3, dict=True)
    [{x: 3}]
````

- to get a list of symbols and set of solution(s) use flag set=True
````
>>> solve([x**2 - 3, y - 1], set=True)
    ([x, y], {(-sqrt(3), 1), (sqrt(3), 1)})
````

But it has a lot of major issues like:

1. It doesn't have a consistent output for various types of solutions & it needs to return a lot of types of solutions consistently:

- Multiple solutions: `x**2 == 1`
- No Solution: `x**2 + 1 == 0; x is real`
- Interval of solution: `floor(x) == 0`
- Infinitely many solutions: `sin(x) == 0`
- Multivariate functions with point solutions `x**2 + y**2 == 0`
- Multivariate functions with non point solution `x**2 + y**2 == 1`
- System of equations `x + y == 1` and `x - y == 0`
- Relational `x > 0`
- And the most important case "We don't Know"

2. The input API is a mess, there are a lot of parameters. Many of them are not needed and they makes it hard for the user and the developers to work on solvers.

3. There are cases like finding the maxima and minima of function using critical points where it is important to know if it has returned all the solutions. `solve` does not guarantee this.

`solveset` was implemented as a GSOC Project in 2014 by [Harsh Gupta](https://github.com/sympy/sympy/wiki/GSoC-2014-Application-Harsh-Gupta:-Solvers) and has a much cleaner input and output interface. The problem with `solveset` is that it is not yet at par in functionality with the `solve` function and cannot calculate solutions for many cases for which it raises `Not Implemented Error`.

It solved many of the above listed issues like returning multiple and infinitely many solutions.For example:
for `sin(x) = 0`, `solveset` returns `{2⋅n⋅π | n ∊ ℤ} ∪ {2⋅n⋅π + π | n ∊ ℤ}` whereas `solve` only returns `[0, π]`.
Also, `solveset` returns a solution only when it can guarantee that it returns all solutions.

My project would be mainly concerned with:

- Making a new transcendental equation solver (`transolve`) which will effectively use `bivariate.py` and will be much more modular and extensible as compared to the present method (`_tsolve`). Also, I would like to add a `Set` output interface to `transolve` which would enable it to be used by `solveset` to solve Transcendental equations much more effectively and quickly and also make the code base for the solvers module much more cleaner and efficient.

- Integrating helper solvers like `linsolve`, `nonlinsolve` and `solve_decomposition` with `solveset` which will make it capable of solving a system of equations and for more than one variable.

- Building the set infrastructure to handle multidimensional ImageSet along with the development in solvers to ensure that the set functionality is maintained in `solveset` with the updated set infrastructure.

- Improve the trigonometric solver of `solveset` and handle trigonometric system of equations seperately in `nonlinsolve` so that it handles trigonometric and transcendental equations correctly all the time. 
 
## Progress & Discussions till now
## My Plan
## Execution
## How do I fit in ?
## References