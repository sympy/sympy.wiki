# Title
Implementing Typst Printer and Parser


# Me the person


* **Full Name:**  Zhenxu Zhu
* **University:**  Nanjing University
* **Short bio:**   
    I am in my final semester of undergraduate **physics** studies at Nanjing University, and I will begin a master's program in **AI For science** at the National University of Singapore this August. In recent years, my interests have shifted from **computational condensed matter physics** to **large models**, and today I find even greater joy in creation than in discovery. This is why I hope to contribute to open source projects.   

    **Last summer**, I attempted to add a **Typst printer** to **SymPy**, but unfortunately, I had to put it on hold due to academic commitments. This GSoC, I’m eager to **resume** this project and also develop a **parser** alongside it. If time allows, I would like to explore the potential integration of **LLMs** with SymPy as well, according to the issue [#26128](https://github.com/sympy/sympy/issues/26128).

* **Contact info:**   
    **Email:** xzdlj@outlook.com, underbgcd@gmail.com   
    **GitHub username:** [xzdlj](https://github.com/xzdlj)   
    **Location/Timezone:** Shanghai (UTC+8)   



# Me the programmer


## Platform

I primarily work on **WSL** (Windows Subsystem for Linux) on Windows, with occasional use of Arch Linux on my laptop.   

## Editor

**LunarVim** (distribution of Neovim) with extensive custom modifications mostly and **VS Code** for front-end development.

## Programming experience


My programming journey started in my freshman year with **C**, and over time, I explored more languages. Now, **Python** is my favorite, and I use it daily for AI development. Additionally, I prefer **Go (Golang)** for network-related programming. 

In my programming languages course, I built a **basic e-book management tool in C**, similar to Calibre—this was my first personal project. Later, in the computational physics course, I developed a **2D thermodynamics solver using NumPy** and experimented with CUDA acceleration. Currently, I am working on a new **RNA language model** as my undergraduate thesis, aiming for high-accuracy and high-generalization **RNA secondary structure prediction**.  

## SymPy


When I first encountered **SymPy** during a lecture, I was amazed by its ability to solve analytical solutions, which led me to dive into its documentation. Since then, I have frequently used **SymPy** to verify physics calculations.

## Git


I have submitted code to **GitHub** before, so I am familiar with the basic operations of Git, but not very experienced with more advanced or complex Git workflows.



# Me and my project

## What I Want to Achieve?


I aim to implement a **Typst printer** and **parser** to enhance the versatility of SymPy's input and output capabilities.

## What excites me about this project? Why did I choose it?


**Typst** is a modern typesetting language designed as an alternative to **LaTeX**. Free from legacy constraints, Typst offers a more user-friendly syntax and significantly faster compilation. I personally find Typst an excellent alternative to LaTeX in many scenarios and hope to see it adopted more widely. By adding Typst support to SymPy, I believe this project could both improve Typst’s ecosystem and bring more flexible output options to **downstream** SymPy projects.  

## My Qualifications


Last summer, I **have implemented** part of Typst printer for SymPy ([#26814](https://github.com/sympy/sympy/pull/26814)). Additionally, I am familiar with SymPy’s **LaTeX printer**, having contributed bug-fixing PRs related to LaTeX output([#26558](https://github.com/sympy/sympy/pull/26558) [#26656](https://github.com/sympy/sympy/pull/26656)). I also have over a year of experience with Typst and plan to use it for my thesis project.


## My Contributions to Sympy
[#26656](https://github.com/sympy/sympy/pull/26656)(Merged) Add column format arguments for latex output of `Array`.

[#26558](https://github.com/sympy/sympy/pull/26558)(Merged) Prevent extra \cdot in latex output for unevaluated Mul.

[#26654](https://github.com/sympy/sympy/pull/26654)(Merged) Modify the behavior of physics.wigner.wigner_3j to make it more intuitive.

[#26814](https://github.com/sympy/sympy/pull/26814)(WIP) **Typst printer**(Part of this project).


## Has it been implemented before?


Yes, but **incompletely**.   
The downstream project [typst-sympy-calculator](https://github.com/OrangeX4/typst-sympy-calculator) offers basic Typst support, but it’s incomplete and external to SymPy’s native printer module. This limits **customization** and increases **maintenance complexity**. My project will fully integrate Typst support into SymPy, ensuring seamless use and long-term sustainability.


## Work time


**25-35 hours** per week.

## **Project Points**  


- Follow LaTeX's implementation as closely as possible, reusing existing logic where applicable.  
- Implement features incrementally, starting with simple cases and gradually handling more complex expressions.  
- Develop corresponding tests alongside feature implementation to ensure correctness.  
- Write a script to extract printer test results and preview output for verification.



# Project Timeline
-----



### **Weeks 1–2: Community Bonding**  

* Familiarize myself with SymPy’s `printer` and `parser` framework.  
* Familiarize myself with parser backend **ANTLR**.  
* Study existing SymPy printers and parsers, particularly `LatexPrinter` and `LatexParser`.  
* Discuss some ambiguous cases.


### **Weeks 3–6: Typst Printer Implementation**  

* Implement basic operations.  
* Implement vector and matrix.  
* Implement Greek letters and special symbols.  
* Implement advanced options for printing settings.  
* Develop unit tests comparing Typst output with LaTeX output for correctness.


### **Weeks 7–10: Typst Parser Implementation**  

* Implement basic input expressions.  
* Implement parsing for vectors and matrices.  
* Implement function operations.   
* Develop unit tests.


### **Week 11-12: Buffer, Documentation and LLMs**  

* Ensure comprehensive test coverage for both the printer and parser.  
* Write detailed documentation.   
* Reserve time for iteration and refinement of any remaining issues.  
* If time allows, explore the potential integration of **LLMs** (Large Language Models) for further enhancements.

# Post GSoC

In the final two weeks of this GSoC or after its conclusion, I will continue working on integrating **LLMs** with Typst and LaTeX parsing. Given the abundance of existing LaTeX data, my focus will be on prioritizing **LaTeX** processing. Leveraging my experience with LLMs, my initial plan is to explore fine-tuning a small-scale **local** model specifically designed for parsing LaTeX code and to evaluate its feasibility.


# Reference

[Sympy Doc of printing](https://docs.sympy.org/latest/modules/printing.html)  

[Sympy Doc of parse](https://docs.sympy.org/latest/modules/parsing.html)

[#26128 LaTeX parsing based on LLM (Large language model)](https://github.com/sympy/sympy/issues/26128) 

[typst-sympy-calculator](https://github.com/OrangeX4/typst-sympy-calculator)