### How old solve solves transcendental equations.

The way `solve` handles equations is quite heuristic. It tries all possible form for the equation and then when it gets the desired form it returns the result. This becomes inefficient as lot of time is wasted during the function call.

### Disadvantages in solve and _tsolve

 - It gets into a lot of function calls, thereby increasing computing.
 
 - Also _tsolve does not return complex solutions.


### More modular transcendental equation solver for solveset

 - Exponential equations

   Exponential equation are not handled due to the fact that ther is no proper simplification to a more general 
   form. One heuristic way can be modifying the `_invert_real` and `_invet_complex` for genral types of 
   exponential equations `a*f(x) + b*g(x)` where f(x) and g(x) are power functions.
   This has been implemented in [#13045](https://github.com/sympy/sympy/pull/13045)


 - Logarithmic Equations


 - Equations solvable by LambertW function.

 - Trignometric Equations
   