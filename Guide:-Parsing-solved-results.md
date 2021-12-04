# Parsing Solved Results

* Why: You want to programmatically extract information from solved results
* Example:
    * You have a set of inequalities of a single variable, x. You want to solve the set of inequalities to determine the bounds of that variable.
    * To solve: The set of inequalities 10 * x >= 5, 10 * x <= 7
    * Solved: (1/2 <= x) & (x <= 7/10)
    * Extract bounds of x: 1/2 and 7/10
* Solved results: `sympy.solve(...)` returns solved results, which you can access in a couple ways depending on what you want to do with them:
    * (1) If you simply want to view the solved results, you can output them as a string, for example `(1/2 <= x) & (x <= 7/10)`
    * (2) If you want to process the solved results programmatically, use can use their atomic structure to extract information:
        * Atoms are objects, for example `x` and `1/2`
        * By default, only objects that are truly atomic and cannot be divided into smaller pieces are returned: symbols, numbers, and number symbols like I and pi. It is possible to request atoms of any type, however.
        * In particular, SymPy solved results can contain relational atoms. Relational atoms express the relationship between objects, for example `(1/2 <= x)` expresses that 1/2 is less than or equal to x.
        * These relational atoms can be programmatically accessed to extract desired values
* First, prepare the set of inequalities to be solved
    * `Import SymPy modules`
    * `from sympy import parse_expr, solve`
    * Set up inequality strings:
        * \>>> `inequality_str1 = '10*x >= 5'`
        * \>>> `inequality_str2 = '10*x <= 7'`
    * Parse into inequalities that SymPy understands:
        * \>>> `inequality1 = parse_expr(inequality_str1)`
        * \>>> `inequality2 = parse_expr(inequality_str2)`
* (1) How to view solved results: Simply call `solve(...)`:
    * \>>> `solve([inequality1, inequality2])`
    * `(1/2 <= x) & (x <= 7/10)`
    * Notice that SymPy has automatically reduced the fraction 5/10 to 1/2.* How to process solved results programmatically:
* (2) How to programmatically process solved results:
    * Save the results of `solve` to a variable, for example eq:
        * \>>> `eq = solve([inequality1, inequality2])`
    * If you want to manually verify the solved results, simply call that variable:
        * \>>> `eq`
        * `(1/2 <= x) & (x <= 7/10)`
    * Extract information using `.atoms()`, which returns the set of all the atoms
    * Without any arguments, `.atoms()` returns all indivisible entities (once) in the solved result:
        * \>>> `eq.atoms()`
        * `{x, 7/10, 1/2}`
    * In this case, we want to extract information about the relations, so we use the Relations argument for .atoms() to preserve the relations:
        * \>>> `from sympy.core.relational import Relational`
        * \>>> `rel = eq.atoms(Relational)`
        * \>>> `rel`
        * `{1/2 <= x, x <= 7/10}`
    * Now we can extract information about the atoms:
        * \>>> `for atom in rel:`
            * \>>> `print(atom)`
        * `1/2 <= x`
        * `x <= 7/10`
    * A [Relational atom](https://docs.sympy.org/dev/modules/core.html?highlight=lhs#sympy.core.relational.Relational), for example `1/2 <= x`, has three named properties of interest:
        * `lhs`: the left hand side of the relation, for example 1/2 (value)
        * `rel_op`: the relational operator, for example '<=' (string). Other options are '<', '>=', and '>'.
        * `rhs`: the right hand side of the relation, for example x (symbol)
    * So we can get the three parts of each atom:
        * \>>> `for atom in rel:`
            * \>>> `print([atom.lhs, atom.rel_op, atom.rhs])`
        * `[1/2, '<=', x]`
        * `[x, '<=', 7/10]`
    * For this purpose, we want to extract the values (1/2 and 7/10), not the symbol (x). To ensure the symbol is always on the left side, we get the [canonical](https://docs.sympy.org/dev/modules/core.html?highlight=canonical#sympy.core.relational.Relational.canonical) form of each relational atom using .canonical:
        * \>>> `for atom in rel:`
	        * \>>> `print(atom.canonical)`
        * x >= `1/2`
        * x <= `7/10`
    * Now we can extract the values:
        * \>>> `for atom in rel:`
            * \>>> `print(atom.canonical.rhs)`
        * `1/2`
        * `7/10`
* We can also extract atoms of given types:
    * Numbers:
        * \>>> `from sympy import Number`
        * \>>> `eq.atoms(Number)`
        * `{7/10, 1/2}`
    * Symbols:
        * \>>> `from sympy import Symbol`
        * \>>> `eq.atoms(Symbol)`
        * `{x}`