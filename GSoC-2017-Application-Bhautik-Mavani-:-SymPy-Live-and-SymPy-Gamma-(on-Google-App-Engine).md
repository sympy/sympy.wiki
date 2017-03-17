### About me
## Contact Information
**Name** : Bhautik Mavani

**University** : DA-IICT, India

**Email** : mavanibhautik@gmail.com

**Github** : mvnnn

**Time-zone** : UTC + 5:30

## Personal Background
I am a 4th year undergraduate student pursuing B.Tech. in Computer Science and Engineering at DA-IICT, India. I like to develop scalable websites and web applications. I am good on mathematics and algorithms. I have done one research internship in NLP. I like to work on new technology. I am familiar with data analysis and statistics.

### Programming details
## Platform details
I use Linux mint 17.3 "Rosa" as my primary work machine and Atom as my primary text editor because it's very promising new editor and provide a lot of new functionality. Sometimes I also use Sublime Text 3. I am very much familiar with Git and Github.

## Programming experience
I have 3 years of programming experience in web development. I completed my 3 month internship as a web developer last summer. During the winter vacations I interned as a game developer for 1 month. 
During the entire course of my summer internship I developed more than 6 web applications and two websites using HTML, CSS, javascript (ES5 and ES6), AngularJS, Jquery, BackboneJS, React, Bootstrap, materialize, material-UI in Front-end and Django, NodeJS in Back-end using database MongoDB and Mysql. I am proficient in programming in python and java. I am very much familiar with Google App Engine.

Contribution to Sympy
I was introduced to Sympy in mid-January 2016, Since then I have been consistently contributing and learning from the amazing community. Here is a list of all the merged ,unmerged and rejected pull requests in chronological order.

- **(Merged)** [PR #10615](https://github.com/sympy/sympy/pull/10615) : Missing Euler line property in Triangle so I added that in Triangle.

- **(Merged)** [PR #10543](https://github.com/sympy/sympy/pull/10543) : I added _eval_is_finite in zeta.

- **(Open)** [PR #10611](https://github.com/sympy/sympy/pull/10611) : I fixed a TypeError when match result is None in manual integration.

- **(Merged)** [PR #10581](https://github.com/sympy/sympy/pull/10581) : I worked with **Christopher Smith** and fixed this issue and closed [PR 10569]. We added a TypeError in Boolean addition and multiplication.

- **(Merged)** [PR #10664](https://github.com/sympy/sympy/pull/10664) : I fixed `printing` mistake in `poly`.

- **(Open)** [PR #10687](https://github.com/sympy/sympy/pull/10687) : In this PR I worked with **Christopher Smith** see [PR 10644].

- **(Merged)** [PR #10461](https://github.com/sympy/sympy/pull/10461) : That's assumption issue. my PR is merged in [PR 10629].

- **(Open)** [PR #10624](https://github.com/sympy/sympy/pull/10624) : I added `ValueError` in `Euler` for negative numbers.

- **(Merged)** [PR #10635](https://github.com/sympy/sympy/pull/10635) : I solved boolean `Eq` evaluate problem.

- **(Merged)** [PR #10574](https://github.com/sympy/sympy/pull/10574) : I added AttributeError in vector subs. In this PR i worked with **Christopher Smith** and fix this issue and closed [PR 10528].

- **(Closed)** [PR #10604](https://github.com/sympy/sympy/pull/10604) : I fixed assumptions bug in ask but I doing this in wrong section.

- **(Open)** [PR #10525](https://github.com/sympy/sympy/pull/10525) : I modified equalLengths function.

- **(Merged)** [PR #10659](https://github.com/sympy/sympy/pull/10659) : I fixed Boolean rowsList or colsList output issue in `matrix`.

## Contribution to sympy_doc
I like to solve web related issues.Here is another list of all the merged, unmerged and rejected pull requests.

- **(Open)** [PR #19](https://github.com/sympy/sympy_doc/pull/19) : I read `releases.txt` file from Sympy 
server and add all version in `sphinxsidebarwrapper`. I also add `popup` menu for all version.
- **(Open)** [PR #18](https://github.com/sympy/sympy_doc/pull/18) : I add `latest` docs link on all old versions header.

### The Project

## Overview
The website is a major face of the project which is the knowledge base where people understand about the project, learn and see the resources and consider a chance to join the community of growing developers and contribute back to the project. It helps reach a wider audience and a well designed website always attracts more users thus increasing the users and the chance of providing feedback and patches to the project. 

SymPy already has a SymPy Gamma which is a little closer to WolframAlpha. My aim is to implement a Wolfram Alpha's functionality into Sympy Gamma. Most important is to add natural language queries parsing for SymPy Gamma and improve parsing.

## Why this project?

I am familiar with Natural Language Processing and when I saw this project it got me hooked. This project will provide me a much bigger learning experience that anything else I have worked in the past. 
I would like to build scalable website and web application. I am very much familiar with natural language processing. I have done one research internship under my college professor in NLP. I have been working on NLTK from last one year. I have done Data Analysis and Statistics course on coursera. spaCy is much better then NLTK because spaCy provide lots of new functionality compared to other NLP. In this project we use which NLP that’s not very important because we don’t need to do parse lot of data but we need to parse only one line statement. The main thing was how to implement NLP.


## What have other people done on this idea?
Currently, Sympy can parse normal input expression and that is done using regular expressions. In my opinion that wouldn’t scale very well when we need at more complex equations. 
Sympy has parsing methods which recognizing the word ‘gamma’ and interpreting its usage. This parsing methodology is very good as it helps user type naturally technical words like ‘gamma’, ‘pi’ and not go back look for their respective ASCII character codes. 
Using sympify(), it can convert unknown variables into Symbols for eg. ‘3.00' into ‘Float(3)’, ‘x!’ into ‘factorial(x)’. These functional correction methods are very useful, if I type " lim(tan(x), x, pi/2) ", it automatically gives me "limit (tan (x), x, pi /2 ) ". 
SymPy Gamma also has a Login feature. If user is logged in then it also records search queries too. displaying the search queries of the user.

