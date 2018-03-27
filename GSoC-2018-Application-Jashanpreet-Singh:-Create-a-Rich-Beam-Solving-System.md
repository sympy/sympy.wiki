# About Me

## Basic Information

| **Heading**  |  **Details** |
|---|---|
| **Name**  | Jashanpreet Singh  |
| **Email**  | jashansingh.4398@gmail.com  |
|  **University** |  [Thapar Institute of Engineering and Technology, India](http://thapar.edu) |
| **Github profile**  | [jashan498](https://github.com/jashan498)  |
| **Time zone**  |  IST (UTC +5:30) |


## Personal Background
I am a second-year undergraduate student pursuing a Bachelors degree _(B.E.)_ in _Computer Engineering_ at Thapar Institute of Engineering and Technology, India. I was introduced to programming about three years ago. I have taken courses in Higher Mathematics and physics including Linear Algebra, Discrete Mathematics, Engineering Mathematics - I, II & III, mechanics, thermo-fluids and solids, and structures as well as in Computer Science including Data Structures and Algorithms and operating systems. My major interest lies in the field of machine learning (especially neural nets).


## Programming Details
* I work on Ubuntu 16.04 LTS machine with Atom as my primary text editor because of its user-friendliness. 

* I have been programming for about 3 years and using C/C++ from then. I am also proficient in Python having 2 over 2 years of experience. 
* I mostly have used python to do my personal projects. My [GitHub](https://github.com/jashan498) contains all the projects I've taken up till now.

* I am familiar with Mercurial and Git as version control and use pdb for debugging.

## Contributions to SymPy

I got introduced to SymPy in Dec 2017 and started contributing since then. Here is the list of all of my [contributions](https://github.com/pulls?q=is%3Apr+author%3Ajashan498+archived%3Afalse+is%3Aclosed) along with their description in chronological order: 


* **(Merged)** PR [#13829](https://github.com/sympy/sympy/pull/13829) : Implementation of `interpolating_spline` for symbolic interpolation of B-splines. The function returns a spline of degree `d` for given `X` and `Y` values.
 
* **(Merged)** PR [#13888](https://github.com/sympy/sympy/pull/13888) : Replaced `<=` operator with `.is_nonpositive`.

* **(Merged)** PR [#13878](https://github.com/sympy/sympy/pull/13878) : Added `_cdf` method for some probability distributions which returned precomputed CDF. It made evaluation of cdf much faster as now there was no need to integrate `pdf` in order to obtain `cdf`.Fixed #13830

* **(Merged)** PR [#13969](https://github.com/sympy/sympy/pull/13969) : Added `_print_Relational` method for `PyhtonCodePrinter`. Before this `pycode` gave error on printing realtional operators. `_print_Piecewise` was also improvised to generate an executable python code.

* **(Merged)** PR [#13941](https://github.com/sympy/sympy/pull/13941) : Added `_solve_trig2` helper function to `solve trignometric equations which previously gave error`. `_solve_trig2` function gets called everytime the primary helper function (`_solve_trig1`) cant solve a equation. Fixed #13899

* **(Merged)** PR [#14026](https://github.com/sympy/sympy/pull/14026) : increased number of iterations by one inside `is_in` used by `has`. Fixed #14025

* **(Closed)** PR [#14054](https://github.com/sympy/sympy/pull/14054) : The issue was evaluation of conditions like `(0 <= x) & Eq(x, 2*pi)` to `True` without any constraint of `Eq(x, 2*pi)` which produced wrong evaluation of `_intervals`.

* **(Merged)** PR [#14029](https://github.com/sympy/sympy/pull/14029) : `changed **args argument of special and ortho polyomials to polys=False` inside polys. Fixed #14028

* **(Merged)** PR [#14104](https://github.com/sympy/sympy/pull/14104) : `stringPict` instance was replaced by `prettyForm`s instance inside `_print_DiracDelta`. Fixed #14101

* **(Open)** PR [#14121](https://github.com/sympy/sympy/pull/14121) : added few conditions to avoid wrapping of `Tuple` by a list which caused `TypeError` inside `cse` for Tuples containing matrices. Fixes #14118

* **(Merged)** PR [#14003](https://github.com/sympy/sympy/pull/14003) : Implemented `_print_Symbol` for `fcode`. `Fortran` is a case-insensitive language and earlier symbols like `X` and `x` were printed without taking care of it by `fcode`. But after this PR `fcode(exp(x_) + sin(x*y) + cos(X*Y))` returns `exp(x_) + sin(x*y) + cos(X__*Y_)`.

* **(Open)** PR [#14132](https://github.com/sympy/sympy/pull/14132) : Added a check and `Piecewise` for returns of `gosper_sum` in the cases when denominator of the `Sum` tends to zero. Fixes #14129

* **(Merged)** PR [#14166](https://github.com/sympy/sympy/pull/14166) : `changed \mathcal{O} to \big{O}` inside `_print_Order` of `LatexPrinter`. Fixed #14163

* **(Open)** PR [#14150](https://github.com/sympy/sympy/pull/14150) : output of `cse` should be of form `(List(Symbol, expression), List(reduced_exprs))` but on some inputs the second list gave a `Tuple` of `reduced_exprs` instead of reduced expression themselves.  

* **(Merged)** PR [#14188](https://github.com/sympy/sympy/pull/14188) : `removed newline before :members:` and disabled `autodoc_inherit_docstrings`. Fixed #14187

* **(Merged)** PR [#14225](https://github.com/sympy/sympy/pull/14225) : Changed `isinstance(eq, bool) or eq.is_Atom` to `not isinstance(eq, Basic) or eq.is_Atom` so that `is_Atom` property is used only on `Basic` instances . Fixed #14216

* **(Open)** PR [#14207](https://github.com/sympy/sympy/pull/14207) : parenthesises non-evaluated `Pow` when exponent is `-1`. Earlier `Mul(-2, u, Pow(Mul(a,a,evaluate=False), -1, evaluate=False), evaluate=False)` gave `-2*u/a*a`. This PR corrects it to `-2*u/(a*a)`. Fixes #14160

* **(Merged)** PR [#14180](https://github.com/sympy/sympy/pull/14180) : Added `_print_log` that allows custom printing of logarithmic functions by accepting ln_notation as a boolean (default=False) keyword argument. Fixed #14175

* **(Merged)** PR [#14248](https://github.com/sympy/sympy/pull/14248) : Earlier expression containing `MatrixSymbol` were printed like `(-1)*B + (-1)*A*B + A`, `-B + -A⋅B + A` and `'-1 B + -1 A B + A'` by `str`, `pretty` and `latex` printers respectively. After this PR, outputs changed to `-B - A*B + A`, `-B -A⋅B + A` and `'-B - A B + A'`. Fixed #14237

* **(Merged)** PR [#14317](https://github.com/sympy/sympy/pull/14317) : Earlier `latex` printed `Poly` as an `Expr` instance (`poly.as_expr`) which made monomials of `Poly` to have a different order when printed. Fixed #14316

* **(Open)** PR [#14308](https://github.com/sympy/sympy/pull/14308) : Improves `pretty` printing of vectors having fractional scalars. Fixes #12675

* **(Merged)** PR [#14342](https://github.com/sympy/sympy/pull/14342) : Instead of wrapping negative nodes with `ast.UnaryOp()`, this PR wrapped the negative terms with a `Call` instance of `Mul` having `-1` as one of its argument. Earlier `sympify('2*2 - 2*2 ', evaluate=False)` gave `-4 + 2*2`. Now it is `-2*2 + 2*2`. 
Fixed #11095

* **(Open)** PR [#14446](https://github.com/sympy/sympy/pull/14446) : `slope` and `deflection` functions of `continuum_mechanics` now returns a partially evaluated value rather than a wrong one.

* **(Open)** PR [#14453](https://github.com/sympy/sympy/pull/14453) : Added more beam deflection problems in `continuum_mechanics` documentation.

* **(Merged)** PR [#14455](https://github.com/sympy/sympy/pull/14455) : `ConditionSet(f, symbol, domain)` was changed to `ConditionSet(symbol, Eq(f, 0), domain)`.

* **(Merged)** PR [#14458](https://github.com/sympy/sympy/pull/14458) : Raises `NotImplementedError` whenever limit approaches `zoo`. Fixed #14456

* **(Merged)** PR [#14535](https://github.com/sympy/sympy/pull/14535) : `_solve_trig` was modified to return a better solution(if exists) instead of `ConditionSet`. Also, `_solve_trig2` was made capable of handling a corner case.

* **(Open)** PR [#14551](https://github.com/sympy/sympy/pull/14551) : `_solve_trig` was modified to return a better solution(if exists) instead of `ConditionSet`. Also, `_solve_trig2` was made capable of handling a corner case.

# The Project

## Overview and motivation

In GSoc 2016 `continuum_mechanics` module was implemented using `SingularityFunction`. I was first introduced to this module a few months back, when I used this for solving some beam problems in my tutorial sheets as I am having a course of Solids and Structures(UES010) at my university this semester. The simplicity and cleanness in the logic implemented in this module increases my likeliness towards it. 
My proposal aims at making the current `continuum_mechanics` module more robust and increasing its capabilities to solve different type of beam systems. As I have just completed this section from my course, I am familiar with required theory and also have gone through a variety of beam problems. 
My primary motivation for this project is my liking towards the field of mechanics in general. A blog was maintained last time when this project was introduced and honestly it helped me alot to know ins and outs of this module in less time. I would love to create a blog continuing from there, so that it can be easier for others to expand this module.

## Implementation plan

I would like to work in a systematic way by focussing different aspects of project one at a time. So, I have planned to divide my work into four stages. Each stage serves a general purpose

* **stage 1** : This would mainly focus on improving beam solving capabilitiesthe  of the module. Also, some necessary and missing functions would be implemented.

* **stage 2** : This would aim at the implementation of new type of beam problems which earlier were unsolvable(Along with implementation of Support class which would make the system more neat and robust).

* **stage 3** : Implementation of `3Dbeam` class.

* **stage 4** : Plotting.

Beginning of each stage would be marked by creation of a Pull Request with some sub-tasks in it. After completion of each stage we will have code that can be merged with the codebase, after the tests pass, and used right away.

## Stage 1
## 1.1 Solving statically indeterminate beams
A strucure in which the laws of statics are not sufficient to determine all the unknown forces or moments is said to be [Statically indeterminate](https://en.wikipedia.org/wiki/Statically_indeterminate). Current Beam class only uses static equilibrium equations to solve the unknown reactions. So, Statically indeterminate beam problems in beam class cant solve for reaction forces.
```
                          12 KN
  \\\\|                    ||
  \\\\|                    \/
  \\\\|________________________________
  \\\\|________________________________|                              
  \\\\|          :          :         oo
  \\\\|----------|----------|----------|  

          2.0 m      2.0 m      2.0 m
```
for the above example:
```
In  [] : E,I,M,V, V2 = symbols('E I M V V2')

In  [] : b = Beam(6, E, I)

In  [] : b.apply_load(V, 0, -1)

In  [] : b.apply_load(M, 0, -2)

In  [] : b.apply_load(12, 4, -1)

In  [] : b.apply_load(V2, 6, -1)

In  [] : b.solve_for_reaction_loads(V, M, V2)

In  [] : b.load

Out [] :
          -1                 -1                  -2             -1
V₂⋅<x - 6>   + (-V₂ - 12)⋅<x>   + (6⋅V₂ + 48)⋅<x>   + 12⋅<x - 4>  

```

Clearly `V` and `V2` are still present in the `load`. But `SingularityFunction` can be used to solve this problem. 

**Another example is any system having more than two supports(or one fixed support)**. Therefore inability to solve statically indeterminate beams also prevents us using more than two supports in any beam system.

But SingularityFunction can be used to solve this problem. As explained in this [course vedio](https://www.coursera.org/learn/materials-structures/lecture/0MFpw/module-13-solve-a-statically-indeterminate-beam-structure-problem-using), such structures are analyzed by writing the appropriate equations of static equilibrium and additional equations pertaining to the deformation and constraints known as compatibility condition. 

So, we can use `boundary_conditions` to compute `slope` and `deflection` in term of reactions, thus obtaining required number of compatibility condition.

So the pseudo code should look like

```
Compute static indeterminacy of the beam
If  static indeterminacy not equals zero
	If  static indeterminacy ==  boundary_conditions
		Compute  slope or deflection(or both) using them
		Solve the system of equations and find reactions
else 
	return unevaluated reactions
```


## 1.2 Solving Non-Prismatic Beam

In case of a non-prismatic beam, the flexural rigidity _EI_ is variable and till now we were considering second moment is constant throughout the length of beam and Material of the beam is homogenous and isotropic (Constant E). 

Beam examples with variable cross-section(or elastic modulus) are not very uncommon. Like consider this example

![variable moment](https://github.com/Flyinghawk1/GSoC_proposal/blob/master/variable_momemt.png)

Currently we compute **slope** as 

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{150}&space;\theta&space;=&space;\frac{1}{E*I}\int&space;M(x)dx" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;\theta&space;=&space;\frac{1}{E*I}\int&space;M(x)dx" title="\theta = \frac{1}{E*I}\int M(x)dx" /></a>
</p>

which is correct as _I_ and _E_ are constant and thus can betaken outside of integral. But when any of them is a function of length of beam, the situatuion change. Therefore we would handle such problems in the following way

1. `shear_force` and `bending_moment` are evaulated in the similar way we find them in normal beams

2. Check if `I` is the function of `x`

3. If it is, then find slope using

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{150}&space;\theta&space;=&space;\int&space;\frac{M(x)}{E*I(x)}dx" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;\theta&space;=&space;\int&space;\frac{M(x)}{E*I(x)}dx" title="\theta = \int \frac{M(x)}{E*I(x)}dx" /></a>
</p>

**Note** : M(x) is wriiten in terms of `SingularityFunction`, so in these cases we will have to `rewrite` M(x) in terms of `Piecewise` and then integrate.

4. Then compute deflection(as usual)

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{150}&space;\nu&space;=&space;\int&space;\theta&space;dx" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;\nu&space;=&space;\int&space;\theta&space;dx" title="\nu = \int \theta dx" /></a>
</p>

## 1.3 Point Of Contraflexure 

Point of Contraflexure is the point where Bending moment diagram changes its sign from +ve to -ve or vice-versa (or where value of bending moment is zero). In other words we can say, it gives details of location where the beam transits form Sagging to Hogging phase of bending and Vice-Versa.
```
     - point_cflexure() : returns point of contraflexure.
```


## 1.4 Maximum Deflection

Position and value of maximum deflection in a beam can be of interest. For simply supported beams, the maximum deflection occurs where the slope is zero. Thus the position of maximum deflection is found out by equating the slope equation zero.

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{150}&space;\frac{d&space;v}{dx}&space;=&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;\frac{d&space;v}{dx}&space;=&space;0" title="\frac{d v}{dx} = 0" /></a>
</p>

while for Cantilever Beam, this occurs at the free support end. In case of single/double overhanging beams, we can compare both: the point where slope becomes zero and the overhanging end. We can have a similar method for the max bending moment (would occur at the point of zero shear force), maximum shear force and finding point where [Pure bending](https://en.wikipedia.org/wiki/Pure_bending) occurs can be implemented.

        - `max_delfection()` : returns point of maximum deflection along with its 
                               value as a dictionary.

        - `max_bmoment()`    : returns point at which maximum bending moment occurs  
                               along with its value as a dictionary.
 
        - `max_shearforce()` : returns point of maximum shear force along with its 
                               value as a dictionary.

        - `pure_bending()`   : returns point of zero shear force.


## 1.5 Function to remove load
I myself have faced this problem many times. While solving beam problems if you miss-type a load value or just simply want to remove a load, you will have to instantiate whole `Beam` from scratch again. There is no **abstract** way to remove a load once applied and moreover it's as simple as:
```
def remove_load(self, value, start, order, end=None):
    x = self.variable
    value = sympify(value)
    start = sympify(start)
    order = sympify(order)

    if value*SingularityFunction(x, start, order) in self._load.args:
        self._load -= value*SingularityFunction(x, start, order)

        if end:
            if order == 0:
                self._load += value*SingularityFunction(x, end, order)

            elif order.is_positive:
                self._load += value*SingularityFunction(x, end, order) 
                                  + value*SingularityFunction(x, end, 0)

            else:
                raise ValueError("""Order of the load should be positive.""")
```


## Stage 2
## 2.1 Connected Beams

### Theory
Singularity functions can be elegantly used to overcome discontinuities in the various
loads acting on the entire beam, but they cannot blaze the various loads for the entire beam when the beam has one or more discontinuities in its slope when the loads are applied to act on it. In fact, singularity functions
cannot be above the rules of mathematics that require a function to have continuous slopes in a domain if it is to be integrated or differentiated in that domain (in our case its beam).

If a beam is composed of two or more segments that are connected, say for example, by hinges (e.g., a Gerber
beam), then the beam has discontinuous slopes at the hinge connections when loads are applied
to act on it. In such a case, the deflections and any statically indeterminate reactions must be analyzed
by dividing the beam into segments, each of which must have no discontinuity in slope.
Otherwise, erroneous results will be reached. 

Current `Beam` class can't solve such systems because it misses out the above fact (along with the absence of a way to represent connected beams). We can break the implementation of this in two steps:

#### Type of connections 

After going through some books I found following three type of connections were common to occur in beam problems

<table class="tg" align="center">
  <tr>
    <th class="tg-yw4l"><b>Type Of Connection</b></th>
    <th class="tg-yw4l"><b>Figure</b></th>
    <th class="tg-yw4l"><b>Number Of Reactions</b></th>
    <th class="tg-yw4l"><b>Boundary Conditions</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l" align="center">Hinged Connection</td>
    <td class="tg-yw4l" align="center"><img src = http://www.engineeringwiki.org/w/images/thumb/2/27/HingeBanana.png/150px-HingeBanana.png></td>
    <td class="tg-yw4l" align="center">2 (No moment)</td>
    <td class="tg-yw4l" align="center">M=0</td>
  </tr>
  <tr>
    <td class="tg-yw4l" align="center">Fixed Connection(along the axis)</td>
    <td class="tg-yw4l" align="center"><img src = https://github.com/Flyinghawk1/GSoC_proposal/blob/master/Composite_beam.png width="270" height="180"></td>
    <td class="tg-yw4l" align="center">3</td>
    <td class="tg-yw4l" align="center">**No need**</td>
  </tr>
  <tr>
    <td class="tg-yw4l" align="center">Fixed Connection(at 90 degrees)</td>
    <td class="tg-yw4l" align="center"><img src = https://github.com/Flyinghawk1/GSoC_proposal/blob/master/DEFLECTION_JOIN.png width="180" height="180"></td>
    <td class="tg-yw4l" align="center">3</td>
    <td class="tg-yw4l" align="center">dΘ = 0</td>
  </tr>
</table>

So as we can see in the above table, each type of connection has some `Boundary_conditions` which can help us in making these systems solvable.

#### Solving the system

Now each type of composite beam system is solved differently

##### a. beams connected with a hinge
<p align="center">
<img src=https://github.com/Flyinghawk1/GSoC_proposal/blob/master/hinge.png>
</p>

After finding reactions on the composite system as a whole, all we have to do is to split the system at a hinge. As **moment** due to hinge is **0**, only one reaction force perpendicular to each sub-beam which would be [equal and opposite](https://en.wikibooks.org/wiki/Statics/Method_of_Joints). So the above system gets decomposed/solved as shown in the figure.

<p align="center">
<img src=https://github.com/Flyinghawk1/GSoC_proposal/blob/master/hing2.png>
</p>

So for the first sub-beam **bending_moment**, **slope** and **deflection** equations are as follow

![beam1_hinge](https://github.com/Flyinghawk1/GSoC_proposal/blob/master/beam1_hinge.png)

**Deflection at hinge**(for boundary_condition of next sub-beam):


![deflection at hinge](https://github.com/Flyinghawk1/GSoC_proposal/blob/master/HINGE_DEFLECTION_BCOND.png)

let **x2**(later would be substituted by **x - 7** when combining both sub-beams) represent length of scond sub-beam.


**Second beam**

![beam2_hinge](https://github.com/Flyinghawk1/GSoC_proposal/blob/master/beam2.png)

Thus any equation for the entire system would be sum of corresponding equations of both the sub-beams. Hence, delfection for above beam system woul look like

```
⎧             3                        4                3                 4         
⎪ - 4.16⋅x  +  83.93⋅x  + 1.25⋅<x - 2>  -  11.67⋅<x - 5>  -  1.25⋅<x - 5>          
⎪ ─────────────────────────────────────────────────────────────────────────   for x <7
⎪                                   E⋅I                                          
⎨                                                                             
⎪                                   3               2                           
⎪         50.45⋅x  -  0.4165⋅(x - 7)  + 3.65⋅(x - 7)  -  426.05                  
⎪  ───────────────────────────────────────────────────────────────────────   for x <10
⎩                                   E⋅I                                          
```

##### b. Axially fixed beams

This would be another cake walk for our `Beam` class as we can consider the whole system as a single beam but variable `E` and `I` values. So equation for `slope` of our deflected beam(**L** being the total length of system) becomes:

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{150}&space;\int_0^{L}&space;\frac{M}{&space;E&space;I}&space;dx\quad&space;=\quad&space;\int_0^{l_1}&space;\frac{M}{&space;E_1\&space;I_1}&space;dx\quad&space;&plus;\quad&space;\int_{l_1}^{l_2}&space;\frac{M}{&space;E_2\&space;I_2}&space;dx" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;\int_0^{L}&space;\frac{M}{&space;E&space;I}&space;dx\quad&space;=\quad&space;\int_0^{l_1}&space;\frac{M}{&space;E_1\&space;I_1}&space;dx\quad&space;&plus;\quad&space;\int_{l_1}^{l_2}&space;\frac{M}{&space;E_2\&space;I_2}&space;dx" title="\int_0^{L} \frac{M}{ E I} dx\quad =\quad \int_0^{l_1} \frac{M}{ E_1\ I_1} dx\quad +\quad \int_{l_1}^{l_2} \frac{M}{ E_2\ I_2} dx" /></a>
</p>

##### c. Perpendicular beams

Let's talk about an example similar to discussed [here](https://www.physicsforums.com/threads/mechanics-of-materials-deflection-of-an-l-shaped-beam.723662/)(in our case beams would have negligible thickness).
The approach would be to solve the system as two independent beams. But there is a catch here that when we will break the perpendicular **fixed** join, we would be needing another equation to solve for internal reactions/unknowns. The another equation would be obtained from the fact as **connection cannot rotate**, the angle between slope of two beams would remain same, that is:


<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{150}&space;\frac{d&space;v_1}{dx}&space;*&space;\frac{d&space;v_2}{dx_p}=&space;-1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;\frac{d&space;v_1}{dx}&space;*&space;\frac{d&space;v_2}{dx_p}=&space;-1" title="\frac{d v_1}{dx} * \frac{d v_2}{dx_p}= -1" /></a>
</p>

### Output API 
So there would be new `join` function which would take two attributes:

        - `Beam` : a `Beam` class object.
        - `Type_of_connection` : `fixed` or `hinged`. Default set to `Fixed`.
        - `angled` : `True` when both beams are perpendicular. Default set to `False`

So to join Beam `b2` to `b1` the code would be:
```
In  [] : E1, I1, E2 ,I2 = symbols('E1 I1 E2 I2')

In  [] : b1 = Beam(6, E1, I1)

In  [] : b2 = Beam(4, E2, I2)

In  [] : b.join(b2, fixed, angle=False)
```


## 2.2 Solving non-horizontal beams
Current `Beam` class has `Length`, `Young's Modulus`, `Moment of Inertia`, `load`, `bc_slope` and `bc_deflection` as attributes. We initialize a beam like `Beam(length, E, I)` where `E` and `I` are `Young's Modulus` and `Moment of Inertia` respectively and `length` is a `Symbol`(or a number).

The above API works fine but it also crushes any **possibility to solve a system having non-horizontal beams** or any **system having loads which are not perpendicular to beam**.

To overcome all these issues, I will allow the following attributes to be more than just a `Symbol`:

          - `length` : Length can now be a `vector` or a Symbol.
                       If `length` is not a vector, x-axis(horizontal) would be taken 
                       as default direction.
          
          - `load` :  Load can now be a `vector` or a Symbol.
                      If `length` is not a vector, y-axis(vertical) would be taken 
                      as default direction.

This Modifies API without any conflict with the older one as a beam with symbolic/numeric `length` would never get affected by this change.

If any of `length` or `load` is a vector then take the component of load perpendicular to the length of beam. Suppose _A_ is the length vector of beam and _B_ is the load applied then

<p align="center">
<a href="https://www.codecogs.com/eqnedit.php?latex=\dpi{150}&space;proj_{B}(A)&space;=&space;\frac{A&space;\cdot&space;B}{B&space;\cdot&space;B}\,&space;B\quad&space;and\quad&space;proj_{B^{\perp}}(A)&space;=&space;A&space;-&space;proj_{B}(A)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\dpi{150}&space;proj_{B}(A)&space;=&space;\frac{A&space;\cdot&space;B}{B&space;\cdot&space;B}\,&space;B\quad&space;and\quad&space;proj_{B^{\perp}}(A)&space;=&space;A&space;-&space;proj_{B}(A)" title="proj_{B}(A) = \frac{A \cdot B}{B \cdot B}\, B\quad and\quad proj_{B^{\perp}}(A) = A - proj_{B}(A)" /></a>
</p>

So after finding the projection of load perpendicular to the beam, we can simply use all the functions of our class by using its magnitude.


Suppose we have to solve a problem in which beam of length `l` is supported at an angle of `theta` with the horizontal and a point load is applied at the end of the beam along negative `y-axis`. The output API of this system would look like:
```
In  [] : from sympy.vector import CoordSys3D

In  [] : N = CoordSys3D('N')

In  [] : length = l*cos(theta)*N.i + l*cos(theta)*N.j

In  [] : b = Beam(length, E, I)

In  [] : b.apply_load(3, l*cos(pi/6), -1)   # As default direction is set 
                                            # along y-axis
```
## 2.3 Support Class

A beam has to be supported by [support structures](http://web.mit.edu/4.441/1_lectures/1_lecture13/1_lecture13.html) at least at two points in order to remain static. Each support structure applies reaction forces on the object in particular directions.

<table class="tg" align="center">
  <tr>
    <th class="tg-yw4l"><b>Type Of Support</b></th>
    <th class="tg-yw4l"><b>Figure</b></th>
    <th class="tg-yw4l"><b>Number Of Reactions</b></th>
    <th class="tg-yw4l"><b>Boundary Conditions</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l" align="center">Pinned</td>
    <td class="tg-yw4l" align="center"><img src = https://upload.wikimedia.org/wikipedia/commons/thumb/2/24/Hinged_support_reaction.svg/150px-Hinged_support_reaction.svg.png></td>
    <td class="tg-yw4l" align="center">2</td>
    <td class="tg-yw4l" align="center">y=0</td>
  </tr>
   <tr>
    <td class="tg-yw4l" align="center">clamed</td>
    <td class="tg-yw4l" align="center"><img src = https://upload.wikimedia.org/wikipedia/commons/thumb/6/63/Fixed_support_reaction.svg/150px-Fixed_support_reaction.svg.png></td>
    <td class="tg-yw4l" align="center">3</td>
    <td class="tg-yw4l" align="center"> Θ=0  y=0 </td>
  </tr>
  <tr>
    <td class="tg-yw4l" align="center">Roller</td>
    <td class="tg-yw4l" align="center"><img src = https://upload.wikimedia.org/wikipedia/commons/thumb/1/18/Movable_support_reaction.svg/150px-Movable_support_reaction.svg.png></td>
    <td class="tg-yw4l" align="center">1</td>
   <td class="tg-yw4l" align="center">y=0</td>
  </tr>
</table>

Now in the present `Beam` class, we ourselves have to consider the reaction forces(and their `order`) and apply them using `apply_load` function. And also for each support structure, there are some pre-defined boundary conditions for slope(`Θ`) and deflection(`y`).
The `Support` class would have all this information for each support type. Some of its attributes and methods are

```
 - type : can be `clamped`, `hing` or `roller`
 - show_reactions() : will return a Dictionary with `Reaction` as 
                      a key for evaluated `value`
```

`apply_support` method would be added to beam class which would internally add all reactions and boundary conditions due to that support structure.

The output API would look like

```
In  [] : s1 = Support(`clamped`)

In  [] : s1.show_reaction()

Out [] : 
{M:M, R:R}             # unsolved reactions

In  [] : b = Beam(6, E, I)

In  [] : b.apply_support(s1, 0) # compare this with b.apply_load(R, 0, -1)
                                #                   b.apply_load(M, 0, -2)
                                #                   b.bc_deflection = [(0, 0)]
                                #                   b.bc_slope = [(0, 0)]

In  [] : b.apply_load(12, 6, -1)

In  [] : b.solve_for_reaction_loads()     # will solve for all support reactions
                                          # (if no argument passed) 

In  [] : b.reaction_loads

Out [] :
{s1: {M: 72, R: -12}} 
 
In  [] : b.deflection()       # no need to write boundary conditions because 
                              # of support

Out [] :
      2        3            3
36⋅<x>  - 2⋅<x>  + 2⋅<x - 6> 
─────────────────────────────
             E⋅I                  

```

Each `Support` instance can be applied to `Beam` using `apply_support` method. So, in nutshell benefits of `Support` class are:

* This would make instantiating of a beam system easier as for every support in the system, previously we had to apply nearly two reaction forces and at least one Boundary condition. Missing any of this information returned incomplete solution and thus increasing chances of error. 

* Old way to solve beam systems can also be used for non-conventional support structures.


* This thus also ensures equal number of boundary conditions would be added, due to support structure, for every reaction introduced. Hence, ensuring we can solve for reactions everytime if our system becomes statically indeterminate [here](https://github.com/Flyinghawk1/GSoC_proposal/wiki/GSoC-2018/_edit#unable-to-solve-statically-indeterminate-beams).




## Stage 3

## Class to solve 3Dbeam systems(Bernoulli-Euler beam only)

A separate class for solving beam system in three dimensions would be implemented. In the 2D beams, height of the cross-section was ignored hence shear deformations were of little importance due to high value of shear modulus _G_ .

But in a [Quasistatic Timoshenko beam](https://en.wikipedia.org/w/index.php?title=Timoshenko_beam_theory&action=edit&section=1) we have a finite _G_ (shear modulus) value, hence shear deformations are not negligible and cant be ignored. Let `u` be continuous displacement field and `w` and `θ` be position and rotation vectors of a beam respectively. Therefore,


<img src="https://github.com/Flyinghawk1/GSoC_proposal/blob/master/equation_3d.png" width="420" height="150">


After manipulations on above equation ([reference](http://homes.civil.aau.dk/jc/FemteSemester/Beams3D.pdf)), for a general **Timoshenko beam** (beams in which cross-section remains plane during deformation), the axial deformation is governed by the equation


<a href="http://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\large&space;\frac{d}{dx}\left(E&space;A&space;\frac{d&space;w_x}{dx}\right)&space;&plus;&space;q_x&space;=&space;0" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\dpi{120}&space;\large&space;\frac{d}{dx}\left(E&space;A&space;\frac{d&space;w_x}{dx}\right)&space;&plus;&space;q_x&space;=&space;0" title="\large \frac{d}{dx}\left(E A \frac{d w_x}{dx}\right) + q_x = 0" /></a>


whereas bending deformation in the y-direction is defined by the coupled equations

<a href="http://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\large&space;\frac{d}{dx}\left(E&space;I_z&space;\frac{d&space;\Theta_z&space;}{dx}\right)&space;&plus;&space;G&space;A_z\left(\frac{d&space;w_y}{dx}&space;-&space;\Theta_z&space;\right)&space;&plus;&space;m_z=&space;0" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\dpi{120}&space;\large&space;\frac{d}{dx}\left(E&space;I_z&space;\frac{d&space;\Theta_z&space;}{dx}\right)&space;&plus;&space;G&space;A_z\left(\frac{d&space;w_y}{dx}&space;-&space;\Theta_z&space;\right)&space;&plus;&space;m_z=&space;0" title="\large \frac{d}{dx}\left(E I_z \frac{d \Theta_z }{dx}\right) + G A_z\left(\frac{d w_y}{dx} - \Theta_z \right) + m_z= 0" /></a>



<a href="http://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\large&space;\large&space;\frac{d}{dx}\left(G&space;A_y&space;\left(\frac{d&space;w_y}{dx}&space;-&space;\Theta&space;_z\right)\right)&space;&plus;&space;q_y&space;=&space;0" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\dpi{120}&space;\large&space;\large&space;\frac{d}{dx}\left(G&space;A_y&space;\left(\frac{d&space;w_y}{dx}&space;-&space;\Theta&space;_z\right)\right)&space;&plus;&space;q_y&space;=&space;0" title="\large \large \frac{d}{dx}\left(G A_y \left(\frac{d w_y}{dx} - \Theta _z\right)\right) + q_y = 0" /></a>




Similarly, the flexural deformations in the z-directions are determined by

<a href="http://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\large&space;\frac{d}{dx}\left(E&space;I_y&space;\frac{d&space;\Theta_y&space;}{dx}\right)&space;-&space;G&space;A_z\left(\frac{d&space;w_z}{dx}&space;&plus;&space;\Theta_y&space;\right)&space;&plus;&space;m_y=&space;0" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\dpi{120}&space;\large&space;\frac{d}{dx}\left(E&space;I_y&space;\frac{d&space;\Theta_y&space;}{dx}\right)&space;-&space;G&space;A_z\left(\frac{d&space;w_z}{dx}&space;&plus;&space;\Theta_y&space;\right)&space;&plus;&space;m_y=&space;0" title="\large \frac{d}{dx}\left(E I_y \frac{d \Theta_y }{dx}\right) - G A_z\left(\frac{d w_z}{dx} + \Theta_y \right) + m_y= 0" /></a>


<a href="http://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\large&space;\frac{d}{dx}\left(E&space;I_y&space;\frac{d&space;\Theta_y&space;}{dx}\right)&space;-&space;G&space;A_z\left(\frac{d&space;w_z}{dx}&space;&plus;&space;\Theta_y&space;\right)&space;&plus;&space;m_y=&space;0" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\dpi{120}&space;\large&space;\frac{d}{dx}\left(E&space;I_y&space;\frac{d&space;\Theta_y&space;}{dx}\right)&space;-&space;G&space;A_z\left(\frac{d&space;w_z}{dx}&space;&plus;&space;\Theta_y&space;\right)&space;&plus;&space;m_y=&space;0" title="\large \frac{d}{dx}\left(E I_y \frac{d \Theta_y }{dx}\right) - G A_z\left(\frac{d w_z}{dx} + \Theta_y \right) + m_y= 0" /></a>

<a href="http://www.codecogs.com/eqnedit.php?latex=\dpi{120}&space;\large&space;\large&space;\frac{d}{dx}\left(G&space;A_z&space;\left(\frac{d&space;w_z}{dx}&space;&plus;&space;\Theta_y\right)\right)&space;&plus;&space;q_z&space;=&space;0" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\dpi{120}&space;\large&space;\large&space;\frac{d}{dx}\left(G&space;A_z&space;\left(\frac{d&space;w_z}{dx}&space;&plus;&space;\Theta_y\right)\right)&space;&plus;&space;q_z&space;=&space;0" title="\large \large \frac{d}{dx}\left(G A_z \left(\frac{d w_z}{dx} + \Theta_y\right)\right) + q_z = 0" /></a>

where

* G is shear modulus

* A is cross-sectional area

* A<sub>y</sub> and A<sub>z</sub> are shear areas

* θ<sub>z</sub> is roatation vector components in y and z directions respectively

**NOTE** : As we can see, these system of equation contain alot of variables and is messy to solve for.**Thatswhy Generic Timoshenko beam would only be implemented if rest of four Stages are completed well before the deadline.** 

So, We would take a special case of Timoshenko beam, known as Bernoulli-Euler beam, which is alot more simpler and cleaner to solve (also aligns with rest of our module in terms of assuming high value of _G_)

So when <a href="http://www.codecogs.com/eqnedit.php?latex=G&space;A&space;\to&space;\infty" target="_blank"><img src="http://latex.codecogs.com/gif.latex?G&space;A&space;\to&space;\infty" title="G A \to \infty" /></a> that is the cross-sections remains orthogonal to beam axis during deformation(**Bernoulli-Euler beam**), we get a special case which uncouples completely into following differential equations for determination of w<sub>x</sub>, w<sub>y</sub> and w<sub>z</sub> : 

<a href="http://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\frac{d}{dx}\left(E&space;A&space;\frac{d&space;w_x}{dx}\right)&space;&plus;&space;q_x&space;=&space;0" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\LARGE&space;\frac{d}{dx}\left(E&space;A&space;\frac{d&space;w_x}{dx}\right)&space;&plus;&space;q_x&space;=&space;0" title="\LARGE \frac{d}{dx}\left(E A \frac{d w_x}{dx}\right) + q_x = 0" /></a>

<a href="http://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\frac{d^2}{dx^2}\left(E&space;I_z&space;\frac{d^2&space;w_y}{d^2x}\right)&space;-&space;q_y&space;&plus;&space;\frac{d&space;m_z}{dx}&space;=&space;0" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\LARGE&space;\frac{d^2}{dx^2}\left(E&space;I_z&space;\frac{d^2&space;w_y}{d^2x}\right)&space;-&space;q_y&space;&plus;&space;\frac{d&space;m_z}{dx}&space;=&space;0" title="\LARGE \frac{d^2}{dx^2}\left(E I_z \frac{d^2 w_y}{d^2x}\right) - q_y + \frac{d m_z}{dx} = 0" /></a>

<a href="http://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\frac{d^2}{dx^2}\left(E&space;I_y&space;\frac{d^2&space;w_z}{d^2x}\right)&space;-&space;q_z&space;-&space;\frac{d&space;m_y}{dx}&space;=&space;0" target="_blank"><img src="http://latex.codecogs.com/gif.latex?\LARGE&space;\frac{d^2}{dx^2}\left(E&space;I_y&space;\frac{d^2&space;w_z}{d^2x}\right)&space;-&space;q_z&space;-&space;\frac{d&space;m_y}{dx}&space;=&space;0" title="\LARGE \frac{d^2}{dx^2}\left(E I_y \frac{d^2 w_z}{d^2x}\right) - q_z - \frac{d m_y}{dx} = 0" /></a>


Solving each equation will give us required parameters in a particular plane.

**NOTE** : The above system of eqautions is similar to one we solve to get deflection in **2D**. The only difference is addition/subtraction of derivative of moment in the another plane _w.r.t_ length of beam. So all methods would have a logic somewhat simialr to `beam` class. 

The `3dbeam` class would inherit from `Beam` class and would have following overloaded/addition methods:

```
class 3dbeam(Beam):

       `shear modulus` : Defines shear modulus of beam(Timoshenko beams).
                         default set to` None`(Bernoulli-Euler Beam).

       `apply_load` : method for applying load (only as a vector).

       `bc_moment` : set boundary conditions on `bending_moment`

       `bc_slope` : set boundary conditions on `slope`

       `bc_deflection`: set boundary conditions on `deflection`

       `shear_force` : overloaded method to compute shear force in a 3d beam

       `bending_moment` : overloaded method to compute bending moment in a 3d beam
   
       `deflection` : overloaded method to compute deflection in a 3d beam

```

The output API would look like
```
In  [] : from sympy.vector import CoordSys3D

In  [] : N = CoordSys3D('N')

In  [] : b = Beam(6, E, I)

In  [] : load = N.i + 2*N.j - N.k  # This just a way to input load.
                                   # Internally every component would
                                   # be treated as a separate force

In  [] : b.apply_load(load, 3, -1)
```

## Stage 4
## Plotting

visualization is an important important aspect when it comes to beam delfection problems. SymPy has a [Plotting Module](http://docs.sympy.org/latest/modules/plotting.html#module-sympy.plotting.plot) which can be used as our backend. 

As SymPy plotting module supports dynamic positioning of co-ordinates, getting value of any qauntity by just hoverig cursor over it is an added advantage.

So we would have following methods in this module
```
     `plot_load` : plots load applied on the beam(returns error if system cant be solved)

     `plot_shear` : plots Shear Force Diagram (SFD)

     `plot_moment` : plots Bending Moment Diagram (BMD)

     `plot_slope` : plots slope of elastic curve of deflected beam

     `plot_deflection` : plots the curvature of deflected beam

     `plot_internals` : plots `shear_force` and `bending_moment` on a single graph

     `plot_all` : plots `shear_force`, `bending_moment` and `deflection` due to them on a single graph
```
The output API would look like
```
In  [] : b.plot_deflection()
Out []:
<sympy.plotting.plot.Plot object at 0x7f58462c88d0>
```

Following is the rough idea how the plots would look like(`plot_internals` and `plot_all`)



![plot_internals](https://github.com/Flyinghawk1/GSoC_proposal/blob/master/internals_stress.png)

where **red** plot represents variation of shear force

and **blue** plot represents variation of bending_moment


 ![plot_all](https://github.com/Flyinghawk1/GSoC_proposal/blob/master/all_things.png)

where **green** represents variation of shear force

**blue** represents variation of bending_moment

and **red** represents deflected beam

I am interested in making the indivisual plots more visually appealing, anything close to [this](http://www.engineeringwiki.org/w/images/1/15/Screen_Shot_2016-11-03_at_3.23.39_AM.png) should work.

An important **TODO** would be plotting of non-horizontal beams which I would have implemented in previous week.

# Proposed Timeline
-------------------------

The following timeline aligns with what has been mentioned in Implementation plan.

### April 23rd - May 14th: Community Bonding Period

**Goal :** Community Bonding and few improvements

* The goal is to get to know my mentor and other organisation members.
* Also, due to familiarity with SymPy for about 4 months, I would commence to code in community Bondig Period itself, if all prior discussions with the mentors are completed.
* But still, my main focus would be to solve more and more beam problems to look for any possible bug.

### Week 1 and 2 (May 14th - May 28th)

**Goal :** Complete and merge PR created for [Stage 1](https://github.com/sympy/sympy/wiki/GSoC-2018-Application-Jashanpreet-Singh%3A-Create-a-Rich-2D-Beam-Solving-System/_edit#stage-1)

* algorithm helping to solve statically indeterminate beams would be implemented inside `solve_for_reaction_loads` function.

* `slope` and `deflection` functions will be updated to handle Non-Prismatic Beams(beams with variable moment or elastic modulus).

* Implementation of `point_cflexure` method. 

* Implementation of `max_delfection`, `max_bmoment`, `max_shearforce` and `pure_bending` method.

* `remove_load` function would be implemented to remove applied load.

### Week 3 and 4 (May 29th - June 11th)

**Goal :** Implementation to solve multiple beam system and non-horizontal beams([Stage 2](https://github.com/sympy/sympy/wiki/GSoC-2018-Application-Jashanpreet-Singh%3A-Create-a-Rich-2D-Beam-Solving-System/_edit#stage-2))

* `join` method to connect two beams would be introduced. There would be three type of connections, namely `hinge`, `fixed` and `fixed at right angle`.

* Each connection involves slightly different type of constraints, so algorithm to solve each type would be implemetnted indivisually.

* Changes to the `Beam` class and implementation of logic to handle non-horizontal beams will be done.

### Week 5 and 6 (June 12th - June 26th)

**Goal :** implementation of `Support` class and merging PR created for stage 2. Addition of documentation/tutorials for implemented functionalities.

* `Support` class will be implemented along with slight changes in the way `Beam` class handles reaction forces.

* It will be ensured that **Stage 2** PR is ready to get merged.

* I I will add documents for each and every functionalities implemented till now.

## PHASE-1 EVALUATION

As per above schedule, i will have completed  algorithms to solve statically indeterminate beams, to solve beams with variable moment, to solve composite beam systems and non-horizontal beams along with implementation of `max_delfection`, `max_slope`, `remove_load` methods and `Support` class. I will also make sure to add the test cases and complete the documentation.

### Week 7 and 8 (June 27th - July 10th)

**Goal :** implementation of `3dbeam` class ([Stage 3](https://github.com/sympy/sympy/wiki/GSoC-2018-Application-Jashanpreet-Singh%3A-Create-a-Rich-2D-Beam-Solving-System/_edit#stage-3))

* the class would have `shear_modulus` as a new attribute which decides which set of equations would be used to solve the system.

* `bc_moment`, `bc_slope` and `bc_deflection` will be implemented.

* `shear_force` and `bending_moment` for the representation internal stresses will be implemented.

*  `slope` and `deflection` method will be introduced too.


### Week 9 (July 11th - July 17th)

**Goal :** completing the PR created in previous week along with addition of documentation/tutorials for `3dbeam` class

* Any leftover work of **Stage 3** PR will be completed.

* Addition of documents added functionalities of 3dbeam class.


### Week 10 and 11 (July 18th - July 31th)

**Goal :** implementation of Plotting for continuum_mechanics ([Stage 4](https://github.com/sympy/sympy/wiki/GSoC-2018-Application-Jashanpreet-Singh%3A-Create-a-Rich-2D-Beam-Solving-System/_edit#stage-4))

* Implementation of `plot_load`, plot_shear`, `plot_moment` methods will be done.

* `plot_slope` and `plot_deflection` will also be implemented.

* `plot_internals` and `plot_all` will also be included.

* Required changes would be dont to make plots more visually appealing, readable and useful.

### Week 12 and 13 (August 1st – August 14th)

**Goal:** Buffer Period and Wrap Up

* Documentation for the plotting of beams would be added

* The last week would be used for any kind of left over tasks and ensuring that all PR of all stages are now merged.

* I would submit a report showing all the work done by me this summer and what more can be done.

## Any Plans/Commitment (During GSoC):-
* I would be having my End Semester Examination in mid of May (would end by 21st), so it can overlap with my first coding week. But this won't affect my work as I would prepare code for that week beforehand. After that I would be able to devote 40 - 50 hours a week during the project, since I have no other big commitments other than GSoC.

* My next semester would start by late end of July, so summer break covers nearly whole coding period, allowing me to focus on my project to the fullest.

* If I miss a particular alloted slot in some week, I will make sure to inform my mentor in advance, and would also surely make up for the time, by devoting extra time the following weeks.


## Post GSoc

* I will continue to contribute in SymPy by fixing bugs and reviewing pull requests and would love to engage myself more in the world of SymPy and open-source.

* I would implement more topics in  continuum_mechanics module after the summers, so that it can be used for all beam related topics in a general Solid-Structures course.


## References :


* [Discussion with Mentors in mailing list](https://groups.google.com/forum/#!topic/sympy/vqI1bcvSmiY)


* [Beam Deflections by Discontinuity Functions](http://www.colorado.edu/engineering/CAS/courses.d/Structures.d/IAST.Lect12.d/IAST.Lect12.pdf)

* [SymPy Continuum Mechanics documentation](http://docs.sympy.org/latest/modules/physics/continuum_mechanics/index.html#continuum-mechanics)

* [Sampad Saha Blog](https://www.google.com/url?q=https%3A%2F%2Fsampadblog.wordpress.com%2F&sa=D&sntz=1&usg=AFQjCNF6jKvmeu147keRps3qkWlDGEVQHQ)

* [Deflections due to Bending ](https://ocw.mit.edu/courses/civil-and-environmental-engineering/1-050-solid-mechanics-fall-2004/readings/emech10_04.pdf)

* [Elastic Beams in Three Dimensions](http://homes.civil.aau.dk/jc/FemteSemester/Beams3D.pdf)





