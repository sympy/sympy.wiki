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

I work on MacOS Sierra 10.12.4. I prefer to use Sublime Text 3 because of its user interface and the varied functionality that it provides, from syntax marking to building your code locally. 

I started coding last year, Python being my first language. I honestly feel that for someone who has started coding, there can’t be any language better than Python. The simple syntax and the “batteries-included” approach followed by the platform greatly helped me in getting interested in coding. Not only this, but it was through learning about Python over the internet that I came to know about open-source projects. 

Although I have not been coding for a long time, I have worked on a few small projects of my own. I have worked on projects ranging from game development in Unity to building IoT solutions and writing Python scripts to work around various problems, from crawling the web to reading serial data received from a microcontroller. 

I love Python for a multitude of reasons, ranging right from its easy syntax to its widespread open-source community and support. But the feature that I like the most is how easy it is to build almost anything in Python. Things like an HTTP Server that take almost months to code in languages like C, take just a single line in Python! This “batteries-included” approach of Python draws me to it. 

SymPy is one great example for me to justify why I love Python. Being an ardent Maths lover, I love to submit my Maths class assignments in Latex, since it is a beautiful way to capture mathematical expressions. But the thing is, most TeX compilers have a tendency to crash and that would unnecessarily delay my work. But then, just two weeks ago, while browsing the web, I came across SymPy. The way it has captured the symbolic representation of mathematics into a language as easy and as platform-independent as Python is incredible. However, my favorite feature of SymPy is how it can shrink complex equations and methods into a few lines of Python code. For example, the Gram-Schmidt process in Linear Algebra used to take me a lot of time to complete on paper. SymPy, on the other hand, shrink down the whole process to just a few lines of code, something I did not imagine possible.
Although I am a beginner when it comes to using Git, having learned it just a few months ago, I have used it in other projects that I have worked on and am reasonably comfortable with it.

# Proposal

The `sympy.matrices` module implements most of the functions of linear algebra. However, SymPy as a whole does not implement abstract concepts of Linear Algebra such as Vector spaces, subspaces, and fields. I want to work on this deficiency by implementing a module solely dedicated for vector spaces, which could implement functions like recognizing a spanning set for a Vector space, pointing out a basis and addition of Vector spaces, defining inner product spaces and more. I want to work on this idea because I did an introductory course in Linear Algebra last year and other platforms that I have worked on, like MATLAB, do not deal with Vector Spaces as a separate class of objects. Basically, what I want to do is re-implement the functions related to Linear Algebra but this time as a part of a Vector Space-centric module, completely dedicated to Linear Algebra. 

I have done an introductory course in Linear Algebra that covered topics like Vector spaces, Subspaces, Spans, Bases, Rank, Inner product spaces, Coordinate systems, Linear transformations, Quadratic forms, and SVD. The course was based on “Introduction to Linear Algebra”, by David C Lay. I have also taken courses in Python and am quite comfortable with the language.

Although projects that perform the same or similar functions exist on SymPy and other platforms like MATLAB, but none of them focuses on abstract concepts like Vector spaces, which are basically the roots of lInear Algebra and being an ardent lover of Linear Algebra, I am very excited about this idea.

# Deliverables

The target is to construct an independent module focusing not only on various methods that are employed to solve problems in Linear Algebra but also on covering abstract concepts in Linear Algebra such as Vector spaces, Subspaces, Sums and Direct sums of vector spaces and more.

# Timeline

## Community Bonding Period

I will use this time to familiarize myself with the existing code base and chalk out the specifics of my idea by discussing it with my mentors and the rest of the SymPy community. I have already used SymPy before and am pretty confident with using Python, so I can use more of this time to build up on my idea. I also plan to revisit my concepts in Linear Algebra and decide how best to integrate them into SymPy. 

## Week 1

I plan to read up about alternate implementations of vector spaces on other platforms. This will help me decide where do they lack and how I can make my own implementation better. 

## Week 2

I will start coding based on the findings that I make during Week 1. I think that this part of the project should be pretty straightforward and easy to code, so I will proceed to implement the portion that deals with subspaces. I plan to submit at least one PR this week, complete with the implementation of the vector space class at least.

## Week 3 - Week 9

I plan to finish my work on implementing Subspaces and study the matrix module to single out what all the methods that I plan to reimplement in my own module. As of now, I am yet to decide how and which all function will I be implementing. I will read up about what is necessary and begin my implementation. Again, I plan to submit a PR at least once every two weeks to avoid much work in resolving conflicts in the end. 

## Week 10 - Week 12

These two weeks shall be dedicated to creating test files and making functions to enable printing in different environments. 

# Contributions to SymPy

## Pull Requests

- (Unmerged, Work-in-progress) Fixed `str` printer to create re-creatable implementations for sets [#12435](https://github.com/sympy/sympy/pull/12435)
