<hr>

> GSOC 2026 Application Zehao Zhang: Group Representation Theory and Character Tables

<hr>

This proposal aims to implement algorithms character tables computation algorithms for SymPy. Fourteen years ago in 2012, Aleksandar Makelov's GSoC project regarding group theory envisioned the feature of computing character tables in SymPy, and this GSoC project in 2026 is planning to fulfill this long-standing goal.

## Basics


### Introduction

* Full Name: Zehao Zhang
* Username: [ForeverHaibara](https://github.com/ForeverHaibara)
* University: Fudan University
* Bio: Postgraduate in data science and statistics.
* Email: 1378855363@qq.com
* Time-Zone: UTC+8:00
* Project-Length: 350h

### Programming Experience

I started coding in primary school. I am also interested in mathematics aside from programming, and I often use programming or computer algebra systems (CAS) to solve math problems. Around 4 or 5 years ago I began to use SymPy for symbolic computations because I was familiar with Python and Python provides many packages beyond math so that I can combine symbolic computations with other tasks.

In 2022, I began to contribute to SymPy and the PRs I made up to now are listed below. All these PRs have been merged successfully:
* [#24094](https://github.com/sympy/sympy/pull/24094) (Fix roots_quintic)
* [#26720](https://github.com/sympy/sympy/pull/26720) (Fix radsimp for non-Expr arguments)
* [#27688](https://github.com/sympy/sympy/pull/27688) (Made solve_triangulated support extension=True for algebraic roots)
* [#27809](https://github.com/sympy/sympy/pull/27809) (ensure primitive_element returns canonicalized minpoly, fix #27798)
* [#28183](https://github.com/sympy/sympy/pull/28183) (ANP normalization when init, fix #28182)
* [#29160](https://github.com/sympy/sympy/pull/29160) (Implement latex printing of FreeGroupElements)

I also made some contributions to python-flint, which is an optional dependency of SymPy that boosts performance:

* [python-flint issue #351](https://github.com/flintlib/python-flint/issues/351) (Kernel crash when calling .lll() on 0*0 matrix)
* [python-flint #374](https://github.com/flintlib/python-flint/pull/374) (Fix nmod hash)

Currently, I am developing a symbolic inequality prover library "triples" that relies heavily on SymPy:

https://github.com/ForeverHaibara/Triple-SOS/tree/main

This library uses a lot of SymPy features, and I have gained much experience in SymPy and computational mathematics when developing the "triples" library. 

Around 2025, I became increasingly familiar with the polys and domainmatrix modules in SymPy. I found that this part is very well designed, and I began to develop a deeper understanding of the importance of abstract algebra. In abstract algebra, we look at abstract elements, rather concrete numbers, and define general algebra structures and algorithms. For example, we define matrices over a field K if each entry is an element from K. Then we can define linear algebra for matrices over K as long as elements in K support +-*/ operators, etc. And in Python, these elements are just classes that support the add, sub, mul, truediv operators. Since PEP544, Python has begun to support the Protocol typing annotation to represent classes equipped with certain methods. SymPy is beginning to use this feature from 1.15 in the polys module. Here is the FieldElement example from `sympy/polys/domains/domain.py`:
```python
class FieldElement(RingElement, Protocol):
    def __pos__(self, /) -> Self: ...
    def __neg__(self, /) -> Self: ...
    def __add__(self, other: Self | int, /) -> Self: ...
    def __radd__(self, other: int, /) -> Self: ...
    def __sub__(self, other: Self | int, /) -> Self: ...
    def __rsub__(self, other: int, /) -> Self: ...
    def __mul__(self, other: Self | int, /) -> Self: ...
    def __rmul__(self, other: int, /) -> Self: ...
    def __pow__(self, other: int, /) -> Self: ...
    def __truediv__(self, other: Self | int, /) -> Self: ...
    def __rtruediv__(self, other: int, /) -> Self: ...
```
Given these protocols, functions and algorithms are then highly generalized. For instance, we can solve linear systems on an arbitrarily given field K. The field can be QQ, RR, EXRAW, Fp, algebraic extension or rational function fields. Despite the fields vary, they share exactly the same algorithm and code. This design makes SymPy powerful in algebraic operations, and serves as a solid foundation upon which I am planning to implement the character theory.

## About the Project

The project aims to implement character table computations for SymPy. I wrote a prototype of this project proposal in the mailing list [[1]](https://groups.google.com/g/sympy/c/B17SASBtbXk) and below I am presenting a more detailed version. The proposal is also accessible on the SymPy wiki page so that maintainers of SymPy could get an idea of what is going on in the project.

### Background

Recently I am working on group representation theory and I need to compute the character table of a given permutation group. The character table [[2]](https://en.wikipedia.org/wiki/Character_table) of a finite group is a complex matrix over a cyclotomic field with entries $\chi_i(g_j)$, the values of irreducible characters. However, the current `sympy.combinatorics` module does not have convenient methods to compute the character table. Although there are other softwares or libraries, e.g., GAP (or SageMath, which calls GAP as a backend), to do this, I would like to have things done natively in Python. Then I searched through issues, pull requests and discussions in the SymPy community for topics concerning character tables. Back in 2012, Aleksandar Makelov made a GSoC project in SymPy that involved the group theory and the combinatorics module. There he envisioned the feature to compute character tables of finite groups [[3]](https://github.com/sympy/sympy/wiki/GSoC-2012-Application-Aleksandar-Makelov%3A-Group-theory). The SymPy codebase was probably not so mature at that time to support this feature, and in many years after there was no progress in the character table implementation. However, in 2026 SymPy has grown to be much more powerful that it was and I think we are ready for representation theory and character tables.


The algorithm to efficiently compute the character tables is Dixon's algorithm, which was described in Dixon's 1967 paper [[4]](https://gdz.sub.uni-goettingen.de/download/pdf/PPN362160546_0010/LOG_0046.pdf). And there was an improvement by Schneider, which is now known as Dixon-Schneider's algorithm [[5]](https://www.sciencedirect.com/science/article/pii/S0747717108800776). Relevant tutorials can be found in the book "Handbook of Computational Group Theory", Section 7.7 [[6]](https://www.jstor.org/stable/4100326). GAP uses precisely Dixon-Schneider's algorithm as mentioned in its documentation [[7]](https://docs.gap-system.org/doc/ref/chap71.html). There is also a simple Julia implementation of Dixon's algorithm in the SymbolicWedderburn.jl package under MIT license [[8]](https://github.com/kalmarek/SymbolicWedderburn.jl/). In Dixon's algorithm, the computations are performed on finite fields (GF(p)) to avoid expensive algebraic number computations. SymPy has got extensive algorithms for linear algebra on general fields (the domainmatrix module) and is thus capable of handling the work. Based on the knowledge, recently I wrote an experimental SymPy implementation of Dixon's algorithm in my own GitHub repo [[9]](https://github.com/ForeverHaibara/Triple-SOS/blob/ef263cc5476773b1c78559b416feb5043a80fef0/triples/sdp/wedderburn/dixon.py):

https://github.com/ForeverHaibara/Triple-SOS/blob/ef263cc5476773b1c78559b416feb5043a80fef0/triples/sdp/wedderburn/dixon.py

Most of the code leverages the low-level domainmatrix module and is thus efficient and highly structured. The slight difference of the implementation here compared with the original Dixon's algorithm is that it computes a cyclotomic field with the minimal conductor to contain all the entry values, rather use the large p-th cyclotomic field. It turns out that the experimental implementation here works well (though it suffers from efficiency issues for large groups such as S8) and I have also written some unit tests to further ensure correctness. Still, the code needs to be improved and cleaned up to follow SymPy code style and Python's latest type annotation syntax. I plan to refine it and contribute it to SymPy through this GSoC project.

####  Explanation of Dixon's Algorithm Implementation

Before I introduce my plans in this GSoC project, I will briefly explain my current implementation of Dixon's character table computation at the link above [9]. The implementation mainly involves these functions:

1. `dixon_character_table`: the main entry that accepts a list of conjugacy classes as input and
returns the resulting character table.

2. `dixon_prime`: determines a prime $p$ such that $p>2\sqrt{|G|}$ and $p\equiv 1(\text{mod }m)$ where $m$ is the exponent of the group. The prime $p$ is required as the modulus of the FiniteField for Dixon's algorithm. For details, see the original paper [4].

3. `_get_powermap` and `_get_invmap`: computes the correspondence between conjugacy classes: $g_i^k=g_j$. This is currently implemented as a brute-force check to identify the conjugacy class that contains $g_i^k$. If the group is not too large, it is possible to build a dictionary mapping each group element to the conjugacy class id.

4. `CMMatrix`: a class to compute the class multiplication matrices.

5. `common_esd`: computes a matrix that simultaneously diagonalizes a list of CMMatrices, i.e., finds $Z$ such that $ZM_iZ^{-1}$ is diagonal for a list of $M_i$ over GF(p).
Here "esd" stands for "eigenspace decomposition". It is also the matrix formed by common left eigenvectors.
This function is just doing linear algebra over a finite field.

6. `normalize_fp`: scales the eigenvectors computed from `common_esd` so that the matrix equals the character table modulo p. This is done by scaling each row by a factor so that $\chi$ satisfies $\sum_{i=1}^n |C_i| \chi(g_{C_i})\chi(g_{C_i}^{-1})=|G| \ (\text{mod }p)$.

7. `_get_global_conductor`: computes the cyclotomic field with the minimal conductor to contain all entries of the character table. Dixon's algorithm uses $\mathbb Q(\zeta_e)$ to convert the Fp character table to complex, where $e$ is the exponent of the group. However, the table can often be embedded on a smaller cyclotomic field. For instance, the alternating group A4 has exponent $6$ but the character table is actually on $\mathbb Q(\zeta_3)$. To determine the minimal conductor $m$, it suffices to check for all divisors of $e$ that whether the table satisfies $\chi(g)=\sigma(\chi(g))=\chi(\sigma(g))$ where $\sigma$ is the map $\zeta_e\mapsto\zeta_e^a$, an element in $\text{Gal}(\mathbb Q(\zeta_e)/\mathbb Q(\zeta_k)$.

8. `_lift_to_minimal_field`: converts the resulting matrix from GF(p) to $\mathbb Q(\zeta_k)$ where $k$ is the conductor computed in the previous function. This step is done by gathering $\chi(g^a)$ and solving a linear system for the coefficients in the cyclotomic field.

### Thoughts and Plans



#### Prerequisite Polys/DomainMatrix Functionalities

Although SymPy has provided many powerful functions regarding domain-specific algebra, there are a few utility functions that are still not implemented. Some of them are useful beyond the group theory and will be functionality enhancement to SymPy.

1. `DomainMatrix.ground_eigenvals` and `DomainMatrix.ground_eigenvects`

Dixon's algorithm requires computing eigenvectors of a matrix over the Fp field. SymPy already has `dom_eigenvects` in `sympy/polys/matrices/eigen.py`, but it is only used by the high-level MutableDenseMatrix. I will implement these two methods and they are going to be similar to `Poly.ground_roots`.

2. `CyclotomicField` or conductor or `UniversalCyclotomicField`

The character table matrix always lies in a cyclotomic field. Currently cyclotomic fields can be conveniently built by `QQ.cyclotomic_field(n)`, which returns an AlgebraicField. But it is difficult to access the **conductor** $n$ of a given cyclotomic field object. I refer to it as "conductor" but not "degree" or "order" since the degree of the minpoly is $\varphi(n)$ and the order is the number of field elements (infinity). A hack is to access the conductor by symbol name if the field is built with `ss=True`:
```python
>>> int(QQ.cyclotomic_field(5, ss=True).ext.alias.name.lstrip('zeta'))
5
```
In general it is not trivial to access the conductor to the best of my knowledge. To avoid this, we might have:
```python
class CyclotomicField(AlgebraicField):
    _conductor: int | None
    # is_Cyclotomic = True # indicating class == CyclotomicField
    is_cyclotomic = True # shared with AlgebraicFields whose minpolys are cyclotomic
    def __init__(self, n, *args, **kwargs): ...
    @property
    def conductor(self) -> int: ...
        # if _conductor not computed, compute it from minpoly
        # if _conductor is known, return it directly

class Domain(...):
    def cyclotomic_field(self, n, *args, **kwargs):
        # replace the old implementation
        return CyclotomicField(n, *args, **kwargs)
```
Most functions of CyclotomicField inherit directly from the AlgebraicField, so I expect that it is easy to implement. Also, subclassing from AlgebraicField is backwards compatible.

More generally, conductors can be defined for AlgebraicFields with abelian Galois extension of QQ. Relevant materials can be found in SageMath. But I think implementing the conductor for generic AlgebraicFields for SymPy is out of the scope of this project. It requires more things involving Galois theory to be coded as preliminaries. Currently, a workaround is to implement for cyclotomic fields but raise an error for AlgebraicFields:
```python
class AlgebraicField(...):
    @property
    def conductor(self): raise NotImplementedError
```

Another option is to have a "UniversalCyclotomicField" like SageMath or GAP. It is the union of all cyclotomic fields and contain QQ linear combinations of roots of unity. With the universal cyclotomic field we can do arithmetic with different roots of unity, e.g., $\zeta_3+\zeta_5 = \zeta_{15}^5+\zeta_{15}^3\in \mathbb Q(\zeta_{15})$. Here are the advantages:
* It might automatically simplify elements to a canonical form. The simplification is done in the element and the domain itself, and we do not need to have an extra "_get_global_conductor" or "_lift_to_minimal_field" method. (But it could be expensive to simplify the elements, as mentioned in GAP's documentation, Chapter 18.)
* Some character tables contain values on different cyclotomic fields. For example, we consider the group C7⋊C3. It is a nonabelian group of order 21, instantiated by
```python
from sympy.combinatorics import Permutation, PermutationGroup
G = PermutationGroup(Permutation([1,2,3,4,5,6,0]), Permutation([[0,1,3],[2,5,4]]))
```
and its character table is given by 
|      | C1 | C2 | C3 | C4 | C5 |
|------|----|----|----|----|----|
| χ₁   | 1  | 1  | 1  | 1  | 1  |
| χ₂   | 1  | -1/2 - √3 i/2 | -1/2 + √3 i/2 | 1  | 1  |
| χ₃   | 1  | -1/2 + √3 i/2 | -1/2 - √3 i/2 | 1  | 1  |
| χ₄   | 3  | 0  | 0  | -1/2 - √7 i/2 | -1/2 + √7 i/2 |
| χ₅   | 3  | 0  | 0  | -1/2 + √7 i/2 | -1/2 - √7 i/2 |.

Clearly there are elements from $\mathbb Q(\zeta_3)$ and elements from $\mathbb Q(\zeta_7)$. If we use a joint (cyclotomic) AlgebraicField to contain them, it should be $\mathbb Q(\zeta_{21})$ and $(-1-\sqrt{-3}i)/2$ is represented as $\zeta_{21}^7$. This is a little bit confusing since $\zeta_3$ should be the better choice. Using a universal cyclotomic field certainly overcomes this problem. However, the universal cyclotomic field could be more difficult to implement.

There is a final remark on AlgebraicFields below. Consider the following example:
```python
>>> from sympy import *
>>> K = QQ.algebraic_field(exp(2*pi*I/3), alias='zeta')
>>> K.ext
zeta
>>> K.to_sympy(K.convert(sqrt(-3)-1))
2*exp(2*I*pi/3)
```
The `to_sympy` method does not return `2*zeta` even though it has an alias. The current implementation of cyclotomic fields thus wraps elements by AlgebraicNumber twice, which is a little bit complicated:
```python
>>> from sympy import *
>>> K = QQ.cyclotomic_field(3)
>>> K.to_sympy(K.convert(sqrt(-3)-1))
2*zeta
>>> K.ext, K.ext.__class__
(zeta, <class 'sympy.core.numbers.AlgebraicNumber'>)
>>> K.ext.args[0], K.ext.args[0].__class__
(zeta, <class 'sympy.core.numbers.AlgebraicNumber'>)
>>> K.ext.args[0].args[0], K.ext.args[0].args[0].__class__
(CRootOf(x**2 + x + 1, 1), <class 'sympy.polys.rootoftools.ComplexRootOf'>)
```




Whether any PR is to be made regarding this topic needs some careful consideration. I might open an issue so that we could discuss.

3. `Domain.conjugate`

This part is not strictly required and Dixon's algorithm still works if we do not have `Domain.conjugate`. But it will be harder to manipulate the character table matrix for downstream tasks if we do not have this.

Complex conjugate is important particularly for domain-specific linear algebra. Various domainmatrix algorithms involve complex conjugates (if closed under conjugate) and are to be implemented, e.g., Hermitian LDL decomposition. For character tables, they are columnwise-orthogonal and it is best if we can check it by `(X.H*X).is_diagonal()` when writing unit tests. However, current SymPy does not have a `Domain.conjugate(self, x)` method, which barriers the development of the algorithms and we have to fallback to EXRAW. So I think in the future we will definitely have `Domain.conjugate`. Note that we can not define `.conjugate()` on domainelements because they are sometimes external objects, e.g., fmpz int from python-flint.

The major problem is, for which domain the conjugate is well-defined. Oscar previously discussed this in [#27436](https://github.com/sympy/sympy/issues/27436). The complex conjugate is very well-defined for domains: ZZ, QQ, RR, CC, ZZ_I, QQ_I, EX, EXRAW and CyclotomicField. But when we come to composite domains, e.g., ZZ[x], it is hard to tell whether the symbol should be conjugated. Nevertheless, a simple approach is to define for those well-defined domains, and raise NotImplementedError for others. I think this is at low cost and good to start with. Besides, it can also be implemented for general AlgebraicFields:
```python
K = QQ.algebraic_field(CRootOf(x**2 + 2,0))
x_conj = K.convert(K.ext.args[0].conjugate()) # precomputing, can be stored as an attr
def conjugate(K, x):
    return sum([a * x_conj**i for i, a in enumerate(x.rep[::-1])], start=K.zero)
elem = K.convert(sqrt(-2)/2 - 3)
print(conjugate(K, elem), elem)
```
If the conjugate of primitive element does not lie in the field, we can raise NotImplementedError or CoercionFailed. I think it is not necessary to cast the conjugate to a new field as `Domain.conjugate` is low-level. Perhaps we can have a `Domain.conjugate_from(K2, x, K1)` method that specifies the new domain if the conjugate is not in the original field, and the naming follows the style of `Domain.convert_from`.

#### Group Theory Functionalities

Apart from polynomial functionalities prerequisites, there are also `sympy.combinatorics` functionalities to be considered. The major concern is that SymPy currently computes conjugacy classes via `PermutationGroup.conjugacy_classes()` method, but it returns a list of sets containing all elements from the permutation group. This is expensive in time and space, as it is at least $O(|G|)$. It is common for a group to have a large number of elements but a moderate number of conjugacy classes. For instance, the symmetric group $S_{10}$ have $10!=3628800$ elements but only $42$ conjugacy classes. Hence it is reasonable to store only the class representatives. Below are possible improvements:

1. `PermutationGroup.conjugacy_class_representatives(self): ...`

Returns a list of elements in different conjugacy classes without storing $|G|$ elements.

2. "Abstract conjugacy class" and `PermutationGroup.conjugacy_classes(self, some_kwarg_flag): ...`

This is optional. Each conjugacy class is expected to be instantiated by a single representative element. And it should look like:
```python
class ConjugacyClass:
    def __iter__(self): ... # if fact, only the first element is required
    def __len__(self) -> int: ...
    def __contains__(self, x: Permutation) -> bool: ...
```
The above can be also be a Protocol typing annotation for inputs to Dixon's algorithm. I am not sure whether this should be internal or a public API. For Dixon's algorithm, it only needs to be internal or a Protocol. The method `__contains__` is required for computing the power map between the conjugacy classes.

If the abstract conjugacy class is not implemented, we will use the fallback option `set[Permutation]` to represent conjugacy classes for Dixon's algorithm. But it is expensive in space.

#### Character Tables and Algorithms

1. Designing the character table class.

My idea is to have a `sympy/combinatorics/character_table.py` file to contain the character table class and relevant algorithms. Since the character table is a matrix, it can inherit from the MutableDenseMatrix. I think this is standard, since RouthHurwitz also inherits from MutableDenseMatrix. Then I would like to have:
```python
class CharacterTable(MutableDenseMatrix):
    @property
    def conductor(self) -> int: ... # conductor of the cyclotomic field
    def conjugacy_class_representatives(self) -> list[Permutation]: ...
    @classmethod
    def from_perm_group(cls, G: PermutationGroup) -> CharacterTable: ...
    def character_degrees(self) -> dict[int, int]: ...
    def indicator(self) -> list[int]: ...
    def sort(self, **kwargs): ...

class PermutationGroup(...):
    def character_table(self) -> CharacterTable:
        from sympy.combinatorics.character_table import CharacterTable
        return CharacterTable.from_perm_group(self)
```
The `conjugacy_class_representatives` method is important so that users can associate each column with the corresponding conjugacy class. When instantiating a character table, the class representatives should also be written to the object. I decide not to store the entire conjugacy class because of the complexity issue discussed in the previous subsection.

The other methods in the above pseudocode are useful for character tables and they are mentioned in the GAP's documentation. Briefly:
* `character_degrees(self) -> dict[int, int]:` returns a counter-like object implying the number of characters with different degrees.
* `indicator(self) -> list[int]:` returns the Frobenius-Schur indicator.
* `sort(self, **kwargs):` sorts the character table by a given rule to get deterministic results. This is expected to align with GAP's.

There are other properties (or methods) that can be implemented for the character table class. And I list a few below. Although these properties can be computed using the original permutation group, they can also be directly computed from the character table without knowledge of the group.
* `order`: the group order computed by sum of squares of all character degrees.
* `is_abelian`: whether the group is abelian by checking all character degrees are 1. 
* `is_cyclic`: whether it has a faithful degree-1 character (i.e., $\chi(g)\neq\chi(e)\ (g\neq e)$ ).
* `is_simple`: whether all nontrivial irreducible characters are faithful.

2. Dixon-Schneider Algorithm

Currently I have implemented a draft for Dixon's algorithm. And I will try to improve it to Schneider's version for better performance. Possible improvements involve [4, 5]:
* Use a better algorithm to split a matrix with dimension 2.
* Use heuristics to select the next class multiplication matrix for best eigenspace split.
* Compute linear characters first and do the rest on the orthogonal subspace.

3. Specialized Algorithms for CyclicGroups and SymmetricGroups.

For particular groups, the character table can be computed efficiently without calling Dixon's routine.
The character table of cyclic groups is simply the discrete Fourier transform (DFT) matrix and is very easy to implement. I shall note that there is already a DFT matrix API:
```python
>>> from sympy.matrices.expressions.fourier import DFT
>>> DFT(3).as_explicit()
```
However, the returned matrix is on EXRAW yet we require it to be on AlgebraicField for character tables. Hence I expect to implement a DomainMatrix.dft_matrix method. We may as well have the Vandermonde method. (Remark: the DFT matrix can be computed more efficiently than Vandermonde.) These methods are widely used and there are issues (feature requests) for these in the SymPy community. We could possibly have:
```python
class DomainMatrix(...):
    @classmethod
    def vandermonde(cls, elems: list, **options): ...
    @classmethod
    def dft_matrix(cls, n: int, root_index = -1): ...
class MutableDenseMatrix(...):
    @classmethod
    def vandermonde(cls, elems, **options): ... # just a wrapper
    @classmethod
    def dft_matrix(cls, n, root_index = -1): ... # just a wrapper
```
where options control the construction of the domain in a similar logic as polys (but be careful of EX and EXRAW).

For symmetric groups, the character tables are always on the ZZ domain and computable by Murnaghan–Nakayama rule. This saves a lot of time as we do not need to work on large GF(p) fields or algebraic number fields. To conclude, we can have a function that auto selects the best method:
```python
def character_table(G):
    if G.is_cyclic:
        return cyclic_character_table(G)
    elif G.is_symmetric:
        return murnaghan_nakayama_character_table(G.degree)
    return dixon_schneider_character_table(G.conjugacy_classes())
```

### Timeline

I am quite free this semester and having no travel plans in the summer vacation, so I expect to spend 30+ hours weekly on the SymPy GSoC project.  The schedule below provides an outline for this project, and the detailed plan of every part is discussed in the previous section. It is possible to start discussions with the community before Week 1.

#### Weeks 1-3 (May 31 - June 20)
* Implement prerequisite `DomainMatrix.ground_eigenvals()` and `DomainMatrix.ground_eigenvects()` for SymPy and submits the PR.
* Discuss whether a CyclotomicField subclass is necessary. Implement it if yes.

#### Weeks 4-6 (June 21 - July 11)
* Discuss whether an abstract conjugacy class, or a function regarding conjugacy class
representatives is required.
* Implement the character table class.
* Implement Dixon's algorithm to compute character tables for PermutationGroups. Implement extensive
tests to ensure correctness.
* Add a `character_table` public API and `PermutationGroup.character_table` method.

**Mid-term Evaluation** It is expected in the mid-term that computing character
tables of a general PermutationGroup is made possible. Prerequisite utility function
patches are submitted and merged.

#### Weeks 7-9 (July 12 - August 1)

* Write docs for the character table module.
* Extend the methods of the character table class.
* Discuss whether the domain `.conjugate` is necessary. Implement it if yes.
* Improve Dixon's algorithm to Dixon-Schneider's version.

#### Weeks 10-12 (August 2 - August 22)

* Implement the DFT matrix for cyclic groups and Murnaghan-Nakayama rule for symmetric groups,
so that the algorithm switches to the faster method if available.
* Write a report to conclude the project. Submit final results.

### Beyond the Project: General Group Theory

In this final section I will discuss about other ideas related to group theory during my writing this proposal. They seem to be too large to be contained in this GSoC project, but could be my future work on SymPy.

In SymPy combinatorics we now have multiple forms of groups, e.g., PermutationGroup, FreeGroup, FpGroup, PolycyclicGroup, but they are implemented independently and lack a shared parent class interface. There is also a discussion by bilichboris at [#29319](https://github.com/sympy/sympy/discussions/29319) concerning general group actions. I then wonder whether it is reasonable to replicate the design of Rings and Fields for Groups.

In more detail, given the elegant design of the polys module in SymPy (as mentioned in the introduction section of this proposal), we could actually generalize the current combinatorics module in a similar manner:
```python
class GroupElement(Protocol):
    def __invert__(self, /) -> Self: ...
    def __mul__(self, other: Self | int, /) -> Self: ...
    def __rmul__(self, other: int, /) -> Self: ...
    def __pow__(self, other: int, /) -> Self: ...
    def __truediv__(self, other: Self | int, /) -> Self: ...
    def __rtruediv__(self, other: int, /) -> Self: ...
    # def __call__(self, x: Any, /) -> Any: ... # if an action

Eg = TypeVar('Eg', bound=GroupElement)

class Group(Generic[Eg]):
    @property
    def identity(self) -> Eg: ...
    @property
    def generators(self) -> list[Eg]: ...
    @property
    def elements(self) -> list[Eg]: ...
    def __contains__(self, g: Any) -> bool: ...
    def order(self) -> int: ...
    def conjugacy_classes(self) -> list[set[Eg]]: ...
    def to_perm_group(self) -> tuple[PermutationGroup, Homomorphism]: ...
    # and many other methods I abbreviate here

class FreeGroup(Group[FreeGroupElement]): ...
class FpGroup(Group[FreeGroupElement]): ...
class PermutationGroup(Group[Permutation]): ...
```
More generalizations are also expected, e.g., something like
```python
class GaloisGroup(Group[GaloisAction]): ...
class MatrixGroup(Group[GroupRepresentation[Ef]]): ... 
# group representation is a wrapper of domainmatrix
```
This provides us a general and unified interface for different groups. The general interface allows us to implement one algorithm that works for multiple types of groups.



### References

[1] https://groups.google.com/g/sympy/c/B17SASBtbXk

[2] https://en.wikipedia.org/wiki/Character_table

[3] https://github.com/sympy/sympy/wiki/GSoC-2012-Application-Aleksandar-Makelov%3A-Group-theory

[4] https://gdz.sub.uni-goettingen.de/download/pdf/PPN362160546_0010/LOG_0046.pdf

[5] https://www.sciencedirect.com/science/article/pii/S0747717108800776

[6] https://www.jstor.org/stable/4100326

[7] https://docs.gap-system.org/doc/ref/chap71.html

[8] https://github.com/kalmarek/SymbolicWedderburn.jl/

[9] https://github.com/ForeverHaibara/Triple-SOS/blob/ef263cc5476773b1c78559b416feb5043a80fef0/triples/sdp/wedderburn/dixon.py

[10] https://github.com/sympy/sympy/issues/27436

[11] https://github.com/sympy/sympy/discussions/29319