# About Me 
## Personal Info 

| **Heading**  |  **Details** |
|---|---|
| **Name**  | Ravicharan  |
|  **University** |  [Indian Institute of Information Technology, Allahabad](https://www.iiita.ac.in/) |
| **Email**  | [ravicharan.vsp@gmail.com](mailto:ravicharan.vsp@gmail.com) |
| **Github gandle**  | [RavicharanN](https://github.com/RavicharanN)  |
| **Blog** | [https://ravicharann.github.io/blog](https://ravicharann.github.io/blog) |
| **Time zone**  |  IST (UTC +5:30) |

## Personal Background 

I am a sophomore at Indian Institute of Information Technology, Allahabad pursuing ‘Information Technology’. I was introduced to programming in the freshman year of my college and my clean interest in math from the childhood helped me get acquainted with programming easily. I’ve been programming for 2 years now.

I started off with practicing competitive style programming and then moved on towards developing mini projects of my own which helped me get hands on multiple programming languages other than C and C++.

I’m familiar with multiple programming languages, but primarily, my proficiency is inclined towards Python and C++. 

I work on MacOS (Sierra currently) with Visual Studio Code as my primary code editor. I was introduced to VS Code a few months ago and started using it ever since then because of its wide range of available plugins and customization flexibility.

## Technical Background

### Courses opted at university 

* Theory of computation
* Discrete Mathematics and Graph Theory
* Mathematics - 1: _Univariate and multivariate calculus, Sequence and series, Calculus on Vector Fields_ 
* Statistics and Probability
* Data Structures and Algorithms 
* Object Oriented Methodologies 
* Advanced Linear Algebra 
* Convex Optimisation _(Ongoing - Current semester)_
* Design and Analysis of Algorithms _(Ongoing - Current Semester)_ 

Additionally,  I have a good knowledge of Group Theory and Abstract Algebra. So, there would be no problem in understanding the new parts of group theory if necessary. 

### Previous Projects 

Here is a list of few projects that I’ve worked on in the past one year. A few other minor projects can be found in my Github repositories. 

* **Ad.ai:** _(Github Link - [Ad.ai](https://github.com/RavicharanN/Hack-In-The-North))_
&nbsp;&nbsp; An NPL integrated messenger bot which helps doctors predict the depression levels of a patient based on the conversation it has with the patient. Also, the bot collects the data from the user and predicts if the depression can is a recurrence or a non-recurrence depression using an existing dataset that was available online. Implemented as a part of a hackathon 

* **StalkHub:** _(Github Link - [Stalkhub](https://github.com/GitHubCommunity-IIITAllahabad/ProfilePortal-Beta))_ 
&nbsp;&nbsp; A consolidated portal that keeps track of the information about the performance in programming platforms(like Codechef, Codeforces, SPOJ...etc) of all the members of an organization or a school. Major work on this has been done in the last summer.

* **Sensitive Data Trim:** _(Github Link - [SenstiveDataTrim](https://github.com/RavicharanN/Sensitive_DataLookup_and_Trim))_ 
&nbsp;&nbsp; An application that uses Luhn Algorithm and other generalized representations to detect the sensitive data like credit card numbers and account numbers and trims them off. This was made as a competition held on the Topcoder platform 

# Patch Requirement

* [#14250](https://github.com/sympy/sympy/pull/14250) - **Merged** - Add sampling for Gamma inverse Disribution
* [#13986](https://github.com/sympy/sympy/pull/13986) - **Merged** - Add functionality for imfinity norm of matrices
* [#14369](https://github.com/sympy/sympy/pull/14369) - **Open** - Add support for Quantity(name, dim, scale_factor, abbrev)
* [#13963](https://github.com/sympy/sympy/pull/13963) - **Duplicated** - Docstring Fix. First PR

I would be submitting more patches once the proposal is submitted as I would be free during the first week of April.

# The project

## Abstract 

This project application mainly aims at improvising the Group Theory part of the combinatorics module. It is majorly divided into 3 phases : 

* *Phase1:* <br>
&nbsp;&nbsp;&nbsp;1. Aims in implementing an automaton for word reduction <br>
&nbsp;&nbsp;&nbsp;2. Implementation of algorithms to compute and check the isomorphism between 2 groups. 

* *Phase2:* <br>
&nbsp;&nbsp;&nbsp;1. Implementation of the modified Todd-Coxeter algorithm for subgroup presentation.<br>
&nbsp;&nbsp;&nbsp;2. Polycyclic presentation of finitely presented groups.<br>
&nbsp;&nbsp;&nbsp;3. Implementation of the power-conjugate presentation and the corresponding algorithms. 

* *Phase3:* <br>
&nbsp;&nbsp;&nbsp;1. Rewriting systems for power-conjugate presentation <br>
&nbsp;&nbsp;&nbsp;2. Computing the quotient of groups 

## Implementation 

### Implementation of an automaton in word reduction

The current implementation of the word reduction in rewriting systems is implemented by reducing words based on the set of rules (S). As suggested by [valglad](https:github.com/valglad) in GSOC 2017’s report, an automaton can be used for the word reduction method. In the previous implementation of the _Knuth-Bendix process_, most of the time is taken up in reducing the words to equivalent irreducible forms using the set of rules. Using the automaton for the word reduction method helps in completing the task of word reduction in a much more efficient way. 

The implementation can be done in the following way: Let, S be the set of rules, which will be returned by the rewriting system method. A rule (x, y) in S says that an element x that can be reduced to y. Let, M be the finite state automata. The non-final states in M are essentially the left-hand side of the rules, because, the left-hand side of the rules can further be reduced. 


Consider the example, `w = abc` with the set of rules S and an automaton M. Let b be the first occurrence of a left-hand rule in w from the given set of rules S. Thus this can be reduced into another form based on the corresponding rule. As mentioned in the handbook, when the word w is fed into the automaton M, and when we read the symbol b, we find a dead state for the prefix `ab` of w. Then we locate a rule `(b, x)` that belongs to S such that `b` can be reduced to another symbol `x`. 


This process is put in loop until we get a ‘w’ that can’t be reduced further. Thus, the reduced word is obtained. 



