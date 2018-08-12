This page summarizes the work done on the Group Theory part of the combinatorics module during 2018 summers as a part of the GSoC programme. Much deeper description of the work done during the summers could be found on my [blog posts](https://ravicharann.github.io/blog/posts/).

## About me

I am a 3rd-year student at Indian Institute of Information Technology, Allahabad pursuing B.Tech in IT. I work on MacOS (Sierra currently) with Visual Studio Code as my primary code editor. 

## Project abstract

This project mainly aimed at improving the Group Theory part of the combinatorics module. It was majorly divided into 3 phases : 

* *Phase1:* <br>
&nbsp;&nbsp;&nbsp;1. Implementing an automaton for word reduction <br>
&nbsp;&nbsp;&nbsp;2. Implementation of algorithms to compute and check the isomorphism between 2 groups. 

* *Phase2:* <br>
&nbsp;&nbsp;&nbsp;1. Implementation of the modified Todd-Coxeter algorithm for subgroup presentation.<br>
&nbsp;&nbsp;&nbsp;2. Polycyclic presentation and corressponding methods.**(Work in progress)**

* *Phase3:* <br>
&nbsp;&nbsp;&nbsp;1. Computing the quotient of groups<br>
&nbsp;&nbsp;&nbsp;2.Computing map from subgroup(Defined on a new `FreeGroup`) to the parent group.

## Pull requests 

### Merged
#### Implementation of an automaton for word reduction:

For word reduction in rewriting system, the Knuth Benedix process consumed a lot of time in converting the sub-words to the equivalent irreducible forms. A much better way was to make use of an automaton for the word reduction. The idea suggested in this [paper](https://www.sciencedirect.com/science/article/pii/S0747717108800934) was taken as reference for the implementation. This PR took around a month to get merged as it went through many changes in the implementation. <br>
* Blog post link: [Word Reduction](https://ravicharann.github.io/blog//Word-Reduction/)<br>
* PR link: [#14735](https://github.com/sympy/sympy/pull/14735)

#### Computation of isomorphism between 2 given groups.

Implement methods to compute the isomorphism between 2 groups. The current implementation is specific to finite groups and a few special cases of infinite groups where isomorphism could be decided easily. The basic idea was to map a set the set of generators to a subset in one group and check if the mapping can be extended to a bijective homomorphism.

* Blog post link: [Isomorphism computation](https://ravicharann.github.io/blog//Isomorphism/)
* PR link: [14861](https://github.com/sympy/sympy/pull/14861)



