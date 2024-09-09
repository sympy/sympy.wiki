This report summarizes my work in the Google Summer of Code 2024 under Sympy, titled "Improving Series Expansions and Limit Computations". I was mentored by [Anutosh Bhatt ](https://github.com/anutosh491)and [Oscar Benjamin](https://github.com/oscarbenjamin).
# About me
I am Arnab Nandi, a fourth-year Undergraduate student at the Indian Institute of Technology Kharagpur pursuing a major in Civil Engineering and minor in Computer Science.

# Project Overview
The main focus of my project was to help identify and remove major pain points in the already mature series module. The work done in my project can be broadly classified into two parts i.e solving major bug problems in limit computation and implementing series methods for functions which were not implemented uptil now and thus enabling there limit computation and series expansions.

##  Limit computations
### 1. limit computation of undefined functions
### 2. limit computations for piecewise functions
### 3. Not allowing log(exp(...)) simplification to happen in gruntz


##  Series expansions

### 1. Modified Bessel functions
   Modified Bessel functions i.e besslI and besselk lacked implementation of asymtotic expansions at infinities, and since both weren't truly tractable at infinity limits involving modified bessel fnunctions failed at infinty hence in [#26298](https://github.com/sympy/sympy/pull/26298) the aseries expansion along with helper classes `_besseli` and `_besselk` were added for series computations and limit evaluations at infinty.
### 2. Airyai and Airybi
   Airy functions i.e Airyai(first kind) and Airybi(second kind) lacked asymtotic expansions for large values of its argument and thus unable to calculate the values of limits of these functions at infinty. In [#26951](https://github.com/sympy/sympy/pull/26951) implementation for asymptotic expansion at infinity was done along with adding helper classes  `_airyai` and `_airybi` that help in limit comutatoion by making them tractable for gruntz to work upon were added.

### 3. LambertW
   All the series related methods were poorly written and thus had to be partly or fully rewritten including the `_eval_as_leading_term`, `_eval_nseries` and a new `_eval_aseries` was added in [#26961](https://github.com/sympy/sympy/pull/26961)for asymptotic series computations at infinty, along with limit comutations.
### 4. BesselY
BesselY lacked series expansions for non-integer orders and thus implementations for the same was added thorough [#27032](https://github.com/sympy/sympy/pull/27032)

### 5. Abs(absolute value function)
There were problems involving series expansion of expressions containing 
### 6. Gamma and incomplete gamma functions.
The gamma function lacked an asymptotic series implementation at infinity
### 7. Expint
expint function in sympy lacked proper handling of cases in `_eval_nseries` and limits of expressions containing as shown [here](https://github.com/sympy/sympy/pull/26892#issuecomment-2336783136), so in [#26892](https://github.com/sympy/sympy/pull/26892) among other things an aseries expansion was implmented for exipint along with a new helper class `_expint` for the purpose of tractable exressions at infinity for gruntz in limits.
### 8. Hyper
The Hypergeometric functions implementation in sympy lacked series support for asymptotic expansion at infinity, in [#26064](https://github.com/sympy/sympy/pull/26064) the aseries implementation for the case of `p=q+1` was added along with relevant limit computations abilities.

### 9. Zeta and lerchhi (WIP)  a patch for adding the missing series expansion is almost ready we, just need some reviews before we can get it in.


##  Miscellaneous
### 1. Removing instances of nsimplify from codebase
   There were instances of nsimplify in the codebase that were added previously but that proved to a problem as internally nsimplify is not very accurate and thus is itended to be public function and not something to be called internally.
[#26693](https://github.com/sympy/sympy/pull/26693) and [#26036](https://github.com/sympy/sympy/pull/26036)
### 2. refactored code in order class.
   The code in order class requried refactoring especially the `_eval_subs` part of the code which had many fundamental flaws. In [#26941](https://github.com/sympy/sympy/pull/26941) such bugs were fixed.





#  Future Work
Coming to the possible future work there is a lot that can be achieved in the series module, namely the implementation of a new series class will greatly help and will be able to unify all the currently not so organised series module. 

also the recent problems in the order modules need to be solved.
When it comes to the current modus operandi which requires the use of Order._eval_subs a lot for series expansions([How?](https://github.com/sympy/sympy/pull/26941#issuecomment-2286002532)) we need the overall procedure of substitution to be better but currently the only bottleneck in that is the use of solveset in the code. Solveset is not only expensive and overkill for the job but it is not implemented for many kinds of solution finding. So untill a whole new routine of series computation comes up hoping that future patches improving solveset is the way out.

Shi and Chi handling through new helper classes?
