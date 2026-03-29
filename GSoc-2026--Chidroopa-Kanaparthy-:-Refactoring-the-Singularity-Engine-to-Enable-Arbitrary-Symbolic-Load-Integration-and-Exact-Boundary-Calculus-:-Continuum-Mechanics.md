# About Me

| **Heading**  |  **Details** |
|---|---|
| **Name**  | Chidroopa Kanaparthy  |
| **Email**  | chidroopak10@gmail.com  |
| **University** |  [Maharaja Agrasen Institute of Technology, India](https://www.mait.ac.in/) |
| **Github profile**  | [Chidroopakanaparthy](https://github.com/Chidroopakanaparthy)  |
| **Time zone**  |  IST (UTC +5:30) |

## Personal Background  

I am a Computer Science student with a cgpa of 9.43/10 at MAIT, Delhi, India. I began programming in the 8th grade as part of my coursework and continued pursuing it due to a growing interest and passion for problem-solving.My university curriculum further encourages consistent engagement with coding and computational thinking. In my second semester, I was introduced to Engineering Mechanics, which sparked my interest in the mathematical modeling of physical systems and led me to explore the beam analysis capabilities in SymPy to practice problems.

I am actively exploring Machine Learning and Data Science through project-based learning, primarily using Python. I also practice data structures and algorithms through platforms like LeetCode to maintain and strengthen my problem-solving skills.

Being a **SheFi Season 16 Scholar** taught me how to stay productive in fast-moving, selective technical circles. I've learned how to manage tight deadlines, and I’m fully ready to put in the 350 hours and I’ve got the discipline to handle the technical deep-dives and the constant iteration that comes with SymPy’s review standards.

Although my curriculum does not deeply cover structural analysis or continuum mechanics, I have taken the initiative to study these topics independently. I am currently learning from courses offered through MIT OpenCourseWare, NPTEL (by IITs), and Coursera. As part of this process, I apply the concepts I learn by implementing and testing them using SymPy, which helps me better understand both the mathematical theory and the library’s core design.

## Programming Details 

I primarily use Python as my main programming language and am proficient with libraries such as NumPy, Pandas, Matplotlib, Seaborn, and Scikit-learn. I am also currently studying deep learning and working with PyTorch. In addition, I have working knowledge of frontend technologies including HTML, CSS, and JavaScript. I have applied my backend skills using Python and MySQL to develop a Gym Management System.

I am comfortable using Git for version control and collaboration. For development, I primarily use VS Code due to its flexibility and rich plugin ecosystem. I also use Google’s Antigravity tools to improve efficiency during debugging and development.

## Contributions to SymPy  

I made my very first pull request in Opensourse in the sympy repository and since then i have made multiple of them here itself. I am an active contributor to the physics.continuum_mechanics and solvers modules. Managing these concurrent pull requests has given me a deep understanding of SymPy's internal integration pipeline and the rigorous testing standards required for core-level changes.

* [PR #29339: Internal Mechanics Improvements in `Physics.continuum_mechanics` (Open)](https://github.com/sympy/sympy/pull/29339) 
  - Key Learning: This gave me a behind-the-scenes look at how integration constants are synchronized across different beam segments, a core skill I'll need for the Multi-Span manager. This was also the one where i had my first interaction with any mentor which taught me how we communicate in Opensource.
 
* [PR #29411: Enhancing `Solver` Robustness (Open)](https://github.com/sympy/sympy/pull/29411)
  - Key Learning: Working on this helped me understand the solvers module's interaction with physics objects. I learned how to handle symbolic variables like $L/2$ that often cause `Piecewise` evaluation errors.

* [PR #29551: Fixed `SingularityFunction` `fdiff` and generalized the negative exponents, standardized `Beam` naming](https://github.com/sympy/sympy/pull/29551)
  - Key Learning: While exploring these modules for Gsoc I found some errors in the docstring of `fdiff` and that `fdiff` can't support arbitrary negative integer exponents, it used a hard coded list which might cause error while integrating transcendental loads, which often require high-order symbolic differentiation. In `Beam` module i found some inconsistent internal attribute naming, so i made changes and initialzed them in `Beam.__init__`.

* [PR #29449: Refactoring `Macaulay` and `Singularity` Logic (Open)](https://github.com/sympy/sympy/pull/29449)
  - Key Learning: This PR taught me how `Beam` objects internally store and manipulate load strings. I discovered that hard-coding load types is a major bottleneck for supporting arbitrary symbolic expressions.

* [PR #29332: Fixing `ValueError` and `AccumBounds` in Series/Limits (Open)](https://github.com/sympy/sympy/pull/29332)
  - Key Learning: This was a deepdive into the series expansion engine. Even though I'm still debugging some CI failures in the module-level tests, this PR taught me exactly how local changes in `AccumBounds` can ripple through the entire limit engine, knowledge I'll need when refactoring the `Singularity` core.

* [PR #29428: Conflict Resolution & Version Control (Closed)](https://github.com/sympy/sympy/pull/29428)
  - Key Learning: Although closed due to a merge conflict, this PR was a lesson in Git rebase and community coordination. It taught me the importance of modularity in code to avoid large-scale conflicts in the future and the rules of communication here at SymPy.

## **GSoC 2026 Proof of Concept**
I have created a standalone repo **[Beam-Demo](https://github.com/Chidroopakanaparthy/Beam-Demo)** that demonstrates a manual version of the $F(x)-F(a)$ logic for a $\sin(x)$ load. This POC successfully solves the deflection for a beam that the current SymPy version fails to integrate.

### Favorite Feature in SymPy  
One of my favorite features in SymPy is `piecewise_fold`. Its ability to simplify and consolidate nested conditional expressions into a continuous, solvable mathematical form is valuable in beam mechanics. It enables the transformation of segmented load definitions into unified symbolic expressions, makeing exact symbolic physics possible.

# The Project :

**Continuum Mechanics : Refactoring the Singularity Engine to Enable Arbitrary Symbolic Load Integration and Exact Boundary Calculus**

**Project Length** - 350 hours.

## Overview and Motivation

While exploring the beam module, I discovered a significant Analytical Gap. Right now, if I want to model a sine-wave wind load, I'm forced to use Taylors approximations. This feels wrong for a library built on exact symbolic math. The module is highly optimized for Macaulay’s method using `SingularityFunction`, which works seamlessly for polynomial loads (e.g., point loads, uniformly distributed loads, and ramps). However, for non-polynomial loads (e.g., $q(x) = \sin(x)$ or $e^x$), the system currently requires users to manually derive approximations or use Taylor expansions.

This limitation is also reflected in the documentation, which constrains load definitions to polynomial forms. As a result, users working with realistic engineering scenarios such as aerodynamic pressure distributions or thermal gradients encounter a barrier when attempting to model these systems symbolically.

**Architectural Insight** : 

During my recent work on multiple pull requests in this module, I explored potential approaches to support non-polynomial loads, including a Taylor-series-based fallback. While this demonstrated feasibility, it also highlighted a deeper architectural issue: handling this limitation at the Beam module level leads to extensions rather than a principled solution.

Through discussions with my mentor, Tom van Woudenberg, it became clear that this is a core-level problem. If the integration engine cannot natively handle a class of symbolic expressions, the right place to address it is within the core framework, not through module level fixes.

**A Core-First Approach Proposed** :

This project follows a core-first strategy by enhancing the `SingularityFunction` within SymPy’s core, particularly its integration mechanics. I aim to enable the `Beam` module to support arbitrary symbolic loads natively to operate on general expressions without requiring approximation.

I'm moving away from surface level fixes in the `Beam` module. By focusing on the core integration of `SingularityFunctions`, the solution becomes permanent and mathematically sound for every module that uses them. The `Beam` module can now seamlessly support a broader class of load functions while maintaining consistency with existing workflows. This not only solves the load-application problem but also resolves long-standing symbolic placement bugs (e.g., [#26639](https://github.com/sympy/sympy/issues/26639)) by providing a mathematically rigorous boundary calculus.

### Expected Impact

- By fixing this at the core, this project is not just to add a feature, we're finally fixing long-standing symbolic placement bugs like [#26639](https://github.com/sympy/sympy/issues/26639) that have been a headache for the physics module for years.
- Since `SingularityFunction` is part of the core symbolic system, improvements at this level extend beyond the Beam module and benefit other physics and engineering applications relying on singularity-based formulations.

### Motivation

My goal for this project is to evolve the Beam module from a polynomial-focused solver into a more general symbolic structural analysis tool. By aligning the implementation with SymPy’s core philosophy of exact symbolic computation, this work aims to provide engineers and researchers with a system that is both mathematically rigorous and practically expressive.

## Relationship to Past Development

I’ve identified specific gaps in the current implementation that prevent the module from reaching its full symbolic potential. Specifically:

* **Bridging the Analytical Gap**
  
  * [PR #29233 (Singularity Mechanics)](https://github.com/sympy/sympy/pull/29233): This PR did a great job making polynomial singularity calculus more robust. However, it stopped at polynomials. My work picks up where #29233 left off, extending that same mathematical rigor to trigonometric and exponential loads by moving the integration logic into a Piecewise fallback in the core.
    
  * [PR #27130 (Structural Types)](https://github.com/sympy/sympy/pull/27130): Jason Moore has pointed out that expanding structural configurations is a priority. My work is the other half of this goal. While [#27130](https://github.com/sympy/sympy/pull/27130) adds the containers, my project adds the physics (complex loads) that these structures need to handle.

* **Solving Existing Math Blocks**
  
  * [Issue #26639 (Symbolic Placement)](https://github.com/sympy/sympy/issues/26639): This is a long-standing headache where the solver can't reason about boundaries for variables like $x = L/2$. By refactoring `SingularityFunction` to use a Piecewise boundary calculus, I’m providing the exact mathematical framework needed to kill this symbolic ordering bug for good.
    
  * [Issue #26570 (Multi-Hinge Correctness)](https://github.com/sympy/sympy/issues/26570): I’ve been following the recent fixes for internal hinges closely. Since a hinge introduces a physical break in the slope equation while keeping deflection continuous, my `Piecewise` refactor has to be handled carefully here. I’ll ensure the new exact-integration logic doesn't mess with the way [#26570](https://github.com/sympy/sympy/issues/26570) handles matching conditions at hinge nodes, specifically the logic that forces the internal moment to zero while allowing the slope to jump. My goal is to keep these boundary constraints intact even when the integration moves into the core.
 
The [GSoC idea list](https://github.com/sympy/sympy/wiki/GSoC-Ideas#continuum-mechanics-create-a-rich-2d-beam-solving-system) mentions moving toward 3D beams and frames. Honestly, those features are math-blocked right now because the core can’t integrate transcendental loads exactly. By fixing the Singularity Engine first, I’m building the foundation that the 3D and frame modules will eventually sit on.

## Implementation plan

I plan to fix the Core engine first, if the foundation (SingularityFunction) is solid, the Beam module refactor becomes much simpler.
I have divided the implementation into five major phases, each targeting a specific layer of the system.

### **Phase 0: Core Investigation - SingularityFunction**

- Audit the current implementation of `SingularityFunction` in the SymPy core.  
- Identify failure cases involving non-polynomial load integration.  
- Formally define the required integration behavior using boundry defined calculus.  
- Map how `integrate()` interacts with singularity-based expressions.  

---

### **Phase 1: Enhancing the Singularity Engine**

- I will prioritize the Exact Symbolic Representation using the $\langle x - a \rangle^0$ activation strategy. Taylor expansions will be treated as a secondary fallback engine, triggered only if the core `integrate()` cannot resolve a closed-form solution.
- Extend `_eval_integral` to support arbitrary symbolic expressions.  
- Implement Piecewise-based integration for non-polynomial loads.  
- Introduce boundary continuity logic using ($F(x) - F(a)$).  
- Integrate `piecewise_fold` to simplify symbolic results and prevent expression bloat.

---
  
### **Phase 2: Refactoring the Beam Module**

- Update `Beam.apply_load` to accept general symbolic expressions.  
- Remove polynomial-only assumptions in load handling.  
- Simplify integration pipeline by channeling calculus to the core engine.  
- Resolve symbolic placement issues (e.g., [#26639](https://github.com/sympy/sympy/issues/26639)).  

---
  
### **Phase 3: Solver Compatibility & Stability**
- Ensure `solve_for_reaction_loads` works with Piecewise expressions.
- Use `piecewise_fold` and `simplify` to ensure the equations passed to `linsolve` are structurally sound. 
- Ensure .subs() correctly evaluates the proper branch of the Piecewise load. 
- Symbolically verify that $\sum F_y = 0$ and $\sum M = 0$ for transcendental loads.

---

### **Phase 4: Numerical Evaluation & Validation**
- Ensure Piecewise outputs are compatible with `lambdify` for high-performance numerical evaluation.  
- Support smooth curves for $\sin(x)$ and $\exp(x)$ loads. Focus on plotting accuracy at the points of discontinuity. 
- Implement `beam.simplify_output()` to reduce nested `Piecewise` structures.
  
---

### **Phase 5: Testing, Validation & Documentation**
- Develop extensive test (20+) cases for transcendental and mixed loads.  
- Perform regression testing to preserve existing functionality.  
- Create documentation and example notebooks demonstrating new capabilities.  

---

## Development Strategy

Each phase will begin with a dedicated Pull Request containing well-scoped subtasks.  
The implementation will follow an incremental approach, ensuring that each phase is : Fully Tested, Backward compatible and Ready for integration.
This structured workflow ensures steady progress while maintaining stability across the SymPy codebase.

## **Phase 0: Core Investigation - SingularityFunction**

The current limitation is not just an implementation gap but a systemic restriction in how symbolic integration interacts with singularity-based expressions. The current system fails for expressions of the form:
```python
    f(x) * SingularityFunction(x, a, n) 
```
when f(x) is non-polynomial (e.g., sin(x), exp(x)).

This happens because:
- `_eval_integral assumes` polynomial structure and `integrate()` cannot resolve mixed symbolic-singularity products.
- there exists no fallback for general symbolic functions.

#### **Proposed Solution**

#### **0.1 Audit the Codebase**
* Analyze :
  - `singularity_functions.py` to understand how loads are currently represented and manipulated symbolically
  - `_eval_integral` logic to identify why it fails when combined with more general symbolic expressions.
  - interaction with `integrate()` function to trace the interaction with `_eval_integral` to find the exact point where non-polynomial expressions break the integration pipeline.
    
* Identifing all failure patterns:
  - The system is not designed to handle **Transcendental functions** (e.g., sin(x), exp(x)) symbolically in combination with singularity functions.
  - Expressions involving **Symbolic constants** (e.g., `k*sin(x)` or loads applied at $`L/2`$) often lead to inconsistencies or ordering issues, especially when the system tries to evaluate or compare symbolic boundaries.
  - **Nested or complex expressions** are not handled robustly,leading to either integration errors

#### **0.2 Mathematical Specification**
* Define the correct symbolic behavior using: $F(x)−F(a)$ <br>
Where:
  - 𝐹(𝑥) = ∫ 𝑓(𝑥) 𝑑𝑥
  - 𝑎 is the load start location
 Which Ensures the *Physical Continuity*, *Correct Boundary Behavior* and proper *Compatibility with Beam Theory*.

#### **0.3 Mapping the Integration Flow** 
* Trace how `integrate(expr, x)` delegates to `_eval_integral`.
* Then Identify where to inject new logic without breaking the existing flows.
  
----

## **Phase 1: Enhancing the Singularity Engine**

This phase addresses the root limitation by extending the symbolic capabilities of `SingularityFunction`

#### **1.1 Detection of Non-Polynomial Products**

Expressions like : `sin(x) * SingularityFunction(x, a, 0)` are treated as generic `Mul` objects which prevents SymPy from applying any specialized integration logic.

#### **Proposed Solution**

- **Detection Logic** : introduce a logic to detect when a `SingularityFunction` is multiplied by a general symbolic expression (e.g., sin(x), exp(x)).
- Then route them through a more appropriate **symbolic integration pathway**.

#### **1.2 Piecewise-Based Integration Strategy**

There exists no **Exact Symbolic Representation** for non-polynomial loads.

#### **Proposed Solution**

* Transform `f(x) * SingularityFunction(x, a, n)` into mathematically correct Piecewise representation :
 
  ```python
  Piecewise(
    (0, x < a),
    (integrate(f(x), x) - F(a), x >= a)
  )
  ````
  then simplfy using `piecewise_fold()`.
* This allows us to represent the integral in a clean and exact symbolic form without relying on approximations.

#### **1.3 Ensuring Boundary Continuity**
Native integration introduces incorrect constants, which leads to discontinuities in shear and moment diagrams.

#### **Proposed Solution**

* Explicitly enforce: 𝐹(𝑥) − 𝐹(𝑎)
* This ensures that :
   - shear force begins correctly
   - bending moment remains physically meaningful
   - and no artificial jumps appear in the solution (like the case of $e^x$).

#### **1.4 Extending `_eval_integral` Safely**
The current `_eval_integral` implementation assumes polynomial expressions, causing failures or incorrect results when handling products with non-polynomial functions.

#### **Proposed Solution**

* Modify `SingularityFunction._eval_integral(self, x)` in a controlled way so that *existing polynomial behavior remains unchanged*, *new logic is only triggered when necessary*.
* Ensureing backward compatibility while extending functionality.

#### **1.5 Adding Stability and Safety Checks**
The introduction of generalized symbolic integration increases the risk of instability,including infinite recursion, failures on non-integrable expressions making debugging difficult.

#### **Proposed Solution**
* Fallback to `NotImplementedError` for non-integrable functions
* Early validation of expressions
* Provide clear error messages instead of silent failures

---

## **Phase 2: Refactoring the Beam Module**
This phase adapts the `Beam module` to leverage the enhanced core engine, removing legacy constraints and enabling seamless support for arbitrary symbolic load expressions.

#### **2.1 Generalizing Load Input**
`Beam.apply_load` implicitly assumes polynomial loads.

#### **Proposed Solution**
* I will update the apply_load method to accept any valid symbolic expression, rather than restricting users to polynomial loads.
* `beam.apply_load(sin(x), a, order=0)`
* Making the interface more intuitive and aligns it with how users naturally describe loads.

#### **2.2 Simplifying Load Processing Pipeline**
The Beam module currently contains workaround logic to compensate for limitations in the core integration engine. it relies on manual singularity manipulation and * implicit polynomial assumptions.

#### **Proposed Solution**
* Once the core engine is capable of handling integration properly, the Beam module no longer needs to work around its limitations.
* Simplify the internal pipeline so that it directly relies on SymPy’s integration system instead of manually constructing singularity expressions.
* Replacing it with `integrate(load_expression, x)` channeling all symbolic complexity to the core.

#### **2.3 Fixing Symbolic Placement Issues ([#26639](https://github.com/sympy/sympy/issues/26639))**
Expressions such a $x = L/2$ fail due to ordering ambiguities as the present system relies on comparisons that do not work reliably with symbolic values.

#### **Proposed Solution**
* By using a Piecewise-based approach to explicitly define behavior around boundaries, avoiding reliance on symbolic ordering comparisons and ensuring mathematically consistent results.
* Preperly defining `left-limit behavior` and `right-limit behavior`

---

## **Phase 3: Solver Compatibility & Stability**
The enforcement and validation of equilibrium conditions for transcendental and mixed symbolic loads will be implemented in this phase, where the reaction solver is adapted to process `Piecewise` expressions and ensure physically consistent results.

#### **3.1 Generalizing Load Input**
`solve_for_reaction_loads()` assumes relatively simple algebraic expressions and doesn't fully support Piecewise outputs generated.

#### **Proposed Solution**
* Normalize `Piecewise` expressions using `piecewise_fold` and `simplify` to reduce nested conditions and ensure consistent structure.
* Substitute boundary values carefully using `.subs()` ensuring the correct branch is evaluated.
* Evaluate expressions at critical points (e.g., just before and after supports or loads) to correctly capture discontinuities.
* Ensure that the final system of equations passed to `solve_for_reaction_loads()` is free of ambiguous symbolic conditions
* Introduce controlled simplification or restructuring of equations to maintain solvability without losing correctness.

#### **3.2 Maintaining Physical Equilibrium**
With more complex symbolic expressions, there is a risk that computed results may violate fundamental physical laws if not explicitly validated.

#### **Proposed Solution**
* Ensure $∑Fy​=0,∑M=0$ holds for **Transcendental Loads** and **Mixed Symbolic systems**
* Symbolically integrating load expressions to compute resultant forces and moments

#### **3.3 Improve Solver Robustness**
More complex symbolic expressions may lead to edge cases where solving becomes unstable, ambiguous, or computationally difficult.

#### **Proposed Solution**
* Ensure solver stability by simplifying expressions before solving
* Ensure `linsolve` compatibility
* Introducing fallback simplification and validation steps for complex symbolic systems.

---

## **Phase 4: Numerical Evaluation & Validation**
This phase ensures that the Exact Symbolic results are actually usable for engineers who need numbers, plots, and clean reports.

#### **4.1 Bridging Symbolic and Numerical: lambdify Support**
Symbolic results are only useful if they can be evaluated numerically.

#### **Proposed Solution**
* `lambdify Compatibility`: Ensure that the generated `Piecewise` beam equations (Shear, Moment, Deflection) are optimized for lambdify. This allows users to export their beam solutions to NumPy or SciPy for high-performance engineering analysis.
* Update the plotting backend to handle non-polynomial curves. Instead of approximations, the plots will use a high-density sampling strategy to correctly represent the curves of trigonometric and exponential load distributions.

#### **4.2 Mitigating Expression Bloaty**
Piecewise expressions generated from exact symbolic integration can become large and difficult to interpret, reducing usability.

#### **Proposed Solution**
* I will introduce `beam.simplify_output()` to **reduce expression complexity**, **improve readability** and **preserve exactness**.
* Use `piecewise_fold` to prevent the expression explosion that happens when multiple loads are added.

---

## **Phase 5: Testing, Validation & Documentation**
This stage validates the correctness and reliability of the developed system while making the new functionality accessible through clear documentation and practical examples.

#### **5.1 Build a Comprehensive Test Suite**
The current test coverage does not include non-polynomial or complex symbolic load cases, leaving potential gaps in reliability.

#### **Proposed Solution**
* Add 20+ test cases covering:
   - Trigonometric load
   - Exponential loads
   - log(x) loads
   - Mixed load scenarios
* Ensure the new functionality works reliably across different cases.

#### **5.2 Ensure Backward Compatibility : Regression Testing**
Enhancing the core integration logic introduces the risk of breaking existing polynomial-based workflows.

#### **Proposed Solution**
All existing tests will be run to confirm that:
* Current functionality is unaffected
* Polynomial-based workflows remain stable

#### **5.3 Creating Practical Examples**
Develop examples based on real engineering scenarios such as:
 * Hydrostatic pressure distributions
 * Sinusoidal loading patterns
 * Thermal gradient models, etc.

#### **5.4 Improving Documentation**
Include:
 * Jupyter notebooks with step-by-step examples
 * API documentation for new capabilities
 * Explanation of Piecewise-based mechanics

---

## Risk Analysis & Mitigation
Refactoring a core class like SingularityFunction involves high-stakes changes to SymPy’s symbolic engine. I have identified the following primary risks and the strategies I will use to neutralize them:

|   Technical Risk      | Potential Impact               | Mitigation Strategy                                  |
|-----------------------|--------------------------------|---------------------------------------------------------|
| 1. Expression Bloat      | `Piecewise` outputs for multiple complex loads can become highly nested and unreadable. | I will implement a Simplification Pass using `piecewise_fold` and `simplify` only at the end of the integration chain to keep the final output clean. |
| 2. Integration Failure   | SymPy's core `integrate` may return an unevaluated `Integral` object for highly complex transcendental loads.| I will implement a Tiered Solver which will attempt exact integration first, but provide a `Taylor Series` fallback with a user-defined order to ensure a result is always produced in case of failure.|
| 3. Boundary Discontinuity| Naive integration of $f(x) \cdot \langle x-a \rangle^0$ can introduce incorrect constants, causing jumps in shear or moment diagrams. | I will explicitly enforce the $F(x) - F(a)$ definite integral logic within `_eval_integral` to ensure physical continuity at every load boundary.|
| 4. Matrix Singularity    | Solving for reaction loads with `Piecewise` expressions might lead to unsolvable systems in `linsolve`. | I will add a Degree of Freedom (DoF) Validator and utilize `nsimplify` to stabilize the system of equations before passing them to the solver.|
| 5. Regression Errors     | Changes to the core engine might break existing polynomial-based beam tests or other physics modules. | I will maintain a Continuous Regression Suite, running all existing `continuum_mechanics` and `singularity` tests after every core-level commit.|

---

# Proposed Timeline

## **May 1th - May 24th: Community Bonding Period**

### **Goal: Community Bonding and Initial Improvements**
- Study `singularity_functions.py` and existing `_eval_integral` behavior
- Finalize my existing PRs to prepare a stable working branch
- Discuss approach and edge cases with mentor
- Identify all possible failure cases
- Begin coding early if prior discussions are complete

---

## **Week 1-4 (May 25th - June 22th): Phase 1 — Core Engine Development**

### **Week 1 : Detection Layer**
- Implement **detection** for `Mul(SingularityFunction, Expr)`
- Add helper functions to identify non-polynomial expressions
- Create minimal test cases to reproduce current failures

### **Week 2 : Piecewise Integration Implementation**
- Implement **transformation**: $𝑓(𝑥) ⋅ 𝑆(𝑥−𝑎) → Piecewise$
- Integrate with `piecewise_fold()`
- Test with `sin(x)`, `exp(x)`

### **Week 3 : Boundary Continuity Logic**
- Implement: $F(x)−F(a)$
- Ensure shear **starts** from 0 at load boundary and no **artificial jumps** occur.
- Validate against beam problems

### **Week 4 : Stability & Core Validation**
- Add **recursion guards** and handling for non-integrable expressions
- Write 15–20 unit tests for **Transcendental loads**, **Mixed symbolic expressions**
- Optimize performance for standard polynomial cases

----

## **Week 5-7 (June 23th - July 21th): Phase 2 : Beam Module Refactor**

### **Week 5 : `apply_load` Generalization**
- Refactor `Beam.apply_load` to accept **arbitrary symbolic expressions**
- Remove polynomial-only assumptions
- Ensure backward compatibility for all legacy `Beam` scripts

### **Week 6 : Integration Pipeline Simplification**
- Replace manual singularity handling with `integrate(load_expression)`
- Clean internal logic to rely fully on core engine
- Test with mixed load scenarios

### **Week 7 : Symbolic Placement Fix & Multi-Span Prep**
- Fix issues with symbolic positions like $`L/2`$
- Implement boundary-aware evaluation using `Piecewise` core
- Ensure the system can define behavior correctly across multiple span boundaries.

---

## **Mid Evaluation (July 6th - July 10th)**

#### Deliverable:
* Exact symbolic integration working for:
   - `sin(x)`
   - `exp(x)`
* Stable `_eval_integral` handling non-polynomial loads
* Passing core-level test suite

---

## **Week 8-9 (July 13st - July 27th): Phase 3 — Solver Adaptation**

### **Week 8 : Solver Compatibility & Normalization**
- Update `solve_for_reaction_loads()` to handle Piecewise expressions
- Use `piecewise_fold` and `simplify` before passing equations to `linsolve`.
- Ensure correct branch evaluation during boundary value substitution `(.subs())`.

### **Week 9 : Solver Stability & Edge Cases**
- Implement **expression simplification before solving** and **structured equation setup**
- Handle edge cases where `linsolve` encounters complex transcendental coefficients.
- Validate: $∑𝐹𝑦 = 0,∑𝑀 = 0$ symbolically for the final solution.
  
---

## **Week 10-11 (July 28th - August 11th): Phase 4 — Visualization & Output**

### **Week 10 : Numerical Evaluation (`lambdify`) & Visualization**
- Ensure generated `Piecewise` equations are optimized for `lambdify` compatibility (NumPy/SciPy).
- Update plotting functions to support smooth curves for non-polynomial load distributions.
- Improve SFD/BMD rendering accuracy at points of discontinuity.

### **Week 11 : Output Simplification**
- Implement `beam.simplify_output()` to reduce expression bloat.
- Target Zero-Branch removal and redundant condition merging for readable results.
- Ensure symbolic text outputs clearly mark shear jumps and moment peaks.

---

## **Week 12 (August 12th - August 18th): Phase 5 — Testing & Documentation**

### Goal: Validation & Usability
* Add comprehensive test suite:
  - 20+ cases (trigonometric, exponential, mixed loads)
* Run full suite to ensure no breakage in `physics.continuum_mechanics`.
* Create:
  - Jupyter notebooks
  - Real-world engineering examples
  - Hydrostatic loads
  - Sinusoidal loads

---

## **Week 13 ( August 19th - August 25st): Final Report and Wrap-up**

### **Goal: Project Completion and Documentation**
- Compile a detailed final report covering:
  - Overview of the entire project.
  - Implemented methodologies and features.
  - Challenges faced and solutions applied.
  - Future scope and potential improvements.
- Ensure all PRs are merged and documentation is complete.

This timeline ensures that the core mathematical engine is stabilized before higher-level modules are refactored, maintaining both architectural integrity and incremental deliverability throughout the project.

---

## **Summary Timeline Table**

| Week | Dates                  | Focus Area                     | Key Deliverables                                       |
|------|------------------------|--------------------------------|---------------------------------------------------------|
| -    | May 1 - May 24         | Community Bonding              | Audit `_eval_integral`, map failures, design strategy, early coding | 
| 1    | May 25 – May 31        | Core Engine - Detection.       | Implement `Mul` detection for Singularity/Expr, map failure points |
| 2-3  | June 1 – June 14       | Piecewise Integration          | Implement transformation, integrate `piecewise_fold`, test|
| 4    | June 15 – June 21      | Continuity Logic & Stability   | Enforce boundary continuity, add recursion guards/Tiered Solver |
| 5-6  | June 22 – July 5       | Beam Module Refactor           | Generalize `apply_load`, simplify pipeline to rely on core engine|
| Mid  | July 6 – July 10       | Midterm Evaluation             | Working symbolic core for transcendental loads; passing tests.|
| 7-8  | July 14 – July 24      | Solver Adaptation              | Normalize `Piecewise` for `linsolve`, fix symbolic placement ($L/2$) |
| 9    | July 25 – July 31      | Physical Validation            | Enforce Multi-span $C^0/C^1$ continuity and $\sum F=0$ audits|
| 10   | Aug 1 - Aug 7          | Numerical Reliability          | Optimize for `lambdify`, support smooth plots for `sin(x)/exp(x)`|
| 11   | Aug 8 - Aug 12         | Output Optimization            | Implement `beam.simplify_output()` |
| 12   | Aug 13 - Aug 16        | Final Testing                  | 20+ mixed load test cases, regression suite, Jupyter examples |
| -    | Aug 17 - Aug 24        | Final Submission               | Comprehensive project report, merged PRs, final documentation | 

## Any Plans/Commitment (During GSoC):-
*  I do have my semester examinations scheduled from May 22nd to approximately June 10th, which overlaps with the early weeks of the coding phase (Weeks 2–3). However, I have planned for this in advance by starting early the community bonding period and early coding weeks and ramp up to 45+ hours immediately on June 11th to handle the Piecewise integration implementation, ensuring all milestones are met before the midterm evaluation. I will maintain steady progress during the exam period with a reduced but consistent schedule. 
* In the unlikely event of any delays I will communicate with my mentor proactively and adjust my schedule and dedicate additional hours in subsequent weeks to stay on track.

## Commitments During GSoC
I will be fully committed to the GSoC project and plan to dedicate 40–45 hours per week throughout the coding period. Any time missed will be informed early and be compensated in the following weeks.

## Post GSoC
I intend to continue contributing to SymPy beyond the GSoC period, building on the work done during the project. In particular, I plan to explore the mathematical core of SymPy in greater depth. I am genuinely interested in understanding and improving the underlying mathematical engine, and I see this project as a starting point for deeper, long-term involvement with the community.

## References :

* [Discussion with Mentors in mailing list](https://groups.google.com/g/sympy/c/waOD96T0vrg)

* [SymPy Continuum Mechanics documentation](http://docs.sympy.org/latest/modules/physics/continuum_mechanics/index.html#continuum-mechanics)

* [SymPy `Singularity` Function documentation](https://docs.sympy.org/latest/modules/functions/special.html#sympy.functions.special.singularity_functions.SingularityFunction)

* [SymPy `Beam` documentation](https://docs.sympy.org/latest/modules/physics/continuum_mechanics/beam.html)

* [Saiadaya Udayagiri's Prposal (Contributor Gsoc'25)](https://github.com/sympy/sympy/wiki/GSOC-2025-Application-UDAYAGIRI-SAIBABU:Strengthening-Structure2d:-Enhancing-SymPy%E2%80%99s-2D-Beam-Analysis-Capabilities)

* [Tutorial: Solving Beam Bending Problems](https://docs.sympy.org/latest/tutorials/physics/continuum_mechanics/beam_problems.html)

* [Mechanics of Materials III: Beam Bending](https://www.coursera.org/learn/beam-bending)

* [Mechanics & Materials I (MIT OpenCourseWare)](https://ocw.mit.edu/courses/2-001-mechanics-materials-i-fall-2006/)

* [Continuum Mechanics, IIT Guwahati](https://nptel.ac.in/courses/112103167)

* [Strength of Materials, IIT Roorkee](https://nptel.ac.in/courses/112107146)

* [Issue #26639](https://github.com/sympy/sympy/issues/26639)