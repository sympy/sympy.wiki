# GSoC 2026 Application Borun Li: Improving Series Expansions & Limit Computations

***
## About

- **Name**: Borun Li
- **Bio**
    - Freshman at **Cornell University** pursuing a double major in Computer Science and Economics
    - 1-year experience building Python-powered projects and familiar with NumPy, Pandas, and scikit-learn
    - Interested in applying Mathematics to Computer Science
    - Timezone: UTC+8 (Beijing) from mid May to June; UTC-7 (San Francisco/PDT) from July to August

- **Contact**
    - Email
        - Personal Email: liborun0811@gmail.com
        - School Email: bl787@cornell.edu
    - Github: [borun-li](https://github.com/borun-li)
    - LinkedIn: [Borun Li](https://www.linkedin.com/in/borun-li-cs-econ/)
***

## Programming Experience

- **Prior Experience**
    - I use **Visual Studio Code** as my primary editor. Its syntax highlighting, integrated terminal, Git support, and extensive extension ecosystem make it easy to manage multiple projects and collaborate with other programmers.
    - Unlike many CS students, **my passion for programming began just last semester**. In the past, I was a social science and humanities student who loved to explore international relations, Chinese history, and political rights. I was always someone who emphasized logical reasoning and evidence-based argument. However, last semester, an introductory CS course showed me how rigorous computer science is and how helpful it can be when used wisely and appropriately.
    - In approximately half a year, I've created multiple Python-powered projects. I simplified the classic, stand-alone **Froggit** Game and created an automatic news aggregator: [NewsGPT-daily](https://github.com/borun-li/newsgpt-daily) that summarizes daily news in clean categories. While the **NewsGPT-daily** project was finished primarily with the help of Claude
    Code, this project has taught me **the structure of developing a full-stack project**.
    - To improve my programming skills, I'm currently working on a project named [**AI-Market-Engine**](https://github.com/borun-li/ai-market-engine) that tracks the frequency of AI-related keywords in news headlines and fetches tech (including software, chip, storage, and AI) companies' stock prices to analyze the correlation between keyword frequency and stock prices and apply ML models to predict future trends. While the project is still in progress, the current experience has greatly improved my ability to start a project from scratch.
    - My favorite Python feature is its **beginner-friendliness**. As someone who came to programming recently, Python's readable syntax let me focus on logic rather than on coding syntax. This simplicity has allowed me to explore more Python usages and further boost my interest in CS.
    - The most powerful Python library I've worked with is **Pandas**. It allows me to perform data cleaning, transformation, and analysis on structured datasets. In the **AI-Market-Engine** project, I used Pandas to process stock price data by filtering closing price and computing price differentials to calculate standard volatility and Parkinson volatility.


- **SymPy Experience**
    - My favorite SymPy feature is its ability to perform computations by treating an expression as a symbol object rather than a traditional Python variable, allowing me to perform complex calculations.

    Here's an example relevant to my proposed project: computing a limit involving a piecewise function:

    ```python
    from sympy import symbols, Piecewise, limit
    x = symbols('x')

    # Limit of a piecewise function
    g = Piecewise((1, x < 1), (x, x >= 1))
    print(limit(g, x, 1, '+'))  # 1
    print(limit(g, x, 1, '-'))  # 1
    ```

- **Git Experience**
    - This is my first open-source contribution. I forked the SymPy repository, made my changes to incorrect calculations when computing piecewise limits, and submitted a pull request after following SymPy's contributor guide and Git documentation. The process of writing clean commits, addressing reviewer feedback, and navigating the PR workflow was new to me, but I now feel comfortable with using Git.

***

## Me & My Project

### What I propose to do
- My goal is to make SymPy's limit and series computations more mathematically rigorous and reliable. I plan to:
    1. fix incorrect or missing results for limit calculations for different types of functions
    2. extend series expansion support for edge cases that currently return wrong answers
    3. add test coverage for edge cases to ensure calculation accuracy

### Why This Project?
- This semester I'm taking Multivariable Calculus where we focus specifically on limits and series expansions. It has deepened my interest in understanding limits and series expansions through interpreting their geometric significance. Another course, the Mathematical Foundations in Computer Science, introduced me to discrete math and probability theory's basic applications in computer science. This has ignited my passion in applying math to the CS field. SymPy is the ideal fit for me to practice limit and series calculations by writing tests for edge cases and improving my mathematical instincts by writing rigorous, logical mathematical calculations in a programming language.

### Qualifications
- 1-yr experience using Python and related packages
- Currently taking and will finish **Multivariable Calculus** & **Discrete Math** by May
- Proficiency with calculating **multivariable limits** and **complex series expansions**

### Time Commitment
- Before: 5-10 hours per week familiarizing myself with SymPy and the project
- During: 25-30 hours per week during the GSoC period
- Vacation: 2-3 weeks of vacation during this summer. During vacations, I can work 10-15 hours per week.

### Project Brief

**Project Size:** 175 hours (Medium) | **Duration:** 12 weeks

#### Phase 1: Getting Familiarized & Resolving Issues (Weeks 0–2 | ~40–50 hrs)

The 1-2 weeks before the project will focus on familiarizing myself with related modules and methods by reading `gruntz.py`, `limits.py`, `series.py` and tracing how different algorithms are called for a specific computation. The official Weeks 1-2 will focus on open GitHub issues and unmerged PRs. I will collect open GitHub issues tagged `limits` and `series`, reproduce each failing case locally, and write failing unit tests for them.

---

#### Phase 2: Limit Bug Fixes (Weeks 3–5 | ~50–60 hrs)

Week 3 is a lighter week because of my vacation plans. I will begin with small bug fixes, such as extending the piecewise limit work from my PR to additional cases (e.g., piecewise functions with more than two branches, or limits where the point lies at a symbolic boundary). Weeks 4 and 5 tackle more complex situations. `Abs()`, `sign()`, `floor()`, and `ceiling()` all introduce discontinuities that the Gruntz algorithm does not handle well. During Week 5, I will address the Gruntz algorithm's failures more broadly: expressions like `limit(exp(x)*log(x), x, oo)` or nested `log`/`exp` compositions that return `nan` or `zoo` when a finite answer exists.

---

#### Phase 3: Series Expansion Fixes (Weeks 6–7 | ~30–40 hrs)

Starting from Week 6, I will shift from limit calculations to series expansions. I will start by addressing `series()` edge cases, such as expansions around non-zero points that silently return wrong terms, incorrect handling of non-integer leading orders, and truncation bugs where the returned series has more or fewer terms than requested. Week 7 is a lighter week, so I will focus on fixing Laurent series for functions with poles (e.g., `1/sin(x)`, `tan(x)` near a singularity) and auditing `formal.py` for related gaps.

---

#### Phase 4: Advanced Series Expansions and Testing (Weeks 8–10 | ~60–65 hrs)

Weeks 8–9 focus on special functions, which are the most mathematically demanding part of the project. `gamma(x)` has poles at non-positive integers; `polygamma(n, x)` has complex series behavior; `zeta(s)` near `s=1` requires careful handling. Limits and series involving these functions often fail or return incorrect symbolic forms. Week 9 extends this to composed expressions where Gruntz fails not because of the algorithm itself, but because the expression needs to be rewritten (e.g., using `rewrite(exp)`) before the algorithm can proceed. Week 10 is planned for writing a full-coverage test module that covers all cases fixed throughout the project.

---

#### Phase 5: Finalization (Weeks 11–12 | ~30–40 hrs)

Week 11 is a lighter week for checking and improving documentation to ensure every method modified or created during the project follows SymPy's documentation standards. Week 12 is the final week for ensuring all PRs have clean histories and reviewer feedback addressed, and submitting the GSoC final report.

---

### Pull Requests

I opened a PR: **[#29589](https://github.com/sympy/sympy/pull/29589) — Fix `Piecewise._eval_as_leading_term` ignoring limit direction**.

`Piecewise._eval_as_leading_term` method ignored the `cdir` (direction) parameter and always evaluated limits at `x=0`. This caused two bugs:
1. one-sided limits at jump discontinuities returned the same wrong value regardless of direction
2. two-sided limits at jump discontinuities silently returned a wrong value instead of raising a `ValueError`.

Therefore, I added a positive variable `Dummy` and mutiplied by `cdir` so conditions are evaluated from the correct side of the limit point.

---

### AI Usage
I used AI to research and learn the contributor guide as well as plan out the project timeline. No AI was used in writing the proposal.

---

### References

- [GSoC Project Overview: Improving Series Expansions & Limit Computations](https://github.com/sympy/sympy/wiki/GSoC-Ideas#improving-series-expansions--limit-computations)
- [Issue #27236: Piecewise limit direction bug](https://github.com/sympy/sympy/issues/27236)
- [GSoC 2022 Report: Improving Series Expansions and Limit Computations by Anutosh Bhat](https://github.com/sympy/sympy/wiki/GSoC-2022-:-Improving-Series-Expansions-and-Limit-Computations-Report-by-Anutosh-Bhat)
