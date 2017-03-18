# About Me

## Basic Information

**Name**: Yathartha Anirudh Joshi 

**Email**: [yathartha32@gmail.com](yathartha32@gmail.com), [yathartha_joshi@yahoo.in](yathartha_joshi@yahoo.in)

**University**: [B.T.K.I.T](www.kecua.ac.in/
), Dwarahat(Uttarakhand Technical University)

**Github/IRC**: [Yathartha22](https://github.com/Yathartha22)

**Blog**: [https://yaj22.wordpress.com](https://yaj22.wordpress.com)

**Time Zone**: IST (UTC +5:30)

## Personal Background

I am 3rd year undergraduate pursuing Bachelor of Technology in **Computer Science and Engineering** at B.T.K.I.T, Dwarahat, Uttarakhand, India. I love Mathematics and the logic that resides in it. I enjoy problem solving and always try to get the best and efficient solution to the problem. 

## Programming Details

I work on **Ubuntu 16.04** and **Windows** operating system with _Sublime Text 3_ as my primary editor. It's been about one and a half year since I started competitive coding. I began coding with C++ and C. I like these languages because of their simplicity and also because I had C++ in my intermediate. Implementation of what we think becomes an easy task in C/C++. I am comfortable with STL and algorithms. I have also coded in Java and soon I switched over to Python. The reason I liked and chose Python was because of its flexibility and simplicity.

I am also familiar with the web development stuff: HTML, CSS, MySQL, PHP, JavaScript and more. I was also given a project to develop a restaurant web application while I was intern at ColoreCow during my summer break previous year.

I qualified Google Code Jam qualifiers and also participated in IEEE Xtreme 10.0(secured AIR 22). I have a deep interest in programming and contributing to open source world.

## Contributions to Sympy

Well I started contributing to _Sympy_ about 3 months back and in this short period of time I have learned a lot of things about Sympy and I have known how powerful this Computer Algebra System is. I started of introducing myself to the Gitter channel and I made my doubts cleared about how do I make my first contribution. All the members are active, I used to get the response pretty soon. Gradually I got myself comfortable with Sympy's devlopment workflow. Even now at any point I have a doubt, I throw it in Gitter or in IRC channel and make it clear by discussions.

The most interesting feature of Sympy that I found was the `solvers` module. It is a module that is capable of solving all types of equations, making it one of the powerful features. To make it more powerful and efficient I decided to work on this particular module. I mainly focused on its newest module solveset.

- **(merged)** [PR #12141](https://github.com/sympy/sympy/pull/12141) Just fixes [issue#7615](https://github.com/sympy/sympy/issues/7615) that required documentation in accordance with the stack overflow question: [http://stackoverflow.com/q/24281298/161801](http://stackoverflow.com/q/24281298/161801) and [http://stackoverflow.com/q/21371093/161801](http://stackoverflow.com/q/21371093/161801) 

- **(closed)** [PR #12225](https://github.com/sympy/sympy/pull/12225) this PR just wanted to add few more functions to the public API.

- **(merged)** [PR #12240](https://github.com/sympy/sympy/pull/12240) it was created to remove example that was repeated and to explain the importance of the variable.

- **(unmerged)** [PR #12147](https://github.com/sympy/sympy/pull/12147) it is in reference to [issue #12146](https://github.com/sympy/sympy/issues/12146) that added a bit more functionality in check_assumptions function.

- **(unmerged)** [PR #12224](https://github.com/sympy/sympy/pull/12224) it was in reference to [issue #12217](https://github.com/sympy/sympy/issues/12217) that pointed out a bug in solveset.

- **(merged)** [PR #12311](https://github.com/sympy/sympy/pull/12311) this PR just fixes a typo error in bivariate.py module.

- **(unmerged)** [PR #12245](https://github.com/sympy/sympy/pull/12245) it was i reference to [issue #12239](https://github.com/sympy/sympy/issues/12239) that required solveset to support symbolic functions.

```
#real domain
>>> solveset(f(1)**2 - 1, f(1), S.Reals)
{-1, 1}

#complex domain

>>> solveset(f(1)**2 + 1, f(1))
{-I, I}
```

## issues/bugs reported

- [Issue #12146](https://github.com/sympy/sympy/issues/12146): this issue was created to add more functionality to check_assumption function. (PR #12147](https://github.com/sympy/sympy/pull/12147) was created in its reference.

- [Issue #12217](https://github.com/sympy/sympy/issues/12217) this was created to report a issue that solveset does'nt solve for a constant number like solve does. The discussion resulted that `solveset` should be made to solve only for symbols. Also it resulted in a bug that `solveset` should raise `ValueError` when a constant is specified as symbol rather than an `EmptySet` which resulted in [PR #12224](https://github.com/sympy/sympy/pulls/12224)

- [Issue #12243](https://github.com/sympy/sympy/issues/12243) this is a discussion for the issue of `solveset` to implement `transcendental equation solver`. Previous year **kshitij10496** created [PR #11540](https://github.com/sympy/sympy/pull/11540) that raised similar points.

## The Project

### Brief Overview

Solving any type of equations is one of the most essential and powerful feature of any Computer Algebra System.
For Sympy it is **Solvers**. Previously solver used `solve` for solving any type of equations. No doubt `solve` does the work pretty amazingly but it has few issues. Few of the major issues are:
1) It doesn't have a consistent output for various types of solutions It needs to return a lot of types of solutions consistently:

   - single solution : x == 1
   - Multiple solutions: x**2 == 1
   - No Solution: x**2 + 1 == 0; x is real
   - Interval of solution: floor(x) == 0
   - Infinitely many solutions: sin(x) == 0
   - Multivariate functions with point solutions x**2 + y**2 == 0
   - Multivariate functions with non point solution x**2 + y**2 == 1
   - System of equations x + y == 1 and x - y == 0
   - Relational x > 0
And the most important case "We don't Know"

2) The input API is also a mess, there are a lot of parameter. Many of them are not needed and they makes it hard for the user and the developers to work on solvers.

3) There are cases like finding the maxima and minima of function using critical points where it is important to know if it has returned all the solutions. solve does not guarantee this.

Consequently this `solveset` module was created to fix all such issues and make it more powerful than `solve`.
For the past 3 years `solveset` is under development of becoming at least as powerful as `solve`.
In GSoC 2016 **@Shekharrajak** and **@kshitij10496** did a lot of enhancement in `solveset` module, but still many of the things are left and I want to start from where they have left.
My main are of concern would be:

- **Transcendental Equation solver**: solve uses _tsolve and bivariate.py to handle transcendental equation. _tsolve does a very good job in solving a large space of transcendental equations. The problem lies in the fact that it's codebase is very messy and not extensible. Also, adding a Set output interface to _tsolve is quite complicated. Hence, it's very important to write a more modular and extensible transcendental equation solver. We encourage you to leverage the power of bivariate module to implement the new transolve.

- **Integrating helper solvers with solveset**: Currently, solveset only solves a single equation for a single variable. In the future, we expect it to be capable of solving a system of equations and for more than one variable. linsolve: Solves a system of linear equations nonlinsolve: Solves a system of non-linear equations solve_decomposition: Solves a varied class of equations using the concept of Rewriting and Decomposition These are the helper functions that have been implemented in solveset during the past few years. We would like to have all these solvers(including transolve) to be integrating in solveset so as to increase its power.

- **Build the set infrastructure**: This includes implementing functions to handle multidimensional ImageSet etc., This part must go hand in hand with the improvements in the solvers as set module can be a universe in itself. Also there can be fundamental limits on the things you can do.

- **nonlinsolve** is not able to handle system having trigonometric/transcendental equations correctly all the time. Improve solveset's trigonometric solver and handle trig system of equations separately in nonlinsolve.

- Also `solveset` is not able to handle **symbolic function** [issue# 12239](https://github.com/sympy/sympy/issues/12239), I have tried to implement it in my
[PR #12245](https://github.com/sympy/sympy/pull/12245). I hope to implement it in much nicer way so as to maintain the flexibility of `solveset`.

## The Plan

### 1) Transcendental Equation Solver(implementing transolve)

**Transcendental Function**: It is an analytic function that does not satisfy a polynomial equation in contrast to an algebraic function.

examples: 
- exponential function

- Logarithm

- Trignometric Functions

**Transcendental Equations**: It is an equation containing a transcendental function of the variable being solved for.

examples: 
- ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20x%20%3D%20e%5E%7B-x%7D)

- x = cos(x)

`solveset` is not able to handle transcendental equations. At present it returns a `ConditionSet` for such equations type. Work needs to be done on the following:

 - Logarthmic equation solver
 - Exponential equation solver
 - Equations solvable by LambertW
 - Bivariate Solver 

We need to implement `transolve` for `solveset`, and during my GSoC period I will be implementing it.


**1.1) Equations solvable by LambertW function**

`solve` module is able to handle such type of transcendental equation quite comfortably, it is handled by its powerful sub module `bivariate.py`.
```
>>> solve(x + exp(x), x)
[-LambertW(1)]

>>> solveset(x + exp(x), x)
ConditionSet(x, Eq(x + exp(x), 0), Complexes((-oo, oo) x (-oo, oo), False))

``` 
_Brief overview of LambertW function_:

The **Lambert W-function**, also called the omega function, is the inverse function of 

![](https://latex.codecogs.com/gif.latex?f%28z%29%20%3D%20ze%5E%7Bz%7D)

Solving, 

![](https://latex.codecogs.com/gif.latex?f%28z%29%20%3D%20y),  where ![](https://latex.codecogs.com/gif.latex?y%20%3D%20ze%5E%7Bz%7D)

![](https://latex.codecogs.com/gif.latex?z%20%3D%20W%28y%29),  where `W` is the Lambert function.

In general and simpler terms, any equation that can be written in the form 

`A + Bx + Clog(D + Ex) = 0`  has solution in Lambert function.

The solution(s) write: 

![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20x%20%3D%20-%5Cfrac%7BD%7D%7BE%7D%20&plus;%20%5Cfrac%7BC%7D%7BB%7DW%28t%29)


where,  ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20t%20%3D%20%5Cfrac%7BB%7D%7BCE%7Dexp%28%5Cfrac%7BBD%20-%20AE%7D%7BCE%7D%29)

**Execution**

Basically there are three variants for equation `A + Bx + Clog(D + Ex) = 0`, namely

```
a.1) b**b = r, for r not {0, 1}

a.2) b*(E*log(b) + D)**C = r

a.3) C*log(E*b + D) + D*b = r

They are already in the general form of logs.
```

```
b.1) (E*b + D)*exp(B*b + G) = R

b.2) -E*b + G*exp(B*b + H) = D

These form have exponents that must be converted to logs.
```

```
c) B*P**(C*b + G) - E*b = D

`pow` type form, also needs to be converted to logs
```
We only need to simplify the problem into these forms and get the required values accordingly and the solution can thus be formed.

taking, 
       
        log(x) + 2**x = 0
 
        this problem is of the form `a.3)` .
 
        it is in the standard form therefore

        A = 0, B = 2, C = 1, D = 0, E = 1

        substituting these values we get

        x = 0 + 1/2(W(t))

        t = 2*exp(0)  =>  t = 2

        therefore, x = 1/2(W(2)) 

Similarly many different varaints can be solved.

**1.2) Exponential Equation Solvers**

At present `solveset` is not able to handle exponential equations.Some type of equations are partially handled. 

**DEF**: In simpler words

_Exponential equations_ are the ones in which variables occur in the exponent.

```
>>> solveset(2**x - 32, x, S.Reals)
{log(32)/log(2)}        # not simplified, partially solved

>>> solveset(2**x - 32, x, S.Reals)
{5}                     # correct output

>>> solveset(2**x - 32**(x+1), x, S.Reals)
ConditionSet(x, Eq(2**x - 32**(x + 1), 0), (-oo, oo))          # returns ConditionSet

>>> solveset(2**x - 32**(x+1), x, S.Reals)
{-5/4}                    # should return after implementation 

```
Like these there are other variants of exponential equations which `solveset` does not handles.

**Execution**

General approach to solve any exponential equation is:

**Step 1**: Determine whether the equation can be written using the same base.

**Step 2**: If so, rewrite the problem using the same base.

**Step 3**: Use properties of exponents to simplify the problem.

**Step 4**: Once the bases are the same, drop the bases and set the exponents equal to each other. 

**Step 5**: Finish solving the problem by isolating the variable. 
 
 if the equation cannot be written using same base proceed as:

**Step 1**: Take the common logarithm or natural logarithm of each side.
 
**Step 2**: Use the properties of logarithms to rewrite the problem. Specifically, ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20log_%7Ba%7Dx%5E%7By%7D%20%3D%20ylog_%7Ba%7Dx)

**Step 3**: Finish solving the problem by isolating the variable. 

**Implementation**

     `2**x - 32 = 0`

**Step 1**: It can be written using same base.

**Step 2**: 2**x = 32
        
**Step 3**:  2^x = 2^5 

**Step 4**:  x = 5      [since bases are same]

**1.3) Trignometric Equation Solver**

**Trignometric Equations** are the equations involving `trignometric functions` of a variable.

These equations have two varieties of solutions, namely 

`Principle Solutions` solutions for which 0 <= x < 2⋅π

`General Solutions` solutions involving integer `n`.

`solveset` uses `_solve_trig` to solve such type of equations and focuses on returning `general solutions`.
But still `_solve_trig` is unable to solve a variety of problems. Following are the issues that it faces and I would like to fix this during my GSoC term.   

- Simplification for some type of problems has to be done, like:
```
>>> solveset(sin(2*x) + sin(4*x) + sin(6*x) , x, S.Reals)
{2⋅n⋅π | n ∊ ℤ} ∪ {2⋅n⋅π + π | n ∊ ℤ} ∪ ⎨2⋅n⋅π + ─ | n ∊ ℤ⎬ ∪ ⎨2⋅n⋅π - ─ | n ∊
                                        ⎩        2        ⎭   ⎩        2      

  ⎫   ⎧        3⋅π        ⎫   ⎧        3⋅π        ⎫   ⎧        π        ⎫   ⎧ 
 ℤ⎬ ∪ ⎨2⋅n⋅π - ─── | n ∊ ℤ⎬ ∪ ⎨2⋅n⋅π + ─── | n ∊ ℤ⎬ ∪ ⎨2⋅n⋅π - ─ | n ∊ ℤ⎬ ∪ ⎨2
  ⎭   ⎩         4         ⎭   ⎩         4         ⎭   ⎩        4        ⎭   ⎩ 

       π        ⎫   ⎧        5⋅π        ⎫   ⎧        5⋅π        ⎫   ⎧        π
⋅n⋅π + ─ | n ∊ ℤ⎬ ∪ ⎨2⋅n⋅π - ─── | n ∊ ℤ⎬ ∪ ⎨2⋅n⋅π + ─── | n ∊ ℤ⎬ ∪ ⎨2⋅n⋅π - ─
       4        ⎭   ⎩         6         ⎭   ⎩         6         ⎭   ⎩        6

        ⎫   ⎧        π        ⎫
 | n ∊ ℤ⎬ ∪ ⎨2⋅n⋅π + ─ | n ∊ ℤ⎬
        ⎭   ⎩        6        ⎭


This could be simplified to

(n⋅π / 4) ,  (n⋅π ± π/6)

```

- Improving the result of `solveset(sin(x), x)` from `{2⋅n⋅π | n ∊ ℤ} ∪ {2⋅n⋅π + π | n ∊ ℤ}` to just `{n⋅π | n ∊ ℤ}`

- inability to solve nested trignometric expressions [issue#10217](https://github.com/sympy/sympy/issues/10217)
```
>>> eq=cos((sin(x)+1)) - 1
>>> solveset(eq,domain=S.Reals)
ConditionSet(x, Eq(cos(sin(x) + 1) - 1, 0), (-oo, oo))

```

- problems like:

```
>>>  solveset(sin(x)**2 + 1 - 2*sin(x),x )  # raises NotImplementedError
```
**Possible fix:** such problems are the ones that can be converted to polynomial equations(by the principle of Decomposition and Rewriting) and thus solved. For these type of problems we can have an internal call to `solve_decomposition` which solves the problem.
 
Previous year @Shekharrajak tried to improve `_solve_trig`, [PR##10733](https://github.com/sympy/sympy/pull/10733), [PR##10898](https://github.com/sympy/sympy/pull/10898), [PR#10713](https://github.com/sympy/sympy/pull/10713) but I guess these problems still prevails.

I summarised all the problems and created an issue for the discussion purpose so as to get the best way to fix them [issue##12340](https://github.com/sympy/sympy/issues/12340).

**2)  Handling symbolic functions**

`solveset` is not able to handle `symbolic functions`, i.e. if functions are specified as variables, whereas `solve` does.

 [issue#12239](https://github.com/sympy/sympy/issues/12239)

```
solveset(f(1)**2 - 1, f(1))
 # raises NotImplementeError

whereas `solve` does,

solve(f(1)**2 - 1, f(1))
[-1, 1]

```
`solveset` was not able to handle such type probably due to the fact that functions do not show up as `free symbols` therefore a `NotImplementedError` was raised.

I tried to implement this is my [PR#12245](https://github.com/sympy/sympy/pull/12245)

**Implementation logic**

I tried to solve by replacing the `function` term `f(1)` by a `dummy` variable and then calling `_solveset` to solve as normal equations, and thus the problem could be solved.

I would like to enhance this logic a bit more so that the flexibility of the `solveset` is retained.
 

