**Note: This is an incomplete application and would be updated soon**

# Index
***

* ### [Personal Background](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#personal-background)
  * [Details](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#details)
  * [About Me](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#about-me)
  * [Platform Details](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#platform-details)
  * [Contributions & Issues Raised](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#contributions--issues-raised)


* ### [Project Overview](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#project-overview-1)
  * [Problem & Motivation](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#problem--motivation)
  * [Discussions](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#discussions)
  * [How do I fit in?](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#how-do-i-fit-in)


* ### [Implementation](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#implementation-1)
  * [Approach](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#approach)
  * Theory for higher dimensional vector calculus
  * Line Integration
  * Surface Integration
  * Stokes Theorem
  * [Line Integration in 3-D](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#line-integration)
    * [Theory](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#theory)
    * [Functional Implementation](https://github.com/sympy/sympy/wiki/GSoC-2017-Application-Mohit-Chandra:-Implementation-of-vector-integration#functional-implementation)
  * Surface Integration in 3-D

***
# Personal Background

***
## Details

**Name**: Mohit Chandra

**Age**: 20

**University**: [International Institute of Information Technology, Hyderabad (IIIT-Hyderabad)](https://www.iiit.ac.in/)

**E-Mail**: mohit.chandra@research.iiit.ac.in

**Github**: [mohit3011](https://github.com/mohit3011)

**IRC**: mohit3011

**Time-Zone**: IST (UTC +5:30)


## About Me

Hi, I am Mohit Chandra. I am currently in my second year and pursuing (B.Tech + M.S) in Computer Science and Engineering from International Institute of Information Technology, Hyderabad. I was interested in programming from a small age and was first introduced with Java in 8th standard. From then I have learned C, C++ and python, but python is what I prefer the most when it comes to coding or programming.

I have been working in python for almost 1 and a half year now and in the time being I have explored many libraries and worked on many projects. I had the opportunity to create:
1.  A tetris Game (using pygame)
2.  A blogging website like “Quora” (using Django web framework)
3.  Another quizing webapp (using web2py)
4.  Web-scrapper (using beautiful soup library) 

My journey till now in my university has been really wonderful, I have learned variety of things from designing OS system calls to creating Open-GL games and this has really opened a new dimension in CS for me.

I like coding in python because of it’s sheer power and usability. I am also familiar with git version control and have been using it for quite a sometime now. I have a great interest in learning new things and nowadays I'm learning MATLAB for Machine Learning purposes.


## Platform Details

**Operating System**: MacOS X (El Capitan)

**Text-Editor**: Sublime Text 3 (because it improves my productivity)

**Hardware**: Intel Core i5 / 8 GB RAM

## Contributions & Issues Raised

** To be Updated Soon**

***

# Project Overview
***

## Problem & Motivation
Vector Calculus plays an essential role when it comes to its implementation in various fields of mathematics & physics. Currently, Sympy lacks a well-structured support of a module related to vector calculus and I think that a module related to vector calculus is an essential need for a CAS.

Vector calculus is a very fundamental tool for analyzing vector fields and there lies its major applications electrical physics. In my proposal for vector calculus I will focus of (differential k-form) n-dimensional vector calculus and would work on:

1. **Implementation of Line Integrals (In n-dimensional differential k-form)**.
2. **Work on implementation of Stokes Theorem**.
3. **Implementation of Surface Integrals (In n-dimensional differential k-form)**.
4. **Application of Line and surface integration in 3-D(if time permits)**.

In addition to the above ideas, I would work 3-Dimensional specific application of Line integrals and surface integrals due to their immense application in general physics.

My motivation for choosing this project was that as an undergraduate student of engineering (or even as a science student) I feel there is a need for a module which would handle vector calculus due to its immense applications in physics and mathematics. A successful implementation would mean Sympy would provide its user the capability to handle problems related to vector fields which mostly require vector calculus. Another reason fo choosing this project was the fact that I really like vector mathematics due to its awesome applications and the ideas behind it.

## Discussions

** To be updated soon **

## How do I fit in?

I have been contributing in Sympy from last three months and the journey has been great, I have learned a lot from working in different modules and also discovered many mathematical ideas behind some modules. I have taken basic "Vector Mathematics" course at my university and with the help of people at Sympy (who recommended some research papers and books to me) I have read about the theorems, concepts and the ideas behind vector calculus with its applications.

I was recommended the following reading material by Alan Brombosky:
1. [Book on vector calculus](http://www.ime.unicamp.br/~marcio/ps2009/spivak)
2. [Research Paper](https://arxiv.org/abs/math/9807024)

In addition to this, I also followed the book "Vector Calculus" by Susan Jane Colley for a better understanding of concepts. I am also quite comfortable with python and have worked on many projects with coding language as python with different libraries.

***

# Implementation
***

## Approach

My approach for the implementation of the proposal would be based on Agile Model of Development. I have roughly divided my work into 4 subparts.
The four submodules/subparts are:
1. Line integrals.
2. Surface integrals
3. Stokes and Gauss Theorem related module.
4. Module on 3-D application of Line and Surface integration (if time permits)

Each submodule would be developed using the evolutionary model with unit testing.

## Theory for Higher Dimension Vector Calculus


## Line integration

### Theory

In this submodule, I would be implementing line integration. I plan to further subdivide line integration into two parts:
* Scalar Line Integration.
* Vector Line Integration.
  
I have done this because of the different field inputs as well as different orientation properties of the both integrations. 
```
For Example:   1.f(x,y,z) = 3*R.x - R.y + R.z [Case of Scalar line integration]
               2.f(x,y,z) = 3*R.x*R.i - R.y*R.j + R.z*R.k [Case of Vector line integration]
 
where R = CoordSysCartesian('R') (according to sympy conventions)
```
Also due to different orientation properties shown by the above two integrals, it is best to keep them separate.

### Functional Implementation

I aim to apply this submodule in **vector/functions.py** as a functions.

```
def Line_integral(field , param_coor , params , bound_up , bound_low , str_type):
```
Here, **field**: The field (which can be scalar or vector) , **params**: Parametric symbol ,  **param_coor**: Parametric Coordinates in terms of "params" (tuple of 3) , **bound_up**: Upper bound of "params" , **bound_low**: Lower bound of "params" , **str_type**: String which defines the type (i.e either 'scalar' or 'vector').

**pseudocode**
```
if field is not valid:
  raise error
else:
  if str_type=='scalar':
    evaluate scalar line integral
  else:
    evaluate vector line integral
```

**working**

```
>>>R = CoordSysCartesian('R')
>>>Line_integral(3*R.x - R.y + R.z,(sin(t),cos(t),0),0,pi,'scalar')
6
```



 