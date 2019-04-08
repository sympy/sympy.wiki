Expanding and improving the 'Crypto' module
==============

About Me
--------------

**Name :** Vishnu Bhagyanath

**University :** [Govt. Model Engineering College, Thrikkakara](https://mec.ac.in/)

**Major :** Computer Science

**Residence :** Cochin, Kerala, India (GMT +5:30)

**Modes of contact :**
 - **GitHub :** [znxftw](https://github.com/znxftw)
 - **Gitter :** [@znxftw](https://gitter.im/znxftw)
 - **Primary Email :** [vishnu2101@gmail.com](mailto:vishnu2101@gmail.com)
 - **Alternate Email :** [vishnubhagyanath.mec@gmail.com](mailto:vishnubhagyanath.mec@gmail.com)

###### Preferable Contact Timings : IST (GMT + 5:30) 9:00 to 22:00 on weekends, IST 18:00 to 22:00 on weekdays


Experience and Programming Background
------------------

- **Programming Languages :** Python, C, C++, Java

- **Other relevant skills :** Git, LaTeX, Markdown, Sphinx (relatively new, getting used to through SymPy), HTML

**Computer Science Background**

I've started programming in sixth grade as a hobby and started taking coding seriously in grade eleven. Since then, my primary focus has been on fields such as competitive programming, algorithms, and machine learning. I'm relatively new to contributing to Open Source, but I'm enthusiastic about it after tinkering around on SymPy for a few days.

I'm currently majoring in Computer Science at Govt. Model Engineering college and actively pursue learning new activities related to it apart from the curriculum. I am currently one of the heads of the CodeChef chapter at the college, a club for encouraging competitive programming.

My projects so far have mainly been related to Machine Learning, which can be found on my [GitHub](https://www.github.com/znxftw)
 - Analysis of BitCoin prices using machine learning
 - Detecting Nudity in images using Convolutional Neural Networks
 - Predicting the outcome of a Dota 2 game using supervised learning.
 - Certain other small scale projects done during the weekends which simulate popular algorithms / implement my own.
 
**Experience with Python** : 

Most of the projects done above have been implemented using Python, Keras and Tensorflow. I use Python in solving most of my competitive programming problems unless time constraints must be met.

My favorite feature in Python which other programming languages lack is the fact that the inbuilt implementation of dictionaries are very easy to use. Implementing an unordered_map in C++ can be time consuming and become complex when mapping from vectors to vectors or non-standard data types of the likes. This allows for easier memoization as and when needed.

**Relevant achievements :**

Algorithms, Excel 2018, Cochin, Kerala : **First place** in 2018, **Third place** in 2017. (A competitive programming event held at Govt. Model Engineering College every year)

National Cyber Olympiad -**International Rank 2** in 2015, **International Rank 5** in 2016

**Mathematics Background**

Though I have not majored in Mathematics, it has been my favorite hobby and the reason for my choosing SymPy this year for GSoC. I have actively taken part in Mathematics competitions right since grade 1 and have placed first in my school for 8 years in a row for the mathematics olympiad by SOF.

I have previous experience in contributing to mathematics communities as I was active on [Brilliant.org](https://brilliant.org/profile/vishnu-mwwm5x/) for a two year stretch in early 2015 - late 2016. Over there, I have contributed various questions and articles in Number Theory, Algebra, Combinatorics, Logic and Geometry. I have learnt a lot of advanced mathematics from the community and this has helped me when trying to understand some of the concepts in the SymPy module which I otherwise would not be able to comperehend. I am eager to learn more math and would definitely do so when required through my efforts at SymPy.

**Cryptography Background**

Though I have not actively pursued studying crpytography as such, I have had to learn the application of most ciphers and cryptographic tools over the course of the last 3 years. My High school final project was related to implementation of a lot of classical ciphers in C++ and I have been the sole question setter for a competition called 'Kryptos' at our college, which is partially a cryptic treasure hunt which involves ciphers.

My interest in Cryptography and the potential of the crypto module at SymPy is what lead me to choosing this as my proposal idea.

The Project
------------

Cryptography is not the primary objective of the SymPy library, but nonetheless has extensive applications and is relevant as it is somewhat 'Symbolic Computation'.

The current ```crypto``` module in **SymPy** is currently all in a single file ```crypto.py``` and contains various ciphers in a single large file. These include various classical ciphers such as shift, substitution etc. These are relatively straightforward ciphers which do not make use of the mathematical modules in SymPy.

The primary focus of this project will be to put the full potential of SymPy to use in the cryptography module. However, doing so and implementing a large number of ciphers might bloat up `crypto.py`, and hence this project will also focus on reorganizing the ciphers under the module into different files.

**The Plan**

On doing my research as to how newer Cryptosystems can be implemented to use the features of SymPy, I came across a lot of topics I've come across before such as prime products, discrete logarithms, vectors and ellipical curves. 

**Phase I (Pre-GSoC Planning) (20-30 hrs / week)**

This phase is currently under way. I plan to learn up the necessary mathematics required to implement the cryptosystems which will be implemented during, and after the GSoC period. This phase will involve learning about the possible implementable cryptosystems and if any suitable one which can be implemented quickly and easily is identified, it will be implemented pre-GSoC. At the conclusion of this phase, I would've identified the potential cryptosystems and methods to implement them and also adjusted completely to the workflow at SymPy.

**Phase II (Early GSoC) (30-40 hrs/week)**

Starting off my project at SymPy, I would implement the simple cryptosystems (tentatively prime-product implementations). I have noticed that RSA has already been implemented in the crypto module, and at the moment I plan to expand that to RABIN as it is more advantageous.
Also, PR #12575 has implemented quite a few classical ciphers but had multiple issues in the PR. Of this, I feel the AES (Rijndael Cipher) will be useful in the module as it is not yet obsolete compared to the other basic transposition ciphers.

**Phase III (Mid June - Mid August) (40-55 hrs / week)**

Once I have finalised which of the advanced ciphers to implement (ELGAMAL, DIFFIE–HELLMAN, XTR, MENEZES–VANSTONE, CRANDALL etc.) I will start working on coding the solutions and submit PRs along the way at each cipher. Most of these cryptosystems would require new features in other modules of SymPy to be implemented. These features would have been implemented during the first 2 phases.

**Phase IV (Post GSoC) (20-30 hrs/week)**

Primarily, after GSoC, the crpyto module would be filled with multiple functions all in a single file. I plan to split these up based on their categories during the first week after all implementations have been completed. I've assigned an entire week to this since it might result in conflicts with other files when changing the functions locations, which would take time to identify and rectify.

After the GSoC period I plan to continue contributing to SymPy in the Crypto, Number Theory, and Combinatorics Module.

References : 

1. http://math.tut.fi/~ruohonen/MC.pdf (Mathematical Cryptology by Keijo Ruohonen)

2. http://math.uchicago.edu/~may/REU2016/REUPapers/Butt.pdf (ELLIPTIC CURVES AND THE MORDELL-WEIL THEOREM by KAREN BUTT)

Patch requirement
-----------------

**Pull Requests Submitted :**

1.**[PR #16502](https://github.com/sympy/sympy/pull/16502)(Closed - Merged)** : Documentation Changes.

*This pull request was my first pull request at SymPy, to get used to the workflow.*

2.**[PR #16516](https://github.com/sympy/sympy/pull/16516)(Closed - Merged)** : Implementing ROT13 and Atbash in Crypto.

*I opened this pull request to start with the simplest implementation possible in the crypto module, where I plan to contribute more. I learnt about the code quality required at SymPy through this PR and also the tests to implement when creating a new function*

*I had further plans to submit a PR involving some actual coding before the application phase but got caught up with a bit of college work in the middle, and intend to do so as soon as possible.*