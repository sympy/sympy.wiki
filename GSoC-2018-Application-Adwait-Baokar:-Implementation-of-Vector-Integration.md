# About Me
## General Details
**Name:** Adwait Baokar <br>

**University:** Medicaps University, Indore, India <br>

**Program:** Bachelor of Engineering in Information Technology <br>

**Email-ID:** adwaitbaokar18@gmail.com <br>

**GitHub Username:** abaokar-07 <br>

**Time zone:** IST(UTC +5:30) <br>

## Personal Information

I am Adwait Baokar, currently pursuing Bachelor of Engineering in Information Technology from Medicaps University, Indore, India. I used to like maths when I was in high school. As science got split in physics, chemistry and maths, I started to develop more liking towards maths. To me, the most intriguing stream of maths is calculus. We have alternate approaches to every problem most of the time and each one has its own pros and cons. So we have multiple options to approach any problem.

# Programming Background

## Experience

When I entered in my second year, Python had became one of the hot favorite language for everyone. In almost every field, Python was introduced. It is the most used language for data science, machine learning and also artificial intelligence(R being the second priority after Python for a large number of users). So I decided to get myself acquainted with it and I took a course for the same on Udemy. Its easy syntax and less complex code always stimulates me to use this language over and over again. I know how to use libraries such as PyGame, tkinter, cx_freeze, etc. I have also made a small game where we have to dodge the obstacles by our car.<br>

Last semester, I had to give a presentation on any programming language and I chose to give on Python as I was quite accustomed with the usage of Python. I made a small version of personal assistant that we use today in our computers and mobile phones. In this, I used multiple libraries such as speech_recognition(for speech to text), bs4(BeautifulSoup for web scraping), webbrowser(for handling actions of web browser), etc. I am also familiar with some of the web development languages such as HTML, CSS and VBScript which I learnt in high school under the subject web technology. Also, I am proficient with a couple of basic languages such as C and C++.<br>

## Coding Platform

I currently code in windows 10, with spyder as my primarily used IDE. I also use Atom for changes related to issues and sometimes I also use Python IDLE. Since Ubuntu and Linux are used majorly, I can switch to it if the mentor suggests. I've started using git software only 3 months ago but I am quite comfortable with it now.

# Contributions to Sympy

## Communication with SymPy

My first encounter with SymPy happened while I was searching for the organizations selected for GSoC in the past few years. SymPy can solve problems that can be complex even up to a great extent saving the users from the gruesome mathematics behind problems. As I was working around with SymPy, trying to get myself familiar with the library, I tried some problems of integration at first. SymPy solved almost all integrals which I intended to calculate, same was the case with derivatives. I like this feature and from here onward, I started digging more deep into SymPy. 
```
>>> expr = 20/(x**2*(2/x-1)*(2-1/x)*(2+1/x))
>>> integrate(expr, (x, 3, 4))
  8*log(2)   5*log(5/2)   2*log(7/2)
- -------- - ---------- + ---------- + log(9/2)
     3           3            3
>>> expr = sec(x)**2*(cot(x)**2 + sin(x)**2)
>>> diff(expr, x)
//       2       \                         \    2        /   2         2   \
\\- 2*cot (x) - 2/*cot(x) + 2*sin(x)*cos(x)/*sec (x) + 2*\sin (x) + cot (x)/*t

         2
an(x)*sec (x)
```
Earlier, I used to solve the issues of SymPy just to kill my time. As I kept using this library to get habitual with the code base, it became my hobby to solve issues. Now I spend most of my time to solve issues which are posted on the issue tracker of SymPy and I wish to continue it after GSoC too.

## Patch Requirement

I have been contributing to SymPy from February this year, here are some of the patches submitted:<br>

### Pull Requests:
* **Merged:**  [#14070](https://github.com/sympy/sympy/pull/14070) - fixed the issue with `logcomgine`
* **Merged:**  [#14134](https://github.com/sympy/sympy/pull/14134) - removed the automatic expansion of `log`
* **Merged:**  [#14286](https://github.com/sympy/sympy/pull/14286) - added method `quantity_simplify` for class `Quantity`
* **Merged:**  [#14358](https://github.com/sympy/sympy/pull/14358) - added method `_eval_rewrite_as_sqrt` for `exp()`
* **Open:**  [#14373](https://github.com/sympy/sympy/pull/14373) - added AttributeError for boolean arguments for `simplify` and `solve`
* **Open:**  [#14497](https://github.com/sympy/sympy/pull/14497) - handling of different bases of `log()` symbolically
* **Merged:**  [#14451](https://github.com/sympy/sympy/pull/14451) - implemented method `__trunc__` for expressions
* **Merged:**  [#14512](https://github.com/sympy/sympy/pull/14512) - changed the error message present in `Integer` type
* **Open:**  [#14546](https://github.com/sympy/sympy/pull/14546) - added property `is_number` for class `Integral()`

# Project

## Outline
I would like to work on the implementation of the vector integration which is listed on the [ideas page](https://github.com/sympy/sympy/wiki/GSoC-2018-Ideas#implementation-of-vector-integration). Vector Integration has a wide variety of applications in the field of physics, mathematics and engineering also. Current sympy.vector package supports basic integration of vectors, just like we integrate expressions, for example:
```
>>> N = CoordSys3D('N')
>>> v = x*N.i + tan(x)*N.j - x**2*N.k
>>> str(Integral(v, k).doit())
'k**2/2*N.i + (-log(cos(k)))*N.j + (-k**3/3)*N.k'
```
The motto of this proposal is to extend the present functionality of vector integration, to vector integration over lines, surfaces and volumes. In year 2013, Prasoon Shukla worked on the topic vector calculus. In his [PR](https://github.com/sympy/sympy/pull/2208), we can clearly see that some work on integral calculus has been done, but not completed. I would propose to start the work from basic and also implement some of the theorems in the vector integration.

## Motivation

As I mentioned above, vector integration is widely used in the fields of physics and engineering, especially for electromagnetic fields, gravitational fields and fluid flow. Following are some of the applications of all 3 types of integrals:
* Line Integrals : 
  1. Mass of a thin wire
  2. Work done in moving an object over a smooth curve(in 2 dimensions, green's theorem can also be used)
  3. Area as a line integral using greens theorem

* Surface Integrals : 
  1. Flow of fluid through a surface
  2. Flux calculation

* Volume Integrals : 
  1. Calculation of flux densities

**Note:**  There are some theorems which give the relation between these integrals, such as : 
1. Green's theorem - line integral around a closed curve and surface integral bounded by curve
2. Stokes theorem - integral of curl of vector field over some surface and line integral of vector field
3. Divergence theorem - integral over a closed surface to volume integral

As we all know, that the base of all above matter is integrals. The mathematics involved behind these integrals can be difficult to handle with. The physical nature of these subjects is also somewhat left behind and we get totally mathematical about it. <br>

CAS can come handy in such case of complication. SymPy has a well built and tested module of integrals which can perform double and triple integrals also, which can be helpful in achieving the objectives of this project. We don't have to worry about the length and complexity of calculations as algorithms written will do their work. Therefore, in my perception, this project should be supported by CAS.

## Brief Overview
In the current sympy.vector package, there is a minute thing that is missing, and that is a check for if a scalar function is harmonic or not. Any real function (say u(x, y)) with continuous second partial derivatives, which is present in a system of coordinates and satisfies Laplace's equation : <br><br>
![laplace's equation](http://mathworld.wolfram.com/images/equations/HarmonicFunction/NumberedEquation1.gif)

is called a harmonic function. A scalar harmonic function is also called a scalar potential. The reason why I want to add this check is because harmonic functions are an important feature to solve problems involving steady state temperatures, two-dimensional electrostatics, and ideal fluid flow. Implementing this will be an easy to do task.
Pseudo Code for this is as follows: 
```py
is_harmonic(self):
    if laplacian(self) is S.Zero:
        return True
    else:
        return False
```

I will start by implementing parametric equations in 3-D (it is the most general form). We can also implement it for 2-D. We have to add a method to define a parametric equation in one and two variables for 3-D. For example, we can have a class for it which will contain both the types of equations.
```py
>>> p = parametric_equation(1, (t**2, t, sin(t)), (t, 0, 1))
>>> p
(t**2, t, sin(t), (t, 0, 1))
# It will generate a parametric equation in one variable with x=t**2, y=t and z=sin(t) from t=0 to t=1
```

We will be needing a base class for all the 3 types of vector integral which will be a holder for all methods common to the vector integrals. This class can be called as `VectorIntegral`. We can think of methods like:
* `eval:` Return the answer of the integral. Return `self` if cannot evaluate it.
* `greens_theorem:` Apply green's theorem to integrals. Generate error if called on surface and volume integrals. Only for 2-D
* `divergence_theorem:` Apply divergence theorem to integrals. Generate error if called on surface and line integrals. Call `greens_theorem` if vector is of 2-D
* `stokes_theorem:` Apply stokes theorem to integrals. Generate error if called on surface and volume integrals. Call `greens_theorem` if vector is of 2-D

### Line Integrals
A line integral is an integral where the function to be integrated is evaluated along a curve. The function to be integrated may be a scalar field or a vector field. The value of the line integral is the sum of values of the field at all points on the curve, weighted by some scalar function on the curve (commonly arc length or, for a vector field, the scalar product of the vector field with a differential vector in the curve). Many simple formulae in physics (for example, W = F · s) have natural continuous analogs in terms of line integrals. The line integral finds the work done on an object moving through an atomic or gravitational field, for example.
For a scalar field f(r), line integral over a curve C is given as: 

![line integral1](https://wikimedia.org/api/rest_v1/media/math/render/svg/15ffde55b932fb27c67230542301c46759fc438b)

Similarly, for a vector field F(r), line integral over a curve C is given as:

![line integral2](https://wikimedia.org/api/rest_v1/media/math/render/svg/60dfca576518d80a3559c78a9fbf6bfc2b7eecb3)

I would like to migrate the line integral function that is present in the integrals module, to the vector module because in my opinion, it belongs to the vector module. Moreover, everything will be added in the vector module so this function should also be added to `vector.py`
Line integral for a scalar field can be calculated as follows:
```py
# The user will input the scalar function
scalar_func = f(x, y, z)
# We have the parametric_equation for the curve, so we can
# extract the x, y and z component from the equation by "args"
# let them be x1, y1 and z1 in terms of parameter(say t)
func = f(x1, y1, z1) #in terms of t
dR = sqrt(diff(x1, t)**2 + diff(y1, t)**2 + diff(z1, t)**2)
answer = integrate(func*dR, (t, lower_limit, upper_limit))
```

Line integral of a vector field can be calculated as follows:
```py
# The user will input the vector field
vector_field = u(x, y, z)*i + v(x, y, z)*j + w(x, y, z)*k
# We have the parametric_equation for the curve
# so we can extract the x, y and z component from the equation by "args"
# let them be x1, y1 and z1 in terms of parameter(say t)
dR = diff(x1, t)*i + diff(y1, t)*j + diff(z1, t)*k
asnwer = vector_field.dot(dR)
```

Now, we will have the 2 methods for this class, namely green's theorem and stokes theorem which will convert the given line integral to surface integral.

### Surface Integrals
In mathematics, a surface integral is a generalization of multiple integrals to integration over surfaces. It can be thought of as the double integral analog of the line integral. Given a surface, one may integrate over its scalar fields (that is, functions which return scalars as values), and vector fields (that is, functions which return vectors as values). Surface integrals have applications in physics, particularly with the theories of classical electromagnetism.
For a scalar function f over a surface parameterized by u and v, the surface integral is given by:

![surface integral1](http://mathworld.wolfram.com/images/equations/SurfaceIntegral/Inline9.gif)

where T_u and T_v are tangent vectors and '(T_u)x(T_v)' is the cross product.

Similarly, For a vector function over a surface which is parameterized using u and v, the surface integral is given by: 

![surface integral2](http://mathworld.wolfram.com/images/equations/SurfaceIntegral/NumberedEquation2.gif)

A separate class needs to be created which will be a container for all types of surface integrals. And a theorem in form of a method needs to be defined (divergence theorem), which will convert the given surface integral to volume integral. Surface integral for scalar field can be calculated as follows: 
```py
# The user will input scalar function, let it be scalar_func
scalar_func = f(x, y, z)
# We need to find a function in terms of u and v. We have the parametric equation
# so we will find the x, y and z component(let these be x1, y1 and z1) respectively
func = f(x1, y1, z1)
# Since have the parametric equation in 2 parameters(say u and v), by effectively using args
# we can separate the x, y and z components of equation.
# Again, by using args, we will find 2 vectors, i.e, vector_u and vector_v
# which will be having their x, y and z components(in terms of u and v respectively)
# corresponding to the x, y and z components of parametric equations respectively.
# For example, if we have the parametric equation 
# as (2, ((2*u + v), (u - 2*v) , (u + 3*v)), (u, 0, 1), (v, 0, 1)), then
vector_u = 2*i + j + k
vector_v = i - 2*j + 3*k
vec = vector_u.cross(vector_v)
mag = vec.magnitude()
answer = integrate(func*mag, (u, lower_u, upper_u), (v, lower_v, upper_v))
```

Now to calculate surface integral for vector field, a pseudo code is given as follows:
```py
# The user will input vector field, let it be vector_field
vector_field = u(x, y, z)*i + v(x, y, z)*j + w(x, y, z)*k
# We need to find a vector in terms of u and v. We have the parametric equation
# so we will find the x, y and z component(let these be x1, y1 and z1) respectively
vec = u(x1, y1, z1)*i + v(x1, y1, z1)*j + w(x1, y1, z1)*k
# As have the parametric equation in 2 parameters(say u and v), by effectively using args
# we can separate the x, y and z components of equation.
# Again, by using args, we will find 2 vectors, i.e, vector_u and vector_v
# which will be having their x, y and z components(in terms of u and v respectively)
# corresponding to the x, y and z components of parametric equations respectively.
# For example, if we have the parametric equation 
# as (2, ((u + 2*v), (u + v) , (7*u - 3*v)), (u, 0, 1), (v, 0, 1)), then
vector_u = i + j + 7*k
vector_v = 2*i + j - 3*k
vec1 = vector_u.cross(vector_v)
answer = integrate(vectoe_field.dot(vec1), (u, lower_u, upper_u), (v, lower_v, upper_v))
```

For surface integrals, we will have the one method, namely divergence theorem which will convert the given surface integral to volume integral.

### Volume Integral
In mathematics particularly in multivariable calculus, a volume integral refers to an integral over a 3-dimensional domain, that is, it is a special case of multiple integrals. Volume integrals are especially important in physics for many applications, for example, to calculate flux densities. The volume integral can be calculated as follows:

![volume integral](https://wikimedia.org/api/rest_v1/media/math/render/svg/216fa862de767818d4e5ace2438013c7c4d00c87)

Here, if f(x, y, z) is a scalar function, then it will be volume integral of a scalar field. And if instead of f(x, y, z), we have u(x, y, z).i + v(x, y, z).j + w(x, y, z).k, then it will be volume integral of a vector field. Here also, we will be required to create a separate class which will hold all the common methods.
Also, there is compulsion or we can say, there is no need of parametric equation as volume integral is just a modified form of triple integral.

Pseudo Code to find volume integral of scalar field over a volume with given limits:
```py
# We will have the user to input a scalar function
scalar_func = f(x, y, z)
answer = integrate(f(x, y, z), (x, lower_x, upper_x), (y, lower_y, upper_y), (z, lower_z, upper_z))
```

Pseudo Code to find volume integral of a vector field over a volume with given limits:
```py
# We will have vector field as an input
vec_field = u(x, y, z)*i + v(x, y, z)*j + w(x, y, z)*k
answer = integrate(vec_field, (x, lower_x, upper_x), (y, lower_y, upper_y), (z, lower_z, upper_z))
# In this case, the answer will be a vector
```
Here, we have to define the u(x, y, z), v(x, y, z) and w(x, y, z) as we do conventionally instead of `CoordSys3D.x`, `CoordSys3D.y` and `CoordSys3D.z`. Because it is a special case of triple integral, so only defining a `CoordSys3D` will be enough. We dont have to apply any operations related to vectors, we just have to carry out basic triple integral.

There is one thing I would like to fix. Although it is not related to integrals, but since I am working with the module vector, I want to fix this in the duration of the project. 
Someone on the chat rooms posted this error, here goes:
```py
In [4]: a = Vector([1, 2, 3])

In [5]: b = Matrix([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

In [6]: b*a
---------------------------------------------------------------------------
RecursionError                            Traceback (most recent call last)
<ipython-input-6-cd2303d122c0> in <module>()
----> 1 b*a

E:\Git clone\sympy\sympy\core\decorators.py in binary_op_wrapper(self, other)
    129                         pass
    130                     else:
--> 131                         return f(self)
    132             return func(self, other)
    133         return binary_op_wrapper

E:\Git clone\sympy\sympy\core\decorators.py in __sympifyit_wrapper(a, b)
     89                 if not hasattr(b, '_op_priority'):
     90                     b = sympify(b, strict=True)
---> 91                 return func(a, b)
     92             except SympifyError:
     93                 return retval

E:\Git clone\sympy\sympy\core\decorators.py in binary_op_wrapper(self, other)
    130                     else:
    131                         return f(self)
--> 132             return func(self, other)
    133         return binary_op_wrapper
    134     return priority_decorator

E:\Git clone\sympy\sympy\vector\basisdependent.py in __rmul__(self, other)
     39     @call_highest_priority('__mul__')
     40     def __rmul__(self, other):
---> 41         return self._mul_func(other, self)
     42
     43     def __neg__(self):

E:\Git clone\sympy\sympy\vector\vector.py in __new__(cls, *args, **options)
    411
    412     def __new__(cls, *args, **options):
--> 413         obj = BasisDependentMul.__new__(cls, *args, **options)
    414         return obj
    415

E:\Git clone\sympy\sympy\vector\basisdependent.py in __new__(cls, *args, **options)
    259                 extra_args.append(arg)
    260             else:
--> 261                 measure_number *= arg
    262         # Make sure incompatible types weren't multiplied
    263         if count > 1:

E:\Git clone\sympy\sympy\core\decorators.py in binary_op_wrapper(self, other)
    129                         pass
    130                     else:
--> 131                         return f(self)
    132             return func(self, other)
    133         return binary_op_wrapper

E:\Git clone\sympy\sympy\core\decorators.py in __sympifyit_wrapper(a, b)
     89                 if not hasattr(b, '_op_priority'):
     90                     b = sympify(b, strict=True)
---> 91                 return func(a, b)
     92             except SympifyError:
     93                 return retval

E:\Git clone\sympy\sympy\core\decorators.py in binary_op_wrapper(self, other)
    130                     else:
    131                         return f(self)
--> 132             return func(self, other)
    133         return binary_op_wrapper
    134     return priority_decorator

E:\Git clone\sympy\sympy\vector\basisdependent.py in __rmul__(self, other)
     39     @call_highest_priority('__mul__')
     40     def __rmul__(self, other):
---> 41         return self._mul_func(other, self)
     42
     43     def __neg__(self):

E:\Git clone\sympy\sympy\vector\vector.py in __new__(cls, *args, **options)
    411
    412     def __new__(cls, *args, **options):
--> 413         obj = BasisDependentMul.__new__(cls, *args, **options)
    414         return obj
    415

E:\Git clone\sympy\sympy\vector\basisdependent.py in __new__(cls, *args, **options)
    259                 extra_args.append(arg)
    260             else:
--> 261                 measure_number *= arg
    262         # Make sure incompatible types weren't multiplied
    263         if count > 1:

... last 12 frames repeated, from the frame below ...

E:\Git clone\sympy\sympy\core\decorators.py in binary_op_wrapper(self, other)
    129                         pass
    130                     else:
--> 131                         return f(self)
    132             return func(self, other)
    133         return binary_op_wrapper

RecursionError: maximum recursion depth exceeded while calling a Python object
```
I would like to fix this as it is a part of vector module and this project is based on vectors. 

# Timeline
## Community Bonding Period (23rd April - 14th May)
* The goal of community bonding period will be to get acquainted with SymPy, my mentors and other students of the program. I will read more in detail on this topic and rectify any left out loopholes. I will discuss the proposed project with my mentors and will act further according to the advices
* I will also try to get more knowledge on the coding conventions of SymPy, so that it will be easy for me to code my project.

## Week 1 and Week 2 (14th May - 27th May)
My semester exams are from 10th May - 28th May. So this period will be for some easier things to implement so that there will be no loss on either side.
* This will start with adding a method `is_harmonic` to check for harmonic functions
* Start implementing class `parametric_equation`
* Adding tests for it

## Week 3 and Week 4 (28th May - 10th June)
* This week will start with implementation of base class `VectorIntegral`
* Write tests for `vector Integral`
* Start with the implementation of base class `LineIntegral`. Also, add the logic to find line integral for scalar fields.

## Evaluation Period (11th June - 15th June)

## Week 5 and Week 6 (11th June - 24th June)
* Implement line integral for vector fields.
* Add methods `greens_theorem` and `stokes theorem` 
* I will start writing tests for the whole of class `LineIntegral`

## Week 7 and Week 8 (25th June - 8th July)
* Base class for `SurfaceIntegral`
* Logic to find `SurfaceIntegral` for scalar fields
* Logic to find `Surface Integral` for vector fields and start by adding method `divergence theorem`

## Evaluation Period (9th July - 13th July)

## Week 9 and Week 10 (9th July - 22nd July)
* If pending work is there, complete it and start writing tests for class `SurfaceIntegral`
* Implement base class for `VolumeIntegral` and start writing code for volume integral of scalar fields and vector fields(This should be somewhat easy to implement)
* Write tests for class `VolumeIntegral`. If time permits, I will finish up the pending work and start reviewing previously added matter.

## Week 11 and Week 12 (23rd July - 6th August)
* I will finish up with pending tasks, if any
* Start with the documentation and addition of examples.
* Reviewing and cleaning up of code.

**Note:** I have my semester exams from 10th May to 28th May. So work in that period would be lessened. I have mentioned the work that will be done in that duration. Otherwise I have no other engagements except GSoC, so all my time will be devoted towards completion of my project. I will be able to provide 45 hours in a week and 40 hours on an average. If in case of urgency, I am forced to take any leave, I will inform the mentor about the leave and will compensate the incomplete work.
After the completion of project, I will fix the leftover bugs(if any). I have enjoyed working with SymPy in these past 3 months, so I plan to continue working with SymPy, fixing issues, reviewing PR's and helping out new comers who wish to contribute to the community.

# References
* [Vector Calculus](https://en.wikipedia.org/wiki/Vector_calculus)
* [Divergence Theorem](https://en.wikipedia.org/wiki/Divergence_theorem)
* [Stokes Theorem](https://en.wikipedia.org/wiki/Kelvin%E2%80%93Stokes_theorem)
* [Green's Theorem](https://en.wikipedia.org/wiki/Green%27s_theorem)
* [Line Integral](https://en.wikipedia.org/wiki/Line_integral)
* [Surface Integral](https://en.wikipedia.org/wiki/Surface_integral)
* [Volume Integral](https://en.wikipedia.org/wiki/Volume_integral)
* CALCULUS, Third Edition by Monty J. Strauss, Gerald L. Bradley and Karl J. Smith
* [Vector Analysis](https://ia600201.us.archive.org/34/items/117714283/117714283.pdf)
* [Prasoon Shukla's PR](https://github.com/sympy/sympy/pull/2208)