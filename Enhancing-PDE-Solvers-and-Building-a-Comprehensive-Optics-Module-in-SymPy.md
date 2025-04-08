# Enhancing PDE Solvers and Building a Comprehensive Optics Module in SymPy

---

## **Personal Information**

**Name**: Junde Song  
**University**: University of Michigan, Ann Arbor (Expected Graduation: Dec 2025)  
**Major**: (Honors Mathematics & Interdisciplinary Physics)

**Contact**:  
- Email: songju@umich.edu  
- GitHub: [cczw123](https://github.com/cczw123)  

**Background**:  
My name is Junde Song, and I am currently a senior at the University of Michigan in the United States, pursuing a double major in Mathematics and Physics. I have several years of experience working with Python and have used it extensively for various projects, ranging from servers to machine learning. 


### **What platform do you use to code? What editor do you prefer and why?**

I primarily code on both **Linux** (Ubuntu) and **Windows**, depending on the project requirements. For system-level development, robotics, and simulations (e.g., with ROS2 or Docker), I prefer Linux due to its native support for development tools and terminal workflows. For machine learning, data analysis, and general scripting, I often use Windows with WSL (Windows Subsystem for Linux) for a smooth hybrid workflow.

My preferred editor is **Visual Studio Code (VS Code)** because of its balance between performance and extensibility. It offers excellent support for Python, C++, and Markdown, and I rely on features like:
- Integrated terminal
- Git version control
- Debugger and extension marketplace
- Remote development via SSH and containers

VS Code also makes it easy to switch between environments and maintain consistent workflows across platforms.


### **What is your experience programming? Tell us about something you have created.**

I’ve worked on a variety of research and development projects that required significant programming effort, ranging from scientific computing to system-level integration. At the University of Michigan, I served as a Research Assistant for the **URPS project (Jan–Apr 2024)**, where I used Python-based tools such as **GalSim** to generate simulated astronomical images from SDSS and DC2 datasets. I extended the **BLISS model** to predict galaxy redshifts from photometric data by integrating **variational inference** and **convolutional neural networks**, significantly improving prediction accuracy. Here is the link to one of my pull requests https://github.com/prob-ml/bliss/pull/968. 

Additionally, with the **Airplay team (Jan–Dec 2022, Aug 2023–Apr 2024)**, I rebuilt an interactive system’s infrastructure using **Unity and ROS2**, improving the reliability and performance of a mixed-reality environment. I developed a local network testing platform and a tabletop prototype to debug camera frame synchronization and resolve ROS2-Unity communication issues.

These projects reflect my ability to build both **data-driven machine learning systems** and **real-time, cross-platform environments** through rigorous engineering.

### **What is your experience with Python? What are your favorite features of Python that are lacking in most other common programming languages? What, in your opinion, is the most advanced Python language feature or standard library functionality that you have used?**

I use Python extensively in both research and academic projects. One of its standout strengths is its **intuitive and powerful syntax for mathematical and scientific computing**. Libraries like **NumPy**, **SymPy**, and **SciPy** make it incredibly easy to express complex ideas—particularly **matrix manipulation, symbolic differentiation, and numerical integration**—in a concise and readable way. Compared to lower-level languages like C++ or Java, Python allows much faster iteration and fewer lines of code for the same logic, especially when working with **linear algebra operations** or **solving systems of equations**.

A personal favorite is how **matrix manipulation in NumPy** closely mirrors mathematical notation. Broadcasting, slicing, and element-wise operations are easy to express and debug, and symbolic tools like SymPy allow seamless switching between numerical and symbolic computations—very helpful for my work with PDEs and optical models.

Among the most advanced Python features I’ve used are **context managers** (via `with` statements and custom `__enter__`/`__exit__` methods) for handling resource management, and **decorators** for extending function behavior in a modular way. I also work with **generators**, **coroutines**, and **JIT compilation** using **Numba** to accelerate simulations.

Overall, Python’s ecosystem and language features have enabled me to work productively across domains—from simulation and symbolic math to machine learning and real-time systems.

### **SymPy Contributions**  
1. **PDE Classification** ([PR #27889](https://github.com/sympy/sympy/pull/27889)):  
   - Added classification logic for second-order linear homogeneous PDEs.   
2. **Optics Module** ([PR #27911](https://github.com/sympy/sympy/pull/27911)):  
   - Introduced 3D direction vectors to `TWave` for wave superposition.   
3. **Mechanics Tutorial** ([PR #27830](https://github.com/sympy/sympy/pull/27830)):  
   - Created a tutorial for Lagrangian mechanics with SymPy’s `physics.mechanics`.  
4. **Output debug** ([PR #27851](https://github.com/sympy/sympy/pull/27851)):  
   - Added more instructions for './bin/test qualify' on Windows


## What is your favorite feature of SymPy? Demonstrate it here with a cool example.

One of my favorite features of **SymPy** is its ability to **symbolically solve calculus problems**, such as derivatives, integrals, limits, and series expansions. This symbolic math capability makes it a powerful tool for both learning and automating mathematical analysis.

###  Example: Taylor Series Expansion of sin(x)

Here's how you can use SymPy to compute the Taylor series of `sin(x)` around `x = 0` up to the 9th-degree term:

    from sympy import symbols, sin, series

    x = symbols('x')
    taylor_series = series(sin(x), x, 0, 10)
    print(taylor_series)

**Output:**

    x - x**3/6 + x**5/120 - x**7/5040 + x**9/362880 + O(x**10)

This output shows the power of symbolic computation. You can generate accurate series approximations without manually computing derivatives!



## Have you ever used git or another version control system?

Yes! I regularly use **Git** as my version control system of choice. 



## **Project Proposal: Enhancing PDE Solving & Optical Physics in SymPy**



### **Objective**

I want to contribute to SymPy by enhancing its symbolic capabilities for solving partial differential equations (PDEs) and modeling optical phenomena. My goal is to develop generalizable tools—such as separation of variables, eigenfunction expansions, and symbolic diffraction models—that can support both education and research. I also hope to deepen my understanding of mathematical physics by building tools others can use.
#### **Current Implementation**

- **PDE Module**:  
  Basic support exists for first-order linear homogeneous PDEs with two variables.

- **Optics Module**:  
  Initial components include:
  - Geometric ray tracing
  - Gaussian beam optics
  - 1D wave propagation
  - Medium definitions
  - Basic polarization handling
  - Reflection models

### **Key goals**

#### **1. PDE Solving Framework**
- Classical methods for solving PDEs: separation of variables, eigenfunction expansions.
- Support for heat and wave equations in 1D and higher dimensions.
- Analytical tools:
  - Fourier series (with convergence theorems)
  - Cylindrical and spherical Bessel functions
  - Legendre polynomials
- Laplace’s equation and harmonic function theory, including the maximum principle.
- Asymptotic evaluation methods:
  - Laplace’s method
  - Method of stationary phase
- Transform techniques:
  - Fourier and Laplace transforms
- Advanced applications (as time permits):
  - Method of characteristics

#### **2. Optics Module**
- Symbolic modeling of optical phenomena using wave theory of light in 3D.
- Geometrical optics:
  - More tests of ray tracing via Snell’s law
  - Vector-based reflection/refraction in higher dimensions
- Physical optics:
  - Interference and diffraction via Huygens-Fresnel principle
  - 3D wave propagation tools
- Test of polarization optics using Jones calculus.
- Foundations for future extensions:
  - Fourier optics (e.g., Fraunhofer diffraction)
  - Coherence theory



### **What excites you about this project? Why did you choose it?**

What excites me most about this project is the intersection of symbolic mathematics, physics, and code design. I’m particularly drawn to the opportunity to work on PDE solvers and symbolic optics because these areas sit at the core of many physical models—from wave propagation to signal processing. I chose this project because it combines rigorous mathematics with the practical challenge of building open-source tools that will benefit the scientific and engineering community.


### **What qualifications do you have to implement your idea?**

I have a strong academic foundation in applied mathematics and physics, and I’ve taken relevant courses such as:

- **Partial Differential Equations**
- **Advanced Optics**

My academic history and my coding experience makes me a perfect candidate for this task.
### **Implementation Timeline**

#### **Phase 1: Core Foundations (Weeks 1–4)**

| **Week** | **Focus Area** | **Tasks** | **Deliverables** |
|----------|----------------|-----------|------------------|
| **1** | PDE | Implement separation of variables for 1D heat and wave equations | PR: `separate_vars` utilities |
| **2** | Optics | Expand and test ray tracing (Snell’s Law) in 2D/3D; begin vector-based reflection/refraction | PR: `ray_tracing` test suite |
| **3** | PDE | Add Fourier series expansions and convergence theorems; symbolic basis functions | PR: `fourier_series` module |
| **4** | Optics | Implement polarization with Jones calculus and symbolic workflows | PR: `polarization.jones` utilities |



#### **Phase 2: Intermediate Tools (Weeks 5–8)**

| **Week** | **Focus Area** | **Tasks** | **Deliverables** |
|----------|----------------|-----------|------------------|
| **5** | PDE | Implement Bessel functions for cylindrical problems; begin Legendre polynomial utilities | PR: `bessel`, `legendre` modules |
| **6** | Optics | Symbolic implementation of interference patterns and superposition | PR: `interference_patterns` class |
| **7** | PDE | Solve Laplace’s equation in 2D using harmonic functions; demonstrate maximum principle | PR: `laplace_solver`, tutorial |
| **8** | Optics | Implement Huygens-Fresnel diffraction for circular/slit apertures in 2D | PR: `diffraction_hf` utilities |



#### **Phase 3: Advanced Methods (Weeks 9–12)**

| **Week** | **Focus Area** | **Tasks** | **Deliverables** |
|----------|----------------|-----------|------------------|
| **9** | PDE | Asymptotic evaluation: Laplace’s method and stationary phase | PR: `asymptotic_methods` module |
| **10** | Optics | Symbolic 3D wave propagation model using scalar wave equation | PR: `wave_3d` implementation |
| **11** | PDE | Fourier and Laplace transforms applied to PDEs; start method of characteristics | PR: `transform_methods`, draft `char_method` |
| **12** | Optics + Docs | Finalize documentation and tutorials (e.g., symbolic diffraction, polarization). Code review | PR: `optics.rst`, notebooks |


### **How much time do you plan to invest in the project before, during, and after the Summer of Code?**

I plan to invest approximately **350 hours during the official GSoC coding period**, which translates to around **30 hours per week over 12 weeks**. This will allow me to stay ahead of schedule while maintaining high code quality and responsiveness to feedback.

- **Before GSoC**: I will prepare by studying SymPy’s codebase, engaging in community discussions, and refining the design of my proposed modules. Estimated time: **10–15 hours**.

- **During GSoC**: My primary focus, with a planned **350 hours of development**, dedicated to implementing and testing the PDE and optics modules.

- **After GSoC**: I intend to stay involved with SymPy, maintaining the modules, contributing documentation, and mentoring other contributors. Estimated time: **20–30 hours**.

I do not have any planned vacations during the summer and will be fully available throughout the program.

