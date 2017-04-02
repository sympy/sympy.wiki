#  Proposal  
##  Abstract
Sympy a Computer Algebra System written in python has `printing` and `utilities.codegen` as sub modules inside it, which interacts with each other and generate routines in different languages from a given Sympy expression.My Proposal aims to generate optimized and enhanced code by the use of some optimization tricks and add some supports which are not implemented yet.  
##  Deliverables  
1. **Generated C codes should support Complex implementation.**
```
>>> x=symbols('x',complex=True)
>>> ccode('x**2')
'pow(x, 2)'
```  
should be `cpow(x,2)` because `pow()` in C supports for real variable types only and `cpow()` is function defined specifically for calculation of complex powers.
Similarly:
```
>>> x=symbols('x',complex=True)
>>> [(c,d),(e,f)]=codegen(("f",x**2),"c",header=False,empty=True)
>>> print d
#include "f.h"
#include <math.h>

double f(double x) {

   double f_result;
   f_result = pow(x, 2);
   return f_result;

}
```  
here it includes header file `math.h` whereas it should be a combination of header file `complex.h`, inbuilt function `cpow()` inside it, the function return type should be `double complex` and the result i.e. `f_result` should also be of `double complex` type as the result of complex power calculation is complex in most of the cases. 
This also involves solving the issue https://github.com/sympy/sympy/issues/12453; which is actually issued by me.   
2. **Rewrite expressions using `fma()` fused multiplication addition**  
Consider the expression `x*y+z`, calculating the expression value with integers is easy but if floating point values are involved then accuracy in the result is low because according to IEEE (http://en.wikipedia.org/wiki/IEEE_floating_point)   standard; after multiplication, the multiplied value should be rounded and checked for exceptions and then addition should be performed.Which may lead to loosing accuracy.  
 What `fma()` does is, it skips the rounding part and calculates the total value and then returns the result thus saving circuit time and gives us more accuracy.  
 Here I will also look for implementing floating point value-specific methods like `fdim` etc.; while printing C specific routines from `sympy` expressions, which are designed specifically for calculations involving floating-point values in C thus preserving accuracy.   
3. **Using horner to solve polynomials**  
 
4. **Implementing Sum in code printers**  
 Consider the following code snippet:  
```
>>> ccode(Sum(x**2,(x,0,9)))
'// Not supported in C:\n// tuple\nSum(pow(x, 2), (x, 0, 9))'
>>> octave_code(Sum(x**2,(x,0,9)))
'Sum(x.^2, {x, 0, 9})'
```  
As seen above code printers can't print `Sum`and if they are printing they are printing wrong as in case of octave.
This is regarding the issue https://github.com/sympy/sympy/issues/10194 opened by asmeurer.  
4. **Implementing `exp2` in place of `pow(2,x)`**  
