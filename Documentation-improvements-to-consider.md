* Status flags:
    * (E) = endorsed in SymPy community (on Google Group, GitHub, etc.)
    * (I) = issue created
    * (P) = pull request
    * (M) = pull request merged
# Improvements to consider:
* General
    * Feature @SymPy twitter account on documentation template
    * ([I-22652](https://github.com/sympy/sympy/issues/22652) [P-22709](https://github.com/sympy/sympy/pull/22709) M) Navigation: Last page of a sections should have Next topic = index of next section, namely
        * Last page of Tutorial should have Next topic = Guides
        * Last page of Guides should have Next topic = Explanation
    * (E [I-22716](https://github.com/sympy/sympy/issues/22716)) Improve documentation formatting by changing Sphinx theme
        * Create pull request for PyData
        * Create pull request for Book
    * Set width and height of SymPy logo:  Image elements do not have explicit width and height
        * Set an explicit width and height on image elements to reduce layout shifts and improve CLS. "../_static/sympylogo.png" 
    * Display the Diataxis category even more prominently, in addition to breadcrumbs at the top of each page.
    * Improve explanation of how to update, build, and test documentation. Instructions are currently spread across multiple pages ([Development workflow wiki](https://github.com/sympy/sympy/wiki/Development-workflow#modify-code), [Documentation style guide](https://docs.sympy.org/latest/documentation-style-guide.html#examples-section)), and there is no example of the whole process.
* Reference (API) documentation
    * [Core relational](https://docs.sympy.org/dev/modules/core.html?highlight=atoms%20relational#module-sympy.core.relational)
        * Add table for valid values of rop: there is no listing of those keys, at least none found from searching for ValidRelationOperator on the docs site.
        * ([I-22674](https://github.com/sympy/sympy/issues/22674) P [22694](https://github.com/sympy/sympy/pull/22694)) Describe how `rop` can set, and [`rel_op` can get](https://stackoverflow.com/questions/67153048/reliable-way-to-extract-values-from-parse-sympy-result),  the relation type.
* Tutorial
    * ([I-22586](https://github.com/sympy/sympy/issues/22586) [P-22645](https://github.com/sympy/sympy/pull/22645)) [What's Next page](https://github.com/sympy/sympy/wiki/Tutorial:-What's-Next-page) (at end of tutorial)
* Guides
    * ([I-22598](https://github.com/sympy/sympy/issues/22598)) [Parsing solutions](https://github.com/sympy/sympy/wiki/Guide:-Parsing-solutions)
    * (E) Parsing unsolved expressions
    * ([I-22629](https://github.com/sympy/sympy/issues/22629) [P-22629](https://github.com/sympy/sympy/issues/22629)) Reorder guides: Put _Contributing to SymPy_ last
    * (E) Solvers: first explain how to solve equations and inequalities, particularly explaining the strengths of different solvers, when to use each, and giving examples of each
    * (E) Add an example to solveset() on how to solve a set of equations or inequalities in a single variable (if it does--the documentation is ambiguous on whether this is even possible)
    * (E) Add an example to solve() on how to solve a set of equations or inequalities, in a single variable, then in multiple variables (if possible)
    * What kinds of things you can do with SymPy (Calculus, Linear Algebra, etc.), as the [wiki tutorial](https://github.com/sympy/sympy/wiki/Tutorial) nicely does
* [Contributing documentation](https://docs.sympy.org/dev/guides/contributing/documentation-style-guide.html)
    * (E [I-22655](https://github.com/sympy/sympy/issues/22655) [P-22733](https://github.com/sympy/sympy/pull/22733)) Explain [how to use Docker to build HTML documentation.](https://github.com/sympy/sympy/issues/22629#issuecomment-991698653).
    * [State that](https://docs.sympy.org/dev/guides/contributing/dev-setup.html#virtual-environment-setup) venv folder needs to be named .venv because that's what's in gitignore. May need to add instructions for creating virtual environment using straight Python (not Anaconda).
* (E) At the top of each of the low-level solvers pages, put a note that you probably want to use a high-level solver instead--I reached the inequalities solvers page via a web search, and thought I had to use it instead of solve
* (E) Use simpler math for examples, or at least the first example for a function. For example, that page on [solving inequalities](https://docs.sympy.org/latest/modules/solvers/inequalities.html) has as its first example the following. I didn't know what the Poly function was (plus I couldn't find documentation for it), so I couldn't understand the solver.
    * `solve_rational_inequalities([[ ((Poly(-x + 1), Poly(1, x)), '>='),`
    * `((Poly(-x + 1), Poly(1, x)), '<=')]])`
    * `{1}`