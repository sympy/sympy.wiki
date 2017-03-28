# Rubi Integrator

***
## About Me
***
Basic Information
***
**NAME** : Gagan Arora<br>
**UNIVERSITY** : [Kurukshetra University,India](www.kuk.ac.in/)<br>
**Course Enrolled** : Bachelor of Technology in Computer Science Engineering<br>
**E-mail** : gagan@clavoir.com / clavoirr@gmail.com<br>
**GitHub Username** : [clavoirr](https://github.com/clavoirr)<br>
**Blog** : www.clavoir.com<br>
**Time Zone** : IST (UTC +5:30)<br>

***
## Personal Background
***
I am a 3rd year undergraduate pursuing Bachelor of Technology in  Computer Science Engineering at Kurukshetra University, India. I have been consistently exposed to the field of Mathematics since my high school, and have taken courses in Higher Mathematics including Algebra(linear,vector), Calculus(Differntial ,integral calculus,Multiple integral beta,gamma functions), Differntial equations,series and transformation(z , Fourier , Laplace) Discrete Mathematics,from B.S Garewal Advanced Engineering Mathematics - I,II & III as well as in Computer Science including Data Structures and Algorithm Design & Analysis in my Graduation.

***
## Programming Experience
***
I work on Windows 10 home edition with Intel(R) Core(TM) i5 - 4210U CPU @ 1.70 GHz 2.40 GHz machine with JetBrains PyCharm as a python IDE because of it's user-friendliness and quick learning curve. I am very much familiar with version control system and been using Git(command line) and GitHub for quite some time now. I have been programming for over 3 years now, I started with C and then learnt some Object Oriented Concepts and tried C++ and Due my my keen interest in Cyber Security  So i started learning Python.<br> I switched totally  to Python over an year ago due to the fact that there is little difference between Pseudo Code and Python code, which makes life of a Programmer much easier.I have secured  rank #521 at https://www.hackerrank.com/. in python practice track. and also have begginers level knowledge of Wolfram language<br>
Favorite Features of Python: Is its Split() function and beautifulSoup library basically used from developing Web crawlers. I was introduced to sympy from GSoC Website from where i start learning sympy from the tutorials On youtube and modules reference and documentation helped me in understanding Sympy Source Code.
***
# 
***
# The Project
***
## Overview
***
SymPy is a Python library for symbolic mathematics. It aims to become a full-featured computer algebra system (CAS) while keeping the code as simple as possible in order to be comprehensible and easily extensible.Presently there are a number of algorithms that handles integration:<br>

**sympy.integrals.risch.risch_integrate()** - Uses Risch algorithm <br>
**sympy.integrals.manualintegrate.manualintegrate()** - do step wise integration.based on rules.<br>

**sympy.integrals.trigonometry.trigintegrate()** - Integrates trigonometric functions.<br>

**sympy.integrals.rationaltools.ratint()** - Integrates rational functions.<br>

**sympy.integrals.meijerint.meijerg_definite() and sympy.integrals.meijerint.meijerg_indefinite()** - Integration using the Meijer G algorithm <br>

**sympy.integrals.heurisch.heurisch()** - Use  heuristic Risch algorithm.<br>

rule based system is new to sympy . It have many  **advantages** over other integration systems:-<br>
–
**Human and machine readable.** Since rules are defined using mathematical formulas rather than pro-
cedural programming constructs, they express a self-contained mathematical fact that can be attrac-
tively displayed in standard two-dimensional mathematical notation.<br>
–
**Able to show simplification steps.** The successive application of rules exactly corresponds to the steps
required  to  simplify  an  expression.  Thus  when  a  rule  is  applied,  it  can  display  itself  in  standard
mathematical notation as justification for the step, and then suspend further simplification so the
partially simplified result is returned.<br>
–
**Mechanical  rule  verification.**  Since  the  right  side  of  a  properly  defined  rule  is  just  a  mathemati-
cal expression, the rules validity can often be mechanically verified. For example, the right side of
integration rules can be differentiated to see if they equal the integrand on the left.<br>
–
**Facilitates program development.** The fact that properly defined rules are inherently self-contained
and free of side-effects makes it easy to test the effect on the system of selectively adding, modifying
or  deleting  rules.  Although  collections  of  rules  may  be  highly  recursive,  each  individual  rule  must
be able to stand on its own, thus making it possible to test it on examples before adding it to the
collection.<br>.
–
**Platform  independent.** Since  properly  defined  transformation  rules  consists  only  of  mathematical
expressions  and  pattern  matching  specifications,  the  translation  of  rules  from  the  syntax  of  one
computer algebra system to another is relatively straight-forward.<br>
–
**White box transparency.** For the most part, computer algebra systems appear as mysterious black
boxes  to  users  with  little  or  no  explanation  given  as  to  how  results  are  obtained.  However,  if  the
source file of rules on which a CAS is based were included with the system, it becomes a transparent
white box, making it possible for users to modify existing rules and even add new ones.<br>
–
**Fosters  community  development.**  The  open  source  nature  of  a  rule-based  repository  of  knowledge
would foster an active community of users. A website blog dedicated to a repository could provide
developers  the  ability  to  propose  new  rules  and  improvements  to  existing  ones.  Developers  would
vie with one another to get credit for adding new rules to the repository. Others would shoot down
defective  ones.  Thus  the  system  would  grow  and  evolve  in  Darwinian  fashion  much  the  same  way
Wikipedia does.<br>
–
**An active repository.** Encyclopedias and reference manuals, even on-line ones, are inherently passive
repositories in the sense that users have to find the knowledge required to solve a given problem, and
then manually apply it. However, given a problem a rule-based repository actively finds and applies
the knowledge required to solve it. Thus the knowledge in such repositories is in a much more useful
form.<br>

***
## Plan

***
Things to do For implementing Rubi Integrator in Sympy :- <br>
1:- **Wolfram to Sympy Convertor** :- Converting Integral rule from Mathemaica code to python code<br>
2:- **rubi engine**<br>

**Rubi Engine** is introduced based on the following steps :-<br>
Step 1:-**Transform algorithm** :- for converting expression into Sympy Expression <br> eg `( a + b * x )**n =pow (add (a ,mul (b ,x) ) ,n)`<br>
Step 2:- A **Pattern Matcher** based on general n-trees with  index<br>
Step 3:- A decision Tree which collect all the Integral rules
***
# Elaborating Each Steps
***
## Wolfram to Sympy Convertor
***
The Itegration Rules are available at[Rubi Website](http://www.apmaths.uwo.ca/~arich/IntegrationRules/PortableDocumentFiles/PortableDocumentFiles.html) are written in wolfram language .<br>
There is a parser fullform2sympy.py which transform Wolfram Fullform Expression to sympy expressions but it is limited to some subsets only .My goal is to improve the given Draft so it can parse every Integral Rule<br>
***
## Rubi Engine
***
### Step 1 :- Transform Algorithm

***
Develop an Algorithm which can make the given input expression in Sympy Expression eg `( a + b * x )**n =pow (add (a ,mul (b ,x) ) ,n)`<br>
There Are some rules for transforming the given expression :- <br>
1:The expression in Denominator are converted into numerator eg `1/x**n = x**-n`<br>
2:the root are converted into powers `sqrt(a + b*x) = (a + b*x)**1/2`<br>

3:The expression then converted into Sympy expression `(a + b*x)**1/2 = pow(add(a ,mul(b ,x))1/2)`<br>


***
## Step 2 :- Pattern Matcher
***
The **Pattern Matcher** takes the **expression** and convert it into the Transformed Expression from **Transform Algorithm** and generate the Array of **unique Key** used in making decision in decision tree containing Integration Rule<br>
The pattern Matcher is the general n-tree with contain also contain index value at each node<br>
The pattern  For Algebraic Expression is given Below<br>

  ![](http://www.clavoir.com/1.html)http://www.clavoir.com/1.html
the pattern for exponential and algebraic expression is<br>


Rules:-<br>
1:- if "(" occur igore <br>
2 :-put the function()  in stack with its node index<br>
2:-it "," occur backtrack to the node at the top of the stack<br>
3:-if ")" occur remove the top of the stack and move the node at stack [new top]<br>
4:- put the index of every node in the list uniq<br>
5:- Tree always start with muliply `(a+bx)**m  = 1*(a + bx)**m` <br>
Example:- from the tree reffernce www.clavoir.com/1.html<br>

`expr = (a + bx)**m` <br>
`transform_Algo(expr) = mul ( pow (add (a , mul ( b , x ) ) , m) )` <br>
### pass 1<br>
`mul ( pow (add (a , mul ( b , x ) ) , m) )` <br>
`stack = mul` <br>
`uniq = oo` <br>
### pass 2<br>
`pow (add (a , mul ( b , x ) ) , m) )` <br>
`stack = mul,pow`<br>
`uniq = 00,10`<br>
### pass 3<br>
`add (a , mul ( b , x ) ) , m) )` <br>
`stack = mul,pow,add` <br>
`uniq = 00,10,24` <br>
### pass 4<br>
`a , mul ( b , x ) ) , m) )` <br>
`stack = mul,pow,add` <br>
`uniq = 00,10,24,36` <br>
### pass 5<br>
`, mul ( b , x ) ) , m) )`        // backtrack to node 24  <br>
`stack = mul,pow,add,mul`  <br>
`uniq = 00,10,24,36,34,`  <br>
### pass 6<br>
`b , x ) ) , m) )// backtrack to node 24` <br>
`stack = mul,pow,add,mul` <br>
`uniq = 00,10,24,36,34,46` <br>
### pass 7<br>
`x ) ) , m) )// backtrack to node 34` <br>
`stack = mul,pow,add,mul`<br>
uniq = 00,10,24,36,34,46,45`<br>
### pass 8<br>
`) ) , m) )// pop[top]from stack` <br>
 `) , m) )// pop[top]from stack` <br>
`, m) )// backtrack to node stack[top]` <br>
`m) )// backtrack to node stack[top]` <br>

`stack = mul,pow` <br>
`uniq = 00,10,24,36,34,46,45,25` <br>
### pass 9<br>
`) )// remove stack[top]` <br>
`)// remove stack[top]` <br>
`stack =  null` <br>
`uniq = 00,10,24,36,34,46,45,25` <br>
 
Note :- this uniq key is used for traversing decision tree of integration rule<br>

***

## Decision Tree
***
The pure decision is made with the layers as<br>
![demo1](http://www.clavoir.com/2)www.clavoir.com/2.html
image:http://www.clavoir.com/3![demo tree](http://www.clavoir.com/3.html)
layer 0: Root Node contain unique key<br>

layer 1: it contain sub category of integration is divided eg (algebraic,exponential,...)<br>

layer 3: the sub category further divided into general expressions<br>

layer 4: the decision from layer 3 to 4 depend upon conditions given on rubi integrator website for exact match<br>
