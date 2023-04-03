Improving physics.continuum_mechanics subpackage (sympy.physics.continuum_mechanics)
-----

The physics.continuum_mechanics submodule ([physics.continuum_mechanics](https://github.com/sympy/sympy/tree/master/sympy/physics/continuum_mechanics)) currently has the functions to find the shear force, bending moment and deflection in the beams using functions `shear_force`, `bending_moment`, `deflection`. However, there is no function present to find the deformation due to buckling in the beam. Hence, more work needs to be done to add this functionality.

You the person
--------------

### Name: Abhinav Cillanki
### University: Indian Institute of Technology Kharagpur
### Short bio: 
* I a sophomore studying Mechanical Engineering at Indian Institute of Technology, Kharagpur. I am proficient in python and have been programming since Eighth grade. 
* Pursuing my Bachelor's degree in mechanical engineering, I have studied about continuum_mechanics through the course Mechanics of solids ([Course info](http://www.facweb.iitkgp.ac.in/~jeevanjyoti/teaching/mechsolids/2022/)). 
* I am extremely enthusiastic about robotics and have been using computer algebra in programming robots to play soccer and compete in various Robosoccer competitions.
* I am also quite interested in optimizing algorithms and I have a zeal for Game Theoric algorithms. I am the Head Strategist at out college club for Game theory.
* Being interested in Open Source, I am looking to find my first big Open Source project through GSOC-2023 and hoping to get guidance from the mentors to help me succeed.

### Contact info:

  - Email: abhinavcillanki@kgpian.iitkgp.ac.in
  - GitHub username: JebronLames32 <[My Github](https://github.com/JebronLames32)>
  - LinkedIn: [Abhinav R Cillanki](https://www.linkedin.com/in/abhinav-r-cillanki-a34316175/)
  - Time Zone: [UTC+5:30](https://www.timeanddate.com/worldclock/india/kharagpur)


Me the programmer
------------------
Platform used: Linux (Ubuntu)
Editor: Visual Studio Code

**Experience in coding:**
* Intermediate: Python, C++
* Beginner: Java, Javascript, C

**Experience with python:**
1. In computer vision projects: [CV-project](https://github.com/JebronLames32/CV-Project)
2. To program robots: [RoboSoccer](https://github.com/JebronLames32/robocupSSL)
3. To solve mechanics problems: [MechSolids](https://github.com/JebronLames32/mechsolids)
4. Machine learning and Deep learning

**Open Source projects**
* Under [Kharagpur Winter of code](https://kwoc.kossiitkgp.org/),
  * Pomodoro timer to improve produntivity [[Pomodoro](https://github.com/JebronLames32/pomodoro-cli)]
  * Competitive programming time table scheduler [[Codestreak](https://github.com/JebronLames32/codestreak)]

* I feel it is possible to create absolutely anything with python. Python has made programming simple to understand and implement. It was the first programming language I became familiar with. The extensive Standard Library is one of the most amazing features of Python and it has helped me see how I can create multipurpose projects.
* I am familiar with Object Oriented Programming using python and have used it in the above mentioned projects. The syntax being quite similar to what is used in the Sympy codebase, I feel i can contribute better.

**Familiarity with git**

I am quite familiar with git and have been using it for a couple years now. However, I am new to the tests that are performed by Travis CI and will get familiar with it in the process of contributing.

**Example of my favourite feature**

  Q) There is a beam of length 30 meters. A moment of magnitude 120 Nm is
        applied in the clockwise direction at the end of the beam. A pointload
        of magnitude 8 N is applied from the top of the beam at the starting
        point. There are two simple supports below the beam. One at the end
        and another one at a distance of 10 meters from the start. The
        deflection is restricted at both the supports. Find the support reactions.

  A.)  `>>> from sympy.physics.continuum_mechanics.beam import Beam`<br>
        `>>> from sympy import symbols`<br>
        `>>> E, I = symbols('E, I')`<br>
        `>>> R1, R2 = symbols('R1, R2')`<br>
        `>>> b = Beam(30, E, I)`<br>
        `>>> b.apply_load(-8, 0, -1)`<br>
        `>>> b.apply_load(R1, 10, -1)  # Reaction force at x = 10`<br>
        `>>> b.apply_load(R2, 30, -1)  # Reaction force at x = 30`<br>
        `>>> b.apply_load(120, 30, -2)`<br>
        `>>> b.bc_deflection = [(10, 0), (30, 0)]`<br>
        `>>> b.load`<br>
        `>>> b.solve_for_reaction_loads(R1, R2)`<br>
        `{R1: 6, R2: 2}`


Me and my project
--------------------

Answer the following questions in your proposal:

* Currently, the beam.py has functions that show us the reaction to transverse loads. I wish to add functions that will let us see the axial reactions like buckling of the beam.
Now, What is Buckling?  
Buckling is the event where a beam spontaneously bends from straight to curved under a compressive load. It occurs when the compressive load exceeds the critical load. The critical buckling load is independent of the strength of the material. So, we will have to add cases where the beam will fail to bear the load. There will be decrease in length of the beam under the compressive load until a certain critical value of the load. After that, the beam deforms and the decrease in length will not be valid any further.

* Generalize the usage of the beams by creating functions that will help in solving any **arbitrary equation of loading** on the beam. Currently the only type of loads that can be applied on the beam using the library are point loads, Moments, constant distributed loads, ramp loads and Parabolic ramp loads. However the loads may not be limited to these simple cases and might follow more complex variations. 

The ramp load is varying from left to right in an increasing fashion. There is no functionality that allows us to create a decreasing ramp load or a negative sloped ramp load. Creating a more general method to declare the beams is necessary to make this happen.

**Examples of problems we will be able to solve by achieveing this:**

Q1. Construct the shear and moment diagrams for the loaded beam shown. Determine the
maximum bending moment and its location. 
![image](https://user-images.githubusercontent.com/95158195/229474860-a6c6b782-e0e1-4db0-9f08-ce4259405b18.png)

**How to solve such questions?**
a.)

Currently, beam deformation problems are being solved by integrating the second order 
differential equation. We could also solve this using the fourth order differential equation
which would require us to specify the boundary conditions using which we will compute all 
properties of the beam. mention them here.


### Interest in the project
 Being a student who is studying Mechanical engineering, I encounter problems relating
 to beams on a regular basis. Having a passion for coding, I enjoy trying to automate
 the solutions to these problems while also getting a better grasp on the subject. 
 The physics.continuum_mechanics subpackage and other physics.mechanics subpackages
 are relavant to what I will be studying in college. I have found an interest in solving
 beam problems using the **Object-Oriented approach** and can truly appretiate the beauty
 of object oriented programming.

### Qualifications:
The courses I have studied in my college that are directly helping me to implement my idea are:
1. Mechanics of solids <[Mechanics of Solids IITKgp](http://www.facweb.iitkgp.ac.in/~jeevanjyoti/teaching/mechsolids/2022/)>
2. Basic Engineering Mechanics <[Mechanics IITKgp](http://www.facweb.iitkgp.ac.in/~jeevanjyoti/teaching/mechanics/2019/)>
3. Partial Differential Equations <[PDE IITKgp](http://www.facweb.iitkgp.ac.in/~rkannan/MA20103-2016/syllabus.pdf)>
4. Advanced Calculus <[Advanced Calculus IITKgp](http://www.facweb.iitkgp.ac.in/~rkannan/ac2020/syllabus.pdf)>
5. Transform Calculus <[Transform Calculus IITKgp](https://erp.iitkgp.ac.in/ERPWebServices/curricula/commonFileDownloader.jsp)>
6. Fluid Mechanics <[Fluid Mechanics IITKgp](http://www.facweb.iitkgp.ac.in/~jeevanjyoti/teaching/fluidmech/2018/)>

Books

Prior implementations:
To my best knowledge, buckling has not been implemented before using code.
It has not been published anywhere if it has been implemented. There is a lot
of content available on buckling in various textbooks and I will be referring
them to complete this project. The textbooks are mentioned in the reference section.

### Summer logistics:
I will be having my semester examinations till **28th of April**. I will be able to work
for **10 hours per week** before that.
After April 28th, I would be having a semester break  after the end of my fourth semester.
During this time, I will have minimal to mediocre commitments to other research activities 
and I can dedicate around **30 hours a week during Phase 1** and around **25 hours a week**
**during Phase 2**. This reduction in working hours will be mainly due to my involvement in 
academics and a few robotics competitions I will be participating in.


## Tentative Timeline
## 1. Pre-GSoC Period:
* 



* Please provide a schedule of how this time will be spent on sub-tasks
  of the project over the period of the summer. While this is only
  preliminary, we will use it to help monitor your progress throughout
  the program.  Also understand that during the project you will issue
  weekly progress reports against that plan on your blog.

* In planning your project, it is good to note where along the way you could
  formulate a pull request. These would be points where you can have a self
  contained and well documented and tested piece of functionality. Doing this
  at several points during the summer helps to keep branch merges reasonable
  and code reviews manageable. A big code dump at the end of the summer will
  likely be hard to review and merge before the project deadline.


Patch requirement
-----------------
[Pull request 1](https://github.com/sympy/sympy/pull/25008) -- Correcting the grammar in the Doctest: Merged

[Pull request 2](https://github.com/sympy/sympy/pull/25017) -- Pull request on fixing the ramp load: Unmerged for now

[Issue 1](https://github.com/sympy/sympy/issues/25016) -- Issue raised on the ramp load being wrong


References:
Tutorial link
Russell hibbler link
beer and johnston link
Theory of Elastic Stability by Timoshenko and Gere (for problems on beams and plates)