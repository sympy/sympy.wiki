About meeeee
--------------

* Bonu Krishna Chaitanya

* Bio

  - I am currently pursuing my bachelor's degree in computer science and engineering.
  - Started my programming career with python and have use many python packages like NumPy, pandas, PyTorch, django, etc.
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
* I have learnt most of the python's features using the python docs.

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

* I also have contributed to other open-source projects ([cpython](https://www.github.com/python/cpython) and [django](https://github.com/django/django)) (all the links below are code changes I have not added any documentation prs)
  - https://github.com/python/cpython/pull/140945
  - https://github.com/python/cpython/pull/141547
  - https://github.com/python/cpython/pull/140548
  - https://github.com/django/django/pull/19688


What I propose to do
--------------------
* Benching in CI has a major issue i.e. the noise from the cloud systems. This noise mainly comes due to resources and hardware shared b/w the systems, and we can't control it (unless we have a dedicated system of our own).
* So, we need to setup a new dedicated machine to run the benchmarks. And probably we need to tune the system so that noise becomes negligible.
* Currently not all the benchmarks reside in the sympy_benchmarks repo, some still exist in the main sympy repo. we need to move them to the benchmarks repo.
* Add functionality to the current existing bots regarding performance regressions.
* **Questions**
  - I don't think using asv is a good idea it is still in its 0.x version. We can use pyperf to make up for it, but I wonder what the community's take is.

Other Ideas
-----------
Note: All of these ideas are from blogs/articles.

* Using Linux `perf` command. perf is a tool that provides details of hardware and software events of a program like cache hits, misses, number of instructions executed etc. But unfortunately, GitHub actions runners doesn't support giving perf events.

* Using valgrind. valgrind internally provides cachegrind which outputs the instruction count taken by the program to execute completely. But still the above-mentioned perf command gives a much clearer version of the CPU events as the perf command directly interacts with the kernel. cachegrind simulates the cpu rather than taking stats from a real cpu. And valgrind also slows down the program.

Working hours
-------------

* During GSoC I can work upto 30hrs a week.
* Before and after GSoC 20-25hrs a week.

* **Questions**
  - I can work 7-days a week. I would like to take a day off sometimes (not every week but here and there).

My patches to sympy
-------------------
* https://github.com/sympy/sympy/pull/29357

References
----------

https://pythonspeed.com/articles/consistent-benchmarking-in-ci/

https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/monitoring_and_managing_system_status_and_performance/getting-started-with-perf_monitoring-and-managing-system-status-and-performance

