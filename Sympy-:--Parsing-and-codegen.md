#  **Proposal**  
##  Abstract
Sympy a Computer Algebra System written in python has `parsing` as sub modules inside it, which converts python like expressions to instances of Sympy. My proposal aims to add some improvements in parsing module by adding parsers to parse C-like expressions to Sympy expressions as well as a parser to parse functions in textual format.        
Sympy also has a submodule `printing` and `utilities.codegen` which interacts with each other and generate routines in different languages from a given Sympy expression.My Proposal aims to generate optimized and enhanced code by the use of some optimization tricks and add some supports which are not implemented yet.  
##  Deliverables     
Note:- Reg. next 2 proposals my approach will be to do some edit in sympify function inside `core.sympify` i.e to add an attribute type so that the sympify will be able to know which parser to call and set python as default for e.g:    
```
>>>  S('x++',type='C')
x + 1
``` 
1. **Parsing of C-like expressions to instances of sympy**  
I would like to add a parser inside parsing module to parse C-like expressions to the instances of Sympy, which will help C programmers to pass complex mathematical expressions in C to sympy and the parser will parse the C-like expression to instances of Sympy and then Sympy will calculate from the expression and generate the corresponding result or routine in C to the user.  
i.e   
```
>>> expr =  sympify('x++ + ++x + x++',type='c')# here to pass a type of expression 
>>> expr.subs(x,5)#here it converts the C-like expression to instances of sympy and returns result
19  
>>> x
8
>>> [(c,d),(e,f)]=codegen(('complex_sin',S(sin(sin(x++ + ++x + x++)),type='c')),'c',header=False,empty=True)
>>> print d
#include "complex_sin.h"
#include <math.h>

double complex_sin(double x) {

   double f_result;
   f_result = sin(sin(x++ + ++x + x++));#here it generates equivalent C code containing C-like expressions.
   return f_result;

}
```    
the above I showed just simple C-like expressions and similarly, we can also manipulate complex C-like expressions.     
It will also help the users to manipulate previously written C file using Sympy.  
2. **Implementation of `Text-based functions`**  
I would like to add an ability to sympy using which general users can interact with the sympy, e.g. consider that a non-programmer would like to know integration of cos(sin(tan(x))) w.r.t x. So here he need not know the correct syntax for computing this in sympy, He will just write `integrate cos(sin(tan(x))) w.r.t x'` and then sympy will parse that into instances of sympy and produce the result after computation.        
3. **Generated C codes should support Complex implementation.**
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
4. **Rewrite expressions using `fma()` i.e. fused multiplication addition**  
Consider the expression `x*y+z`, calculating the expression value with integers is easy but if floating point values are involved then accuracy in the result is low because according to IEEE (http://en.wikipedia.org/wiki/IEEE_floating_point)   standard; after multiplication, the multiplied value should be rounded and checked for exceptions and then addition should be performed.Which may lead to loosing accuracy.  
 What `fma()` does is, it skips the rounding part and calculates the total value and then returns the result thus saving circuit time and gives us more accuracy.    
5. **Gnerate routines to evaluate Polynomials using horner's rule**  
```
>>> [(c,d),(e,f)]=codegen(("f",poly(x*(x**2 + x - 1)**2).eval(y)),"c",header=Fal
se,empty=True)
>>> print d
#include "f.h"
#include <math.h>

double f(double y) {

   double f_result;
   f_result = pow(y, 5) + 2*pow(y, 4) - pow(y, 3) - 2*pow(y, 2) + y;
   return f_result;

}
```  
 From above generated routine it can be seen that the polynomial is evaluated using naive algorithm or traditional algorithm which has multiple calls to pow and a time complexity of O(n^2) but using horner's rule the polynomial can be evaluated easily with a time complexity of O(n).  
should be:  
```
#include "f.h"
#include <math.h>

double f(double y) {

   double f_result;
   f_result = y*(y*(y*(y*(y+2)-1)-2)+1);
   return f_result;

}
```
6. **Implementing Sum in code printers**  
 Consider the following code snippet:  
```
>>> ccode(Sum(x**2,(x,0,9)))
'// Not supported in C:\n// tuple\nSum(pow(x, 2), (x, 0, 9))'
>>> octave_code(Sum(x**2,(x,0,9)))
'Sum(x.^2, {x, 0, 9})'
```  
As seen above code printers can't print `Sum`and if they are printing they are printing wrong as in case of octave.
This is regarding the issue https://github.com/sympy/sympy/issues/10194 opened by asmeurer.  
7. **Implementing `exp2` in place of `pow(2,x)`**  
```
>>> ccode('2**x')
'pow(2, x)'
```  
Though above-generated code works well, but using `exp2()` instead of `pow()` will be efficient because the power of 2 can be easily calculated by the use of bit shift operator and that is implemented in `exp2()` function defined in math.h header file.  
Similarly, I would like to add functions:  
`exp2f()` - for floating point function evaluation.  
`expml(x)` - for calculating `exp(x)-1`  
8. **Solving issue reg. bit wise operators and logical operators**  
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
9. **Making Sympy more interactive using NLP techniques**   
Note:- If time permits      
Here my idea is to make `sympy` more interactive using NLP techniques:   
for e.g.   
```
>>> sympify('(x+2)**2').subs(x,8)
100
>>> why
8 + 2 = 10 
10**2 = 100
```  
i.e user can interact with Sympy using natural languages and can also know the flow of calculation.
 
##  Planning   
I am willing to give approx. 4 hrs per week during pre-GSoC period to get in touch with the mentors and get deeper into parsing codebase and `pycparser` codebase.During GSoC period I am willing to give 8hrs. daily.   
**Week 1**  
In this week I will start working on the implementation of `exp2()`,`expml()` and `fma()` inside code printer.As I have already familiarized myself with code printer codebase, SO this won't take much time.      
**Week 2**    
In this week I will start working on the implementation of horner's rule in generated C routine.        
**Week 3**  
In this week I will start working on the implementation of `complex.h` header file and corresponding printing methods to print functions inside that header file.        
**Week 4**   
In this week I will start working on the implementation of Sum function inside code printer and this will require a little bit of thought reg. it's implementation. As discussed in the issue the problem was adding this inside another expression so I am planning on implementing this with the help of function.   
**Week 5**   
In this week I will switch my work to parsing module and start working on resolving parsing anomaly of the bitwise operator and logical operator.    
**Week 6, 7**    
In this week I will start working on developing parser for C.    
**Week 8, 9, 10, 11**    
In this week I will start working on implementing a parser to parse text-based function.As this is a little bit difficult comparative to others I am giving this maximum time of 4 weeks and here I will also work on `core.sympify` as I have to add some attributes to `sympify()` and make proper calls to correct parser and import parsing modules.    
**Week 12**     
In this week I will debug the whole project I have done and submit it.    
**I would like to start work as soon as possible so that I can assure successful completion of my project and debug it.**   
## Related Work   
Related works include [`PLY`](https://en.wikipedia.org/wiki/PLY_(Python_Lex-Yacc)) which implements lex and Yacc tools for parsing purpose in python and [`pycparser`](https://github.com/eliben/pycparser) a parser to parse C language implementing this tool by the implementation of LR parsing technique.     
My work in pre-GSoC period will be to get into their source code and getting an idea of how it is implemented in python and with reference to that I will implement parser for C expressions only and convert to instances of Sympy and after completion of them I will work on parser for Text based function implementation. 
##  About me    
**Name** : - Satya Prakash Dwibedi     
**E-mail** :- akash581050@gmail.com      
**GitHub** :- [SatyaPrakashDwibedi](https://github.com/SatyaPrakashDwibedi)    
**Ph.No**  :- +917751844623    
##  Biographical Information          
I am a 3rd. year student at College of Engineering and Technology, BBSR, India in Information Technology. I am an intermediate python programmer. I am passionate about making things work fast, efficient and make them as general as possible.   
Note: - I belong to TimeZone GMT+5.30.So I would request assigned mentor to give me complete details of his schedule so that I would cope up with him and adjust my time accordingly.   
##  How do I fit in     
### **Me as the programmer**
* **Platform and Editor**  
I work on windows platform and prefer IDLE(Python GUI) as primary editor for python and sometimes Sublimetext3.
I prefer IDLE because it gives python type look and I prefer it over other interpreters because it's light and doesn't
take much CPU space.
* **Programming Experience**     
I started coding in C in my first year, then took C++ in the second year and I love C because it has the powerful thing called pointers using which we can manipulate hardware and memory blocks.Then in my third year I just tried to learn this new language called Python but after writing 3-4 lines of code I fell in love with it because as it's said: "SIMPLICITY IS BEAUTY". 
I also have experience in SQL, Java and now I have Javascript and HTML in my Sem. so I am almost at the end of the completion of these languages.  
      Projects I have done include:  
         1. https://github.com/SatyaPrakashDwibedi/File_Reader: -  Reads a text file choose by user; designed using Python  
         2. https://github.com/SatyaPrakashDwibedi/TEXTEDITOR: -  A simple Text Editor  
         3. https://github.com/SatyaPrakashDwibedi/Proposal_card: - A proposal card to ask a girl out.  
    I love open source coding as it helps to know other developers and improve one’s coding abilities as well as innovating ideas to solve problems and lets students and developers like us to manipulate codes according to our requirement.
* **Flavours of `sympy`**  
     Consider the following code snippet
```
>>> x,y=symbols('x y',integer=True)
>>> from sympy.utilities.codegen import codegen
>>> [(c,d),(e,f)]=codegen(("f",x**y),"C",header=False,empty=True)
>>> print d
#include "f.h"
#include <math.h>

double f(int x, int y) {

   double f_result;
   f_result = pow(x, y);
   return f_result;

}

``` 
this is cool because instead of 6 lines in C, I just had to write 4 line in `python` using `Sympy` package. This is just a glimpse of how marvelously it can help to solve complicated mathematical statements.
This is not just one and It can solve complicated mathematical statements 
```
>>> i=symbols('i')
>>> expr=Sum(sin(cos(sin(i)))**2,(i,0,9))
>>> expr.doit()
sin(cos(sin(8)))**2 + sin(cos(sin(5)))**2 + sin(cos(sin(2)))**2 + sin(cos(sin(1)
))**2 + sin(cos(sin(4)))**2 + sin(cos(sin(7)))**2 + sin(cos(sin(9)))**2 + sin(co
s(sin(6)))**2 + sin(cos(sin(3)))**2 + sin(1)**2
```
So, basically it's awsome.
* **Qualifications I do have to implement the idea**  
I have done programming in python and made myself familiarized with code-printer codebase and codegen codebase and solved some issues:   
1. https://github.com/sympy/sympy/pull/12298 (merged)
2. https://github.com/sympy/sympy/pull/12433 (to be merged)
also Opened some issues:       
1. https://github.com/sympy/sympy/issues/12423 (solved)
2. https://github.com/sympy/sympy/issues/12453 (work to be carried on during GSoC period)
3. https://github.com/sympy/sympy/issues/12356 (found duplicate and work to be crried on during GSoC period)
So I will have less problem in fixing issues I have mentioned and as I have some experience in C I can easily detect my bugs while fixing it.       
I also have thorough knowledge about how Git, Gitter, Mailing list works and also the code of conduct.      
As I have made myself familiarized with reading source code, so it won't be difficult for me to read other's source codes so I will face less problem while reading parsing source code.      
I have taken the compiler design course at the college level and will get deeper into it during the pre-GSoC period and focus mainly on the application part.   
The courses I have taken include:  
    1. [Compiler Dsign](https://www.youtube.com/playlist?list=PLbMVogVj5nJQNjkHZgwuAlfQ9tzmQDxjA)    
    2. [Theory of Computation](https://www.youtube.com/playlist?list=PLbMVogVj5nJSd25WnSU144ZyGmsqjuKr3)      
**I am willing to complete my project successfully and promise not to leave in between by disappointing you.**   
**I am promising to put my best.**     
# References      
1. [Codegen Ideas](https://github.com/sympy/sympy/wiki/Code-Generation-Ideas)    
2. [Codegen Notes](https://github.com/sympy/sympy/wiki/Code-Generation-Notes)   
3. [Parsing Wiki](https://github.com/sympy/sympy/wiki/Parsing)   
4. [Aaron Meurer GSoC application 2009](https://github.com/sympy/sympy/wiki/GSoC-2009-Application-Aaron-Meurer)     
5. [Cpp manuals.](http://en.cppreference.com/w/c/numeric/math)