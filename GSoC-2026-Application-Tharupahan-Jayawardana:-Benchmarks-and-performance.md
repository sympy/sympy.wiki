# Benchmarks and Performance
 
## Table of Contents
 
1. [About](#about)
2. [Personal Links](#personal-links)
3. [Programming Background](#programming-background)
4. [Why I Chose This Project](#why-i-chose-this-project)
5. [What Other People Have Done](#what-other-people-have-done)
6. [My Qualifications](#my-qualifications)
7. [Time Commitment](#time-commitment)
8. [Project Brief](#project-brief)
9. [Project Plan](#project-plan)
10. [Previous SymPy Contributions](#previous-sympy-contributions)
11. [AI Usage](#ai-usage)
12. [References](#references)
 
---
 
## About
 
**Name:** Tharupahan Jayawardana  
**University:** University of Moratuwa, Sri Lanka  
**Degree:** BSc (Hons) in Computer Science and Engineering  
 
**Bio:** I'm a second year Computer Science and Engineering undergraduate at the University of Moratuwa, Sri Lanka. I have worked as a software engineering intern at Tecxa (Pvt) Ltd, contributing to the Sri Lanka Fintech Summit '26 Official Web App. I have also worked as an undergraduate research assistant at North Carolina State University (remote), contributing to DNATrace, a high performance bioinformatics library for DNA based data storage. I've been contributing to open source for a while now. My contributions include SymPy, Zulip, OWASP Foundation, WSO2, and a few other organizations.
 
---
 
## Personal Links
 
- **Email:** tharupahanjayawardana@gmail.com
- **GitHub:** [https://github.com/tharu-jwd](https://github.com/tharu-jwd)
- **LinkedIn:** [https://www.linkedin.com/in/tharupahan-jayawardana](https://www.linkedin.com/in/tharupahan-jayawardana)
- **Personal Website:** [https://www.tharu-jwd.dev](https://www.tharu-jwd.dev)
- **Blog:** [https://www.tharu-jwd.dev/blog](https://www.tharu-jwd.dev/blog)
 
---
 
## Programming Background
 
### 1. Platform and editor
 
I develop on macOS using VSCode. For me, it works well with Python and JavaScript without needing to switch between tools.
 
### 2. Programming experience
 
A project I'm proud of is Sri Lanka Fintech Summit '26 web application. The platform aims to bring over 2000+ global finance leaders to drive Sri Lanka's digital economy. I contributed to the backend with FastAPI as a software engineering intern.
 
The DNATrace project was kind of challenging. I had to create a C++ backend for hamming distance calculation and bridge it to the main python implementation using pybind11. In the end, I was able to achieve a 7.5x average speedup in processing. It taught me a lot about performance bottlenecks.
 
### 3. Python experience
 
I've been using Python for about two years for backend development and data processing. My favorite Python feature is list comprehensions. They make the idea clear in a way that a for loop doesn't. In lot of other languages we need to write several lines to transform a list. In Python, it's just one line.
 
The most advanced Python feature I've used is abstract base classes. I came across this when working on SymPy's assumptions module. Each refine handler needs to follow a consistent interface to plug into the refine system and abstract base classes are what enforce that.
 
### 4. Favorite SymPy feature
 
It's the `refine()` system for me. I worked on it in my PRs. I can take a symbolic expression and simplify it given assumptions about the variables, without evaluating numerically. For example, this is how it works after my [PR #29325](https://github.com/sympy/sympy/pull/29325):
 
```python
from sympy import refine, Heaviside, Symbol, Q
 
x = Symbol('x')
refine(Heaviside(x), Q.positive(x))  # 1
refine(Heaviside(x), Q.negative(x))  # 0
refine(Heaviside(x), Q.zero(x))      # 1/2
```
 
### 5. Version control
 
I use Git and GitHub daily. I'm comfortable with branching, rebasing, and the usual PR workflow. All my open source contributions have gone through pull requests.
 
---
 
## Why I Chose This Project
 
I did a computer hardware performance benchmarking project at university in semester 2, working with Geekbench, Cinebench, and Novabench. That gave me exposure to both the practical and theoretical side of performance measurement. This project feels like a good way to expand that knowledge into the software side, which is something I've been wanting to do properly. I also like that the scope is well defined. And I like it's more of an engineering problem, not a research one.
 
My two existing PRs in sympy gave me a good introduction to the codebase. The PR reviewal process was smooth and the maintainers were responsive, which made me want to go deeper into the project.
 
---
 
## What Other People Have Done
 
Prior work includes these.
 
- [Issue #18097](https://github.com/sympy/sympy/issues/18097) in the main SymPy repo has been open since 2019 questioning benchmark code in the main repo. Maintainers have agreed that everything should move to sympy_benchmarks, but it hasn't happened yet.
- [PR #10](https://github.com/sympy/sympy_benchmarks/pull/10) in sympy_benchmarks (2018) attempted to migrate `bench_meijerint` and `bench_symbench` but was closed without merging.
- [PR #125](https://github.com/sympy/sympy_benchmarks/pull/125) (March 2026) adds series and limit benchmarks.
- [Issue #111](https://github.com/sympy/sympy_benchmarks/issues/111) raised an important technical problem: ASV's warm-cache timing produces misleading results for SymPy due to internal caching, affecting benchmarks like `bench_limit` and `bench_sympify`.
- [Issue #21374](https://github.com/sympy/sympy/issues/21374) tracks the problems with GitHub actions bot.
 
---
 
## My Qualifications
 
I have previously built a CI/CD pipeline with GitHub Actions to automate the deployment of an event RSVP platform to AWS EC2. Also I have created an automated stock data collection pipeline using a CRON job with GitHub Actions. I hope these experiences would help me in the infrastructure side of this project including fixing CI, writing GitHub Actions workflow, and setting up automated benchmarking.
 
The benchmarking side connects to my previous university work on performance measurement. And I'm already somewhat familiar with the SymPy codebase through my PR work.
 
---
 
## Time Commitment
 
I plan to invest 20 - 25 hours per week during the GSoC period for this project. I have no vacations or exams planned over the summer that would affect my availability.
 
---
 
## Project Brief
 
**Project Size:** 350 hours (Large)
 
### What I want to achieve
 
My goal is to fix SymPy's benchmarking infrastructure.
 
Right now, benchmark code is scattered across sympy and sympy_benchmarks. There's a GitHub Actions bot that is unreliable. There's no continuous system to catch performance regressions before they merge.
 
By the end of the project I plan to consolidate all existing benchmarks in sympy_benchmarks, new benchmarks covering uncovered modules, a working CI bot, and performance fixes identified and submitted to sympy.
 
### What's already in sympy_benchmarks
 
The repo currently has 20 benchmark files covering core arithmetic, differentiation, CSE, ODE solving, integration, lambdify, matrices, mechanics, polynomials, printing, solving, and summation.
 
### What's missing
 
These 16 files exist in sympy but have no corresponding benchmarks in sympy_benchmarks.
 
| File | What it covers |
|------|----------------|
| `bench_sympify` | Converting integers/symbol objects to SymPy expressions |
| `bench_basic` | Basic expression construction and manipulation |
| `bench_numbers` | Integer/Rational arithmetic, igcd, integer_nthroot |
| `bench_exp` | Substitution into exponential expressions |
| `bench_special` | Spherical harmonic construction (Ynm) |
| `bench_trigintegrate` | Trigonometric integration |
| `bench_groebnertools` | Groebner basis computation for graph vertex coloring problems |
| `bench_galoispolys` | Polynomial factoring over Galois fields |
| `bench_discrete_log` | Discrete logarithm algorithms |
| `bench_limit` | Computing limits of expressions |
| `bench_order` | Series order term handling with large add expressions |
| `bench_solvers` (polys) | Solving large dense linear systems |
| `bench_solvers` (solvers) | solve_linear_system on a trivial 8x8 identity system |
| `bench_matrix` | Matrix element access, slicing, and zero matrix construction |
| `bench_meijerint` | Meijer G-function integration and integral transforms |
| `bench_symbench` | General symbolic computation |
 
There's a closed [PR #10](https://github.com/sympy/sympy_benchmarks/pull/10) from 2018 that attempted `bench_meijerint` and `bench_symbench`, but was never merged which I think is worth resurrecting. [PR #125](https://github.com/sympy/sympy_benchmarks/pull/125) already covers `bench_limit` and `bench_order` so I think better leave those alone.
 
---
 
## Project Plan
 
### Timeline
 
| Week | Work |
|------|------|
| 1 - 2 | Migrate `bench_basic`, `bench_exp`, `bench_sympify` (with cache fix) |
| 3 - 4 | Migrate `bench_special`, `bench_trigintegrate`, `bench_groebnertools` |
| 5 | Migrate `bench_galoispolys`, `bench_discrete_log`, resurrect PR #10 |
| 6 - 7 | New benchmarks: simplify, parsing |
| 8 - 9 | New benchmarks: assumptions, combinatorics, ntheory |
| 10 - 11 | Fix GitHub Actions bot, improve PR reporting |
| 12 | Continuous benchmarking setup, contributor docs |
| 13 - 14 | Profile, find bottlenecks, submit performance fixes |
 
### Phase 1 - Migration (Weeks 1 - 5)
 
I hope to migrate all 9 unaddressed files to sympy_benchmarks in ASV format. For operations affected by the caching issue in [#111](https://github.com/sympy/sympy_benchmarks/issues/111), I'll ensure that setup methods will explicitly clear relevant caches before each run.
 
[PR #126](https://github.com/sympy/sympy_benchmarks/pull/126) already covers `bench_numbers`. The remaining tasks are as follows.
 
- `bench_sympify` - needs cache clearing
- `bench_basic`, `bench_exp`, `bench_trigintegrate`, `bench_groebnertools`, `bench_galoispolys`, `bench_discrete_log` - straightforward migrations
- `bench_special` (Ynm) - needs cache clearing
- Resurrect [PR #10](https://github.com/sympy/sympy_benchmarks/pull/10) for `bench_meijerint` and `bench_symbench`
 
### Phase 2 - New Benchmarks (Weeks 6 - 9)
 
I'm gonna write benchmarks for areas with no coverage. Each will be justified by a known slow operation in the issue tracker or by profiling real SymPy workloads.
 
- `assumptions.py` - benchmark the new vs old assumptions system
- `simplify.py` - `simplify()`, `trigsimp()`, `radsimp()` on various expression types
- `parsing.py` - `parse_expr()`, LaTeX parser performance
- `combinatorics.py` - permutation groups, combinatorial functions
- `ntheory.py` - `factorint`, `isprime`, `totient`
 
### Phase 3 - Infrastructure (Weeks 10 - 12)
 
The GitHub Actions bot that posts ASV results to PRs is unreliable and gives hard to read output. I'll fix the workflow ([issue #21374](https://github.com/sympy/sympy/issues/21374)) and reformat the output to a clean markdown table showing only regressions above a threshold (something like: >10% slowdown). I'll write contributor documentation covering how to add a new benchmark, run ASV locally, and interpret results as well.
 
### Phase 4 - Performance Fixes (Weeks 13 - 14)
 
Using benchmarks from Phases 1 and 2, I'll profile the slowest operations, trace the bottlenecks, and submit targeted fixes to the sympy with before/after ASV comparisons.
 
### Pull Requests
 
I will submit each benchmark migration as a PR. Same for Phase 2, one PR per module. For Phase 3, the bot fix and the documentation will be separate PRs. Performance fixes in Phase 4 will each go into sympy as individual PRs with before and after ASV outputs.
 
---
 
## Previous SymPy Contributions
 
- [sympy/sympy #29325](https://github.com/sympy/sympy/pull/29325) (merged) - Added a `refine_Heaviside` handler to the assumptions module, enabling `refine()` to simplify Heaviside function.
- [sympy/sympy #29324](https://github.com/sympy/sympy/pull/29324) (open) - Added `refine_tan_cot` handler for `tan` and `cot` in the assumptions module, same way as the existing `refine_sin_cos` handler.
- [sympy/sympy_benchmarks #126](https://github.com/sympy/sympy_benchmarks/pull/126) (open) - Migrated `bench_numbers` from sympy to sympy_benchmarks in ASV format.
 
---
 
## AI Usage
 
I used AI to explore the codebase to track benchmark files scattered across the repo. Also I got help from AI to plan out the project phases and the timeline. No AI was used for writing the proposal or code contributions in the mentioned PRs.
 
---
 
## References
 
- [Issue #18097](https://github.com/sympy/sympy/issues/18097)
- [Issue #111](https://github.com/sympy/sympy_benchmarks/issues/111)
- [Issue #21374](https://github.com/sympy/sympy/issues/21374)
- [PR #126](https://github.com/sympy/sympy_benchmarks/pull/126)
- [PR #29324](https://github.com/sympy/sympy/pull/29324)
- [PR #29325](https://github.com/sympy/sympy/pull/29325)