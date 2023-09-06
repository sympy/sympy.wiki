WIP

## About Me

At the time of writing this, I am beginning my third year as a math and computer science undergraduate at Pomona College.


## Project Overview

The bulk of my project can be found in [this PR](https://github.com/sympy/sympy/pull/25544) where I implement the paper "A Fast Linear-Arithmetic Solver for DPLL(T)". The same PR also includes code that uses the implementation to handle queries to the new assumptions involving inequalities with explicitly real variables. Here are some examples of queries that are now handled and were not previously implemented: 
```
from sympy import symbols, ask, Q
x, y, z = symbols("x y z", real=True)

ask(x + y > 2, (x < 0) & (y <0)) # returns False instead of None
ask(x > z, (x > y) & (y > z)) # returns True instead of None
ask(x > z, ((x > y) & (y > z)) | ((x > w) & (w > y) & (y > z))) # returns True instead of None
```


- [#25524](https://github.com/sympy/sympy/pull/25524)
- 


## Conclusion

## Future Work


## References

.. [1] Dutertre, B., de Moura, L.:
       A Fast Linear-Arithmetic Solver for DPLL(T)
       https://link.springer.com/chapter/10.1007/11817963_11
