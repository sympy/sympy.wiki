This wiki page contains a summary of all the work that was done in my GSoC project.

<h2>About Me</h2>

I am [Naveen Saisreenivas Thota](https://www.github.com/naveensaigit), a 2nd year undergraduate student pursuing Computer Science and Engineering at Indian Institute of Technology, Mandi.

<h2>Project Synopsis</h2>

My project consisted of 2 parts -

* Rational Riccati Solver - I implemented an ODE solver for Riccati equations with rational solutions. This solver is quite important as it can be used as a subroutine for other solvers like the Kovacic solver (for second order linear homogeneous ODEs), Lie group solver (for 1st order nonlinear ODEs), etc.

* ODE test suite - I created a test suite of all ODEs present in _Differential Gleichungen_ by Kamke in SymPy. This book consists of 1940 ODEs of various orders and linearities including systems of ODEs as well. It will be useful to check how many of these SymPy can solve and improve/add solvers based on the errors we encounter in these set of ODEs.

Additionally, I worked for sometime on `dsubs`, a function to facilitate substitutions in differential equations.

<h2>Work Accomplished</h2>

[#21459](https://github.com/sympy/sympy/pull/21459) - Rational Riccati Solver

<h2>Work in Progress</h2>

[Test Suite Repository](https://github.com/naveensaigit/kamke_test_suite/) - A repository which contains all examples from Kamke. The repo has a way to run all the examples and generate a report in both human/machine readable format.

[#20979](https://github.com/sympy/sympy/pull/20979) - PR for `dsubs`, a function for substitutions in differential equations.

<h2>Future Work</h2>

[#21770](https://github.com/sympy/sympy/pull/21770/) - Solver for Part-1 of Kovacic Algorithm. I stopped working on this because it was not clear how to implement parts 2 and 3 of the Kovacic algorithm with the Riccati solver I added.

[#21704](https://github.com/sympy/sympy/pull/21704/) - I initally wrote a parser for Maple to parse the examples from Maple to SymPy. However, most examples could be parsed using `sympify`, so I didn't work on this during the project. However, it will be useful to have a parser for Maple just like how we have one for Mathematica.

<h2>Conclusion</h2>

I have definitely learnt a lot during this summer! The journey from being new to open source to completing an entire project gives me a lot of satisfaction! I would like to sincerely thank my mentors [Oscar Benjamin](https://github.com/oscarbenjamin) and [Aaron Meurer](https://github.com/asmeurer) for helping me throughout the project by continuously reviewing my code and suggesting changes to make it more efficient! I would also like to thank [Nijso](https://github.com/bigfooted) for suggesting the idea for this project and his feedback during the initial days. Lastly, thanks to [Nasser M. Abbasi](https://github.com/nasser1) for his [website](https://www.12000.org) where he published a list of all ODEs from Kamke in Maple and Mathematica syntax. The test suite could not have been created without his work.