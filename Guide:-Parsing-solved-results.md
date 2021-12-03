* Why: You want to programmatically extract information from solved results
* Example: 
    * To solve: x >=1/2, x <= 7/10
    * Solved: (1/2 <= x) & (x <= 7/10)
    * Extract bounds of x: 1/2 and 7/10
* Structure of solved results
    * SymPy solved results contain atoms, for example (1/2 <= x) and (x <= 7/10)
    * These atoms can be programmatically accessed to extract desired values
* How:
    * Set up inequality strings:
        * \>>> inequality_str1 = 'x >=1/2'
        * \>>> inequality_str2 = 'x <= 7/10'
    * Parse into inequalities that SymPy understands:
        * \>>> inequality1 = sympy.parse_expr(inequality_str1)
        * \>>> inequality2 = sympy.parse_expr(inequality_str2)
    * Solve:
        * \>>> eq = solve([inequality1, inequality2])
    * Extract information using .atoms(), which returns the set of all the atoms
    * Without any arguments, .atoms() returns all indivisible entities in the solved result:
        * \>>> eq.atoms()
        * {1/2, x, 7/10}
    * In this case, we want to extract information about the relations, so we use the Relations argument for .atoms():
        * \>>> from sympy.core.relational import Relational
        * \>>> rel = eq.atoms(Relational)
        * \>>> rel
        * {1/2 <= x, x <= 7/10}
    * Now we can extract information about the atoms:
        * \>>> for atom in rel:
            * \>>> print(atom)
        * 1/2 <= x
        * x <= 7/10
    * A [Relational atom](https://docs.sympy.org/dev/modules/core.html?highlight=lhs#sympy.core.relational.Relational), for example 1/2 <= x, has three named properties of interest:
        * lhs: the left hand side of the relation, for example 1/2 (value)
        * rel_op: the relational operator, for example '<=' (string)
        * rhs: the right hand side of the relation, for example x (symbol)
    * So we can get the three parts of each atom:
        * \>>> for atom in rel:
            * \>>> print([atom.lhs, atom.rel_op, atom.rhs])
        * [1/2, '<=', x]
        * [x, '<=', 7/10]
    * For this purpose, we want to extract the values (1/2 and 7/10), not the symbol (x). To ensure the symbol is always on the left side, we get the [canonical](https://docs.sympy.org/dev/modules/core.html?highlight=canonical#sympy.core.relational.Relational.canonical) form of each relational atom using .canonical:
        * \>>> for atom in rel:
	        * \>>> print(atom.canonical)	
        * x >= 1/2
        * x <= 7/10
    * Now we can extract the values:
        * \>>> for atom in rel:
            * \>>> print(atom.canonical.rhs)
        * 1/2
        * 7/10