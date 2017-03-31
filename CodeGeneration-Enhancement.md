# Me the person
 **Name**: Satya Prakash Dwibedi  
 **Email**: akash581050@gmail.com  
 **University**: Biju Patnaik University of Technology  
 **GitHub username**: SatyaPrakashDwibedi  
 **Phone no.** :- +917751844623
##  Short Bio  
   I am currently pursuing bachelor of technology in Information Technology. I love to make systems work as fast as possible and as efficiently as possible and coding them in the different languages with different efficiency and run time and make them fight in my mind about which one is more efficient and how the other one can be is fun.  
# **Proposal**
  ###  Abstract  
 Sympy a computer algebra system written in python has utility.codegen as it's submodule; which generates equivalent  
routines in supported languages from a given Sympy expression. My proposal aims to increase the list of supported   languages in utility.codegen module and to do some changes in previously existing code base in codegen.py which will   increase the efficiency of routine generated in C .
  ##  Idea and Implementation
  *  ###  Generating Javascript equivalent routine from given sympy expression     
```
      >>>[(js_name,js_code)]=codegen(("test",x**y),"Js",empty=False)
      function test(x,y)
      {
            var test_result=Math.pow(x,y);
            return test_result;
      }
```  
  
**Implementation**  
Implementing this is going to take comparatively less time because Javascript code printer is already implemented in `printing` module, so I just have to add a class inside `codegen.py` and then add methods inside it to print  
TODOs: 
- [ ] function name
- [ ] function opening and closing
- [ ] a call to `jscode` of printing module  
Here I won't have to define functions like `get_header()`,`get_prototype()` etc. as java script doesn't have one.
* ##  Generating equivalent LISP routine from given Sympy expression 
This involves Solving issue https://github.com/sympy/sympy/issues/11495  
   
**Implementation**  
Implementing this will take comparatively more time as I am new to this language.  
TODOs:
- [ ] adding a module `lispcode.py` inside printing module.  
  - [ ] converting Sympy expression which are infix by default to prefix expression  
  - [ ] adding a `LISPfunctions.py` inside `codegen` module to print corresponding implementation in LISP  
  - [ ] a dictionary showing mapping of sympy known functions to corresponding LISP functions  
  - [ ] adding a class `LISPCodePrinter` and adding LISP function ,loop and Macro printing methods inside it.  
  - [ ] defining a function `lispcode` as API for users to pass arguments to the LISP code module and get the code.
- [ ] adding a class `lispcodegenerator` inside `codegen.py`.  
- [ ] overriding `routine` function inside `Codegen` class as it supports multiple return variables.
- [ ] adding methods inside `lispcodegenerator` class to print function ending, closing and call to `lispcode` printer  
* ###  Enhancing generated C code  
 1. Involves solving issue https://github.com/sympy/sympy/issues/12453  
  TODOs are mentioned in issue after discussion.
 2. Solving issue https://github.com/sympy/sympy/issues/12356 (if time permits)  
##  Why did I chose it  
I personally find it really confusing when I switch between languages as different purposes. So I always thought if  learning one language can serve the purpose then it would be awesome and `sympy` package does that. By enhancing it i.e   adding more and more functionalities to it means increasing the super power of the package which will increase it's user   count and students like me will be greatly benefited from it as we won't have to run from languages to languages and   wasting time to remember the syntax and get acquainted with it. 
As java script is widely used in dynamic web programming I think implementing this will give Sympy users a great deal of 
benefit to implement complex mathematical operations and functions inside web pages i.e java script implementation with 
minimum utility of manpower and time.  
LISP as the name suggests Lots of Irritating Superfluous Parentheses is confusing to write or program with though it is vastly used in the field of Artificial Intelligence and implementing this will give Sympy users as well as python users 
an upper hand and I think it would be pretty cool and impressive to generate such complex irritating code from a beautiful simple code just through the use of Sympy.  
C routines printed in `codegen` from sympy expressions involving symbols in complex domain has not been implemented and 
data type double is printed for all; even when a variable can work with int data type which takes less memory in compairison to double. I think adding datatypes specific to symbols will take less memory and will be efficient.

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
this is cool because instead of 6 lines in C, I just had to write 4 line in `python` using `Sympy` package. This is just a glimpse of how marvellously it can help to solve complicated mathematical statements.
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

      
