# Season of Docs 2022 Case Study -- _in progress_
<!-- Title -->
Organization: [SymPy](Google-Season-of-Docs)
Project: [Improving SymPy's Solvers Documentation](https://github.com/sympy/sympy/wiki/Season-of-Docs-2022-Organization-Application)
Organization Description: SymPy is a Python library for symbolic mathematics. It was started in 2005, and has grown into a full-featured computer algebra system (CAS), which is used by people from a wide variety of domains, including education, finance, engineering, and science. As a symbolic mathematics system, it is applicable to virtually every field of science.

<!-- Organization or Project: Org Name (link to your organization's Season of Docs page or site) -->

<!-- Organization Description: An elevator pitch that gives a brief overview of what your organization or project does. -->

<!-- Authors: optional: list authors of the case study; use usernames if requested -->

## Problem Statement
<!-- What problem were you trying to solve with new or improved documentation? -->

Solving mathematical problems is a top interest of the SymPy community, and the existing documentation for them lacks basic information on that topic.

## Proposal Abstract
<!-- A brief summary of your original organization proposal. Link to the proposal page on your project site, if possible. -->

According to the Google Search Console, for Google search terms that lead searchers to our documentation site, the second most popular term is “sympy solve”, exceeded by only “sympy”.

Currently, the vast majority of Google searches for “sympy solve” lead visitors to the [API reference page for solvers](https://docs.sympy.org/latest/tutorial/solvers.html). This page is very technical and long, and provides little high-level guidance on how to solve various types of math problems. Further, the SymPy documentation has few examples of how to programmatically extract information from results.

It is important for SymPy to address this deficiency because many visitors are likely unable to quickly learn how to use SymPy to solve their math problems.

Here is the [full proposal](Season-of-Docs-2022-Organization-Application).

## Project Description
### Creating the proposal
<!-- How did you come up with your Season of Docs proposal? What process did your organization use to decide on an idea? How did you solicit and incorporate feedback? -->

Solvers were tied for the top result of "what areas of SymPy do you feel are not documented well enough?" in a [survey of the community](https://www.sympy.org/sympy-docs-survey/). According to the Google Search Console, for Google search terms that lead searchers to our documentation site, the second most popular term is “sympy solve”, exceeded by only “sympy”. [Analysis of Google Search Console results](http://www.sympy.org/sympy-search-analytics/search-terms.html) revealed that the search terms involving solving could be grouped into categories such as _equation_ and _numerical_, and those categorized ranked by number of number of Google search impressions, providing a way to prioritize solving guides.  The project maintainers, and the invited technical writer, agreed this was an area of interest.

### Participants
<!-- Who worked on this project (use usernames if requested by participants)? How did you find and hire your technical writer? How did you find other volunteers or paid participants? What roles did they have? Did anyone drop out? What did you learn about recruiting, communication, and project management? -->

The technical writer was Jeremy Monat
([@bertiewooster](https://github.com/bertiewooster)). Project mentoring
was done by Aaron Meurer ([@asmeurer](https://github.com/asmeurer)), who is a
core contributor to SymPy and a project maintainer. We met every two weeks on a video call to discuss
the project. Aaron approached Jeremy based on Jeremy's previous documentation work with SymPy (contributing to the documentation four times to SymPy, and leading the selection of a new Sphinx documentation theme).

### Timeline
<!-- Give a short overview of the timeline of your project (indicate estimated end date or intermediate milestones if project is ongoing). -->

April 2022 - May 2022: Planned, developed, and incorporated feedback on the solving landing (main) page.

June 2022: Completed solving landing (main) page. Drafted and got feedback on first sub-page, solve an equation algebraically.

July 2022: Completed solve an equation algebraically page. Drafted and got feedback on solving guidance, and solve
- a system of equations algebraically
- numerically
- a system of inequalities algebraically

August 2022: Drafted and got feedback on solving matrix equations and ODE (ordinary differential equations).

September 2022: Drafted and got feedback on the last two new pages, solving polynomials and Diophantine equations.

October 2021: Added links to the solving guide from existing modules. Combined multiple types of solving (for example, system of equations, system of _linear_ equations, and system of _nonlinear_ equations) into one row in table on main page, and into one sub-page with an example of each (linear and nonlinear).

*November 2021: The "public API reference" section was finished. Various small
pieces were completed. The "private API reference" section was started, but
was not able to be completed for the duration of the project..*

### Results
<!-- What was created, updated, or otherwise changed? Include links to published documentation if available. Were there any deliverables in the proposal that did not get created? List those as well. -->

The up-to-date solving guides can be found on the [development
documentation website](https://docs.sympy.org/dev/guides/solving/index.html). 

_Things not completed_


## Metrics
<!-- What metrics did you choose to measure the success of the project? Were
you able to collect those metrics? Did the metrics correlate well or poorly
with the outcomes you wanted for the project? Did your metrics change since
your proposal? -->

In terms of helping SymPy users get to an easy-to-navigate page for solving, using Google Search Console we will measure the percent of searches for “sympy solve” which

- return the new solving page as the first result
- lead to the searcher clicking on the new solving page instead of another page on SymPy.

We also got constructive feedback on the new solving page from the SymPy community via the pull request process. 

In terms of content, we tracked the number of sub-pages created from the list of the types of solving needed based on priority. We created *number* of sub-pages, starting the most important (solve an equation algebraically, solve a system of equations algebraically, solve numerically, and solving guidance).

*Note: Not all content will be included in canonical version of docs until next version of SymPy released*

### Summary
<!-- In 2-4 paragraphs, summarize your project experience. Highlight what you learned, and what you would choose to do differently in the future. What advice would you give to other projects trying to solve a similar problem with documentation? -->

The project resulted in a [new section of SymPy's online documentation
for solving math problems](https://docs.sympy.org/dev/guides/solving/index.html). Previously the solving documentation did not provide high-level guidance on how to solve common math problems, was highly technical, and was not in a central location (it was on the API pages for the specific functions). The new solving documentation includes:
- the main page which provides examples in standard mathematical (rather than programming) format so visitors know which page to visit to solve their problem
- the solving guidance which provides tips on how to use SymPy relevant to many types of solving
- the sub-pages which provide alternatives to consider, guidance, ways to programmatically use the results, tradeoffs to consider, and the types of problems that cannot be solved in SymPy

For other projects, I would recommend keeping in mind that there may be significant feedback from the community on pull requests. As a result, when estimating the pace of work, the amount of time required per pull request is quite a bit more than simply drafting the page. Also, it is wise for the technical writer to have several pages up for review (as draft pull requests) simultaneously so they can make progress on several of them, rather than waiting to complete one page before starting another page. Realize that the amount of work also taxes the mentor (who typically reviews it), so that can present another limit on the amount of content that can be added in a time period. And because your pages will often be based on doctests (code snippets with commands and outputs that demonstrate how to use package functionality), use a system that works for you to develop them; I put [doctests in Jupyter Notebook files in a public repo](https://github.com/bertiewooster/sympy-SoD-code) so I could save, revise, and copy them, and so anyone else could access them.

If doing a project where there will be one main page and several similar sub-pages,
* Create a template for the sub-pages for consistency and speed
* Realize that there may be merge conflicts if sub-page pull requests affect the main page
* Because your pull requests may not be merged for a while, realize that you will need to go into your open pull requests to get content that you need in others
* Let your mentor know which pull requests are blockers, that is, you need them to be merged before you can complete another one (typically because the second pull request needs to link to the first)

Regarding project management, I would recommend the technical writer contact SymPy's sponsoring organization, NumFOCUS, as soon as the project is approved to get in place the contractor agreement to allow for timely transfer of funds from NumFOCUS (after they are received from Google) to the technical writer. Also, the technical writer should develop a metric to track their progress and check it against the time elapsed in the Season of Docs period. In [SymPy 2022 Season of Docs progress tracker Google Sheet](https://docs.google.com/spreadsheets/d/1p45JygXxqnF45dfXBCqZzq4oPcLpR8Ot6r4CbfvYKEg/edit?usp=sharing), I estimated that each new page was one unit of work, then estimated my progress on each page. For example, if I completed drafting the page, that might be 0.7 (70% complete); if I had addressed all existing comments and anticipating few or none until the pull request would be merged, that might be 0.9.

In terms of tracking external metrics such as Google Search Console data, realize that your changes will not go live to the [canonical documentation site](https://docs.sympy.org/latest) (not the [dev site](https://docs.sympy.org/dev)) until a release of SymPy, so it may be months between when your content is merged and when it goes live.