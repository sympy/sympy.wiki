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
3. **Implementing Polynomials inside Code printers using horner's rule**  
```
>>> ccode('poly(x*(x**2 + x - 1)**2)')
"Poly(x**5 + 2*x**4 - x**3 - 2*x**2 + x, x, domain='ZZ')"
>>> fcode('poly(x*(x**2 + x - 1)**2)')
"      Poly(x**5 + 2*x**4 - x**3 - 2*x**2 + x, x, domain='ZZ')"
>>> octave_code('poly(x*(x**2 + x - 1)**2)')
"Poly(x**5 + 2*x**4 - x**3 - 2*x**2 + x, x, domain='ZZ')"
>>> [(c,d),(e,f)]=codegen(("f",poly(x*(x**2 + x - 1)**2)),"c",header=False,empty
=True)
>>> print d
#include "f.h"
#include <math.h>

double f(int x) {

   double f_result;
   f_result = Poly(x**5 + 2*x**4 - x**3 - 2*x**2 + x, x, domain='ZZ');
   return f_result;

}
```  
 As demonstrated above, though polynomials are printed but can't be used inside code; In above generated C routine it represents Polynomial as a Polynomial function but there is no such function in math.h header file or C.
So In my project I would like to implement them using Horner's algorithm which is most efficient as it have time complexity of O(n) in compairison to naive algorithm for solving polynomials which have time complexity of  O(n^2).   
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
5. **Implementing `exp2` in place of `pow(2,x)`**  
```
>>> ccode('2**x')
'pow(2, x)'
```  
Though above-generated code works well, but using `exp2()` instead of `pow()` will be efficient because the power of 2 can be easily calculated by the use of bit shift operator and that is implemented in `exp2()` function defined in math.h header file.  
Similarly, I would like to add functions:  
`exp2f()` - for floating point function evaluation.  
`expml(x)` - for calculating `exp(x)-1`  
6. **Solving issue reg. bit wise operators and logical operators**  
consider:  
```
>>> ccode('x & y')
'x && y'
>>> ccode('And(x,y)')
'x && y'
```  
The above 2 executed statement shows that either the use of bit wise operator `&` or logical operator `And(x,y)` leads to same code in C which is an ambiguity.The main issue is when a programmer would like to generate C routine containing bit wise operator.
The code should be executed like this:  
```
>>> ccode('x & y')
'x & y'
>>> ccode('And(x,y)')
'x && y'
```  
It is related to issue https://github.com/sympy/sympy/issues/5353, as discussed there the error lies inside the `sympy_parser` which parses `x & y` as And(x,y). So I would like to work on this as this would resolve the anomaly of programmers who want to generate code with both bitwise and logical operators.  
7. 