## About Me

Hello I am Sujal, a 3rd year undergraduate student in IIT Madras majoring in Artificial Intelligence and Data Analytics.

## Project Overview

The purpose of this project was to make SymPy's assumptions system faster, more reliable and easier to test, in a way enhancing the whole assumptions system. The proposal sat across that `ask` depends on: the SAT solver (`dpll2`), the theory solvers attached to it (`lra_theory`, and the EUF solver added in 2025), and the query layer built on top of them (`ask`, `satask`, `lra_satask` and the recursive handlers). The initial proposal can be found here: [GSoC 2026 Proposal](https://github.com/SujalKumar06/GSoC-2026-Proposal-for-SymPy).

Anyways the work differed from my initial proposal and focused more on making the assumptions system more test-robust and increasing the speed for the assumptions system. I have listed the work I did over my GSoC period below. Most of my period in GSoC was utilised in implementing things rather than researching over things. I also ended up finding existing bugs for which I opened issues for.


## Pre-GSoC and during GSoC
I had been contributing to the assumptions system for a while before GSoC started, and the hardest part early on was simply the size of the codebase. A few things I would pass on to anyone starting out. Learn to use a debugger, stepping through an error tells you in a minute what an hour of reading the code might not. Do not try to understand all of the codebase, stay in the module you are working on and treat the rest as a black box until you have a reason to open it. And ask questions early, I was hesitant to ask both before and during the project, and a few of the things I got stuck on would have been a short conversation instead.

## My Contributions

### LRA theory solver

#### 1. Implemented backtracking in `lra_theory`

[PR #29806](https://github.com/sympy/sympy/pull/29806), added backtracking to `lra_theory`. SymPy's LRA solver implements the simplex procedure described by Dutertre and de Moura in [A Fast Linear-Arithmetic Solver for DPLL(T)](https://link.springer.com/chapter/10.1007/11817963_11), but it was missing the half of that algorithm that makes it usable inside a DPLL(T) loop: bounds could only ever be asserted, never retracted (`backtracking`). This was follow up to the addition of `lra_theory` solver that was added by [TiloRC](https://github.com/TiloRC) in his [GSoC'23 Project](https://github.com/sympy/sympy/wiki/GSoC-2023-Report-Tilo-Reneau%E2%80%90Cardoso:-Improving-Relational-Assumptions-in-SymPy%E2%80%99s-New-Assumptions)



`_assert_bound` now pushes the bound it is about to replace onto a `bound_history` stack, and `check()` keeps a snapshot of the last assignment it certified as consistent. `backtrack()` pops that stack and puts the bound and the assignment back. Tests were added in `test_lra_theory.py`.

#### 2. Integration of backtracking in `dpll2.py`

With `backtrack()` available on the theory solver, [PR #29906](https://github.com/sympy/sympy/pull/29906) wires it into `dpll2`, so that when the SAT solver undoes a decision the LRA solver is unwound in step with it instead of being thrown away and rebuilt.

The main chhallenge in the PR was how to update things without deviating a lot from the original implementation so `backtracking` is just another optimisation rather than updating the whole `dpll2` and `lra_theory` structure. A bunch of reviews were on the implementation and readability of the written code.

This PR also added a new class named `BoundLevel` and a few more functions in `lra_theory.py`. A `BoundLevel` groups together the bound updates made while one decision level of the SAT solver was current, keeping the previous bound and its literal so each of them can be undone. `push_level()` opens a level when the SAT solver makes a decision, `pop_level()` undoes everything in that level when it backtracks.
### SMT-LIB support

#### 1. Implemented an SMT-LIB parser

SymPy had a SMT-LIB printer but not a parser, which meant its solvers could only ever be measured on problems that SymPy itself had generated. [PR #29928](https://github.com/sympy/sympy/pull/29928) added a parser for SMT-LIB v2.

The first attempt, [PR #29844](https://github.com/sympy/sympy/pull/29844), was a tokenizer that grouped tokens into nested S-expressions with a stack and moved them through `transform_*` methods, using [pySMT's parser](https://github.com/pysmt/pysmt/blob/master/pysmt/smtlib/parser/parser.py) and the [SMT-LIB 2.7 standard](https://smt-lib.org/papers/smt-lib-reference-v2.7-r2025-07-07.pdf) as references. The PR was then closed in favour of a rewrite, since review asked for the syntax to live in a `lark` grammar file rather than a hand written tokenizer, leaving only a transformer to turn the resulting AST into SymPy expressions.


Much of the parser was generated with an LLM, so reading the code was never going to be enough to trust it. It was validated by different ways like parsing standard benchmark files, running the resulting SymPy expressions through z3 and checking the answer agreed with z3's own, over 18 files from `QF_LRA`, 4 from `QF_UF` and 3 smaller files, with no failures. Unit tests in `test_smtlib_parser.py` bring line coverage of the parser and transformer to 92%.

### The SAT solver

#### 1. Added an IPASIR style interface to `SATSolver`

[PR #30201](https://github.com/sympy/sympy/pull/30201) added an incremental interface to `SATSolver`, following the [IPASIR](https://github.com/biotomas/ipasir) conventions that incremental SAT solvers converged on:

- `add(lit)` and `clause(*lits)` build clauses incrementally rather than requiring the full CNF up front
- `propagate()` performs unit propagation at the root level without making any decisions
- `fixed(lit)` reports whether a literal is implied by the clauses asserted so far
- `solve()` continues into the full search, reusing the work `propagate()` has already done rather than starting over
- `val(lit)` reads a literal's value out of the model
- `copy()` duplicates solver state

The point of `propagate()` and `fixed()` together is that many assumptions queries are decided by unit propagation alone. With this interface, `satask` can ask whether a query is already implied at the root level and answer without entering the search at all, which is what [issue #30121](https://github.com/sympy/sympy/issues/30121) asks for. This is part 1 of [issue #30157](https://github.com/sympy/sympy/issues/30157).

#### 2. Added `assume()` to `dpll2`

[PR #30326](https://github.com/sympy/sympy/pull/30326) added `assume(lit)` to the IPASIR interface. An assumption constrains the next `solve()` and is dropped afterwards, like a tick box that unchecks itself once the answer comes back, so one solver can answer a sequence of questions instead of one each. [PR #30265](https://github.com/sympy/sympy/pull/30265) needs this to stop building a fresh solver per query (approach 2 in [issue #30206](https://github.com/sympy/sympy/issues/30206)), and it addresses part of [issue #30314](https://github.com/sympy/sympy/issues/30314). Few small reviews from that review are in [PR #30336](https://github.com/sympy/sympy/pull/30336), still in progress.

### The assumptions query layer

#### 1. Removed `context` from `ask`

`ask`, `satask` and `lra_satask` all carried a global `context` of assumptions that was merged into every query. [PR #29921](https://github.com/sympy/sympy/pull/29921) decoupled the recursive handlers from `ask` for a 70% speedup, [PR #29957](https://github.com/sympy/sympy/pull/29957) removed the remaining `context` handling from all three functions.

#### 2. Testing the recursive handlers directly

`ask` tries its backends in order: the recursive handlers first, then `satask`, then `lra_satask`. So a query the recursive handlers cannot answer is given to `satask` so there is no way to check if the handler is giving a correct output or not with the current tests. [PR #30175](https://github.com/sympy/sympy/pull/30175) converted every `ask` call in `test_query.py` and `test_matrices.py` into a direct call to `_ask_recursive`, so the recursive handlers are now tested as themselves rather than through the chain. 17 assertions were relaxed to `None`, because the recursive handlers genuinely cannot answer them and the result had been coming from `satask` all along. This closed [issue #30154](https://github.com/sympy/sympy/issues/30154).

#### 3. Early return in `satask`

`satask` was calling the high level `satisfiable` function, which rebuilds a solver per call. [PR #30184](https://github.com/sympy/sympy/pull/30184) was a first attempt at having it talk to `SATSolver` directly; it was continued by [PR #30265](https://github.com/sympy/sympy/pull/30265), which builds on the IPASIR interface ([issue #30157](https://github.com/sympy/sympy/issues/30157) and [PR #30326](https://github.com/sympy/sympy/pull/30326)) and rewrites `check_satisfiability`, so that queries decided by root level propagation return before any search happens. It addresses [issue #30155](https://github.com/sympy/sympy/issues/30155), [issue #30206](https://github.com/sympy/sympy/issues/30206) and [issue #30314](https://github.com/sympy/sympy/issues/30314) and [issue #30121](https://github.com/sympy/sympy/issues/30121). 

### Additional contributions

#### 1. Randomised LRA tests

[PR #29926](https://github.com/sympy/sympy/pull/29926) rebalanced `test_random_problems()` in `test_lra_theory.py`, which was generating mostly unsatisfiable problems, taking the satisfiable split from 38.4% to 51.3%.

#### 2. A command line tool for benchmarking SMT-LIB files

[PR #30203](https://github.com/sympy/sympy/pull/30203) adds a command line tool that runs SymPy's solvers over arbitrary SMT-LIB files and reports results and timings, so they can be compared against professional solvers ([issue #30156](https://github.com/sympy/sympy/issues/30156), still open).

#### 3. Answered more queries in the recursive handlers

[PR #30283](https://github.com/sympy/sympy/pull/30283) fixed three handlers (`Pow` positive, matrix invertible and `Q.singular`) so that queries which used to fall through to `satask` are answered directly, still open.

#### 4. CI fixes

[PR #29856](https://github.com/sympy/sympy/pull/29856) unblocked master by marking a timing out test as slow ([issue #29853](https://github.com/sympy/sympy/issues/29853)), and I reported `slotscheck` failing under `mpmath` 1.4.1 as [issue #29809](https://github.com/sympy/sympy/issues/29809), where my fix in [PR #29810](https://github.com/sympy/sympy/pull/29810) was dropped in favour of [PR #29813](https://github.com/sympy/sympy/pull/29813).

### Issues reported

I found some bugs while working on the above and reported separately so they could be fixed independently of the PR that turned them up and don't hinder with my GSoC work:

| Issue | Description | Status |
| -- | -- | -- |
| [#29809](https://github.com/sympy/sympy/issues/29809) | `slotscheck` fails on `RealElement` and `ComplexElement` with `mpmath` 1.4.1, breaking the code quality CI job | closed |
| [#29851](https://github.com/sympy/sympy/issues/29851) | `z3_satisfiable` returns a model for an unsatisfiable problem, `Not(Implies(Q.eq(x, 0), Q.ge(x, 0)))` | closed |
| [#30057](https://github.com/sympy/sympy/issues/30057) | the `Abs` handler answers `Q.positive(Abs(x))` and `Q.zero(Abs(x))` incorrectly when `x` is imaginary or infinite | open |
| [#30150](https://github.com/sympy/sympy/issues/30150) | `satisfiable` raises an `AssertionError` on queries involving `Q.ne` when `use_lra_theory=True` | open |
| [#30278](https://github.com/sympy/sympy/issues/30278) | `satask(Q.singular(Y), ~Q.invertible(Y))` returns `True` for a non-square `Y`, which cannot be singular | open |

Two of these came with CI fixes: [PR #29810](https://github.com/sympy/sympy/pull/29810) for the `slotscheck` failure, and [PR #29856](https://github.com/sympy/sympy/pull/29856) 

## Summary of pull requests

| PR | Description | Status |
| -- | -- | -- |
| [#29806](https://github.com/sympy/sympy/pull/29806) | backtracking in `lra_theory` | Merged |
| [#29856](https://github.com/sympy/sympy/pull/29856) | CI fix for a timing out test on master | Merged |
| [#29906](https://github.com/sympy/sympy/pull/29906) | integrating `backtrack` into `dpll2` | Merged |
| [#29926](https://github.com/sympy/sympy/pull/29926) | balanced sat/unsat generation in the randomised LRA tests | Merged |
| [#29928](https://github.com/sympy/sympy/pull/29928) | SMT-LIB v2 parser built on `lark` | Merged |
| [#29957](https://github.com/sympy/sympy/pull/29957) | removal of `context` from `ask`, `satask` and `lra_satask` | Merged |
| [#30175](https://github.com/sympy/sympy/pull/30175) | tests converted to exercise `_ask_recursive` directly | Merged |
| [#30201](https://github.com/sympy/sympy/pull/30201) | IPASIR style interface for `SATSolver`, part 1 | Merged |
| [#30203](https://github.com/sympy/sympy/pull/30203) | command line benchmarking tool for SMT-LIB files | Open |
| [#30265](https://github.com/sympy/sympy/pull/30265) | early return in `satask` | Merged |
| [#30283](https://github.com/sympy/sympy/pull/30283) | more queries answered in the recursive handlers | Open |
| [#30326](https://github.com/sympy/sympy/pull/30326) | `assume()` for `dpll2` | Merged |
| [#30336](https://github.com/sympy/sympy/pull/30336) | follow-up improvements in `dpll2` | Open |

## Future work

There were a bunch of things that I wanted to do but couldn't due to time constraints. Someone reading this report can pick up from here and continue the work:

### Bigger Tasks

- [PR #30265 (comment)](https://github.com/sympy/sympy/pull/30265#discussion_r3881592813). This comment by Tilo is something that should be thought on. `satask` currently backtracks all the way to the root level and re-states its assumptions for every query, which is more work than the question needs. It should be possible to back up only as far as the assumption that actually changed, the way `lra_theory` backs up on a conflict instead of resetting. This is mostly researching and thinking about it so that a concrete idea is formed before the implementation.
- Cross backend testing for the assumptions system. I tried this during GSoC but failed in achieving something. The idea is to run each unit test through every backend, `_ask_recursive`, `satask`, `lra_satask` and the old assumptions system, instead of only through `ask`. If two backends disagree on a query, one of them has a bug, and if a backend cannot answer a query the others can, it is usually missing a handler. Either way the test says which backend to go and fix. [PR #30175](https://github.com/sympy/sympy/pull/30175) is a first step here, but it only covers the recursive handlers.
- Property based testing with [Hypothesis](https://hypothesis.readthedocs.io/). Tilo and I thought this was worth doing during my GSoC period, but I never got to it. The plan I had at the time is in my proposal: instead of writing out queries one by one, generate expressions and assumptions and check that the answers hold up. The hard part is deciding what to check, since for most generated queries there is no known right answer to compare against, so it has to be things like the backends agreeing with each other, or `ask` not contradicting itself when the same fact is asked in two ways. That needs more thought than I could give it here, and is probably a small GSoC project on its own.
- Getting the EUF solver in, and cleaning up how the backends are reached. A theory solver for equality with uninterpreted functions has been in the works for a while ([issue #28154](https://github.com/sympy/sympy/issues/28154), with [PR #28311](https://github.com/sympy/sympy/pull/28311) and [PR #30327](https://github.com/sympy/sympy/pull/30327)), and once it lands there should not be one more entry point for it. At the moment there is `satask` for the plain SAT backend, `lra_satask` for the LRA one and a proposed `euf_ask`, each with its own path into the solver. It would be better to have one entry that works out which theory solver a query needs, so that work on one path is not repeated for the others.
- Adding more sathandlers ([issue #30222](https://github.com/sympy/sympy/issues/30222)). `satask` returns `None` for a lot of queries the recursive handlers or the old assumptions answer fine, and each of those issues is a missing rule in `sathandlers.py`. The issue is that how a rule is written matters as much as whether it is correct, since every handler ends up as CNF and a badly shaped CNF might blow up the number and size of the clauses. Handlers are much easy to be wrong, so proper testing should be done.

### Much Smaller Tasks
- A fair amount of the code I wrote could be cleaner and easier to follow. Some of that is down to taste and how one reads code, but plenty of it is not, and anyone picking this up should feel free to restructure what I left behind rather than working around it. I would not make this the primary concern though. An example - [issue #30320](https://github.com/sympy/sympy/issues/30320)
- The SMT-LIB parser is not complete and there are bunch of things that can be added but were not required then for my work with `lra_solver`, someone can work on increasing the coverage of the parser.
- I have left some TODOS in the IPASIR interface code, which can out of the reviews, which can be reviewed and fixed, these are not very important right now but can be important in the furutre and shoud be fixed. 

## Conclusion
I really enjoyed working on the project a lot. Thanks a lot [Tilo](https://github.com/TiloRC) and [Aaron](https://github.com/asmeurer) for mentoring and helping me out with the project. I learnt a lot and am grateful for the opportunity given to work on this project.