Refactoring Fact Extraction and Optimizing the SAT Solver

1. You the Person

Your full name: Disha Arun Holmukhe

University / current enrollment: Mumbai University (Final-year IT Engineering student, graduating June 2026)

Bio: I am an Information Technology Engineering student with a 9.22 CGPA specializing in Machine Learning and Data science.I have taken various course work in Calculus, Linear Algebra and in progress for Probability. My core interest is in Machine learning, mathematical backend architecture and data pipelines.

Email: dishaholmukhe521@gmail.com

GitHub username: [Kiwi-520](https://github.com/Kiwi-520)

2. You the Programmer

Platform & Editor: I write code and develop using VS code on Windows. I prefer using Git Bash for my commands. The VS Code editor provides seamless integration with different python libraries as well as helps to track Git so I am comfortable with it.
Programming Experience: I have built projects across various tech stacks. My web development project includes `EventsHere` a dynamic platform to provide event organization across different departments of any institution without clashes. I have also worked on research regarding DPDPA software with respect to GDPR software. I have also created a RL project called `Agritwin` which provides irrigation insights to farmers based on the weather fetched through API.

Experience with Python: Python is my core language. I have worked with python for most of my projects and research as well. Even though I am at intermediate-level I have worked with Python on small Data Cleaning, Web Scraping, Model training and more projects. I am quite comfortable with Python and leverage the in-built libraries and functions to improve efficiency.

Favorite SymPy Feature: My favorite feature is the new SAT-based assumptions engine. The ability to translate mathematical properties into Boolean Satisfiability problems is something that makes me more curious and fascinated!

Version Control: I am proficient with Git and Github workflow. I have contributed to various open source projects recently as well. I have resolved conflicts and merged code as well.

3. You and Your Project

What do you want to achieve?

SymPy's new SAT-based assumptions engine is architecturally superior but it has some extraction blind spots and while handling complex nested queries it has few performance bottlenecks. While I was working on issue #25532, I came across two of these major bottlenecks that are (1) The incomplete handler registries and (2) The hidden spots in fact-extraction during complex nested queries. In current implementation the 'extract_predargs' uses the shallow 'key.arguments' search. Due to this when the engine comes across a nested query i.e. nested logic gates e.g. a variable inside a 'AND' or 'OR' clause; it fails to identify the inner variables hence skipping the sathandlers registry completely. This causes the false-positive evaluation or relying on expensive CNF conversions. I want to propose to refactor the engine's fact extraction logic i.e. 'get_all_relevant_facts' and expand the sathandlers registry to natively resolve these nested contradictions without needing to repeatedly rely on the computationally expensive 'satisfiable()' fallbacks. This project will eliminate existing false-positives between matrix and scalar predicates, improve the query execution latency and lower the dependence on the old assumptions engine.

What excites you about this project? Why did you choose it?

I have been exploring SymPy library recently and the SAT-based assumptions engine’s ability to translate mathematical properties into Boolean Satisfiability problems excites me the most. The backend architecture workflow from the ASt variable extraction and CNF conversions to the registry validation has been a fascinating research study process. 
It feels more like that the project chooses me rather than I choose this project. While research and debugging of [PR #29162](https://github.com/sympy/sympy/pull/29162), I adapted to the reverse-engineering approach. By testing different implementation approaches and taking active feedback from the maintainers I was able to identify the root cause. This led me to discover the shallow AST extraction loop and incomplete handler registers.
The SAT engine has a massive potential to make SymPy faster and more mathematically robust. As I have already spent a lot of time researching and studying the architecture and internal logic I am excited to give my all to contribute towards the betterment of SymPy.

What qualifications do you have to implement your idea?

My project has 3 main pillars. I am already building the foundation for them through my contributions recently. 
[PR #29555](https://github.com/sympy/sympy/pull/29555): As per the positive feedback from the maintainers on my initial approach on `acos` `PositivePredicate`, I implemented the missing boundary logic for the entire inverse trigonometric family. This helped me dive deep into the order.py file and learn more about conversion of strict mathematical boundaries into SAT-based facts which indirectly supports and creates the core foundation for project’s Pillar 2.
[PR #29557](https://github.com/sympy/sympy/pull/29557): I refracted the foundational Pow(exponential) handler for the solution. Following positive feedback and encouragement I replaced overlapping directional rules with clean, bidirectional `Equivalent` logic while explicitly protecting from harsh edge cases.  My proposal requires optimizing how the engine processes logic to avoid expensive CNF conversions and this PR allowed me to study the optimization 

How much time do you plan to invest?

I plan to commit a minimum of 15-20 hours per week during the GSoC coding period. As I graduate in June, I will have no conflicting university obligations or vacations planned, allowing me to dedicate my full focus to SymPy.


4. Proposed 12-week Timeline

Phase 1: Expanding the Handler registry (Week 1-3 | June)
Week 1: Investigate sathandlers.py to identify missing scalar/matrix/vectors/tensors logical contradictions.
Week 2: Implement and register the new logical facts for the mathematical boundaries.
Week 3: Develop tests to ensure the SAT solver natively catches these contradictions without manual intervention.

Phase 2: Improving Fact Extraction Logic (Week 4-6 | late June - July)
Week 4: Refactoring 'extract_predargs' and 'find_symbols' in 'satask.py'.
Week 5: Map and write recursive extraction logic to ensure nested variables are successfully extracted. (PR Checkpoint)
Week 6: Debug edge cases in the SAT extraction pipeline and ensure no existing test cases break.

Phase 3: Lazy Evaluation (Week 7-9 | July – August)
Week 7: Build a staging layer in the satask execution path to achieve native logic resolution first.
Week 8: Implement lazy-evaluation so computationally expensive CNF conversion is done only when necessary. (PR Checkpoint)
Week 9: Verify with performance benchmarks and tests proving the reduction in execution time.

Finalization and Buffer (Week 10-12 | August)
Week 10: Perform regression tests across the entire SymPy/assumptions module.
Week 11: Write technical documentation and docstrings for the newly implemented logic.
Week 12: Perform final code cleanup, squashing commits, and submitting final GSOC report.

5. Patch Requirement & Prior Contributions

My journey of contributing to SymPy has enabled me to deeply understand the codebase, from the core logic of assumptions to testing and documentation.

Under Active Review (Core Assumptions Engine)

[PR #29557](https://github.com/sympy/sympy/pull/29557) (Open): Bidirectional Sign Inference for Pow Handlers. 
I refactored the Pow assumptions handler to replace redundant rules with clean, bidirectional Equivalent logic while explicitly protecting against harsh edge cases. 

[PR #29555](https://github.com/sympy/sympy/pull/29555) (Open): Comprehensive Domain Logic for Inverse Trigonometric Functions. 
I implemented the missing ZeroPredicate boundary logic for the inverse trigonometric family (asin, atan, acos) within order.py following the maintainers positive feedback on my initial approach.

[PR #29162](https://github.com/sympy/sympy/pull/29162) (Open): Resolving Matrix/Scalar Logic Conflicts in SAT Engine. 
I expanded the sathandlers registry to natively catch contradictions between Matrix objects and scalar predicates. This research identified the AST extraction blind spots that form the foundation of this proposal.

Merged Contributions

[PR #29009](https://github.com/sympy/sympy/pull/29009) (Merged): Float Precision Preservation Pickling Tests.I identified the bug to be already solved and wrote comprehensive regression tests to ensure high-precision Float objects preserve their internal bit-precision across pickle round-trips.

[PR #28889](https://github.com/sympy/sympy/pull/28889) (Merged): Symbol Class Assumptions Documentation. 
I refactored Symbol class documentation to explicitly clarify how assumptions interact with the inference engine.

[PR #28761](https://github.com/sympy/sympy/pull/28761) (Merged): Dynamic Hyperexpand Documentation Links. 
I built dynamic extraction logic to parse special functions out of AST expressions to automatically generate Sphinx cross-reference links.