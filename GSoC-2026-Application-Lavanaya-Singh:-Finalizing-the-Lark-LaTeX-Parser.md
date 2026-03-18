<html>
<body>
<!--StartFragment--><h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">GSoC 2026 Application — Lavanaya Singh: Finalizing the Lark LaTeX Parser for SymPy</h1>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>GSoC 2026 · Medium Project · 175 hours</strong>
Lavanaya Singh · IIT Kanpur · <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="mailto:lavanayasingh1@gmail.com">lavanayasingh1@gmail.com</a> · <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/lavanaya10">github.com/lavanaya10</a></p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Table of Contents</h2>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#1-personal-information">Personal Information</a></li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#2-about-me">About Me</a></li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#3-contributions-to-sympy-so-far">Contributions to SymPy So Far</a></li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#4-the-project">The Project</a></li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#5-what-others-have-done">What Others Have Done</a></li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#6-schedule">Schedule</a></li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="#7-references">References</a></li>
</ol>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">1. Personal Information</h2>
<div class="overflow-x-auto w-full px-2 mb-6">
Field | Details
-- | --
Name | Lavanaya Singh
University | B.Tech (2nd Year), Chemical Engineering — IIT Kanpur (CPI 9.1/10)
Email | lavanayasingh1@gmail.com
GitHub | @lavanaya10
Timezone | IST (UTC +5:30)
Project Size | Medium — 175 hours

</div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Three Self-Contained PRs</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">I am planning three PRs that can each be reviewed and merged independently:</p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2"><strong>PR 1 (end of Week 4):</strong> AST Pass 1 — known-function registry and implicit multiplication / function call disambiguation.</li>
<li class="whitespace-normal break-words pl-2"><strong>PR 2 (end of Week 7):</strong> AST Pass 2 — context-sensitive differential resolver for integrals and derivatives.</li>
<li class="whitespace-normal break-words pl-2"><strong>PR 3 (Week 12):</strong> Switch <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">parse_latex()</code> default to Lark, add ANTLR deprecation warning, migration docs.</li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">7. References</h2>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Mazumder, Tirthankar. <em>GSoC 2023 Report: A Pure Python LaTeX Parser for SymPy.</em> Tirthankar's Blog, 2023.</li>
<li class="whitespace-normal break-words pl-2">SymPy Issues <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/sympy/sympy/issues/25365">#25365</a> — Master tracking issue for Lark LaTeX parser.</li>
<li class="whitespace-normal break-words pl-2">SymPy Issues <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/sympy/sympy/issues/23551">#23551</a> — Context-sensitive differentials in <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">parsing.latex</code>.</li>
<li class="whitespace-normal break-words pl-2">SymPy Issues <a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/sympy/sympy/issues/25482">#25482</a> — Ambiguous expressions in <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">parsing.latex</code>.</li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://lark-parser.readthedocs.io">Lark Parser documentation</a></li>
<li class="whitespace-normal break-words pl-2">Kohlhase, M. et al. (2008). <em>The Notation Definition Format. Towards a Standard for Mathematical Knowledge Management.</em></li>
<li class="whitespace-normal break-words pl-2"><a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://www.w3.org/TR/MathML3/">W3C MathML 3 Specification</a></li>
</ul>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><em>I want to thank Tirthankar Mazumder (<a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/wermos">@wermos</a>) and Oscar Benjamin (<a class="underline underline underline-offset-2 decoration-1 decoration-current/40 hover:decoration-current focus:decoration-current" href="https://github.com/oscarbenjamin">@oscarbenjamin</a>) for the time they spent reviewing PR #29338 and PR #29347. Their feedback taught me a lot about how the codebase is structured and what SymPy's standards look like in practice. I am looking forward to continuing that conversation over the summer.</em></p></blockquote><!--EndFragment-->
</body>
</html>GSoC 2026 Application — Lavanaya Singh: Finalizing the Lark LaTeX Parser for SymPy

GSoC 2026 · Medium Project · 175 hours
Lavanaya Singh · IIT Kanpur · [lavanayasingh1@gmail.com](mailto:lavanayasingh1@gmail.com) · [github.com/lavanaya10](https://github.com/lavanaya10)


Table of Contents

[Personal Information](https://github.com/sympy/sympy/wiki/GSoC-2026-Application-Lavanaya-Singh%3A-Finalizing-the-Lark-LaTeX-Parser/_edit#1-personal-information)
[About Me](https://github.com/sympy/sympy/wiki/GSoC-2026-Application-Lavanaya-Singh%3A-Finalizing-the-Lark-LaTeX-Parser/_edit#2-about-me)
[Contributions to SymPy So Far](https://github.com/sympy/sympy/wiki/GSoC-2026-Application-Lavanaya-Singh%3A-Finalizing-the-Lark-LaTeX-Parser/_edit#3-contributions-to-sympy-so-far)
[The Project](https://github.com/sympy/sympy/wiki/GSoC-2026-Application-Lavanaya-Singh%3A-Finalizing-the-Lark-LaTeX-Parser/_edit#4-the-project)
[What Others Have Done](https://github.com/sympy/sympy/wiki/GSoC-2026-Application-Lavanaya-Singh%3A-Finalizing-the-Lark-LaTeX-Parser/_edit#5-what-others-have-done)
[Schedule](https://github.com/sympy/sympy/wiki/GSoC-2026-Application-Lavanaya-Singh%3A-Finalizing-the-Lark-LaTeX-Parser/_edit#6-schedule)
[References](https://github.com/sympy/sympy/wiki/GSoC-2026-Application-Lavanaya-Singh%3A-Finalizing-the-Lark-LaTeX-Parser/_edit#7-references)


1. Personal Information
FieldDetailsNameLavanaya SinghUniversityB.Tech (2nd Year), Chemical Engineering — IIT Kanpur (CPI 9.1/10)Email[lavanayasingh1@gmail.com](mailto:lavanayasingh1@gmail.com)GitHub[@lavanaya10](https://github.com/lavanaya10)TimezoneIST (UTC +5:30)Project SizeMedium — 175 hours

2. About Me
I am a second-year Chemical Engineering student at IIT Kanpur (CPI 9.1/10). My academic work keeps me close to heavy mathematics — differential equations, Jacobian-based iteration, thermodynamic models — and over time I have found that the most interesting problems are the ones that sit right at the boundary between the maths and the code that implements it. That tension is what originally drew me to SymPy's parsing module.
Outside academics I play basketball for the college team, which takes up a few evenings a week but leaves my mornings and most weekends free for focused technical work. I have no trips or exams planned during the GSoC window.
Setup and Tools
I write Python and C++ daily, using VS Code for everything and Jupyter for quick mathematical exploration. All my projects live on GitHub and I have been using git for about 18 months — branching, rebasing, resolving conflicts. I coordinated an 8-person team on the FinOptix portfolio project entirely through pull requests, so the open-source PR workflow is natural to me.
Programming Experience

Computer Vision: Built a Ball Balancing Bot with a custom OpenCV detection pipeline achieving sub-100ms latency and 95%+ tracking accuracy across 50+ scenarios — pure algorithmic work with no pre-trained models.
Quantitative Finance: Implemented Markowitz and Black–Litterman portfolio optimisation over 5+ years of market data for 500+ assets, achieving a Sharpe Ratio of 1.8 vs benchmark 1.1.
Numerical Solvers: Designed a MATLAB GUI (Newton–Raphson solver with real-time visualisation) and Jacobian-based solvers for industrial process simulation — achieving <5% error vs commercial simulators.
Enjoy solving competitive programming problems and actively participate in live contests.

Python in Particular
A few Python features I genuinely reach for and that are relevant here:

Generator expressions: I used these heavily in my graph-network research to stream large datasets node-by-node without materialising the whole structure in memory. The same pattern appears in Lark's tree visitors.
The ast module and metaclass system: I read through these when trying to understand how SymPy's Basic class hierarchy works. That detour is directly what made me want to work on the parser.
Structural pattern matching (Python 3.10+): Useful for tree traversal — very similar to the logic inside TransformToSymPyExpr.
typing / NamedTuple / mypy: I picked these up hands-on while working on PR #29338, where I had to resolve NoneType errors that only showed up under strict mypy. Writing explicit NamedTuple classes instead of bare tuple unpacking is now a habit.

Favourite SymPy Feature
My favourite feature is dsolve, especially when used together with parsing.latex. In mass-transfer coursework I often write a rate equation on paper and then want to check my manual solution. Being able to do this:
pythonfrom sympy.parsing.latex import parse_latex
from sympy import symbols, dsolve

t, k = symbols('t k', positive=True)
expr = parse_latex(r'\frac{dC}{dt} = -k C')
print(dsolve(expr))   # C(t) = C1*exp(-k*t)
...and get the exact closed-form answer is genuinely useful for me, not just a demo. The fact that the entry point is a raw LaTeX string is what makes it accessible. Any friction in that parser — a construct it can't handle, a silent wrong result — directly affects how useful the tool is. That is the concrete reason I want to improve it.

3. Contributions to SymPy So Far
PRStatusDescription[#29338](https://github.com/sympy/sympy/pull/29338)Open — ReviewedRefactors check_matrix_delimiters() in sympy/parsing/latex/__init__.py[#29347](https://github.com/sympy/sympy/pull/29347)Open — ReviewedAdds strict return-type annotations to dense matrix generators and numpy conversion helpers
PR #29338 — The main changes are: replacing opaque x[0]...x[7] tuple indexing with explicit _RawSpan and _DelimPair NamedTuples (which also fixes the mypy unpacking error on variable-length tuples), renaming p/q to begin_pattern/end_pattern, switching to .items() iteration, and adding full type annotations to all three public functions.
PR #29347 — Straightforward but required understanding how SymPy's matrix module is typed.

I am grateful to Tirthankar Mazumder ([@wermos](https://github.com/wermos)) and Oscar Benjamin ([@oscarbenjamin](https://github.com/oscarbenjamin)) for reviewing both PRs and helping me understand the conventions of the codebase.


4. The Project
Background
SymPy's parse_latex() currently defaults to a parser built on ANTLR4. ANTLR works well but it is an external dependency — users need antlr4-python3-runtime installed separately, and extending the grammar means learning ANTLR-specific tooling. A previous GSoC project (Tirthankar Mazumder, 2023) introduced a pure-Python Lark backend that avoids both problems. Lark is already in SymPy's optional dependencies and its grammar is plain Python-friendly EBNF.
The catch is that the Lark backend is not yet the default because it does not fully match the ANTLR backend's output. Two categories of inputs still behave differently, and both are fundamentally about context-sensitivity — something that Context-Free Grammars handle poorly by design. My project is to fix that and make Lark the official default.

Problem 1 — Implicit Multiplication vs Function Calls
When a user writes f(x) + \sin(x), both sub-expressions look structurally identical to a CFG: a symbol followed by parenthesised content. But mathematically they are different. \sin(x) is a known function call; f(x) is almost certainly implicit multiplication f × x, unless the user has explicitly declared f as a function. The ANTLR backend resolves this by embedding logic directly inside the grammar using predicates, which is the kind of thing that makes grammars hard to maintain.

Related issue: [#25482](https://github.com/sympy/sympy/issues/25482)


Problem 2 — Context-Sensitive Differentials
The token dx inside \int_0^1 f(x)\,dx is the integration variable, not the product of a symbol d and a symbol x. But in an expression like d * x outside an integral, d really is a plain variable. A CFG has no way to distinguish these cases — by the time it sees dx, it has no memory of whether it is inside an integral.

Related issue: [#23551](https://github.com/sympy/sympy/issues/23551)


Solution — Two-Pass AST Post-Processing
Rather than trying to encode this context-sensitivity inside the Lark grammar (which would just recreate ANTLR's maintenance problems), I will implement a clean two-pass post-processor that runs after Lark produces its initial parse tree. Both passes are implemented as Transformer subclasses, keeping them independent and individually testable.
Pass 1 — Function/Multiplication Resolver
Walk the AST. When the visitor encounters a symbol node immediately followed by a parenthesised argument list, it checks a registry of known functions (SymPy builtins like sin, cos, log, plus any user-declared Function symbols).
if symbol in known_function_registry:
    → emit Function('f')(x)
else:
    → emit Mul(Symbol('f'), Symbol('x'))
This handles the vast majority of real-world ambiguity cleanly.
Pass 2 — Differential Resolver
Walk the AST specifically looking for Integral and Derivative nodes. Inside an Integral's integrand subtree, scan for a Symbol('d') immediately followed by another symbol and fuse them into the integration variable. For Derivative nodes, identify \frac{d}{dx} and \frac{\mathrm{d}}{\mathrm{d}x} patterns and reconstruct the correct Derivative expression. Outside these nodes, d is left alone as a plain symbol.

Additional Parity Work
Beyond the two passes I will audit the ANTLR grammar systematically and fix all remaining gaps. From my initial reading, the main missing constructs are:
ConstructDescription\binom{n}{k}, \tbinom, \dbinomBinomial coefficients\operatorname{name}User-defined operator names\text{...}Text mode inside math environments\underset, \oversetUnder/over-set accents\log_2, \log_{10}Specific logarithm bases\begin{cases}Piecewise environments
Once parity is confirmed by running the full ANTLR test suite against the Lark backend with zero failures, I will switch parse_latex()'s default to backend='lark', add a deprecation warning to _parse_latex_antlr, and write a short migration guide.

5. What Others Have Done
This project builds directly on Tirthankar Mazumder's GSoC 2023 work, which introduced the Lark backend and the TransformToSymPyExpr visitor class that I will extend. His GSoC report and blog posts on CFG limitations for mathematical notation were the first thing I read when deciding to apply for this project. The master tracking issue is [#25365](https://github.com/sympy/sympy/issues/25365).
The ANTLR grammar (sympy/parsing/latex/LaTeX.g4) serves as my specification for what the Lark backend must eventually match. The ANTLR approach of embedding disambiguation predicates inside the grammar is precisely the anti-pattern the Lark backend avoids — my post-processing architecture keeps grammar and semantics cleanly separated.
There is some academic literature on mathematical notation parsing (Kohlhase et al., 2008; W3C MathML specification), but for SymPy's practical needs a two-pass AST approach is simpler and more maintainable than a full formal disambiguation system.

6. Schedule
I will commit 20–25 hours per week during the GSoC period (May 26 – August 25, 2026). I have no exams, family trips, or other commitments during this window. Weekly progress posts will go on my blog (link to be added).
Timeline
PeriodWorkDeliverablePre-GSoC (Now – May 3)Finish PR #29338 and PR #29347. Map every failing test when backend='lark'. Identify all ANTLR grammar constructs absent from the Lark grammar.Both PRs merged; gap list documentedCommunity Bonding (May 4 – May 25)Agree on architecture with mentors (confirm two-pass design). Set up blog for weekly updates. File a tracking issue with the full parity checklist.Tracking issue filed; blog liveWeek 1–2 (May 26 – Jun 8)Fix high-frequency missing grammar constructs: \binom, \operatorname, \text, \tbinom, \dbinom. Refine tokenisation of implicit groupings without breaking existing tests.—Week 3–4 (Jun 9 – Jun 22)Build the known-function registry. Implement Pass 1 of the AST post-processor: implicit multiplication vs function call resolution inside TransformToSymPyExpr. Write tests.PR 1: AST Pass 1Week 5–7 (Jun 23 – Jul 13)Implement Pass 2: context-sensitive differential resolver. Handle dx, \mathrm{d}x, and d inside Integral and Derivative nodes. Support nested integrals and multi-variable cases.PR 2: AST Pass 2Week 8–9 (Jul 14 – Jul 27)Midterm evaluation. Rigorous testing: nested integrals, multi-variable calculus, complex limits. Fix reviewer-requested changes on PR 1 and PR 2.Midterm passed; PR 1 & 2 mergedWeek 10–11 (Jul 28 – Aug 10)Address remaining parity gaps: custom macros, specific log bases, \begin{cases} and other environment edge cases. Ensure PR #29338 matrix delimiter logic stays stable.—Week 12 (Aug 11 – Aug 17)Switch parse_latex() default to backend='lark'. Run full ANTLR test suite against Lark. Fix regressions. Add deprecation warning to _parse_latex_antlr.PR 3: Lark as defaultWeek 13 (Aug 18 – Aug 25)Write migration guide. Polish docs and docstrings. Get final mentor sign-off. Submit final evaluations.Final submission
Three Self-Contained PRs
I am planning three PRs that can each be reviewed and merged independently:

PR 1 (end of Week 4): AST Pass 1 — known-function registry and implicit multiplication / function call disambiguation.
PR 2 (end of Week 7): AST Pass 2 — context-sensitive differential resolver for integrals and derivatives.
PR 3 (Week 12): Switch parse_latex() default to Lark, add ANTLR deprecation warning, migration docs.


7. References

Mazumder, Tirthankar. GSoC 2023 Report: A Pure Python LaTeX Parser for SymPy. Tirthankar's Blog, 2023.
SymPy Issues [#25365](https://github.com/sympy/sympy/issues/25365) — Master tracking issue for Lark LaTeX parser.
SymPy Issues [#23551](https://github.com/sympy/sympy/issues/23551) — Context-sensitive differentials in parsing.latex.
SymPy Issues [#25482](https://github.com/sympy/sympy/issues/25482) — Ambiguous expressions in parsing.latex.
[Lark Parser documentation](https://lark-parser.readthedocs.io/)
Kohlhase, M. et al. (2008). The Notation Definition Format. Towards a Standard for Mathematical Knowledge Management.
[W3C MathML 3 Specification](https://www.w3.org/TR/MathML3/)



I want to thank Tirthankar Mazumder ([@wermos](https://github.com/wermos)) and Oscar Benjamin ([@oscarbenjamin](https://github.com/oscarbenjamin)) for the time they spent reviewing PR #29338 and PR #29347. Their feedback taught me a lot about how the codebase is structured and what SymPy's standards look like in practice. I am looking forward to continuing that conversation over the summer.