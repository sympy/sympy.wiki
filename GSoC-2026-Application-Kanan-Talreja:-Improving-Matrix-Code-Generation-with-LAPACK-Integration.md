## Me the Person
### About me
Hello, my name is Kanan Talreja. I am pursuing B.Tech in Computer Science from SDITS, Khandwa. I started my programming journey with C/C++, and further moved to Java and JavaScript. Currently, I am learning about Quantum Computing and Simulations. While I was learning Python, I got interested in SymPy while exploring how it could be used for scientific computing and simulations. I started contributing to SymPy through my first PR #29284, which adds a docstring to the MutableDenseMatrix.
### Personal Details
* Name: Kanan Talreja
* Email: kanantalrejahdkh@gmail.com
* Github: 29kanan
* LinkedIn: [kanan-talreja](https://www.linkedin.com/in/kanan-talreja-196a42253/)
* University: Shri Dadaji Institute of Science and Technology (SDITS)
* Degree: B.Tech, CSE
* Location: Khandwa, MP
* Country: India
* Time Zone: GMT+5:30
* Language of Communication: English

***

## Me the Programmer
### What platform do you use to code? What editor do you prefer and why?
I have worked with Eclipse for Java and Visual Studio Code for most of the languages (C, C++, Java, JavaScript, and Python). As for version control, I am comfortable using both git bash and VS Code terminal.

### My programming experience
I have built a strong foundation by starting with the C/C++ language. Further, I learnt full-stack web development in Java that includes Core Java, JDBC, Servlet, and JSP. I have made a full-stack schedule manager website for my college using Java Full-Stack. 

Beyond that, I have developed and deployed a few JavaScript projects:

* [IP-Address-Tracker](https://github.com/29kanan/IP-Address-Tracker)

* [Voice-To-Do-List](https://github.com/29kanan/Voice-To-Do-List)

### My experience with Python
* **Projects**: I developed a mini transpiler in Python that converts SymPy mathematical expressions to valid and optimized C code. I implemented a recursive architecture to handle complex nested arithmetic operations such as Add, Mul, and Pow.

  * [Python-Mini-Transpiler](https://github.com/29kanan/Python-to-C-mini-transpiler)

* **Contributions**: My first contribution was made on SymPy, where I added the docstring for MutableDenseMatrix- [PR #29599](https://github.com/sympy/sympy/pull/29599)

### My favourite features of Python
While I was learning Python, I was quite fascinated by decorators and how functions behave in Python as mutable objects. In Python, a decorator is a callable function that is different from an annotation in Java, which acts as a label.

### My favourite feature of SymPy
My favourite feature is the `refine()` function, especially when applied over a matrix expression with a logical assumption. When I used `refine()` on A.inv() with the logical assumption- A is an orthogonal matrix, I found it interesting how it simplified it to the A.T operation.

```
from sympy import MatrixSymbol, Q, refine
A = MatrixSymbol('A', 3, 3)
refine(A.inv(), Q.orthogonal(A))  # simplifies to A.T
```

***

## Me and My Project
### About the Project
The project focuses on integrating LAPACK backend in the codegen module to process matrix operations in a more efficient way. Currently, the codegen generates element-wise scalar operations for matrix expressions, resulting in inefficient code. I propose integrating LAPACK-based code generation to replace these scalar expressions with high-performance library calls for matrix expressions, such as LAPACKE_dgesv for MatrixSolve.

### What I want to achieve
I aim to embed the following LAPACK calls for their corresponding matrix expressions:

| LAPACK Function calls | Matrix Expressions | Description |
|---|---|---|
| `LAPACKE_dgesv` | `MatrixSolve(A, b)` | Linear System Solver Ax = b |
| `LAPACKE_dgetri` | `Inverse(A)` | Matrix Inverse |
| `LAPACKE_dgemm` | `A * B` | Matrix Multiplication |
| `LAPACKE_dgetrf` | `A.LUdecomposition()` | LU factorization with partial pivoting |
| `LAPACKE_dgeev` | `A.eigenvals()` | Eigenvalues or Eigenvectors |

The first three are the primary targets, with the remaining as stretch goals if time permits.
#### Language of Implementation - C language is the primary focus; we can move towards Fortran if time allows.

### Project Architecture
#### The current architecture of how codegen handles Matrix expressions:
For example:- User passed `A.inv()` expression to the `codegen()`, where `A` is a 3x3 Matrix. It will go through the flow as mentioned below:

User $\rightarrow$ codegen() $\rightarrow$ write() $\rightarrow$ dump_code() $\rightarrow$ _call_printer() $\rightarrow$ (Loop: 1 to N*N) $\rightarrow$ Printer.doprint()

In the current architecture of codegen, the `_call_printer()` workflow performs an $O(N^2)$ iteration to generate 9 scalar assignments (for a 3x3 matrix) for the matrix inverse operation. Also, it reevaluates the same determinant, causing redundant calculations in the generated code. It happens when the language is passed into the `codegen()` method.

When a CodeGen object is passed with `cse` flag set as 'true', the calculation redundancy reduces, but the output remains fundamentally limited by the scalar expansion. Even with CSE, the architecture generates $O(N^2)$ assignments.

#### The architecture I propose:
My idea is to intercept the `codegen()` method to detect the matrix expressions early and direct them to a specialized LAPACK-based `CodeGen` subclass for each language (Fortran, C99). The architecture also includes fixing the `_print_assignment()`, which is inside the printing module, for the matrix expressions, and implementing printer methods (such as `_print_MatrixSolve()` for MatrixSolve expression). This reduces the $O(N^2)$ scalar assignments to $O(1)$ library call (LAPACKE call).

| Method | Output | Complexity |
|---|---|---|
| `codegen()` method with language specified | redundant calculations and scalar expansion | $O(N^2)$ |
| `CodeGen` object with CSE flag (true) | optimized scalar expansion | $O(N^2)$ |
| Integrating `LAPACKE` function calls | One library call | $O(1)$ |

### Project Timeline

| Timeline | Focus |
|---|---|
| Community Bonding Period (3 weeks) | discuss and refine the architecture with mentors. Finalise the list of target routines. |
| Week 1-2 | Finalise codegen interception, clean up the prototype and add proper tests |
| Week 3-5 | Implement `Inverse(A)` $\rightarrow$ `_dgetri`  and handle row/column major ordering for C99 and Fortran |
| Week 6-8 | Implement `MatriSolve` for Fortran and add `_dgemm` for Matrix multiplication |
| Week 9-10 | Add support for eigenvalue decomposition and SVD, and implement automatic float/double type dispatching |
| Week 11-12 | Testing, writing documentation and docstring, and final PR cleanup |

***

### What have other people done on this idea?
In the 2019 GSoC program, there was some work done by Ankit Pandey, where he also created a MatrixSolve node for the Linear System solver: [Extending Codegen Gsoc 2019](https://github.com/sympy/sympy/wiki/GSoC-2019-Report-Ankit-Pandey:-Extending-Codegen). I extended codegen from `MatrixSolve` for LAPACK integration to support matrix operations.

### Project Size
**I chose a large size (350 hours)** because refactoring the core codegen pipelines to reduce the $O(N^2)$ scalar expansion to the $O(1)$ library call with a robust, type-aware LAPACK-based code translation requires heavy modification of the matrix handling across different languages (C/Fortran).

### Why I chose this project
I was interested in transpilers and also coded one for Python to C code conversion. Later, I got introduced to the codegen and autowrap modules. I was curious about how the codegen works and explored the codebase. I am learning Quantum computing simulations where large matrix operations are heavily used, which made the inefficiency of the current codegen even more apparent to me for matrices.

When I found this project on the LAPACK code generation for matrix operations to generate more efficient code, I was determined to work on this project as it was directly connected to what I had already been exploring in the codebase.

### What qualifications do I have to implement my idea?
1. **Understanding of SymPy's Codegen pipeline**: I have spent dedicated time to get a grasp of SymPy's codegen pipelines and then came up with an architecture to integrate LAPACK calls into the codegen module. Along with the codegen module, I have traced the workflow to the `CodePrinter` class (`CCodePrinter`, `FCodePrinter`), and printing module, which enabled me to build a prototype, identify the necessary method overrides, and where else the changes would be made (in printing module and printer classes).
2. **Understanding of Matrix Expressions in SymPy**: My first contribution to SymPy was related to Matrix, where I added a docstring for the `MutableDenseMatrix` class. Through my first PR and the research, I learned about SymPy's Matrix expressions, and I can handle the mapping of `MatrixSymbol` to LAPACKE C-types. I understand how to manage metadata (such as shape, type) and memory alignment (Row-major, Col-major) for `MatrixExpr`, which is crucial for LAPACK integration.
3. **Developed a Prototype**: I have an active PR that demonstrates the feasibility of the architecture. The prototype generates the `dgesv` call for `MatrixSolve` expression, which is a functional proof-of-concept. I have explained the technical aspects of it further in the **Patch Requirement** section.

***

## Patch requirement
Through my contributions to SymPy, I was able to understand the codebase deeply, along with its workflow from the codegen pipelines to documentation and testing. My prior contributions:

* [PR #29599](https://github.com/sympy/sympy/pull/29599) [open]: Adds `LAPACKCCodeGen` class to map `MatrixSolve` to `LAPACKE_dgesv` LAPACK function call.
The `LAPACKCCodeGen` class inherits from the `CCodeGen` class and **overrides methods**:

  * `_preprocessor_statement`: To add lapacke.h header file to the C code.

  * `_declare_locals`: To declare local vars that are passed into the LAPACKE_dgesv() method, e.g., n, nrhs, ipiv[], info.

  * `routine`: To create a routine for the LAPACK-based C code.

  * `_call_printer`: It calss the _print_MatrixSolve which returns the LAPACKE_dgesv() function call code. The `_print_MatrixSolve` is created inside the printing module.

The difference I observed between the outputs of both the architectures after running the program:

```
from sympy.utilities.codegen import codegen
from sympy import MatrixSymbol
A = MatrixSymbol('A', 3, 3)
[(c_name, c_code), (h_name, c_header)] = codegen(('f', A.inv()), 'C', 'test')
print(c_code)
```

```
/******************************************************************************
 *                    Code generated with SymPy 1.15.0.dev                    *
 *                                                                            *
 *              See http://www.sympy.org/ for more information.               *
 *                                                                            *
 *                       This file is part of 'project'                       *
 ******************************************************************************/
#include "test.h"
#include <math.h>

double f(double *A) {

   double f_result;
   f_result[0] = (A[4]*A[8] - A[5]*A[7])/(A[0]*A[4]*A[8] - A[0]*A[5]*A[7] - A[1]*A[3]*A[8] + A[1]*A[5]*A[6] + A[2]*A[3]*A[7] - A[2]*A[4]*A[6]);
   f_result[1] = (-A[1]*A[8] + A[2]*A[7])/(A[0]*A[4]*A[8] - A[0]*A[5]*A[7] - A[1]*A[3]*A[8] + A[1]*A[5]*A[6] + A[2]*A[3]*A[7] - A[2]*A[4]*A[6]);
   f_result[2] = (A[1]*A[5] - A[2]*A[4])/(A[0]*A[4]*A[8] - A[0]*A[5]*A[7] - A[1]*A[3]*A[8] + A[1]*A[5]*A[6] + A[2]*A[3]*A[7] - A[2]*A[4]*A[6]);
   f_result[3] = (-A[3]*A[8] + A[5]*A[6])/(A[0]*A[4]*A[8] - A[0]*A[5]*A[7] - A[1]*A[3]*A[8] + A[1]*A[5]*A[6] + A[2]*A[3]*A[7] - A[2]*A[4]*A[6]);
   f_result[4] = (A[0]*A[8] - A[2]*A[6])/(A[0]*A[4]*A[8] - A[0]*A[5]*A[7] - A[1]*A[3]*A[8] + A[1]*A[5]*A[6] + A[2]*A[3]*A[7] - A[2]*A[4]*A[6]);
   f_result[5] = (-A[0]*A[5] + A[2]*A[3])/(A[0]*A[4]*A[8] - A[0]*A[5]*A[7] - A[1]*A[3]*A[8] + A[1]*A[5]*A[6] + A[2]*A[3]*A[7] - A[2]*A[4]*A[6]);
   f_result[6] = (A[3]*A[7] - A[4]*A[6])/(A[0]*A[4]*A[8] - A[0]*A[5]*A[7] - A[1]*A[3]*A[8] + A[1]*A[5]*A[6] + A[2]*A[3]*A[7] - A[2]*A[4]*A[6]);
   f_result[7] = (-A[0]*A[7] + A[1]*A[6])/(A[0]*A[4]*A[8] - A[0]*A[5]*A[7] - A[1]*A[3]*A[8] + A[1]*A[5]*A[6] + A[2]*A[3]*A[7] - A[2]*A[4]*A[6]);
   f_result[8] = (A[0]*A[4] - A[1]*A[3])/(A[0]*A[4]*A[8] - A[0]*A[5]*A[7] - A[1]*A[3]*A[8] + A[1]*A[5]*A[6] + A[2]*A[3]*A[7] - A[2]*A[4]*A[6]);
   return f_result;

}
```

**with LAPACKE integration**

program:

```
from sympy.utilities.codegen import codegen
from sympy.codegen.matrix_nodes import MatrixSolve
from sympy import MatrixSymbol
A = MatrixSymbol('A', 3, 3)
b = MatrixSymbol('b', 3, 1)
[(c_name, c_code), (h_name, c_header)] = codegen(('f', MatrixSolve(A, b)), 'C', 'test')
print(c_code)
```

**Current codegen workflow:**

```
/******************************************************************************
 *                    Code generated with SymPy 1.15.0.dev                    *
 *                                                                            *
 *              See http://www.sympy.org/ for more information.               *
 *                                                                            *
 *                       This file is part of 'project'                       *
 ******************************************************************************/
#include "test.h"
#include <lapacke.h>
#include <math.h>

int f(double *A, double *b) {
   int n = 3;
   int nrhs = 1;
   int ipiv[3];
   int info;

   info = LAPACKE_dgesv(LAPACK_ROW_MAJOR, n, nrhs, A, n, ipiv, b, nrhs);
   return info;

}
```

* [PR #29284](https://github.com/sympy/sympy/pull/29284) [open]: Adds detailed docstring to `MutableDenseMatrix` class.

