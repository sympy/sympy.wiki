This report summarizes my work in the Google Summer of Code 2024 under Sympy, titled "Improving Series Expansions and Limit Computations". I was mentored by [Anutosh Bhat ](https://github.com/anutosh491)and [Oscar Benjamin](https://github.com/oscarbenjamin).
# About me
I am Arnab Nandi, a fourth-year Undergraduate student at the Indian Institute of Technology Kharagpur pursuing a major in Civil Engineering and minor in Computer Science.

# Project Overview
The main focus of my project was to help identify and remove major pain points in the already mature series module. The work done in my project can be broadly classified into two parts i.e solving major bug problems in limit computation and implementing series methods for functions which were not implemented uptil now and thus enabling there limit computation and series expansions.

##  Limit computations
### 1. Limit Computation of Undefined Functions
Sympy used to treat all dummy functions like f(x) of the UndefinedFunctions kind as having x as the most rapidly varying (mrv) subexpression, which was fundamentally wrong to assume without knowing more about the function. This was resolved in [PR #26989](https://github.com/sympy/sympy/pull/26989), and now Sympy returns self for limits of expressions containing such functions.
```python3
def test_issue_7391_8166():
    f = Function('f')
    # limit should depend on the continuity of the expression at the point passed
    assert limit(f(x), x, 4) == Limit(f(x), x, 4, dir='+')
    assert limit(x*f(x)**2/(x**2 + f(x)**4), x, 0) == Limit(x*f(x)**2/(x**2 + f(x)**4), x, 0, dir='+')

```
### 2. Limit Computations for Piecewise Functions
Sympy lacked limit computation for piecewise functions as it lacked methods like _eval_as_leading_term and helper functions and routines to handle piecewise functions in limit computations. This was resolved in [PR #26766](https://github.com/sympy/sympy/pull/26766), which added capabilities for piecewise functions.
```python3
def test_piecewise_basic():
    expr1 = Piecewise((x, x < 0), (10, True))
    expr2 = Piecewise((x - 3, x <= 0), ((x + 1)**2, x < 10), (5, True))
    assert limit(expr1, x, 0, dir = '+') == 10
    assert limit(expr1, x, 0, dir = '-') == 0
    assert limit(expr1, x, oo) == 10
    assert limit(expr1, x, -oo) == -oo
    assert limit(expr2, x, 0, dir = '+') == 1
    assert limit(expr2, x, 0, dir = '-') == -3
    assert limit(expr2, x, 10, dir = '+') == 5
    assert limit(expr2, x, 10, dir = '-') == 121
    assert limit(expr2, x, oo) == 5
    assert limit(expr2, x, -oo) == -oo
    raises(ValueError, lambda: limit(expr1, x, 0, dir='+-'))
    raises(ValueError, lambda: limit(expr2, x, 0, dir='+-'))
    raises(ValueError, lambda: limit(expr2, x, 10, dir='+-'))


def test_issue_23836():
    p = Piecewise((x**3, x < 3), (-x**2, x > 3), (2, True))
    assert limit(p, x, 3, '+') == -9
    assert limit(p, x, 3, '-') == 27
    raises(ValueError, lambda: limit(p, x, 3, dir='+-'))
```
### 3. Not Allowing Log(Exp(...)) Simplification to Happen in Gruntz
The Gruntz algorithm is sensitive to the form in which exp-log terms are passed in its routines, as explained in this [comment](https://github.com/sympy/sympy/issues/15323#issuecomment-233678399). Sympy used to auto-simplify terms of the form exp(log(...)), which caused problems with the workings of Gruntz. This issue was resolved in [PR #26848](https://github.com/sympy/sympy/pull/26848) by ensuring every symbolic pow term is expressed in the form exp(exp*log(base)).
```python3
def test_issue_22982_15323():
    assert limit((log(E + 1/x) - 1)**(1 - sqrt(E + 1/x)), x, oo) == oo
    assert limit((1 - 1/x)**x*(log(1 - 1/x) + 1/(x*(1 - 1/x))), x, 1, dir='+') == 1
    assert limit((log(E + 1/x) )**(1 - sqrt(E + 1/x)), x, oo) == 1
    assert limit((log(E + 1/x) - 1)**(- sqrt(E + 1/x)), x, oo) == oo
```

##  Series expansions

### 1. Modified Bessel Functions
Modified Bessel functions besseli and besselk lacked implementations for asymptotic expansions at infinity, which caused limit computations involving these functions to fail at infinity. In [#26298](https://github.com/sympy/sympy/pull/26298), the aseries expansion, along with helper classes _besseli and _besselk, was added to handle series expansions and limit evaluations at infinity.
```python3
    #test for aseries
    assert besselk(0,x).series(x, oo, n=4) == sqrt(2)*sqrt(pi)*(sqrt(1/x) + (1/x)**(S(3)/2)/8 - \
            3*(1/x)**(S(5)/2)/128 + 15*(1/x)**(S(7)/2)/1024 + O((1/x)**(S(9)/2), (x, oo)))*exp(-x)/2
    assert besselk(0,x).series(x, -oo, n=4) == sqrt(2)*sqrt(pi)*(-I*sqrt(-1/x) + I*(-1/x)**(S(3)/2)/8 + \
            3*I*(-1/x)**(S(5)/2)/128 + 15*I*(-1/x)**(S(7)/2)/1024 + O((-1/x)**(S(9)/2), (x, -oo)))*exp(-x)/2

    #test for aseries
    assert besseli(0,x).series(x, oo, n=4) == sqrt(2)*(sqrt(1/x) - (1/x)**(S(3)/2)/8 - \
        3*(1/x)**(S(5)/2)/128 - 15*(1/x)**(S(7)/2)/1024 + O((1/x)**(S(9)/2), (x, oo)))*exp(x)/(2*sqrt(pi))
    assert besseli(0,x).series(x,-oo, n=4) == sqrt(2)*(sqrt(-1/x) - (-1/x)**(S(3)/2)/8 - 3*(-1/x)**(S(5)/2)/128 - \
        15*(-1/x)**(S(7)/2)/1024 + O((-1/x)**(S(9)/2), (x, -oo)))*exp(-x)/(2*sqrt(pi))

```

### 2. Airy functions 
Airyai and Airybi lacked asymptotic expansions for large values of their arguments, and thus were unable to compute limits at infinity. In [#26951](https://github.com/sympy/sympy/pull/26951), asymptotic expansions were implemented for these functions, along with helper classes _airyai and _airybi to make them tractable for Gruntz.
### 3. LambertW
The series-related methods of LambertW were poorly implemented and required partial or full rewriting. In [#26961](https://github.com/sympy/sympy/pull/26961), the methods _eval_as_leading_term, _eval_nseries, and a new _eval_aseries for asymptotic series computations at infinity were added.
```python3
    #test nseries
    assert LambertW(x).series(x) == x - x**2 + 3*x**3/2 - 8*x**4/3 + 125*x**5/24 + O(x**6)
    assert LambertW(exp(x)).series(x, n=3) == LambertW(1) + x*LambertW(1)/(LambertW(1) + 1) + \
        x**2*(-LambertW(1)**2/(2*LambertW(1)**3 + 6*LambertW(1)**2 + 2 + 6*LambertW(1)) + \
        LambertW(1)/(2*LambertW(1)**2 + 2 + 4*LambertW(1))) + O(x**3)
    assert LambertW(x+1).series(x, n=3) == LambertW(1) + x*LambertW(1)/(LambertW(1) + 1) + \
        x**2*(-LambertW(1)/(2*LambertW(1) + 2) - LambertW(1)**2/(2*LambertW(1)**3 + 6*LambertW(1)**2 + \
        2 + 6*LambertW(1)) + LambertW(1)/(2*LambertW(1)**2 + 2 + 4*LambertW(1))) + O(x**3)
    assert LambertW(sqrt(x)).series(x) == -x - 8*x**2/3 - 54*x**3/5 - 16384*x**4/315 - 156250*x**5/567 + \
        sqrt(x) + 3*x**(S(3)/2)/2 + 125*x**(S(5)/2)/24 + 16807*x**(S(7)/2)/720 + 531441*x**(S(9)/2)/4480 + \
        2357947691*x**(S(11)/2)/3628800 + O(x**6)

    #test aseries
    assert LambertW(x).series(x, oo, n=2) == -log(log(x))/log(x)**2 + log(log(x))/log(x) - log(log(x)) + \
        log(x) + O(x**(-2), (x, oo))
    assert LambertW(exp(x)).series(x, oo, n=3) == 3*log(x)**2/x**4 + log(x)/x**3 - 3*log(x)**2/(2*x**3) - \
        log(x)/x**2 + log(x)**2/(2*x**2) + log(x)/x - log(x) + x + O(exp(-3*x), (x, oo))
```

### 4. BesselY
BesselY lacked series expansions for non-integer orders. The necessary implementations were added in [#27032](https://github.com/sympy/sympy/pull/27032).
```python3

def test_bessely_frac_order_series():
    assert bessely(S(1)/2, x).series(x, n=2) == -sqrt(2)/(sqrt(pi)*sqrt(x)) + sqrt(2)*x**(S(3)/2)/\
        (2*sqrt(pi)) + O(x**2)
    assert bessely(S(5)/3, x).series(x, n=2) == -2*2**(S(2)/3)*gamma(S(5)/3)/(pi*x**(S(5)/3)) - 3*2**(S(2)/3)*x**(S(1)/3)\
        *gamma(S(5)/3)/(4*pi) - 2**(S(1)/3)*x**(S(5)/3)*gamma(-S(5)/3)/(8*pi) + O(x**2)
    assert bessely(S(1)/2, sqrt(x)).series(x, n=2) == -sqrt(2)/(sqrt(pi)*x**(S(1)/4)) + sqrt(2)*x**(S(3)/4)/\
        (2*sqrt(pi)) - sqrt(2)*x**(S(7)/4)/(24*sqrt(pi)) + O(x**2)
    assert bessely(S(1)/2, x**2).series(x, n=2) == -sqrt(2)/(sqrt(pi)*x) + O(x**2)
```

### 5. Abs(absolute value function)
There were problems involving series expansion of expressions containing `abs` around branch cuts, through [#26349](https://github.com/sympy/sympy/pull/26349) bugs present in the `_eval_nseries` method of the `abs` function were fixed, as can be seen here:
```python3
def test_issue_25682():
    x = Symbol('x', negative=True)
    y = Symbol('y', positive=True)
    assert (1/abs(sqrt(1 - (-1 + 1/x)**2))).series(x) == -x - x**2 - 3*x**3/2 - 5*x**4/2 - 35*x**5/8 + O(x**6)
    assert (1/abs(sqrt(1 - (-1 + 1/y)**2))).series(y) == y + y**2 + 3*y**3/2 + 5*y**4/2 + 35*y**5/8 + O(y**6)
    assert abs(sqrt(sin(x))).series(x) == sqrt(-x) - (-x)**(S(5)/2)/12 + (-x)**(S(9)/2)/1440 + O(x**6)
    assert abs(sqrt(sin(y))).series(y) == sqrt(y) - y**(S(5)/2)/12 + y**(S(9)/2)/1440 + O(y**6)
```
### 6. Gamma and Incomplete Gamma Functions
The gamma function lacked asymptotic series implementations at infinity, making limit computations at infinity impossible. In [#26892](https://github.com/sympy/sympy/pull/26892), these issues were addressed, and leading term methods for uppergamma and lowergamma were added, along with extending the aseries implementation for loggamma.

```python3
def test_gamma_limit():
    assert limit(gamma(x), x, oo) == S.Infinity
    assert limit(gamma(x), x, -oo) == S.Zero
    assert limit(gamma(1/x), x, 0, dir='+') == S.Infinity
    assert limit(gamma(1/x), x, 0, dir='-') == S.Zero
``` 
and also the leading term methods for incomplete gamma functions i.e `uppergamma` and `lowergamma` were added, along with extending the aseries implementation for loggamma for negative infinity.
### 7. Expint (Exponential Integral)
The expint function in SymPy lacked proper handling of series and limits. In [#26892](https://github.com/sympy/sympy/pull/26892), an aseries expansion was implemented for expint, along with a helper class _expint to make it tractable for Gruntz.

```python3
    # test leading term
    assert expint(1, x).as_leading_term(x) == -log(x) - EulerGamma
    assert expint(3, x).as_leading_term(x) == S.Half
    assert expint(1, 1/x).as_leading_term(x, logx=None, cdir=1) ==  expint(1, 1/x)
    assert expint(1, 1/x).as_leading_term(x, logx=None, cdir=-1) ==  expint(1, 1/x)

    # test limits
    assert limit(expint(3, x), x, oo) == S.Zero
    assert limit(expint(1, x), x, oo) == S.Zero
    assert limit(expint(3, x), x, -oo) == S.NegativeInfinity
    assert limit(expint(1, x), x, -oo) == S.NegativeInfinity
    assert limit(expint(1, 1/x), x, 0, dir='+') == S.Zero
    assert limit(expint(1, 1/x), x, 0, dir='-') == S.NegativeInfinity
```
### 8. Hyper
The Hypergeometric functions implementation in sympy lacked series support for asymptotic expansion at infinity, in [#26064](https://github.com/sympy/sympy/pull/26064) the aseries implementation for the case of `p=q+1` was added along with relevant limit computations abilities.

### 9. Zeta and lerchhi (WIP) 
a patch for adding the missing series expansion is almost ready we, just need some reviews before we can get it in.


##  Miscellaneous
### 1. Removing instances of nsimplify from codebase
   There were instances of nsimplify in the codebase that were added previously but that proved to a problem as internally nsimplify is not very accurate and thus is itended to be public function and not something to be called internally.
[#26693](https://github.com/sympy/sympy/pull/26693) and [#26036](https://github.com/sympy/sympy/pull/26036)
### 2. refactored code in order class.
   The code in order class requried refactoring especially the `_eval_subs` part of the code which had many fundamental flaws. In [#26941](https://github.com/sympy/sympy/pull/26941) such bugs were fixed.
```python3
    assert O(x).subs(x, O(x)) == O(x)
    assert O(x**2).subs(x, x + O(x)) == O(x**2)
    assert O(x, (x, oo)).subs(x, O(x, (x, oo))) == O(x, (x, oo))
    assert O(x**2, (x, oo)).subs(x, x + O(x, (x, oo))) == O(x**2, (x, oo))
    assert (x + O(x**2)).subs(x, x + O(x**2)) == x + O(x**2)
    assert (x**2 + O(x**2) + 1/x**2).subs(x, x + O(x**2)) == (x + O(x**2))**(-2) + O(x**2)
    assert (x**2 + O(x**2) + 1).subs(x, x + O(x**2)) == 1 + O(x**2)
    assert O(x, (x, oo)).subs(x, x + O(x**2, (x, oo))) == O(x**2, (x, oo))
    assert sin(x).series(n=8).subs(x,sin(x).series(n=8)).expand() == x - x**3/3 + x**5/10 - 8*x**7/315 + O(x**8)
    assert cos(x).series(n=8).subs(x,sin(x).series(n=8)).expand() == 1 - x**2/2 + 5*x**4/24 - 37*x**6/720 + O(x**8)
    assert O(x).subs(x, O(1/x, (x, oo))) == O(1/x, (x, oo))
```





#  Future Work
1. Coming to the possible future work there is a lot that can be achieved in the series module, namely the implementation of a new series class will greatly help and will be able to unify all the currently not so organised series module. A detailed overview about what should be done in the process is in [#26957](https://github.com/sympy/sympy/issues/26957)
2. Also the recently discovered problems in the order modules need to be solved as pointed out in issues [#27031](https://github.com/sympy/sympy/issues/27031) and [#27048](https://github.com/sympy/sympy/issues/27048)
3. When it comes to the current modus operandi which requires the use of Order._eval_subs a lot for series expansions([How?](https://github.com/sympy/sympy/pull/26941#issuecomment-2286002532)) we need the overall procedure of substitution to be better but currently the only bottleneck in that is the use of solveset in the code. Solveset is not only expensive and overkill for the job but it is not implemented for many kinds of solution finding. So untill a whole new routine of series computation(perhaps a new class as mentioned above) comes up, hoping that future patches improving solveset is the way out.

#  Conclusion
My GSoC journey has been incredibly fulfilling, as I delved deep into the symbolic computation realm and improved SymPy’s series expansions and limit computations. Working alongside my mentors, I learned a great deal about symbolic mathematics, Python, and open-source development, which will shape my future endeavors.