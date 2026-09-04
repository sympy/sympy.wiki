## Personal Information

- **Name:** SalahDin Ahmed Salh Rezk  
- **Email:** [s-salahdin.rezk@zewailcity.edu.eg](mailto:s-salahdin.rezk@zewailcity.edu.eg), [salah2112004@gmail.com](mailto:salah2112004@gmail.com)  
- **GitHub:** [salastro](https://github.com/salastro)  
- **Location:** Cairo, Egypt  
- **Timezone:** UTC+2  
- **University:** Zewail City of Science and Technology  
- **Degree:** B.Sc. in Communication and Information Engineering, Minor in Fundamental Physics  
- **Expected Graduation:** 2027  

---

## Abstract

Symbolic integration is one of the central capabilities of any advanced calculator system (e.g. Mathematica). SymPy currently provides several integration strategies including heuristic methods, algorithmic approaches such as the Risch algorithm, and a rule-based integrator implemented in `sympy.integrals.manualintegrate`.

The `manualintegrate` module performs integration by recursively applying pattern-based rules similar to how integrals are solved manually. While this approach produces readable step-by-step results and supports a wide range of expressions, its current rule coverage is limited and many integrals involving special functions or structured products are not recognized.

The goal of this project is to extend the rule-based integration system in `manualintegrate`, focusing on improving support for special functions, structured products, and rule prioritization. The project will expand the set of integration rules, improve heuristics for rule selection, and ensure better compatibility with SymPy's symbolic simplification system.

---

## Benefits to the Project

- Expanding rule coverage enables SymPy to solve a broader class of integrals through pattern matching.  
- Rule-based integration produces human-readable results useful for education and symbolic workflows.  
- Improved rule selection reduces ambiguity and recursion overhead.  
- A systematic framework for adding rules simplifies future contributions.

---

## Deliverables

- Extension of the `manualintegrate` rule library  
- Improved heuristics for rule prioritization  
- Support for special functions (error functions, logarithms, polylogarithms)  
- Additional simplification and normalization rules  
- Expanded test coverage  
- Documentation for contributors  

All work will be submitted via pull requests to the SymPy repository.

---

## Prior Contributions to SymPy

- Support for `exp * trig / x` integrals ([#28345](https://github.com/sympy/sympy/pull/28345))  
- Error function + trigonometric integration rules ([#28295](https://github.com/sympy/sympy/pull/28295))  
- LIATE heuristic extension ([#27862](https://github.com/sympy/sympy/pull/27862))  
- Exponent simplification (`powsimp_rule`) ([#27839](https://github.com/sympy/sympy/pull/27839))  
- Dilogarithm support ([#28370](https://github.com/sympy/sympy/pull/28370))  
- Special function product support ([#28351](https://github.com/sympy/sympy/pull/28351))  
- `erfc` rewrite rule ([#27863](https://github.com/sympy/sympy/pull/27863))  
- `erf * ln` integrals ([#28350](https://github.com/sympy/sympy/pull/28350))  

Experience gained:

- `manualintegrate` rule hierarchy  
- SymPy pattern matching  
- Recursive rule application  
- Testing framework  

---

## Discussions and Prior Involvement

Example unresolved integral:

$$
\int \frac{\log(x+1)}{x(x+1)} \, dx
$$

Related issues:

- [#28358](https://github.com/sympy/sympy/issues/28358)  
- [#27586](https://github.com/sympy/sympy/issues/27586)  

These discussions highlight limitations in handling substitutions and special functions.

---

## Technical Approach

### Architecture of `manualintegrate`

Key functions:

- `integral_steps(integrand, symbol)` builds a rule tree  
- `manualintegrate(f, var)` evaluates it  

Rule combinators:

- `do_one`  
- `alternatives`  
- `condition`  

Core rule types:

- `power_rule`  
- `exp_rule`  
- `add_rule`  
- `mul_rule`  
- `trig_rule`  
- `parts_rule`  

Fallback strategies include substitution, rewriting, and simplification.

---

### Expanding the Rule Library

Target function classes:

- Error functions (`erf`, `erfc`)  
- Fresnel integrals  
- Exponential integrals (`Ei`, `E1`)  
- Trigonometric integrals (`Si`, `Ci`)  
- Hyperbolic integrals (`Shi`, `Chi`)  
- Gamma functions  
- Zeta function  
- Polylogarithms  
- Lambert W  

Approach:

- Adapt rules from RUBI  
- Integrate into SymPy architecture  
- Support products, compositions, and quotients  

---

### Improving Rule Selection

- Analyze rule ordering  
- Prioritize high-probability matches  
- Reduce unnecessary recursion  

---

### Expression Normalization

- Algebraic simplification  
- Expression rewriting  
- Improved pattern matching compatibility  

---

## Timeline

### Phase I

**Weeks 1–3**
- Review architecture  
- Design structured product rules  
- Implement initial rules  

**Weeks 4–6**
- Extend special function coverage  
- Improve tests  
- Submit pull requests  

---

### Phase II

**Weeks 7–9**
- Analyze rule ordering  
- Implement prioritization heuristics  
- Benchmark improvements  

**Weeks 10–11**
- Add normalization steps  
- Refactor rules  

---

### Phase III

**Week 12**
- Final testing  
- Documentation  
- Final report  

---

## Time Commitment

20–25 hours per week during the coding period, with continued contributions afterward.

---

## Future Work

- Integration with MatchPy  
- Partial adoption of RUBI rule sets  

---

## Why I Am a Good Fit

- Direct contributions to `manualintegrate`  
- Experience with SymPy internals  
- Strong mathematical background  
- Proven contribution track record  

---

## References

1. SymPy GSoC Ideas  
   https://github.com/sympy/sympy/wiki/GSoC-Ideas  

2. NIST Digital Library of Mathematical Functions  
   https://dlmf.nist.gov  

3. RUBI  
   https://rulebasedintegration.org  

4. MatchPy  
   https://github.com/HPAC/matchpy  