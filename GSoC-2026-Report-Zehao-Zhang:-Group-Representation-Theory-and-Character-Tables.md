<hr>

> GSOC 2026 Report Zehao Zhang: Group Representation Theory and Character Tables

<hr>

## Project Overview

This GSoC project introduces the `sympy.combinatorics.character_table` module and related functionality for computing character tables of permutation groups in SymPy. The main goal is to make basic computations in finite-group representation theory available natively in SymPy and Python. The project proposal is at [[1](https://github.com/sympy/sympy/wiki/GSOC-2026-Application-Zehao-Zhang:-Group-Representation-Theory-and-Character-Tables)]. After this project, character tables of permutation groups can be computed by calling `character_table`, e.g.,
```python
>>> from sympy.combinatorics import *  
>>> AlternatingGroup(5).character_table().as_matrix()
Matrix([
[1,  1,  1,                       1,                       1],
[3,  0, -1,    -zeta5**2 - zeta5**3, 1 + zeta5**3 + zeta5**2],
[3,  0, -1, 1 + zeta5**3 + zeta5**2,    -zeta5**2 - zeta5**3],
[4,  1,  0,                      -1,                      -1],
[5, -1,  1,                       0,                       0]])
```

Throughout the project, my pull requests were reviewed by my mentor, Oscar Benjamin (@oscarbenjamin), whose feedback helped shape both the implementation and the API design.



## My Contributions

### Utility Functions and Classes

The core algorithm for computing character tables requires linear algebra over finite fields, in particular over `GF(p)` for a prime `p`. This turned out to fit well with SymPy's existing infrastructure: `DomainMatrix` already provides linear algebra over generic domains, and SymPy already has an implementation of the prime finite field `GF(p)`. An extension to finite fields of the form `GF(p^q)` would have required additional infrastructure, since SymPy does not currently provide such fields. Fortunately, the implementation of the character-table algorithm only requires arithmetic over `GF(p)`.

Nevertheless, several pieces of functionality is needed.

#### 1. `Domain.conjugate`

I implemented `Domain.conjugate(x)` for computing the complex conjugate of a domain element. This works for domains that are closed under complex conjugation, including `ZZ`, `QQ`, `RR`, `CC`, `ZZ_I`, `QQ_I`, and `AlgebraicField`.

It should be noted that not every algebraic field is closed under complex conjugation. For algebraic fields, whether conjugation remains inside the domain is determined dynamically.

I also implemented `conjugate` and `adjoint` operations for `SDM`, `DDM`, `DFM`, and `DomainMatrix`. These operations preserve the matrix domain when the underlying domain is closed under conjugation. This functionality is useful beyond character tables, since conjugation and adjoints are natural operations in linear algebra over complex and algebraic domains.

PRs: [#29877](https://github.com/sympy/sympy/pull/29877) [#30012](https://github.com/sympy/sympy/pull/30012)

#### 2. `CyclotomicField`

Cyclotomic fields are particularly important for character tables. Character values of finite groups are algebraic integers contained in cyclotomic fields, since they can be expressed in terms of roots of unity.

I implemented a `CyclotomicField` class as a subclass of `AlgebraicField`. The class records the order of the primitive root of unity through the `zeta_order` attribute; for example,

```python
CyclotomicField(12).zeta_order == 12
```

Cyclotomic fields also have additional properties that can be exploited compared with general algebraic fields. In particular, complex conjugation of elements can be computed efficiently for cyclotomic fields.

PR: [#30011](https://github.com/sympy/sympy/pull/30011)

#### 3. `DomainMatrix.ground_eigenvals` and `DomainMatrix.ground_eigenvects`

I added `ground_eigenvals` and `ground_eigenvects` to `DomainMatrix`, allowing eigenvalues and eigenvectors to be computed within the matrix's ground domain. This is particularly useful for matrices over finite fields, which occur in Dixon's algorithm.

PR: [#29984](https://github.com/sympy/sympy/pull/29984)

### Character Tables

#### 1. `CharacterTable`

The central contribution of this project is the `CharacterTable` class and the corresponding `PermutationGroup.character_table()` interface.

A character table of a permutation group can now be computed simply with

```python
G.character_table()
```

where `G` is a `PermutationGroup` object.

The implementation is based on Dixon's algorithm [2,3,4]. At a high level, Dixon's algorithm constructs class multiplication matrices and uses their simultaneous eigenspace structure to recover the irreducible characters. The implementation makes extensive use of SymPy's domain-matrix module.

The algorithm works well for moderate-sized groups. The test suite includes transitive subgroups of $S_1$ through $S_6$, and these computations complete very quickly. At the same time, the implementation is not intended to handle arbitrary finite groups regardless of their size. For example, the Monster group has more than $8\times10^{53}$ elements, and it is impossible to compute its character table by enumerating all its elements.

One API design decision that came up during the project was whether `CharacterTable` should inherit from `MutableDenseMatrix`. Oscar pointed out that this would not be a good design and it turns out to be reasonable. For example, it is meaningless to add a character table to an arbitrary matrix. So mixing the character-table API with general matrix operations can be meaningless or misleading. Taking this into account, I made `CharacterTable` an independent class rather than merely as a specialized matrix representation. I think this makes the resulting API clearer and leaves more room for character-table-specific methods and properties in the future.

PR: [#30109](https://github.com/sympy/sympy/pull/30109) [#30316](https://github.com/sympy/sympy/pull/30316)

#### 2. Murnaghan–Nakayama Algorithm

I also implemented the Murnaghan–Nakayama algorithm [[5](https://en.wikipedia.org/wiki/Murnaghan-Nakayama_rule)] for computing the character table of the symmetric group $S_n$.

Unlike the general-purpose Dixon algorithm, the Murnaghan–Nakayama algorithm is specialized to symmetric groups and does not require explicit enumeration of all $n!$ elements of $S_n$. This provides a substantial improvement in both time and memory for larger symmetric groups.

The implementation is integrated into `PermutationGroup.character_table()`. When the input group is recognized as a symmetric group, the method automatically switches to the Murnaghan–Nakayama algorithm.

I also considered implementing the discrete Fourier transform (DFT) construction of character tables for cyclic groups. However, this is not currently necessary because character tables of cyclic groups can usually be computed efficiently using the existing implementation. This could nevertheless be a useful specialized implementation in the future.

PR: [#30266](https://github.com/sympy/sympy/pull/30266)

## Future Work

### 1. Extending the `CharacterTable` API

A character table contains a substantial amount of information about the underlying group. For example, it can be used to derive properties such as the group order and whether the group is cyclic.
Some of these could be exposed as methods or properties of `CharacterTable`, making the class more useful as a general interface for exploring finite groups and their representations. Future contributors could therefore extend the `CharacterTable` API to enhance the functionalities.

### 2. Improving Dixon's Algorithm

There is also considerable room for improving the performance of the current Dixon algorithm implementation. 
For example, Schneider [3] introduced modifications to Dixon's algorithm that improve its practical performance. More generally, there are various heuristics that can be used to make the eigenspace-splitting step more efficient. One example is dynamically selecting a "good" class multiplication matrix whose eigenvalues are likely to split the eigenspaces effectively.

Some of these improvements are highly heuristic. Incorporating such techniques could make the implementation faster for larger groups.

### 3. Supporting More General Conjugacy Classes and Group Types

The current implementation of Dixon's algorithm uses an abstract conjugacy-class protocol

```python
class CC(Protocol):
    """Protocol for a conjugacy class."""

    def __len__(self) -> int: ...
    def __iter__(self) -> Iterator[Permutation]: ...
    def __contains__(self, i: Permutation, /) -> bool: ...
```

At present, the conjugacy classes used by the implementation are always in the type `list[set[Permutation]]`. This requires all elements of the conjugacy classes to be computed in advance, which can become expensive and may cause memory errors for very large groups. Since Dixon's algorithm only uses `__iter__`, `__len__`, and `__contains__` of a conjugacy classes, it is possible to avoid computing all the group elements explicitly in the future.

Moreover, the current Dixon implementation assumes that group elements are `Permutation` objects. However, the algorithm itself only requires a relatively small set of group operations, e.g., multiplications and inversions. In the long term, if SymPy develops a more general group abstraction, such as a `Group[GroupElement]` style interface, the character table functionality could potentially be generalized as well. This would make it possible to compute character tables of other types of groups, e.g., `FpGroup`, through a unified interface.

## Conclusion

Overall, I am very excited to have been selected as a GSoC 2026 contributor. Before GSoC, I had already opened several small issues and pull requests for SymPy, but this project was my first opportunity to contribute a new module to the codebase.
The project has made it possible to compute character tables of permutation groups directly in SymPy, providing a native way for users to explore finite-group representation theory without having to switch to GAP or SageMath. Back in 2012, GSoC contributor Aleksandar Makelov envisioned that SymPy's combinatorics module would one day support the computation of character tables, and I am honored to have helped make this long-standing goal a reality.

I am very grateful to my mentor, Oscar, for carefully reviewing my code throughout the project and for providing valuable guidance on both implementation details and API design. His feedback significantly improved the code quality.

## References

[1] https://github.com/sympy/sympy/wiki/GSOC-2026-Application-Zehao-Zhang:-Group-Representation-Theory-and-Character-Tables

[2] Dixon, J. "High Speed Computation of Group Characters"

[3] Schneider, J. "Dixon's character table algorithm revisited"

[4] Holt, D., Eick, B., O'Brien, E. "Handbook of Computational Group Theory"

[5] https://en.wikipedia.org/wiki/Murnaghan-Nakayama_rule
