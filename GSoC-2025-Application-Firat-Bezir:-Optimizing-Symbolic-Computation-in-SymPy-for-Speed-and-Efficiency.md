
# Title


Optimizing Symbolic Computation in SymPy for Speed and Efficiency



# Me the person


* **Full Name:** 
  * Firat Bezir
* **University:** 
  * The Ohio State University - PhD Candidate in Structural Engineering and Machine Learning
* **Short bio:** 
  * I am a **structural engineer and computational researcher** with an M.Sc. in Structural Engineering and ongoing Ph.D. studies (currently on leave) focusing on **Structural Engineering and Machine Learning**. My work centers on **structural dynamics, seismology, and advanced modeling**, which frequently relies on **symbolic computation** in Python. Through extensive use of **SymPy** for deriving and simplifying complex mechanical models, I’ve encountered **performance bottlenecks** that motivate me to **enhance SymPy’s efficiency**—particularly by **integrating a faster backend**. I believe my **engineering background, computational modeling expertise, and Python development skills** make me a strong candidate for this project.


* **Contact info:**
  * **Email:** frt.bzr@gmail.com
  * **GitHub username:** [firatbezir](https://github.com/firatbezir)
  * **LinkedIn:** [Firat Bezir](https://www.linkedin.com/in/firatbezir/)
  * **Website:** [firatbezir.com](https://firatbezir.com)
  * **Location/Timezone:** Turkey (UTC+3)
 


# Me the programmer

## Coding Platform

I primarily use **Ubuntu 22.04 LTS **as my development environment, often complemented by **WSL (Windows Subsystem for Linux) on Windows**. This setup gives me flexibility in testing cross-platform code and leveraging Linux-based tools for containerization (Docker, Kubernetes) and cloud deployments.

## Editor Preference
* **VS Code:** My primary editor due to its rich ecosystem of extensions (for Python, Docker, etc.), integrated terminal, and Git integration.
* **PyCharm:** Mostly for Python projects requiring advanced debugging and refactoring tools.
* **Jupyter Notebook:** For interactive mathematical computations and rapid prototyping.
* **Terminal-based tools:** When working directly with servers or remote repositories.

## Programming Experience & Projects

I have extensive experience in full-stack development and DevOps engineering from my time at Bilge Adam Academy and open-source contributions ([Wordpress/openverse](https://github.com/WordPress/openverse), [Knative Eventing](https://github.com/knative/eventing)). In these roles, I utilized Python and C#  to build scalable web applications, set up CI/CD pipelines, and manage cloud infrastructure (AWS, Azure, Travis).

### Highlights of Created Projects
* Multi-Container Dockerized React App – Deployed on AWS Elastic Beanstalk with Redis and Postgres in separate containers, using TravisCI for CI/CD automation. This showcased my ability to orchestrate multiple services in production.
* BAExam Management Web App – A .NET MVC application (C#, Azure SQL) for academic exam management, with Git for version control and a strong emphasis on security and database optimization.
* Structural Simulation Tools – Developed Python scripts to automate finite element analysis and perform symbolic computations in structural engineering contexts (e.g., computing stiffness matrices, deriving equations of motion, etc.). This led me to explore SymPy for advanced symbolic manipulations.

### Experience with Python
I have 4+ years of hands-on Python experience in areas such as:
* **Scientific Computing & Data Analysis:** Used NumPy, SciPy, Pandas for numerical tasks, and Matplotlib/Plotly/Bokeh for visualization.
* **Symbolic Computation (SymPy)**: Leveraged SymPy to derive parametric equations in structural mechanics and to simplify large polynomial expressions arising from dynamic analyses, and earthquake energy input formulations.

### Favorite features Python Stands Out
* **Dynamic Typing and Readability:** Python's syntax makes it intuitive and easy to use compared to statically typed languages like C++ and Java.
* **Symbolic Computation (SymPy):** Unlike other languages, Python has native symbolic math capabilities that integrate well with numerical computation libraries.
* **Extensive Scientific Libraries:** The seamless integration of SymPy, NumPy, SciPy, Pytorch, and Matplotlib makes it an excellent tool for mathematical modeling and scientific simulations.
* **Interoperability:** Python can easily interface with C, C++, and Fortran for performance-critical applications.
* **List Comprehensions & Functional Programming:** Python’s ability to write clean and concise code using list comprehensions and functional programming (e.g., map, filter, lambda) is extremely useful.

### Most Advanced Python Language Feature
* I have used asynchronous I/O (_asyncio_) for network-bound tasks and combined it with multiprocessing for CPU-bound workloads, enabling efficient concurrency in data-intensive or real-time applications.


### Favorite Feature of SymPy (with a Cool Example)
One feature I deeply appreciate in SymPy is **symbolically solving differential equations**, which is particularly powerful in **structural dynamics**. For instance, consider a **single-degree-of-freedom (SDOF)** system governed by:

![image](https://github.com/user-attachments/assets/8718bec6-7556-4072-933e-cd9351c39823)

In a typical analysis scenario, I might want the **closed-form solution** for displacement x(t). SymPy lets me define this system in a symbolic form and directly obtain the general analytical solution, without resorting to purely numeric methods. It’s invaluable when comparing exact solutions against approximate finite element or numerical integration results.

I rely on this symbolic approach when exploring **free vibrations, damping effects, or forced responses** in seismology and earthquake engineering. Seeing SymPy handle the entire derivation—while letting me keep my engineering context clear—highlights exactly why its symbolic solving is my favorite feature: **it combines mathematical derivations and real-world structural applications** in a seamless way.

Here’s a brief example demonstrating symbolic ODE solving for a simple single-degree-of-freedom (SDOF) system, commonly used in structural dynamics:

![image](https://github.com/user-attachments/assets/5c05d628-60b9-4931-9362-95d8d56033fd)

### Version Control Experience
I regularly use Git and GitHub for source control and code collaboration. My workflow includes feature branching, pull requests, continuous integration, and code reviews. This has been crucial in my contributions to open-source projects like WordPress/Openverse, Knative Eventing, and SymPy itself.


# Me and my project

## What I Want to Achieve

I aim to significantly improve SymPy’s performance by optimizing core symbolic operations. Drawing on my research into the library’s known bottlenecks—particularly in **large expression manipulation**, **solving**, and **polynomial routines**—I plan to enhance **Python-level algorithms and selectively leverage faster backends (e.g., python-flint, SymEngine).** This will yield a smoother experience for users working with sizable or complex symbolic problems, without breaking SymPy’s existing interface.

## Why This Project Excites Me

I chose this project because performance is often the limiting factor for my own structural engineering applications, where symbolic methods can help derive advanced models but quickly become prohibitive for big systems. Improving SymPy’s speed means bridging advanced mathematics with real-world use cases in areas like dynamic simulations and computational mechanics. I love the idea that, by optimizing critical paths, researchers and engineers worldwide can efficiently tackle symbolic tasks that were previously too slow or unwieldy.

## My Qualifications

* **Structural Engineering & Computational Modeling:** I completed an M.Sc. focused on structural dynamics, PDE-based modeling, and seismology. I’ve studied classical PDE solution methods (e.g., separation of variables, finite element), advanced numerical techniques, and symbolic approaches to system derivation.
* **Python & SymPy Experience:** I have years of hands-on experience in Python for scientific computing, including symbolic algebra with SymPy. I’ve used it to derive/verify equations in continuum mechanics and run dynamic response simulations.
* **Background in Algorithm Optimization:** Through academic research, I’ve worked on performance tuning for large engineering analyses, which has given me experience diagnosing slowdowns and applying more efficient data structures.
* **Open Source Contributions:** I’ve contributed to different open source projects like SymEngine, Openvers, and Knatve. I’m comfortable with git, GitHub related operations, and open-source collaboration.

## Introduction and Motivation

SymPy is a pure-Python CAS (Computer Algebra System) known for its accessibility and extensibility. However, being written entirely in Python means it often lags behind compiled CAS systems in raw speed. For many routine tasks SymPy’s performance is “sufficient,” but when faced with very large expressions or big systems of equations, SymPy can become unacceptably slow. In practice, performance bottlenecks manifest once expressions grow on the order of 10^4–10^6 symbols ([SymPy: symbolic computing in Python](https://peerj.com/articles/cs-103/)). Users have frequently reported such issues: for example, solving a system of 17 linear equations in 17 unknowns took SymPy hours (and never completed), whereas MATLAB’s symbolic toolbox (using a compiled CAS) solved it in about 2 minutes​ ([Performance issues with solve in sympy](https://stackoverflow.com/questions/65293565/performance-issues-with-solve-in-sympy#:~:text=First%20time%20posting,has%20not%20produced%20a%20result)). This gap highlights the need for focused performance improvements in SymPy.

Improving SymPy’s performance has been an ongoing concern of the developer community. The official roadmap explicitly calls out performance as a priority, noting that pure Python code leads to slowdowns and suggesting several approaches: better profiling and benchmarking, using a fast core (like SymEngine), and implementing faster algorithms ([Sympy Org - Performance](https://www.sympy.org/en/roadmap.html#:~:text=Performance)). In recent years, developers have explored all these avenues. This proposal builds on those discussions and past efforts – including **a notable 2017 GSoC project** – to target SymPy’s major bottlenecks and deliver tangible speedups. 

Also, several SymPy contributors have addressed performance concerns, including a 2017 GSoC project that introduced **optional SymEngine usage for some modules**. More recently, developers created **DomainMatrix to optimize linear algebra routines**, and there have been repeated calls **to integrate FLINT or SymEngine for polynomial arithmetic.** Blog posts by Oscar Benjamin and discussions on the mailing list highlight these partial improvements and the persistent need for deeper integration. The PeerJ SymPy paper also confirms that a faster backend is strongly desired by the community.

**The goal is to make SymPy more efficient without sacrificing its ease of use or generality**, by optimizing Python-side code and leveraging optional high-performance backends where appropriate. The outcome will be a faster SymPy that remains 100% Python on the surface, giving users the responsiveness needed for larger problems.

## Major Performance Bottlenecks in SymPy

Through analysis of issues, mailing list discussions, and user feedback, I can identify several recurring performance pain points in SymPy:

* **Core Symbolic Manipulation Overhead:** The fundamental design of SymPy’s `Basic` expression tree, while flexible, incurs significant Python overhead for large expressions. Every number or operation is a Python object; constructing or traversing huge expression trees is slow compared to lower-level implementations​ [SymPy: symbolic computing in Python](https://peerj.com/articles/cs-103/). Many performance problems “stem from overuse of this expression system” in SymPy’s internals​ ([Oscar Benjamin Blog Post](https://oscarbenjamin.github.io/blog/czi/post1.html)). For instance, creating or simplifying an expression with tens of thousands of terms can be extremely slow due to Python method-call overhead and memory management​ [SymPy: symbolic computing in Python](https://peerj.com/articles/cs-103/). Many performance problems “stem from overuse of this expression system” in SymPy’s internals​ ([Oscar Benjamin Blog Post]. Oscar Benjamin notes that SymPy currently does a lot of work each time an expression is created, such as automatic evaluation and canonicalization, making it “impossible to control the performance” of higher algorithms because even basic operations are costly​. In practice, this means operations like expanding a large polynomial or summing many symbolic terms can be orders of magnitude slower than in C++ CAS engines.

* **Solvers (Equation Solving) Performance:** SymPy’s equation solvers, especially for linear systems, have historically been slow on moderately sized systems. Numerous reports highlight this. One user noted SymPy struggled to solve a 12×12 linear system (for spline interpolation) that needed to be solved dynamically​ [Pure python performance effect on sympy?](https://www.reddit.com/r/Python/comments/16tw6sp/pure_python_performance_effect_on_sympy/?rdt=53680#:~:text=%E2%80%A2). Another report showed SymPy’s solve taking over 2 hours for 17 linear equations until it was killed​. ([Performance issues with solve in sympy](https://stackoverflow.com/questions/65293565/performance-issues-with-solve-in-sympy#:~:text=First%20time%20posting,has%20not%20produced%20a%20result)). The core issue was that the solver performed symbolic Gaussian elimination in pure Python, and also spent a lot of time in algebraic simplification. In fact, **excess simplification** was a known performance bug: even with `simplify=False`, the solver internally called `simplify()` via polynomial routines​ ([#6611](https://github.com/sympy/sympy/issues/6611)). This meant the solver wasted time simplifying intermediate results, leading to drastic slowdowns. As one SymPy dev summarized, “_It seems to be stuck in simplify(), even when passing simplify=False_”  ([#6611](https://github.com/sympy/sympy/issues/6611)). Furthermore, the linear solver (`linsolve`) had no option to disable its internal simplification at all, making it inherently slower​ ([Poor sympy linsolve/ solve performance](https://stackoverflow.com/questions/37954278/poor-sympy-linsolve-solve-performance)). These inefficiencies made SymPy’s `solve` “much, much slower than Sage’s” in user benchmarks  ([#6611](https://github.com/sympy/sympy/issues/6611)). Although recent improvements (see below) have introduced a faster linear solve backend, solving equations (linear and nonlinear) remains one of the most cited bottlenecks.

* **Unnecessary Simplification and Evaluation:** Beyond the solvers, simplification routines themselves can be a performance trap. The general `simplify()` function tries many transformation heuristics and can be “unnecessarily slow” in complicated cases ([Sympy 1.13.3 Documentation-Simplification](https://docs.sympy.org/latest/index.html)). It aims for the “best” form but may attempt expansive algebraic rewrites that explode in cost. The documentation cautions that simplify() is entirely heuristic and may miss simpler forms after heavy computation. A concrete example was reported recently: simplifying an expression `e = 1000000000*log(10)/(1000000000*z - 1123456789*log(x))` led SymPy to attempt evaluating `10**1000000000` internally, effectively never finishing [Performance issue when solving expressions with log in them](https://github.com/sympy/sympy/issues/27528#top).  The operation had to be aborted because the algorithm did not recognize the futility of computing such a huge power. In general, simplify may try factorization, expansion, trig simplification, etc., which for large inputs can mean a combinatorial search. Thus, users often experience hangs or extreme slowness in simplify() for expressions of moderate complexity. Similar issues occur with integration or limit routines that do aggressive rewriting. SymPy’s default evaluation strategy (auto-evaluation of certain expressions) can also sometimes introduce overhead – Oscar Benjamin remarks that the symbolic subsystem’s tendency to evaluate everything makes it hard to predict performance​ [Towards a new SymPy: part 1 - Outline](https://oscarbenjamin.github.io/blog/czi/post1.html). All of this means that **performance may degrade unpredictably** for certain inputs, as the algorithms explore many algebraic pathways.

* **Polynomial Operations and Algorithms:** Polynomials form the backbone of many symbolic algorithms (solving, integration, factoring). SymPy’s polynomial module (`sympy.polys`) is powerful but, being pure Python, struggles with performance for large polynomials. An example is polynomial GCD computation – a key step in simplification and integration (e.g., the heuristic Risch integration algorithm). SymPy uses an implemented algorithm in Python, which for high-degree polynomials can be slow. In fact, SymPy developers identified polynomial GCD as an area that “should be more efficient” and noted that current routines were too slow, forcing some algorithms to fall back to general symbolic manipulation instead. This was ironically causing extra overhead (converting between polynomial and symbolic forms repeatedly​​ [Towards a new SymPy: part 2 - Polynomials](https://oscarbenjamin.github.io/blog/czi/post2.html#towards-a-new-sympy-part-2-polynomials). Another area is **matrix polynomial operations:** computing resultants or Groebner bases can involve manipulating large polynomials, and pure Python loops limit performance. Polynomial factorization over complex domains is also slower than in optimized libraries. In short, many polynomial algorithms in SymPy have optimal or near-optimal mathematical complexity, but their _constant factors_ are high due to Python’s speed. This limits SymPy’s ability to handle high-degree or multivariate polynomial problems in a reasonable time.

* **Large Matrix Operations (Symbolic Linear Algebra):** Operations on large matrices of symbolic entries (e.g., inversion, multiplication, eigenvalues) have been a known bottleneck. Older versions of SymPy performed matrix operations element-by-element with Python loops. Even with improvements, if matrices are dense with symbolic terms, computations like determinant or inverse can balloon in complexity and time. There have been cases where a matrix that is conceptually sparse or structured wasn’t recognized as such, and the general algorithm did far more work than necessary. In one GitHub issue, a system’s coefficient matrix was almost lower-triangular, but SymPy’s solve didn’t fully exploit that structure, resulting in slow elimination​ [Solve is very slow for linear equation system #14694](https://github.com/sympy/sympy/issues/14694#top). Recognizing special structure (triangular, banded, sparse) can yield huge speedups, but SymPy’s general routines historically did not handle this optimally. This is partly being addressed by new matrix types (see below), but it remains an area where performance can be improved.

* **Assumptions and Logical Inference:** The assumptions system (old vs new) isn’t usually cited as the top CPU hog, but it can contribute to slowness in subtle ways. The current hybrid assumptions can cause redundant checks and overhead in certain operations (every time an object is created, assumptions may be processed). Because assumptions propagate throughout expressions, some calculations may spend time deducing facts that aren’t needed. The SymPy roadmap notes the assumptions system is in disarray and impacts every part of the codebase​ [Sympy - Roadmap](https://www.sympy.org/en/roadmap.html), which implicitly includes some performance cost. However, compared to the points above, assumptions are more of a _maintenance problem_ than a glaring performance sink, so this proposal will focus less on them except as necessary for consistency.

* In summary, **SymPy often struggles when scaling up problem size**. Its pure-Python nature causes basic operations to be slower (in terms of clock cycles and memory access) than in lower-level CAS libraries​ [SymPy: symbolic computing in Python](https://peerj.com/articles/cs-103/). Users most frequently hit performance issues in equation solving, simplification, polynomial manipulations, and large-scale matrix computations. These areas will be the focus of optimization efforts.

## Past Discussions and Efforts on Optimization

SymPy’s developers and contributors are well aware of these performance issues and have made several efforts over the years to mitigate them. Understanding these past attempts is crucial to guide future improvements and avoid repeating work. Below is a review of notable performance-related initiatives:

* **Optional C++ Core via SymEngine (GSoC 2017):** A major direction has been to use SymEngine, a fast C++ symbolic manipulation library, as an alternative “engine” under SymPy’s hood. SymEngine was created by SymPy developers as a separate project aimed at being “the fastest symbolic manipulation library”​ [SymPy: symbolic computing in Python](https://peerj.com/articles/cs-103/) with a focus on efficient memory layout and algorithmic speed. In GSoC 2017, student Shikhar Jaiswal worked on SymEngine’s Python wrappers and SymPy-SymEngine integration. His goal was to allow SymPy users to seamlessly use SymEngine for core operations to speed up computations​. The project achieved significant progress: many SymPy core classes (Symbols, DenseMatrix, Relational, Logical, etc.) were mirrored in SymEngine and new wrapper classes were added so that with an environment flag SymPy could use SymEngine’s types behind the scenes. ​or example, by the end of GSoC 2017, SymPy’s Lie algebra module was completely ported to use SymEngine internally, yielding big speedups in that domain​. Jaiswal reports “using SymEngine can significantly increase speeds of various symbolic operations”, giving users the option to “switch over” to faster routines​ [ShikharJ: Speed is of the utmost importance for any CAS.](https://github.com/ShikharJ/GSoC-2017-Work-Report). Indeed, a benchmark in another project showed a 4× speed boost by using SymEngine for tensor calculus operations (even accounting for conversion overhead) ​[Use SymEngine to improve performance of symbolic tensor calculus #223](https://github.com/einsteinpy/einsteinpy/issues/223#top). SymEngine integration, however, was not completed for the entire SymPy library. It remained **optional and experimental** – as of SymPy 1.7+, one can enable SymEngine via **USE_SYMENGINE=1** environment variable, but only certain modules (like physics.mechanics and liealgebras) automatically take advantage of it​, and the SymPy documentation notes that SymEngine backend support is “still experimental” and some functions may not work correctly with it [SymPy 1.13.3 documentation - Dependencies](https://docs.sympy.org/latest/contributing/dependencies.html#). In summary, the 2017 effort laid the groundwork by wrapping many SymPy features in SymEngine, proving that a C++ core _can accelerate_ SymPy, but full integration was left incomplete (SymEngine isn’t a drop-in replacement for all of SymPy’s types yet).

* **Concerns with SymEngine Integration:** It’s worth noting that not all maintainers felt SymEngine alone would solve SymPy’s design issues. A blog post by Oscar Benjamin (“Towards a new SymPy”) argued that simply switching to SymEngine’s core might not address deeper problems. He pointed out that SymEngine is “not sufficiently similar” to SymPy’s Python core (so substituting it could break functionality) and at the same time “too much like SymPy’s core” (so it wouldn’t fix structural flaws like the overly eager evaluation system)​ [Towards a new SymPy: part 1 - Outline](https://oscarbenjamin.github.io/blog/czi/post1.html#towards-a-new-sympy-part-1-outline)]. In other words, SymEngine could make things faster, but it wouldn’t magically simplify SymPy’s API or algorithms. This perspective suggests that while SymEngine is a valuable tool (and indeed is officially planned as an optional fast core​ [Sympy - Roadmap - Performance](https://www.sympy.org/en/roadmap.html#:~:text=tooling%20to%20prevent%20performance%20regressions,see%20below), ​ [SymPy: symbolic computing in Python - Performance Section](https://peerj.com/articles/cs-103/), it should be used judiciously. The consensus in the community is to support SymEngine as an **_opt-in accelerator_** ([Ondřej Čertík](https://ondrejcertik.com/), SymPy’s founder, has been a strong proponent of this approach​ [SymPy: symbolic computing in Python - Performance Section](https://peerj.com/articles/cs-103/), but also to continue improving SymPy’s pure-python algorithms so that users without C++ dependencies still see benefits. This proposal will follow that balanced approach: incorporate SymEngine where it makes sense and is feasible within GSoC, while also optimizing Python-level code paths.

* **Matrix Module Rewrite and DomainMatrix (2017 & 2020):** Another targeted effort was the idea to rewrite the matrices module for better performance. In 2017, a GSoC proposal by Vedarth Sharma aimed to overhaul sympy.matrices to be “faster and more usable.” The motivation was that many matrix operations were too slow for large matrices, and could be optimized by using better algorithms or data structures. While that specific project did not fully materialize at the time, the need it highlighted was later addressed by core developers. In SymPy 1.7, a new internal matrix representation called DomainMatrix was introduced​. DomainMatrix uses the concept of domains (from the polys module) to store matrix entries in a more structured way. Essentially, it’s like giving matrices a dtype: e.g. a matrix over the field of rational numbers, `QQ`, or polynomials `ZZ[x]​`. This allows using efficient polynomial algorithms for matrix operations when applicable. SymPy’s `solve` and `linsolve` were updated to use DomainMatrix internally for solving linear systems​. The effect is that for many systems of linear equations, instead of working entry-by-entry with generic Expr objects, SymPy now operates in a dense polynomial or rational matrix, which is much faster. Oscar Benjamin demonstrated that a 17×17 system (from the example above) could be solved by converting it to a DomainMatrix over rationals and performing Gaussian elimination there – a process that was **still heavy** but far more feasible​. In fact, he computed the characteristic polynomial of that matrix in about 1 minute as a test​, something that would have been impractically slow before DomainMatrix. The DomainMatrix is currently undocumented for users and used behind the scenes, but it represents a major Python-side optimization: it immediately sped up `linsolve` and `solve_linear_system` for many cases by using better internal algorithms [Performance issues with solve in sympy](https://stackoverflow.com/questions/65293565/performance-issues-with-solve-in-sympy).  There is still room to grow with DomainMatrix – e.g. it now has support for polynomial domains and can even leverage the `FLINT` library (via python-flint) for faster integer and rational matrix ops [Towards a new SymPy: part 2 - Polynomials](https://oscarbenjamin.github.io/blog/czi/post2.html#towards-a-new-sympy-part-2-polynomials). However, not all SymPy algorithms use DomainMatrix yet (e.g. matrix inversion or eigenvalue routines might still use the old approach), and it doesn’t automatically handle matrices with transcendental function entries. Further expanding and refining this system is an opportunity for this project.

* **Benchmarking and Regression Detection:** Performance improvements need measurement. Recognizing this, SymPy developers set up a benchmarking suite and repository, **sympy/sympy_benchmarks**, which uses Airspeed Velocity (asv) to track performance of various operations over time [SymPy's Benchmark Suite](https://github.com/sympy/sympy_benchmarks?tab=readme-ov-file#sympys-benchmark-suite). There have been community discussions (e.g. Feb 2025 on the mailing list) about improving and adding to these benchmarks, and even integrating them into continuous integration to catch performance regressions automatically [Interested in Benchmarks and Performance for GSoC](https://groups.google.com/g/sympy/c/SaxYjPPscuw). In the past, some performance issues would creep in unnoticed; for example, a change that made a particular integration 10x slower might not be caught by unit tests. There was a call to be “more conscious of performance”: to stress-test SymPy regularly and add tests for performance-critical behaviors (ensuring something that used to finish quickly doesn’t suddenly hang)​ [Being more conscious of performance](https://groups.google.com/g/sympy/c/UV_2_2RXuTY/m/3klbLtO2CFMJ). The SymPy team has expressed interest in a GSoC project to bolster the benchmarking infrastructure (moving more benchmarks into the suite, setting up a GitHub Actions bot to report performance changes)​[Interested in Benchmarks and Performance for GSoC](https://groups.google.com/g/sympy/c/SaxYjPPscuw). This indicates that any optimizations done should be accompanied by benchmark tests to verify their impact. It’s also an area where a GSoC student can contribute by writing new benchmarks for previously unmeasured functionality (e.g. measure simplify on a set of expressions, or solve on increasing system sizes).


* **Use of Optional Dependencies (gmpy2, mpmath, etc.):** Aside from SymEngine, SymPy has leveraged other optimized libraries when available. A prime example is gmpy2, a C library for big integers. SymPy automatically uses gmpy2 for its `Integer` and rational arithmetic if gmpy2 is installed, which makes operations on large numbers **much faster** [SymPy 1.13.3 documentation - Dependencies](https://docs.sympy.org/latest/contributing/dependencies.html#). This doesn’t change SymPy’s API but significantly improves performance for number-theoretic computations, polynomial coefficients, etc. Another example is mpmath (for high-precision arithmetic) which is a dependency but written in Python – though `mpmath` itself can use `gmpy` under the hood for speed. SymPy’s polynomial module can also use external libraries: there has been recent work to interface with FLINT (Fast Library for Number Theory) via `python-flint`. Oscar Benjamin’s blog notes that by using python-flint, SymPy’s polynomial operations can achieve “state of the art speeds” for things like polynomial GCD and factoring. In fact, as of now SymPy can offload certain integer and rational polynomial computations to FLINT if available. This is a very promising avenue – it retains SymPy’s pure Python interface but uses a highly optimized C library for heavy lifting. So far only a few parts of SymPy take advantage of this (dense polynomial matrices over ZZ/QQ, some number-theory routines)​ [Towards a new SymPy: part 2 - Polynomials](https://oscarbenjamin.github.io/blog/czi/post2.html#towards-a-new-sympy-part-2-polynomials). Extending this usage (e.g. using FLINT for multivariate polynomials or polynomial GCDs) is a logical next step from past efforts.

* **Algorithmic Improvements:** Over the years, various specific algorithms in SymPy have been improved for better performance. For example, the integration module’s heuristic (`heurisch`) was optimized to avoid some exponential blow-ups, the logic simplification got faster algorithms, and code printing of large piecewise expressions was improved to avoid exponential time (an issue with printing `Min(x1,...,xN)` was fixed to scale linearly​ [Code generation very slow for Min with many arguments - #15424](https://github.com/sympy/sympy/issues/15424#top). These fixes often come from issue reports and contributions targeting one problem at a time. One outcome of previous GSoC projects (like the 2017 group theory project​ [SymPy Group Theory (GSoC 2017)](https://valglad.github.io/)
) is that new algorithms (Smith Normal Form, rewriting systems, etc.) were implemented with performance in mind, replacing naive approaches. Each such improvement chips away at SymPy’s slowness in certain areas. However, many fundamental routines still use generic methods. For instance, solvers before DomainMatrix used a naive Gaussian elimination even for banded matrices; integrate might attempt very hard algebraic approaches even when simpler heuristics could suffice. Thus, there is still low-hanging fruit for algorithmic enhancement. One discussed idea is to implement specialized solvers for banded linear systems (SymPy could detect a tridiagonal system and solve it in O(n) instead of O(n^3)). Another is to improve the assumptions handling so that functions don’t waste time considering case distinctions that are irrelevant (this ties into the assumptions refactor on the roadmap ​([Sympy Org - Performance](https://www.sympy.org/en/roadmap.html#:~:text=Performance)).

* In summary, past efforts have yielded **important tools and partial solutions**: an experimental fast core (SymEngine) with proven speed benefits, a new polynomial-based matrix system (DomainMatrix) for faster linear algebra, optional use of faster number theory libraries, and a growing benchmark suite to guide optimization. However, these are not yet fully realized across SymPy. SymEngine integration covers only parts of the library; DomainMatrix isn’t used everywhere and doesn’t handle all types of inputs yet; and some critical algorithms (polynomial GCD, etc.) still use slow pure Python implementations by default. This GSoC project will stand on the shoulders of those efforts – completing or extending them where possible – to resolve the _remaining performance issues._

## Proposed Optimizations and Project Plan

Building on the above research, this GSoC project will target feasible, high-impact optimizations in SymPy’s codebase. The emphasis is on improvements that can be achieved within one summer, which generally means leveraging existing libraries (SymEngine, FLINT) and enhancing current algorithms rather than rewriting the entire core. The project breaks down into the following components, each addressing one of the major bottleneck areas:

**1. Optimize Polynomial Algorithms with python-flint:** One of the quickest wins is to use the FLINT library for intensive polynomial tasks. SymPy now has an interface (`python_flint`) that provides fast integers, rationals, and polynomials (via FLINT’s FMPZ and FMPQ types, etc.). I propose to implement **SymPy’s polynomial GCD and factorization routines to use FLINT when available**. Specifically, when the coefficients are integers or rationals, we can hand off the computation to FLINT’s highly optimized algorithms. This will dramatically speed up operations like: partial fraction decomposition, heuristic integration (which computes gcd of polynomials in integrals), resultants and Groebner bases (which internally do polynomial gcd/elimination), and simplification of rational functions. According to Oscar Benjamin, “_it is now possible to use python-flint to bring state of the art speeds to_ SymPy’s polynomial operations”​ [Towards a new SymPy: part 2 - Polynomials](https://oscarbenjamin.github.io/blog/czi/post2.html#towards-a-new-sympy-part-2-polynomials). – this project will realize that possibility. The tasks involved include: writing a wrapper in sympy.polys.polytools to detect when inputs can be converted to a FLINT polynomial, performing the gcd/factor with FLINT, and converting the result back to a SymPy polynomial. We will need to carefully handle edge cases (FLINT might not support some coefficient domains yet, like algebraic numbers – those we skip back to old implementation). We will add benchmarks for polynomial gcd/factor before and after to measure improvement. Past measurements suggest we can expect orders-of-magnitude speedups for large polynomials (FLINT uses e.g. Zassenhaus and other sophisticated algorithms). This optimization is well-scoped for GSoC and will significantly improve SymPy’s performance in rational simplification and integration (areas that users often find slow 
[Solve is slow for a simple set of equations #6611](https://github.com/sympy/sympy/issues/6611)


**2. Extend DomainMatrix Usage in Solvers and Matrices:** The introduction of DomainMatrix was a great step, but there is more work to be done to fully exploit it. I plan to enhance SymPy’s solvers and matrix operations to take greater advantage of DomainMatrix. Concretely:

  * _Linear System Solver Improvements:_ Currently, if a system has any non-polynomial elements (like sin(theta) or floating decimals), SymPy’s solver doesn’t use DomainMatrix and falls back to slow general methods​. I will implement a preprocessing step for linear solves: attempt to convert transcendental parts to temporary symbols (as done manually in Oscar’s example [Performance issues with solve in sympy](https://stackoverflow.com/questions/65293565/performance-issues-with-solve-in-sympy)​) and floats to Rational if possible. This can be automated with nsimplify or rational approximation. The solver can then solve the system over `QQ` or a polynomial ring and substitute back the original expressions. This approach needs caution to ensure mathematical correctness (e.g., `sin(theta)` treated as a symbol assumes `theta` is generic). We will document that it works for formal solving. By doing this, more systems will benefit from the DomainMatrix speedups transparently. We’ll also add detection for special matrix structure: if the coefficient matrix is banded or sparse, we can call optimized routines (for example, implement a specialized tridiagonal solver). Even a simple check for triangularity to avoid unnecessary elimination would help (there are cases reported where the matrix was nearly triangular).

  * _Determinant and Inverse:_ Use DomainMatrix’s fraction-free LU or other methods to compute matrix determinants and inverses faster for large symbolic matrices. DomainMatrix has methods like `.det()` which can use Berkowitz or improved algorithms. We can route `Matrix.det()` to DomainMatrix when the matrix is over ZZ/QQ. Similarly, for `Matrix.inv()`, if the matrix is over QQ, we can perform the inversion via Gaussian elimination in DomainMatrix, obtaining an exact result much faster than doing it entrywise with adjugates. These enhancements will directly speed up high-level routines like `solve` (which sometimes computes a det or inverse), simplify (which might simplify matrix expressions), and eigen computations.

  * _Benchmark and Validate:_ We will compare the performance of solving representative systems (from issues like #14694 and the 17×17 system) before and after. The expectation is that formerly intractable cases (which required manual trickery) will become solvable within seconds or minutes. It’s important to ensure numerical stability for floats – since we’ll be converting floats to rationals, extremely large denominators could appear. If `nsimplify` conversion of floats is too costly, we’ll document that the DomainMatrix path may be skipped for very high precision floats. The trade-off is acceptable, as users dealing with floats could also use `nsolve` for a purely numeric solve.

**3. Reduce Overhead in `solve()` and `simplify()`:** As identified, one major issue was the **unnecessary simplification** inside solvers. I will audit the solver code paths (for both `solve` and `linsolve`) to ensure that when `simplify=False` is passed, _no internal call_ to `simplify` or `factor` is made unless absolutely necessary. This might involve patching the polynomial root finding functions to accept a flag or avoid calling `simplify()` on their own​. Given that this issue was noted back in 2012 [Solve is slow for a simple set of equations #6611](https://github.com/sympy/sympy/issues/6611), it’s possible it’s partially fixed, but I will verify on current SymPy and add regression tests. The goal is that `solve(simplify=False)` truly does minimal algebraic post-processing (just solves and returns results). Users have observed **100× speed improvements** by disabling solve’s simplification in some cases​ [Poor sympy linsolve/ solve performance](https://stackoverflow.com/questions/37954278/poor-sympy-linsolve-solve-performance) – we want to bake that improvement in by default (or at least make it easily accessible). For `linsolve`, I will add a keyword `simplify=False` (it currently doesn’t have one) and thread it through to the internal DomainMatrix solve. This is a straightforward change that will give users control and avoids them having to switch to `solve` just to disable simplification.

For **simplify()** itself, completely reworking it is beyond GSoC scope (it tries many tactics). But we can make targeted tweaks: for example, implement a global timeout or iteration limit for certain heuristic routines to avoid hanging on expressions like the `10**1000000000` case​ [Performance issue when solving expressions with log in them #27528](https://github.com/sympy/sympy/issues/27528#top). One idea is to integrate a “sanity check” in the power simplification: if an exponent is extremely large (with more digits than a threshold), skip trying to evaluate `a**b`. Similarly, we can short-circuit some recursive simplifications if the expression size grows beyond a limit. Another improvement is to enhance the `simplify_logic` within simplify – SymPy sometimes calls the logic simplifier which can be slow for many variables; we could detect when an expression is purely logical and perhaps avoid brute-force simplification if the expression is already simplified enough. These micro-optimizations will be guided by profiling typical problematic cases (I will use the sympy benchmarks and also create new benchmarks for `simplify(expr)` on known tough examples). The deliverable here will be a collection of small patches that ensure `simplify` **fails faster** or avoids extremely expensive sub-routines that don’t pay off. We will document these changes in the release notes so that power users know that certain simplifications won’t be attempted if deemed too costly (and perhaps provide a way to force them if needed).

**4. Broader SymEngine Integration (Optional Use):** In addition to the above Python-side changes, I will also work on e**xpanding SymPy’s ability to use SymEngine in more areas**, as this aligns with Certik’s vision and the roadmap​ [SymPy: symbolic computing in Python - Performance Section](https://peerj.com/articles/cs-103/). Given time constraints, the focus will be on strategic uses of SymEngine: e.g., **fast substitution and simplification**. One known bottleneck is substituting a numeric value into a very large symbolic expression (SymPy does this term by term in Python). SymEngine’s substitution is much faster in C++. I propose to add an option or internal pathway such that `expr.evalf()` or numerical substitution can use SymEngine to evaluate the expression. For instance, we could detect if SymEngine is available and the expression is convertible, then use SymEngine to compute the result and convert back. This would accelerate things like evaluating a long polynomial at a point (common in, say, polynomial fitting or numeric integration of symbolic models). Another area: SymEngine has its own `simplify` (and it’s generally less comprehensive but faster). We can offer an API like `sympy.simplify(expr, backend="symengine")` to let advanced users try the faster SymEngine simplification. This gives a speed boost in cases where SymEngine’s algorithm (which is more limited but in C++) might do 80% of the job much faster. The maintainers have kept SymEngine usage optional, so all such integration will be gated by availability checks and clearly documented as optional speed-ups. By the end of GSoC, I aim to have SymEngine seamlessly usable for a few key operations (substitution/evaluation, maybe expansion) when the user opts in. This will require writing wrapper functions and ensuring consistency of results. It’s essentially extending what the 2017 project did: back then, they wrapped core classes; now we’ll wrap a few core algorithms. This is feasible given SymEngine’s Python API is straightforward to call. As a concrete task, I will also update documentation (the SymPy docs on optional dependencies) to encourage users to install SymEngine and gmpy2 for performance, noting that certain functions will automatically be faster if they do so [SymPy 1.13.3 documentation - Dependencies](https://docs.sympy.org/latest/contributing/dependencies.html#). This both aligns with maintainers’ interest and helps users get the best experience.

**5. Benchmarking and Testing:** Throughout the project, I will create and utilize benchmarks to guide optimizations. For deliverables, I will contribute new benchmark cases to the **sympy_benchmarks** suite, focusing on the issues highlighted: e.g., time to solve a linear system of size n, time to expand and simplify a polynomial of degree n, etc. We will use asv to measure improvements from before/after my changes. I also plan to integrate a basic continuous benchmark run in the SymPy CI (perhaps using pytest-benchmark or similar lightweight approach) for critical routines, so regressions can be caught. In testing, I will add performance regression tests (with a reasonable threshold) for things like the simplify hang issue – for example, a test that `simplify(10**x / (10**x + 1))` returns quickly (within a second) for, say, `x=1000000` where previously it might hang. These aren’t strict correctness tests but serve to lock in the performance gains. As Aaron Meurer suggested on the list, “when you fix a performance issue, add a test for it” to ensure it never returns​ [Sympy 1.13.3 Documentation - Best Practices](). I will follow that principle. The goal is that by the end of GSoC, not only are things faster, but we have the infrastructure to keep them that way.

## Time Investment

I’m prepared to dedicate 40 hours per week over the GSoC period, with no major vacations planned. Before coding officially begins, I’ll continue reviewing performance-related PRs and issues, ensuring a seamless start. After GSoC, I intend to keep refining these optimizations to ensure they remain maintained and extended.

## 📅 Project Timeline (Tentative)

Below is a rough breakdown for a ~12-week coding period:

### **Weeks 1–2: Community Bonding, Profiling, Design Discussions** 
  * Deep dive into SymPy’s `solver`, `polys`, and `matrices` modules.
  * Set up `asv` benchmarking suite locally.
  * Profile existing benchmarks to identify performance bottlenecks.
  * Investigate feasibility of:
    * Timeout/iteration-limit mechanism for `simplify()` (e.g., via `signal` module or counter).
  * Plan integration points for SymEngine and FLINT optimizations.
  * Initiate design discussions with the community (e.g., fallback behavior, solver changes).
  * Identify key performance regression cases to target in later benchmarks.

### **Weeks 3–5: Polynomial and Solver Optimizations**
* **FLINT Integration:**
  * Implement FLINT-backed GCD and factorization in `sympy.polys`.
  * Handle domain detection and fallbacks (e.g., skip algebraic numbers).
  * Add benchmarks for rational simplification, partial fraction decomposition, integration.
* **DomainMatrix Enhancements:**
  * Improve `linsolve`: add preprocessing for floats and symbolic functions (e.g., `sin(θ)` → dummy symbols).
  * Add `simplify=False` option to `linsolve`, route internally to skip simplification.
* **Matrix Performance:**
  * Optimize `Matrix.det()` and `Matrix.inv() `using DomainMatrix for QQ/ZZ matrices.

* _(Optional if time permits):_ Begin prototyping tridiagonal/banded matrix detection logic.

### **Weeks 6–7: Simplify Optimizations and Solve Behavior Fixes**
* Audit `solve()` internals to ensure `simplify=False` disables all simplification.
  * Patch polynomial root finding and related logic.
  * Add regression tests for simplify-disabled behavior.
* Implement simplify heuristics:
  * Fast exit on very large exponents (e.g., skip evaluation for `10**1000000`).
  * Prevent runaway recursive simplification on large expressions.
* Benchmark simplify performance on known edge cases (e.g., logs, nested logic).
* Integrate lightweight continuous benchmarking (e.g., via `pytest-benchmark`).
* Add documentation for new flags and changed behaviors.

### **Week 8: Midterm Evaluation**
* Ensure completion of:
  * FLINT integration and polynomial speedups.
  * DomainMatrix enhancements to solvers.
  * Simplify optimization infrastructure.
* Collect community feedback:
  * Share test branch via mailing list or Gitter for real-world testing.
  * Adjust behavior based on feedback and edge cases.
* Finalize matrix-related optimizations started earlier (if incomplete).
  * Matrix determinant/inversion routing via DomainMatrix.
  * DomainMatrix preprocessing logic for linsolve/solve.
* Document user-facing changes (new flags, behavioral notes).
* Reassess task order or re-prioritize based on mentor input.

### **Weeks 9–10: SymEngine Integration and Optional Backends**
* Implement optional use of SymEngine for:
  * Fast substitution and expression evaluation (e.g., large Add/Mul evaluation).
  * `.evalf()` acceleration using SymEngine’s backend.
* Design and expose an API for alternative backends:
  * Add `backend="symengine"` option to `simplify()`, with fallback to core.
  * (Optional): Explore `expand(expr, backend="symengine")` if analysis shows value.
* Benchmark performance impact of SymEngine usage on large expressions.
* Add robust availability checks and fallback logic for optional dependencies.
* Finalize improvements to `Matrix.det()` and `Matrix.inv()` (if not completed earlier).
* Update SymPy documentation:
  * Explain optional backend usage and installation of `symengine`, `gmpy2`.
  * Clarify which functions benefit from optional acceleration.

### **Week 11: Testing, Benchmarking, and Final Polish**
* Ensure all new code paths have:
  * Comprehensive unit tests.
  * Performance regression tests (e.g., simplify completes within 1s for known cases).
* Add final benchmark entries to `sympy_benchmarks`, including:
  * Polynomial simplification and rational expressions.
  * Linear solve performance (preprocessed vs. unoptimized).
  * Simplify on large symbolic/logical expressions.
* Run complete performance comparison:
  * Document speedups, slowdowns, or regressions.
  * Identify remaining performance gaps (if any).
* Finalize:
  * Inline documentation and docstrings for all new functions and flags.
  * Release notes entries and end-user upgrade notes.
* Prepare slides and/or summary for final mentor review.

### **Week 12: Buffer, Final Report, and Merge Coordination**
* Fix outstanding bugs and polish rough edges.
* Address mentor feedback on open PRs to ensure they are merge-ready.
* Finalize and submit GSoC Final Report:
  * Summarize all optimizations, design decisions, and benchmarks.
  * Link all merged PRs and documentation changes.
* If time permits:
  * Complete or prototype tridiagonal/banded solver for DomainMatrix.
* Coordinate final reviews with maintainers to ensure:
  * All core features are either merged or queued with maintainer approval.
  * Documentation and tests meet project standards.

Throughout the project, I will keep in close contact with the SymPy community, posting updates on the mailing list weekly. This will ensure the work will stay aligned with maintainer expectations (e.g., any concerns about using external libraries or changing solver behavior can be addressed early). The structured timeline is flexible; some tasks might take less time (freeing up room for extra improvements), or some might reveal complexities (in which case I’ll re-prioritize with mentor guidance). By the end of GSoC, the aim is to have delivered a set of merged PRs that collectively make SymPy faster and more robust for large-scale computations.



## Conclusion and Expected Impact

This project directly targets SymPy’s most pressing performance issues as identified by users and developers over the years. By implementing these optimizations, we expect to achieve:

* **Significant speedups** in solving linear systems symbolically (potentially 5–10× faster for medium systems, and enabling some large systems to be solved at all) thanks to DomainMatrix and algorithm tweaks.
* **Faster simplification and integration** of rational expressions due to FLINT’s high-performance polynomial arithmetic (bringing certain operations from essentially impossible to instantaneous for high-degree input).
* **More predictable performance** by removing unintended slowdowns (no surprise `simplify()` calls inside solve, fewer cases where SymPy hangs trying an absurd simplification).
* **Optional use of SymEngine** where it makes a clear difference, giving users an easy path to speed up heavy computations further if they choose. For example, a user doing many substitutions or expansions can see a drastic improvement by installing SymEngine – with our integration, SymPy will seamlessly take advantage of it​ [SymPy: symbolic computing in Python](https://peerj.com/articles/cs-103/).
* **Benchmark suite improvements** ensuring these gains persist. The added benchmarks and tests will alert developers of regressions in the future, institutionalizing a performance-conscious culture (as was called for in mailing list discussions).

Crucially, these outcomes align with the interests of SymPy’s maintainers and long-term plans. The roadmap’s performance objectives – use a fast core, implement faster algorithms, avoid regressions​ [SymPy: symbolic computing in Python - Performance Section](https://peerj.com/articles/cs-103/) – are precisely what this proposal delivers. The project is well-scoped for GSoC: it builds on existing tools (thus reducing risk), addresses well-known issues (thus maximizing impact), and leaves room for extensions if time permits. By focusing on Python-side enhancements and selective backend integration, we ensure that the improvements benefit all users (pure Python remains supported and faster than before), while also enabling power users to push SymPy’s limits with optional accelerators.

From a maintainers’ perspective, the work is sustainable: we are not introducing heavy new dependencies (SymEngine and FLINT are already in the ecosystem and optional), and each optimization is a contained improvement to an existing module. Each piece will be reviewed and merged through the usual process, with documentation and tests, making it easy to maintain going forward. Moreover, mentors like Oscar Benjamin and Aaron Meurer have expressed interest in these kinds of improvements in various forums  [Interested in Benchmarks and Performance for GSoC](https://groups.google.com/g/sympy/c/SaxYjPPscuw), so the project is aligned with what they would like to see in SymPy. Ondřej Čertík’s support for SymEngine usage means the SymPy leadership is on board with that aspect as well.

Ultimately, this project will make SymPy more robust for large problems and more competitive with faster CAS systems, all while keeping its ease of use. A researcher or engineer using SymPy after these changes will find that they can solve equations or simplify expressions that previously would have taken too long or run out of memory. In effect, we are extending SymPy’s practical capabilities by removing performance roadblocks. This aligns perfectly with SymPy’s goal to be “a full-featured CAS”​ - because a feature isn’t truly “full” if it’s too slow to use. By the end of GSoC, we expect to deliver a SymPy that not only can do the math, but does it fast enough to keep up with its users’ needs.


# Patch Requirement and My Contributions

I understand that each GSoC applicant must submit at least one code-related patch to SymPy’s main repository, demonstrating both familiarity with the workflow and proficiency in Python. Below is a brief summary of my contributions so far:

* [PR #501](https://github.com/symengine/symengine.py/pull/501): README Update for Python Bindings
  * Description: Improved installation and verification instructions for the Python bindings of SymEngine, addressing a known issue with incomplete documentation steps.


# Sources (selected): 

SymPy documentation and roadmap [SYMPY.ORG](https://www.sympy.org/en/roadmap.html#:~:text=Performance) [DOCS.SYMPY.ORG](https://docs.sympy.org/latest/contributing/dependencies.html); SymPy PeerJ paper [PEERJ.COM](https://peerj.com/articles/cs-103/); SymPy developer blogs​ [OSCARBENJAMIN.GITHUB.IO](https://oscarbenjamin.github.io/blog/czi/post1.html), [OSCARBENJAMIN.GITHUB.IO](https://oscarbenjamin.github.io/blog/czi/post2.html); GitHub issues and Stack Overflow discussions highlighting performance problems and fixes [Solve is slow for a simple set of equations.](https://github.com/sympy/sympy/issues/6611#top), [Poor sympy linsolve/ solve performance](https://stackoverflow.com/questions/37954278/poor-sympy-linsolve-solve-performance); GSoC 2017 report on SymEngine integration [GSoC-2017-Work-Report](https://github.com/ShikharJ/GSoC-2017-Work-Report); Symbolics.jl comparison​ [Comparison of Julia's Symbolics.jl vs SymPy for Symbolic Computation](https://docs.sciml.ai/Symbolics/v2.0/comparison/#Comparison-of-Julia's-Symbolics.jl-vs-SymPy-for-Symbolic-Computation-1); and others as cited throughout. The improvements proposed are grounded in these references, ensuring that our approach is well-justified by prior analysis and experiences.





