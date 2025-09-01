# FLINT-Backed Multivariate Polynomials in SymPy

The goal of this project was to introduce FLINT-backed multivariate polynomial support into SymPy through the python-flint interface. Until now, SymPy had a FLINT-based backend only for dense univariate polynomials over ℤ, ℚ, and finite field coefficient domains through the `DUP_Flint` class. Equivalent functionality for multivariate polynomials is missing.

Since multivariate polynomial operations are _tentatively_ more prominent and crucial to SymPy’s computational framework, using FLINT’s optimized C routines can bring significant improvements in speed and efficiency. This project intended to extend SymPy’s polynomial framework to handle multivariate cases with FLINT, providing a faster backend and strengthening SymPy’s arsenal of functionalities pertaining to symbolic math.

In a very broad sense, this project is supposed to have two phases:

- **Phase 1**: Implementing FLINT backed sparse polynomials
- **Phase 2**: Implementing FLINT backed dense polynomials

---

## Phase 1: Sparse Polynomials

In SymPy, pure Python sparse multivariate polynomials and their rings are implemented in [sympy/polys/rings.py](https://github.com/sympy/sympy/blob/master/sympy/polys/rings.py). The `PolyRing` class represents multivariate distributed polynomial rings, and the `PolyElement` class represents the elements of these rings i.e. the sparse multivariate polynomials themselves.

### The approach in this phase was to restructure these classes into superclasses, and then create two sets of subclasses:

- **Pure Python**: `PyPolyRing` and `PyPolyElement` (retain existing code and functionality)

- **FLINT-backed**: `FPolyRing` and `FPolyElement` (use `python-flint`’s fmpz_mpoly and fmpq_mpoly)
```mermaid
classDiagram
    class PolyRing {
        <<abstract>>
        +domain
        +symbols
        +order
        +ring operations
        +...
    }
    
    class PyPolyRing{
        +Pure Python Impplementation
        +Existing functionality    
    }

    class FPolyRing{
        +FLINT-backed
        +fmpz_mpoly_ctx / fmpq_mpoly_ctx

    }
    
    class PolyElement {
        <<abstract>>
        +ring
        +all poly operations
        +...    
    }
    
    class PyPolyElement{
        +Pure Python operations
        +dict based storage
    }
    
    class FPolyElement{
        +FLINT-backed operations
        +fmpz_mpoly / fmpq_mpoly
        +python-flint objects based storage
    }
    
    %% Inheritance relationships
    PolyRing <|-- PyPolyRing
    PolyRing <|-- FPolyRing
    PolyElement <|-- PyPolyElement
    PolyElement <|-- FPolyElement
    
    %% Composition/Reference relationships
    PyPolyRing ..> PyPolyElement : creates
    FPolyRing ..> FPolyElement : creates
    
    %% Notes for delegation logic
    note for PolyRing "Base class delegates to child classes
    based on python-flint availability
    and coefficient domain"
    
    note for FPolyRing "Used when python-flint is available
    and coefficient domain is compatible"
    
    note for PyPolyRing "Fallback implementation when FPolyRing is not suitable"
```

Which version is used depends on the environment. If the user's environment has `python-flint` installed and the coefficient domain they are building the polynomial ring upon is ℤ or ℚ, SymPy delegates to the FLINT-backed versions. Otherwise, the pure Python versions are used:

```mermaid
flowchart TD
    A[Create PolyRing] --> B{python-flint installed?}
    B -->|No| C[Use PyPolyRing/PyPolyElement]
    B -->|Yes| D{Domain is ℤ or ℚ?}
    D -->|No| C
    D -->|Yes| E[Use FPolyRing/FPolyElement]
    
    E --> F[FLINT Backend]
    C --> G[Pure Python Backend]
    
    style E fill:#546e7a,stroke:#cfd8dc,stroke-width:1px,color:#ffffff
    style F fill:#546e7a,stroke:#cfd8dc,stroke-width:1px,color:#ffffff
```

### This phase was the _more challenging_ of the two for, in my opinion, two main reasons:

* The code in `rings.py` _**didn't**_ have its interfacing and implementation specific logic separated across the `PolyRing` and `PolyElement` classes.

* The code in `rings.py` _**wasn't**_ well typed; Various methods lack the tightness in return types and the parameter types.

---

## Phase 2: Dense Polynomials

Dense multivariate polynomials in SymPy are implemented in [sympy/polys/polyclasses.py](https://github.com/sympy/sympy/blob/master/sympy/polys/polyclasses.py) through the `DMP_Python` subclass of the abstract superclass `DMP`. The same superclass also serves as the parent of `DUP_Flint`, which provides a FLINT-backed univariate dense implementation.

The task in this phase was to add a new subclass, `DMP_Flint`. This class will mirror the functionality of `DMP_Python`, but using FLINT as its backend. For the most important operations, the FLINT backend will be implemented directly, while for functions not yet exposed in python-flint, a bootstrap approach will be used converting back and forth between the Python and FLINT-backed versions.

This phase is supposedly more straightforward than the first, because the integration of `DUP_Flint` has already established a clear separation between interface and implementation specific logic. This part of the codebase is therefore better prepared to accommodate the new FLINT-backed multivariate dense subclass unlike the sparse polynomials(and their rings).

```mermaid
classDiagram
    class DMP {
        <<abstract>>
        +rep : list
        +domain
        +add()
        +mul()
        +div()
        +gcd(), etc...
        +all poly operations
    }
    
    class DUP_Flint {
        +Univariate FLINT backend
        +Existing implementation
        +fmpz_poly / fmpq_poly
    }
    
    class DMP_Python {
        +Multivariate Pure Python
        +List-based representation
    }
    
    class DMP_Flint {
        +Multivariate FLINT backend
        +NEW IMPLEMENTATION
        +fmpz_mpoly / fmpq_mpoly
    }
    
    DMP <|-- DUP_Flint
    DMP <|-- DMP_Python
    DMP <|-- DMP_Flint
    
    style DMP_Flint stroke:#000,stroke-width:2px
```

The constructor of `DMP` will continue deciding which backend to choose from.

---

```mermaid
graph TD
    A[FLINT-Backed Multivariate Polynomials in SymPy] --> B[Phase 1: Sparse Polynomials]
    A --> C[Phase 2: Dense Polynomials]
    
    B --> D[Challenge: Mixed Interface/Implementation Logic]
    B --> E[Challenge: Poor Type Annotations]
    B --> F[Solution: Restructure into Super-n-Subclasses]
    
    F --> G[Pure Python: PyPolyRing & PyPolyElement]
    F --> H[FLINT-backed: FPolyRing & FPolyElement]
    
    C --> I[Add DMP_Flint subclass]
    C --> J[Mirror DMP_Python functionality]
    C --> K[Use existing DUP_Flint pattern]
    
    style B fill:#ffcccc,color:#000
    style C fill:#ccffcc,color:#000
    style D fill:#ffe6cc,color:#000
    style E fill:#ffe6cc,color:#000
```

---
## Contributions in the GSoC Coding Period

We began the project with Phase 1, which was expected to be the _more challenging_ part. The order of phases was flexible, but starting here made sense to me because a solid cleanup of the existing codebase was necessary before introducing the FLINT-backed subclasses.

A considerable amount of time was devoted to restructuring `rings.py` in order to separate interface logic from implementation details. Instead of jumping directly into new subclasses, we rather worked on this separation to prepare the ground for integration. We've spent the majority of coding period trying to achieve this state for the codebase where it is ready to welcome multiple backends for Phase 1.

To exemplify what I mean by _**separating interface logic from implementation logic**_ we can take the example of the method `PolyElement.__add__`:

Originally, the `__add__` method in the `PolyElement` class looked like this (excerpted for illustration):

```python
def __add__(p1, p2):
    if not p2:
        return p1.copy()
    ring = p1.ring
    if ring.is_element(p2):
        p = p1.copy()
        get = p.get
        zero = ring.domain.zero
        for k, v in p2.items():
            v = get(k, zero) + v
            if v:
                p[k] = v
            else:
                del p[k]
        return p
    elif isinstance(p2, PolyElement):
        if isinstance(ring.domain, PolynomialRing) and ring.domain.ring == p2.ring:
            pass
        elif isinstance(p2.ring.domain, PolynomialRing) and p2.ring.domain.ring == ring:
            return p2.__radd__(p1)
        else:
            return NotImplemented

    try:
        cp2 = ring.domain_new(p2)
    except CoercionFailed:
        return NotImplemented
    else:
        p = p1.copy()
        if not cp2:
            return p
        zm = ring.zero_monom
        if zm not in p1.keys():
            p[zm] = cp2
        else:
            if p2 == -p[zm]:
                del p[zm]
            else:
                p[zm] += cp2
        return p
```

This method added two polynomials, but it mixed responsibilities:

- **Interface tasks** such as type checking, ring validation, error handling, and fallbacks

- **Implementation tasks** such as actually adding polynomial terms or combining coefficients with ground elements

This mixing made the code difficult to extend and adapt for multiple backends.
To address this, we split the logic into a parent method and two helper methods:

* **`__add__`**: the parent method, responsible only for the “awkward” tasks such as type checking, domain compatibility checks, and error handling.

* **`_add`**: a helper for adding two `PolyElement` objects.

* **`_add_ground`**: a helper for adding a ground element to a polynomial.

This is how the code looks like then:

```python
def __add__(p1, p2):
    if not p2:
        return p1.copy()

    ring = p1.ring

    if isinstance(p2, PolyElement):
        if p2.ring == ring:
            return p1._add(p2)
        elif isinstance(ring.domain, PolynomialRing) and ring.domain.ring == p2.ring:
            return p1._add_ground(p2)
        elif isinstance(p2.ring.domain, PolynomialRing) and p2.ring.domain.ring == ring:
            return p2._add_ground(p1)
        else:
            return NotImplemented

    try:
        cp2 = ring.domain_new(p2)
    except CoercionFailed:
        return NotImplemented
    else:
        return p1._add_ground(cp2)

def _add_ground(p1, cp2):
    p = p1.copy()
    if not cp2:
        return p
    ring = p1.ring
    zm = ring.zero_monom
    v = p1.get(zm, ring.domain.zero) + cp2
    if v:
        p[zm] = v
    else:
        del p[zm]
    return p

def _add(p1, p2):
    p = p1.copy()
    get = p.get
    zero = p1.ring.domain.zero
    for k, v in p2.items():
        v = get(k, zero) + v
        if v:
            p[k] = v
        else:
            del p[k]
    return p
```
**For this task, we worked on [PR-28119](https://github.com/sympy/sympy/pull/28119)**
. The key contributions were:

- Applied the interface–implementation split consistently across the code of `PolyRing` and `PolyElement`.

- Upped test coverage to nearly 100 percent, ensuring every line in `rings.py` through tests and that the rather huge refactor did not silently break functionality.

- Redesigned some methods that were originally inefficiently implemented.

As a result of this work, the code in `rings.py` was majorly refactored. This restructuring makes it possible to support multiple backends more naturally. The superclasses will now handle all the “awkward” interfacing tasks such as type checking, error handling, and fallbacks, while the subclasses will deal only with the implementation-specific logic of polynomial operations.

Another important goal achieved through this refactor was tighter type handling. By ensuring that helper functions return more definite types, we avoided the earlier pattern where a single method would mix multiple responsibilities and return behaviors.

To illustrate, in the example case of addition method I gave above, in the future now:

- The superclass `PolyElement` will implement the dunder method `__add__`.

- The subclasses (`PyPolyElement` and `FPolyElement`) will override the `_add` and `_add_ground` methods according to their respective backends (pure Python or FLINT).

**After completing [PR-28119](https://github.com/sympy/sympy/pull/28119), **we opened a follow-up pull request [PR-28201](https://github.com/sympy/sympy/pull/28201)** to clean up the changes introduced by the large refactor. The main goals were to**:

- Clean up areas of the refactor where the splits between interface and implementation could still be improved.

- Refine the structure and formatting of tests.

- Expand test coverage even further, pushing it even closer to 100% coverage.

- Fix bugs that surfaced as a result of the restructuring.


Once the earlier refactors were complete, **we revisited [PR-28110](https://github.com/sympy/sympy/pull/28110)**
**, which I had opened at the very start of the project. This PR was originally meant to refine and fully implement the prototypes of the FLINT subclasses I had outlined in my [project proposal](https://docs.google.com/document/d/1CXfE6PhIbnOK1l3RV5gLXHUycvdHvfUNf_g0bX6R8Zs)**
. However, the first attempt did far too many things in a single place, making it unmanageable both for me locally and for the reviewers. So we paused it and instead focused on [PR-28119](https://github.com/sympy/sympy/pull/28119) and its follow-up([PR-28201](https://github.com/sympy/sympy/pull/28201)).

After [PR-28119](https://github.com/sympy/sympy/pull/28119) and [PR-28201](https://github.com/sympy/sympy/pull/28201) were merged (which separated interface and implementation logic), we returned to [PR-28110](https://github.com/sympy/sympy/pull/28110) and rebased it onto the latest master. This PR ended up being the most time-intensive part of the coding period. Sequentially, this is how it evolved:

**1. Abstract base classes**:

Converted both `PolyRing` and `PolyElement` into abstract base classes. These retained the interfacing logic that had been separated in earlier PRs, while their Python-specific subclasses (`PyPolyRing` and `PyPolyElement`) were made responsible for overriding the implementation logic.

**2. FLINT subclasses**:

Implemented the FLINT-based subclasses:

  *  `FPolyRing` built the corresponding `flint_ctx` (context objects in python-flint analogous to rings in SymPy) depending on the coefficient domain: `fmpz_mpoly_ctx` for integers and `fmpq_mpoly_ctx` for rationals.

  *  `FPolyElement` used FLINT polynomials to store data depending on the context used by the respective `FPolyRing` (`fmpz_mpoly` for integers and `fmpq_mpoly` for rationals).

**3. Bootstrapping FPolyElement**:

The initial plan was to bootstrap FPolyElement:

  * Store polynomials in FLINT data structures(`fmpz_mpoly` and `fmpq_mpoly`).

  * For operations, temporarily convert to `PyPolyElement`, perform the operation, and then convert back to an `FPolyElement`.

**4. First attempt**:

I managed to bootstrap `FPolyElement`, but my first attempt lacked a methodical approach. Wrong types leaked into the wrong places, and this caused rippling test failures across the codebase. My mentor encouraged me to treat this as a valuable learning point and restart the process with the insights gained from the first go at this.

**5. Second attempt**:

The second attempt was much cleaner, with extensive type checking. This time the bootstrapped version worked as expected and the codebase was stable. However, I realized I was still “working around” or in other words "masking" the wrong-type leakage by handling cases individually, rather than actually uprooting the underlying issue.

**6. Opportunity for type annotations**:

Around this point, we decided that a complete type annotation of rings.py would be highly beneficial. This had become feasible thanks to one of my mentor’s PRs, which made it possible to parametrize polynomial and polynomial ring classes through domain elements. The code was never well typed to begin with and clearly the type annotations were seeming helpful here given the last two attempts at bootstrapping. Type annotations will help us spot out a wrong type leaking into the wrong place right at the bug's inception instead of several calls down the stack. 

**7. Shifting focus**:

With that in mind, we decided to hold off [PR-28110](https://github.com/sympy/sympy/pull/28110) in its bootstrapped but imperfect state. Instead, I opened my final PR of the coding period: [PR-28310](https://github.com/sympy/sympy/pull/28310)
, which focused on adding complete type annotations to `PolyRing` and `PolyElement`.

---

**We then moved on to [PR-28310](https://github.com/sympy/sympy/pull/28310?utm_source=chatgpt.com)**
**, which focused on adding complete type annotations to `rings.py`.** By the time of drafting this report, most of the code has been annotated, and the pull request is under review. The remaining work is to address review comments before it can be merged.

My mentor has also co-authored this PR, contributing type annotations to about half of the compatibility interface class `IPolys`. With this step, we are much closer to having a fully type-annotated polynomial rings module, which will help prevent type leakage issues and make the code tighter with types, resolving the leakage issues caused by loosely typed code originally.

---

## Side Quests: Fixes and Enhancements Along the Way

While navigating a codebase as large and intricate as SymPy’s polynomial rings module, it was natural and honestly expected, to stumble upon hidden bugs and underlying design issues. Our approach was to isolate such fixes and improvements into smaller, focused PRs whenever possible, so they wouldn’t get buried under the larger project work. Although I must, some enhancements still found their way into the main PRs when it made sense to tackle them there.

Here are some of the smaller PRs opened during the coding period isolating fixes and enhancements:

* **[PR-28187](https://github.com/sympy/sympy/pull/28187)**
 – Removed an unreachable branch in the polynomial division method (`PolyElement.div`).

* **[PR-28119](https://github.com/sympy/sympy/pull/28119)**
 – Besides splitting interface/implementation logic, this also fixed a bug in the cofactors method (`PolyElement.cofactors`).

* **[PR-28207](https://github.com/sympy/sympy/pull/28207)**
 – Refactored `PolyRing.index` to restrict parameters to only nonnegative integers, a design suggestion I had made earlier in SymPy too.

* **[PR-28297](https://github.com/sympy/sympy/pull/28297)**
 – Fixed bugs in the `ring_series` module, which is closely related to `rings.py`.

* **[PR-28298](https://github.com/sympy/sympy/pull/28298)**
 – Corrected the right-hand-side multiplication dunder (`__rmul__`) for `PolyElement` to use `domain_new` instead of the previously used `ring_new`.

Performance Enhancements Inside Main PRs

Some improvements were made directly within the mainline PRs. For instance, in [PR-28119](https://github.com/sympy/sympy/issues/28119?utm_source=chatgpt.com)
 we reworked PolyElement.evaluate and PolyElement.subs. Both functions were originally recursive, loosely typed, and inefficient, relying heavily on repeated calls to expensive operations like `drop`.

By restructuring the logic during the interface/implementation split, we made these methods more direct and efficient. **As a result, both `evaluate` and `subs` now run on average _2–3× faster_**. Given that `evaluate` is invoked hundreds of times dynamically across the codebase and `subs` thousands of times, this change is amiable enhancement.

---

## Post GSoC: What's next?

Since a good chunk of our time went into cleaning up the codebase and preparing it for FLINT-backend integration for sparse polynomials, the actual FLINT classes haven’t yet been fully implemented or integrated. So far, we’ve only worked with prototypes from my [project proposal](https://docs.google.com/document/d/1CXfE6PhIbnOK1l3RV5gLXHUycvdHvfUNf_g0bX6R8Zs).

Our next steps are clear:

- Once the type annotation work in `rings.py` is wrapped up, we’ll resume the effort we began in [PR-28110](https://github.com/sympy/sympy/pull/28110). The goal is to build a leak-proof, bootstrapped version of the FLINT-backed classes with the full superclass–subclass hierarchy in place. I expect we’ll encounter more opportunities to apply the interface–implementation split as we move forward.  

- After that, we’ll gradually start removing conversions and replacing them with native FLINT-backed functionality wherever possible.  

- The next big milestone is dense polynomials in `polyclasses.py`, which are waiting for the same integration. Hopefully, this phase will be more straightforward than the first.  

- From the beginning, this initiative aimed to support polynomials over the ℤ and ℚ coefficient domains. But in the long run, we also want to extend it to finite field domains (`FF`), for both sparse and dense multivariate polynomials.  

- Beyond SymPy territory itself, there’s plenty of work to be done in [python-flint](https://github.com/flintlib/python-flint/). Many functionalities that SymPy needs aren’t exposed by `python-flint` **_yet_**, which inevitably makes us rely on bootstrapping in the meantime. A good step would be to create a single place (likely an issue in the `python-flint` repo) listing these missing functionalities. I will hopefully do that. That way, contributors can pick them up and help expose them. With the library recently back under more active maintenance, this is the perfect time for such collaboration.

---

## TLDR

### Project Goal
Integrate FLINT's optimized C routines for multivariate polynomial operations into SymPy to significantly improve performance beyond the existing univariate-only support.

### What We Accomplished

#### Major Codebase Restructuring in The `rings.py` module
- **Separated interface logic from implementation** across the entire `rings.py` module (~3000+ lines)
- Split monolithic methods into clean superclass (interface) + subclass (implementation) patterns
- Achieved **~100% test coverage** ensuring no functionality was broken during refactor

#### Foundation for Multiple Backends **[WIP]**  
- Convert `PolyRing` and `PolyElement` into abstract base classes
- Created framework for both Pure Python (`PyPolyRing`/`PyPolyElement`) and FLINT-backed (`FPolyRing`/`FPolyElement`) implementations for sparse multivariate polynomial rings and polynomials
- Establish automatic backend selection based on user environment and coefficient domains

#### Performance Improvements
- Eg.: **2-3x faster** `evaluate` and `subs` operations through algorithmic improvements
- These methods are called hundreds-to-thousands of times across SymPy
- etc...

#### Type Safety
- Added type annotations to polynomial rings module
- Fixed multiple hidden bugs discovered during refactoring
- Eliminated unreachable code branches and design inconsistencies

### Current Status
- **Phase 1 (Sparse Polynomials)**: Codebase restructured in preparation for FLINT-backend integration, FLINT classes prototyped
- **Phase 2 (Dense Polynomials)**: Not yet started, but foundation and prototype is ready
- **Integration**: Bootstrapped FLINT implementation working but needs refinement
- **Type Annotations** to be completed and merged soon 

### Key PRs
- [PR-28119](https://github.com/sympy/sympy/pull/28119) - Major refactor separating interface/implementation
- [PR-28110](https://github.com/sympy/sympy/pull/28110) - FLINT-backed classes (in progress)
- [PR-28310](https://github.com/sympy/sympy/pull/28310) - Type annotations (under review)

#### Side Quest PRs (Bug Fixes & Enhancements)
- [PR-28187](https://github.com/sympy/sympy/pull/28187) - Removed unreachable branch in polynomial division
- [PR-28201](https://github.com/sympy/sympy/pull/28201) - Clean-up follow-up to major refactor
- [PR-28207](https://github.com/sympy/sympy/pull/28207) - Restricted `PolyRing.index` to non-negative integers
- [PR-28297](https://github.com/sympy/sympy/pull/28297) - Fixed bugs in `ring_series` module
- [PR-28298](https://github.com/sympy/sympy/pull/28298) - Corrected `__rmul__` to use `domain_new` instead of `ring_new`

### What's Next
1. Complete leak-proof FLINT implementation for sparse polynomials
2. Implement native FLINT operations (reduce bootstrapping)
3. Extend to dense polynomials (`polyclasses.py`)
4. Add finite field(`FF`) domain support
5. Collaborate with [python-flint](https://github.com/flintlib/python-flint/) to enlist and expose missing functionalities

---

## Acknowledgments

First of all, I want to thank my main mentor [Oscar Benjamin](https://github.com/oscarbenjamin) for the continuous support, weekly meet ups, extensive reviews, great discussions, major lessons and mostly for being so patient with me at each turn. I am genuinely grateful for all the great things I learned and understood under Oscar's guidance. Thanks a lot once again to Oscar. I have worked for SymPy under Oscar's review much before GSoC even started, and now I sincerely hope to keep working under their lead even post-GSoC

I would extend my gratitude to my backup mentors [Aaron Meurer](https://github.com/asmeurer) and [Francesco Bonazzi](https://github.com/Upabjojr) for being present behind the curtains, available for whenever me, the mentee, would be in need. 

A huge thanks as well to the SymPy community for keeping the project such a welcoming open-source space.


