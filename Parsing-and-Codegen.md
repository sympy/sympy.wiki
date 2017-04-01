**Deliverables**  
My project will focus on fixing some existing issues and the addition of parsers inside parsing module to parse C and FORTRAN expressions to instances of Sympy function.
1. addition of complex.h header file
   involves solving issue https://github.com/sympy/sympy/issues/12453
2. wrong output for bitwise and logical operators and addition of operators 
```
>>> ccode('x and y')
'y'
```  
should be `x && y`
and 
```
>>> ccode('x & y')
'x && y'
```  
should be `x & y` in C.
because `&` is a bitwise operator in python should be mapped to equivalent bitwise operator in C.   
bitshift operators are not implemented.  
```
>>> ccode('x >> y')
'// Not supported in C:\n// Implies\nImplies(x, y)'
```  
some other operators which are not implemented:  
```
>>> ccode('x%y')
'// Not supported in C:\n// Mod\nMod(x, y)'
```  
Implementing `Sum` in C https://github.com/sympy/sympy/issues/12356  
Implementing `range` in printers:
```
>>> ccode('range(9)')
'// Not supported in C:\n// range\nrange(9)'
>>> fcode('range(9)')
'C     Not supported in Fortran:\nC     range\n      range(9.0)'
```
3. Overriding `routine` module inside `CCodeGen` to return multiple values using a pointer.  
4. implementing other mathematical functions inside printing like `exp2`(for calculating power of 2 )  
5. redundant use of `math.h` inside code when not required i.e 
```
>>> [(c,d),(e,f)]=codegen(("f",x+y),"c",header=False,empty=True)
>>> print d
#include "f.h"
#include <math.h>

double f(double x, double y) {

   double f_result;
   f_result = x + y;
   return f_result;

}
```  
here it is redundant to use `math.h`.  
6. the addition of parsers inside parsing module to parse C-like expressions to instances of Sympy.     
7. the addition of parsers inside parsing module to parse FORTRAN-like expressions to instances of sympy. (if time permits)    
The addition of parsers will be useful to C and FORTRAN programmers respectively, which will give them the ability to use C-like and FORTRAN-like expressions to interact with Sympy, and it will give sympy the ability to edit the code once generated i.e. consider a case when sympy generates a C routine and writes that into a file and later a condition arises to access that file and edit or read the contents of it, if corresponding parsers not implemented will through parsing errors.
