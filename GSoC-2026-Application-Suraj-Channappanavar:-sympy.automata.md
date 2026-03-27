<head></head><blockquote style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><p>📄<span class="Apple-converted-space"> </span><strong><a href="https://drive.google.com/file/d/1NyITsb4kaaDsViAN4DK0i-jDMRbRwwLt/view?usp=share_link">View formatted PDF version</a></strong></p></blockquote><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">GSoC 2026 Application Suraj Channappanavar: sympy.automata</h1><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">About Me</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">I am a junior in Computer Science at Arizona State University. I also work as a Teaching Assistant helping students with C and C++ programming challenges on<span class="Apple-converted-space"> </span><a href="https://pwn.college/">pwn.college</a>, a web-based cybersecurity training platform used in coursework at ASU.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">My programming journey started with Java, where I learned the fundamentals of object-oriented design and algorithms. I then moved to C++, where I built<span class="Apple-converted-space"> </span><a href="https://github.com/suraj5030/regex-engine-core">regex-engine-core</a>, a regex engine implementing Thompson's construction, ε-closure, NFA simulation, and subset construction. I later rewrote the core in Python as direct preparation for this project.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">My Python experience comes from two places. First, working through pwn.college CTF challenges, which are mostly written in Python, gave me strong ability to read and trace Python code. Second, I have built data science projects in Python, including an analysis of the TMDB 5000 Movie Dataset where I engineered features from JSON fields and built a logistic regression model to predict box-office success.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><strong>SymPy contributions:</strong></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><a href="https://github.com/sympy/sympy/pull/29489">PR #29489</a><span class="Apple-converted-space"> </span>(open): Fixed<span class="Apple-converted-space"> </span><code>\left</code><span class="Apple-converted-space"> </span>being parsed as LTE in the LaTeX Lark parser.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><a href="https://github.com/sympy/sympy/issues/29488">Issue #29488</a><span class="Apple-converted-space"> </span>(open): Reported the<span class="Apple-converted-space"> </span><code>\left</code>/LTE prefix conflict in the Lark grammar with a minimal reproducing example.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><a href="https://github.com/sympy/sympy/issues/29467">Issue #29467</a><span class="Apple-converted-space"> </span>(open): Reported a separate Lark parser bug with a proposed fix.<span class="Apple-converted-space"> </span><a href="https://github.com/sympy/sympy/pull/29479">PR #29479</a><span class="Apple-converted-space"> </span>was subsequently opened by another contributor confirming the validity of the report.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><a href="https://github.com/sympy/sympy/pull/29539">PR #29539</a><span class="Apple-converted-space"> </span>(open): Added<span class="Apple-converted-space"> </span><code>accepts()</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code>validate()</code><span class="Apple-converted-space"> </span>to<span class="Apple-converted-space"> </span><code>StateMachine</code><span class="Apple-converted-space"> </span>in<span class="Apple-converted-space"> </span><code>sympy/combinatorics/rewritingsystem_fsm.py</code>.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">1. Introduction</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Automata theory is a branch of mathematics that studies abstract machines and the languages they recognize. SymPy covers broad areas of mathematics but does not currently cover automata theory. This proposal delivers<span class="Apple-converted-space"> </span><code>sympy.automata</code><span class="Apple-converted-space"> </span>in three phases:</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">(1) DFA/NFA engine with closure operations and exports</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">(2) Regex to NFA, and GNFA state elimination</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">(3) DSL parser that compiles set-builder notation directly into minimal DFAs</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><code>sympy.automata</code><span class="Apple-converted-space"> </span>will be a fully independent new module and will not build on or modify any existing SymPy code. SymPy's existing<span class="Apple-converted-space"> </span><code>StateMachine</code><span class="Apple-converted-space"> </span>in<span class="Apple-converted-space"> </span><code>sympy.combinatorics</code><span class="Apple-converted-space"> </span>is an internal implementation detail of the Knuth-Bendix rewriting system and is designed for that specific purpose. Reusing it as a foundation would mean inheriting constraints that do not belong in a general automata module. My contributions to<span class="Apple-converted-space"> </span><code>rewritingsystem_fsm.py</code><span class="Apple-converted-space"> </span>(PR #29539) were made to demonstrate familiarity with the existing codebase, not as a starting point for the new module.</p>
Tool | Gap
-- | --
automata-lib | No SymPy integration, no DSL, no regex-to-DFA
FAdo | Research-only, no student interface, no JSON I/O
JFLAP | Java desktop app, unusable in Python or Jupyter
sympy StateMachine | Internal use only, no accepts(), no NFA
sympy.automata | Full DFA/NFA + regex + DSL + exports, inside SymPy

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">7. References</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Sipser, M.<span class="Apple-converted-space"> </span><em>Introduction to the Theory of Computation</em>, 3rd ed.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Hopcroft, J., Motwani, R., Ullman, J.<span class="Apple-converted-space"> </span><em>Introduction to Automata Theory, Languages, and Computation</em></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Thompson, K. "Programming Techniques: Regular expression search algorithm", CACM 1968</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><a href="https://lark-parser.readthedocs.io/">Lark Parser documentation</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><a href="https://github.com/sympy/sympy/issues/25365">SymPy issue #25365</a>: existing request for automata support</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);">Tirthankar Mazumder,<span class="Apple-converted-space"> </span><a href="https://wermos.github.io/blog/gsoc/sympy/gsoc-2-the-final-status-report/">GSoC 2023 Final Report: Rewrite LaTeX Parser</a></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><a href="https://github.com/caleb531/automata">automata-lib</a><span class="Apple-converted-space"> </span> <span class="Apple-converted-space"> </span><a href="https://fado.dcc.fc.up.pt/">FAdo</a><span class="Apple-converted-space"> </span> <span class="Apple-converted-space"> </span><a href="https://www.w3.org/TR/scxml/">W3C SCXML specification</a></p>> 📄 **[[View formatted PDF version](https://drive.google.com/file/d/1NyITsb4kaaDsViAN4DK0i-jDMRbRwwLt/view?usp=share_link)](https://drive.google.com/file/d/1NyITsb4kaaDsViAN4DK0i-jDMRbRwwLt/view?usp=share_link)**

# GSoC 2026 Application Suraj Channappanavar: sympy.automata

## About Me

I am a junior in Computer Science at Arizona State University. I also work as a Teaching Assistant helping students with C and C++ programming challenges on [[pwn.college](https://pwn.college/)](https://pwn.college), a web-based cybersecurity training platform used in coursework at ASU.

My programming journey started with Java, where I learned the fundamentals of object-oriented design and algorithms. I then moved to C++, where I built [[regex-engine-core](https://github.com/suraj5030/regex-engine-core)](https://github.com/suraj5030/regex-engine-core), a regex engine implementing Thompson's construction, ε-closure, NFA simulation, and subset construction. I later rewrote the core in Python as direct preparation for this project.

My Python experience comes from two places. First, working through pwn.college CTF challenges, which are mostly written in Python, gave me strong ability to read and trace Python code. Second, I have built data science projects in Python, including an analysis of the TMDB 5000 Movie Dataset where I engineered features from JSON fields and built a logistic regression model to predict box-office success.

**SymPy contributions:**

[[PR #29489](https://github.com/sympy/sympy/pull/29489)](https://github.com/sympy/sympy/pull/29489) (open): Fixed `\left` being parsed as LTE in the LaTeX Lark parser.

[[Issue #29488](https://github.com/sympy/sympy/issues/29488)](https://github.com/sympy/sympy/issues/29488) (open): Reported the `\left`/LTE prefix conflict in the Lark grammar with a minimal reproducing example.

[[Issue #29467](https://github.com/sympy/sympy/issues/29467)](https://github.com/sympy/sympy/issues/29467) (open): Reported a separate Lark parser bug with a proposed fix. [[PR #29479](https://github.com/sympy/sympy/pull/29479)](https://github.com/sympy/sympy/pull/29479) was subsequently opened by another contributor confirming the validity of the report.

[[PR #29539](https://github.com/sympy/sympy/pull/29539)](https://github.com/sympy/sympy/pull/29539) (open): Added `accepts()` and `validate()` to `StateMachine` in `sympy/combinatorics/rewritingsystem_fsm.py`.

---

## 1. Introduction

Automata theory is a branch of mathematics that studies abstract machines and the languages they recognize. SymPy covers broad areas of mathematics but does not currently cover automata theory. This proposal delivers `sympy.automata` in three phases:

(1) DFA/NFA engine with closure operations and exports

(2) Regex to NFA, and GNFA state elimination

(3) DSL parser that compiles set-builder notation directly into minimal DFAs

`sympy.automata` will be a fully independent new module and will not build on or modify any existing SymPy code. SymPy's existing `StateMachine` in `sympy.combinatorics` is an internal implementation detail of the Knuth-Bendix rewriting system and is designed for that specific purpose. Reusing it as a foundation would mean inheriting constraints that do not belong in a general automata module. My contributions to `rewritingsystem_fsm.py` (PR #29539) were made to demonstrate familiarity with the existing codebase, not as a starting point for the new module.

| Tool | Gap |
|------|-----|
| automata-lib | No SymPy integration, no DSL, no regex-to-DFA |
| FAdo | Research-only, no student interface, no JSON I/O |
| JFLAP | Java desktop app, unusable in Python or Jupyter |
| sympy StateMachine | Internal use only, no `accepts()`, no NFA |
| **sympy.automata** | **Full DFA/NFA + regex + DSL + exports, inside SymPy** |

---

## 2. Phase 1: DFA/NFA Engine

A `DFA` class built using a builder pattern where the user assigns Q, Σ, δ, q₀, F and calls `finish()` to get a validated immutable object. Key methods include `accepts()`, `trace()`, `validate()`, `complement()`, `reversal()`, `union()`, `intersection()`, `equivalent()`, and `minimize()` via Hopcroft's algorithm.

The `NFA` class extends the transition function to δ: Q × (Σ ∪ {ε}) → 2^Q, supporting ε-transitions and multiple transition targets per symbol. It includes `epsilon_closure()` and `to_dfa()` via powerset construction. Exports include `to_json()` and `from_json()` for machine libraries, `to_scxml()` for embedded systems, and `save_dot()` for Graphviz.

```python
m = DFA.setup()
m.Q     = {"q_even", "q_odd"}
m.Sigma = {"0", "1"}
m.delta = {("q_even","0"): "q_odd", ("q_even","1"): "q_odd",
           ("q_odd", "0"): "q_even",("q_odd", "1"): "q_even"}
m.q0    = "q_even"
m.F     = {"q_even"}
dfa = m.finish()
dfa.accepts(["1010", "101"])   # {"1010": True, "101": False}
dfa.trace("10")                # [q_even --1--> q_odd --0--> q_even] ACCEPT
```

---

## 3. Phase 2: DSL Synthesis Engine ← Highlight

A Lark LALR(1) parser that compiles set-builder notation into minimal DFAs. The alphabet is declared inside the notation, which is mathematically correct and requires no extra arguments. Supported predicates are `begins_with`, `ends_with`, `contains`, `length_is`, `length_at_least`, `length_at_most`, `even_count`, and `odd_count`. Boolean composition maps AND to intersection, OR to union, and NOT to complement. The parser raises `RegularityError` at parse time for non-regular predicates.

---

## 4. Phase 3: Symbolic Regex Engine

`regex_to_nfa()` implements Thompson's construction using four NFA templates. `nfa.to_dfa()` uses powerset construction. `dfa.to_regex()` performs GNFA state elimination and returns the resulting regular expression with step snapshots for visualization.

---

## 5. Timeline (12 weeks, Large: 350 hours)

| Weeks | Deliverables |
|-------|-------------|
| 1–2 | DFA class, `accepts()`, `trace()`, `validate()`, `save_dot()` |
| 3 | `complement()`, `reversal()`, `union()`, `intersection()`, `equivalent()` |
| 4–5 | Hopcroft minimization, `to_json()`, `from_json()`, `to_scxml()` |
| 6 | NFA class, ε-closure, powerset construction (`to_dfa()`) |
| 7 | **Midterm**: Phase 1 complete |
| 8 | `regex_to_nfa()`, Thompson's construction |
| 9 | `dfa.to_regex()`, GNFA state elimination |
| 10–11 | DSL parser: Lark grammar, predicates, `generate()`, `RegularityError` |
| 12 | Sphinx docs, tutorials, final PR |

---

## 6. Real-World Applications

| Domain | Application |
|--------|-------------|
| Compilers | Tokenizer rules compiled to minimal DFAs, equivalence-checked before deployment |
| Embedded / automotive | Protocol FSMs validated and exported to SCXML for Qt or AUTOSAR |
| Security | Two sanitization patterns proven equivalent by `equivalent()` |
| CS education | Trace execution, visualize GNFA elimination, generate example strings |
| Bioinformatics | DNA motif patterns compiled to DFAs for symbolic sequence analysis |

---

## 7. References

Sipser, M. *Introduction to the Theory of Computation*, 3rd ed.

Hopcroft, J., Motwani, R., Ullman, J. *Introduction to Automata Theory, Languages, and Computation*

Thompson, K. "Programming Techniques: Regular expression search algorithm", CACM 1968

[[Lark Parser documentation](https://lark-parser.readthedocs.io/)](https://lark-parser.readthedocs.io/)

[[SymPy issue #25365](https://github.com/sympy/sympy/issues/25365)](https://github.com/sympy/sympy/issues/25365): existing request for automata support

Tirthankar Mazumder, [[GSoC 2023 Final Report: Rewrite LaTeX Parser](https://wermos.github.io/blog/gsoc/sympy/gsoc-2-the-final-status-report/)](https://wermos.github.io/blog/gsoc/sympy/gsoc-2-the-final-status-report/)

[[automata-lib](https://github.com/caleb531/automata)](https://github.com/caleb531/automata) &nbsp; [[FAdo](https://fado.dcc.fc.up.pt/)](https://fado.dcc.fc.up.pt/) &nbsp; [[W3C SCXML specification](https://www.w3.org/TR/scxml/)](https://www.w3.org/TR/scxml/)