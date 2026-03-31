# GSoC 2026 Application Dibyanshu Kumar: Enhancing Limit Computation and Formal Power Series in SymPy

* Full Name : Dibyanshu Kumar
* University / Current Enrollment: Indian Institute of Technology Madras
BS in Data Science and Programming - Second Year
* Country : India
* Contact Information-
Email: [dkroyals1001@gmail.com](mailto:dkroyals1001@gmail.com) 
GitHub: dkconnect
LinkedIn: dibyanshu-kumar

I am a 2nd year UG student at IIT Madras pursuing a degree in Data Science and Programming. I have this very strong interest in the combination of maths and programming, especially when we talk about in building systems that model mathematical concepts. I like to build ideas that actually do something instead of making the same boring products.

## > > > The Programmer
I work on both Windows 11 and Linux environments depending on the task. My preferred editor is VS Code especially for its debugging capabilities. I also sometimes use Geany when working on a very old PC I got from my Dad’s Office for retro gaming.
I have intermediate experience in Python and have used it extensively for building projects and solving computational problems. I have also worked with JavaScript and am currently learning SQL.

## > > > My Projects:
* Creator Game (Multiplayer system under development)
A turn based strategy game where players define patterns and attempt to recreate them on a dynamic 16×16 grid using dice-based movement.
* KinkXKnow
A question answer system that maps user responses and help them find their kinks and the matching kinks. People can explore and learn about their kinks using this.
* IMG2XLSX
A tool that converts images into Excel sheets by mapping pixels to colored cells.

Talking about Python, I most importantly appreciate its expressive syntax and the ease of writing code. I feel the more simple the code is the more easy it is to update and change.
I have basic experience with SymPy and have started exploring its power.
I am familiar with git and GitHub workflows, including branching, pull requests.

## > > > Open Source Contributions
I have actively contributed to open source projects (Bytedance, WorldGuessr) including multiple contributions to SymPy. I continue to find bugs in Sympy codebase and try to correct them. Please keep an eye on my Github.
Some of my recent contributions include:
* Fix unintended mutation in Subset handling - https://github.com/sympy/sympy/pull/29524/changes/40ec6e4f4a848042b16b574e2ae5e31f42c69d07 
Identified that internal attributes were storing references instead of copies
Implemented defensive copying using list() to prevent unintended side effects

* Fix incorrect classmethod signature and integer division issues - https://github.com/sympy/sympy/pull/29524/changes/7dff7b7bbff476d34219e0dc4e15f6220eb7daf8 
Corrected method signature inconsistencies
Ensured proper integer division in combinatorial functions

I have also identified additional issues and plan to continue contributing actively.

## > > > Motivation
I discovered SymPy in December 2025 and it clicked me instantly because of the idea that it combines mathematics and programming, an area that I absolutely love. Unlike many open source projects that purely focus on application development, this project involves working on core mathematical algorithms, and I just love it and want to be a part of it.
The opportunity to contribute and to improve the codebase and my programming skills. I think these areas are fundamental to symbolic mathematics and are widely used in both academic and applied contexts.
I find this kind of problem solving challenging and a good learning opportunity and I m excited to be a part of this.

## > > > My Project
## What I want to achieve
I have gone through the project list and all of them are equally compelling but there is this one project, I wish to improve the correctness and performance of limit computations and formal power series in SymPy.
I want to:
* Improve the handling of edge cases in the symbolic limit computations, especially for piecewise and complex expressions
* Fixing failing tests related to limits and formal power series
* Enhancing the performance of the formal power series module
* Work on the intersection between series expansion and limit evaluation
* Identifying small mistakes and bugs that are often missed and resolve them.

## > > > Why this project excites me
Out of all the project I think this project caught my interest because it has a lot of work to do, I want to be a part of GSOC-Sympy just not for the name sake, I actually want to work on a project where there is a good potential work to do and I think this project is really something that has that potential.
Limits and series expansions are the most basic tools in mathematics, and improving their implementation in a symbolic system directly means It will impact a wide range of users.
There are few more things I want to work on including edge cases and failure scenarios. We often ignore them but these are important for building a good system. 
Also, the opportunity to contribute to a system like SymPy is highly motivating, as even small improvements can have a meaningful impact.

## > > > Qualifications
I have a strong foundation in Python and I am also experienced in reading and workin working with slightly complex codebases. My coursework in University includes linear algebra, probability, and mathematical reasoning, which gives me enough rigour to work in area like symbolic computation.
I have already contributed to SymPy by identifying and fixing bugs related to data handling and combinatorial functions. These contributions helped me understand parts of the codebase and the development workflow.
While I am still learning, I am comfortable reading mathematical documentation and papers, and I am confident I can surely make good out of this project.

## > > > Prior Work & Context
I went through articles, source code, project description and there has been significant work in improving series expansions and limit computations in SymPy, including the introduction of optimized implementations
However there are still issues that needs to be fixed as I mentioned earlier

## > > > Time Commitment
I plan to dedicate approximately 20 hours per week during the GSoC period. Even if I take up an internship during this time, I will ensure consistent progress by maintaining a fixed weekly schedule.
Before and after the official GSoC period, I will continue contributing to SymPy by fixing additional issues and refining completed work.

## > > > Proposed Timeline (175 hours)
I am not sure how to explain and plan the timeline phase wise but I will surely like to get help from mentors regarding this

## > > > References
* SymPy documentation and source code
* Formal Power Series literature (Gruntz, Koepf)
* Research on symbolic limit computation
* Previous discussions in SymPy repository