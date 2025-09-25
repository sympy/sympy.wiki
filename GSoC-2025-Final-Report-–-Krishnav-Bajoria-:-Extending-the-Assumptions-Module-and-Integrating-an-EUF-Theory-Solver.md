# **Contributor: Krishnav Bajoria**

# **Project: Extending the Assumptions Module and Integrating an EUF Theory Solver**

# 1. Project Goals

The main objective of my project was to improve SymPy’s assumption handling system and integrate a new theory solver for equality with uninterpreted functions (EUF) into the ask framework. This included:

1) Fixing low-hanging fruit in the ask system for linear inequalities and trivial implications.

2) Refactoring assumption normalization and preprocessing to simplify reasoning and improve performance.

3) Implementing a new EUF theory solver, including proof-producing congruence closure, for efficient SAT solver integration.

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

1) Integrating the EUF solver with the ask system.

2) Removing the provisional `euf_ask` file.

3) Fully replacing recursive rule handlers with SAT + theory solvers. (Most important and challenging)

4) Extending support with additional theory solvers.










