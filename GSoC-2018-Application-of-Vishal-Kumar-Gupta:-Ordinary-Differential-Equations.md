# Basic Information about me
**Name** : Vishal Kumar Gupta

**University** : Indian Institute of Technology (IIT) Kharagpur, India

**Major** : Ocean Engineering and Naval Architecture

**Email** : vishalg2235@gmail.com

**Github** : [vishalg2235](https://github.com/vishalg2235)

**Age** : 21

# Personal Background

I am Vishal Gupta, an enthusiastic developer and a fourth-year undergraduate student at the Department of Ocean Engineering and Naval Architecture at the Indian Institute of Technology Kharagpur, India. Despite pursuing a major in a non circuital domain, I found myself attracted towards programming right from my freshmen year. At the very beginning, it was C/C++ that helped me gasp the limitless opportunities that lay in front of me in the field. In  my sophomore year, as a co-founder of instinifo.com, which was an academic information dispersal website in the campus, I was heavily exposed to Web Development and in the process, I was able to enhance my skills in HTML, CSS, PHP and JavaScript. It later during an internship at Cybermarine Pvt. Ltd. that I was introduced to Python. And eventually I started learning, practising and exploring Sympy since the last six months. For it being a Computer Algebra System, I found it closely synchronous to my skills and expertise in Mathematics. 

# Platforms

**OS** : Ubuntu 16.04

**Hardware Details** : i5 7700HQ, 6 GB

**Code Editor** : Sublime Text 3

# SymPy and its Favourite Feature

I was introduced to SymPy while scrolling through prospective project to be taken up for GSoC 2018. My inclination towards Mathematics made SymPy a comfortable choice and hence I was ready to take up greater challenges in my projects. 

My favourite feature of SymPy would surely be the integration module of SymPy as it makes use of abstract algebra, a field of which I have limited knowledge but having skimmed through the surface of it, I find myself highly motivated towards learning more about it. And the best way to do the same is by taking up challenging projects. 


# Contributions to sympy

I have been a contributor to Sympy since December 2017. Following are my contributed patches to Sympy:

**Patches**

* **(Merged)** - `imported filldedent in line.py` (https://github.com/sympy/sympy/pull/13709)
* **(Merged)** - `Fix make Line3D.equation like Line2D.equation` (https://github.com/sympy/sympy/pull/13726)
* **(Merged)** - `Heurisch` (https://github.com/sympy/sympy/pull/13758)
* **(Merged)** - `fix Matrix*list`(https://github.com/sympy/sympy/pull/13776)
* **(Merged)** - `addition of floor term for discontinuous integral` (https://github.com/sympy/sympy/pull/13808)
* **(Merged)** - `Attribute inv() added in matexpr.py` (https://github.com/sympy/sympy/pull/13836)
* **(Merged)** - `Derivative doit() fixed` (https://github.com/sympy/sympy/pull/13845)
* **(Merged)** - `b power zoo equals NaN regardless of b` (https://github.com/sympy/sympy/pull/13921)
* **(Merged)** - `return zeta(2*n) and zeta(-n) as expression` (https://github.com/sympy/sympy/pull/14178)
* **(Merged)** - `harmonic when n == 0 is 0` (https://github.com/sympy/sympy/pull/14186)
* **(Merged)** - `Minor changes in combinatorics` (https://github.com/sympy/sympy/pull/14201)
* **(Merged)** - `sign of number ignored` (https://github.com/sympy/sympy/pull/14296)
* **(Merged)** - `real part of M returned if values are real` (https://github.com/sympy/sympy/pull/14331)
* **(Merged)** - `Fixed minor typos in ode module` (https://github.com/sympy/sympy/pull/14534)
* **(Open)** - `Rubi integrator docs` (https://github.com/sympy/sympy/pull/13694)
* **(Open)** - `dot product fixed` (https://github.com/sympy/sympy/pull/13768)
* **(Open)** - `natural order of terms` (https://github.com/sympy/sympy/pull/13973)
* **(Open)** - `latex print with parenthesis` (https://github.com/sympy/sympy/pull/14091)
* **(Open)** - `assert_error_message function added` (https://github.com/sympy/sympy/pull/14161)
* **(Open)** - `values() only defined for type dict` (https://github.com/sympy/sympy/pull/14350)
* **(Open)** - `Fixes dsolve for system of equations` (https://github.com/sympy/sympy/pull/14445)
* **(Closed)** - `Putzer's Algorithm implemented` (https://github.com/sympy/sympy/pull/14338)
* **(Closed)** - `Update doc strings in matrices.py ` (https://github.com/sympy/sympy/pull/13459)
* **(Closed)** - `Changes in RUBI documents` (https://github.com/sympy/sympy/pull/13689)
* **(Closed)** - `collect_const() changed argument` (https://github.com/sympy/sympy/pull/13702)


# Project Idea

## Abstract

The current ODE solver in SymPy was the work started by Aaron Meurer as his GSoC Project in 2009 followed by Manoj Kumar, who added Lie groups method for first-order ODE and series solution of second order homogeneous differential equations as his GSoC Project 2013. The ODE solver supports many basic types of differential equations but has a good number of features that can be added. My project proposes to implement the following two features.

* **Solving Second Order ODE using Lie Groups and Symmetry Methods**

Similar to Manoj Kumar's 2013 project, the Lie Group is used to solve non-classifiable first order ODEs. It can also be used to solve second order ODEs too. The ODE module solves many linear second order differential equations of various classification. By the end of my project, the ODE solver would be able to solve non-classifiable second order differential equations using Lie group and Symmetry method.

* **Solving Linear Systems with Constant Coefficients and Non-constant Forcing Term**

The current Sympy ODE module doesn't support solving non-constant forcing term ODEs. However, by the end of my project, the ODE solver would be able to solve linear systems with a constant coefficient and non-constant forcing term.


## Theory 

**Lie Group Methods for Second Order ODEs**

Lie group method for solving ODEs is that knowledge of a group of transformations (set of algorithms to determine infinitesimals) which makes a given ODE invariant and helps in reducing the problem of finding the solution. 

Considering General Second Order ODE.

<img src="https://latex.codecogs.com/gif.latex?\frac{d^{2}y}{dx^{2}}=\phi&space;(x,y,\frac{dy}{dx})" title="\frac{d^{2}y}{dx^{2}}=\phi (x,y,\frac{dy}{dx})" />                                           `
(1)

The basic result, in this case, is that if we know a one-parameter symmetry group of this equation, then we can reduce the order of the equation by one.

The algorithm to determine the solution using Lie Groups is as follows:        
* A pair of infinitesimals of a one-parameter Symmetry Group leaving Eq.(1) invariant is determined. This is carried out  by solving the PDE 

<img src="https://preview.ibb.co/gTtTsx/pde.jpg" alt="pde">
(2)

where <img src="https://latex.codecogs.com/gif.latex?\xi&space;(y,x,y1),\eta&space;(y,x,y1)" title="\xi (y,x,y1),\eta (y,x,y1)" />  are infinitesimals and <img src="https://latex.codecogs.com/gif.latex?y1&space;=\frac{dy}{dx}" title="y1 =\frac{dy}{dx}" /> .

Integrating these infinitesimals can be carried out by one of the following three methods :
* Determining the differential invariants of order 0 and 1 of the symmetry group
* Determining first integral <img src="https://latex.codecogs.com/gif.latex?\psi&space;(x,y,y1)=\psi&space;_{0}" title="\psi (x,y,y1)=\psi _{0}" /> (from the knowledge of <img src="https://latex.codecogs.com/gif.latex?\xi&space;,\eta" title="\xi ,\eta" /> )
* Determining the canonical coordinates {r,s(r)} of the associated Lie group. 
            
### Ex
Let there be an n-order differential equation involving the single dependent variable u (in our case that n has to be 2):

<img src="https://latex.codecogs.com/gif.latex?\Delta&space;(x,u)=\Delta&space;(x,u,u_{x},....,u_{n})=0," title="\Delta (x,u)=\Delta (x,u,u_{x},....,u_{n})=0," />

Where <img src="https://latex.codecogs.com/gif.latex?u_{n}\equiv&space;\frac{d^{n}u}{dx^{n}}" title="u_{n}\equiv \frac{d^{n}u}{dx^{n}}" />

A solution to this differential equation can be obtained if we have one-parameter symmetry group so that it can reduce the order of the equation by 1. So if we have a 2nd order differential equation then its order, on finding the symmetry group is reduced to one, of which we have a way to find a solution. Coordinates <img src="https://latex.codecogs.com/gif.latex?y&space;=&space;\eta&space;(x,u)&space;,w&space;=&space;\zeta&space;(x,u)" title="y = \eta (x,u) ,w = \zeta (x,u)" /> are chosen such that the group transforms into a group of translations with infinitesimals generator ∂/∂w.We express the derivatives of u with respect to x in terms of y, w and the derivatives of w with respect to y,

<img src="https://latex.codecogs.com/gif.latex?\frac{d^{k}u}{dx^{k}}=\delta&space;_{k}(y,w,\frac{dw}{dy},....,\frac{d^{k}w}{dy^{k}})" title="\frac{d^{k}u}{dx^{k}}=\delta _{k}(y,w,\frac{dw}{dy},....,\frac{d^{k}w}{dy^{k}})" />

For some given function <img src="https://latex.codecogs.com/gif.latex?\delta&space;_{k}" title="\delta _{k}" /> . Substituting these expressions into our Eq, the following equivalent equation is obtained:

<img src="https://latex.codecogs.com/gif.latex?\widehat{\Delta}(y,w^{n})&space;=\widehat{\Delta}&space;(y,w,w_{y},...,w_{n})" title="\widehat{\Delta}(y,w^{n}) =\widehat{\Delta} (y,w,w_{y},...,w_{n})" />               `-(3)

in terms of new coordinates, y and w, the infinitesimal has trivial prolongation `v = ∂/∂w`

The infinitesimal criterion of invariance implies

<img src="https://latex.codecogs.com/gif.latex?v(\overline{\Delta&space;})=\frac{\partial&space;\overline{\Delta&space;}}{\partial&space;w}" title="v(\overline{\Delta })=\frac{\partial \overline{\Delta }}{\partial w}" />

Hence, that there is an equivalent equation

<img src="https://latex.codecogs.com/gif.latex?\widehat{\Delta&space;}(y,\frac{dw}{dy},.....,\frac{d^{n}w}{dy^{n}})=0" title="\widehat{\Delta }(y,\frac{dw}{dy},.....,\frac{d^{n}w}{dy^{n}})=0" />

Which is independent of w,i.e, <img src="https://latex.codecogs.com/gif.latex?\overline{\Delta&space;}(y,w^{n})=0" title="\overline{\Delta }(y,w^{n})=0" /> if and only if <img src="https://latex.codecogs.com/gif.latex?\widehat{\Delta&space;}(y,w^{n})=0" title="\widehat{\Delta }(y,w^{n})=0" /> .Now on setting z =w we have an (n-1) order equation for z,

<img src="https://latex.codecogs.com/gif.latex?\widehat{\Delta&space;}(y,z,...d^{n-1}z/dy^{n-1})=&space;\widehat{\Delta&space;}(y,z^{n-1})=0" title="\widehat{\Delta }(y,z,...d^{n-1}z/dy^{n-1})= \widehat{\Delta }(y,z^{n-1})=0" />                                  -(4)                              

A solution to our original equation is provided by th solutions of (4). If `z = h(y)` is a solution of (4) ,then <img src="https://latex.codecogs.com/gif.latex?w&space;=\int&space;h(y)&plus;c" title="w =\int h(y)+c" />  is a solution of (3). Therefore on replacing **w** and **y** by their expressions in terms of **x** and **u** ,implicitly defines a solution of the original equation.

**Non-Homogeneous (Non-Constant Forcing term) Linear Systems with Constant Coefficients**

`y'' + p(t) y′ + q(t) y = g(t), g(t) ≠ 0` is a non-homogeneous linear systems with constant coefficients. Its solution `y = y_c + Y` is a summation of complimentary and particular solutions. `y_c` is the homogeneous solution of that equation and `Y` is the particular solution.
`y_c = C1*e^(r1*t) + C2*e^(r2*t)`
Particular solution can be found by "Methods of Undetermined Coefficients". Based on function `g(t)` it assumes `Y` to be general function with undetermined coefficients. Then after putting it in differential equation the coefficients can be determined.

## Implementation

* ## Lie Group Methods for Second Order ODEs

As mentioned in the theory the first and most difficult step would be solving the PDE, Eq(2). To find the infinitesimals which would be tougher than solving the differential equation itself. Interestingly, Maple has a set of six robust algorithms, which consists of heuristics or guessing solutions for `η` and `ξ` , so what I would be trying to write is essentially a clone of that in SymPy (the same has been accomplished for 1st order differential equations in GSoC’13 by Manoj Kumar). The six algorithms as described by Maple are

* The first set of the algorithm is going to formulate a linear PDE system for the infinitesimals , <img src="https://latex.codecogs.com/gif.latex?[\xi&space;,\eta&space;]" title="[\xi ,\eta ]" /> ,then triangularize the system using differential algebra techniques. This will return the complete set of point symmetries.Ex: For a 2nd order differential equation like

` y''+(y+3f(x))y'-y3+y2f(x)+y(f'+2f(x)2)=0`

The infinitesimal generated will be

<img src="https://latex.codecogs.com/gif.latex?[\xi&space;=e^{-(\int&space;(-f(x)))dx},\eta&space;=-e^{-(\int&space;(-f(x)))dx}f(x)y)]" title="[\xi =e^{-(\int (-f(x)))dx},\eta =-e^{-(\int (-f(x)))dx}f(x)y)]" />  and <img src="https://latex.codecogs.com/gif.latex?[\xi&space;=\int(&space;e^{\int(-f(x))dx}dx)e^{-(\int&space;(-f(x))dx},\eta&space;=-y(f&space;(x)e^{-(\int&space;(-f(x))dx}(\int&space;e^{\int&space;(-f(x))dx}dx)&plus;1]" title="[\xi =\int( e^{\int(-f(x))dx}dx)e^{-(\int (-f(x))dx},\eta =-y(f (x)e^{-(\int (-f(x))dx}(\int e^{\int (-f(x))dx}dx)+1]" />

* The 2nd set of algorithms, deals with one of <img src="https://latex.codecogs.com/gif.latex?\xi" title="\xi" /> and <img src="https://latex.codecogs.com/gif.latex?\eta" title="\eta" /> , to be zero and the other to be a function of x or y or y1. This will reduce the PDE in **Eq.(2)** to a simpler ODE. 
  
 Ex: Consider a 2nd order nonlinear ODE

<img src="https://latex.codecogs.com/gif.latex?(a^{2}-x^{2})(a^{2}-y^{2})\frac{d^{2}y}{dx^{2}}&plus;(a^{2}-x^{2})y(\frac{dy}{dx})^{2}-x(a^{2}-y^{2})\frac{dy}{dx}=0" title="(a^{2}-x^{2})(a^{2}-y^{2})\frac{d^{2}y}{dx^{2}}+(a^{2}-x^{2})y(\frac{dy}{dx})^{2}-x(a^{2}-y^{2})\frac{dy}{dx}=0" />

The pair of  infinitesimal’s we will get are:

<img src="https://latex.codecogs.com/gif.latex?[\xi&space;=0,n=\sqrt{-a^{2}&plus;y^{2}}(1&plus;ln(y&plus;\sqrt{-a^{2}&plus;y^{2}}))],[\xi&space;=\sqrt{-a^{2}&plus;x^{2}}(1&plus;ln(x&plus;\sqrt{-a^{2}&plus;x^{2}})),n=0]" title="[\xi =0,n=\sqrt{-a^{2}+y^{2}}(1+ln(y+\sqrt{-a^{2}+y^{2}}))],[\xi =\sqrt{-a^{2}+x^{2}}(1+ln(x+\sqrt{-a^{2}+x^{2}})),n=0]" />

* The 3rd and 4th set of algorithms would be dealing with the polynomials in x,y,y1solutions to **Eq.2**
 
Let us take an example given in [2], which is <img src="https://latex.codecogs.com/gif.latex?x^{2}(x&plus;y)\frac{d^{2}y}{dx^{2}}-(x\frac{dy}{dx}-y)^{2}" title="x^{2}(x+y)\frac{d^{2}y}{dx^{2}}-(x\frac{dy}{dx}-y)^{2}" /> . Putting  <img src="https://latex.codecogs.com/gif.latex?\xi" title="\xi" /> =x and <img src="https://latex.codecogs.com/gif.latex?\eta" title="\eta" /> =y we get the solution to the ODE equal to <img src="https://latex.codecogs.com/gif.latex?y=xe^{(-\frac{c1}{x}&plus;c2)}-x" title="y=xe^{(-\frac{c1}{x}+c2)}-x" /> .

* The fifth algorithm looks for rational ansatze in (x,y,y1) solutions to **Eq.(2)** for the infinitesimals,, whose maximum degree can be determined by observing the differential equation.

Let us look into an example provide in [2] i.e. <img src="https://latex.codecogs.com/gif.latex?\frac{d^{2}y}{dx^{2}}=\frac{1}{x&plus;y}(2\frac{dy}{dx}&plus;1)\frac{dy}{dx}" title="\frac{d^{2}y}{dx^{2}}=\frac{1}{x+y}(2\frac{dy}{dx}+1)\frac{dy}{dx}" /> . On using this algo we get <img src="https://latex.codecogs.com/gif.latex?\xi=-\frac{1}{x&plus;y}" title="\xi=-\frac{1}{x+y}" /> and <img src="https://latex.codecogs.com/gif.latex?\eta&space;=0" title="\eta =0" /> (we can get more than one infinitesimal). And using these infinitesimals we get to the solution <img src="https://latex.codecogs.com/gif.latex?y=\frac{-x^{2}&plus;2C1}{2x&plus;2C2}" title="y=\frac{-x^{2}+2C1}{2x+2C2}" /> .

* The sixth algorithm uses a polynomial of degree two constructed from a basis of functions and algebraic objects, together with their derivatives, taken from the given ODE[2]. The symmetry found can be of a dynamic type. And the last algorithm which I’ll be implementing will look for the form <img src="https://latex.codecogs.com/gif.latex?[\xi&space;=&space;F(q1),\eta&space;=G(q2)]" title="[\xi = F(q1),\eta =G(q2)]" /> where q1 and q2 are functions of [x,y,y1].  
        
The problem of finding a solution to the 2nd order ODE once the infinitesimals are found isn’t solved yet. The methods discussed now will be dealing with **integration of the ODE even when the symmetries found are of dynamic type.**

* ## Using differential invariants

Once a pair of infinitesimals for a given 2nd order ODE is found, it is possible to integrate the ODE if one succeeds in using these infinitesimals to find the differential invariants of order 0 and 1 and in solving an intermediate 1st order ODE.What I will be trying to achieve is, first I need to transform the symmetry to evolutionary form, which will result in keeping x as invariant(order = 0).

The algorithm which I will be following will be:

* Put the symmetry in the evolutionary form( <img src="https://latex.codecogs.com/gif.latex?\xi=0,\eta=\phi&space;(x,y,y1)" title="\xi=0,\eta=\phi (x,y,y1)" /> )

* Use u = x as invariant of order 0 and find the invariant of order 1, v = v(x,y,y1)

* Then, I’ll construct the invariant of order 2: dv/du

* The variables need to be changed in terms of u, v, dv/du which will help in obtaining the expected reduction of order

* solve this 1st order ODE, and reintroduce the original variables (x,y,y1), obtaining another 1st order ODE, which can be integrated straightforwardly since it has the same symmetry of the original 2nd order ODE.

All the occurrences of y1 need to be changed in the infinitesimal in the last step when the symmetry is of dynamic type.
            
### Example
        
Consider the 2nd order equation
<img src="https://latex.codecogs.com/gif.latex?x^{2}y_{xx}&plus;xy_{xx}^{2}=yy_{x}" title="x^{2}y_{xx}+xy_{xx}^{2}=yy_{x}" />

The given equation is invariant under the scaling group <img src="https://latex.codecogs.com/gif.latex?(x,y)\to&space;(\lambda&space;x,\lambda&space;y)" title="(x,y)\to (\lambda x,\lambda y)" /> .

On integrating the above equation using the method of differential invariants, we get
<img src="https://latex.codecogs.com/gif.latex?u=\frac{y}{x}&space;,&space;w=y_{x}&space;,&space;\frac{dw}{du}=\frac{x^{2}y_{xx}}{xy_{x}-y}" title="u=\frac{y}{x} , w=y_{x} , \frac{dw}{du}=\frac{x^{2}y_{xx}}{xy_{x}-y}" />

The new equation involving w and u is

<img src="https://latex.codecogs.com/gif.latex?(w-u)\frac{dw}{du}&plus;w^{2}=uw" title="(w-u)\frac{dw}{du}+w^{2}=uw" />

The new equation has two families of solutions; either `w=y or dw/du = -w`. On integrating `dw/du = -w`, we get <img src="https://latex.codecogs.com/gif.latex?w=ce^{-u}" title="w=ce^{-u}" /> ,c being a constant. On changing back to the original variables we get two homogeneous first order equations

<img src="https://latex.codecogs.com/gif.latex?\frac{dy}{dx}=\frac{y}{x}&space;,&space;\frac{dy}{dx}=ce^{-\frac{y}{x}}" title="\frac{dy}{dx}=\frac{y}{x} , \frac{dy}{dx}=ce^{-\frac{y}{x}}" />

The first has solution <img src="https://latex.codecogs.com/gif.latex?y=kx" title="y=kx" /> ; the second has implicit solutions

<img src="https://latex.codecogs.com/gif.latex?\int&space;\frac{du}{ce^{-u}-u}=log&space;x&plus;k," title="\int \frac{du}{ce^{-u}-u}=log x+k," />

where u=y/x

* ## Using First Integrals

There is one more way to integrate a 2nd order ODE,i.e., to use the pair of infinitesimals to build 2 first integrals from which a closed solution can be obtained.Using this method we need only 1 pair of infinitesimal by looking for 1st integrals.

The algorithm which I’ll be sticking with is similar to the one used in the previous method:

* Put symmetry in evolutionary form.
There will be a first integral <img src="https://latex.codecogs.com/gif.latex?\phi(x,y,y1)" title="\phi(x,y,y1)" /> which will satisfy

<img src="https://latex.codecogs.com/gif.latex?A(\phi)" title="A(\phi)=0" /> and <img src="https://latex.codecogs.com/gif.latex?X(\phi)=0" title="X(\phi)=0" />

Where <img src="https://latex.codecogs.com/gif.latex?A:=f\rightarrow&space;\frac{\partial&space;f}{\partial&space;x}&plus;y1\frac{\partial&space;f}{\partial&space;y}&plus;\phi(x,y,y1\frac{\partial&space;f}{\partial&space;y1})" title="A:=f\rightarrow \frac{\partial f}{\partial x}+y1\frac{\partial f}{\partial y}+\phi(x,y,y1\frac{\partial f}{\partial y1})" /> and

<img src="https://latex.codecogs.com/gif.latex?X:=f\rightarrow&space;\xi&space;(x,y,y1)\frac{\partial&space;f}{\partial&space;x}&plus;\eta&space;(x,y,y1)\frac{\partial&space;f}{\partial&space;y})&plus;\eta&space;_{1}(x,y,y1)\frac{\partial}{\partial&space;y_{1}}" title="X:=f\rightarrow \xi (x,y,y1)\frac{\partial f}{\partial x}+\eta (x,y,y1)\frac{\partial f}{\partial y})+\eta _{1}(x,y,y1)\frac{\partial}{\partial y_{1}}" />

* Then solve X( <img src="https://latex.codecogs.com/gif.latex?\phi" title="\phi" /> )=0 to obtain invariants of order 0 and 1 : c0(q) and c1(q) where q =f(x,y,y1).

Because of the evolutionary form c0=x, X( <img src="https://latex.codecogs.com/gif.latex?\phi" title="\phi" /> ) is reduced to a single 1st order ODE.

* The variables in A( <img src="https://latex.codecogs.com/gif.latex?\phi" title="\phi" /> ) needs to be changed from (x,y,y1) to (c0,y,c1). Doing this results in

<img src="https://latex.codecogs.com/gif.latex?(\frac{\partial}{\partial&space;c_{0}}&plus;A(c_{1})\frac{\partial}{\partial&space;c_{1}})\phi(c_{0},c_{1})=0" title="(\frac{\partial}{\partial c_{0}}+A(c_{1})\frac{\partial}{\partial c_{1}})\phi(c_{0},c_{1})=0" /> , a PDE in 2 variables. This can be solved to obtain <img src="https://latex.codecogs.com/gif.latex?\phi(c_{0},c_{1})" title="\phi(c_{0},c_{1})" /> .

* Change the variables back to the original variables <img src="https://latex.codecogs.com/gif.latex?\phi(x,y,y1)" title="\phi(x,y,y1)" /> .This is a 1st order ODE which can be integrated easily.


### Example
Let the ODE be:

<img src="https://latex.codecogs.com/gif.latex?x^{4}\frac{d^{2}y}{dx^{2}}&plus;(x\frac{dy}{dx}-y)^{3}=0" title="x^{4}\frac{d^{2}y}{dx^{2}}+(x\frac{dy}{dx}-y)^{3}=0" />
                
This has point symmetries. The infinitesimals found are
                
<img src="https://latex.codecogs.com/gif.latex?\xi=0,\eta=x&space;and&space;\xi=x,\eta=y" title="\xi=0,\eta=x and \xi=x,\eta=y" />
                
On integrating it the solution we find is:

<img src="https://latex.codecogs.com/gif.latex?y(-arctan(\frac{1}{\sqrt{-1&plus;x^{2}c_{1}}})&plus;C_{2})x" title="y(-arctan(\frac{1}{\sqrt{-1+x^{2}c_{1}}})+C_{2})x" />

            
* ## Using Canonical coordinates

As discussed in the theory, a pair of infinitesimals is used to reduce the order of a 2nd order ODE by introducing the canonical variables.But the use of this method is overshadowed in case of dynamical symmetries by the methods discussed previously.


## Non-Homogeneous (Non-Constant Forcing Term) Linear Systems with Constant Coefficients

My main focus will be on fixing [issue](https://github.com/sympy/sympy/issues/9244) or improving solvers ODE module for non-homogeneous ODEs. A new routine `ode_nth_linear_undetermined_coefficients` will be made to solve ODEs having non-constant forcing term.

The Method of Undetermined Coefficients uses the basic idea, that many of the most commonly encountered functions have derivatives that vary little from their parent functions: exponential, polynomials, sine and cosine. Following 6 rules will be the basis of what will be implemented.

**The 6 Rules of the Method of Undetermined Coefficients**:

1. If an exponential function appears in g(t), the starting choice for Y(t) is an exponential function of the same exponent.

2. If a polynomial appears in g(t), the starting choice for Y(t) is a generic polynomial of the same degree.

3. If either cosine or sine appears in g(t), the starting choice for Y(t) needs to contain both cosine and sine of the same frequency.

4. If g(t) is a sum of several functions, g(t) = g1(t) + g2(t) + … + gn(t), separate it into n parts and solve them individually.

5. If g(t) is a product of basic functions, the starting choice for Y(t) is chosen based on:

i. Y(t) is a product of the corresponding choices of all the parts of g(t).

ii. There are as many coefficients as the number of distinct terms in Y(t).

iii. Each distinct term must have its own coefficient, not shared with any other term.

6. Before finalizing the choice of Y(t), compare it against y_c(t). If there is
any shared term between the two, the present choice of Y(t) needs to be
multiplied by t. Repeat until there is no shared term. 


Example:

`y'' - 8y' + 12y = t^2*e^2t* - 7tsin(2t) + 4`

the first 3 rules will not be applied. Superposition (Sum of several terms) of results will be handled separately. The final solution is thus the summation of all the particular solution of each separate equations.

`y_c = C1 e^2t + C2 e^6t`

Particular solution
`Y = (At^3 + Bt^2 + Ct)e^6t + (Dt + E) cos(2t) + (Ft + G)sin(2t) + H`

## Prototype
```
>>> from sympy import *
>>> x = symbols('x')
>>> f = symbols('f ', cls=Function)
# Non homogeneous differential equation solution
>>> dsolve(Derivative(f(x),x,x)+25*f(x)-4t**3*sin(5*t)+2*exp(3*t)*cos(5*t))
Output : f(x) = (A*t**4 + B*t**3 + C*t**2 + D*t)*cos(5*t) + (E*t**4 + F*t**3 + G*t**2 + H*t)*sin(5*t)

>>>dsolve(x**4*Derivative(f(x),x,x)+(x*Derivative(f(x),x)-f(x))**3, hint='lie_group')
Output : f(x) = (-atan(1/sqrt(-1+x**2*C1))+C2)*x
>>>infinitesimals_second(x**4*Derivative(f(x),x,x)+(x*Derivative(f(x),x)-f(x))**3)
Output : {[0,x], [x,y]}

>>> dsolve(((x+y)*x**2)*Derivative(f(x),x,x)-(x*Derivative(f(x),x)-y)**2, hint='lie_group')
Output : f(x)  = x*e**((-c1/x)+c2)-x
>>>infinitesimals_second(Derivative(f(x),x,x)*((x+y)*x**2)-(x*Derivative(f(x),x)-y)**2)
Output : {[x,y], [-x,x], [x**2,x*y]}

```


# Timeline

**Community bonding period (April 23 - May 14)**

**Goal** : Community bonding
  
* The principal focus in this period would be to study in detail, the implementation of the Lie group method to solve 2nd order ODE and seek guidance from my mentor, because I feel that would be the most challenging part of the project.
 
* I would also focus on, the implementation of "Methods of Undetermined Coefficients" to find the particular solution of differential equations.

* I would also start coding during this period itself so that I get a head-start.

**Week 1 - Week 3 (May 14 - June 4)** -
 
**Goal**: Implement Methods of Undetermined Coefficients for non-constant forcing term ODEs. 

* Code all the algorithms to find particular solution of differential equation according to the stated rules.

* The whole implementation will correspond to one pull request.

**Week 4 (June 4 - June 11)**

**Goal**: Start implementing Lie group method to solve 2nd order ODEs

* Coding Maple's 1st algorithm 

* This algorithm would correspond to a pull request.
  
**First Evaluation**

**Week 5 - Week 8 (June 11 - July 2)**

**Goal**: Completing code of all the algorithms for finding infinitesimals

* code Maple's remaining algorithm for finding infinitesimals

* Completing function `infinitesimal_order2`(return list pairs of infinitesimals)

* Each algorithm would correspond to a pull request.

* Fix bugs if any

**Week 9 - Week 11 (July 2 -  July 30)** - 

**Goals** - Implementing integration techniques 

**Second Evaluation**

* Coding all three integration techniques

* Finish coding of hint `lie_group`

* Each technique would correspond to a pull request.

**Week 12 (July 30 - August 6)** - 

**Goals** - Finish coding of Lie group method

* Writing tests

* Documenting the code

* Fixing bugs if any

**Week 13 (August 6 - August 13)**

**Goals** - Final Evaluation

* Write improved tests, documentation and fix bugs that may arise


## Future Work

Routine `ode_nth_linear_undetermined_coefficients` could be easily extended to add more functions determining particular solution. (Like; if `1/x` appears in forcing term then the solution should use `log`)

A new routine `ode_nth_linear_variation_of_parameter` could be implemented the same way the routine `ode_nth_linear_undetermined_coefficients` is implemented.

The hint `lie-group` would be well structured and easily extendable if anyone wants to add any support. In future, I would like to work more in ODE solvers module and will help in improving it. 

## Notes

I will start working on Method of undetermined coefficients before 'community bonding' period so that I will get more time for Lie group method.
I would be able to devote 40 - 50 hours per week during the project since I have no other work kept aside for the summer. My next semester would begin on July 17, but for the first month, I would still be able to devote around 40 hours, since there will be no tests/exams going on at that time.


## References

1. ["Second Order Linear Nonhomogeneous Differential Equations Method of Undetermined Coefficients" by Zachary S Tseng`](http://www.math.psu.edu/tseng/class/Math251/Notes-2nd%20order%20ODE%20pt2.pdf)

2. "Computer Algebra Solving of First Order ODEs Using Symmetry Methods" by E.S. Cheb-Terrab, L.G.S. Duarte and L.A.C.P. da Mota.

3. "Computer Algebra Solving of Second Order ODEs Using Symmetry Methods" by E.S. Cheb-Terrab, L.G.S. Duarte, L.A.C.P. da Mota

4. P.J. Olver,Applications of Lie Groups to Differential Equations, Springer-Verlag

5. G.W. Bluman and S. Kumei,Symmetries and Differential Equations, Applied Mathematical Sciences 81, Springer-Verlag, (1989)

6. Lie Groups and Differential Equations,Gilmore_LG

7. GSoC 2013 Application Manoj Kumar: Improved ODE Solver

8. [http://en.wikipedia.org/wiki/Lie_group](http://en.wikipedia.org/wiki/Lie_group)