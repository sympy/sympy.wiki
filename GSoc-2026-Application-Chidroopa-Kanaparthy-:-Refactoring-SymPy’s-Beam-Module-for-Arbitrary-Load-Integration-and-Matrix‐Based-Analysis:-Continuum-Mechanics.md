# About Me

| **Heading**  |  **Details** |
|---|---|
| **Name**  | Chidroopa Kanaparthy  |
| **Email**  | chidroopak10@gmail.com  |
| **University** |  [Maharaja Agrasen Institute of Technology, India](https://www.mait.ac.in/) |
| **Github profile**  | [Chidroopakanaparthy](https://github.com/Chidroopakanaparthy)  |
| **Time zone**  |  IST (UTC +5:30) |

## Personal Background  

I am a Computer Science student (CGPA: 9.43/10) at MAIT, Delhi, India. I began programming in the 8th grade as part of my coursework and continued pursuing it due to a growing interest and passion for problem-solving.My university curriculum further encourages consistent engagement with coding and computational thinking. In my second semester, I was introduced to Engineering Mechanics, which sparked my interest in the mathematical modeling of physical systems and led me to explore the beam analysis capabilities in SymPy to practice problems.

I am actively exploring Machine Learning and Data Science through project-based learning, primarily using Python. I also practice data structures and algorithms through platforms like LeetCode to maintain and strengthen my problem-solving skills.

Although my curriculum does not deeply cover structural analysis or continuum mechanics, I have taken the initiative to study these topics independently. I am currently learning from courses offered through MIT OpenCourseWare, NPTEL (by IITs), and Coursera. As part of this process, I apply the concepts I learn by implementing and testing them using SymPy, which helps me better understand both the mathematical theory and the library’s core design.

Being a SheFi Season 16 Scholar taught me how to stay productive in fast-moving, selective technical circles. I’ve learned how to manage tight deadlines, and I’m fully ready to put in the 350 hours and I’ve got the discipline to handle the technical deep-dives and the constant iteration that comes with SymPy’s review standards.

## Programming Details 

I primarily use Python as my main programming language and am proficient with libraries such as NumPy, Pandas, Matplotlib, Seaborn, and Scikit-learn. I am also currently studying deep learning and working with PyTorch. In addition, I have working knowledge of frontend technologies including HTML, CSS, and JavaScript. I have applied my backend skills using Python and MySQL to develop a Gym Management System.

I am comfortable using Git for version control and collaboration. For development, I primarily use VS Code due to its flexibility and rich plugin ecosystem. I also use Google’s Antigravity tools to improve efficiency during debugging .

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
I have created a production ready prototype at **[Beam-Demo](https://github.com/Chidroopakanaparthy/Beam-Demo)** that demonstrates the core architectural pillars of this proposal. The POC demonstrates a Deterministic Dispatcher that identifies non-polynomial loads and triggers an automated Piecewise Fallback integrated with F(x) - F(a) definite integration to ensure mathematical exactness. The prototype introduces a Matrix Assembly Framework (A . C = B) to solve for integration constants, guaranteeing C^0 (deflection) and C^1 (slope) continuity across load boundaries. This system successfully solves and plots complex scenarios, such as sinusoidal and exponential load distributions, where the existing SymPy versions fail due to analytical gaps or constant drift errors.  

### Favorite Feature in SymPy  
One of my favorite features in SymPy is `piecewise_fold`. Its ability to simplify and consolidate nested conditional expressions into a continuous, solvable mathematical form is valuable in beam mechanics. It enables the transformation of segmented load definitions into unified symbolic expressions, makeing exact symbolic physics possible.

# The Project :

**Continuum Mechanics :Refactoring SymPy’s Beam Module for Arbitrary Load Integration and Matrix-Based Analysis**

**Project Length** - 350 hours.

## Overview and Motivation

While exploring the beam module, I discovered an Analytical Gap. Right now, If an engineer wants to model a sine-wave wind load or a thermal expansion ($e^x$), they currently have to use Taylor approximations. This feels wrong for a library built on exact math. The module is highly optimized for Macaulay’s method using SingularityFunction, which works seamlessly for polynomial loads (e.g., point loads, uniformly distributed loads, and ramps). However, for non-polynomial loads (e.g., $q(x)=sin(x)$ or $e^x$), the system currently requires users to manually derive approximations or use Taylor expansions. Through discussions with my mentor, Tom van Woudenberg, it became clear that this is a core-level problem. If the integration engine cannot natively handle a class of symbolic expressions, the right place to address it is within the core framework, not through module level fixes.

My goal is to move beyond these polynomial limits and turn the module into a general tool that can handle complex, real-world engineering loads exactly like problems dealing with realistic engineering scenarios such as aerodynamic pressure distributions or thermal gradients .

**The Real Problem: Geometry vs. Math**

While looking into the Taylor-series fallbacks, I realized there’s a bigger issue in the code: the beam's geometry is tied too closely to the calculus.

  * The $'L/2'$ Bug ([#26639](https://github.com/sympy/sympy/issues/26639)): This isn't actually a math error. The solver crashes because it tries to compare symbolic positions (like x and L/2) right in the middle of the integration. Since SymPy can't always tell if $x > L/2$ symbolically, the logic fails.

  * The Math Gap: The integration engine just doesn't have a fallback for when a load isn't a polynomial. It doesn't know how to handle the product of a sine wave and a singularity function.

The best path forward is to bifurcate the geometry from the math. If we handle the coordinate logic (the geometry) separately from the integration (the math), we can keep the math exact and the geometry stable.

**A Unified Symbolic Pipeline Proposed :**

My strategy focuses on three core fixes that move the `Beam` module beyond its current limits. First, I’m tackling the 'L/2' placement bug (([#26639](https://github.com/sympy/sympy/issues/26639)). This is a coordinate issue where the solver gets confused by symbolic positions. I’m building a 'Coordinate Mapper' to resolve these locations into a stable list before any math happens, ensuring symbols like L/2 are treated with the same reliability as raw numbers resolving [#26639](https://github.com/sympy/sympy/issues/26639) at the data-structure level.

To make this math accessible elsewhere, I’m 'lifting' the integration logic out of the Beam class and into a standalone `sympy.utilities` tool. This decouples the heavy lifting from the physics module, allowing other areas like Mechanics or Control systems to reuse the exact-integration engine. Finally, to keep the output clean, I’m implementing a Global Matrix Solver (A . C = B). By solving for integration constants in a single matrix pass, we can enforce perfect slope and deflection continuity at every junction without letting the symbolic expressions 'bloat' or drift.

### Expected Impact

This project is more than just a few patches; it’s about giving the physics module a foundation that actually works for real engineering. By fixing the core integration and the coordinate logic, we’re finally clearing out the placement bugs that have been a headache for years.

The end result will be a `Beam` module that can handle complex, real-world loads with the exact precision SymPy is known for. Engineers won't have to worry about the solver crashing at L/2 or failing on a sine-wave load anymore, it will just work.

### Motivation

My goal is to turn the `Beam` module from a simple polynomial solver into a tool that can handle real-world engineering problems. Right now, if you want to model something like wind pressure or heat expansion, SymPy forces you to use approximations. I want to change that.
By sticking to SymPy’s focus on exact math, I’m building a system where these complex loads aren't just 'extra features', they work naturally within the code. I want to give the engineering community a tool that is both mathematically solid and easy to use for actual structural analysis, making it a reliable choice for open-source mechanics.

## Relationship to Past Development

I’ve looked at the current state of the continuum_mechanics module and identified a few specific areas where my project builds on recent work:
 
  * [Expanding on PR #29233 (Singularity Mechanics)](https://github.com/sympy/sympy/pull/29233): This PR did a great job making polynomial     singularity math more robust. However, it was limited to polynomials. My project picks up where that left off, adding support for things like sine and exponential loads. By moving the integration logic into a standalone utility, I’m giving the community the 'math engine' needed to handle any kind of engineering load.

  * [Supporting New Beam Types (PR #27130)](https://github.com/sympy/sympy/pull/27130): Jason Moore’s work on [PR #27130](https://github.com/sympy/sympy/pull/27130) focused on adding new structures like frames and complex assemblies. My project provides the actual solver for those structures. While that PR adds the 'containers' for the beams, my Matrix Solver is what will actually calculate the reactions and deflections when those beams have complex loads.

  * [Fixing the 'L/2' Placement Bug (Issue #26639)](https://github.com/sympy/sympy/issues/26639): This has been a long-standing issue where the solver fails because it can’t handle symbolic boundaries like $x=L/2$. I’m fixing this by adding a 'Structural Normalization' step. By separating the geometry (the positions) from the calculus (the math), we can fix these symbolic ordering bugs once and for all.

  * [Handling Internal Hinges (Issue #26570)](https://github.com/sympy/sympy/issues/26570): I’ve been following the recent fixes for internal hinges. Hinges are tricky because the slope jumps but the deflection stays continuous. Instead of using manual substitutions, which often break in complex systems, my matrix solver builds these 'matching conditions' directly into the math. This keeps the hinge logic stable even for complex loads.

The [GSoC idea list](https://github.com/sympy/sympy/wiki/GSoC-Ideas#continuum-mechanics-create-a-rich-2d-beam-solving-system) mentions 3D beams and frames as a high priority. Right now, those features are stuck because the core can't integrate complex loads exactly. By hardening the singularity engine and building the matrix solver now, I’m creating the foundation that the 3D and frame modules will eventually sit on.

## Implementation plan

To keep the code clean and easy to review, I’m following a step-by-step TDD (Test-Driven Development) workflow. Every phase will end with a focused Pull Request (PR) including the new code, unit tests, and a full regression check to make sure nothing in `continuum_mechanics` breaks.

### **Phase 0: Investigation and Planning**

- Audit the current implementation of `SingularityFunction` in the SymPy core to identify failure cases involving non-polynomial load integration.
- Getting familiar with the latest changes in the core and finalizing the API design with my mentors.
- Formally define the required integration behavior using boundary defined calculus.
- Map how `integrate()` interacts with singularity-based expressions.

---

### **Phase 1: Building the Core Math Utility [Core]**
The goal here is to move the math logic out of the Beam class so it's reusable.

- Create a tool in `sympy.utilities` that turns products of transcendental functions and `SingularityFunctions` into exact `Piecewise` forms.
- Fix the integration logic ($F(x) - F(a)$) to stop the 'integration constant drift' that happens with complex loads.
- Add a check to only 'fold' Piecewise branches when the boundaries match, so the expression tree doesn't blow up.(Heuristic Guard)

---
  
### **Phase 2: Fixing the Beam API and Placement Bugs [Module]**
This phase targets the $`L/2`$ bug [#26639](https://github.com/sympy/sympy/issues/26639)) by separating the geometry from the math.
- Update `Beam._assemble_loads` to map symbolic positions (like $L/24 or $kL$) into a stable list before the math starts.
- Update the API by generalizing `apply_load` so it can accept any symbolic expression, not just polynomials. 
- Make sure the engine doesn't rely on fragile "greater-than//less-than" checks on symbols during integration  
- Resolve symbolic placement issues (e.g., [#26639](https://github.com/sympy/sympy/issues/26639)).

---
  
### **Phase 3: The Matrix Solver (A · C = B) [Module]**
This is the core of the project, replacing manual substitution with a proper linear solver.
- Build a solver that automatically creates a coefficient matrix for the whole beam.
- The solver will automatically set up $2(n-1)$ equations to keep the deflection ($C^0$) and slope ($C^1$) continuous at every load discontinuity.
- Use `nsimplify` to keep everything as exact fractions, so we don't get numerical rounding errors in complex multi-span beams.

---

### **Phase 4: Plotting & Numerical Checks [Module]**
Making sure the symbolic results actually look good on a graph.
- Use an epsilon  offset ($x ± 10^{-12}$) during `lambdify` so the graphs don't crash at point loads.  
- Refactor the plotting so that Shear Force and Bending Moment diagrams show clean vertical lines at point loads, matching engineering standards. 
- Finalize the Taylor-series fallback for integrals that can't be solved exactly, making the solver 'failure-proof.'
  
---

### **Phase 5: Testing & Final Docs**
This phase has points that will be implemented along with each and every PR 
- Run the full test suite after every commit to ensure 100% backward compatibility.  
- Create 30+ test cases for mixed symbolic systems and multi-hinge beams ([#26570](https://github.com/sympy/sympy/issues/26570)).
- Create Jupyter notebooks showing how to model real-world problems like wind pressure and heat gradients.  

---

## Development Strategy

To make reviews easier for the reviewers easy and keep SymPy stable, I’m going to use an Atomic PR approach. This means breaking the work into small, independent pieces that are easy to test and review.

## **Phase 0: The Audit & Fixing the Foundation [Core/Module]**

Right now, the code is trying to do two things at once: handle the beam's geometry (the positions) and do the calculus (the integration). This mixing is what causes the bugs. My initial audit identifies two main problems to fix:

  * The Math Gap: When you try to integrate a sine wave or an exponential load, the code just gives up and returns an unevaluated Integral object.
  * The Geometry Gap: When using a position like $L/2$, the code crashes because it tries to compare symbols (x vs L/2) right in the middle of a math step.

#### **Proposed Solution**

#### **0.1 Audit the Codebase**
I’m going to look through `singularity_functions.py` and `beam.py` to see exactly where to plug in the new logic:    
  * Where to Map Coordinates: I'll trace how `Beam._assemble_loads` handles symbols to find the best spot to add the Coordinate Mapper.
  * Where to Delegate Math: I’ll map out how `integrate()` talks to SingularityFunction so the new math utility can step in for complex loads without breaking the old polynomial code.

#### **0.2 Mathematical Specification Using $F(x) - F(a)$**
Fix the integration behavior by strictly following the definite integral rule: V(x) = F(x) - F(a)
This math anchor fixes two things:
   * Shear Force Starts at Zero: It ensures the shear force (V) is exactly zero at the start of the load (a), which keeps the physics right.
   * No More Comparison Errors: By treating L and k as fixed values, we stop the Comparison Error ([#26639](https://github.com/sympy/sympy/issues/26639)) from happening during the integration step.

#### **0.3 Setting up the Interfaces** 
* Deciding how the new API in `sympy.utilities` will look and behave.
* Mapping out the rules for the Matrix Solver so it knows how to handle the `Piecewise` functions the math engine will produce.
  
----

## **Phase 1: Building the Core Math Utility [Core]**

This phase fixes the main math limitation by letting `SingularityFunction` handle more than just polynomials.

#### **1.1 The Math Dispatcher**

Right now, if you multiply a sine wave by a singularity function ($sin(x) · < x - a > ^ 0$), SymPy just treats it as a generic multiplication and doesn't know how to integrate it.

#### **Proposed Solution**

- I’ll build a "dispatcher" in `sympy.utilities`. It will look for expressions containing both a SingularityFunction and a transcendental function (like sin or exp). When it finds one, it will route it to a special Piecewise transformation instead of the old polynomial path.

#### **1.2 Turning Loads into Piecewise Functions**

There’s currently no way to represent non-polynomial loads exactly in the core.

#### **Proposed Solution**

I’ll make a utility that turns f(x) · <x-a>^n into a clean `Piecewise` form. For any n >= 0, it will look like this:
   * 0 when x < a
   * F(x) - F(a) when x >= a
This uses SymPy's existing Piecewise tools so we get exact math without needing Taylor approximations.

#### **1.3 Ensuring Boundary Continuity -  Stopping "Constant Drift"**
Integrating these loads often adds the wrong constants, which ruins the physics and creates jumps in the graphs where they shouldn't be.

#### **Proposed Solution**

I’m going to strictly follow Definite Boundary Calculus (F(x) - F(a)). By subtracting the value at the start of the load (a), I can guarantee the shear force starts at zero and the bending moments stay smooth across the whole beam.

#### **1.4  Updating the Core (`_eval_integral`)**
The current `_eval_integral` implementation assumes polynomial expressions, causing failures or incorrect results when handling products with non-polynomial functions.

#### **Proposed Solution**

I’ll update `SingularityFunction._eval_integral` to act as a simple check:
  * If it’s a standard polynomial, it uses the existing fast path.
  * If it’s a complex load, it sends it to the new utility. This keeps the core light and ensures we don't break backward compatibility.


#### **1.5 Keeping the Code Stable**
Complex symbolic math can sometimes make expression trees explode or get stuck in loops.

#### **Proposed Solution**
* I’ll add a Complexity Guard that only simplifies Piecewise branches if they share the same boundaries.
* I’ll also add a fallback: if an integral is too hard to solve exactly, the system will use a high-order Taylor series and warn the user, so the solver never just fails silently.

---

## **Phase 2: Fixing the Beam API and Placement Bugs [Module]**
This phase updates the `Beam` module so it can actually use the new math engine and finally fixes the bugs where symbolic positions (like $L/2$) cause crashes.

#### **2.1 Generalizing Load Input**
Right now, `Beam.apply_load` basically assumes you're using polynomials. This stops people from modeling real-world things like wind or water pressure.

#### **Proposed Solution**
* I’ll update `apply_load` to take any SymPy expression (like $sin(x)$). 
* I’ll refactor the code so that as soon as a user enters a complex load, it gets sent straight to the new math utility I built in Phase 1.
* This makes the interface feel much more natural for an engineer.

#### **2.2 Fixing the $L/2$ Placement Bug ([#26639](https://github.com/sympy/sympy/issues/26639))**
The code crashes because it tries to ask "is x greater than L/2?" while it's still in the middle of a symbolic calculation.

#### **Proposed Solution**
* I’m adding a "Coordinate Mapper" inside `Beam._assemble_loads`. Before any math happens, this pre-integration pass will take every position, whether it's a number like `5` or a symbol like `L/2`, and put them into a stable list (a dictionary-indexed state). 
* By treating $L/2$ as a fixed "place" rather than a variable to be compared, we stop the Ordering Ambiguity that causes the crashes.

#### **2.3 Separating Geometry from Math**
Right now, the `Beam` module is full of hacks to try and make up for the fact that the core math engine is limited.

#### **Proposed Solution**
Now that we have the math utility and the coordinate mapper, I can strip out those old workarounds. The new workflow will be simple:
   * Map it: Figure out where the load is (Geometry).
   * Solve it: Send the expression to the math engine (Calculus). This makes the Beam code much lighter and easier to maintain when we eventually move to 3D frames.

#### **2.4 Handling Jumps at the Boundaries**
Symbolic boundaries often cause branch-switching errors, where the solver looks at the wrong side of a point load or support.

#### **Proposed Solution**
* I’ll use the Piecewise output from Phase 1 to clearly define how the beam behaves just to the left and just to the right of every point. 
* This ensures that when the Matrix Solver (Phase 3) needs a value at x=a, it gets a consistent answer even if there's a big jump in the shear force at that spot.

---

## **Phase 3: The Matrix Solver ($A · C = B$) [Module]**
This phase replaces the old way of solving for constants (which usually breaks with complex loads) with a professional-grade Matrix Solver ($A · C = B$). This ensures we get stable results without the math "exploding," even in multi-span beams with complex transcendental loads.

#### **3.1 Building the Matrix ($A · C = B$)**
`solve_for_reaction_loads()` tries to solve equations one by one through substitution. This gets messy and slow as `Piecewise` nesting increases.

#### **Proposed Solution**
* I’m building a Global Solver. For a beam with n segments, the code will automatically build a big "Coefficient Matrix" ($A$) and a "Result Vector" ($B$).
* The Logic: The unknowns like integration constants $C^1...C^{2n}$ and reaction forces are put into a vector ($C$). The results from our integrals (via the $F(x) - F(a)$ method) go into $B$. This reduces even weird transcendental load into a stable linear system that SymPy can solve easily.

#### **3.2 Locking the Beam Segments Together ($C^0$ and $C^1$)**
To make the physics work, the different parts of the beam have to stay connected at the joints.

#### **Proposed Solution**
At every point where the load changes ($x_j$), the solver will automatically add two rules to the matrix:
  - Deflection stays the same (C^0): $y_{left} = y_{right}$
  - Slope stays the same (C^1): $θ_{left} = θ_{right}$
This guarantees that the shear and moment diagrams are smooth across the whole length, regardless of load complexity.

#### **3.3 Making Sure the Solver is Stable**
Sometimes complex symbols can make the solver crash or give back a singular matrix error.

#### **Proposed Solution**
* I’ll use `nsimplify` and `piecewise_fold` to flatten the equations before they hit the solver, so there are no redundant branches.
* Once the constants are solved, I’ll add an Equilibrium Audit. The code will check that the total forces and moments equal zero ($∑ F = 0, ∑ M = 0$) to verify the answer is physically correct.

#### **3.4 Handling the Jump Points (​​`.subs()`)**
Evaluating `Piecewise` expressions at exact boundary points makes it hard to know which side of the load the solver should look at.

#### **Proposed Solution**
* I’ll create a Boundary-Aware Substitution Wrapper. This ensures that during the matrix setup, the code looks at the correct limit (Left/Right) based on the physics, like checking a moment jump exactly where a support sits.

---

## **Phase 4: Plotting & Numerical Checks [Module]**
This phase makes sure the exact math from our Matrix Solver actually looks good on a graph and works correctly when exported to NumPy or SciPy.

#### **4.1 Making Engineering-Standard Diagrams**
The plotting tools often struggle with ‘jumps’ in the beam. For example, a point load should look like a vertical line, but it often renders as a sloped line.

#### **Proposed Solution**
* I’ll add ‘discontinuity detection’ to `Beam.plot()`. By using the Piecewise boundaries from Phase 1, the plotter will know exactly where to draw vertical lines for point loads and moments. This makes the Shear Force (SFD) and Bending Moment (BMD) diagrams look like professional engineering reports.
* For wavy loads like $sin(100x)$, I’ll implement a check to increase the number of plot points in high-curvature areas. This prevents the graph from looking jagged or missing the peaks of the wave.

#### **4.2 Fixing "Divide by Zero" Errors (`lambdify`)**
When you evaluate a beam at a support using `lambdify`, you often get `RuntimeWarning: divide by zero` because of the singularities.

#### **Proposed Solution**
* I’ll add an epsilon offset ($x ± 10^{-12}$) during the `lambdify` process. This hardens the code so users can export their solutions to NumPy for machine learning or optimization tasks without the code crashing at the support points.

#### **4.3 Cleaning Up the Math (Expression Flattening)**
Integrating lots of complex loads can make the `Piecewise` results look like a mess of nested brackets that are impossible to read.

#### **Proposed Solution**
* I’ll add a `beam.flatten_expressions()` simplification Pass. Instead of a slow global simplification, it will use a targeted visitor to only merge branches that share the same boundaries. (defined in Phase 2).
* The user gets a flat, readable expression that is easy to include in a technical report but still mathematically exact.

#### **4.4 Double-Checking the Results**
Before the graphs are drawn, the engine must confirm the results of the Matrix Solver.

#### **Proposed Solution**
* I’ll add an Internal Continuity Check. The code will verify that the jump in the shear diagram matches the actual point load ($V_{right} - V_{left} = P$) that the bending moment is continuous ($C^1$) unless an external couple is applied.
*This is the final safety check to make sure the constants we solved are physically correct.

---

## **Phase 5: Testing & Final Docs**
This final phase is all about making sure the new math is solid and that other engineers can actually use the tool without needing a manual.

#### **5.1 Stress-Testing the New Solver**
* Most of the current tests only cover simple polynomials. 
* I’m going to build a new Stress-Test Suite with 30+ cases to push the matrix solver and the math utility to their limits.
* Complex Loads: Testing things like $sin(x)$, $e^x$, and $ln(x)$ across different types of beams.
* Symbolic Check: Making sure the math stays the same whether we use numbers or symbols like $L$, $E$, and $I$.
* Hinge Logic: Testing beams with internal hinges (#26570) to make sure the slope jump logic works perfectly even with complex loads.


#### **5.2 Ensure Backward Compatibility : Regression Testing**
Since I'm touching the core math, I have to make sure no former code is broken.

#### **Proposed Solution**
* I’ll run the entire SymPy test suite, especially the `continuum_mechanics` and `singularity_functions` parts, after every single commit.
* I’ll personally check that the Matrix Solver gives the exact same results for all existing polynomial tests.
* If an old test used to pass, it must pass exactly the same way now.

#### **5.3 Creating Practical Examples Gallery**
To show how this actually helps engineers, I’ll create a set of Jupyter Notebooks with real-world examples:
 - Airplane Wings: Modeling wind pressure on a wing using sine waves.
 - Dams & Tanks: Modeling water pressure on submerged walls.
 - Pipes: Solving for bending in pipes caused by temperature changes ($e^x$).

#### **5.4 Improving Documentation**
Good code is useless if nobody knows how to use it.
  * I’ll document the new utility in `sympy.utilities` so that other people working on Mechanics or Control systems can use the transcendental math engine too.
  * A simple, step-by-step guide for users on how to apply arbitrary symbolic loads, and use the new matrix-based solver for complex beam setups.
  * A technical breakdown of how the whole pipeline works (Mapping —> Math —> Solving) so the next person who works on this code understands my logic.

---

## Risk Analysis & Mitigation

|   Technical Risk      | Potential Impact               | Mitigation Strategy                                  |
|-----------------------|--------------------------------|---------------------------------------------------------|
| 1. Heuristic Bloat & Expression Explosion | Nested `Piecewise` outputs for multiple complex loads can lead to $O(2^n)$ complexity, causing `solve()` or `simplify()` to hang.|I will implement a targeted visitor to handle the `Piecewise` results. Instead of running a global `simplify`, which would be too slow. I'll only merge branches that share the same boundaries (like x > a). This keeps the expression tree from exploding while still giving us a clean symbolic output.|
| 2.Integration Constant Drift | Naive integration of $f(x).<x-a>^0$ introduces constants that violate $C^0$ continuity (shear starting non-zero at $x < a$).| I’m going to use a definite integral approach ( $F(x) - F(a)$ ) inside `_eval_integral`. This is the most reliable way to make sure the shear and moment stay at zero until the load actually starts. It basically kills the constant-of-integration issues that usually lead to non-physical jumps in the diagrams.|
| 3.Matrix IllConditioning | Inverting the Continuity Matrix ($A.C=B$) with complex `Piecewise` coefficients may lead to unsolvable systems in `linsolve`.|To keep the symbolic math from breaking the solver, I’ll be adding a pre-processing step. By using `nsimplify` to clean up the expressions and checking for linear independence in the rows before they hit the matrix, I can keep the results exact and avoid the `Singular Matrix` errors that usually pop up with these kinds of symbolic loads.|
| 4.Numerical Singularity in Plotting | `lambdify` often encounters `RuntimeWarning: divide by zero` when evaluating $n < 0$ singularity terms at exact boundary points. I encountered this issue while working on my beam-demo.|To handle the jumps in the SFD/BMD plots, I’m going to use an epsilon offset ($x  ± 10^{-12}$) in the backend. By evaluating just slightly off the singularity and wrapping the call in `np.errstate(divide='ignore'`), I can prevent the plotter from crashing or showing gaps exactly at the load points.|
| 5.Core Regression & Domain Impact | Changes to `SingularityFunction` might unknowingly alter behavior for other physics modules (e.g., Control Systems) | To avoid bloating the core, I'm moving the transformation logic into a standalone physics utility. The `Beam` module will just call this utility when it needs to. This approach means we can support complex loads while ensuring that the rest of SymPy’s singularity math stays exactly as it is.|
| 6. Integration Failure | `integrate()` may return an unevaluated Integral object for highly complex, non-elementary transcendental loads. | I’m going to set up a fallback for when the exact integration fails. If `integrate()` returns an unevaluated object, the code will automatically switch to a high-order Taylor expansion. This ensures the beam analysis doesn't just crash or hang, it gives the user a solvable, high-precision result every time. |
| 7. Inaccurate Jumps in SFD/BMD | Point loads currently look like ramps in the plots because of how the points are sampled. It’s misleading for users who expect a standard engineering diagram. | I’m going to add a discontinuity check to the plotting logic. By finding the exact coordinates of the loads, I can force the plotter to render vertical segments at those jumps so the SFD looks like a real engineering chart. |
| 8. Sampling Errors in Transcendental Plots | High-frequency loads (e.g., $sin(100x)$ )  can look aliased or jagged if we use a fixed sampling rate in the plotter. | I'll implement an adaptive check that adds more plot points in high-curvature regions. This ensures the visualizer captures the actual wave shape rather than just connecting distant dots. |
| 9. Floating-point errors at the end of the beam ($x=L$) | If the matrix solver uses floats too early, the deflection might not hit zero at the final support, which breaks the physics. | I’ll use `nsimplify` to keep everything as exact fractions (Rational numbers) throughout the pipeline. By avoiding floats until the very last `lambdify` step, we ensure the boundary conditions stay mathematically perfect.|

---

# Proposed Timeline

## **May 1th - May 24th: Community Bonding Period**

### **Goal: Community Bonding and Initial Improvements**
- A deep-dive into `singularity_functions.py` and `_eval_integral` to map the exact hook points for the Phase 1 Utility.
- Finalize my existing PRs to prepare a stable working branch
- Discuss fallbacks (Taylor Series triggers) with mentors to define the behavior for unsolvable transcendental loads.
- Draft the initial class structure for the Matrix Assembly Solver to verify linear algebra compatibility with SymPy’s `linsolve`.
- Begin coding early if prior discussions are complete

---

## **Week 1-4 (May 25th - June 21st):Phase 1: Building the Core Math Engine**

### **Week 1 : Finding the Problem Loads**
- Implement a Deterministic Dispatcher in `sympy.utilities` to identify products of SingularityFunction and non-polynomial expressions.
- Set up a test suite with all the math cases that currently fail such as $sin(x)$ and $e^x$ loads.

### **Week 2 : Turning Loads into Piecewise Functions**
- Implement the Transformer code to convert $f(x) · <x-a>^n$ into exact `Piecewise` forms. 
- Make sure it works with `piecewise_fold` so the output stays mathematically exact and clean.

### **Week 3 : Boundary Continuity Logic (the "Drift")**
- Implement: $F(x)−F(a)$ logic
- Ensure shear starts from exactly 0 at load boundary $a$ and no artificial jumps occur.
- Validate against beam problems

### **Week 4 : Finishing the Core PR**
- Add safety checks to prevent infinite loops and keep the math stable. (recursion guards and  Targeted Visitor Pattern)
- Write 15–20 unit tests for Transcendental loads, Mixed symbolic expressions
- Optimize performance for standard polynomial cases
- Submit PR #1 (The Core Engine)

----

## **Week 5-7 (June 22nd - July 12th): Phase 2: Fixing the Beam Module & Placement Bugs**

### **Week 5 : `apply_load` Generalization**
- Refactor `Beam.apply_load` to accept arbitrary symbolic expressions
- Remove polynomial-only assumptions
- Ensure backward compatibility for all legacy `Beam` scripts

### **Week 6 : Integration Pipeline Simplification**
- Resolve Issue #26639 by implementing the Coordinate Mapper
- Decouple geometry from calculus by resolving the symbolic positions (e.g., $L/2$ ) into an indexed state before integration
- This is the primary deliverable for the Midterm

### **Week 7 : Mid-Evaluation & Multi-Span Prep**
- Finalize the Midterm Status Report
- Ensure the system can define behavior correctly across multiple span boundaries using the new `Piecewise` core
- Prepare the internal data structures for the Phase 3 Matrix Solver

---

## **Mid Evaluation (July 6th - July 10th)**

#### Deliverable:
* PR #1 (Merged/Final Review): Exact symbolic integration for transcendental loads
* PR #2 (Submitted): Resolution of the L/2 placement bug (#26639) and generalized Beam API
* Verification that existing polynomial beam tests pass with 100% success rate

---

## **Week 8-9 (July 13rd - July 26th): Phase 3: The Matrix Solver ( $A · C = B$ )**

### **Week 8 : Matrix Assembly( $A · C = B$ )**
- Code to automatically build the $A · C = B$ Matrix Solver
- Automate the generation of the Global Coefficient Matrix ( $A$ ) and Result Vector ( $B$ ) based on beam discontinuities
- Ensure correct branch evaluation during boundary value substitution `(.subs())`

### **Week 9 : Checking the Physics Logic**
- Ensure slope( $C^1$ ) and deflection( $C^0$ ) stay continuous at every joint
- Add a check to verify that the total forces and moments balance out to zero ( $∑𝐹𝑦 = 0,∑𝑀 = 0$ ) or complex transcendental systems
- Submit PR #3 (The Matrix Solver)
  
---

## **Week 10-11 (July 27th - August 9th): Phase 4: Plotting & Numerical Checks**

### **Week 10 : Better Plotting & Numerical Fixes**
- Optimize the `Piecewise` output for `lambdify` (NumPy/SciPy)
- Make `lambdify` work better by adding an Epsilon offset to avoid divide-by-zero errors
- Add Discontinuity Detection in the plotting backend to ensure SFD/BMD diagrams render vertical jumps correctly without numerical singularities

### **Week 11 : Output Simplification**
- Implement `beam.flatten_expressions()` to reduce nested conditions
- Focus on making the symbolic output easy for an user to read in a report
- Ensure symbolic text outputs clearly mark shear jumps and moment peaks
- Submit PR #4 (The Visualization)

---

## **Week 12 (August 10th - August 16th): Phase 5: Testing & Documentation**

### Goal: Validation & Usability
* Develop a comprehensive suite of 20+ cases (mixed transcendental loads, multi-span hinges)
* Create the Jupyter Notebook Gallery (Hydrostatic pressure, sinusoidal wind loads, and thermal gradients).
* Submit PR #5 (Documentation).

---

## **Week 13 (August 17th - August 24th): Final Report and Wrap-up**

### **Goal: Project Completion and Documentation**
- Compile a detailed final report covering:
  - Overview of the entire project.
  - Implemented methodologies and features.
  - Challenges faced and solutions applied.
  - Future scope and potential improvements.
- Document how the new "pipeline" works so future contributors can maintain it easily.
- Ensure all PRs are merged and documentation is complete.

I’ve designed this timeline to get the most important fixes done early. By the midterm (Week 7), the two biggest math issues-complex loads and the L/2 placement bug will already be solved and merged. This gives us a solid base for the second half of the summer, where I can focus on building the full matrix solver and making the diagrams look production worthy.

---

## **Summary Timeline Table**

| Week | Dates                  | Focus Area                     | Key Deliverables                                       |
|------|------------------------|--------------------------------|---------------------------------------------------------|
| -    | May 1 - May 24         | Community Bonding              | Audit `_eval_integral`, map failures, design strategy, early coding | 
| 1    | May 25 – May 31        | Core  Detection                | Deterministic Dispatcher; map transcendental - singularity failures |
| 2-3  | June 1 – June 14       | Piecewise Integration          | Implement Piecewise Transformer, $F(x)-F(a)$  Calculus |
| 4    | June 15 – June 21      | Core - PR #1                   | Visitor Pattern; submit PR #1 with 20+ core tests |
| 5    | June 22 – June 28      | Beam API Refactor              | Generalize `apply_load`for arbitrary symbols; ensure backward compatibility |
| 6    | June 29 – July 5       | Continuity Logic & Stability   | Visitor Pattern; submit PR #1 with 20+ core tests |
| Mid  | July 6 – July 10       | Midterm Evaluation             | Coordinate Mapper; decouple geometry from calculus |
| 8-9  | July 13 – July 26      | Matrix Solver ( $A·C=B$ )      | Working symbolic engine for $L/2$ and $sin(x) . e^x$ loads |
| 9    | July 27 - Aug 2        | Physical Validation            | Matrix Assembly, $C^0/C^1$ Continuity, PR #3.|
| 10   | Aug 3 - Aug 9          | Numerical Reliability          | Discontinuity Detection in plots; Epsilon-Offsetting for `lambdify` |
| 11   | Aug 10 - Aug 16        | Output Optimization            | Implement `beam.flatten_expressions()` and redundant branch merging |
| 12   | Aug 17 - Aug 24        | Final Testing                  | 20+ mixed load test cases, Jupyter examples |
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