# Me the person
***
 **Name**: Satya Prakash Dwibedi  
 **Email**: akash581050@gmail.com  
 **University**: Biju Patnaik University of Technology  
 **GitHub username**: SatyaPrakashDwibedi  
##  Short Bio  
   I am currently pursuing bachelor of technology in Information Technology. I love to make systems work as fast as possible and as efficiently as possible and coding them in the different languages with different efficiency and run time and make them fight in my mind about which one is more efficient and how the other one can be is fun.  
# Me the programmer
  * **Platform and Editor**  
      I work on windows platform and prefer IDLE(Python GUI) as primary editor for python and sometimes Sublimetext3.
 I prefer IDLE because it gives python type look and I prefer it over other interpreters because it's light and doesn't
 take much CPU space.
 * **Programming Experience**  
      I started coding in C in my first year, then took C++ in the second year and I love C because it has the powerful thing called pointers using which we can manipulate hardware and memory blocks.Then in my third year I just tried to learn this new language called Python but after writing 3-4 lines of code I fell in love with it because as it's said: "SIMPLICITY IS BEAUTY". 
      I also have experience in SQL, Java and now I have Javascript and HTML in my Sem. so I am almost at the end of the completion of these languages.  
      Projects I have done include:  
         1. https://github.com/SatyaPrakashDwibedi/File_Reader  :- Reads a text file choose by user; designed using Python  
         2. https://github.com/SatyaPrakashDwibedi/TEXTEDITOR   :- A simple Text Editor  
         3. https://github.com/SatyaPrakashDwibedi/Proposal_card:- A proposal card to ask a girl out.  
    I love open source coding as it helps to know other developers and improve one’s coding abilities as well as innovating ideas to solve problems and lets students and developers like us to manipulate codes according to our requirement.
 * **Flavours of sympy**  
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
this is cool because instead of 6 lines in C, I just had to write 4 line in `python` using `Sympy` package.. This is just a glimpse of how marvellously it can help to solve complicated mathematical statements.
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
 * **Contribution to sympy**  
    I started from starting of march of 2017 and within this span of time I have understood the workflow of  
`codegen` module and printing module and I also had my doubts cleared on `gitter` channel and also on `github` 
 while solving the issue and I found members to be really helpful and patient.
    * (merged)PR #12267 :- sign in fcode(Easy to Fix) again unmerged for enhancement

# Me and My Project  
  ##  What I want to achieve
   ###  Adding JavaScript Codegeneration ability in codegen  
   I would like `codgen` to generate Javascript equivalent code of `sympy` expressions.
      
```
      >>>[(js_name,js_code)]=codegen(("test",x**y),"Js",empty=False)
      function test(x,y)
      {
            var test_result=Math.pow(x,y);
            return test_result;
      }
```  
###  Adding LISP codegeneration ability in codegen  
Solving issue https://github.com/sympy/sympy/issues/11495  
###  Additional Goals  
Solving issue https://github.com/sympy/sympy/issues/12356   
##  Why did I chose it  
I personally find it really confusing when I switch between languages as different purposes. So I always thought if  learning one language can serve the purpose then it would be awesome and `sympy` package does that. By enhancing it i.e   adding more and more functionalities to it means increasing the super power of the package which will increase it's user   count and students like me will be greatly benefited from it as we won't have to run from languages to languages and   wasting time to remember the syntax and get acquainted with it.    
**I chose to add JavaScript functionality because**  
It is vastly used in web designing to add dynamic functionalities into the web page and as Javascript code length is almost same as C code which is too much but if we write one line of code in `sympy` and it can generate equivalent Javascript code then we can just refer to the file from HTML code which will help `sympy` users a lot in web designing.  
**I chose to add LISP functionality because**  
It's harder to code in LISP(Lots of Irritating Single Parentheses) in comparison to different languages though it has faster execution time and it's in close relation to AI. So I think to add it which will help AI system developers a lot and me too as I am planning on taking AI as my research line in future.
 ##  Qualifications I do have to implement the idea
I have thoroughly gone through `printing` and `utilities.codegen` module which interact among them to generate target language code and opened some issues:
* https://github.com/sympy/sympy/issues/12356 :- found to be dupe of https://github.com/sympy/sympy/issues/10194
* https://github.com/sympy/sympy/issues/12423 :- under discussion phase.  
**Following are the courses taken by me**
1. completed intro to javascript(Udacity)
2. Currently having Javascript as my semester subject
3. To have LISP by MIT after end of semester exam.
##  what other people have done on idea
The `jscode.py` has already been implemented in `printing` module which generates equivalent Javascript statement from `sympy` expression and I plan to make some enhancements in `utilities.codegen.py` by adding a class for `Javascript codegenerator`.
Like `jscode.py` I would like to add `lispcode.py` in `printing` module to print equivalent lisp statement from sympy expression and then adding class`lispcodegenerator`.
##  Time I can invest
I can invest up to 56 hrs. per week during GSOC period and 20 hrs. per week before and after the summer of code.
##  Planning
###  FOR ADDING JAVASCRIPT
**01. Week 1**  
Learn Javascript thoroughly and have an idea of how it can be optimized  
**02. Week 2**  
          Add JavascriptCodegenerator class in utilities.test.codegen Module and documentation  
      **03. Week 3**  
          Add test cases     
      **04. Week 4**  
          testing, discussing on can it be optimized if yes how  
      After passing all the test cases a PR will be submitted.  
      **05. Week 5**  
          Learn LISP thoroughly  
      **06. Week 6**  
          Adding lscode module inside printing module  
      **07. Week 7**  
          add test cases for `lscode` in printing.tests and run on the debugger to find bugs and fix them            
      **08. Week 8**  
          continuation of week 7 task.   
      **09. Week 9**  
          Add lispcodegenerator class in utilities.test.codegen Module and documentation
      **10. Week 10**  
          add test cases   
      **11. Week 11**  
          testing and debugging them and fixing them   
      **12. Week 12**  
          keeping this extra week on hand in case any extension required as per the issues because I am new to this field so I would say this week as my backup
     After passing all the test cases a PR will be issued.  
#  References:
1. CodeGeneration Notes

      
