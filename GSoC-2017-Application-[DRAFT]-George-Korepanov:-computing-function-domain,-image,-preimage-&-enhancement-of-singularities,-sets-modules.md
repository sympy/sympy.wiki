## It's a Draft,
### so I would be grateful for any reviews, revises and suggestions, especially concerning the QUESTIONS (sorted by importance):
* [#5: looking for any references to maths papers](#5)
* [#6: how much it is possible to implement](#6)
* [#1: new assumptions support](#1)
* [#2: the general API for real/complex analysis](#2)
* [#3: multivariate representation of domain](#3)
* [#4: NotImplemetedError or unevaluated Object](#4)


# Contents
### About Me
* [Basic information](#basic)
* [Personal Background & Contributions to SymPy](#background)

### The Project
* [The Problem and Motivations](#problem)
* [Detailed Output API](#api)
  * domain()
  * image() of a function
  * image() of a subset
  * preimage()
  * relations between functions
  
* [Current Issues and Questions](#issues)
* [Implementation Details](#details)

---
# <a name="about">About Me</a>

## <a name="basic">Basic Information</a>

**Name:** George Korepanov

**University:** [Moscow Institute of Physics and Technology](http://phystech.edu)

**Major:** Electrical Engineering & Computer Sciences

**Email:** gkorepanov.gk@gmail.com

**GitHub username:**  [gkorepanov](https://github.com/gkorepanov)


## <a name="background">Personal Background & Contributions to SymPy</a>
- [ ] To be added later


# The Project

## <a name="problem">The Problem and Motivations</a>

SymPy is lacking the **domain & range** functionality.

1.  The one might want to know, for instance, what are the possible `x` values in some expressions like `sqrt(1-x)` or `1/(x**2+2*x-3)`:
 
    ```
    In []: domain(sqrt(1-x))
    Out[]: ℂ

    In []: realdomain(sqrt(1-x))
    Out[]: (-∞, 1]
    ```

2.  Moreover, it would be great to know which values the function falls into
    (**function image**):

    ```
    In []: realimage(sqrt(1-x))
    Out[]: (-∞, 1]
    ```
    
3.  Also it could be really useful to know the image of given subset.
    Now it is possible thanks to imageset():

    ```
    In []: imageset(Lambda(x, x**3+x*3+7), Interval(3,4))
    Out[]: [43, 83]
    ```

    However it can show such a pretty result only for simple real-valued functions,
    and even, e.g. for `sqrt` the result is raw:

    ```
    In []: imageset(Lambda(x, sqrt(x)), Interval(3,4))
    Out[]: {√x | x ∊ [3, 4]}
    ```

    So having something what can tell us the **set image** in such cases would be great:
    
    ```
    In []: realimage(sin(x), Interval(1, 2))
    Out[]: [sin(1), 1]
    ```

    Also the **current imageset() doesn't take into account** the expression domain.
    For instance, the below output is incorrect, since `1/x` is undefined at point `x = 0`:

    ```
    In []: imageset(Lambda(x, 1/x), S.Complexes)
    Out[]: 
    ⎧1        ⎫
    ⎨─ | x ∊ ℂ⎬
    ⎩x        ⎭
    ```


4.  The **preimage** operation is an obvious continuation of the previous point:

    ```
    In []: realpreimage(log(x), x, Interval(1, 2))
    Out[]: ⎡    2⎤
           ⎣ℯ, ℯ ⎦
    ```


5.  The strongly related **singularities module** operates only for polynomials:

    ```
    In []: singularities(log(x), x)
    Out[]: NotImplementedError: Algorithms finding singularities for non-rational 
    functions are not yet implemented.
    ```
    According to [Wikipendia reference](https://en.wikipedia.org/wiki/Singularity_(mathematics)), the singularities are generally the points at which the function is not defined (we should probably discuss the definition, since there might be different definitions taking into account differentiability and so on).
    
    So, extending Singularities module after introducing the above-mentioned API would be really easy. However, there is a lot of work to be done:
    
    * Classifying the singularities (infinite, removable, isolated etc.)
      both for real numbers and for complex plane
    * Determining whether a definite point is a point of continuity or singularity


6.  **Other modules in SymPy** lack aforementioned items as well. For example, integration over functions containing singularities often fails:

    ```
    In []: integrate(1/x, (x, -1, 2))
    Out[]: log(2) - ⅈ⋅π
    ```

    That's wrong since the above integral is divergent (and the Cauchy principal value is different as well).
    Probably the problems with integration of piecewise functions are connected as well.













## <a name="api">Detailed Output API</a>
### domain()

*   Every expression, even symbol in SymPy apparently has some domain:

    ```
    In []: var('x')
    Out[]: x

    In []: domain(x)
    Out[]: ℂ
    ```
    
    It would be nice to take in account all the assumptions given:

    ```
    In []: x = Symbol('x', positive=True)

    In []: domain(x)
    Out[]: (0, ∞)

    ```
    
    
    
    
    
    
---
**QUESTION <a name="1">#1</a>:**

Is it wise to plan the support of new assumptions system?
I'm not sure what is the current status of that project.

```
In []: fact = Q.positive(x)
In []: with assuming(fact):
           domain(x)
Out[]: (0, ∞)
```
---


*   The common situation is when one want to know the domain of a function assuming that "everything is real", e.g. for domain of `sqrt(x)` one would like to get `[0, ∞)` instead of `ℂ` (which is obvious).

    This is the reason for imposing the `realdomain` function as well.
  
    Anticipating things, I want to **emphasize** the difference between `realdomain(function)` and `preimageset(function, S.Reals)`. When working within the field of real numbers, it is supposed that every function is real-valued mapping of real variable (and `realdomain` should be designed to imply that). Allowing for that it's easy to construct an artificial example showing the difference:


    ```
    function = sqrt(7+24*sqrt(x))-sqrt(9*x)
    ```
    Given real `x = -1`, it produces the real value `4`, but it's obvious that `-1` doesn't belong to function domain if `sqrt()` is a function of real argument.
    
    Therefore,
    
    ```
    In []: realdomain(function)
    Out[]: [0, ∞)
    ```
    
---
**QUESTION <a name="2">#2</a>:**

According to my views, the real functions are used more often, so probably the API should be

```
domain(expr)     -->    domain(expr, complex=True)
realdomain(expr) -->    domain(expr)
```
or somewhat else. Anyway, there should be a way to limit yourself to real analysis.
---



*   Any expression has a domain as well. There might be simple ones:

    ```
    In []: realdomain((x+3)/(x+2) + 1/x)
    Out[]: (-∞, 0) ∪ (0, 2) ∪ (2, ∞)
    ```
   
    And a bit tougher examples:
    
    ```
    In []: domain(gamma(x))
    Out[]: ℂ \ {-∞, …, -1, 0}
    ```

    ```
    In []: domain(log(log(x) + x**2))
    Out[]: 
    ⎧             2             ⎫      
    ⎨x | x ∊ ℂ ∧ x  + log(x) = 0⎬ \ {0}
    ⎩                           ⎭      
    ```
    
    The last result is not expanded since for now `solveset()` does not handle `LambertW`.

*   The goal is to deal with multivariate expressions as well. For example, 
    ```
    In []: domain(1/(x+y+1), x)
    Out[]: ℂ \ {-y - 1}

    In []: domain(1/(x+y+1), y)
    Out[]: ℂ \ {-x - 1}
    ```
 
 
 
 
 
 

---
**QUESTION <a name="3">#3</a>:**

Do we need the multivariate representation if having one-variable ones (introduced right above)?
It could be implemented like that:

```
In []: domain(1/(x+y+1))
Out[]: 
⎧                   2             ⎫
⎨(x, y) | (x, y) ∊ ℝ  ∧ x ≠ -y - 1⎬
⎩                                 ⎭
```
---


### image() of a function
*   Just get all the values the function might fall into, given all possible arguments:

    ```
    In []: image(sqrt(x))
    Out[]: 
    ⎧                                        ⎛⎡   π⎤   ⎛3⋅π     ⎞⎞⎫
    ⎨r⋅(ⅈ⋅sin(θ) + cos(θ)) | r, θ ∊ [0, ∞) × ⎜⎢0, ─⎥ ∪ ⎜───, 2⋅π⎟⎟⎬
    ⎩                                        ⎝⎣   2⎦   ⎝ 2      ⎠⎠⎭
    ```
    And real-valued one as well:
    ```
    In []: realimage(sqrt(7+24*sqrt(x))-sqrt(9*x))
    Out[]: (-∞, 23/8]
    ```
    The remark about real field is true for image() as well (consider the image of S.Reals for the last expression -- it would return a ComplexRegion, and even limited onto real axis it might produces wrong result). 
    
### image() of a subset
*   It is reasonable to extend `image()` into the function which is able to find the image of any set under some mapping. Fortunately, SymPy already has such a function -- `imageset()`, but unfortunately it is designed to represent some complex sets, and produce the pretty results only for simple cases (it doesn't work with complexes at all and fails to return intervals for simplest transcendential functions):
    So it is wise to try to extend it's capabilities to process as wide range of functions as possible (starting :
    
    ```
    In []: image(x + 10)
    Out[]:  ℂ    
    ```
    And again real-variant of the function:
    ```
    In []: realimage(log(x) + x, Interval(0,7))
    Out[]: (-∞, log(7) + 7]

    ```
     
    Apparently, there would be cases in which `image()` of a set would return the unevaluated result (as well as image of a function). Probably:
    
    ```
    In []: realimage(sin(log(x))
    Out[]: {sin(log(x)) | x ∊ (0, ∞)}
    ```
    Note that that the return allows for the domain of a function.
    
    If the domain can't be computed as well, it should still produce correct result as follows:
    
    ```
    In []: realimage(sin(log(gamma(x)))
    Out[]: {sin(log(x)) | x ∊ ℝ \ RealDomain(sin(log(Γ(x))))}
    ```
    
---
**QUESTION <a name="4">#4</a>:**

I'm wondering if it is better to raise NotImplementedError in cases when we do not know something, or create special objects like in the example above (Domain, RealDomain, ImageSet...)

```
In []: domain(1/(x+y+1))
Out[]: 
⎧                   2             ⎫
⎨(x, y) | (x, y) ∊ ℝ  ∧ x ≠ -y - 1⎬
⎩                                 ⎭
```
---
    
### preimage()

*   After all the words said it's obvious what the `preimage()` does:
    ```
    In []: realpreimage(sin(x), Interval(S.NegativeInfinity, Rational(1/2))
    Out[]: ⎧⎡        7⋅π          π⎤        ⎫
           ⎨⎢2⋅π⋅n - ───, 2⋅π⋅n + ─⎥ | n ∊ ℤ⎬
           ⎩⎣         6           6⎦        ⎭
    ```
    
    Of course, if such rather complicated preimages would be produced, the question about their clear representation raises.
    
    
    
### relations between functions
    According to what have been said,
    
    ```
    In []: image(func, S.Complexes) == image(func)
    Out[]: True
    
    In []: realimage(func, S.Reals) == realimage(func)
    Out[]: True
    
    In []: preimage(func, S.Complexes) == domain(func)
    Out[]: True
    
    In []: realpreimage(func, S.Reals) == realdomain(func)
    Out[]: True
    
    In []: preimage(image(func, someset)) == someset 
    Out[]: False
    
    # Assuming func is known to be homeomorphism:
    
    In []: preimage(image(func, someset)) == someset 
    Out[]: True
    ```
    
    
    
    
    
## <a name="details">Implementation details</a>    
- [ ] I'm gonna add it as soon as possible (and as soon as some questions are clarified).

* The implementation of `domain` and extending `Singularities` seems to be relatively simple, but is technically complicated.
* The `image` and `preimage` are obviously much much tougher to implement, since the task is not solvable for common case. The real-valued functions accomplishment is more or less feasible, complex functions gonna be much harder, and non-continuous functions are likely to be really tricky (as far as most algorithms are based on treating boundaries, singularities and derivatives, and the correctness of the result is proved by corresponding theorems).


---
**QUESTION <a name="5">#5</a>:**

I'm looking for any related information about the algorithms able to compute images and preimages of sets under different functions. For now I have quite many considerations and references about implementation of those and I'm going to post them here soon. Seems the very different approaches should be used for different types of functions (Polynoms, Continuous functions, real-valued ones, complex functions etc. are really different in terms of the topic).

Thus, I would be extremely grateful for **any** references to mathematical **papers**, **algorithms** and **ideas** about the implementation.

---


---
**QUESTION <a name="6">#6</a>:**

I'm new to computational mathematics (as a developer, not as user), so it's a complicated task for me to estimate the volume of work. If possible, please set forth your considerations about how much of the described functionality could be implemented within GSoC summer period.

---




## What do we have for now

* [SymPy's great Sets module](http://docs.sympy.org/dev/modules/sets.html)

* [Singularities module (rational functions only)](http://docs.sympy.org/dev/_modules/sympy/calculus/singularities.html)

* [Fine Solvers.denoms functionality](http://docs.sympy.org/dev/_modules/sympy/solvers/solvers.html)

* [The Solveset, of course](http://docs.sympy.org/dev/_modules/sympy/solvers/solveset.html)


## Related pages:
 
* [Proposition: a domain of a function](https://github.com/sympy/sympy/issues/8823)

* [New assumptions in general](https://github.com/sympy/sympy/issues/6730)