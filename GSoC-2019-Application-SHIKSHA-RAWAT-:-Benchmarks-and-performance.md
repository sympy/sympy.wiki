## ABSTRACT
Sympy, being a Computer Algebra System offers great functionality and extensive support for symbolic computing. 
But speed is also an important feature. As of now it is also difficult to figure out the bottlenecks for sympy.

My work in Sympy during summer would be to figure out these bottlnecks, creating benchmarks for them and then improving overall performance of sympy.

## ABOUT ME
**NAME**: Shiksha Rawat

**Email ID** : shiksharawat01@gmail.com

**Phone No.** : +91 9893715599

**University**: Birla Institute Of Technology,Mesra,Ranchi,India.

## Programming Background
I am a second-year undergraduate student of Computer Science and Engineering at Birla Institute Of Technology,Mesra,Ranchi,India.

Being a student of computer science department, my primary interest has always been in Mathematics and Computer Science. I have 2 years of programming experience in Python. I have also developed some projects uisng python.

I am reasonably comfortable with Git and Github. I have been using these over the past months for contributing to Sympy and otherwise making me quite comfortable with them.

**GitHub Profile** : https://github.com/shiksha11

## The Project
### Implementation Plans
I think the most important part of this project would be correctly identifying the patches or files in the codebase which are making computation slower and then adding benchmarks for them. Since this will help in identifying the code which has to be substituted to imporove performance.

I would like to break the process into smaller parts which will help me provide a better insight to solve the problems.

More or less, the project can be broken into 4 stages:

****STAGE 1****

**Figuring out the main bottlenecks for sympy** : The best way to figure out these bottlenecks would be to designing a typical problem for each module for example mass spring damper for physics and computing time taken by sympy to give the output.If it is greater then expected or a predefined threshold than analyzing the codebase of that module for possible changes to decrease computation time. And the results of predefined benchmarks could also be used(http://www.moorepants.info/misc/sympy-asv/).

The main bottlenecks which I could identify util now are matrices operations, evalf/subs operations and ode.

****STAGE 2****

**Creating benchmarks** : On the basis of the bottlemecks identified in stage 1, it would be very easy to understand the requirements of new benchmarks.I think this(https://media.readthedocs.org/pdf/asv/v0.1.1/asv.pdf )documentation could come in handy for creating the benchmarks. 


****STAGE 3****

**Improving performance** :  I think the best way to improve performance would be cleaning up the codebase first since making chances in the present code would be difficult because of the simultaneous changes being made by other participants in the gsoc period.But the part of the codebase not involved in any other idea could be optimized according to requirements.

****STAGE 4****

**Future Scope**: Figuring out a method by which each PR can also be calibrated about the how much slower or faster it will make the computations if merged. I think the author could also be made to provide information about the time taken for the problem degsigned in Stage 1 for the module to which that PR is related to give output.(Maybe some changes could be made in this idea).

## TimeLine

My semester will end on 10th May; hence I am not including the time before 10th May 2019 in the timeline.

Listed below is the tentative timeline I would follow :

### Pre Selection Period + Community Bonding Period 

**May 11 - May 27**
* Analyzing the already created benchmarks at https://github.com/sympy/sympy_benchmarks/tree/master/benchmarks.
* Figuring out the required changes



### The Coding Period





















