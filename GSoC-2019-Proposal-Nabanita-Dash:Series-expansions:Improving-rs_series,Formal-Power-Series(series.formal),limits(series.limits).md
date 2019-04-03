## About Me:

# The Student:

Name: Nabanita Dash 

Email:  dashnabanita@gmail.com

GitHub profile: https://www.github.com/Naba7

Other username : chad7


# The Institute:

Institute:International Institute of Information and Technology,Bhubaneswar,India

Department: Computer Science and Engineering

Year: Sophomore

Degree : BTech

# Programming Background
I have been programming since last two years and from last one year in python.Apart from python I am proficient in C,C++,JAVA. For version control I use git and have been using Linux Ubuntu 18.04LTS.Apart from that I have used Gerrit. My favourite editor is _nano_ because of its efficiency and easy to use . I like python dictionaries because you can store large data which are related to each other like any other data-structure and extract values with their corresponding keys.Till now,I have used python decorator which I think is an advanced feature for me. I like that SymPy has set up all its small tasks such as as_numer_denom , as_independent and larger modules such as series,integrate in a ordered fashion. It is so huge that it has covered almost everything. Symbolic integration and series expansion  are my favourite. My favourite feature is SymPy is rational_independent which returns a list of all the rationally independent terms.

eg.

``>>> rational_independent([x**2, sin(x), x*sin(x), x**3], x)``

``[x3+x2,xsin(x)+sin(x)]``


As a college project I have used LaTeX as in https://drive.google.com/drive/u/0/folders/1xwVXp1xuco688wkVbqygT2pFTONL3NXa 

I am interested in Machine learning,Deep learning especially Natural Language Processing. Below are the links to my projects:

1.
Digit_Recognition
Oct 2018 - Oct 2018
https://www.github.com/Naba7/Machine_learning

2.
Twitter sentiment analysis
Oct 2018 - Oct 2018
https://www.github.com/Naba7/Machine_learning

3.
Time-Series Prediction
Nov 2018 - Nov 2018
https://github.com/Naba7/DeepLearningProjects/blob/master/Time-series_pred.ipynb
It predict the next pattern at next interval of time

4.
Sketch_RNN
Dec 2018 - Present
https://github.com/Naba7
This model takes in pictures as in sketches of different objects(Monalisa,cats,octopus and some more and learn to draw them.

5.
Sentiment Analysis using RNN
Oct 2018 - Oct 2018
https://github.com/Naba7/DeepLearningProjects/blob/master/Sentiment_RNN.ipynb
This project aims to filter sentiments using RNN.

6.
Character_RNN
Jan 2019 - Jan 2019
https://github.com/Naba7/DeepLearningProjects/blob/master/char_rnn.ipynb
This predicts the next character in the novel

7.
Style Transfer
Dec 2018 - Dec 2018
https://github.com/Naba7/DeepLearningProjects/blob/master/Style_Transfer_Solution-Copy1.ipynb
Adding styles of an image to other images

8.
Image recognition using neural nets
Nov 2018 - Nov 2018
https://github.com/Naba7/DeepLearningProjects

## My Pull Requests

I am a contributor of Coala organisation.

1)SymPy
Merged Pull Request

Commit: d36395a32b617d788206b2a289c674c824304956

Open Pull request

https://github.com/sympy/sympy/pull/16377 


2)Jupyterhub 
 https://github.com/jupyterhub/outreachy/pull/26/commits/43b1f695379eb5d8234816f673a4fda471036f76

3)I had participated in Hactoberfest in October-2018.The email from DigitalOcean got some schwag which motivated me to continue contributing to open-source organisations. 
https://docs.google.com/document/d/165lZZ7ZzZu04yoarJgtHdw6jKEGvaai5TM20QHdJYaQ/edit?usp=sharing 
My GitHub profile is https://github.com/Naba7/ 

4)Gensim
https://github.com/RaRe-Technologies/gensim/pull/2421.patch

https://github.com/RaRe-Technologies/gensim/pull/2421.diff

5)Yellowbrick
 Merged Pull-request

https://github.com/Naba7/yellowbrick/pull/1 (commit- da4246d2b22e2c95e2c8ef9c83c09dcecf4e68bf)
 Open issue

https://github.com/DistrictDataLabs/yellowbrick/issues/615
 Code-base Blog

https://twitter.com/explorer_07/status/1095421705034510336 or https://github.com/Naba7/NYPD_Hunchlab

6)Haiku
https://review.haiku-os.org/c/haiku/+/1195
https://github.com/HaikuArchives/BePDF/pull/86/commits/173d165fbe2737471b1e48dfc42cc9c262deffa0
https://github.com/HaikuArchives/BePDF/pull/86/commits/255e6c5df53e2b01ac566bac5d80ce8ecd01a79e
https://review.haiku-os.org/q/owner:dashnabanita%2540gmail.com

## My Project:
Improving Formal Power Series(series.formal),limits(series.limits) and limit-sequences(series.limitseq) in SymPy


### Introduction:

In mathematics, a series expansion is a method for calculating a function that cannot be expressed by just elementary operators such as addition,subtraction,multiplication or division.The resulting series is often limited to a finite number of terms,resulting to an aprroximation.SymPy uses more number of terms to get the most accurate answer.Still,the accuracy is not reached.The omitted terms lead to define Big O notation.Big O notation describes the limiting behaviour of a function when it tends towards a particular value.The series expansion on an open interval is an approximation for non-analytic functions.Use of Asymptotic expansion will make SymPy strengthen its series module.Several kinds of series expansions used in SymPy are Fourier Series and Formal Power Series.Mostly we need to use limits of certain functions to see and get a hold of its graph and its slope from a certain value to a certain another value.SymPy has its own module to calculate limits of functions using Gruntz Algorithm.So,it is important to introduce all different defined seies and their transforms in SymPy.As well improving the limits will increase the efficiency of Big O notation in SymPy as well as for asymptotic expansions.


Series in SymPy include only Fourier Series and Formal Power Series.They have a clear-cut structure and functions that accomplises small tasks as well as their transforms.The issues with labels ``series`` expects to resolves all the problems and shortcomings of present series module.
I am working on those issues as well as checking into XFAIL tests.

## 1)Improve rs_series

Almost all the different series like Fourier,Taylor,Laurent,Stirling,Dirichlet,Puiseux,etc expand upto infinity in the domain of the function.Since,it is not possible to calculate the series upto infinity,we calculate it upto a certain point defined in its domain. So,we approximate it to be as for example:
 
 Sum(1/1-x)= 1 + x + x**2 + x**3 + x**4 + x**5 + ..... for -1<x<1

 Series when calculated upto a certain degree such as ``n`` gives an approximate but not an accurate solution. The finite series converts into a polynomial such as Sum(1/1-x) = 1 + x + x**2 + x**3 + x**4 + x**5 + ..... + x**n. Calculating the series-expansion turns to calculate the polynomial. SymPy makes efficient use of sparse polynomials for calculating the series-expansions. Manipulating series as multivariate polynomials is faster and more efficient rather than using SymPy ``series`` method which uses Gruntz algorithm or like formal power series which uses rational algorithm or DE.All the functions expand on any given series on some particularly specified ring. The coefficients of the calculated series depend on the ring being used

>>> R, x, y = ring('x, y', RR)

>>> rs_sin(x*y, x, 5)

-0.166666666666667*x**3*y**3 + x*y

rs_series is a function thats takes an expr and returns its expansion by using ring series functions.Basically,it returns a polynomial over the simplest possible ring and recursively builds the ring.

>>> rs_series(sin(a + b)*cos(a + c)*tan(a**2 + b), a, 2)

cos(b)*cos(c)*tan(b)*a - sin(b)*sin(c)*tan(b)*a + sin(b)*cos(c)*tan(b)

It takes very less time to manipulate and return values.

>>> %timeit ((sin(a) + cos(a))**10).series(a, 0, 5)

1 loops, best of 3: 1.33 s per loop

>>> %timeit rs_series((sin(a) + cos(a))**10, a, 5)

100 loops, best of 3: 4.13 ms per loop

In order to know which ring is used for the given expression,rs_series uses sring and other functions of polys.

rs_series is not so developed,so I want to develop and create some functions that it can be completely replaced by series in SymPy. 

Since Taylor Series has already been well defined as in rs_series.I plan to implement rs_laurent,rs_fourier,rs_fourier_transform,rs_maclaurian.

Below,I have tried a non-working example of LaurentSeries as rs_laurent
```
class LaurentSeries(obj):
	def __init__(cls, data):
		pass
class rs_laurent(LaurentSeries):
	def __init__(self,data):
		x = (data.atoms(Symbol)).pop() #  whole series by the lowest negative exponent.
        lead = data.extract_leading_order(x)
        if lead < 0:
            self.ring, self.series = sring(data * (x**(-lead)), domain=QQ)
        elif isinstance(data, PolyElement):
            self.series = data
            self.ring = data.ring
        else:
             self.ring, self.series = sring(data, domain=QQ)


	def __check_analytic__(self):
		if self.is_analytic:
			return analytic_points
		else:
			return False
	def __sum__(self,analytic_points):
	    while i < analytic_points:
	        PolyRing(self,data)
	    while i > analytic_points && i < analytic_points:
		PolyRing(self,data)
	    while i > analytic_points:
		PolyRing(self,data)
        def __analytic_points__(self,data):
    	    return analytic_points
        def __constant_integrate__(An):
    	    An= 0.5*pi*i * rs_integrate(self/(expr)**(n+1),x)
            return An
        def __add__(self,other):
    	    return rs_laurent(self.series + other.series)
        def __mul__(self, other):
    	    if(self.ring.ngens == 1 and other.ring.ngens ==1):
    		x = ((self.ring).gens)[0]
    		prec = min((self.series).degree(), (other.series).degree()) + 1
            return rs_laurent(rs_mul(self.series, other.series, x, prec))
        def __pow__(self, n):
            if(self.ring.ngens == 1):
                x = ((self.ring).gens)[0]
                prec = (self.series).degree() + 1
            return rs_laurent(rs_pow(self.series, n, x, prec))

        def __div__(self, other):
            if(self.ring.ngens == 1 and other.ring.ngens == 1):
                x = ((self.ring).gens)[0]
            return self * other**(-1)
```
For rs_fourier,we can use
```

    def __fourier_cos__(func,limits,n):
        x,L=limits[0],limits[2]-limits[1]
        cos_term = 2 * cos(2*n*pi*x/L)* rs_integrate(func * cos(2*n*pi*x/L,limits),n)/L
        a0 = cos_term.subs(n,S.Zero)/2
        return a0,cos_term

    def __fourier_sin__(func,limits,n):
	x,L=limits[0],limits[2]-limits[1]
        sin_term = 2 * sin(2*n*pi*x/L)* rs_integrate(func * sin(2*n*pi*x/L,limits),n)/L
        return sin_term	
```
b)I think the present ring_series needs to be improved by adding more functions to it.I think the present functions in it are okay.I want to implement new ring_series functions for making it easier to handle. Like there isn't any ring series for rs_csc for cosecx series or for secx series. I want to add it to ring_series to make the implementation of other functions using these will be smooth and efficient.

``csc x = x**(-1) + x/6 + 7*x**3/360 + 31*x**5/15120 + ...  , for 0<|x|<pi``

``sec x = 1 + x**2/2 + 5*x**4/24 + 61*x**6/720 + ...  , for |x|<pi/2``

In ring_series there is already rs_exp. Negative exponential index is required to most of the times for calculating any series. It can be calculated as `` rs_negative_exp = rs_cos*2 - rs_exp``.

I plan to implement inverse trigonometric functions as ``rs_acos``, ``rs_asec``, ``rs_acsc``, ``rs_acot``, ``rs_asinh``, ``rs_acosh``.

I have submitted a patch for rs_acos as in #16525. I will add more features to it.I want to discuss about this with my mentor.

c)I plan to add imaginary number series to rs_series but I have no proper plans for it.I want to discuss with mentors on this. 

## 2)Improve Formal Power Series

WHY?

1)The limits applied to check fps and calculate logarithmic singularity needs improvement as it creates XFAIL tests.I want to create an API that accepts the singularities points and revise it to give positive results


``>>>f = asech(x)`` 
 
``>>>fps(f, x)``
 
``log(2) - log(x) - x**2/4 - 3*x**4/64 + O(x**6)``

 A logarithmic singularity is a singularity of an analytic function whose main z-dependent term is of order O(lnz). An example is the singularity of the Bessel function of the second kind
Y_0(z)∼(2gamma)/pi+2/piln(1/2z)+... at z=0
,Green function and some trigonometric functions.

Singularities with leading term consisting of nested logarithms, e.g., lnlnlnz, are also considered logarithmic.

The reference and example is from mathworld.wolfram.com

' hyperbolic arc sine

Function ASinH(value As Double) As Double

    ASinH = Log(value + Sqr(value * value + 1))

End Function

' hyperbolic arc cosine

' error if NUMBER is inside the range [-1,1]

Function ACosH(value As Double) As Double

    ACosH = Log(value + Sqr(value * value - 1))

End Function

' hyperbolic arc tangent

' error if value is zero

Function ATanH(value As Double) As Double

    ATanH = Log((1 / value + 1) / (1 / value - 1)) / 2

End Function

' hyperbolic arc cotangent

Function ACotH(value As Double) As Double

    ACotH = Log((value + 1) / (value - 1)) / 2

End Function

' hyperbolic arc secant

' error if value is outside the range [-1,1]

Function ASecH(value As Double) As Double

    ASecH = Log((Sqr(1 - value * value) + 1) / value)

End Function

' hyperbolic arc cosecant

Function ACscH(value As Double) As Double

    ACscH = Log((Sgn(value) * Sqr(1 + value * value) + 1) / value)

End Function

the reference is from devx.com

I want to add these series to improve and check logarithmic singularities.

2)Some symbolic summation series also don't work because of non-linear terms in series.

f = x**n*sin(x**2)

print(fps(f, x).truncate(8))

output:ValueError:
 
(n**2 + 2*n)/x**2 contains non-linear terms in the variables to be evaluated


f = x**(n - 2)*cos(x)

print(fps(f, x).truncate())

output:ValueError: 

(n**2 - 3*n + 2)/x**2 contains non-linear terms in the variables to be evaluated

f = x**n*log(1 + x)

fp = fps(f, x)

k = fp.ak.variables[0]

output:ValueError: 

_k*(_k + 1) + n**2 - 2*n*(_k + 1) + n contains non-linear terms in the variables to be evaluated

So,I checked the error is in formal.py as well as in solveset.

## 3)Improving Limits

I think of adding special functions for calculating limits at oo. 

According to,
https://github.com/sympy/sympy/issues/14590 some special functions have been used in limits code
```
def test_exponential2():
    n = Symbol('n')
    assert limit((1 + x/(n + sin(n)))**n, n, oo) == exp(x)
```
gives ``Limit((x/(n + sin(n)) + 1)**n, n, oo, dir='-')``
while 
``limit((1+x/n)**n,n,oo)`` gives ``exp(x)``. 
``limit(sin(n),n,oo)`` gives ``AccumBounds(-1, 1)`` and ``limit(n+sin(n),n,oo)`` gives ``oo``.I can't find why the exact limits isn't shown.I want to work on this and resolve this.

As,well these these are some of the limits which have not been implemented yet.
``1) limit(1 + 1/2 + 1/3 + 1/4 + 1/5 + ..... + 1/n ,n,oo) = oo``
`` can it be implemented?``
``2) limit(n/(n!)**(1/n),n,oo) = exp(n)``
``Wrong Result is printed as 0``
``3) limit(sin(a*x)/b*x,x,0) = a/b   , for b!=0``
``Wrong Result is printed as 0``
``4) limit(N**x,x,oo) = 1*sign(1/(N-1))``
``NotImplementedError``
``5) limit(N**(1/x),x,oo) = 1, for N>0;0, for N=0;doesn't exist, N<0``
``NotImplementedError``
``6) limit(x**(1/N),x,oo) = oo, for N>0``
``NotImplementedError`` 


## TimeLine:

I am planning to get a hold of SymPy during April-May.I am planning to resolve as many issues as possible as read the complete documentation.
 






