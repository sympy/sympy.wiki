# Extending Polycyclic Group Functionality

**GSoC 2026 Application · Medium Project (175 hours)**

---

## Table of Contents

- [About Me](#about-me)
  - [Me, the Person](#me-the-person)
  - [Me, the Programmer](#me-the-programmer)

- [Patch Requirement](#patch-requirement)

- [The Project](#the-project)
  - [Abstract](#abstract)
  - [Implementation Details](#implementation-details)

- [Proposed Timeline](#proposed-timeline)
- [Working Hours](#working-hours)
- [References](#references)

## About Me

### Me, the Person

| Heading           | Details                                   |
| ----------------- | ----------------------------------------- |
| **Name**          | Musab Kasbati                             |
| **University**    | [Habib University](https://habib.edu.pk/) |
| **Major**         | Computer Science                          |
| **Email**         | musab16000@gmail.com, musab.kas@gmail.com |
| **GitHub/Gitter** | [musabkas](https://github.com/musabkas/)  |
| **Timezone**      | UTC+5:00 (Asia/Karachi)                   |

Hello Sympy maintainers! My name is Musab Kasbati and I am a Pakistani Computer Science Undergraduate, with a Minor in Mathematics, currently in my 4th year at Habib University. I got into Computer Science for my love of Maths (which pushed me to qualify for the [International Mathematics Olympiad in 2021](https://www.imo-official.org/participant_r.aspx?id=31307) - though my performance wasn't particularly remarkable :/), and my love of puzzles (so I really love [competitive programming](https://codeforces.com/profile/Musab1Blaser), with my proudest achievement being my 128th rank in [Round 1 of the 2024 Meta Hacker Cup](https://www.facebook.com/codingcompetitions/hacker-cup/2024/round-1/scoreboard?start=127)). I also worked as a Distributed Algorithms research intern at [CISPA Helmholtz Center for Information Security](https://cispa.de/) under [Dr Sebastian Brandt](https://scbrandt.github.io/).

### Me, the Programmer

I have been programming for quite a while now, with my first interests being in game development around 8 years ago (yikes - I am pretty bad at this for the time I have had, but here is a [blog](https://musab1blaser.wordpress.com/) from those days). Nowadays, I mainly work with Python and C++ and prefer VS Code as my main editor due to how many extensions exist for it. I have started using Vim Keybindings so the nerdier amongst my friends accept me. I have also been dabbling in open-source recently, with my main exposure being Hacktoberfest where I managed to complete 6 PRs (mostly in the domain of [Robotics](https://github.com/AtsushiSakai/PythonRobotics/pull/1293) and [Probabilistic Graphical Models](https://github.com/pgmpy/pgmpy/pull/2389) - very grateful to the electives in my university) and received a [super-contributor badge](https://www.holopin.io/@musab1blaser#) and a t-shirt that is still stuck in shipping.

My general interest in programming has been towards the Algorithms side, though I've recently been diving into AI and Data Science. While AI does make me anxious about my role in a future where a computer is smarter than me, it is something I am learning to make peace with it. In the meanwhile, the maths of machine learning has been quite fun to study - and a good starter for philosophical discussions on what exactly is an idea and what are emotions.

My favorite project so far has been [Explorable Heap Selection](https://github.com/musabkas/Explorable-Heap-Selection) where a friend and I implemented an algorithm for an extremely abstracted search problem from an IPCO (International Conference on Integer Programming and Combinatorial Optimization) paper. Making sense of how the algorithm itself was working, and how the abstract problem actually applies to optimization through Integer Linear Programming (ILP), was quite a ride - especially considering that we did not study Linear Programming (let alone ILP) in our coursework. It is also the project which makes me excited to spend time here on the Sympy project (hopefully within, but potentially outside of GSOC).

My favorite Python feature definitely has to be list comprehension because it makes writing tiny scripts for minor tasks so easy and fun. Other than that, higher-order functions are fun to play around with - as such, decorators have been surprisingly useful. I am also fairly familiar with git, having used it for many course projects.

I am quite new to sympy. I really like how it handles pretty printing of equations. But I also like just how broad it is (I mean you guys have computational group theory!!!)

## Patch Requirement

1. **(Closed)** [PR #29121](https://github.com/sympy/sympy/pull/29121) Fixed failed dummy variable simplification in output of `trigsimplify` on expression with hyperbolics
2. **(Open)** [PR #29073](https://github.com/sympy/sympy/pull/29073) Fixed Nan on exponentiation of complex number substituted with 0

## The Project

### Abstract

Polycyclic groups provide a computational framework for studying solvable groups. While SymPy's `combinatorics` module already has a basic `PolycyclicGroup` class (from Divyanshu Thakur's GSoC 2019 project), there were some fundamental tools for algebraic analysis that were marked as potential future work. This project aims to bridge that gap by implementing:

1. **Canonical PCGS**: Providing a unique, standardized representation for subgroups, which is the cornerstone for efficient equivalence and membership testing.
2. **Polycyclic Orbit-Stabilizer**: A specialized algorithm that exploits the polycyclic series to compute orbits and stabilizers more efficiently than general-purpose permutation group methods.
3. **Hall Subgroups**: A critical tool for decomposing solvable groups into their prime-power components (generalizing Sylow subgroups).

By the end of this project, SymPy will have a much more robust implementation of polycyclic groups, allowing for efficient computation without being limited by permutation-based representations.

### Implementation Details

#### 1. Canonical Polycyclic Generating Sequences (PCGS)

A polycyclic group $G$ can have many different polycyclic generating sequences. When dealing with subgroups, it is often desirable to have a "canonical" PCGS that is uniquely determined by the subgroup and the parent group's PCGS.

- **Definition**: A PCGS $(u_1, \dots, u_m)$ for a subgroup $U \le G$ is called **canonical** relative to a PCGS $X = (x_1, \dots, x_n)$ of $G$ if the matrix of exponent vectors of $u_i$ with respect to $X$ is in a reduced row echelon form (RREF)-like state.
- **Handling Relative Orders**: Unlike standard RREF over a field, the reduction here is over the integers modulo the relative orders $r_i = |G_i/G_{i+1}|$. If $u$ has depth $i$ and leading exponent $a$, we ensure $a$ is the minimal positive exponent in $U \cap G_i \pmod{G_{i+1}}$. This $a$ must divide $r_i$. All other generators $u_j$ ($j \neq i$) will have their $i$-th exponent reduced modulo $a$ (ideally to 0), ensuring a strictly unique representation.
- **Utility**: Canonical PCGSs allow for efficient equality testing between subgroups ($U = V$ iff their canonical PCGSs are identical) and provide a basis for efficient constructive membership testing.
- **Plan**:
    - Enhance the `Collector.induced_pcgs` method (which currently produces a "triangular" set of generators) to perform a full reduction of the exponent vectors.
    - Implement a `canonical_pcgs` method in `PolycyclicGroup` and `Collector`.
    - Update subgroup comparison and membership testing to leverage the canonical form.

#### 2. Polycyclic Orbit-Stabilizer Algorithm

While SymPy has a robust Orbit-Stabilizer implementation for permutation groups (Schreier-Sims), it is less efficient for groups purely defined by polycyclic presentations, especially when the elements are not permutations (e.g., in FpGroups).

- **Algorithm**: The polycyclic orbit-stabilizer algorithm (Holt, Section 8.6) exploits the subnormal series $G = G_1 > G_2 > \dots > G_{n+1} = \{1\}$. It computes the orbit and stabilizer at each layer $G_{i+1}$ and lifts the results to $G_i$ using transversals of the cyclic factor groups $G_i/G_{i+1}$.
- **Plan**:
    - Implement a general `orbit_stabilizer` function in `pc_groups.py` that takes a point/element and an action function.
    - Support various actions: point-set action, conjugation (to find centralizers/normalizers), and action on cosets.
    - Integrate with the `Collector` class for efficient word reduction and normal form computation.

#### 3. Hall Subgroups

A $\pi$-Hall subgroup is a generalization of Sylow subgroups for solvable groups. For a set of primes $\pi$, a subgroup $H$ is a $\pi$-Hall subgroup if its order is a product of primes in $\pi$ and its index contains no factors from $\pi$.

- **Algorithm**: The existence of Hall subgroups is guaranteed in solvable groups. The algorithm involves:
    1. Refining the PCGS to a **prime-order PCGS** (where each $|G_i/G_{i+1}|$ is prime).
    2. Successively lifting a Hall subgroup through the prime-order series. If the factor group order $p \in \pi$, we extend the subgroup; otherwise, we find a conjugate stabilized by the layer generator.
- **Plan**:
    - Implement a method to refine a general PCGS into a prime-order PCGS.
    - Implement `hall_subgroup(primes)` for the `PolycyclicGroup` class.
    - Extend `PermutationGroup` and `FpGroup` to support Hall subgroup computation by utilizing their polycyclic image where applicable.

#### 4. Testing and Validation Strategy

To ensure numerical and algebraic correctness, I will follow a multi-tiered testing strategy:

1.  **Cross-Validation with GAP**: The primary source of truth will be the [GAP (Groups, Algorithms, Programming)](https://www.gap-system.org/) system. For any complex subgroup (Hall subgroups, stabilizers), I will verify that the SymPy output is comparable (isomorphic) to the GAP output.
2.  **Isomorphism Testing**: For smaller groups, I will validate the polycyclic results against SymPy's `PermutationGroup` implementations.
3.  **Property-Based Invariants**: I will implement tests that verify group-theoretic invariants, such as:
    - **Refinement Checks**: Verification that a "prime-order PCGS" actually has prime relative orders and represents the same group.
    - **$\pi$-Property**: For a $\pi$-Hall subgroup $H$, checking that every prime factor of $|H|$ is in $\pi$ and no prime factor of $[G:H]$ is in $\pi$.

## Proposed Timeline

### Community Bonding Period (May 1st - May 24th)

This period will be used to finalize the technical roadmap and demonstrate readiness through concrete deliverables:

- **Literature Review**: Re-verify the sub-algorithms in Holt's *Handbook* and the GAP `polycyclic` package documentation.
- **Baseline Gap Analysis**: To guide the initial development, I’ll implement a set of tests that currently fail due to SymPy’s limited support for polycyclic structures. Writing these tests will give me more confidence of the actual function signatures and the expected outputs. These tests will then serve as a roadmap for the first few weeks of work.

#### PCG to Canonical PCGS

**Week 1, 2 (May 25th - June 6th)**

- Implement RREF-like reduction for exponent vectors in `Collector`.
- Add `canonical_pcgs` and standardize induced PCGS logic.
- Implement efficient subgroup equality and membership tests.

#### Orbit Stabilizer Algorithm

**Week 3, 4 (June 8th - June 20th)**

- Implement the core Polycyclic Orbit-Stabilizer algorithm (lifting through layers).
- Add support for common actions (point-set, conjugation, cosets).
- Document and write comprehensive tests comparing with `PermutationGroup` results for solvable permutation groups.

#### Hall Subgroups

**Week 5, 6 (June 22nd - July 4th)**

- Implement prime-order refinement for `PolycyclicGroup`.
- Implement the Hall subgroup lifting algorithm.
- Add `hall_subgroup` method to `PolycyclicGroup`.

**Week 7, 8 (July 6th - July 18th)**

- Integration testing across different group representations.
- Benchmarking performance against generic permutation group algorithms.

**Week 9, 10 (July 20th - August 1st)**

- Final documentation polish (docstrings, examples).
- Bug fixes and PR refinements based on mentor feedback.
- Final report drafting.

**End of GSOC (August 3rd - August 24th)**

- Still available for discussion on PRs + Report submission

## Working Hours

- Pre-May 18: I will be available for online discussions, though I won't be able to commit more than 8 hours a week.
- May 18 - July 4th: 10am - 4pm UTC +5:00 from Mon-Sat with a 1 hour lunch break. (210 hours)
- July 6th - August 25th: 8pm - 11pm UTC +5:00 from Mon-Sat (126 hours - if needed, as project is intended to be completed before this point)

While I do have more than 175 hours available, I may need a week off in between for travel. And I expect to start a full-time job in July so I did not want to go for a large project and risk being unable to complete my proposed targets.

_Note_: I will be available for meetings with maintainers during my working hours, and additionally between 8pm - 11pm UTC +5:00. If such a time does not work for my mentor, then alternative timings can be discussed.

## References

- [1] Derek F.Holt, Bettina Fick, Eamonn A.O'Brian. Handbook of Computational Group Theory.
- [2] [GAP reference manual](https://www.gap-system.org/Doc/manuals.html)
- [3] [Richard E Borcherds - Group Theory Lectures](https://www.youtube.com/playlist?list=PL8yHsr3EFj51pjBvvCPipgAT3SYpIiIsJ)
- [4] [Sympy Group Theory Ideas](https://github.com/sympy/sympy/wiki/GSoC-Ideas#group-theory)
