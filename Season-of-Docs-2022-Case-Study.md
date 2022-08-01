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

SymPy's has extensive online documentation at https://docs.sympy.org/, but it
is not organized in a coherent way. The project aims to improve this
organization using the [Diátaxis Framework](https://diataxis.fr/).

## Proposal Abstract
<!-- A brief summary of your original organization proposal. Link to the proposal page on your project site, if possible. -->

Solving mathematical problems is a top interest of the SymPy community, and the existing documentation for them lacks basic information on that topic. According to the Google Search Console, for Google search terms that lead searchers to our documentation site, the second most popular term is “sympy solve”, exceeded by only “sympy”.

Currently, the vast majority of Google searches for “sympy solve” lead visitors to the API reference page for solvers. This page is very technical and long, and provides little high-level guidance on how to solve various types of math problems. Further, the SymPy documentation has few examples of how to programmatically extract information from results.

It is important for SymPy to address this deficiency because many visitors are likely unable to quickly learn how to use SymPy to solve their math problems.

Here is the [full proposal](Season-of-Docs-2022-Organization-Application).

## Project Description
### Creating the proposal
<!-- How did you come up with your Season of Docs proposal? What process did your organization use to decide on an idea? How did you solicit and incorporate feedback? -->

Solvers were tied for the top result of "what areas of SymPy do you feel are not documented well enough?" in a [survey of the community](https://www.sympy.org/sympy-docs-survey/). According to the Google Search Console, for Google search terms that lead searchers to our documentation site, the second most popular term is “sympy solve”, exceeded by only “sympy”. [Analysis of Google Search Console results](http://www.sympy.org/sympy-search-analytics/search-terms.html) revealed that the search terms involving solving could be grouped into categories such as _equation_ and _numerical_, and those categorized ranked by number of number of Google search impressions, providing a way to prioritize solving guides.  The project maintainers, and the invited technical writer, agreed this was an area of interest.

### Budget
<!-- Include a short section on your budget. How did you estimate the work? Were there any unexpected expenses? Did you end up spending less than the grant award? Did you have other funds outside of Season of Docs that you were able to use? -->

Our budget was straightforward:

|                            Budget item                            |  Amount  | Running Total | Notes/justifications |
|:-----------------------------------------------------------------:|:--------:|:-------------:|:--------------------:|
| Technical writer develops user-facing solving page and sub-pages. | 15000.00 | 15000.00      |                      |

TOTAL: 15000.00

*We decided that using the budget to hire a that a single writer would be most
effective. We did not have any unexpected expenses, did not spend less than
the grant award, and did not require the use of other funds outside of Season
of Docs.*

### Participants
<!-- Who worked on this project (use usernames if requested by participants)? How did you find and hire your technical writer? How did you find other volunteers or paid participants? What roles did they have? Did anyone drop out? What did you learn about recruiting, communication, and project management? -->

The technical writer was Jeremy Monat
([@bertiewooster](https://github.com/bertiewooster)). Project mentoring
was done by Aaron Meurer ([@asmeurer](https://github.com/asmeurer)), who is a
core contributor to SymPy and a project maintainer. We met every two weeks on a video call to discuss
the project.

### Timeline
<!-- Give a short overview of the timeline of your project (indicate estimated end date or intermediate milestones if project is ongoing). -->

April 2022 - May 2022: Planned, developed, and incorporated feedback on the solving landing (main) page.

July 2021: Initial categorization was implemented. The "getting started"
category was completed.

August 2021: The "contributor guide" section was completed.

September 2021: The "tutorials", "how-to guide", and "explanation" categories were completed.

October 2021: The "public API reference" section was started.

November 2021: The "public API reference" section was finished. Various small
pieces were completed. The "private API reference" section was started, but
was not able to be completed for the duration of the project..

### Results
<!-- What was created, updated, or otherwise changed? Include links to published documentation if available. Were there any deliverables in the proposal that did not get created? List those as well. -->

The final documentation organization can be currently found on the development
documentation website. https://docs.sympy.org/dev/index.html.

Two things were not completed in the project. The first was choosing a new
theme for the documentation. This was not done because it was considered lower
priority than the other tasks. The second was creating a new documentation
page for internal documentation. Work on this has been started
(https://github.com/sympy/sympy/pull/22444), however the full work for this
ended up being more technically challenging than initially anticipated.


### Metrics
<!-- What metrics did you choose to measure the success of the project? Were
you able to collect those metrics? Did the metrics correlate well or poorly
with the outcomes you wanted for the project? Did your metrics change since
your proposal? -->

The new documentation organization is not live yet. It is visible on the
development documentation site, but will not be on the main documentation site
until we do a release of SymPy. Our original plan was to run before and after
surveys, but we did not end up doing this. However, we are currently running a
more [general survey on
documentation](https://groups.google.com/g/sympy/c/sZM20TZt9z8) as part of a
separate project from Season of Docs. Since the new organization is not yet
live, the responses to this survey will all be based on the previous
organization. We can then perform followup once the new organization is live
to see if it has improved things.

Additionally, we will collect general feedback from the SymPy user community
on the new organization once it goes live.

### Analysis
<!-- What went well? What was unexpected? What hurdles or setbacks did you face? Do you consider your project successful? Why or why not? (If it's too early to tell, explain when you expect to be able to judge the success of your project.) -->

The project was planned out ahead of time and stayed mostly on schedule. Two
items were not completed: the new theme was considered lower priority, and the
internal documentation ended up having technical difficulties. The
organization itself was done successfully. The documentation is now organized
in a more coherent way, and it will be easier to add new resources such as
user guides and tutorials to the documentation by being able to place them in
logical locations in the organization. Previously, there was no clear place
for certain types of documentation, which somewhat hampered their ability to
be written.

As noted previously, it is still too early to tell how successful the project
will be in practice because the new organization is not yet live on the main
SymPy documentation page.

### Summary
<!-- In 2-4 paragraphs, summarize your project experience. Highlight what you learned, and what you would choose to do differently in the future. What advice would you give to other projects trying to solve a similar problem with documentation? -->

The project resulted in a reorganization of SymPy's online documentation
according to the Diátaxis Framework. Previously the documentation was not
organized in a coherent way at all. Now, every documentation page is placed in
one of four categories according to the framework. This also gives a location
for all new documentation that will be written.

For other projects, I would recommend being aware that any part of the
documentation that is automatically generated, such as automatic API
documentation, may have technical difficulities associated with it, which may
provide a challenge to your technical writer(s).

## Appendix
<!-- If you have other materials you'd like to link to (for example, if you created a contract for working with your technical writer that you'd like to share, or templates for your documentation project, or other open documentation resources, you can list and link them here). The Appendix is also a good place to list links to any documentation tools or resources you used, or a place to add thanks or acknowledgments that might not fit into the sections above. -->

Our documentation organization was based on the Diátaxis Framework: https://diataxis.fr/
