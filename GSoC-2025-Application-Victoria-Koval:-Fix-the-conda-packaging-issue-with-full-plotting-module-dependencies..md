# Title
Fix the conda packaging issue with full plotting module dependencies.

# Me the person

**Full Name:**  Victoria Koval  
**University:**  Lviv National University  

**Short bio:**  
I am currently pursuing a master’s degree in applied mathematics at Lviv National University and working as a .NET developer. My main interests lie in mathematical software development and DevOps. I have contributed to Sympy (see [#27777](https://github.com/sympy/sympy/pull/27777)) and look forward to expanding my involvement in open-source projects. 

**Contact info:**  
**Email:** bictorikoval16@gmail.com  
**GitHub username:** [vicoolchik](https://github.com/vicoolchik)  
**Location/Timezone:** Kyiv (UTC+3)




# Me the programmer


## Platform

I primarily work on **WSL** (Windows Subsystem for Linux) on Windows. 

## Editor

Visual Studio / Visual Studio Code

## Programming experience

I am a passionate .NET developer with a strong focus on C#, having also studied Python and C++ during my university years. I have vast exprience in web development.

## SymPy


I encountered **SymPy** during a lecture in my uni, I am charmed by its convenience and its ability to handle symbolic computations. Over time, I found myself using it for simulations, modeling, and visualizations. This experience highlighted the importance of robust plotting tools within the library, and I’m now eager to help enhance SymPy’s visualization capabilities.

## Git

I’ve contributed code to GitHub and am fairly comfortable with basic Git usage, though I haven’t delved deeply into more complex branching strategies. On the other hand, I do have hands-on experience setting up CI/CD pipelines, which has helped me automate building, testing, and deployment tasks.
# Me and my project

## What I Want to Achieve?

I plan to debug and fix the packaging challenges for Sympy’s full plotting module—ensuring that all dependencies install seamlessly. Ultimately, this will streamline the build process, making the plotting functionality easy, automated, and transparent for everyone.

## What excites me about this project? Why did I choose it?


## My Qualifications

- **Applied Mathematics Background**: As a master’s student in applied mathematics, I bring a strong foundation in problem-solving and analytical thinking.
- **CI/CD and Dependency Management**: My work experience as a .NET developer has given me hands-on familiarity with CI/CD pipelines and complex installation processes.


## My Contributions to Sympy
[#27777](https://github.com/sympy/sympy/pull/27777)(Merged) DOC: Error rendering formula with function name.

## Has it been implemented before?

As far as I know no

## Work time


**10-15 hours** per week.

## **Project Points**

1. **Enhance and Streamline**  
   Improve the existing packaging scripts to ensure all plotting dependencies are installed effortlessly, minimizing setup complexity.

2. **Debug and Fix**  
   Identify and resolve the conda packaging issues that cause failures during installation, providing a robust and error-free process.

3. **Automate and Simplify**  
   Create a more transparent, automated workflow for building and installing the full plotting module, making it straightforward for any user to integrate advanced plotting features.


# Project Timeline
-----

### **Weeks 1–2: Community Bonding**
- **Engage with Mentors**: Discuss known dependency issues, gather community insights on build failures, and confirm the scope of required fixes.  
- **Set Up Environment**:  Review SymPy’s current conda packaging scripts for the plotting module, configure local and CI environments to replicate the installation failures and prepare for testing potential solutions.

### **Weeks 3–6: Diagnosing and Fixing Dependencies**
- **Revise Build Scripts**: Update existing conda recipe files, ensuring all required libraries (e.g., `sympy`, `numpy`, `matplotlib`, and additional plotting backends) resolve consistently.  
- **Early Tests and Validation**: Introduce preliminary tests to ensure that once installed, the module’s plotting functionality performs correctly.

### **Weeks 7–10: Polishing and Testing**
- **Refine Packaging**: Optimize or reorganize conda recipes for clarity and maintainability.  
- **Bug Fixes and Community Feedback**: Address any final packaging quirks or new issues raised by maintainers and users.

### **Weeks 11–12: Documentation and Final Refinements**
- **Installation Docs**: Write or update documentation explaining the streamlined conda installation, environment setup, and any known compatibility notes.  
- **Last Checks**: Conduct thorough reviews of final changes, ensuring code quality and compliance with SymPy’s contribution guidelines.  
- **Wrap-up and Potential Extensions**: Hand off a stable conda packaging workflow for the plotting module, and if time allows, explore ways to further automate dependency management or support additional backends.

