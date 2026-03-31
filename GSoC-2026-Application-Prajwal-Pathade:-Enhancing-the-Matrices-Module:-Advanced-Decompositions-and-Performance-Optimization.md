# Enhancing the Matrices Module: Advanced Decompositions and Performance Optimization
## About Me
### Bio: 
Hello I am Prajwal Pathade, a 2nd year B-Tech, Computer Science undergraduate at IIT Jodhpur. I started my programming journey with C/C++ and gradually moved to Python,which I now use extensively for scientific computing and machine learning tasks. While exploring computing, I got interested in symbolic mathematics and discovered SymPy, and since then I’ve been exploring it and contributing along the way. 

## Personal details :

* Name: Prajwal Pathade
* Email: [prajwalpathade7@gmail.com](mailto:prajwalpathade7@gmail.com)
* GitHub username: Prajwal712
* LinkedIn: [linkedin.com/in/prajwal-pathade-46a599315](https://www.linkedin.com/in/prajwal-pathade-46a599315?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3BuX%2Fi3wA8T12EArp3h0E1RQ%3D%3D)
* University: Indian Institute of Technology (IIT) Jodhpur
* Degree : Btech - CSE
* Location: Jodhpur, Rajasthan
* Country : India
* Time Zone : GMT+5:30
* Language of Communication : English

## Me the programmer
### What platform do you use to code? What editor do you prefer and why?
I develop on Linux based ubuntu (Dual booted). My primary editor is VS code because of its simplified user interface, integrated terminal, and seamless Git integration, which makes managing open-source contributions highly efficient.
### What is your experience programming? Tell us about something you have created.
As a 2nd-year CSE student at IIT Jodhpur, I have done my coursework in Data Structures, Algorithms, and Object-Oriented Programming using C++ and Python. I have developed a Quantum safe email client simulator which uses a quantum key distributor to safely distribute the keys between the users making the communication more secure. I had used HTML ,CSS and Javascript for the frontend of the project and Python mainly for the backend part due to availability of various useful libraries(for eg the cryptography library used for encryption and decryption).
### What is your experience with Python? What are your favorite features of Python that are lacking in most other common programming languages? What, in your opinion, is the most advanced Python language feature or standard library functionality that you have used?
I have been using Python extensively in many of my projects, including the one I mentioned in the previous question. My favorite feature is the expressive syntax and the power of list/dictionary comprehensions, which allow for concise and readable mathematical operations compared to languages like C++.  Additionally, Python’s extensive ecosystem of libraries makes it an extremely versatile and powerful language for a wide range of applications. One of the more advanced libraries I have worked with is the cryptography library.
### What is your favorite feature of SymPy? Demonstrate it here with a cool example.
Computing the eigenvalues using sympy’s symbolic matrix operations is one of my favorite features.

`For Eg: `
`from sympy import Matrix, symbols`
`x = symbols('x')`
`A = Matrix([[x, 1],`
      `[0, x]])`
`eigenvals = A.eigenvals()`
`print(eigenvals)`
### Have you ever used git or another version control system?
Yes, I have used git for many of my course and hackathon projects. I am comfortable managing forks, branching,  and navigating the GitHub pull request and review process, as demonstrated by my merged contributions to the SymPy repository. I also have used Unity version control while working on a research project for one of my university professor.

## Me and my project
### What do you want to achieve?
This project aims to expand and optimize SymPy's matrices module within a 175-hour timeframe. The primary goals are:
1. **Implement Missing Matrix Decompositions:** Specifically, adding robust, exact symbolic support for Polar Decomposition and Schur Decomposition (Exploratory / Partial).
2. **Optimize Existing Matrix Algorithms:** Build on my previous contribution ([PR #28750](https://github.com/sympy/sympy/pull/28750)) to systematically identify and remove computational bottlenecks—such as redundant invertibility checks or inefficient loop structures—in existing matrix factorization and inversion methods.
### What excites you about this project? Why did you choose it?
During my earlier contributions, I noticed how even minor structural inefficiencies—like forcing a determinant calculation during an LU decomposition—can drastically slow down symbolic computation. The opportunity to implement complex mathematical algorithms from scratch and make the core matrices module faster and more robust is highly motivating.
### What qualifications do you have to implement your idea?
My coursework at IIT Jodhpur provides a rigorous grounding in both the mathematics required (Linear Algebra, Discrete Mathematics) and the software engineering principles needed (Algorithm Analysis, Data Structures, Software Development). Furthermore, I have already successfully contributed to the sympy.matrices.inverse module, proving my ability to understand, safely modify, and optimize this specific area of the codebase.
### What have other people done on this idea? Has it been implemented before?
Standard numerical libraries like NumPy and SciPy have robust implementations of these decompositions using LAPACK. However, SymPy requires symbolic and exact implementations. SymPy currently supports LU, QR, and Cholesky decompositions. Algorithms for the new decompositions will be referenced from standard texts like Matrix Computations by Golub and Van Loan, adapted for symbolic manipulation.
### How much time do you plan to invest in the project before, during, and after the Summer of Code?
I am proposing a 175-hour (medium) project. I plan to dedicate 15-20 hours per week during the GSoC coding period. I do not have any major vacations planned. By narrowing the scope to specific decompositions and targeted optimizations, I ensure that all my pull requests will be thoroughly tested and documented.
## Schedule (Targeting the 175-hour track)
### Community Bonding (May)
* During this period, I’ll spend time figuring out the exact approaches I want to take for Polar decomposition. I plan to look into different methods (iterative vs direct algebraic) and see what actually makes sense in the context of symbolic computation in SymPy.
* Alongside that, I’ll go through the matrices module more carefully to understand how new functionality should fit in. 
* I’ll stay in touch with mentors throughout this phase to validate my approach before starting implementation.
### Weeks 1–4: Polar Decomposition
* I’ll start with Polar decomposition.
* Firstly I will try to get a working version for simpler cases, instead of trying to handle everything at once. I’ll likely rely on existing operations like eigenvalue-based methods or matrix square roots wherever possible.
* Once the basic version is working, I’ll try to extend it to handle more cases, including edge situations like non-invertible or complex matrices. Testing will be done alongside development so I can catch issues early and solve them.
### Weeks 5–6: Schur Decomposition (Exploratory / Partial)
* I will explore Schur decomposition and attempt a basic implementation for simpler symbolic cases.
* The goal here is to:
1. understand feasibility within SymPy
2. implement a limited but correct version if possible
* If full implementation is not feasible within the timeframe, I will document findings and provide partial functionality.
### Weeks 7–9: Performance Profiling and Optimization
* In this phase, I’ll shift focus to performance.
* Using profiling tools, I’ll try to identify slow parts of the matrices module, especially in operations like Gaussian elimination, determinant computation, or decompositions. Based on what I find, I’ll work on removing unnecessary computations or improving existing logic, similar to what I did earlier with _inv_LU.
### Weeks 10–12: Finalization, Documentation, and Buffer
* During this last phase I will try to polish things up and also this time will act as a buffer to complete any earlier pending work.
* During this I will also try to address all the mentor feedbacks and improve the documentation.

## Patch requirement
I have actively contributed to SymPy and become familiar with its codebase, development workflow, and testing infrastructure. My contributions so far include:
* Merged:[ PR #28750](https://github.com/sympy/sympy/pull/28750) - Removed the unnecessary _verify_invertible check from _inv_LU, significantly improving performance for large symbolic matrices where the determinant calculation was a bottleneck.
* Merged:[ PR #28739](https://github.com/sympy/sympy/pull/28739) - Added comprehensive regression tests for sin_zeros intersection with various Intervals and ImageSets to ensure previously fixed bugs remain resolved.
* Closed:[ PR #28808](https://github.com/sympy/sympy/pull/28808) - Attempted to fix a solve() crash on coupled trigonometric systems. While closed, tackling this deep issue in the solvers module heavily expanded my understanding of SymPy's core equation processing.