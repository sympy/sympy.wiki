## Me the Person
### About me
Hello, my name is Kanan Talreja. I am pursuing B.Tech in Computer Science from SDITS, Khandwa. I started my programming journey with C/C++, and further moved to Java and JavaScript. Currently, I am learning about Quantum Computing and Simulations. I learned Python and got interested in SymPy while exploring how it could be used for scientific computing and simulations. I started contributing to SymPy through my first PR #29284 that adds a docstring to the MutableDenseMatrix.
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
I have worked with Eclipse for Java and Visual Studio Code for most of the languages (C, C++, Java, JavaScript, and Python)

### My programming experience

### My experience with Python

### My favorite features of Python

### My favorite feature of SymPy


***

## Me and My Project
### About the Project
The project focuses on integrating LAPACK backend in the codegen module to process matrix operations in a more efficient way. Currently, the codegen generates element-wise scalar operations for the matrix expressions, which results in inefficient code. I propose integrating LAPACK-based code generation to replace these scalar expressions with high-performance library calls for matrix expressions such as LAPACKE_dgesv for MatrixSolve.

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

### Why I chose this project
I was interested in transpilers and also coded one for Python to C code conversion. Later, I got introduced to the codegen and autowrap modules. I was curious about how the codegen works and explored the codebase. I am learning Quantum computing simulations where large matrix operations are heavily used, which made the inefficiency of current codegen even more apparent to me.

When I found this project idea on the LAPACK code generation for matrix operations to generate more efficient code, I was determined to work on this project as it was directly connected to what I had already been exploring in the codebase.

### What qualifications do I have to implement my idea?
