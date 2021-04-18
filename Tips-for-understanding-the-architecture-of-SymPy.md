As the [SymPy paper](https://peerj.com/articles/cs-103/#p-107) says, 
> software architecture is of central importance in any large software project
>> because it establishes predictable patterns of usage and development.
>
> (Shaw & Garlan, 1996)

When contributing to SymPy, it is helpful to understand SymPy's architecture. Understanding SymPy's architecture enables contributors to understand the "predictable patterns of usage and development" in SymPy. When fixing bugs or adding new features, it is good to follow these predictable patterns to ensure the consistency of SymPy's design.
  
How can a new SymPy contributor gain a better understanding of SymPy's architecture, structural components, and design principles?

Here are a few resources that may be helpful:
* [the architecture section of the SymPy paper](https://peerj.com/articles/cs-103/#architecture)
* [Ondřej’s approach to learning SymPy](https://web.archive.org/web/20200403130424/https://docs.sympy.org/latest/guide.html)
  * To understand how any function, class, or algorithm works in SymPy, use a debugger tool, such as [pdb](https://docs.python.org/3/library/pdb.html), to trace through the code as it runs. (highly recommended!) 
* [the documentation for the Basic class](https://github.com/sympy/sympy/blob/master/sympy/core/basic.py)
* [an article on classification in SymPy](https://docs.sympy.org/latest/special_topics/classification.html)
