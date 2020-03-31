# **SymPy : Integrating helper solver with solveset**

***

## **You the person**
Please put this information at the top of your proposal.

Name:      Ayush Shukla  
Institute: Sardar Vallabhbhai National Institute of Technology (NIT) Surat, India    
Gmail:     ayu.svnit@gmail.com     
           ayush.shukla2999@gmail.com     
           u18ee078@eed.svnit.ac.in    
Github:    AyushGit123    
Gitter:    AyushGit123 (@AyushGit123)    
Timezone:  Indian Standard Time  (GMT+05:30 )    
Country:   India    


## You the programmer
I am sophomore undergraduate student currently pursuing B.Tech in Electrical engineering. I have a great interest in coding. Last summer I did internship at Linux World where I learned many Industry 4.0 technologies like BigData hadoop, Computer vision, Python, Docker, kubernetes, etc and I am now a Red Hat Certified System Administrator on Red Hat Linux 8.
I am a good programmer at Java since my school days and now I frequently use Python for most of the project. I am familiar with using "SymPy" because it has been a useful tool in some of my projects.

I am comfortable working on both Windows as well as Linux and use Jupyter and Spyder for working on Python, sometimes I also use visual studio depending upon the project.

I prefer working Pyhton because
1. Python language is developed under an OSI -approved open source license, which makes it free to use and distribute, including for commercial purposes.
2. It is capable of interacting with most other languages due to presence of numerous third party module
3. Python provides a large standard library, the reason why it is called "batteries-included".
 
What is your experience programming? Tell us about something you have created.

What is your experience with Python? What are your favorite features of Python that are lacking in most other common programming languages? What, in your opinion, is the most advanced Python language feature or standard library functionality that you have used?

What is your favorite feature of SymPy? Demonstrate it here with a cool example.

Have you ever used git or another version control system?

You and your project
Answer the following questions in your proposal:

What do you want to achieve?

What excites you about this project? Why did you choose it?

What qualifications do you have to implement your idea? For example, if you are implementing solvers for partial differential equations, what courses have you taken or books have you read on PDEs? Why are you suited to work on this project?

What have other people done on this idea? Has it been implemented before? (hint: it probably has) Are there any papers or blog posts about it?

How much time do you plan to invest in the project before, during, and after the Summer of Code? (we expect full time 40h/week during GSoC, but better make this explicit) If you plan to take any vacations over the summer, let us know about it here.

Please provide a schedule of how this time will be spent on sub-tasks of the project over the period of the summer. While this is only preliminary, we will use it to help monitor your progress throughout the program. Also understand that during the project you will issue weekly progress reports against that plan on your blog.

In planning your project, it is good to note where along the way you could formulate a pull request. These would be points where you can have a self contained and well documented and tested piece of functionality. Doing this at several points during the summer helps to keep branch merges reasonable and code reviews manageable. A big code dump at the end of the summer will likely be hard to review and merge before the project deadline.

Please do not verbatim copy text from the ideas page, or from other people's discussions about your project, but rewrite it in your own words. If you include any significant text or code from another source in your application, it must be accompanied with a proper citation. All papers or references that you use or plan to use must also be cited. Put all this in a "References" section at the bottom of your application. Copying text without citation is plagiarism and will result in your application being rejected.

You do not need to format your application as a question/answer format for the above questions, but we expect to see all of the above questions answered in your application somewhere.

Patch requirement
In addition to the written proposal, we require every GSoC applicant to write a patch and get it pushed into the main SymPy repo. Note: even if your project will primarily deal with another repo such as SymEngine or SymPy Live, you must have at least one patch in the main SymPy repo. Patches to those other repos are encouraged in addition to the one to SymPy, if your project will deal with them.

Please note that we take your patches to SymPy into strong consideration when reviewing your proposal. This is your best opportunity to prove to us that you are capable of doing what is in your proposal.

To do this:

Set up your platform to develop with SymPy (install git, clone https://github.com/sympy/sympy.git, execute tests). Our Development workflow will walk you through setting up git and lays out our preferred way of development. Please do not make your patches through the GitHub web editor. You will need to learn how to develop your code locally and use git for your project if it is accepted, so it is best to learn now. We will happily help you with git on Gitter. We expect most students will be new to git, so this is not an issue.

Create an account at GitHub and fork SymPy (https://github.com/sympy/sympy).

Find something in SymPy that doesn't work or needs improvement and send us a git patch fixing it. If you need inspiration, feel free to fix any issue from our easy to fix issues list. Note that you may often have better luck looking for older issues, that aren't on the first page of the search results. Aside from the issues, search for FIXME or TODO in the code. You can grep from the command line with git grep "TODO" . You could also search for NotImplementedErrors and XFAILs (an XFAIL test is a test that is currently failing. See if you can fix the code to make it not fail. Search the code for @XFAIL.). You could also play with SymPy and find something that needs fixing or that could be implemented, and do it.

Your patch must be code-related, not documentation (documentation fixes are welcome, but you must have at least one code related patch for the patch requirement). If your project will use a language other than Python (e.g., JavaScript), you should submit patches that use that language as well, so that we know that you know you are proficient in that language. However, for the patch requirement to be fulfilled, you must have at least one patch in SymPy itself.

The patch does not need to be related to your project to satisfy the requirement. You may wish to try to fix a bug in the code you would be working on, in order to start familiarizing yourself with it, but this is not part of the patch requirement.

Publish your patch for peer review by creating a pull request on GitHub. You must submit a patch that is successfully reviewed and merged in to be accepted. We do not consider applications without patches. This shows us that you know Python and that you are able to interact with the community. Furthermore, your patch must go through a GitHub pull request (as opposed to a patch file on an issue, for example), as this is not only the easiest way for us to review your code, but is also what we expect from a student working on a GSoC project.

Reviewers will request changes on your pull request. You should address these changes. The Travis CI will also automatically run the test suite whenever you push changes up. If there are any test failures, you should fix them before requesting a review. A pull request cannot be merged unless all the tests pass. You can run the tests yourself on your own computer (see the Development workflow).

In your application, please provide a brief summary of your contributions to SymPy so far, including unmerged work. This should be a list of pull request indicating if they are merged, closed, or still open. If you made significant contributions outside of one of your pull requests (e.g., reviewing some else's pull request), you may list that as well.

Please be patient with the reviewers. Due to GSoC, there are a lot of pull requests to review, and we may be slow to review the pull requests. Because of this, you do not have to have your request merged by the application deadline (though you should try to do it if you can!). But you do need to at least have one submitted by then. We will give priority to reviewing requests that are needed to satisfy patch requirements. It is up to you to respond to our feedback in a timely enough manner so that your patch gets merged before the acceptance deadline.