* Status flags:
    * (E) = endorsed in SymPy community (on Google Group, GitHub, etc.)
    * (S) = started
# Improvements to consider:
* [Core relational](https://docs.sympy.org/dev/modules/core.html?highlight=atoms%20relational#module-sympy.core.relational)
    * Lists rop as a property, but that seems inconsistent with rel_op for atoms.
    * For rop, "Valid values can be found in the keys of Relational.ValidRelationOperator" but there is no listing of those keys, at least none found from searching for ValidRelationOperator on the docs site.
    * For atoms, relational operator property is [rel_op](https://stackoverflow.com/questions/67153048/reliable-way-to-extract-values-from-parse-sympy-result), but "rel_op" is nowhere in the documentation.
* Tutorial to add
    * (E) [What's Next page](https://github.com/sympy/sympy/wiki/Tutorial:-What's-Next-page) (at end of tutorial)
* Guides to add
    * (S) [Parsing solutions](https://github.com/sympy/sympy/wiki/Guide:-Parsing-solutions)solutions
    * (E) Parsing unsolved expressions
    * (E) Solvers: first explain how to solve equations and inequalities, particularly explaining the strengths of different solvers, when to use each, and giving examples of each
    * (E) Add an example to solveset() on how to solve a set of equations or inequalities in a single variable (if it does--the documentation is ambiguous on whether this is even possible)
    * (E) Add an example to solve() on how to solve a set of equations or inequalities, in a single variable, then in multiple variables (if possible)
    * What kinds of things you can do with SymPy (Calculus, Linear Algebra, etc.), as the [wiki tutorial](https://github.com/sympy/sympy/wiki/Tutorial) nicely does
* (E) At the top of each of the low-level solvers pages, put a note that you probably want to use a high-level solver instead--I reached the inequalities solvers page via a web search, and thought I had to use it instead of solve
* (E) Use simpler math for examples, or at least the first example for a function. For example, that page on [solving inequalities](https://docs.sympy.org/latest/modules/solvers/inequalities.html) has as its first example the following. I didn't know what the Poly function was (plus I couldn't find documentation for it), so I couldn't understand the solver.
    * `solve_rational_inequalities([[ ((Poly(-x + 1), Poly(1, x)), '>='),`
    * `((Poly(-x + 1), Poly(1, x)), '<=')]])`
    * `{1} `
* Display the Diataxis category even more prominently, in addition to breadcrumbs at the top of each page.