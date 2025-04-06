![SymPy Logo](https://github.com/user-attachments/assets/27afae32-f34f-4e13-afe7-90bc1f29465a)

# **<div style="text-align: center;">Implementation of Karr Algorithm for Symbolic Summation</div>**

<h3 style="text-align: center;">Harikrishna Srinivasan</h3>

**<h3 style="text-align: center;">Google Summer of Code 2025 Proposal</h3>**

<br></br>

# **<span style="color:rgb(72, 174, 20); text-align: left;">Table of Contents</span>**

## **1\. About Me**

1. ### **Personal Background**

2. ### **Academic Background**

3. ### **Programming Background**

4. ### **Tools I use**

5. ### **Motivation (Why Karr Algorithm?)**

## **2\. Contributions to SymPy**

1. ### **Pull Requests**  
2. ### **Created / Helped Issues**

## **3\. The Project**

1. ### **Overview of the Project / Module**  
2. ### **Phases**

## **4\. Post GSoC 2025**  
## **5\. References**

# **1\. About Me**

## **<span style="color: rgb(72, 174, 20);">Personal Background</span>**

**Name:** Harikrishna Srinivasan  
**Email:** [harikrishnasri3@gmail.com](mailto:abhishek.nitdelhi@gmail.com)  
**GitHub:** [Harikrishna-Srinivasan](https://github.com/Harikrishna-Srinivasan)  
**LinkedIn:** [harikrishna-srinivasan-48485b27b](https://www.linkedin.com/in/harikrishna-srinivasan-48485b27b/)  
**University:** SASTRA Deemed To Be University  
**Degree:** Computer Science Engineering  
**Timezone:** Indian Standard Time (UTC \+5:30)  
**Language:** English, Tamil

## **<span style="color: rgb(72, 174, 20);">Academic Background</span>**

I am Harikrishna Srinivasan, a second-year **B.Tech. Computer Science Engineering** student at Srinivasa Ramanujan Centre, **SASTRA Deemed University,** Kumbakonam, Thanjavur. Academically, I’ve maintained a strong record with a CGPA of 9.53.

My programming journey began four years ago in high school, where I studied Python as my first programming language. I am  proficient in **C, C++, Java, Python and JavaScript.**

Some of the relevant courses I have taken are : 

1. **Programming in C** (Also from Swayam \- [NPTEL](https://media.licdn.com/dms/document/media/v2/D562DAQHg9O8AFj71lg/profile-treasury-document-pdf-analyzed/profile-treasury-document-pdf-analyzed/0/1711771676254?e=1744848000&v=beta&t=aTVen8pe0djAqa3hrP_DqkbTpzLQKMdpQLW4zE9HNgM))  
2. [**CS50P**](https://certificates.cs50.io/6d2226c4-127c-4107-873d-15b3edbb7b43.pdf?size=letter)**: CS50’s Introduction to Programming with Python (Harvard University)**  
3. **OOP in C++**  
4. **Data Structures**  
5. Java Programming  
6. **Differential Equations**  
7. **Advanced Calculus: Laplace Transform, Fourier Series**  
8. **Linear Algebra, Vector Calculus and Complex Analysis**  
9. Database Management Systems (MySQL, Oracle) additionally from [CS50SQL](https://certificates.cs50.io/e360345a-317b-4511-b523-d67903cae985.pdf?size=letter), Swayam \- NPTEL  
10. **Design and Analysis of Algorithms**  
11. **Discrete Structures: Algebraic Structures, Relations and Graph Theory**  
12. Computer Organization and Architecture  
13. Computer Graphics with OpenGL

## **<span style="color: rgb(72, 174, 20);">Programming Background</span>**

Beyond my academic pursuits, I have a strong passion for **Mathematics** and **programming**. During my freetime, I enjoy solving mathematical problems and using computational techniques to explore abstract concepts. This mindset naturally extends to my interest in coding. I actively work with various programming languages and frameworks/libraries (such as **ReactJS, Flutter, Flask**), and am always eager to experiment with new tools and technologies. My fascination with symbolic computation aligns closely with the goals of SymPy, further boosting my enthusiasm.

As I entered my second year, I deepened my focus on **web development**, refining my problem-solving skills in the process. In addition to coding, I also find great joy in **teaching mathematics** to my peers, an experience that has honed my ability to communicate complex ideas clearly and effectively.

Currently, I am leading the development of a [**Flask based project**](https://github.com/SASTRA-Projects/SASTRA/) (in its beginning stage) for our university, an exciting opportunity to apply my skills in a real world setting and collaborate with others on meaningful work.

## **<span style="color: rgb(72, 174, 20);">Tools I use</span>**

I use **Windows** operating system with **Visual Studio Code** and **Jupyter Notebook** as the preferred IDEs. I prefer Python because of its extensive pre-defined functions and libraries, which makes problem solving easier.

I’ve been using **Git** and **GitHub** on the projects that I work on, through which I have become quite familiar with Git commands and GitHub workflow over time.

## **<span style="color: rgb(72, 174, 20);">Familiar Tools</span>**

* **Scientific Computing:** SymPy, NumPy, Pandas, Matplotlib  
* **Web Development Tools:** HTML, CSS, JavaScript, Flask, ReactJS  
* **Database Management System:** MySQL, SQLite, PostgreSQL, Oracle  
* **Version Control:** Git, GitHub

## **<span style="color: rgb(72, 174, 20);">Motivation</span>**

I began learning programming through Python in high school, driven by my interest in **Mathematics**. As I progressed, I decided to develop a Python module to consolidate everything I had learned up to that point. I started by implementing basic matrix operations such as addition, subtraction, multiplication, inversion, and solving the characteristic equation (eigenvalue equation).

Then, I expanded my work to include solving quartic equations (degree 4 polynomials). As my projects developed, I became increasingly interested in creating modules for tasks like finding derivatives, integration, and solving differential equations (but the project is unfortunately not in GitHub, and was dropped).

It was at this point that I encountered some interesting questions such as: "*How do we simplify any given expression? Are there algorithms for this, or is it all based on heuristics? How much simplification is adequate?*” These questions intrigued me very much (since I hadn’t yet discovered **SymPy**).

Soon after, I came across some YouTube tutorials on solving differential equations using Python, which led me to **SymPy**. I was immediately impressed by its capabilities in symbolic computation (such as the **expression trees**). This sparked a broader exploration of other popular computer algebra systems (CAS) like **Wolfram Mathematica** and **MATLAB**.

My first SymPy code looks something like this (in Jupyter Notebook),

![Jupyter Notebook](https://github.com/user-attachments/assets/485f79a2-08df-46d4-831d-1b48810cbf22)

Although SymPy may not have reached the maturity of these systems yet (in my opinion), I am confident that its rapid development, supported by Python, holds a great potential.

After learning about GSoC, I saw an opportunity to contribute meaningfully to SymPy, especially in implementing the Karr Algorithm, which has yet to be added.

### **<span style="color:rgb(110, 110, 110);">Why Karr Algorithm?</span>**

From the list of [GSoC ideas](https://github.com/sympy/sympy/wiki/GSoC-ideas), Karr Algorithm has not yet been implemented in SymPy. So I would like to be the first to work on it in **SymPy**, as I believe that Karr Algorithm holds a great potential in expanding the capabilities of symbolic computation in SymPy.

Unlike **Gosper’s Algorithm**, which is limited to Hypergeometric series, **Karr Algorithm** is more generalized and can handle a broader range of series. Implementing it would significantly enhance SymPy’s ability to manage complex summations and series, improving its versatility.

# **2\. Contributions to SymPy <span style="color: rgb(110, 110, 110);">(In Chronological Ordering)</span>**

## **<span style="color: rgb(72, 174, 20);">Pull Requests</span>**

* (**<u style="color: red;">Closed</u>**) [\#27825](https://github.com/sympy/sympy/pull/27825) Removed duplicate \`dif\` computation, added XFAIL tests  
* (**<u style="color: red;">Closed</u>**) [\#27775](https://github.com/sympy/sympy/pull/27775) Fix issues with \`simplify\` function  
* (**<u style="color: green">Open</u>**) [\#27827](https://github.com/sympy/sympy/pull/27827) Handle sum from \-∞ to k in eval\_sum\_residue (Reviewed)  
* (**<u style="color: purple">Merged</u>**) [\#27894](https://github.com/sympy/sympy/pull/27894) Handle Sums with lower \> upper limit, if ∞ is present

## **<span style="color: rgb(72, 174, 20);">Created / Helped Issues</span>**

* (**<u style="color: green">Open</u>**) [\#27754](https://github.com/sympy/sympy/issues/27754) \`Eq(y \- sqrt(x), y \+ sqrt(x))\` should simplify to \`Eq(x, 0)\`, but doesn't (Reviewed)  
* (**<u style="color: #666666">Not planned</u>**) [\#27852](https://github.com/sympy/sympy/issues/27852) \`diff(x,i)\` within summations is treated as 0 (Reviewed)  
* (**<u style="color: purple;">Closed</u>**) [\#27893](https://github.com/sympy/sympy/issues/27893) Sum: Gives unevaluated result for limits (k, \-oo) and (oo, k)  
* (**<u style="color: green">Open</u>**) [\#27901](https://github.com/sympy/sympy/issues/27901) rsolve raises AttributeError for some of the hypergeometric univariate functions  
* (**<u style="color: green">Open</u>**) [\#27902](https://github.com/sympy/sympy/issues/27902) rsolve: Gives 0 for higher order recurrences

# **3\. The Project**

The structure and content of the project along with the expected improvements are discussed in this section. **This project is intended to be a 350 hours long Project (nearly 25-30 hrs/week).**

## **<span style="color: rgb(72, 174, 20);">Overview of the Project</span>**

The **concrete** module has been from the beginning of SymPy’s journey. The Gosper’s summation algorithm implemented in the concrete module, as mentioned in GSoC ideas, has certain limitations when the summand is not hypergeometric. But **Karr summation** handles these in a generalized manner.

Apart from this, the functions to solve recurrence relations, such as the *rsolve* in **solvers**, do not handle univariate non-hypergeometric cases (as mentioned in [SymPy’s Documentation](https://docs.sympy.org/latest/modules/solvers/solvers.html#sympy.solvers.recurr.rsolve)).

I would like to extend this project to improve *rsolve* and other related functions by *Variation of Parameters technique* (for first-order linear recurrences), and also add a verification function to ensure the correctness of any hypergeometric summations using [Wilf-Zeilberger Pair](https://en.wikipedia.org/wiki/Wilf-Zeilberger_pair).

The following is a detailed and structured plan of the above (overview).

## **<span style="color: rgb(72, 174, 20);">Community Bonding Period</span>**

* During this period, I’ll prepare a blog website for weekly updates by Github Pages.  
* I will discuss the proposal and relevant points with mentors

## **<u style="color: rgb(72, 174, 20);">Phase 1: 4 Weeks (2 June \- 29 June)</u>**

* **Week 1-2**:  
  * Refine existing recurrence solving functions (e.g., *rsolve* and *rsolve\_hyper*) so that implementing Karr summation will be smooth and easy.  
  * Implement the *“*Not Implemented*”* and some of the *TODO*s in *rsolve*.

## **Current Limitations in *rsolve*:**  
Even for some of the univariate hypergeometric recurrences, *rsolve* raises *AttributeError*.

For example (from issue [\#27901](https://github.com/sympy/sympy/issues/27901)),  
![rsolve raises AttributeError](https://github.com/user-attachments/assets/ae822f8e-59c1-47c6-9e62-46eb87aa21d5)

But other CAS such as Wolfram Mathematica returns a result,

![Snippet from Wolfram Cloud](https://github.com/user-attachments/assets/3a6a963a-28f7-4825-aaf9-207a645dc04e)
 which means a closed form does exist, but *rsolve* does not handle it.  
This is just one of many cases that it does not return a closed form.  
Note that this is NOT multivariate since *n* inside the *binomial(n, k)* is merely a constant.

These kinds of recurrences must be solved in order to verify the summations for all the hypergeometric summands (Wilf-Zeilberger, proof certificate) later.

* **Week 3-4**:  
  * Complete remaining work on recurrence functions.  
  * Implement the foundations of Karr Summation, only for the **indefinite cases**.  
  * Handle cases when limits go to ∞, properly.  
  * Prepare the documentations and test cases.

## **Key idea:**

The indefinite summation can be found as follows:

Find antidifference g(n) such that:

$\displaystyle f(n) = g(n+1) - g(n) = g(n)$

Then, $\displaystyle g(n+1)$ is the indefinite summation.

We use the concepts of  \- extensions (discussed in Karr Algorithm) to find the telescoping term.

## **<u style="color: rgb(72, 174, 20);">Phase 2: 5 Weeks (30 June \- 2 August)</u>**

* **Week 5-7**:  
  * Generalize Karr Summation for **definite summation**.

If the telescoping term <i>g(n)</i> is obtained then,	$\displaystyle \sum_{k=a}^b f(k) = g(b + 1) - g(a)$

Once the upper and lower limits are known, it becomes merely a substitution.

The following is an implementation in SymPy for the basic idea iof telescoping (for Fibonacci Series Summation),

![Definite summation using telescoping](https://github.com/user-attachments/assets/422d0a08-48be-41ab-acc2-18e51c86c142)

* **Week 8-9**:
  * Implement the WZ pair for verification of the *hypergeometric* summations (a.k.a the *proof certificate*).  
  * Run rigorous testing and solve the issues that arise.

## **Wilf-Zeilberger Pair:**

We should find WZ-pair such that,

$\displaystyle F(n+1, k) - F(n, k) = G(n, k+1) - G(n, k)$
<i>...(i)</i>

Where $\displaystyle F(n, k) = f(n, k)s(n, k)$,
$\displaystyle f(n)$ is the summand, s(n) is the sum on the RHS, and we assume that $\displaystyle \lim_{m \to \infty} G(n, m) = 0$ <i>...(ii)</i>  
Here, sum is *with respect to* *‘n’* only, and $\displaystyle f(n, k)$ is *hypergeometric*.

Now we need to solve the recurrence for G(n, k) by *rsolve*.  
Since *equation (i)* is True, we need to find verify that $\displaystyle \sum_{k=0}^\infty F(0, k) = 1$ <i>...(iii)</i>  
If all *(i), (ii)* and *(iii)* are True, then the summation is correct.

## **<u style="color: rgb(72, 174, 20);">Phase 3: 3 Weeks (3 August \- 25 August)</u>**

* **Week 10-11**:  
  * Continue the pending work in **WZ-pair** or the test cases (if any).  
  * Work on issues raised in these modules (if critical).  
  * See if it lacks in performance, and improve the functions accordingly.

Currently, *rsolve* performs poorly for higher order **homogeneous** recurrence relations, which should also be improved. (Also see issue [\#27902](https://github.com/sympy/sympy/issues/27902))

* **Week 12**:  
  * *Compare with other CAS* and improve the implemented functions and the test cases.  
  * Finalize the documentations and the test cases for all the functions implemented.  
  * Resolve issues (if any remains).

This is the crucial and concluding step of the project. Here, we use some of the other **CAS** (Computer Algebra Systems) such as MATLAB, Wolfram Mathematica and Sage Math, which started a long time ago and are larger (have heavy dependencies) than SymPy.

Hence, this *comparison* will boost up SymPy’s ability to solve more variety of recurrences and find summations efficiently.

## **Week 13 (Finalization & Submission)**

* Get feedback from mentors.  
* Ensure that all the pull requests are merged.  
* Submit the final evaluations and documentations.

# **4\. Post GSoC**

After my participation in GSoC, I wish to be actively engaged in the SymPy community by resolving issues, reviewing and submitting pull requests, and providing guidance and support to other contributors interested in SymPy. Also, I would like to participate in GSoC 2026 with SymPy.

I would like to thank Oscar Benjamin ([@oscarbenjamin](https://github.com/oscarbenjamin)),  Aaron Meurer ([@asmeurer](https://github.com/asmeurer)), bbb23exposed ([@bbb23exposed](https://github.com/bbb23exposed)), Sibi ([@t-sibiraj](https://github.com/t-sibiraj)) and other members and contributors in the community for their continuous support, allowing me to contribute to SymPy and learn a lot in this process. I am grateful to receive help from them in times of need.

# **5\. References**

1. Kumar, Abhishek. *Adding z Transformation and Implementing Discrete Transfer Function and Discrete Plots of Transfer Function*. 2025\. *Google Docs*, [https://docs.google.com/document/d/1JJqSZr5AVxulMWfsvSQp5pkw\_JtudTZkoo\_\_\_1CWNzM/edit?usp=sharing](https://docs.google.com/document/d/1JJqSZr5AVxulMWfsvSQp5pkw_JtudTZkoo___1CWNzM/edit?usp=sharing). 
2. *Wolfram Cloud*. [https://www.wolframcloud.com](https://www.wolframcloud.com/). 
3. *SymPy Issues and Pull Requests*. *GitHub*, [https://github.com/sympy/sympy/issues](https://github.com/sympy/sympy/issues). 
4. *SymPy Documentation*. [https://docs.sympy.org/latest/index.html](https://docs.sympy.org/latest/index.html). 
5. Karr, Michael. "Summation in Finite Terms." *Journal of the ACM*, vol. 28, no. 2, Apr. 1981, pp. 305–350. [https://dl.acm.org/doi/10.1145/322248.322255](https://dl.acm.org/doi/10.1145/322248.322255). 
6. Certik, Ondrej, et al. "Symbolic Computation with Python Using SymPy Beginner | SciPy 2016 Tutorial." *YouTube*, 2016, [https://youtu.be/AqnpuGbM6-Q?feature=shared](https://youtu.be/AqnpuGbM6-Q?feature=shared). 
7. "Using a Computer to Derive Every Possible Identity." *YouTube*, [https://youtu.be/0LFg5dvPOoc?feature=shared](https://youtu.be/0LFg5dvPOoc?feature=shared). 
8. Schneider, Carsten. "Summation Theory of Difference Rings and Applications \- Lecture 1." *YouTube*, [https://youtu.be/I1UmpHVoThA?feature=shared](https://youtu.be/I1UmpHVoThA?feature=shared). 
9. Schneider, Carsten. "Summation Theory of Difference Rings and Applications \- Lecture 2." *YouTube*, [https://youtu.be/i\_Bd10HS-9k?feature=shared](https://youtu.be/i_Bd10HS-9k?feature=shared). 
10. "Wilf–Zeilberger Pair." *Wikipedia*, [https://en.wikipedia.org/wiki/Wilf-Zeilberger\_pair](https://en.wikipedia.org/wiki/Wilf-Zeilberger_pair). Accessed 6 Apr. 2025\.