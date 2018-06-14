# GSoC 2018 Solvers

* Students: Yathartha Joshi
* Mentors: Amit Kumar
* Github: [Yathartha22](https://github.com/Yathartha22)
* Blog Link  : [Link](http://yathartha22.github.io)
* PR(s) : https://github.com/sympy/sympy/pulls/Yathartha22

### PLEASE UPDATE THE TABLE BELOW

| Week # | Goals | Blog Post | Status/PR Links (if any) |
| ---------- | --------------- | ----- | ---------- |
| Community Bonding | transolve | [The plan](https://yathartha22.github.io//gsoc-week-1) | --
|1| design and document transolve|[Week 1](https://yathartha22.github.io//gsoc-week-1) | [# 14736](https://github.com/sympy/sympy/pull/14736)
|2| Implementing transolve| [Week 2](https://yathartha22.github.io//gsoc-week-2) |[# 14736](https://github.com/sympy/sympy/pull/14736)
|3| Continuing with transolve| [Week 3](https://yathartha22.github.io//gsoc-week-3)|[# 14736](https://github.com/sympy/sympy/pull/14736)
|4| Finishing transolve and starting logsolver| [Week 4](https://yathartha22.github.io//gsoc-week-4)|[# 14736](https://github.com/sympy/sympy/pull/14736), [# 14792](https://github.com/sympy/sympy/pull/14792)




## Meeting Schedule

### Meeting #01
* Date: Friday 11th May, 2018
* Time: 3:00 PM - 4:00 PM (IST)
* Attendees: Yathartha Joshi, Amit Kumar

#### Minutes of Meeting:
- Plans for community bonding period

  Since most of the time of community bonding period, I will be having my examinations and practicals upto 18 
  May 2018, so I will be contributing full time after that.

- Frequency of meetings

  Another thing that was discussed was the frequency of meetings. So Amit and I agreed upon having meetings on 
  weekly basis, probably Saturday/Sunday. Also, Amit suggested on having a gitter channel for discussions on 
  Solvers project and giving updates on the progress.

- Plan for implementing transolve.

  How transolve will be implemented and what will be its flow was discussed. Amit suggested on having a thorough 
  understanding of `_tsolve` and its workflow. What makes it is so powerful, its pros and cons and everything 
  should be noted down and taken care while implementing in `transolve`. Also all its tests needs to be imported 
  to `solveset` to make it atleast as powerful as `solve`


#### Goals

 - Documenting how transolve works, how it is better than `_tsolve`.
 - Design of the api of transolve. 
 - Objectives to be taken care while designing: extensibility, proof of correctness, readablity, seperation of concern etc.

#### Pull Requests to review (if any): 
- [14736](https://github.com/sympy/sympy/pull/14736)

### Meeting #02
* Date: Sunday,  27th May 2018
* Time: 10:30 A.M - 11:30 A.M (IST)
* Attendees: Yathartha Joshi, Amit Kumar, Harsh Gupta

#### Minutes of Meeting:
- I have started working on the design of the API of `transolve`. Amit have stressed on making `transolve` extensible and modular to which I suggested an idea of making transolve solve equation in two steps: first, identifying the type of the equation and second, solving the equation. Both these will have heuristics implemented in helper functions making it completly modular.

- Another aspect should be making transolve extensible. The design of the transolve should be such that it should be an easy task to add a new class of equations.

- Proof of correctness

  Every helper implemented with some heuristics should have a proof of correctness. Amit and Harsh sugggested 
  that every helper solver should contain documentation of how it solves the equation with examples explaining 
  it.

- Proper documentation

  Amit also suggested to write a descriptive documentation for transolve. Following points should be covered 
  while documenting:
    - Why and how `transolve` is better than `_tsolve`.
    - How `transolve` solves equations.
    - Way to add new class of equations.
    - Examples.
    - Should be readable.

  For this Amit and Harsh suggested to have a read of the [ode](https://github.com/sympy/sympy/blob/master/sympy/solvers/ode.py) module.

#### Goals
- Importing all tests from solve.
- Writing proper and descriptive documentation.
- Proper design of API and proof of correctness of helpers.

#### Pull Requests to review (if any): 
- [14736](https://github.com/sympy/sympy/pull/14736)

### Meeting #03
* Date: Friday, 8th June 2018
* Time: 10:30 AM - 11:30 AM (IST)
* Attendees: Yathartha Joshi, Amit Kumar

#### Minutes of Meeting:

- Amit pointed out few changes that need to be made in the documentation: adding proof of correctness, typos,
making it more descriptive and accurate. Also building the documentation for sphinx

- We agreed upon for making exponential solver only work for real domain as of now.

- Importance of the `flag` variable was discussed, we concluded that it should not be used as of now, as there is no case that would be solved by its inclusion, including it would rather make things complicated.

- Also, Amit suggested on getting the coverage report of the `solveset` that would help in determining the extent to which tests are taken care.

- Initial plan for logsolver was discussed. A separate PR would be created in this regard.

- Also work should be started on lambert equations.

- Amit also suggested on reading the book [Clean Code](https://www.investigatii.md/uploads/resurse/Clean_Code.pdf) which will help in writing clean and efficient code.

#### Goals

- Bulding the documentation for Sphinx
- Generating coverage report.
- Implementing log solver
- reading book
- finishing PR #14736

#### Pull Requests to review (if any):

[#14736](https://github.com/sympy/sympy/pull/14736/), [#14792](https://github.com/sympy/sympy/pull/14792)