# Improving manualintegrate with Special Function Rules and Complex Valued Expressions

## Table of Contents

1. [[Me the Person](https://github.com/sympy/sympy/wiki/_new#me-the-person)](#me-the-person)
2. [[Me the Programmer](https://github.com/sympy/sympy/wiki/_new#me-the-programmer)](#me-the-programmer)
3. [[Me and my Project](https://github.com/sympy/sympy/wiki/_new#me-and-my-project)](#me-and-my-project)
    - [[Project Goals](https://github.com/sympy/sympy/wiki/_new#project-goals)](#project-goals)
    - [[Technical Details](https://github.com/sympy/sympy/wiki/_new#technical-details)](#technical-details)
    - [[Potential Challenges](https://github.com/sympy/sympy/wiki/_new#potential-challenges)](#potential-challenges)
    - [[Motivation](https://github.com/sympy/sympy/wiki/_new#motivation)](#motivation)
    - [[Qualifications](https://github.com/sympy/sympy/wiki/_new#qualifications)](#qualifications)
    - [[Prior Work](https://github.com/sympy/sympy/wiki/_new#prior-work)](#prior-work)
    - [[Time Commitment](https://github.com/sympy/sympy/wiki/_new#time-commitment)](#time-commitment)
    - [[Milestones Timeline](https://github.com/sympy/sympy/wiki/_new#milestones-timeline)](#milestones-timeline)

---

## Me the Person

- **Name:** SalahDin Ahmed Salh Rezk  
- **Email:** [[s-salahdin.rezk@zewailcity.edu.eg](mailto:s-salahdin.rezk@zewailcity.edu.eg)](mailto:s-salahdin.rezk@zewailcity.edu.eg), [[salah2112004@gmail.com](mailto:salah2112004@gmail.com)](mailto:salah2112004@gmail.com)  
- **GitHub:** [[salastro](https://github.com/salastro)](https://github.com/salastro)  
- **Lichess:** [[@Salah_El-Din](https://lichess.org/@/Salah_El-Din)](https://lichess.org/@/Salah_El-Din)  
- **Location:** Egypt, Cairo  
- **Timezone:** UTC+2  
- **University:** Zewail City of Science and Technology  
- **Degree:** Bachelor of Engineering in Communication and Information  
- **Graduation Year:** 2027  
- **Programming Languages:** Python, Lua, Typescript, C/C++, C#, MATLAB, Bash  
- **Overview:**  
  I am a passionate and driven engineering student with a huge interest in mathematical computing and algorithm development. My expertise lies in numerical analysis and computational physics, and I have applied these concepts in various personal projects. I also have experience with operating systems and low-level programming. My main focus is scientific computing and algorithm optimization.

## Me the Programmer

- **Development Environment:**  
  I primarily use Void Linux for development. My preferred editor is Neovim, customized extensively with Lua. I use the terminal with `tmux`, and for Python development, I sometimes use VS Code or Jupyter Notebook. I manage projects with Git and GitHub.

- **Programming Experience:**  
  I have experience with Python and C/C++, particularly in OS programming and algorithm development. I created [[LEV Linux](https://lev-linux.github.io/)](https://lev-linux.github.io/), implemented scheduling algorithms in [[PSX](http://github.com/salastro/psx)](http://github.com/salastro/psx), and contributed to Neovim plugins. I worked as a Full Stack Developer at [[StatCom](https://eg.linkedin.com/company/statcomp)](https://eg.linkedin.com/company/statcomp) and as a Programming Instructor at [[iSchool](https://www.ischooltech.com/)](https://www.ischooltech.com/).

- **Python Experience:**  
  I have used Python for scientific computing, data analysis (NumPy, SciPy, Pandas, Matplotlib), and symbolic computation (SymPy). My projects include:
  - [[statviz.py](https://github.com/salastro/statviz.py)](https://github.com/salastro/statviz.py) (Statistics visualizer)
  - [[wavepde](https://github.com/salastro/wavepde)](https://github.com/salastro/wavepde) (Wave equation solver)
  - [[peu228](https://github.com/salastro/peu228)](https://github.com/salastro/peu228) (Electromagnetic field plotter)
  - [[reflectoray](https://github.com/salastro/ReflectoRay)](https://github.com/salastro/ReflectoRay) (Ray reflection simulation)
  - [[etd_la](https://github.com/salastro/ETD-LA)](https://github.com/salastro/ETD-LA) (Equilibrium temperature distributions solver)

- **SymPy Experience:**  
  My notable SymPy project is [[Math Expert](https://github.com/salastro/math-expert)](https://github.com/salastro/math-expert), a PyQt GUI application for symbolic computation and LaTeX document generation. I frequently use SymPy in my research and university studies.

## Me and my Project

### Project Goals

This project aims to enhance SymPy's `manualintegrate` module by adding rules for special functions, including:

- **Error functions** (`erf(x)`, `erfc(x)`) combined with polynomials, exponentials, logarithms, and trigonometric functions.
- **Bessel functions** (`Jα(x)`, `Yα(x)`, `Iα(x)`, `Kα(x)`) with elementary functions.
- **Integral functions** (`Ei(x)`, `Si(x)`, `Ci(x)`) with elementary functions.
- **Fresnel functions** (`FresnelS(x)`, `FresnelC(x)`) with elementary functions.
- Improvements to **integration by parts** and **u-substitution**.
- Additional **complex rewriting rules** to aid in symbolic integration.

### Technical Details

- **Language:** Python  
- **Core Libraries:** `sympy.integrals.manualintegrate`, `sympy.functions`  
- **Key Concepts:** Rule-based integration, pattern matching, symbolic computation, special functions, complex number identities, unit testing.  
- **Methodology:** Use integral tables and mathematical handbooks (e.g., NIST DLMF) to identify rules, implement them in `manualintegrate`, and ensure correctness with unit tests.  
- **Testing:** Extensive unit tests using `pytest`.  
- **Version Control:** Git and GitHub for code management.

### Potential Challenges

- Ensuring the correctness of integration rules for special functions.
- Balancing performance with the number of new rules.

### Motivation

I have always wanted to implement a symbolic system to solve mathematical problems. My experience with SymPy and recent studies in special functions and complex analysis make this project particularly appealing. Enhancing SymPy’s integration capabilities will benefit the broader scientific computing community.

### Qualifications

- **Mathematical Background:** Single and Multivariable Calculus, Linear Algebra, ODEs, PDEs, Complex Analysis, Special Functions.
- **Computational Expertise:** Experience with symbolic and numerical solvers (SymPy, MATLAB, Mathematica).
- **Algorithm Development:** Background in Data Structures, Algorithms, and Operating Systems.

### Prior Work

- **RUBI:** Previous GSoC projects attempted to integrate the RUBI rule-based integration system but faced performance issues.
- **MatchPy:** Used for pattern matching in symbolic integration; improving `manualintegrate` is a lightweight alternative to full RUBI integration.

### Time Commitment

- **Coding period:** 21+ hours per week (up to 42 hours if necessary).
- **Post-coding period:** 2-4 hours per week, up to 12 hours if needed.

### Milestones Timeline

#### **Phase I: Research and Implementation**

- **Week 1:** Study `manualintegrate` and `matchpy`, finalize initial integration rules.
- **Week 2:** Implement trigonometric and hyperbolic function integration rules.
- **Week 3:** Expand test suite, create a pull request.
- **Week 4:** Implement logarithmic-erf functions combinations integration rules.
- **Week 5:** Implement polynomial combinations.
- **Week 6:** Investigate and implement `Ei`, `Si`, `Ci` rules.
- **Week 7:** Refine existing rules, submit a pull request.
- **Week 8:** Implement Bessel-erf functions combinations integration rules.

#### **Phase II: Expanding Functionality**

- **Week 9:** Implement Bessel function integration rules.
- **Week 10:** Implement Fresnel function integration rules.

#### **Phase III: Optimization and Submission**

- **Week 11:** Optimize performance and test edge cases.
- **Week 12:** Finalize project, submit documentation and final pull request.

## References

1. SymPy Google Summer of Code Ideas Page. [https://github.com/sympy/sympy/wiki/GSoC-Ideas](https://github.com/sympy/sympy/wiki/GSoC-Ideas)  
2. NIST Digital Library of Mathematical Functions. [http://dlmf.nist.gov/](http://dlmf.nist.gov/)  
3. RUBI Rule-based Integrator. [https://rulebasedintegration.org/](https://rulebasedintegration.org/)  
4. MatchPy library for pattern matching on symbolic expressions. [https://github.com/HPAC/matchpy](https://github.com/HPAC/matchpy)  
5. A Table of Integrals of the Error Functions. [https://nvlpubs.nist.gov/nistpubs/jres/73b/jresv73bn1p1_a1b.pdf](https://nvlpubs.nist.gov/nistpubs/jres/73b/jresv73bn1p1_a1b.pdf)  

