This report summarizes my work in the Google Summer of Code 2024 under Sympy, titled "Improving Series Expansions and Limit Computations". I was mentored by [Anutosh Bhatt ](https://github.com/anutosh491)and [Oscar Benjamin](https://github.com/oscarbenjamin).
# About me
I am Arnab Nandi, a fourth-year Undergraduate student at the Indian Institute of Technology Kharagpur pursuing a major in Civil Engineering and minor in Computer Science.

# Project Overview
The main focus of my project was to help identify and remove major pain points in the already mature series module. The work done in my roject can be broadly classified into two parts i.e solving major bug problems in limit computation and implementing series methods for functions which were not implemented uptill now and thus enabling there limit computation and series expansions.

##  Limit computaitons
1. limit computation of undefined functions
2. limit computations for piecewise functions
3. 


##  Series expansions

1. Modified Bessel functions
   Modified Bessel functions i.e besslI and besselk lacked implementation of asymtotic expansions at infinities, and since both weren't truly tractable at infinity limits involving modified bessel fnunctions failed at infinty hence in [#26298](https://github.com/sympy/sympy/pull/26298) the aseries expansion along with helper classes `_besseli` and `_besselk` were added for series computations and limit evaluations at infinty.
2. Airyai and Airybi
   Airy functions i.e Airyai(first kind) and Airybi(second kind) lacked asymtotic expansions for large values of its argument and thus unable to calculate the values of limits of these functions at infinty. In [#26951](https://github.com/sympy/sympy/pull/26951)
3. LambertW
4. BesselY
5. Abs(absolute value function)


##  Miscellaneous
1. Removing instances of nsimplify from codebase
   There were instances of nsimplify in the codebase that were added previously but that proved to a problem as internally nsimplify is not very accurate and thus is itended to be public function and not something to be called internally.
[#26693](https://github.com/sympy/sympy/pull/26693) and [#26036](https://github.com/sympy/sympy/pull/26036)
2. refactored code in order class.
   The code in order class requried refactoring especially the




#  Future Work
Coming to the possible future work there is a lot that can be achieved in the series module, namely the implementation of a new series class will greatly help and will be able to unify all the currently not so organised series module. 

also the recent problems in the order modules need to be solved.
