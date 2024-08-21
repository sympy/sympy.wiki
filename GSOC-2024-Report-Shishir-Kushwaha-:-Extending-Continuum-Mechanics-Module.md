This report summarizes my work in the Google Summer of Code 2024 under Sympy, titled **"Extending Continuum Mechanics module"**. I was mentored by [Ishan Pandhare ](https://github.com/ishanned) and [Advait Pote](https://github.com/AdvaitPote). A weekly report of my work is available [here](https://shishir-11.github.io/articles/).

## About Me
I am Shishir Kushwaha, a third-year Undergraduate student at the Indian Institute of Technology (BHU), Varanasi pursuing a degree in Mathematics and Computing.

## Project Overview
My project was focused around the `continuum_mechanics` module of Sympy. Majority of the work done in the project went to create and develop an `Arch` class allowing easier calculation for the equation and values of the various reactions, shear and normal forces, along with the bending moment. Arches are important structures with a large number of applications in both Civil and Mechanical Engineering. In addition to that I also worked on improving the existing Cable and Truss classes. The following is a list of all the Pull Request opened by me in the last three months.

* [#26640](https://github.com/sympy/sympy/pull/26640) : Added the `draw` method to the `Cable` class. This method returns a plot object representing the cable by plotting its shape, supports and the loads. The `sympy.plotting` module was used to support the development of this method by utilizing the various objects provided by the same. This PR also added a method to plot the function for tension in the Cable. 

* [#26735](https://github.com/sympy/sympy/pull/26735) : Created and Initialized the `Arch` class. Properties of the structure like `reaction_forces`, `supports`, `crown`, `load`  were added along with the methods to initialize each of them. It allows the user to initialize any parabolic hinged arch. Necessary documentation and tests for each property and method were added. 

* [#26811](https://github.com/sympy/sympy/pull/26811) : The `solve` method for the `Arch` class was added in this PR. This method given the state of the Arch in the form of its supports, crown position and under the influence of various applied loads solves for the reaction forces coming from each support , the bending moment, radial shear and axial force generated at any point in the entire structure.

* [# 26981](https://github.com/sympy/sympy/pull/26981) : The `draw` method was added to the class. This method returns a plot object representing the state of the Arch by plotting each of its supports , hinge and member with respect to a coordinate system. This method was similar to the `draw` method for the `Cable` class. 

## Future Work 
After working on this module for the past three months and interacting with my mentors, there are a few ideas that I view might be useful for future development:
* Increase support for `Arch` class to work for other shapes.
* Making Influence Line Diagrams for Arch class

## Conclusion
Google Summer of Code has been a great learning experience for me, allowing me to gain insights into writing good code, developing and optimizing algorithms for physical problems, documenting and testing the code. I would like to thank Sympy for this opportunity and would like to extend my gratitude to my mentors [Advait Pote](https://github.com/AdvaitPote) and [Ishan Pandhare](https://github.com/ishanned) for being available, reviewing my work and giving valuable suggestion throughout the program. I look forward to keep contributing to Open-Source and Sympy in the future.