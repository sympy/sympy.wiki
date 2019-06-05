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