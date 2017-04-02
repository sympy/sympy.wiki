# Personal Details

Heading|Details
------|-----
**Name**       | Aditya Chetan   
**University** | [Indraprastha Institute of Information Technology, New Delhi (IIIT-D)](http://iiitd.ac.in/)   
**Major**      | Computer Science and Applied Mathematics 
**E-Mail**     | achetan40@gmail.com   
**GitHub**     | achetan40   
**Github Profile**| https://github.com/achetan40
**Timezone**   | IST (UTC + 5:30) 


# Bio

I started coding last year, Python being my first language. I honestly feel that for someone who has started coding, there can’t be any language better than Python. The simple syntax and the “batteries-included” approach followed by the platform helped me greatly in getting interested in coding. Not only this, but it was through learning about Python over the internet that I came to know about open-source projects. I love Python for a multitude of reasons, ranging right from its easy syntax to its widespread open-source community and support. But the feature that I like the most is how easy it is to build almost anything in Python. Things like an HTTP Server that take almost months to code in languages like C, take just a single line in Python! This “batteries-included” approach of Python draws me to it.

I have worked on a few small projects of my own. I have worked on projects ranging from game development on Unity to building IoT solutions and writing Python scripts to work around various problems, from crawling the web to reading serial data received from a microcontroller. 
 
SymPy is one great example for me to justify why I love Python. Being an ardent Math lover, I love to submit my Maths class assignments in Latex, since it is a beautiful way to capture mathematical expressions. However, most TeX compilers I found were unstable and had a tendency to crash and that would unnecessarily delay my work. I was looking for a suitable replacement when, while browsing the web, I came across SymPy. The way it has captured the symbolic representation of mathematics into a language as easy and as platform-independent as Python is incredible. However, my favorite feature of SymPy is how it can shrink complex equations and methods into a few lines of Python code. For example, the Gram-Schmidt process in Linear Algebra used to take me a lot of time to complete on paper. SymPy, on the other hand, shrinks down the whole process to just a few lines of code, something I did not imagine possible.
Although I am a beginner when it comes to using Git, having learned it just a few months ago, I have used it in other projects that I have worked on and am reasonably comfortable with it.

# Proposal

The `sympy.matrices` module implements most of the functions of Linear Algebra. However, SymPy as a whole does not implement abstract concepts of Linear Algebra such as vector spaces, subspaces, and fields. I want to work on this deficiency by implementing a module solely dedicated for vector spaces, which could implement functions like recognizing a spanning set for a vector space, pointing out a basis and addition of vector spaces, defining inner product spaces and more. I want to work on this idea in particular, as having done a course in Linear Algebra, and also used several platforms that inculcate mathematical coding, they still haven’t dealt with vector spaces as a separate class of objects. Basically, what I want to do is re-implement the functions related to Linear Algebra but this time as a part of a vector space-centric module. 

I have done a course in Linear Algebra that covered topics like vector spaces, subspaces, spans, bases, rank, inner product spaces, coordinate systems, linear transformations, quadratic forms, and SVD. The course was based on a standard international text in Linear Algebra and hence my foundational and structural knowledge in Linear Algebra is strong. I have also taken courses in Python and am quite comfortable with the language.



# Deliverables

The target is to construct an independent module focusing not only on various methods that are employed to solve problems in Linear Algebra but also on covering abstract concepts in Linear Algebra such as vector spaces, subspaces, sums and direct sums of vector spaces and more.

# Timeline

## Community Bonding Period

I will use this time to familiarize myself with the existing code base and chalk out the specifics of my idea by discussing it with my mentors and the rest of the SymPy community. I have already used SymPy before and am pretty confident with using Python, so I can use more of this time to build up on my idea. I also plan to revisit my concepts in Linear Algebra and decide how best to integrate them into SymPy. 

## Week 1 (May 30 - June 7)

I plan to read up about alternate implementations of vector spaces on other platforms. This will help me decide where do they lack and how I can make my own implementation better. 

## Week 2 (June 8 - June 15)

I will start coding based on the findings that I make during Week 1. I think that this part of the project should be pretty straightforward and easy to code, so I will proceed to implement the portion that deals with subspaces. I plan to submit at least one PR this week, complete with the implementation of the vector space class. The tests and documentation for the same shall be pushed along with the code as well.

## Week 3 (June 16 - June 24)

I plan to finish my work on implementing subspaces and study the matrix module to single out what all the methods that I plan to reimplement in my own module. As of now, I am yet to decide how and which all functions I will be implementing. I will read up about what is necessary and begin my implementation. Again, I plan to submit a PR at least once every two weeks to avoid much work in resolving conflicts in the end. The tests and documentations for the modifications made till this period shall be pushed in this PR itself.

### Milestone 1 : Finish any unfinished work till this period for first evaluations by the mentor

## Week 4 and Week 5 (June 27 - July 10)

I plan to start off my work with importing the functions related to matrices into my own module and modify them to work well with my own class of vector spaces. This will lay the foundation for working with vectors belonging to vector spaces of m x n matrices which lie under the real field of numbers. The tests for the modifications made will be pushed along with the code. I will submit a PR at the end of this two week period.

## Week 6 to Week 8 (July 11 - July 25) 

By this time I will begin work on implementing linear transformations in w.r.t. different bases.  This period will be followed by a PR again with tests and documentation for the code added.

### Milestone 2: Complete any unfinished work till this period for second evaluations by the mentor. 

## Week 9 (July 29 - August 5)

In this period I plan to work on implementing the algebraic properties of linear transformations.

## Week 10 to Week 12 (August 6 - End of coding period)

Buffer weeks for final revisions, merging the documentation and adding additional tests if required.

# Platforms used

I work on MacOS Sierra 10.12.4. I prefer to use Sublime Text 3 because of its user interface and the varied functionality that it provides, from syntax marking to building your code locally. 


# Contributions to SymPy

## Pull Requests

- (Unmerged, Work-in-progress) Fixed `str` printer to create re-creatable implementations for sets [#12435](https://github.com/sympy/sympy/pull/12435)
