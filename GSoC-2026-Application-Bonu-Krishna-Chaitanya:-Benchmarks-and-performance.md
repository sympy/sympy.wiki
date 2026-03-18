About meeeee
--------------

* Bonu Krishna Chaitanya

* Bio

  - I am currently pursuing my bachelor's degree in computer science and engineering.
  - Started my programming career with python and have use many python packages like NumPy, pandas, PyTorch, django, etc.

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


What I propose to do
--------------------
* Benching in CI has a major issue i.e. the noise from the cloud systems. This noise mainly comes due to resources and hardware shared b/w the systems, and we can't control it (unless we have a dedicated system of our own).
* So, we need to setup a new dedicated machine to run the benchmarks. And probably we need to tune the system so that noise becomes negligible.
* Currently not all the benchmarks reside in the sympy_benchmarks repo, some still exist in the main sympy repo. we need to move them to the benchmarks repo.
* Add functionality to the current existing bots regarding performance regressions.
* I don't think using asv is a good idea it is still in its 0.x version. We can use pyperf to make up for it, but I wonder what the community's take is.

Other Ideas
-----------
Note: All of these ideas are from blogs/articles.

* Using Linux `perf` command. perf is a tool that provides details of hardware and software events of a program like cache hits, misses, number of instructions executed etc. But unfortunately, GitHub actions runners doesn't support giving perf events.

* Using valgrind. valgrind internally provides cachegrind which outputs the instruction count taken by the program to execute completely. But still the above-mentioned perf command gives a much clearer version of the CPU events as the perf command directly interacts with the kernel. cachegrind simulates the cpu rather than taking stats from a real cpu. And valgrind also slows down the program.


Patch requirement
-----------------

In addition to the written proposal, we require every GSoC applicant to write
a patch and get it pushed into the main SymPy repo. Note: even if your project
will primarily deal with another repo such as SymEngine or SymPy Live, you
must have at least one patch in the [main SymPy
repo](https://github.com/sympy/sympy). Patches to those other repos are
encouraged in addition to the one to SymPy, if your project will deal with
them.

Please note that we take your patches to SymPy into strong consideration when
reviewing your proposal. This is your best opportunity to prove to us that you
are capable of doing what is in your proposal.

To do this:

* Set up your platform to develop with SymPy (install git, clone
  https://github.com/sympy/sympy.git, execute tests). Our
  [[Development workflow]] will walk you through setting up git and lays out
  our preferred way of development. Please do not make your patches through
  the GitHub web editor. You will need to learn how to develop your code
  locally and use git for your project if it is accepted, so it is best to
  learn now. We will happily help you with git on
  [Gitter](https://gitter.im/sympy/sympy). We expect most students will be new
  to git, so this is not an issue.

* Create an account at GitHub and fork SymPy (https://github.com/sympy/sympy).

* Find something in SymPy that doesn't work or needs improvement and send us a
  git patch fixing it. If you need inspiration, feel free to fix any issue
  from our [easy to fix issues
  list](https://github.com/sympy/sympy/issues?q=is%3Aissue+is%3Aopen+label%3A%22Easy+to+Fix%22).
  Note that you may often have better luck looking for older issues, that
  aren't on the first page of the search results. Aside from the issues,
  search for `FIXME` or `TODO` in the code. You can grep from the command line
  with `git grep "TODO"` . You could also search for `NotImplementedError`s
  and `XFAIL`s (an `XFAIL` test is a test that is currently failing. See if
  you can fix the code to make it not fail. Search the code for `@XFAIL`.).
  You could also play with SymPy and find something that needs fixing or that
  could be implemented, and do it.

* Your patch must be code-related, not documentation (documentation fixes are
  welcome, but you must have at least one code related patch for the patch
  requirement). If your project will use a language other than Python (e.g.,
  JavaScript), you should submit patches that use that language as well, so
  that we know that you know you are proficient in that language. **However,
  for the patch requirement to be fulfilled, you must have at least one patch
  in SymPy itself.**

* The patch does not need to be related to your project to satisfy the requirement. You may wish to try to fix a bug in the code you would be working on, in order to start familiarizing yourself with it, but this is not part of the patch requirement.

* Publish your patch for peer review by creating a pull request on GitHub.
  You must submit a patch that is successfully reviewed and merged in to be
  accepted. We do not consider applications without patches. This shows us that
  you know Python and that you are able to interact with the community.
  Furthermore, your patch must go through a GitHub pull request (as opposed to
  a patch file on an issue, for example), as this is not only the easiest way
  for us to review your code, but is also what we expect from a student working
  on a GSoC project.

* Reviewers will request changes on your pull request. You should address
  these changes. The Travis CI will also automatically run the test suite
  whenever you push changes up. If there are any test failures, you should fix
  them before requesting a review. A pull request cannot be merged unless all
  the tests pass. You can run the tests yourself on your own computer (see the
  [[Development workflow]]).

* **In your application, please provide a brief summary of your contributions to
  SymPy so far, including unmerged work. This should be a list of pull request indicating if they are merged, closed, or still open.** If you made significant contributions outside of one of your pull requests (e.g., reviewing some else's pull request), you may list that as well.

* Please be patient with the reviewers. Due to GSoC, there are a lot of pull
  requests to review, and we may be slow to review the pull requests. Because
  of this, you do not have to have your request merged by the application
  deadline (though you should try to do it if you can!). But you do need to at
  least have one submitted by then. We will give priority to reviewing
  requests that are needed to satisfy patch requirements. It is up to you to
  respond to our feedback in a timely enough manner so that your patch gets
  merged before the acceptance deadline.

References
----------

https://pythonspeed.com/articles/consistent-benchmarking-in-ci/

https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/monitoring_and_managing_system_status_and_performance/getting-started-with-perf_monitoring-and-managing-system-status-and-performance

