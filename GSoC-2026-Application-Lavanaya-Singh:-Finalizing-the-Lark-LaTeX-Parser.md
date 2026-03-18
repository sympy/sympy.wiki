<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Finalizing the Lark LaTeX Parser for SymPy</h1><p><strong>GSoC 2026 Application · Medium Project (175 hours)</strong></p><p><strong>Lavanaya Singh · IIT Kanpur · <a href="mailto:lavanayasingh1@gmail.com">lavanayasingh1@gmail.com</a> · <a href="https://github.com/lavanaya10">github.com/lavanaya10</a></strong></p><hr><h2>1. Personal Information</h2>
Field | Details
-- | --
Name | Lavanaya Singh
University | B.Tech (2nd Year), Chemical Engineering — IIT Kanpur (CPI 9.1/10)
Email | lavanayasingh1@gmail.com
GitHub | https://github.com/lavanaya10
Timezone | IST (UTC +5:30)
Project Size | Medium — 175 hours

<hr><h2>2. About Me</h2><p>I am a second-year Chemical Engineering student at IIT Kanpur (CPI 9.1/10). My academic work keeps me close to heavy mathematics differential equations, Jacobian-based iteration, thermodynamic models and over time I have found that the most interesting problems are the ones that sit right at the boundary between the maths and the code that implements it. That tension is what originally drew me to SymPy's parsing module.</p><p>Outside academics I play basketball for the college team, which takes up a few evenings a week but leaves my mornings and most weekends free for focused technical work. I have no trips or exams planned during the GSoC window.</p><h3>Setup and tools</h3><p>I write Python and C++ daily, using VS Code for everything and Jupyter for quick mathematical exploration. All my projects live on GitHub and I have been using git for about 18 months branching, rebasing, resolving conflicts. I coordinated an 8-person team on the FinOptix portfolio project and CV and DNN project entirely through pull requests, so the open-source PR workflow is natural to me.</p><h3>Programming Experience</h3><ul><li><p>Built a Ball Balancing Bot with a custom OpenCV detection pipeline achieving sub-100ms latency and 95%+ tracking accuracy across 50+ scenarios — pure algorithmic work with no pre-trained models.</p></li><li><p>Implemented Markowitz and Black-Litterman portfolio optimization over 5+ years of market data for 500+ assets, achieving a Sharpe Ratio of 1.8 vs benchmark 1.1.</p></li><li><p>Designed a MATLAB GUI (Newton-Raphson solver with real-time visualization) and Jacobian-based solvers for industrial process simulation — achieving &lt;5% error vs commercial simulators.</p></li><li><p>Enjoy solving the competitive programming problems and actively participate in live contests.</p></li></ul><h3>Python in particular</h3><p>A few Python features I genuinely reach for and that are relevant here:</p><ul><li><p>Generator expressions: I used these heavily in my graph-network research to stream large datasets node-by-node without materialising the whole structure in memory. The same pattern appears in Lark's tree visitors.</p></li><li><p>The ast module and metaclass system: I read through these when trying to understand how SymPy's Basic class hierarchy works. That detour is directly what made me want to work on the parser.</p></li><li><p>Structural pattern matching (Python 3.10+): Useful for tree traversal very similar to the logic inside TransformToSymPyExpr.</p></li><li><p>typing / NamedTuple / mypy: I picked these up hands-on while working on PR #29338, where I had to resolve NoneType errors that only showed up under strict mypy. Writing explicit NamedTuple classes instead of bare tuple unpacking is now a habit.</p></li></ul><h3>Favourite SymPy feature</h3><p>My favourite feature is dsolve, especially when used together with parsing.latex. In mass-transfer coursework I often write a rate equation on paper and then want to check my manual solution. Being able to do this in one line:</p><pre><code class="language-python">from sympy.parsing.latex import parse_latex
from sympy import *
t, k = symbols('t k', positive=True)
expr = parse_latex(r'\frac{dC}{dt} = -k C')
print(dsolve(expr))   # C(t) = C1*exp(-k*t)
</code></pre><p>...and get the exact closed-form answer is genuinely useful for me, not just a demo. The fact that the entry point is a raw LaTeX string is what makes it accessible. Any friction in that parser a construct it can't handle, a silent wrong result directly affects how useful the tool is. That is the concrete reason I want to improve it.</p><hr><h2>3. Contributions to SymPy So Far</h2><ul><li><p>PR #29338 (Open — Reviewed): Refactors check_matrix_delimiters() in sympy/parsing/latex/init.py. The main changes are: replacing opaque x[0]...x[7] tuple indexing with explicit _RawSpan and _DelimPair NamedTuples (which also fixes the mypy unpacking error on variable-length tuples), renaming p/q to begin_pattern/end_pattern, switching to .items() iteration, and adding full type annotations to all three public functions.</p></li><li><p>PR #29347 (Open — Reviewed): Adds strict return-type annotations to dense matrix generators and numpy conversion helpers. Straightforward but required understanding how SymPy's matrix module is typed.</p></li></ul><p>I am grateful to Tirthankar Mazumder (@wermos) and Oscar Benjamin (@oscarbenjamin) for reviewing both PRs and helping me understand the conventions of the codebase.</p><hr><h2>4. The Project</h2><h3>Background</h3><p>SymPy's parse_latex() currently defaults to a parser built on ANTLR4. ANTLR works well but it is an external dependency — users need antlr4-python3-runtime installed separately, and extending the grammar means learning ANTLR-specific tooling. A previous GSoC project (Tirthankar Mazumder, 2023) introduced a pure-Python Lark backend that avoids both problems. Lark is already in SymPy's optional dependencies and its grammar is plain Python-friendly EBNF.</p><p>The catch is that the Lark backend is not yet the default because it does not fully match the ANTLR backend's output. Two categories of inputs still behave differently, and both are fundamentally about context-sensitivity — something that Context-Free Grammars handle poorly by design. My project is to fix that and make Lark the official default.</p><hr><h3>Problem 1 — Implicit multiplication vs function calls</h3><p>When a user writes <code inline="">f(x) + \sin(x)</code>, both sub-expressions look structurally identical to a CFG: a symbol followed by parenthesised content. But mathematically they are different. sin(x) is a known function call; f(x) is almost certainly implicit multiplication <code inline="">f \times x</code>, unless the user has explicitly declared f as a function. The ANTLR backend resolves this by embedding logic directly inside the grammar using predicates, which is the kind of thing that makes grammars hard to maintain.</p><p>Related issue: #25482.</p><hr><h3>Problem 2 — Context-sensitive differentials</h3><p>The token dx inside <code inline="">\int_0^1 f(x) dx</code> is the integration variable, not the product of a symbol d and a symbol x. But in an expression like <code inline="">d * x</code> outside an integral, d really is a plain variable. A CFG has no way to distinguish these cases by the time it sees dx, it has no memory of whether it is inside an integral.</p><p>Related issue: #23551.</p><hr><h3>Solution — Two-pass AST post-processing</h3><p>Rather than trying to encode this context-sensitivity inside the Lark grammar (which would just recreate ANTLR's maintenance problems), I will implement a clean two-pass post-processor that runs after Lark produces its initial parse tree. Both passes are implemented as Transformer subclasses, keeping them independent and individually testable.</p><ul><li><p>Pass 1 — Function/multiplication resolver:<br>Walk the AST. When the visitor encounters a symbol node immediately followed by a parenthesised argument list, it checks a registry of known functions (SymPy builtins like sin, cos, log, plus any user-declared Function symbols). If the symbol is registered, emit Function('f')(x). If not, emit Mul(Symbol('f'), Symbol('x')). This handles the vast majority of real-world ambiguity cleanly.</p></li><li><p>Pass 2 — Differential resolver:<br>Walk the AST specifically looking for Integral and Derivative nodes. Inside an Integral's integrand subtree, scan for a Symbol('d') immediately followed by another symbol and fuse them into the integration variable. For Derivative nodes, identify <code inline="">\frac{d}{dx}</code> and <code inline="">\frac{\mathrm{d}}{\mathrm{d}x}</code> patterns and reconstruct the correct Derivative expression. Outside these nodes, d is left alone as a plain symbol.</p></li></ul><hr><h3>Additional parity work</h3><p>Beyond the two passes I will audit the ANTLR grammar systematically and fix all remaining gaps. From my initial reading, the main missing constructs are:</p><ul><li><p><code inline="">\binom{n}{k}</code>, <code inline="">\tbinom</code>, <code inline="">\dbinom</code> — binomial coefficients</p></li><li><p><code inline="">\operatorname{name}</code> — user-defined operator names</p></li><li><p><code inline="">\text{...}</code> — text mode inside math environments</p></li><li><p><code inline="">\underset</code>, <code inline="">\overset</code> — under/over-set accents</p></li><li><p>Specific logarithm bases (<code inline="">\log_2</code>, <code inline="">\log_{10}</code> etc.)</p></li><li><p><code inline="">\begin{cases}</code> — piecewise environments</p></li></ul><p>Once parity is confirmed by running the full ANTLR test suite against the Lark backend with zero failures, I will switch parse_latex()'s default to backend='lark', add a deprecation warning to _parse_latex_antlr, and write a short migration guide.</p><hr><h2>5. What Others Have Done</h2><p>This project builds directly on Tirthankar Mazumder's GSoC 2023 work, which introduced the Lark backend and the TransformToSymPyExpr visitor class that I will extend. His GSoC report and blog posts on CFG limitations for mathematical notation were the first thing I read when deciding to apply for this project. The master tracking issue is #25365.</p><p>The ANTLR grammar (sympy/parsing/latex/LaTeX.g4) serves as my specification for what the Lark backend must eventually match. The ANTLR approach of embedding disambiguation predicates inside the grammar is precisely the anti-pattern the Lark backend avoids — my post-processing architecture keeps grammar and semantics cleanly separated.</p><p>There is some academic literature on mathematical notation parsing (Kohlhase et al., 2008; W3C MathML specification), but for SymPy's practical needs a two-pass AST approach is simpler and more maintainable than a full formal disambiguation system.</p><hr><h2>6. Schedule</h2><p>I will commit 20–25 hours per week during the GSoC period (May 26 – August 25, 2026). I have no exams, family trips, or other commitments during this window. Weekly progress posts will go on my blog (link to be added on the SymPy wiki page).</p><h3>Timeline</h3><p><strong>Pre-GSoC (Now – May 3)</strong><br>Finish PR #29338 and PR #29347. Map every failing test when backend='lark'. Identify all ANTLR grammar constructs absent from the Lark grammar.<br><strong>Deliverable:</strong> Both PRs merged; gap list documented</p><p><strong>Community Bonding (May 4 – May 25)</strong><br>Agree on architecture with mentors (confirm two-pass design). Set up blog for weekly updates. File a tracking issue with the full parity checklist.<br><strong>Deliverable:</strong> Tracking issue filed; blog live</p><p><strong>Week 1–2 (May 26 – Jun 8)</strong><br>Fix high-frequency missing grammar constructs: <code inline="">\binom</code>, <code inline="">\operatorname</code>, <code inline="">\text</code>, <code inline="">\tbinom</code>, <code inline="">\dbinom</code>. Refine tokenisation of implicit groupings without breaking existing tests.</p><p><strong>Week 3–4 (Jun 9 – Jun 22)</strong><br>Build the known-function registry. Implement Pass 1 of the AST post-processor: implicit multiplication vs function call resolution inside TransformToSymPyExpr. Write tests.<br><strong>Deliverable:</strong> PR 1: AST Pass 1 — function/mul disambiguation</p><p><strong>Week 5–7 (Jun 23 – Jul 13)</strong><br>Implement Pass 2: context-sensitive differential resolver. Handle dx, <code inline="">\mathrm{d}x</code>, and d inside Integral and Derivative nodes. Support nested integrals and multi-variable cases.<br><strong>Deliverable:</strong> PR 2: AST Pass 2 — differential resolver</p><p><strong>Week 8–9 (Jul 14 – Jul 27)</strong><br>Midterm evaluation. Rigorous testing: nested integrals, multi-variable calculus, complex limits. Fix any reviewer-requested changes on PR 1 and PR 2.<br><strong>Deliverable:</strong> Midterm passed; PR 1 &amp; 2 merged</p><p><strong>Week 10–11 (Jul 28 – Aug 10)</strong><br>Address remaining parity gaps: custom macros, specific log bases, <code inline="">\begin{cases}</code> and other environment edge cases. Ensure PR #29338 matrix delimiter logic stays stable.</p><p><strong>Week 12 (Aug 11 – Aug 17)</strong><br>Switch parse_latex() default to backend='lark'. Run full ANTLR test suite against Lark. Fix regressions. Add deprecation warning to _parse_latex_antlr.<br><strong>Deliverable:</strong> PR 3: Lark as default; ANTLR deprecation</p><p><strong>Week 13 (Aug 18 – Aug 25)</strong><br>Write migration guide. Polish docs and docstrings. Get final mentor sign-off. Submit final evaluations.<br><strong>Deliverable:</strong> Final submission</p><hr><h3>Three self-contained PRs</h3><p>I am planning three PRs that can each be reviewed and merged independently:</p><ul><li><p>PR 1 (end of Week 4): AST Pass 1 — known-function registry and implicit multiplication / function call disambiguation.</p></li><li><p>PR 2 (end of Week 7): AST Pass 2 — context-sensitive differential resolver for integrals and derivatives.</p></li><li><p>PR 3 (Week 12): Switch parse_latex() default to Lark, add ANTLR deprecation warning, migration docs.</p></li></ul><hr><h2>7. References</h2><ul><li><p>Mazumder, Tirthankar. GSoC 2023 Report: A Pure Python LaTeX Parser for SymPy. Tirthankar's Blog, 2023.</p></li><li><p>SymPy Issues #25365 — Master tracking issue for Lark LaTeX parser. <a href="https://github.com/sympy/sympy/issues/25365">https://github.com/sympy/sympy/issues/25365</a></p></li><li><p>SymPy Issues #23551 — Context-sensitive differentials in parsing.latex. <a href="https://github.com/sympy/sympy/issues/23551">https://github.com/sympy/sympy/issues/23551</a></p></li><li><p>SymPy Issues #25482 — Ambiguous expressions in parsing.latex. <a href="https://github.com/sympy/sympy/issues/25482">https://github.com/sympy/sympy/issues/25482</a></p></li><li><p>Lark Parser documentation. <a href="https://lark-parser.readthedocs.io/">https://lark-parser.readthedocs.io</a></p></li><li><p>Kohlhase, M. et al. (2008). The Notation Definition Format. Towards a Standard for Mathematical Knowledge Management.</p></li><li><p>W3C MathML 3 Specification. <a href="https://www.w3.org/TR/MathML3/">https://www.w3.org/TR/MathML3/</a></p></li></ul><hr><p>I want to thank Tirthankar Mazumder (@wermos) and Oscar Benjamin (@oscarbenjamin) for the time they spent reviewing PR #29338 and PR #29347. Their feedback taught me a lot about how the codebase is structured and what SymPy's standards look like in practice. I am looking forward to continuing that conversation over the summer.</p></body></html><!--EndFragment-->
</body>
</html># Finalizing the Lark LaTeX Parser for SymPy

**GSoC 2026 Application · Medium Project (175 hours)**

**Lavanaya Singh · IIT Kanpur · [[lavanayasingh1@gmail.com](mailto:lavanayasingh1@gmail.com)](mailto:lavanayasingh1@gmail.com) · [[github.com/lavanaya10](https://github.com/lavanaya10)](https://github.com/lavanaya10)**

---

## 1. Personal Information

| Field        | Details                                                           |
| ------------ | ----------------------------------------------------------------- |
| Name         | Lavanaya Singh                                                    |
| University   | B.Tech (2nd Year), Chemical Engineering — IIT Kanpur (CPI 9.1/10) |
| Email        | [[lavanayasingh1@gmail.com](mailto:lavanayasingh1@gmail.com)](mailto:lavanayasingh1@gmail.com)       |
| GitHub       | https://github.com/lavanaya10                                     |
| Timezone     | IST (UTC +5:30)                                                   |
| Project Size | Medium — 175 hours                                                |

---

## 2. About Me

I am a second-year Chemical Engineering student at IIT Kanpur (CPI 9.1/10). My academic work keeps me close to heavy mathematics differential equations, Jacobian-based iteration, thermodynamic models and over time I have found that the most interesting problems are the ones that sit right at the boundary between the maths and the code that implements it. That tension is what originally drew me to SymPy's parsing module.

Outside academics I play basketball for the college team, which takes up a few evenings a week but leaves my mornings and most weekends free for focused technical work. I have no trips or exams planned during the GSoC window.

### Setup and tools

I write Python and C++ daily, using VS Code for everything and Jupyter for quick mathematical exploration. All my projects live on GitHub and I have been using git for about 18 months branching, rebasing, resolving conflicts. I coordinated an 8-person team on the FinOptix portfolio project and CV and DNN project entirely through pull requests, so the open-source PR workflow is natural to me.

### Programming Experience

* Built a Ball Balancing Bot with a custom OpenCV detection pipeline achieving sub-100ms latency and 95%+ tracking accuracy across 50+ scenarios — pure algorithmic work with no pre-trained models.
* Implemented Markowitz and Black-Litterman portfolio optimization over 5+ years of market data for 500+ assets, achieving a Sharpe Ratio of 1.8 vs benchmark 1.1.
* Designed a MATLAB GUI (Newton-Raphson solver with real-time visualization) and Jacobian-based solvers for industrial process simulation — achieving <5% error vs commercial simulators.
* Enjoy solving the competitive programming problems and actively participate in live contests.

### Python in particular

A few Python features I genuinely reach for and that are relevant here:

* Generator expressions: I used these heavily in my graph-network research to stream large datasets node-by-node without materialising the whole structure in memory. The same pattern appears in Lark's tree visitors.
* The ast module and metaclass system: I read through these when trying to understand how SymPy's Basic class hierarchy works. That detour is directly what made me want to work on the parser.
* Structural pattern matching (Python 3.10+): Useful for tree traversal very similar to the logic inside TransformToSymPyExpr.
* typing / NamedTuple / mypy: I picked these up hands-on while working on PR #29338, where I had to resolve NoneType errors that only showed up under strict mypy. Writing explicit NamedTuple classes instead of bare tuple unpacking is now a habit.

### Favourite SymPy feature

My favourite feature is dsolve, especially when used together with parsing.latex. In mass-transfer coursework I often write a rate equation on paper and then want to check my manual solution. Being able to do this in one line:

```python
from sympy.parsing.latex import parse_latex
from sympy import *
t, k = symbols('t k', positive=True)
expr = parse_latex(r'\frac{dC}{dt} = -k C')
print(dsolve(expr))   # C(t) = C1*exp(-k*t)
```

...and get the exact closed-form answer is genuinely useful for me, not just a demo. The fact that the entry point is a raw LaTeX string is what makes it accessible. Any friction in that parser a construct it can't handle, a silent wrong result directly affects how useful the tool is. That is the concrete reason I want to improve it.

---

## 3. Contributions to SymPy So Far

* PR #29338 (Open — Reviewed): Refactors check_matrix_delimiters() in sympy/parsing/latex/init.py. The main changes are: replacing opaque x[0]...x[7] tuple indexing with explicit _RawSpan and _DelimPair NamedTuples (which also fixes the mypy unpacking error on variable-length tuples), renaming p/q to begin_pattern/end_pattern, switching to .items() iteration, and adding full type annotations to all three public functions.

* PR #29347 (Open — Reviewed): Adds strict return-type annotations to dense matrix generators and numpy conversion helpers. Straightforward but required understanding how SymPy's matrix module is typed.

I am grateful to Tirthankar Mazumder (@wermos) and Oscar Benjamin (@oscarbenjamin) for reviewing both PRs and helping me understand the conventions of the codebase.

---

## 4. The Project

### Background

SymPy's parse_latex() currently defaults to a parser built on ANTLR4. ANTLR works well but it is an external dependency — users need antlr4-python3-runtime installed separately, and extending the grammar means learning ANTLR-specific tooling. A previous GSoC project (Tirthankar Mazumder, 2023) introduced a pure-Python Lark backend that avoids both problems. Lark is already in SymPy's optional dependencies and its grammar is plain Python-friendly EBNF.

The catch is that the Lark backend is not yet the default because it does not fully match the ANTLR backend's output. Two categories of inputs still behave differently, and both are fundamentally about context-sensitivity — something that Context-Free Grammars handle poorly by design. My project is to fix that and make Lark the official default.

---

### Problem 1 — Implicit multiplication vs function calls

When a user writes `f(x) + \sin(x)`, both sub-expressions look structurally identical to a CFG: a symbol followed by parenthesised content. But mathematically they are different. sin(x) is a known function call; f(x) is almost certainly implicit multiplication `f \times x`, unless the user has explicitly declared f as a function. The ANTLR backend resolves this by embedding logic directly inside the grammar using predicates, which is the kind of thing that makes grammars hard to maintain.

Related issue: #25482.

---

### Problem 2 — Context-sensitive differentials

The token dx inside `\int_0^1 f(x) dx` is the integration variable, not the product of a symbol d and a symbol x. But in an expression like `d * x` outside an integral, d really is a plain variable. A CFG has no way to distinguish these cases by the time it sees dx, it has no memory of whether it is inside an integral.

Related issue: #23551.

---

### Solution — Two-pass AST post-processing

Rather than trying to encode this context-sensitivity inside the Lark grammar (which would just recreate ANTLR's maintenance problems), I will implement a clean two-pass post-processor that runs after Lark produces its initial parse tree. Both passes are implemented as Transformer subclasses, keeping them independent and individually testable.

* Pass 1 — Function/multiplication resolver:
  Walk the AST. When the visitor encounters a symbol node immediately followed by a parenthesised argument list, it checks a registry of known functions (SymPy builtins like sin, cos, log, plus any user-declared Function symbols). If the symbol is registered, emit Function('f')(x). If not, emit Mul(Symbol('f'), Symbol('x')). This handles the vast majority of real-world ambiguity cleanly.

* Pass 2 — Differential resolver:
  Walk the AST specifically looking for Integral and Derivative nodes. Inside an Integral's integrand subtree, scan for a Symbol('d') immediately followed by another symbol and fuse them into the integration variable. For Derivative nodes, identify `\frac{d}{dx}` and `\frac{\mathrm{d}}{\mathrm{d}x}` patterns and reconstruct the correct Derivative expression. Outside these nodes, d is left alone as a plain symbol.

---

### Additional parity work

Beyond the two passes I will audit the ANTLR grammar systematically and fix all remaining gaps. From my initial reading, the main missing constructs are:

* `\binom{n}{k}`, `\tbinom`, `\dbinom` — binomial coefficients
* `\operatorname{name}` — user-defined operator names
* `\text{...}` — text mode inside math environments
* `\underset`, `\overset` — under/over-set accents
* Specific logarithm bases (`\log_2`, `\log_{10}` etc.)
* `\begin{cases}` — piecewise environments

Once parity is confirmed by running the full ANTLR test suite against the Lark backend with zero failures, I will switch parse_latex()'s default to backend='lark', add a deprecation warning to _parse_latex_antlr, and write a short migration guide.

---

## 5. What Others Have Done

This project builds directly on Tirthankar Mazumder's GSoC 2023 work, which introduced the Lark backend and the TransformToSymPyExpr visitor class that I will extend. His GSoC report and blog posts on CFG limitations for mathematical notation were the first thing I read when deciding to apply for this project. The master tracking issue is #25365.

The ANTLR grammar (sympy/parsing/latex/LaTeX.g4) serves as my specification for what the Lark backend must eventually match. The ANTLR approach of embedding disambiguation predicates inside the grammar is precisely the anti-pattern the Lark backend avoids — my post-processing architecture keeps grammar and semantics cleanly separated.

There is some academic literature on mathematical notation parsing (Kohlhase et al., 2008; W3C MathML specification), but for SymPy's practical needs a two-pass AST approach is simpler and more maintainable than a full formal disambiguation system.

---

## 6. Schedule

I will commit 20–25 hours per week during the GSoC period (May 26 – August 25, 2026). I have no exams, family trips, or other commitments during this window. Weekly progress posts will go on my blog (link to be added on the SymPy wiki page).

### Timeline

**Pre-GSoC (Now – May 3)**
Finish PR #29338 and PR #29347. Map every failing test when backend='lark'. Identify all ANTLR grammar constructs absent from the Lark grammar.
**Deliverable:** Both PRs merged; gap list documented

**Community Bonding (May 4 – May 25)**
Agree on architecture with mentors (confirm two-pass design). Set up blog for weekly updates. File a tracking issue with the full parity checklist.
**Deliverable:** Tracking issue filed; blog live

**Week 1–2 (May 26 – Jun 8)**
Fix high-frequency missing grammar constructs: `\binom`, `\operatorname`, `\text`, `\tbinom`, `\dbinom`. Refine tokenisation of implicit groupings without breaking existing tests.

**Week 3–4 (Jun 9 – Jun 22)**
Build the known-function registry. Implement Pass 1 of the AST post-processor: implicit multiplication vs function call resolution inside TransformToSymPyExpr. Write tests.
**Deliverable:** PR 1: AST Pass 1 — function/mul disambiguation

**Week 5–7 (Jun 23 – Jul 13)**
Implement Pass 2: context-sensitive differential resolver. Handle dx, `\mathrm{d}x`, and d inside Integral and Derivative nodes. Support nested integrals and multi-variable cases.
**Deliverable:** PR 2: AST Pass 2 — differential resolver

**Week 8–9 (Jul 14 – Jul 27)**
Midterm evaluation. Rigorous testing: nested integrals, multi-variable calculus, complex limits. Fix any reviewer-requested changes on PR 1 and PR 2.
**Deliverable:** Midterm passed; PR 1 & 2 merged

**Week 10–11 (Jul 28 – Aug 10)**
Address remaining parity gaps: custom macros, specific log bases, `\begin{cases}` and other environment edge cases. Ensure PR #29338 matrix delimiter logic stays stable.

**Week 12 (Aug 11 – Aug 17)**
Switch parse_latex() default to backend='lark'. Run full ANTLR test suite against Lark. Fix regressions. Add deprecation warning to _parse_latex_antlr.
**Deliverable:** PR 3: Lark as default; ANTLR deprecation

**Week 13 (Aug 18 – Aug 25)**
Write migration guide. Polish docs and docstrings. Get final mentor sign-off. Submit final evaluations.
**Deliverable:** Final submission

---

### Three self-contained PRs

I am planning three PRs that can each be reviewed and merged independently:

* PR 1 (end of Week 4): AST Pass 1 — known-function registry and implicit multiplication / function call disambiguation.
* PR 2 (end of Week 7): AST Pass 2 — context-sensitive differential resolver for integrals and derivatives.
* PR 3 (Week 12): Switch parse_latex() default to Lark, add ANTLR deprecation warning, migration docs.

---

## 7. References

* Mazumder, Tirthankar. GSoC 2023 Report: A Pure Python LaTeX Parser for SymPy. Tirthankar's Blog, 2023.
* SymPy Issues #25365 — Master tracking issue for Lark LaTeX parser. https://github.com/sympy/sympy/issues/25365
* SymPy Issues #23551 — Context-sensitive differentials in parsing.latex. https://github.com/sympy/sympy/issues/23551
* SymPy Issues #25482 — Ambiguous expressions in parsing.latex. https://github.com/sympy/sympy/issues/25482
* Lark Parser documentation. https://lark-parser.readthedocs.io/
* Kohlhase, M. et al. (2008). The Notation Definition Format. Towards a Standard for Mathematical Knowledge Management.
* W3C MathML 3 Specification. https://www.w3.org/TR/MathML3/

---

I want to thank Tirthankar Mazumder (@wermos) and Oscar Benjamin (@oscarbenjamin) for the time they spent reviewing PR #29338 and PR #29347. Their feedback taught me a lot about how the codebase is structured and what SymPy's standards look like in practice. I am looking forward to continuing that conversation over the summer.