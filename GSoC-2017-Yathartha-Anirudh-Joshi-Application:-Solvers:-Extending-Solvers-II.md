# About Me

## Basic Information

**Name**: Yathartha Anirudh Joshi 

**Email**: [yathartha32@gmail.com](yathartha32@gmail.com), [yathartha_joshi@yahoo.in](yathartha_joshi@yahoo.in)

**University**: [B.T.K.I.T](www.kecua.ac.in/
), Dwarahat(Uttarakhand Technical University)

**Github/IRC**: [Yathartha22](https://github.com/Yathartha22)

**Blog**: [https://yaj22.wordpress.com](https://yaj22.wordpress.com)

**Time Zone**: IST (UTC +5:30)

## Personal Background

I am 3rd year undergraduate pursuing Bachelor of Technology in **Computer Science and Engineering** at B.T.K.I.T, Dwarahat, Uttarakhand, India. I love Mathematics and the logic that resides in it. I enjoy problem solving and always try to get the best and efficient solution to the problem. 

## Programming Details

I work on **Ubuntu 16.04** and **Windows** operating system with _Sublime Text 3_ as my primary editor. It's been about one and a half year since I started competitive coding. I began coding with C++ and C. I like these languages because of their simplicity and also because I had C++ in my intermediate. Implementation of what we think becomes an easy task in C/C++. I am comfortable with STL and algorithms. I have also coded in Java and soon I switched over to Python. The reason I liked and chose Python was because of its flexibility and simplicity.

I am also familiar with the web development stuff: HTML, CSS, MySQL, PHP, JavaScript and more. I was also given a project to develop a restaurant web application while I was intern at ColoreCow during my summer break previous year.

I qualified Google Code Jam qualifiers and also participated in IEEE Xtreme 10.0(secured AIR 22). I have a deep interest in programming and contributing to open source world.

## Contributions to Sympy

Well I started contributing to _Sympy_ about 3 months back and in this short period of time I have learned a lot of things about Sympy and I have known how powerful this Computer Algebra System is. I started of introducing myself to the Gitter channel and I made my doubts cleared about how do I make my first contribution. All the members are active, I used to get the response pretty soon. Gradually I got myself comfortable with Sympy's devlopment workflow. Even now at any point I have a doubt, I throw it in Gitter or in IRC channel and make it clear by discussions.

The most interesting feature of Sympy that I found was the `solvers` module. It is a module that is capable of solving all types of equations, making it one of the powerful features. To make it more powerful and efficient I decided to work on this particular module. I mainly focused on its newest module solveset.

- **(merged)** [PR #12141](https://github.com/sympy/sympy/pull/12141) Just fixes [issue#7615](https://github.com/sympy/sympy/issues/7615) that required documentation in accordance with the stack overflow question: [http://stackoverflow.com/q/24281298/161801](http://stackoverflow.com/q/24281298/161801) and [http://stackoverflow.com/q/21371093/161801](http://stackoverflow.com/q/21371093/161801) 

- **(closed)** [PR #12225](https://github.com/sympy/sympy/pull/12225) this PR just wanted to add few more functions to the public API.

- **(merged)** [PR #12240](https://github.com/sympy/sympy/pull/12240) it was created to remove example that was repeated and to explain the importance of the variable.

- **(unmerged)** [PR #12147](https://github.com/sympy/sympy/pull/12147) it is in reference to [issue #12146](https://github.com/sympy/sympy/issues/12146) that added a bit more functionality in check_assumptions function.

- **(unmerged)** [PR #12224](https://github.com/sympy/sympy/pull/12224) it was in reference to [issue #12217](https://github.com/sympy/sympy/issues/12217) that pointed out a bug in solveset.

- **(merged)** [PR #12311](https://github.com/sympy/sympy/pull/12311) this PR just fixes a typo error in bivariate.py module.

- **(unmerged)** [PR #12245](https://github.com/sympy/sympy/pull/12245) it was i reference to [issue #12239](https://github.com/sympy/sympy/issues/12239) that required solveset to support symbolic functions.

```
#real domain
>>> solveset(f(1)**2 - 1, f(1), S.Reals)
{-1, 1}

#complex domain

>>> solveset(f(1)**2 + 1, f(1))
{-I, I}
```

## issues/bugs reported

- [Issue #12146](https://github.com/sympy/sympy/issues/12146): this issue was created to add more functionality to check_assumption function. (PR #12147](https://github.com/sympy/sympy/pull/12147) was created in its reference.

- [Issue #12217](https://github.com/sympy/sympy/issues/12217) this was created to report a issue that solveset does'nt solve for a constant number like solve does. The discussion resulted that `solveset` should be made to solve only for symbols. Also it resulted in a bug that `solveset` should raise `ValueError` when a constant is specified as symbol rather than an `EmptySet` which resulted in [PR #12224](https://github.com/sympy/sympy/pulls/12224)

- [Issue #12243](https://github.com/sympy/sympy/issues/12243) this is a discussion for the issue of `solveset` to implement `transcendental equation solver`. Previous year kshitij10496 created [PR #]() that raised similar points.
Still it is not implemented. Implementing this issue would be one of my `major task` during GSoC.



   