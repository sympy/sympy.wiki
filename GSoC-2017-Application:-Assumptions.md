# Abstract
This project will help SymPy implement it's new assumption system while still being backward compatible. Severe performance issues like slow refine are also expected to be tackled by this project.

# About me
## Name and Contact info

Name: Sumit Srivastava

University: Babasaheb Bhimrao Ambedkar University, Lucknow, Uttar Pradesh, India

Major: Computer Science and Engineering

Email: sumitsrisumit@gmail.com

Github Username: sum2it

Time Zone: IST (UTC +5:30)

## Personal Background and Experience

I am a second year undergraduate student pursuing Bachelor of Technology in Computer Science and Engineering at BBAU, Lucknow. I got introduced to programming in grade 7, and it seemed to be intriguing. I've always been interested in logic( and it is one of the reasons I chose this project). What better could it be than me teaching a computer to do what to do? Since then I've been hooked to programming and now that I'll be entering my third year of undergrad(soon) at 18, I'm extremely excited that I can finally apply to GSoC. I am quite efficient with C, C++, NodeJS(Express framework), PHP, MongoDB(NoSQL), Django(Python framework) and few other frameworks. But the language I use most frequently is, you guessed it right, Python. I did an internship in first year with Stanford-CDR backed CollegeBol.com and owe a lot to that experience.

My logical skills, and number theory abilities are fine to start contributing to SymPy via this project by standing on the shoulders of the giants who've already improved Assumption module a lot.

As an entrepreneur and coder, I wrote two startups from scratch and with the help of great cofounding team who helped me take the product to customers(both startups are now dysfunctional) we were able to reach a fan base of [5000 people](https://www.facebook.com/clevercity.in/insights/?section=navLikes) in a short amount of time on one startup(Clevercity) while the other one[(Foodustaad)](https://www.facebook.com/foodustaad/) failed. We ended both in December and in January, I was involved in an internship at Indian Institute of Management, Lucknow. That's all folks.

## Me and SymPy

I got committed to SymPy full time from 14 Feb 2017 and even though there are not a lot of PRs that I've made, I was busy understanding the intricacies of Assumption module and the SymPy Core since I was new to it. Rest assured, now I can confidently say that I have read each and every line of Assumption module to the best of my understanding and most of the code in core of SymPy as well. I have also dug the graves to find every discussion that ever happened about the assumptions since 2009( the time new assumptions were proposed as GSoC project) and have been fiddling with the code myself.

You can find my pull requests here: [Sumit's PR: Sympy](https://github.com/sympy/sympy/pulls?q=is%3Apr+author%3Asum2it)

## What on my computer?

Ubuntu 16.04

PyCharm as IDE

# Old assumptions and new assumptions

Different API, different call methods and different ways to store the assumptions.

## What's been done?

The work that was started by Aaron in #2508, and was carried forward by Sudhanshu in his 2015 GSoC project was mainly centered around getting new assumptions to reality and finally getting it merged.

Sudhanshu spent his time clearing out the assumption inconsistency between old and new assumptions. He also spent a major chunk of his time separating Assumptions from the core which further form the base of refine.

This separation helped stop auto simplification because of which core had to be used pretty heavily and in turn it slowed down the whole process.

This was so complex that even after separating and getting rid of auto simplification, refine has become a lot slower(2000x to be precise) but atleast no auto simplification is able to save us time if user doesn't want to simplify. This is a major problem we need to deal with in summers.

Sudhanshu also set up a way to make new assumptions read old assumptions. Ultimate plan is to make old assumptions read new assumptions as well.

Sudhanshu also used caching to implement new assumptions which fastened up the working. Also, earlier functions were used to store predicates, he used data structure to make it easier for future contributors to fiddle with the code.

## What're you going to do?

* Task1: I believe one of the first things is to solve few minor inconsistencies between assumption systems that is visible in issues of SymPy assumption module. This might not look difficult but is time taking so I'd be doing other work from this project alongside fixing this so that the conversations can go on at their pace.

* Documentation. An exhaustive documentation for everything will be my first priority as I have been taught by the SymPy community which helped me understand code relatively easily.

* Task2: Making old assumptions read new assumptions internally. Currently we are using `_eval_is_real` method. This also would need some tests(and documentation). Errors can be pretty nasty here is the data leak is present.

* Task3: Expanding new assumptions to matrix( and functions too) would be neccessary this summer to expand usage of new assumptions in codebase.

* Task4: Refine: the major culprit of slowing down things would be fixed. The reason for slowing down is the fallback mechanism in ask that was introduced in #2508. This can be fixed but I would need some guidance here.

# Timeline

Community Bonding: Discuss improvements that can be implemented on refine.

Phase 1: 

Week 0-1.5: Task 1 

Week 1.5-4: Task 2+ writing test for task two+ handling errors in case of inconsistency in new and old assumption declaration

Phase 2:

Week 5- 6: Expanding new assumptions to matrix

Week 7-9: Expanding new assumptions to functions

Week 10: Buffer week for any leftover work

Week 11-12: Improve refine the best it's possible through valuable suggestions by my mentors.

Week 13: Buffer week incase exams are scheduled anytime between the GSoC period.

# Disclaimer

I have no other commitments in summer and can contribute 40+ hours per week for SymPy. I have also not applied to any other organisation in GSoC.

# References:
`https://github.com/sympy/sympy/pull/2508`