## Me the Person 
### Personal Information: 
* Name: Prayag V 
* University: Vidya Academy of Science and Technology, Kerala, India 
* Short Bio:I'm a second-year BTech AI/ML student with two years of coding experience, specializing in Python. I enjoy learning about AI and exploring 
  new technologies. 
*  Contact info: 
* * Email ID: [v.prayag2005@gmail.com](mailto:v.prayag2005@gmail.com)
* * GitHub username: @vprayag2005 
* * LinkedIn: [linkedin](https://www.linkedin.com/in/prayag-v-82075b298/) 
* * Time zone: IST (UTC+5:30)

## Me the Programmer 
I use Windows as my primary development platform. My preferred editor is VS Code because of its user-friendly interface, rich extension ecosystem, and ease of use. The integrated terminal, debugging tools, and Git support make it a great choice for development. 

I have 2 years of coding experience in Python and have developed multiple projects. One of my notable projects is Viswabot, a Telegram bot written in Python that generates portrait and landscape videos. It integrates several technologies, including the Gemini API for script generation, the Unsplash API for fetching images, gTTS for voice narration, and MoviePy for video creation. 

Currently, I am developing a weather website using Django, which provides real-time weather conditions, a 5-day and hourly forecast, weather radar, and news updates at global, national, and district levels. I plan to enhance it further by adding weather alerts and a prediction system based on historical data. 

In addition to Python, I have basic knowledge of Java and C, which I learned as part of my college curriculum. I am also proficient in HTML, CSS, and Bootstrap for web development. 

One of my favorite features in Python is multiple inheritance, which is absent in Java and C. Python efficiently manages it using Method Resolution Order (MRO) and C3 linearization, ensuring a well-defined and predictable hierarchy. This provides greater flexibility compared to languages that restrict inheritance to a single superclass, making Python a powerful choice for designing complex system

One of my favorite features in SymPy is its ability to compute exact eigenvalues and eigenvectors symbolically. Unlike numerical libraries like NumPy, which provide approximations, SymPy returns precise algebraic expressions. This makes it particularly powerful for applications in linear algebra, quantum mechanics, and differential equations, where exact solutions are essential. 

Here’s an example demonstrating how SymPy computes eigenvalues and eigenvectors symbolically: 
```
from sympy import Matrix 

A = Matrix([ 
    [4, -2, 1], 
    [1, 1, -1], 
    [3, -2, 0] 

]) 
eigen_vals = A.eigenvals() 
eigen_vecs = A.eigenvects() 
print("Eigenvalues:", eigen_vals) 
print("Eigenvectors:", eigen_vecs) 
```

I have been using Git as my primary version control system for almost a year. I have not used any other version control system. 

## About the Project 
This project aims to improve SymPy’s benchmarking infrastructure by:

* Migrating existing benchmarks to the sympy_benchmarks repository
* Adding new benchmarks for important functions
* Automating ASV benchmarking using GitHub Actions
* Enhancing PR feedback by detecting and warning about performance regressions
* Improving the benchmark output formatting for better readability and usability

These improvements will make it easier to track performance changes over time and help maintain SymPy’s efficiency and responsiveness as it grows.

I chose this project because performance and efficiency are essential for any symbolic computation library. Optimizing SymPy and building a reliable benchmarking system will make it faster, more scalable, and practical for real-world use—something I find both exciting and impactful.

This is a medium-sized (175-hour) GSoC project.

I have 2 years of coding experience, with Python as my primary language, and have made multiple contributions to SymPy, gaining hands-on experience with its codebase. While my previous works has not been primarily in benchmarking, I have been actively learning about performance optimization and tools like ASV. 

SymPy’s ASV benchmarking suite (benchmarks/) lacks automation and PR feedback. Currently, benchmarks must be run manually. Although there are no official blog posts on this, the ASV documentation provides guidelines for automation, which this project aims to implement. 

I plan to dedicate approximately 3 hours per day on weekdays (Monday–Friday), totaling around 15 hours per week. On weekends, I am flexible and can put in additional hours if needed, ensuring that I meet or exceed the expected 20 hours per week during GSoC. 

I do not require any summer holidays; however, I will need time off during my exam weeks. I will communicate my exam schedule in advance and adjust my workload accordingly to stay aligned with the project timeline. 

## Project Timeline 
Note: I have university exams until May 23, so my initial focus will be on research and discussions, with full engagement starting after my exams 

**May 8 – June 1: Community Bonding Period** 
* Study SymPy’s benchmarking framework (sympy_benchmarks). 
* Research ASV benchmarking automation. 
* Discuss project goals and missing benchmarks with mentors. 
* Set up the development environment and finalize the implementation plan. 

***

**June 2 – July 13: Benchmark Migration & Expansion**
* June 2 – June 8 : Move existing benchmarks from the SymPy repo to sympy_benchmarks.
* June 9 – June 16 : Identify missing benchmarks in key areas such as simplify, solve, and matrices.
* June 17 – June 23 : Add new ASV benchmarks for critical SymPy functionality.
* June 24 – July 1 : Review, clean up, and finalize all benchmarks.
* July 2 – July 13 : Prepare for CI integration and ensure benchmarks are stable and reproducible.

* Planned pull requests:
* * Migrate benchmarks to sympy_benchmarks
* * Add new benchmarks for uncovered functionality

* Deliverable:
* * Fully migrated and expanded benchmark suite in sympy_benchmarks.

***

**July 14 – July 18 : Midterm Evaluation** 
* July 14 – July 18 : Submit Midterm Evaluation and address mentor feedback if required.

* Deliverable  :Midterm evaluation submitted, benchmarks ready for automation phase.. 

***

**July 19 – August 11 : Automating Benchmarking & Bot Output** 
* July 19 – July 25  :Set up GitHub Actions to run ASV benchmarks automatically on PRs.
* July 26 – August 1  :Improve GitHub bot output formatting (Markdown, tables, indicators).
* August 2 – August 8 : Test the benchmarking workflow and polish output messages.
* August 9 – August 11 : Finalize CI setup and ensure reliable execution across PRs.

* Planned pull request:
* * Implement GitHub Actions workflow for ASV benchmarking
* * Improve benchmark comment output on PRs

* Deliverable:Automated benchmarking with clear GitHub bot output.
***

**August 12 – August 25: Regression Detection on PRs** 

* August 12 – August 18 : Implement performance regression detection using asv compare.
* August 19 – August 24 : Automatically post warnings on PRs when regressions are detected.

* Planned pull request:
* * Enable automatic regression detection in GitHub Actions

* Deliverable:Regression warnings integrated into PRs via GitHub Actions.

***

** September 1 : Final Improvements & Submission**
* August 25 – September 1 : Clean up code and documentation.Submit final evaluation and final report.

* Planned pull requests:
* * Final improvements and documentation for benchmarking system

* Deliverable:Complete, documented benchmarking system with automated reporting and regression checks.

***

## Patch Requirement 
I have contributed to SymPy by making small but meaningful improvements, including bug fixes, documentation updates, and handling edge cases in various functions. My contributions so far include:

* 9 merged pull requests 
* 1 open pull request 
* 1 closed pull request 
* 2 issues

### Merged Pull Requests

* [#27838](https://github.com/sympy/sympy/pull/27838) - Add Caching to Speed Up Harmonic Number Computation 
Replaced explicit summation in harmonic(n) with a memoized recurrence approach. Improves performance for large inputs by avoiding redundant calculations. 

* [#27719](https://github.com/sympy/sympy/pull/27719) - Fix Euler function evaluation for complex Floats 
Restored numerical evaluation in euler(n, x) for complex Float inputs, preventing incorrect symbolic results. 

* [#27713](https://github.com/sympy/sympy/pull/27713) - Raise TypeError in Derivative for undefined functions 
Ensured Derivative raises a TypeError at creation if an undefined function is used, improving error handling. 

* [#27668](https://github.com/sympy/sympy/pull/27668) - Fix recursion error when applying floor to Matrix objects 
Prevented infinite recursion by correctly handling floor operations on matrices. 

* [#27667](https://github.com/sympy/sympy/pull/27667) - Fix posify to preserve Matrix structure 
Fixed an issue where posify treated matrices as iterables, converting them into lists. Now, matrices retain their structure. 

* [#27635](https://github.com/sympy/sympy/pull/27635) - Fix type error in Quadratic Sieve function (qs) 
Corrected handling of even factors in the Quadratic Sieve, preventing NoneType errors when generating the factor base. 

* [#27581](https://github.com/sympy/sympy/pull/27581) - Fix Miller-Rabin test in primetest.py 
Ensured proper handling of even numbers in the Miller-Rabin primality test, preventing incorrect primality checks.

* [#27378](https://github.com/sympy/sympy/pull/27378) - Add test for symbolic integration in test_integrals.py 
Contributed test cases for symbolic integration, addressing Issue #27374. 

* [#27597](https://github.com/sympy/sympy/pull/27597) - Fix incorrect docstring examples in TransferFunction method 
Improved documentation by correcting and formatting examples in the TransferFunction method.

### Open Pull Request 
* [#27601](https://github.com/sympy/sympy/pull/27601) - Reset Visited List Color to Default 
Fixed visited link styling in the Furo theme by ensuring text color, underline color, and hover effect match the default link color, preventing unwanted purple styling

### Closed Pull Request 
* [#27653](https://github.com/sympy/sympy/pull/27653) - Fix discrete_log for n=1 to return 0 instead of ValueError 
Previously, discrete_log(1, 0, n) raised a ValueError. This fix ensures that when n=1, the function correctly returns 0. A test case was added to validate this behavior.

### Issues 
* [#27853](https://github.com/sympy/sympy/issues/27853) - Improve Performance and Handle Large Integer Conversion in harmonic(n) 
Proposed performance improvements for harmonic(n) 

* [#27616](https://github.com/sympy/sympy/issues/27616) - Quadratic Sieve (qs) crashes when _sqrt_mod_prime_power() returns None 
Reported an issue in the Quadratic Sieve function where _sqrt_mod_prime_power() returning None caused a crash.

While my contributions mainly involve small fixes and improvements, they have helped me understand SymPy’s codebase and development workflow. This experience will be valuable in implementing performance-related enhancements in my proposed GSoC project, "Benchmarking Infrastructure and Performance Improvements for SymPy." 

## References 
* Airspeed Velocity (ASV) Documentation – https://asv.readthedocs.io/en/stable/ 
* GitHub Actions Documentation – https://docs.github.com/en/actions 
* Benchmarks(YouTube) – https://www.youtube.com/watch?v=d65dCD3VH9Q 