# Finalizing the Lark LaTeX Parser for SymPy

**GSoC 2026 Application · Medium Project (175 hours)**
**Lavanaya Singh** · IIT Kanpur · lavanayasingh1@gmail.com · [github.com/lavanaya10](https://github.com/lavanaya10)

---

## Table of Contents
* [1. Personal Information](#1-personal-information)
* [2. About Me](#2-about-me)
* [3. Contributions to SymPy So Far](#3-contributions-to-sympy-so-far)
* [4. The Project](#4-the-project)
* [5. What Others Have Done](#5-what-others-have-done)
* [6. Schedule](#6-schedule)
* [7. References](#7-references)

---

## 1. Personal Information

* **Name:** Lavanaya Singh
* **University:** B.Tech (2nd Year), Chemical Engineering — IIT Kanpur (CPI 9.1/10)
* **Email:** lavanayasingh1@gmail.com
* **GitHub:** [https://github.com/lavanaya10](https://github.com/lavanaya10)
* **Timezone:** IST (UTC +5:30)
* **Project Size:** Medium — 175 hours

---

## 2. About Me

I am a second-year Chemical Engineering student at IIT Kanpur (CPI 9.1/10). My academic work keeps me close to heavy mathematics, differential equations, Jacobian-based iteration, and thermodynamic models. Over time, I have found that the most interesting problems are the ones that sit right at the boundary between the maths and the code that implements it. That tension is what originally drew me to SymPy's parsing module.

Outside academics, I play basketball for the college team, which takes up a few evenings a week but leaves my mornings and most weekends free for focused technical work. I have no trips or exams planned during the GSoC window.

### Setup and tools
I write Python and C++ daily, using VS Code for everything and Jupyter for quick mathematical exploration. All my projects live on GitHub and I have been using git for about 18 months—branching, rebasing, and resolving conflicts. I coordinated an 8-person team on the FinOptix portfolio project and a CV/DNN project entirely through pull requests, so the open-source PR workflow is natural to me.

### Programming Experience
* **Computer Vision & Algorithms:** Built a Ball Balancing Bot with a custom OpenCV detection pipeline achieving sub-100ms latency and 95%+ tracking accuracy across 50+ scenarios — pure algorithmic work with no pre-trained models.
* **Quantitative Finance:** Implemented Markowitz and Black-Litterman portfolio optimization over 5+ years of market data for 500+ assets, achieving a Sharpe Ratio of 1.8 vs benchmark 1.1.
* **Numerical Solvers:** Designed a MATLAB GUI (Newton-Raphson solver with real-time visualization) and Jacobian-based solvers for industrial process simulation — achieving <5% error vs commercial simulators.
* **Competitive Programming:** Enjoy solving competitive programming problems and actively participate in live contests.

### Python in particular
A few Python features I genuinely reach for and that are relevant here:
* **Generator expressions:** I used these heavily in my graph-network research to stream large datasets node-by-node without materialising the whole structure in memory. The same pattern appears in Lark's tree visitors.
* **The `ast` module and metaclass system:** I read through these when trying to understand how SymPy's `Basic` class hierarchy works. That detour is directly what made me want to work on the parser.
* **Structural pattern matching (Python 3.10+):** Useful for tree traversal — very similar to the logic inside `TransformToSymPyExpr`.
* **`typing` / `NamedTuple` / `mypy`:** I picked these up hands-on while working on PR #29338, where I had to resolve `NoneType` errors that only showed up under strict `mypy`. Writing explicit `NamedTuple` classes instead of bare tuple unpacking is now a habit.

### Favourite SymPy feature
My favourite feature is `dsolve`, especially when used together with `parsing.latex`. In mass-transfer coursework, I often write a rate equation on paper and then want to check my manual solution. Being able to do this in one block of code:

```python
from sympy.parsing.latex import parse_latex
from sympy import symbols, dsolve

t, k = symbols('t k', positive=True)
expr = parse_latex(r'\frac{dC}{dt} = -k C')
print(dsolve(expr)) # C(t) = C1*exp(-k*t)