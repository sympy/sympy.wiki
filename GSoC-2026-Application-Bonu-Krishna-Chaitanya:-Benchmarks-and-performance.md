About me
--------

* Name: Bonu Krishna Chaitanya

* Bio

  - I am currently pursuing my bachelor's degree in computer science and engineering.
  - Started my programming career with python and have used many python packages like NumPy, pandas, PyTorch, django, etc.
  - Interested in contributing to open-source projects in the python ecosystem.
  - Timezone: UTC+5:30 (IST)

* Contact

  - bonukrishnachaitanya24@gmail.com
  - XChaitanyaX (github)

Title
-----
Benchmarks and Performance

Programming Experience
----------------------

* I use Visual Studio Code mostly because it is light weight opensource, has many useful extensions. I don't use normal text editors like notepad (yes, I use windows OS, planning on installing ubuntu) because I don't want to spend most of my time hitting tabs.
* The first thing I used for programming was jupyter notebook from anaconda. It was a great experience as the notebooks were easier to use and can be saved along with outputs of a particular script.

* Programming with python for 4 years. Favourite features in python include indentation as it presents clear what is inside a statement like `if, for etc.` and of course it is cool that we can use any number of spaces or tabs as indent. Most advanced feature I have used will be `multiprocessing` as it is built bypassing the python's GIL.

* I have used sympy for latex generation of some mathematical functions as I am not familiar with latex syntax myself. It is also good to see the entire algebra represented in the form of symbols.
  ```python
  >>> from sympy import *
  >>> x = Symbol('x')
  >>> x
  x
  >>> a = sin(x)**2 + cos(x)**2 + 2
  >>> a
  sin(x)**2 + cos(x)**2 + 2
  >>> a.equals(3)
  True
  >>> latex(a)
  '\\sin^{2}{\\left(x \\right)} + \\cos^{2}{\\left(x \\right)} + 2'
  ```

* I am familiar with git version control system.

* I also have contributed to other open-source projects ([cpython](https://www.github.com/python/cpython) and [django](https://github.com/django/django)) (all the links below are code changes, and I haven't added any documentation prs)
  - https://github.com/python/cpython/pull/140945
  - https://github.com/python/cpython/pull/141547
  - https://github.com/python/cpython/pull/140548
  - https://github.com/django/django/pull/19688


What I propose to do
--------------------
* Benchmarking in CI has a major issue i.e. the noise from the cloud systems. This noise mainly comes due to resources and hardware shared b/w the systems, and we can't control it (unless we have a dedicated system of our own).
* So, we need to setup a new dedicated machine to run the benchmarks. And probably we need to tune the system so that noise becomes negligible.
* Currently not all the benchmarks reside in the sympy_benchmarks repo, some still exist in the main sympy repo. we need to move them to the benchmarks repo.
* Add functionality to the current existing bots regarding performance regressions.
* Ideally what we want is tracking these benchmarks in a graph and what we want to see is that the graph going down the slope and settling down eventually.
* We also want the bot to do other things such as tracking the benchmarks overtime. This should give us a clear idea on performance issues.
* **Questions**
  - I don't think using asv is a good idea it is still in its 0.x version. We can use pyperf to make up for it, but I wonder what the community's take is.

* **Note**: More detailed manner of this is discussed in the schedule that is at the bottom.

Other Ideas
-----------

* Using Linux `perf` command. perf is a tool that provides details of hardware and software events of a program like cache hits, misses, number of instructions executed etc. But unfortunately, GitHub actions runners doesn't support giving perf events. [2]

* Using valgrind. valgrind internally provides cachegrind which outputs the instruction count taken by the program to execute completely. But still the above-mentioned perf command gives a much clearer version of the CPU events as the perf command directly interacts with the kernel. cachegrind simulates the cpu rather than taking stats from a real cpu. And valgrind also slows down the program. [1]
 
* Using `Cpuset (cset)`. It is a tool which can be used to shield processes. it does something similar to what victor stinner had in his [blog](https://vstinner.github.io/journey-to-stable-benchmark-system.html) but in a different way. The docs say the concept behind this is the use of 3 cpusets. the root cpuset, which is the normal cpu, the system cpuset which are used for system tasks, and the user cpuset which are used for important tasks. I neither tested this myself nor have seen anyone test this. [3]

What other people or projects have done in this area
-----------------------------------------------------
* SQLite one of the popular and most used opensource databases uses valgrind and they had a very promising results and their benchmarks graph over the years has gone lower and lower.

* NumPy (fundamental package for scientific computing in Python) uses asv.

Articles and blog posts
-----------------------
* https://pythonspeed.com/articles/consistent-benchmarking-in-ci/. Talks mainly about achieving consistent benchmarking in CI. also discusses valgrind its disadvantages, and more tools like valgrind including the perf tool mentioned above.

* https://pyperf.readthedocs.io/en/latest/system.html. It talks about how to tune the system for consistent benchmarks.

* https://vstinner.github.io/journey-to-stable-benchmark-system.html
* https://vstinner.github.io/journey-to-stable-benchmark-deadcode.html
* https://vstinner.github.io/journey-to-stable-benchmark-average.html

* Above three links are the proofs or say it a journey to achieving the stable system (or a tuned system) for consistent benchmarking.


Why me and this project
-----------------------
* Benchmarking is a very unique concept. For modern day systems we need the software to be as fast as needed, and the compilers already do that but one needs to make sure that the code that is written is optimal for what it does.
* I think more of this as an automation than anything. And this project also helps the contributors and maintainers identify the performance regressions more easily rather than having to identify these themselves (which will still be improper as it will include noise).
* Consistent benchmarking itself is very hard (and even harder in cloud systems), so it would be a great problem to solve. And it is a great way to start my professional career.

Working hours
-------------

* During GSoC I can work upto 30hrs a week.
* Before and after GSoC 20-25hrs a week.
* I can work daily, but I would like to take a day off sometimes (not every week but here and there).


Schedule
--------
350 hrs, so roughly 18 weeks (considering 20hrs a week), consider 2 weeks for minor patches and bug fixes after completion. So, roughly a total of 20 weeks (give or take).

- Week 1 & 2 (local tuned system)
  - Try to setup a system and tune it. We need a system with Linux.
  - we also probably want to try other ideas like valgrind or cset
  - we pick which is the cleanest and more suitable to us.

- Week 3 & 4
  - Implement the picked idea to the system.
  - Run benchmarks on the system.
  - we also want to see the difference between tuned and untuned system and validate that the system works.

* we are 4-weeks in, what we will achieve is a dedicated system that is completely setup to run benchmarks.

- Week 5, 6, 7
  - Look at the current bots. Add functionality so that we get the benchmark results. We also need some kind of benchmark tracking thing, and we will implement this later. Ideally we want the community to pull together some important functionality the bot should have and implement them in the later phases of the project.
  - Here is where the 1st pr comes into picture
  - We probably want to change some github actions as well.
  - Also, what we need is the maintainers can themselves call out the bot using commands to invoke running benchmarks.
  - If we want to replace asv then we must do it before adding the functionality to the bots i.e. immediately after setting up the machine.

- Week 8
  - This will be kept as a placeholder as we are doing a lot of things in weeks - 5, 6, 7. Any remaining work will be done here.

* we are 2 months in. By this time we should have our entire dedicated benchmark running suite and it should be running as expected.

- Week 9
  - Find performance issues that are existing currently in the benchmark repo and report them.
  - validate the issues. We don't want to run the entire bench suite. We might bench each of the modules one by one.

- Week 10, 11, 12
  - look for suites that are not written properly (we don't want to write new benchmarks here we will do it later, we just redo the bad ones).
  - rewrite benchmarks for them.
  - Another pr here.

- Week 13, 14, 15
  - We want to bring the benchmarks from main repo to the benchmark repo.
  - we want to validate and verify them as well and rewrite them as needed.
  - Here we will also need to add new benchmarks as needed.
  - need a couple of prs here.

- Week 16
  - a place holder for tasks that are still to be done.

* we are 4 months in. the main important aspects of the projects should be completed by here.

- Week 17, 18
  - With the new system we not only need it for benchmarks, we probably want it to do a lot cooler stuff and mostly important stuff.
  - we need the system to note down benchmarks for each module separately and would ideally plot the benchmarks in a graph.
  - we should also keep track of the modules or functions that take too much time to run separately and plot them as well.
  - also have some feedback from the community to ask what functionality the bot should still requires and implement them as well.
  - Another pr here.

- Week 19 & 20
  - More cleanup stuff will be done here

* Bug fixes will also be done as required. So I have not added them in.


* If there is work to be done after the schedule or after 20 weeks, we will work towards the things that are left behind even if they extend the given proposed time i.e. 350hrs. Either way we will try our best to complete the work on time.

My patches to sympy
-------------------
* https://github.com/sympy/sympy/pull/29357

References
----------

1. https://pythonspeed.com/articles/consistent-benchmarking-in-ci/

2. https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/monitoring_and_managing_system_status_and_performance/getting-started-with-perf_monitoring-and-managing-system-status-and-performance

3. https://sources.debian.org/data/main/c/cpuset/1.6-4.1/doc/tutorial.html

4. https://docs.sympy.org/

5. https://pyperf.readthedocs.io/en/latest/system.html

6. https://www.sympy.org/

7. https://vstinner.github.io/journey-to-stable-benchmark-system.html

8. https://vstinner.github.io/journey-to-stable-benchmark-deadcode.html

9. https://vstinner.github.io/journey-to-stable-benchmark-average.html




