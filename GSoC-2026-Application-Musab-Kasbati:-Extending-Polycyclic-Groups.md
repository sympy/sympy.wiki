# Extending Polycyclic Group Functionality

**GSoC 2026 Application · Medium Project (175 hours)**

---

## Table of Contents
- [About Me](#about-me)
  - [Me, the Person](#me-the-person)
  - [Me, the Programmer](#me-the-programmer)

- [Patch Requirement](#patch-requirement)

- [The Project](#the-project)
  - [Abstract](#abstract)
  - [Implementation Details](#implementation-details)

- [Proposed Timeline](#proposed-timeline)
- [Working Hours](#working-hours)
- [References](#references)


## About Me

### Me, the Person
Heading | Details
--------|--------
**Name**                  |   Musab Kasbati
**University**            |   [Habib University](https://habib.edu.pk/)
**Major**                 |   Computer Science
**Email**                 |   musab16000@gmail.com, musab.kas@gmail.com 
**GitHub/Gitter**         |   [musabkas](https://github.com/musabkas/)
**Timezone**              |   UTC+5:00 (Asia/Karachi)

Hello Sympy maintainers! My name is Musab Kasbati and I am a Pakistani Computer Science Undergraduate, with a Minor in Mathematics, currently in my 4th year at Habib University. I got into Computer Science for my love of Maths (which pushed me to qualify for the [International Mathematics Olympiad in 2021](https://www.imo-official.org/participant_r.aspx?id=31307) - though my performance wasn't particularly remarkable :/), and my love of puzzles (so I really love [competitive programming](https://codeforces.com/profile/Musab1Blaser), with my proudest achievement being my 128th rank in [Round 1 of the 2024 Meta Hacker Cup](https://www.facebook.com/codingcompetitions/hacker-cup/2024/round-1/scoreboard?start=127)). I also worked as a Distributed Algorithms research intern at [CISPA Helmholtz Center for Information Security](https://cispa.de/) under [Dr Sebastian Brandt](https://scbrandt.github.io/). 

### Me, the Programmer
I have been programming for quite a while now, with my first interests being in game development around 8 years ago (yikes - I am pretty bad at this for the time I have had, but here is a [blog](https://musab1blaser.wordpress.com/) from those days). Nowadays, I mainly work with Python and C++ and prefer VS Code as my main editor due to how many extensions exist for it. I have started using Vim Keybindings so the nerdier amongst my friends accept me. I have also been dabbling in open-source recently, with my main exposure being Hacktoberfest where I managed to complete 6 PRs (mostly in the domain of [Robotics](https://github.com/AtsushiSakai/PythonRobotics/pull/1293) and [Probabilistic Graphical Models](https://github.com/pgmpy/pgmpy/pull/2389) - very grateful to the electives in my university) and received a [super-contributor badge](https://www.holopin.io/@musab1blaser#) and a t-shirt that is still stuck in shipping.

My general interest in programming has been towards the Algorithms side, though I've recently been diving into AI and Data Science. While AI does make me anxious about my role in a future where a computer is smarter than me, it is something I am learning to make peace with it. In the meanwhile, the maths of machine learning has been quite fun to study - and a good starter for philosophical discussions on what exactly is an idea and what are emotions. 

My favorite project so far has been [Explorable Heap Selection](https://github.com/musabkas/Explorable-Heap-Selection) where a friend and I implemented an algorithm for an extremely abstracted search problem from an IPCO (International Conference on Integer Programming and Combinatorial Optimization) paper. Making sense of how the algorithm itself was working, and how the abstract problem actually applies to optimization through Integer Linear Programming (ILP), was quite a ride - especially considering that we did not study Linear Programming (let alone ILP) in our coursework. It is also the project which makes me excited to spend time here on the Sympy project (hopefully within, but potentially outside of GSOC).

My favorite Python feature definitely has to be list comprehension because it makes writing tiny scripts for minor tasks so easy and fun. Other than that, higher-order functions are fun to play around with - as such, decorators have been surprisingly useful. I am also fairly familiar with git, having used it for many course projects.

I am quite new to sympy. I really like how it handles pretty printing of equations. But I also like just how broad it is (I mean you guys have computational group theory!!!)
  
## Patch Requirement
1. **(Closed)** [PR #29121](https://github.com/sympy/sympy/pull/29121) Fixed failed dummy variable simplification in output of `trigsimplify` on expression with hyperbolics
2. **(Open)** [PR #29073](https://github.com/sympy/sympy/pull/29073) Fixed Nan on exponentiation of complex number substituted with 0

## The Project

### Abstract

The project builds upon the work of Divyanshu Thakur in the 2019 GSOC project on Polycyclic groups. Particularly, I will focus on the following, in order:
1. PCG -> Canonical PCG
2. Orbit-Stabilizer algorithm for Polycyclic Groups
3. Hall Subgroups


### Implementation Details

need to add..

## Proposed Timeline

### Community Bonding Period (May 1st - May 24th)
My exams would end by the 8th. This would give me good time to revise the literature and re-review the codebase if I am selected for the project, and possibly also get an early start on implementation.

#### PCG -> Canonical PCGS

**Week 1, 2 (May 25th - June 6th)**

- RREF for PCGs

**Week 3 (June 8th - June 13th)**

- Orbit Stabilizer core

**Week 4 (June 15th - June 20th)**

- Orbit Stabilizer documenting, testing

**Week 5 (June 22ndth - June 27th)**

- Hall Subgroups base

**Week 6, 7 (June 29th - July 11th)**

- Hall Subgroups core

**Week 8-10 (July 13th - August 1st)**

- Documentation, further testing, report drafting

**End of GSOC (August 3rd - August 24th)**

- Still available for discussion on PRs + Report submission

## Working Hours
- Pre-May 18: I will be available for online discussions, though I won't be able to commit more than 8 hours a week.
- May 18 - July 4th: 10am - 4pm UTC +5:00 from Mon-Sat with a 1 hour lunch break. (Max: 210 hours)
- July 6th - August 25th: 8pm - 11pm UTC +5:00 from Mon-Sat (Max: 126 hours).

While I do have more than 175 hours available, I may need a week off in between for travel. And I expect to start a full-time job in July so I did not want to go for a large project and risk being unable to complete my proposed targets.

*Note*: I will be available for meetings between 8pm - 11pm UTC +5:00 with maintainers during all months. If such a time does not work for my mentor, then alternative timings can be discussed.

## References

* [1] Derek F.Holt, Bettina Fick, Eamonn A.O'Brian. Handbook of Computational Group Theory.
* [2] [GAP reference manual](https://www.gap-system.org/Doc/manuals.html)
* [3] [Richard E Borcherds - Group Theory Lectures](https://www.youtube.com/playlist?list=PL8yHsr3EFj51pjBvvCPipgAT3SYpIiIsJ)
* [4] David S. Dummit, Richard M. Foote. Abstract Algebra. 3rd Edition, Wiley, 2004.
* [5] [Sympy Group Theory Ideas](https://github.com/sympy/sympy/wiki/GSoC-Ideas#group-theory)
