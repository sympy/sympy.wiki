# LFortran SymPy Project Ideas (GSoC 2019)

[LFortran](https://gitlab.com/lfortran/lfortran) is a modern open-source (BSD licensed) interactive Fortran compiler
built on top of LLVM. It can execute user's code interactively to allow
exploratory work (much like Python, MATLAB or Julia) as well as compile to
binaries with the goal to run user's code on modern architectures such as
multi-core CPUs and GPUs.

The basic idea of LFortran is to provide the infrastructure that can be used as a foundation to do anything related to Fortran (tools that need any of: parsing, source code generation, code transformation, machine code generation, etc.)

LFortran is currently written in Python. Down the line it will get rewritten into C++ for speed and robustness, but even then it will have Python wrappers, so the Python API should not change much.

There are many potential projects regarding Fortran in general and . Please see the two ideas here first for background information:

https://github.com/sympy/sympy/wiki/GSoC-2019-Ideas#code-generation  
https://github.com/sympy/sympy/wiki/GSoC-2019-Ideas#parsing

And then read through LFortran's documentation, mainly the [Developer Tutorial](https://docs.lfortran.org/developer_tutorial/) to understand LFortran's AST and ASR.

This page contains a few well developed ideas.

## SymPy -> Fortran Code Generation and JIT

**Idea**

Code generation from SymPy -> ASR, and then have two options: ASR -> AST -> source code, or ASR -> LLVM -> JIT and load it from Python to test it out.

Down the road the LLVM route might even be producing better (faster) code than using SymEngine->LLVM, because one can do optimizations on the ASR itself and before it is lowered to LLVM (as part of LFortran down the road), especially if one starts using do loops and arrays, because one knows more semantic information at the Fortran level than the LLVM level. And one can at least see the high level Fortran code (for debugging), as opposed to the relatively low level LLVM IR.

Currently SymPy represents Fortran code as a SymPy AST which is a combination of `sympy.codegen.ast` and `sympy.codegen.fnodes`. The `sympy.printing.fcode` module then has a visitor pattern that transforms this `ast`/`fnodes` AST into Fortran source code.

As a first step, one would change `fcode()` to transform this SymPy AST to LFortran's ASR. That will greatly simplify the printing, as LFortran will take care of transforming ASR -> AST (adding variable definitions mostly) and AST->source code. So SymPy code will get simplified. But also this will enable to then use LFortran to just in time compile this ASR and execute it from Python, thus allowing to interactively test the generated code.

One would port all the features from `fcode()` into LFortran, where it makes sense. SymPy should only do things which are SymPy specific.

After this is done, one can implement more features. For example it could be useful if the code
printers could output parallel code using OpenMP directives (e.g. parallel for loops
for C and Fortran, including use of reduction). Most printers do not yet support the
new AST nodes, it would be useful if those were extended so that they can express ASTs
created e.g. by functions in `sympy.codegen.algorithms`.

Another idea for codegen is to add more support for directly working with matrices. For instance, matrix expressions (`sympy.matrices.expressions` objects) should print LAPACK calls.


## Parsing Fortran code to SymPy

**Idea**

LFortran can parse Fortran source code to AST and then convert AST to ASR.
This ASR will then get inspected and Fortran expressions identified and converted to SymPy expressions.
This would allow SymPy to easily read in, alter, and write out computational Fortran code. This project would enable
many other projects in the future.

This would be a general framework, some applications of this will be to optimize floating point expressions (à la https://herbie.uwplse.org/), or to load the right hand side expressions and generate manufactured solution, or to just check that a spherical harmonics implementation has the right expressions in it. Part of this project can also be to implement a capability in LFortran to track the values of variables ("x") that go into an expression when you actually run the code on production data. And then based on the range of "x" (and other variables), determine which symbolic simplifications make sense to make things more accurate --- and to provide faster implementations of special functions, say if it is determined that "x" in sin(x) is in the range [0, 1e-3], then there are much faster polynomial approximations that give the same accuracy (the same might be possible if the range is say [1.5, 1.7], or any other finite range).