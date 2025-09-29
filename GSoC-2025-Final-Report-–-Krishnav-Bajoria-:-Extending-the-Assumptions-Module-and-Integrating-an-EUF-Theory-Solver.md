# **Contributor: Krishnav Bajoria**

# **Project: Extending the Assumptions Module and Integrating an EUF Theory Solver**

# 1. Project Goals

The goal of this project was to improve SymPy’s **assumptions module**, the framework that allows users to query properties of mathematical objects, such as whether a symbol is real, integer, prime, positive, and so on. This system underpins much of SymPy’s symbolic reasoning, but it has important limitations:  

1. **Restricted inference power.**  
   Many logically valid queries currently return `None` because the system cannot propagate implications effectively.  

2. **No support for equality reasoning with functions.**  
   The framework does not handle the substitution property of equality, which states:  
   \[
   x = y &rarr; f(x) = f(y).
   \]  
   As a result, queries involving equalities with functions often fail.  

For example, under the current system:  

```python
ask(Q.prime(x), Q.prime(y) & Q.eq(x, y))        # returns None
ask(Q.prime(f(x)), Q.prime(f(y)) & Q.eq(x, y))  # returns None
```

Both should return `True`.


**Why EUF Matters**
The main focus of this project was to integrate a theory solver for equality with uninterpreted functions (EUF) into the ask framework. EUF provides efficient reasoning about equalities and their consequences using congruence closure, an algorithm based on the union–find (disjoint set union) data structure.

With EUF, SymPy can correctly handle queries such as:

```python
ask(Q.prime(x), Q.prime(z) & Q.eq(z, y) & Q.eq(y, x))  # now True
ask(Q.real(x), Q.integer(y) & Q.eq(y, x))              # now True
```

In the second case, not only does the solver infer that x is an integer, but it also infers all properties implied by integerness (e.g., Q.real(x), Q.rational(x)), thanks to integration with SymPy’s SAT handlers.


**Two Smaller Tasks**

Alongside EUF integration, I also worked on smaller but important improvements to the assumptions system:

1) Fixing low-hanging fruit and improving documentation

2) Implemented trivial inference rules for linear inequalities.

These tasks were smaller in scope compared to EUF integration but helped improve the robustness and extensibility of the assumptions system.

**Impact for End Users**

For end users, this means:

1) Fewer “None” results – queries that previously failed will now return correct answers.

2) More automation – the system can automatically chain equalities through function applications.

3) Better performance – normalization and preprocessing reduce redundant calls, making reasoning faster.

4) Future extensibility – the solver is designed to mirror existing theory solvers (e.g., linear real arithmetic), making it easier for future contributors to extend.

**References & Resources**

This project builds on both foundational research and accessible resources:

1) **Technical papers**

- [DPLL(T): Fast Decision Procedures – Ganzinger et al., 2004](https://www.cs.toronto.edu/~fbacchus/csc2512/Readings/dpllt.pdf)  
- [Proof-Producing Congruence Closure – Nieuwenhuis & Oliveras, 2005](https://www.cs.upc.edu/~roberto/papers/rta05.pdf)  
- [Fast Congruence Closure and Extensions](https://www.cs.upc.edu/~oliveras/IC.pdf)  

2) **Solver internals**

- [Z3 internals – notes on CDCL(T) vs. DPLL(T)](https://theory.stanford.edu/~nikolaj/programmingz3.html)  

3) **Accessible introductions for contributors**

- [Proof-producing Congruence Closure (lecture notes)](https://homepage.cs.uiowa.edu/~tinelli/classes/295/Spring05/notes/albert2.pdf) 


# 2. Work Breakdown

## Part 1: Fixing Low-Hanging Fruit Issues 

### **Task 1 Objective:**

Resolve trivial inference gaps in SymPy’s ask system, particularly queries involving relational predicates that returned None despite being logically true.

### **Key Issue:**

`from sympy import ask, symbols`

`x, y, z = symbols('x y z')`

`ask(x > z, (x > y) & (y > z))  # previously returned None`

This query should infer that all variables are real and return True.

Current behavior returned None because the assumptions module did not handle “extended real” variables correctly.

### **Implementation & PRs:**

Attempted to implement logical implications:

`Q.gt(x, y) ⇒ Q.ge(x, y)`

`Q.lt(x, y) ⇒ Q.le(x, y)`

Added unit tests to confirm correct behavior.

**PR:** [Fix trivial implications in ask](https://github.com/sympy/sympy/pull/28108) [Closed]

**Issue:** [#27470](https://github.com/sympy/sympy/issues/27470)

### **Notes:**

[@TiloRC](https://github.com/TiloRC) suggested that fully fixing this would require ensuring variables are assumed real with old assumptions, which would be better handled by improvements in the LRA theory solver.As a result this PR was not worth it to get merged and hence was closed.

**Task 2 Objective:**

Improve documentation for the EncodedCNF class to help new contributors understand its structure and functionality.

**Implementation & PRs:**

Improved EncodedCNF documentation in the following ways:

1) Clarified purpose and integer encoding representation.

2) Explained positive/negative literals and attributes.

3) Bonus Feature: Added decoding literals functionality.

[PR #28126](https://github.com/sympy/sympy/pull/28126) was a continuation of the [PR #27747](https://github.com/sympy/sympy/pull/27747) to see it finished off. The current PR is open and ready to be merged.

## Part 2: Normalization & Preprocessing

### **Objectives:**

1) Introduce a normalization and preprocessing layer for assumptions in ask.

2) Reduce redundant recursive calls and simplify fact storage.

3) Maintain full backward compatibility while improving efficiency and readability.

4) Explore separating recursive and non-recursive ask calls to simplify evaluation logic (planned for future work).

### **Tasks:**

1) Added a preprocessing layer for assumptions to normalize relational operators (`Q.gt, Q.ge, Q.lt, Q.le`) to a canonical form.

2) Simplified fact storage in `known_facts` and handled logical simplifications such as collapsing double negations.

3) Ensured only one form of a fact (e.g., `Q.gt`) is stored, reducing redundant storage and calls.

4) Attempted to separate ask recursive calls into a new _ask_recursive method; however, this required significant refactoring and was deferred for future development.

### **Outcomes:**

1) Normalization PR fully merged, providing:

- Better performance by avoiding redundant recursive calls.

- Cleaner and more efficient fact storage and reasoning.

- Easier extensibility for future contributions to the assumptions system.

2) Separation of recursive calls was deferred as it required a larger refactor.

**PR Link:** [#28196](https://github.com/sympy/sympy/pull/28196) [Merged] - Normalisation PR 
**Issues Fixed:** [#28127](https://github.com/sympy/sympy/issues/28127)

**PR Link:**  [#28140](https://github.com/sympy/sympy/pull/28140) [Closed] - Added a new helper function _ask_recursive() to encapsulate recursive logic, avoiding redundant preprocessing. To split ask into `_ask_recursive` and `ask` where I removed `eval_ask` recursive handlers from `ask` to `_ask_recursive`. [Closed]

## Part 3: Adding the EUF Theory Solver

The goal of Part 3 was to provide a first-class EUF theory solver that integrates with the SAT layer via DPLL(T), enabling symbolic reasoning about equalities/disequalities over terms with uninterpreted functions. This enables the satask approach to take on problems previously handled by recursive ask() handlers, and it is a prerequisite for replacing recursive handlers with a robust, testable SAT+theory pipeline.

### Key design requirements:

1) Produce conflict explanations (clauses) suitable for the SAT solver.

2) Support efficient incremental operations (assertions, backtracking).

3) Generate minimal or near-minimal conflicts for better SAT search/pruning.

4) Offer a public API so satask / euf_ask can feed encoded CNF into the EUF layer

The third and most significant part of my project was the development of a new EUF (Equality with Uninterpreted Functions) theory solver. This required studying and implementing several research papers, including:

1) _“DPLL(T): Fast Decision Procedures” (Ganzinger et al., 2004)_

2) _“Congruence Closure with Integer Offsets” (Nieuwenhuis & Oliveras, 2003)_

3) _“Proof-Producing Congruence Closure” (Nieuwenhuis & Oliveras, 2005)_

### Implementation Progress

We first began with [PR #28242](https://github.com/sympy/sympy/pull/28242)
, but due to rebase issues, the work was moved into a more structured PR: [PR #28423](https://github.com/sympy/sympy/pull/28423)
 (Add EUF Congruence Closure Engine and Symbolic Tests for DPLL(T) Integration). This established the congruence closure engine, which formed the foundation for the solver.

The next step was handled in [PR #28311](https://github.com/sympy/sympy/pull/28311)
, where we implemented the EUF solver functions, including:

`from_encoded_cnf`: converts encoded CNF into EUF-understandable equalities and disequalities.

`assert_lit`: the key interface between the SAT solver and the EUF solver, asserting satisfiability of a literal.

Internally, this calls `set_true`, which then calls `add_equality_with_reason` in the proof-producing congruence closure class.

This ensures not only congruence closure but also proper tracking of reasons for equalities between terms, which is essential for conflict explanation.

We then integrated ideas from _"Proof-Producing Congruence Closure"(2005)_, which focuses on generating minimal conflicts. This led to the creation of the method `_generate_minimal_conflict` which generates minimal conflict clause based on the type of contradiction.

This relies on `explain_equality` and `explain_disequality`, which perform **DFS**(Depth First Search) over the **proof forest** to find explanations.

The congruence closure uses a **DSU** - Disjoint-Set Union / Union-Find data structure for near-constant-time merging of equivalence classes.

However, this efficiency in merging comes at the cost of more expensive explanation operations. A potential future improvement could be to rebalance this trade-off: slightly slower union operations in exchange for significantly faster explanations, since explanation speed is crucial for SAT solver integration.

The structure and flow can be depicted as through in this diagram :  

<img width="1589" height="1118" alt="euf_interaction_diagram" src="https://github.com/user-attachments/assets/78a77add-82f4-47be-a12a-49e82e3b3b89" />

### Current Status & Future Work

Both [PR #28423](https://github.com/sympy/sympy/pull/28423)
 and [PR #28311](https://github.com/sympy/sympy/pull/28311)
 are currently open and close to being merged pending review.

With these in place, we now have the core EUF congruence closure engine and solver implemented.

### Future steps include:

1) Integrate EUF solver with the ask system / satask

     - Replace provisional euf_ask file with the production API and retire temporary glue code.

2) Remove the provisional euf_ask and fully wire theory solver into satask

     - Ensure satask performs the single-call conversion of queries into CNF and sends the batch to the SAT+theory pipeline (no intermediate per-recursive-call satask invocations).

3) Eliminate recursive ask() handlers (issue #28129)

     - Migrate capability of recursive handlers into satask + theory solvers (EUF first, then LRA, etc.). This both simplifies the call-graph and avoids unnecessary repeated preprocessing.

4) Rebalance DSU vs explanation performance

     - Experiment with alternatives to standard path compression (e.g., store merge history, maintain justification pointers) and benchmark explanation latency.

     - Proposed experiments: measure time per union, time per explanation, and total runtime on representative CNFs.

5) Extend theory support

     - Add more theories (Linear Real Arithmetic (LRA), arrays, bitvectors) and their combination strategies.

6) Improved minimization for conflicts

     - Implement clause minimizers (e.g., iterative removal of literals from explanations) to refine minimality.

7) Benchmarks & scaling tests

     - Run the solver on larger CNFs extracted from real SymPy workloads and measure SAT decisions, learned clause size distribution, and total solve time.










