# GSoC 2019 Progress - Solvers : Extending solveset

* Student: Jogi Miglani
* Mentors: Shekhar Rajak, Amit Kumar, Yathartha Joshi
* Github: [jmig5776](https://github.com/jmig5776)
* Blog Link  : [jmig5776.github.io](http://jmig5776.github.io)
* PR(s) : https://github.com/sympy/sympy/pulls/jmig5776

### Progress Tracking Table

| Week # | Goals | Blog Post | Status/PR Links (if any) |
| ---------- | --------------- | ----- | ---------- |
| Community Bonding | lambert, bivariate | [First meeting](https://jmig5776.github.io//gsoc-cbp) | --
|1| proof of correctness and pull request|[Week 1](https://jmig5776.github.io//gsoc-week-1) | [# 16890](https://github.com/sympy/sympy/pull/16890)
|2| Continuing with lambert|[Week 2](https://jmig5776.github.io//gsoc-week-2) | [# 16890](https://github.com/sympy/sympy/pull/16890), [# 16976](https://github.com/sympy/sympy/pull/16976)
|3| Lambert, creating `power_list`|[Week 3](https://jmig5776.github.io//gsoc-week-3) | [# 16890](https://github.com/sympy/sympy/pull/16890), [# 16976](https://github.com/sympy/sympy/pull/16976)
|4| creating `power_list`,Discussing `_solve_modular`|[Week 4](https://jmig5776.github.io//gsoc-week-4) | [# 16890](https://github.com/sympy/sympy/pull/16890), [# 16976](https://github.com/sympy/sympy/pull/16976)
|5| Documentation improvement in Lambert|[Week 5](https://jmig5776.github.io//gsoc-week-5) | [# 16890](https://github.com/sympy/sympy/pull/16890), [# 16976](https://github.com/sympy/sympy/pull/16976)
|6| Removal of `power_list`|[Week 6](https://jmig5776.github.io//gsoc-week-6) | [# 16890](https://github.com/sympy/sympy/pull/16890), [# 16976](https://github.com/sympy/sympy/pull/16976)

## Meeting Schedule

### Meeting #01 (Community bonding period)
* Date: Saturday 18th May, 2019
* Time: 11:30 AM - 12:30 PM (IST)
* Attendees: Jogi Miglani, Yathartha Joshi, Amit Kumar

#### Minutes of Meeting:
- Plans for community bonding period

  I will be planning on basic details of how to implement this project. My end semester examinations are over already so I will try to contribute as much as possible.

- Frequency of meetings

  Another thing that was discussed was the frequency of meetings. So Amit, Yathartha and I agreed upon having meetings on weekly basis, probably Saturday/Sunday. Also, Yathartha suggested on having a gitter channel for discussions on Solvers project and discuss the doubts there if any.

- Plan for completing `lambert` solver

  How lambert solver will be completed and what will be its flow was discussed. Amit and Yathartha suggested on having a thorough understanding of `bivariate` and its workflow. Advised to figure out why all of the solutions are not returned and find solution so that all of the solutions should be returned. Also to write tests for lambert so that to plan the implementation.

#### Goals

 - Understanding the flow of bivariate
 - Figuring out the problem for returning all solutions
 - Writing tests for lambert 

#### Pull Requests to review (if any): 
- None yet

### Meeting #02 (Week 1)
* Date: Sunday 2nd June, 2019
* Time: 11:30 AM - 12:30 PM (IST)
* Attendees: Jogi Miglani, Yathartha Joshi, Amit Kumar

#### Minutes of Meeting:
- Discussion on code of [# 16890](https://github.com/sympy/sympy/pull/16890)

Amit requested changes at the pull request to describe the problem in detail and describe the plan more briefly. And more discussion was there on various test cases.

- Proof Of Correctness

As my solution to the problem was based on some heuristics so it is necessary to give proof of correctness.

#### Goals

 - Proof of Correctness and changes in pull request
 - Writing tests for modular equations

#### Pull Requests to review (if any): 
- [# 16890](https://github.com/sympy/sympy/pull/16890)

### Meeting #03 (Week 2)
* Date: Saturday 8th June, 2019
* Time: 12:00 - 01:00 PM (IST)
* Attendees: Jogi Miglani, Yathartha Joshi, Amit Kumar, Harsh Gupta

#### Minutes of Meeting:
- Changing the plan of [# 16890](https://github.com/sympy/sympy/pull/16890)

Previously implemented approach was not very accurate. So Amit and Yathartha requested 
to change the plan and solve the problem of lambert by considering the even degrees
which results in more than one equation.

Harsh also provided his opinion on whatever we were going to implement that 
everything should be well documented and strategised.

#### Goals

 - Implementing new plan
 - Proof of correctness of new plan

#### Pull Requests to review (if any): 
- [# 16890](https://github.com/sympy/sympy/pull/16890)
- [# 16976](https://github.com/sympy/sympy/pull/16976)

### Meeting #04 (Week 3)
* Date: Sunday 16th June, 2019
* Time: 12:00 - 01:00 PM (IST)
* Attendees: Jogi Miglani, Yathartha Joshi, Amit Kumar, Shekhar Prasad Rajak

#### Minutes of Meeting:
- Discussing the code of [# 16890](https://github.com/sympy/sympy/pull/16890)

In this meeting mainly it was discussed to improve the code quality and make routine of independent working code.

- Code Quality
Every programmer should master this skill to write a good quality code. Everything from naming, documentation to make routines includes in this skill.

And it comes that a new feature in polytools is required named `power_list` to return powers of symbols present in an expression. An approach I will be impelementing this week.

#### Goals

 - Implementing `power_list`
 - Code quality

#### Pull Requests to review (if any): 
- [# 16890](https://github.com/sympy/sympy/pull/16890)
- [# 16976](https://github.com/sympy/sympy/pull/16976)

### Meeting #05 (Week 4)
* Date: Sunday 22th June, 2019
* Time: 12:30 - 01:30 PM (IST)
* Attendees: Jogi Miglani, Yathartha Joshi

#### Minutes of Meeting:
- Discussing previous week's progress

In the previous week many things happened very suddenly. In the starting of the
week it was decided that we had to create a function `power_list` which could
return powers. So I thought to create this type of function as a new feature in
this PR [#17043](https://github.com/sympy/sympy/pull/17043).
But as @jksoum and @smichr advised that this function can act as
helper function in `bivariate` itself so it was decided to make it as helper
function there. And we discussed the code for handling modular equations also.

#### Next week goals

* Implementing and get plan for defining imageset union

As per the timeline we decided that Imageset Union should be defined first rather
than code for handling nested trigonometric equation solver. So according to
timeline this week goes for discussion and getting plan for implementing imageset
union. A PR [#17079](https://github.com/sympy/sympy/pull/17079) is also started
based on fundamental approach to solve the problem.

* Getting merge Lambert Solver

Most of the work had been done only a little improvement is to be done in `power_list`
function. Hope it gets merged by this week.

#### Pull Requests to review (if any): 
- [# 16890](https://github.com/sympy/sympy/pull/16890)
- [# 16976](https://github.com/sympy/sympy/pull/16976)

### Meeting #06 (Week 5)
* Date: Saturday 29th June, 2019
* Time: 11:30 - 12:30 PM (IST)
* Attendees: Jogi Miglani, Yathartha Joshi, Amit Kumar

#### Minutes of Meeting:
- Discussing previous week's progress

Mentors suggested me to work upon the code improvements and documentation improvement. And make it more readable to user. Although somehow @smichr had some doubts on the logic that we were implementing. Although a lot of progress has been there. So I decided to create and discussion for thinking new logic for implementing Lambert all solutions and work on the current PR as goes on.

#### Next week goals
* Improving existing PR for Lambert
The main improvement left is of Documentation and code readability.

* Improving _solve_modular PR also.

* If time left then find plan for Imageset Union.

#### Pull Requests to review (if any): 
- [# 16890](https://github.com/sympy/sympy/pull/16890)
- [# 16976](https://github.com/sympy/sympy/pull/16976)

### Meeting #07 (Week 6)
* Date: Sunday 7th July, 2019
* Time: 1:45 - 2:45 PM (IST)
* Attendees: Jogi Miglani, Yathartha Joshi, Amit Kumar

#### Minutes of Meeting:
- Discussing previous week's progress

In this meeting both the mentors were convinced by the code for Lambert’s. And few modifications in documentation and code clean up were suggested by them. In this week the whole idea of power_list was droppped because @smichr suggested code for replacing the symbol more targetted as we wanted by which the whole code was improved. And it was decided to work upon on _solve_modular mainly now onwards.

#### Next week goals
* Getting merge existing PR for Lambert

* Work upon _solve_modular PR

* If time left then find plan for Imageset Union.

#### Pull Requests to review (if any): 
- [# 16890](https://github.com/sympy/sympy/pull/16890)
- [# 16976](https://github.com/sympy/sympy/pull/16976)