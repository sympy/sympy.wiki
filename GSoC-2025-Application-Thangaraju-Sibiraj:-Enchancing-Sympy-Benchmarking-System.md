GSoC 2025 Application Thangaraju Sibiraj: Enchancing Sympy Benchmarking System
=========================



Title: Enchancing Sympy Benchmarking  System (175 hours) (Medium Sized)
-----

### Table of Contents:

1. [Me the person](#me-the-person)  
2. [Programming, Projects, Sympy and Github experience ](#programming-projects-sympy-and-github-experience)  
3. [My Project](#my-project)  
4. [Timeline](#timeline)  
5. [Time Commitment](#time-commitment)  
6. [Patch Requirement](#patch-requirement)
7. [References](#references)



Me the person
------------------

| **Heading**        | **Details**                                                  |
| ------------------ | ------------------------------------------------------------ |
| **Name**           | Thangaraju Sibiraj                                           |
| **Email**          | [sibiraj.thangaraju@gmail.com](mailto:sibiraj.thangaraju@gmail.com) |
| **University**     | [Nanyang Technological University (NTU), Singapore](https://www.ntu.edu.sg) |
| **Github profile** | [t-sibiraj](https://github.com/t-sibiraj)                    |
| **Location**       | Singapore                                                    |
| **Time zone**      | SGT (UTC +08:00)                                             |
| **Short Bio**      | I’m a freshman Computer Science major and I’ve been coding in Python since 2020. Before that, I worked with C and JavaScript. Recently, I’ve started learning about cross-platform mobile app development and full-stack web development. |



Programming, Projects, Sympy and Github experience 
------------------

**Development Environment:** I primarily develop on macOS, using VS Code and PyCharm. I like VS Code for its versatility and extensions, and PyCharm for its robust Python tooling.

**Python and Project Expirience:** Since 2020, I’ve been programming in Python, along with experience in C and JavaScript. Over the past year, I’ve been deeply involved in a professional project where I translated complex trading algorithms into Pine Script for TradingView. More significantly, I designed a serverless auto-execution trading system for Binance, using AWS Lambda, DynamoDB, and REST APIs to manage real-time trades with minimal latency. With customer funds at stake, system reliability was non-negotiable, I had to implement rigorous testing, pre-deployment checks, and rollback mechanisms. This experience taught me the value of automated performance monitoring and reliability, which directly aligns with the goals of improving SymPy’s benchmarking infrastructure.

Previously, while serving in the Singapore Army, I built internal tools like smart trackers to monitor inventory and equipment servicing

**Sympy Experience:** Since August 2024, I’ve used SymPy and SciPy extensively for coursework in Linear Algebra, Calculus, Statistics, and Probability. One standout SymPy feature I rely on is symbolic integration, which helps me verify complex solutions exactly something numerical libraries like NumPy or SciPy can’t do. This has greatly enhanced my understanding of mathematical concepts. Also, equation solving with solve() comes in handy many times while I work on my tutorial questions, as I don’t have to use a calculator or look for one

**Git Experience:** I’m also comfortable with Git, which I’ve used since 2021 for personal and professional projects, including CI/CD workflows and open-source contributions.

My background in building robust, test-driven systems, combined with my knowledge of symbolic computation, positions me well to contribute meaningfully to SymPy’s benchmarking improvements.



My Project:
--------------------

This project aims to improve SymPy’s system for performance monitoring. While SymPy is a powerful library for symbolic mathematics, performance regressions can go unnoticed due to a fragmented benchmarking system. Benchmarks are scattered across both the [main SymPy repository](https://github.com/sympy/sympy) and the [sympy_benchmarks](https://github.com/sympy/sympy_benchmarks) repo, and are not consistently run. Automated alerts for slowdowns are rare, and results are hosted informally by individual contributors, such as [here](http://hera.physchem.kth.se/~sympy_asv) and [here](http://www.moorepants.info/misc/sympy-asv/).This proposal aims to:

- Move benchmarks from the sympy repo to the sympy_benchmarks repo and convert to asv format
- Add new benchmarks as needed (If I have any additional time left)
- Make improvements to SymPy to improve performance issues found throughout the project.
- Set up automatic ASV benchmarking on a dedicated machine or hosted environment, in collaboration with the community.
- Improve the current GitHub Actions workflow, which runs benchmarks but does not yet summarize results as PR comments forcing reviewers to manually download logs and and add features that help detect and warn about performance regressions.

As I already mentioned I chose this project because of my experience designing a real-time trading system for Binance, where performance and correctness were mission-critical. With customer funds at stake, I developed strict pre-deployment checks and testing pipelines to catch issues early, an approach that aligns well with SymPy’s need for automatic performance monitoring and early detection of slowdowns.

I’ve been writing Python since 2020 and am skilled with performance tools like cProfile, and line_profiler. I’ve worked with GitHub Actions, AWS, and automated test frameworks like pytest. I also use SymPy and SciPy regularly in my university courses, particularly for symbolic integration and equation solving where SymPy’s capabilities clearly surpass numeric libraries.

Although SymPy already uses asv, the benchmarking system is fragmented. Many files remain in module-specific benchmarks/ folders in the core repo and are not integrated into the unified suite. Automated checks on pull requests are inconsistent, and benchmark results are not concisely displayed on the pull request itself. This project will migrate existing benchmarks, expand them, and make performance tracking moer tightly into SymPy’s CI process.

Several open SymPy issues highlight performance problems that could have been detected early with proper benchmarking. For example, performance regressions are evident in [#25448](https://github.com/sympy/sympy/issues/25448), [#27808](https://github.com/sympy/sympy/issues/27808), and [#27050](https://github.com/sympy/sympy/issues/27050). Issues like [#27624](https://github.com/sympy/sympy/issues/27624), [#26798](https://github.com/sympy/sympy/issues/26798), [#25302](https://github.com/sympy/sympy/issues/25302), [#25241](https://github.com/sympy/sympy/issues/25241), [#25032](https://github.com/sympy/sympy/issues/25032), [#25920](https://github.com/sympy/sympy/issues/25920), and [#27853](https://github.com/sympy/sympy/issues/27853) stem from poor scaling with large input sizes. Others, such as [#27458](https://github.com/sympy/sympy/issues/27458), [#25746](https://github.com/sympy/sympy/issues/25746), [#26100](https://github.com/sympy/sympy/issues/26100), [#27008](https://github.com/sympy/sympy/issues/27008), [#26076](https://github.com/sympy/sympy/issues/26076), [#27467](https://github.com/sympy/sympy/issues/27467), and [#27250](https://github.com/sympy/sympy/issues/27250), reflect algorithmic inefficiencies.  This project will help detect and prevent these problems earlier.



Timeline:
--------------------

| **Timeline** | **Dates**               | **What I’ll Do**                                             | **Planned Pull Requests**                                  |
| ------------ | ----------------------- | ------------------------------------------------------------ | ---------------------------------------------------------- |
| Week 0       | May 8 – June 1          | Finalized benchmark migration plan and discussed how PR summaries and regression alerts should look. Decided on new benchmark categories to add. | —                                                          |
| Weeks 1–2    | June 2 – June 15        | Moved benchmarks from the main SymPy repo to `sympy_benchmarks` and converted them to ASV format. | Migrate existing benchmarks                                |
| Weeks 3–4    | June 16 – June 29       | Added missing benchmarks (e.g. assumptions, stats, number theory, simplify, printing). | Add new/missing benchmarks                                 |
| Weeks 5–6    | June 30 – July 13       | Tested ASV locally and in GitHub Actions                     | Benchmark fixes and fully migrated and expanded benchmarks |
| Mid          | July 14 - July 18       | Midterm Evaluation                                           | —                                                          |
| Week 7       | July 19 – July 27       | Set up prototype for hosted ASV benchmarking. Wrote setup instructions. | Hosted benchmark runner setup (Delivarable)                |
| Weeks 8–9    | July 28 – August 10     | Parsed ASV results and created markdown summaries for GitHub PR comments. | Scripts for formatting benchmark results in PR comments    |
| Weeks 10–11  | August 11 – August 24   | Automatically post benchmark results as PR comments and detect performance regressions. | PR comment bot and regression detection                    |
| Week 12      | August 24 – September 1 | Clean up code, write documentation, and submit final report. | Final PR with all features + contributor guide             |

### Week 0: Community Bonding Period

**Goal: Clarify and consult on which benchmarks need to be moved and how performance warnings and summaries should be displayedso that coding can proceed smoothly during the implementation phase.**

- Engage with mentors and organization members.
- Discuss which benchmarks should be moved from the main SymPy repository to the sympy_benchmarks repository.
- Identify which new benchmark categories are currently missing and should be added.
- Consult with mentors about whether a dedicated benchmarking environment (e.g. a community server, GitHub-hosted runner, or cloud VM) is needed.
- Discuss with mentors the desired format and content of performance summary and warning messages for PRs.

### Week 1-2: Migration of benchmarks from the sympy repo to the sympy_benchmarks repo and convert to asv format

- Convert the following benchmark files to ASV format and move them to the sympy_benchmarks repository:

  | **Module**                       | **Benchmark Files**                                          |
  | -------------------------------- | ------------------------------------------------------------ |
  | benchmarks/                      | bench_discrete_log.py, bench_meijerint.py, bench_symbench.py |
  | core/benchmarks/                 | bench_arit.py, bench_assumptions.py, bench_basic.py, bench_expand.py, bench_numbers.py, bench_sympify.py |
  | functions/elementary/benchmarks/ | bench_exp.py                                                 |
  | functions/special/benchmarks/    | bench_special.py                                             |
  | integrals/benchmarks/            | bench_integrate.py, bench_trigintegrate.py                   |
  | matrices/benchmarks/             | bench_matrix.py                                              |
  | polys/benchmarks/                | bench_galoispolys.py, bench_groebnertools.py, bench_solvers.py |
  | series/benchmarks/               | bench_limit.py, bench_order.py                               |
  | solvers/benchmarks/              | bench_solvers.py                                             |

- Test and verify that the migrated benchmarks run as intended.

- Confirm with mentors which additional benchmarks should be added next.

### Week 3 - 4: Add missing benchmarks if needed

- After mentor consultation, implement benchmarks for the following new categories:

  #### New Benchamarks Categories:

  | **Category**  | **Potential Benchmarks That Could Be Added**                 |
  | ------------- | ------------------------------------------------------------ |
  | Assumptions   | `ask()`, `refine()`, assumption queries like `Q.positive`, `Q.integer`, etc., logical inference |
  | Statistics    | `E()`, `P()`, sampling, random variable creation (`Normal`, `Uniform`, `Poisson`, etc.) |
  | Number Theory | isprime, nextprime, primerange, factorint , divisors , divisor count , mod_inverse |
  | Sets          | Set operations: `Union`, `Intersection`, `Complement`, `Disjoint`, `Subset`, etc. |
  | Series        | `series()`, `limit()`, `O()` object creation, series expansions, order estimation, limit-based expansions |
  | Printing      | `latex()`, `pretty()`, `srepr()`, `str()`, `mathml()`, `dotprint()`, `ccode()` |
  | Tensor        | Tnesor addtion, contraction and Array reshaping              |

The above list is not exhaustive and additional benchmarks may also include simplification (simplify(), trigsimp(), powsimp()), or input types for sympify() (strings, lists, numbers). These will be finalized in consultation with mentors.

####       Missing Additonal Benchmarks in already existing ones

| **Category** | **Additional Benchmark Suggestions**                         |
| ------------ | ------------------------------------------------------------ |
| Core         | Symbol creation, number type ops, equality checks            |
| Solvers      | linsolve, solve_poly_system, inequalities, transcendental eqs |
| Integrals    | trigintegrate, heurisch, definite/multiple/inverse integrals |
| Matrices     | Creation, QR/SVD, rref, nullspace, det methods, sparse vs. dense |
| Polys        | Groebner bases , factor(factor(), factor_list()), resultants , Arthmetic operations like (f +g, f*g , f % g) |
| Logic        | simplify_logic, to_CNF/DNF, Boolean ops                      |
| Geometry     | Operations like intersection finding between different entity types, distance calculations (point-line, line-line, etc.), geometric transformations (rotate, scale, translate). |
| Physics      | Vector, quantum, continuum mechanics, optics                 |

### **Week 5 - 6**: **ASV Integration & Testing**

- Set up ASV benchmarking locally and in CI (e.g. GitHub Actions).
- Test and debug benchmark execution across environments.
- Validate that results are stable and reproducible.
- Start discussions with the community about hosting options for automated runs (e.g. self-hosted runners or external services).

### Week 7: Setting Up Dedicated ASV Benchmarking Environment

- Work with maintainers to decide on a hosted benchmarking setup.
- Prototype a dedicated ASV environment to run periodic benchmarks on consistent hardware (outside of GitHub Actions CI runners).
- Run baseline benchmarks and compare them against GitHub Actions results to measure consistency.
- Document setup steps in the repo for long-term reproducibility.

#### **Weeks 8–11: Improving GitHub Actions Benchmark Workflow**

Goal: Make benchmark results visible, understandable, and actionable on PRs.

##### **Week 8: ASV Integration & Result Processing**

- Analyze the existing GitHub Actions setup (asv.conf.actions.json, run_benchmarks.sh, etc.).
- Parse output from benchmark comparison artifacts (pr_vs_master.txt, pr_vs_master_changed.txt) and convert them into structured data
- Build Python scripts or GitHub Actions steps to extract key changes (e.g. 1.5x slowdown or speedup)

##### **Week 9: Generate Benchmark Summary**

- Create a clean Markdown report format that works well in GitHub comments:
  - Summary tables with benchmarks sorted by slowdown/improvement.
  - Highlight regressions exceeding a configurable threshold (e.g. 1.5x or 2x).
  - Link to full .txt artifacts for deeper inspection.
- Validate formatting across different benchmark results (with and without changes).

##### **Week 10- 11: Auto-Post Benchmark Summary as PR Comment and Regression Alert Mechanism**

- Collect feedback from maintainers on alert format and thresholds.
- Use GitHub Actions + REST API to post the summary comment on PRs.
- Messages like No performace regression deteced or Regression detected in symopy.core.xxxx wherer revenant
- Add logic to replace/update old benchmark comments if the PR is updated with new commits.
- Implement GitHub Checks or labels to mark PRs with performance regressions.
- Make thresholds configurable in the CI configuration or via .asvconfig

#### **Week 12: Final Wrap-Up**

- Polish and clean up code.
- Write setup and usage documentation for maintainers and future contributors.
- Submit final GSoC report and pull requests for benchmarking infrastructure improvements.

**If I have any time left, I will work on improving SymPy by addressing performance issues discovered during the project.**

Time Commitment:
--------------------

Since this is a medium-sized project, I can devote roughly 15 hours per week over the 12-week period (a total of around 180 hours). As the 12 weeks fall during my summer break, I’ll have the flexibility to put in additional hours if needed. Time is not an issue for me the 180-hour estimate is just a baseline. I’m committed to putting in the necessary time each week to complete my tasks and stay on track with the project timeline.

Patch requirement
-----------------

One of my pull requests is in its final review stage all the required code is completed, and I’m just waiting for the maintainer’s input on whether to remove a specific test case. Although I only discovered this program recently during the start of March, I’ve already submitted four PRs and participated in several issue discussions. All my PRs are error  and conflict free, have passed all checks, and are ready to be merged just waiitng for the maintainers to take a look expect the Draft or WIP ones.

#### Pull Requests

- Merged - [Add Sphinx hyperlinks for missing function references in basic_operations.rst and calculus.rst #27722](https://github.com/sympy/sympy/pull/27722)

- Merged - [Fix unit conversion for custom quantities with non-SI reference units (e.g. ft²)#27821](https://github.com/sympy/sympy/pull/27821)

- Open – Hopefully will be merged soon - [Handle sum from -∞ to k in eval_sum_residue #27827](https://github.com/sympy/sympy/pull/27827)

- Open - [Add hamburger button for larger screen sizes and make the sidebar collapsable #2794](https://github.com/sympy/sympy/pull/27944)

- Closed - [Deprecate and replace internal usage of gcd in Rational](https://github.com/sympy/sympy/pull/27916)
  
**Draft or WIP Pull Requests**

- Open - Draft or WIP - [Add missing sphinx hyperlinks for functions and classes in the intro tutorial pages #27915](https://github.com/sympy/sympy/pull/27915)

  

#### Issues in which I have participated in discussions:

- [Rational.__eq__ results rely on gcd kwarg. #27814](https://github.com/sympy/sympy/issues/27814)
- [sympy.init_printing(order='lex') causes IPython.display.display(sympy.S('1/2')) to run indefinitely #27822](https://github.com/sympy/sympy/issues/27822) 
- [Feature request: hyperlink functions in the tutorials #27621](https://github.com/sympy/sympy/issues/27621)
- [`(sqrt(x) >= 0).refine(Q.real(sqrt(x)))` should be true #27750](https://github.com/sympy/sympy/issues/27750)

## References:

https://github.com/sympy/sympy/wiki/GSoC-Ideas#benchmarks-and-performance

https://www.moorepants.info/misc/sympy-asv/

http://hera.physchem.kth.se/~sympy_asv

https://github.com/sympy/sympy_benchmarks

https://github.com/sympy/sympy

https://github.com/sympy/sympy/wiki/GSoC-Application-Template