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