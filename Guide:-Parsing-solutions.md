# Parsing Solutions

* Why: You want to programmatically extract information from the solution
* Example:
    * You have a system of inequalities of a single variable, x. You want to solve the system of inequalities to determine the bounds of that variable.
    * To solve: The system of inequalities 10 * x >= 5, 10 * x <= 7
    * Solution: (1/2 <= x) & (x <= 7/10)
    * Extract bounds of x: 1/2 and 7/10
* Solution: `sympy.solve(...)` returns a solution, which you can access in a couple ways depending on what you want to do with it:
    * (1) If you simply want to view the solution, you can output them as a string, for example `(1/2 <= x) & (x <= 7/10)`
    * (2) If you want to process the solution programmatically, use can use its atomic structure to extract information:
        * Atoms are objects, for example `x` and `1/2`
        * By default, only objects that are truly atomic and cannot be divided into smaller pieces are returned: symbols, numbers, and number symbols like I and pi. It is possible to request atoms of any type, however.
        * In particular, SymPy solutions can contain relational atoms. Relational atoms express the relationship between objects, for example `(1/2 <= x)` expresses that 1/2 is less than or equal to x.
        * These relational atoms can be programmatically accessed to extract desired values
* First, prepare the system of inequalities to be solved
    * `Import SymPy modules`
    * `from sympy import parse_expr, solve`
    * Set up inequality strings:
        * \>>> `inequality_str1 = '10*x >= 5'`
        * \>>> `inequality_str2 = '10*x <= 7'`
    * Parse into inequalities that SymPy understands:
        * \>>> `inequality1 = parse_expr(inequality_str1)`
        * \>>> `inequality2 = parse_expr(inequality_str2)`
    * Make a system of the inequalities by putting them into a Python list:
        * \>>> `inequalities = [inequality1, inequality2]`
* (1) How to view solution: Simply call `solve(...)`:
    * \>>> `solve(inequalities)`
    * `(1/2 <= x) & (x <= 7/10)`
    * Notice that SymPy has automatically reduced the fraction 5/10 to 1/2.
* (2) How to programmatically process solution:
    * Save the solution to a variable:
        * \>>> `solution = solve(inequalities)`
    * If you want to manually verify the solution, simply call that variable:
        * \>>> `solution`
        * `(1/2 <= x) & (x <= 7/10)`
    * Extract information using `.atoms()`, which returns the set of all the atoms
    * Without any arguments, `.atoms()` returns all indivisible entities (once) in the solution:
        * \>>> `solution.atoms()`
        * `{x, 7/10, 1/2}`
    * In this case, we want to extract information about the relations, so we use the Relations argument for .atoms() to preserve the relations:
        * \>>> `from sympy.core.relational import Relational`
        * \>>> `relational_atoms = solution.atoms(Relational)`
        * \>>> `relational_atoms`
        * `{1/2 <= x, x <= 7/10}`
    * Now we can extract information about the atoms:
        * \>>> `for atom in relational_atoms:`
            * \>>> `print(atom)`
        * `1/2 <= x`
        * `x <= 7/10`
    * A [Relational atom](https://docs.sympy.org/dev/modules/core.html?highlight=lhs#sympy.core.relational.Relational), for example `1/2 <= x`, has three named properties of interest:
        * `lhs`: the left hand side of the relation, for example 1/2 (value)
        * `rel_op`: the relational operator, for example '<=' (string). Other options are '<', '>=', and '>'.
        * `rhs`: the right hand side of the relation, for example x (symbol)
    * So we can get the three parts of each atom:
        * \>>> `for atom in relational_atoms:`
            * \>>> `print([atom.lhs, atom.rel_op, atom.rhs])`
        * `[1/2, '<=', x]`
        * `[x, '<=', 7/10]`
    * For this purpose, we want to extract the values (1/2 and 7/10), not the symbol (x). To ensure the symbol is always on the left side, we get the [canonical](https://docs.sympy.org/dev/modules/core.html?highlight=canonical#sympy.core.relational.Relational.canonical) form of each relational atom using .canonical:
        * \>>> `for atom in relational_atoms:`
	        * \>>> `print(atom.canonical)`
        * x >= `1/2`
        * x <= `7/10`
    * Now we can extract the values into a list:
        * \>>> `values = []`
        * \>>> `for atom in relational_atoms:`
            * \>>> `values.append(atom.canonical.rhs)`
        * \>>> `values`
        * `[7/10, 1/2]`
    * To determine the lower and upper bounds, we can use `min` and `max`:
        * \>>> `lower_bound = min(values)`
        * \>>> `lower_bound`
        * `1/2`
        * \>>> `upper_bound = max(values)`
        * \>>> `upper_bound`
        * `7/10`
* More about atoms: We can also extract atoms of given types
    * Numbers:
        * \>>> `from sympy import Number`
        * \>>> `solution.atoms(Number)`
        * `{7/10, 1/2}`
    * Symbols:
        * \>>> `from sympy import Symbol`
        * \>>> `solution.atoms(Symbol)`
        * `{x}`
* Note: We recommend `solve()` because its solutions are easier to parse than those of [`solve_set()`](https://docs.sympy.org/dev/modules/solvers/solveset.html?highlight=solveset). You may be able to convert a solution of `solve_set()` using [`solvify()`](https://docs.sympy.org/dev/modules/solvers/solveset.html?highlight=solvify#sympy.solvers.solveset.solvify) to be similar to the solution of `solve()`.