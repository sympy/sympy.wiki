# Title

## **Implementation of Division based LU and Fraction-free LU (fflu) algorithms in sympy Domainmatrix** ( 350 hours )

# Me the Person

Name: Temiloluwa Yusuf 	

Timezone: GMT+1

Institute: Ahmadu Bello University, Zaria.

Stream: Computer Engineering

Email: [ytemiloluwa@gmail.com](mailto:ytemiloluwa@gmail.com)

Linkedin: https://www.linkedin.com/in/yusuf-temiloluwa/

Github:[ https://github.com/Ytemiloluwa](https://github.com/Ytemiloluwa) 

Overview/Bio: Python developer and open source contributor with 3+ years of experience contributing to open source projects. I am a 2x summer of bitcoin intern with strong contributions to Pyasic: A python library used by Bitcoin Miners
([14 Merged PRs](https://github.com/UpstreamData/pyasic/issues?q=is%3Apr%20state%3Aclosed%20author%3AYtemiloluwa)) and BitcoinDevkit: A bitcoin library for developing bitcoin wallets 
([8 Merged PRs](https://github.com/bitcoindevkit/BDKSwiftExampleWallet/issues?q=is%3Apr%20author%3AYtemiloluwa%20state%3Aclosed)).

# Contributions to sympy

### Patches Submitted to Sympy ( Merged ) 

* [sympy #27423](https://github.com/sympy/sympy/pull/27423) : Add Fraction-free LU decomposition for DomainMatrix.

* [sympy #27352 :](https://github.com/sympy/sympy/pull/27352) Add QR decomposition Method for DomainMatrix and DDM. 

* [sympy #27325](https://github.com/sympy/sympy/pull/27325) : Fix rewrite (abs) to call rewrite(Abs)

* [sympy #27301](https://github.com/sympy/sympy/pull/27301) : DOC: updated plot docstring.

* [sympy #27269](https://github.com/sympy/sympy/pull/27269) : Added Lambdify with latest symbols test in test_codeprinter.py

* [sympy #27258](https://github.com/sympy/sympy/pull/27258) : Added test for "Definite integral variant fails" in test_integrals.py

### Patches Submitted to Sympy ( Open )

* [sympy #27291](https://github.com/sympy/sympy/pull/27291) : Fix: Correct substitution behavior in Quantity._eval_subs

* [sympy #27701](https://github.com/sympy/sympy/pull/27701) : Optimize GramSchmidt with DomainMatrix QR decomposition


### Patches Submitted to Sympy  ( Closed )

* [sympy #27306 ](https://github.com/sympy/sympy/pull/27306): Fix : The simplification of mod expression.


# Me the programmer

## Platform and Tools

I primarily develop on macOS and Linux, as they provide a UNIX-based environment that aligns well with open-source development. As a python developer, PyCharm stands out as my preferred IDE/Editor due to its rich feature set, intelligent code assistance, and seamless integration with modern development workflows.One of the most significant reasons I prefer PyCharm is because of its intelligent code completion and navigation. 

## Programming experience

I have 5 years of experience writing python code and i have developed cutting edge banking software with python for microfinance bank(minty bank) and fintech startup( Credpal)  One of my python projects that stands out among my projects is my [PAN (primary account number) Generator.](https://github.com/Ytemiloluwa/PAN) It has a real world use case of generating and validating the 16 and 15 digits ATM numbers on ATM cards. (Visa, Mastercard and American Express). Python is a versatile and widely-used programming language, and it has several features that make it stand out compared to many other programming languages. my favorite features of Python that are often lacking or less prominent in other common programming languages are:  

1. Dynamic typing : I love python dynamic typing feature because it is great for rapid prototyping and scripting. 
   Readability and simplicity : I love the use of indentation instead of curly braces because it enforces a consistent style    and which makes code easy to read and navigate for beginners. 

2. List comprehension : Python's list comprehensions provide a concise and expressive way to create lists. An example of when I used this feature in the sympy codebase is for the patch I submitted to sympy in [PR #27701:](https://github.com/sympy/sympy/pull/27701) “Optimizing the gramschmidt process with domainmatrix qr decomposition”. Here is a code snippet of how I used list comprehension to extract orthogonal vectors. 

   ```python3
   if orthonormal:
   orthogonal_vectors = [v / v.norm() for v in orthogonal_vectors]
   ```

3. Generators and iterators. As a python developer who loves working with numbers, permutation and combinations. I use the `yield` keyword for the creation of generators. Which enables lazy evaluation and memory-efficient iteration over large numbers. 

4. Decorators: Here is an example of how I also used this feature in the test_fflu.py for my fraction free LU  merged [PR #27423](https://github.com/sympy/sympy/pull/27423). 


```python3
@pytest.mark.parametrize('name, A, P_ans, L_ans, D_ans, U_ans', FFLU_EXAMPLES)
def test_dfm_fflu(name, A, P_ans, L_ans, D_ans, U_ans):
   pytest.importorskip('flint')
   if A.domain not in (ZZ, QQ) and not A.domain.is_FF:
       pytest.skip("Domain not supported by DFM")
   A = A.to_dfm()
   _check_fflu_result(A.fflu(), A, P_ans, L_ans, D_ans, U_ans)
```

My other go to programming languages are Swift and Rust. A native[ iOS Podcast App](https://github.com/Ytemiloluwa/Chorcast) and a [Wasmedge installer](https://github.com/Ytemiloluwa/Wasmedgeup) in rust are a testament to my coding skills in Swift and Rust. 

## Previous Open Source Experience

2024 Summer of Bitcoin FOSS Project ( [ Add standardize pool metrics to pyasic : #14 merged PRs ](https://github.com/UpstreamData/pyasic/issues?q=is%3Apr%20state%3Aclosed%20author%3AYtemiloluwa))

Pyasic is an open-source Python library designed to facilitate various aspects of Bitcoin mining. It provides a robust framework for interacting with mining hardware, allowing users to perform tasks such as monitoring miner status, monitoring performance metrics, retrieving mining statistics, and managing mining pools. With its extensive set of features, pyasic simplifies the complex process of mining management, making it accessible to both individual miners and experienced miners.
The features i worked on and my PRs (pull requests) for the project are as follows:

* Designed a schema, a dataclass that holds important pool metrics. 

* Implemented _get_pools method for Antminer, BOSMiner, BMMiner BOser and LuxMiner backend classses.

* Deduced pool information with whatsminer api for the get_pools method.

* Created a Scheme Enum with STRATUM_V1 and STRATUM_V2 variants.

* Defined the PoolUrl dataclass with scheme, host, port, and an optional pubkey.

* Updated PoolMetrics to include a PoolUrl attribute.

2023 Summer of Bitcoin FOSS Project [(Create a Swift iOS Wallet : 8 Merged PRs )](https://github.com/Ytemiloluwa/BDKSwiftExampleWallet)

At a high level, a wallet is an application that serves as the primary user interface for users to transact bitcoins. wallet controls access to a user's money, managing keys and addresses, tracking the balance, and creating and signing transactions. The features i worked on and my PRs (pull requests) for the project are as follows: 

* Created a Swift iOS Demo wallet that sends and receives bitcoin with the BitcoinDevKit and walletUI framework.  [#Merged PR ](https://github.com/Ytemiloluwa/BDKSwiftExampleWallet/blob/main/README.md)

* Synchronized wallet with esplora on Signet. [#Merged PR](https://github.com/bitcoindevkit/BDKSwiftExampleWallet/pull/25)

* Built the transaction history with SwiftUI. [#Merged PR](https://github.com/bitcoindevkit/BDKSwiftExampleWallet/pull/38)

* Structured the app for Localization (translated the app to French with String Catalog, iOS17) [#Merged PR](https://github.com/bitcoindevkit/BDKSwiftExampleWallet/pull/96)

## Favorite Feature of SymPy

My favorite feature in SymPy is symbolic matrix operations. Here is a cool example of how to use the fraction-free LU decomposition i implemented in sympy,it avoids introducing fractions and is useful in exact arithmetic.

```python3
>>> from sympy import Matrix
>>> from sympy.polys.matrices.domainmatrix import DomainMatrix
>>> M = Matrix([[1, 2, 3], [4, 5, 6], [7, 8, 9]]).to_DM()
>>> P, L, D, U = M.fflu()
>>> P.to_Matrix()
Matrix([
[1, 0, 0],
[0, 1, 0],
[0, 0, 1]])
>>> L.to_Matrix()
Matrix([
[1,  0, 0],
[4, -3, 0],
[7, -6, 1]])
>>> D.to_Matrix()
Matrix([
[1,  0,  0],
[0, -3,  0],
[0,  0, -3]])
>>> U.to_Matrix()
Matrix([
[1,  2,  3],
[0, -3, -6],
[0,  0,  0]])
>>> P*M.to_field() == L*D.to_field().inv()*U
True

```

## Experience with Git and Version Control

I have extensive experience with Git, having contributed to multiple open-source projects, including SymPy, PyASIC, BitcoinDevKit. OpenTelemetry, I am proficient in:
Branching and merging strategies (rebase, cherry-pick, interactive rebase).
Handling large-scale code reviews using GitHub’s PR workflow.
Writing meaningful commit messages and maintaining clean commit history.



# Me and my project : Project Plan

LU decomposition is a fundamental operation in linear algebra, used for solving systems of linear equations, computing matrix inverses, and finding determinant values. Currently, SymPy lacks a fully optimized and integrated LU decomposition, especially for fraction-free computations.

This project aims to:

* Implement both sparse and dense LU/FFLU in DomainMatrix, ensuring efficient computations for various matrix types.
  Make use of python-flint for FLINT's FFLU function when possible and ensure that the outputs are the same with 
  the SymPy implementation.

* Implement numerically stable LU decomposition version for floats

* Improve Matrix methods that call into the DomainMatrix methods, making LU/FFLU easily accessible to users and
  improving overall computational speed.

* Develop upper/lower triangular solvers for LU/FFLU.

* Solve over/under determined systems.

* Integrate LU-based solving into core SymPy functions (solve, Matrix.solve, linsolve, _linsolve_aug) for better performance.

* Utilize LU for computing matrix inverse, RREF, and null space efficiently.

* Add Extensive benchmarking & lots of timing to compare performance of different approaches for different domains, shapes, densities etc and will Decide when different algorithms should be used.

By completing these improvements, My aim is to make Division based LU and fraction free LU become the backbone of SymPy’s equation-solving infrastructure, making linear algebra operations significantly faster and more robust.

### Completed Deliverables ( Merged PRs ) 

[sympy #27423](https://github.com/sympy/sympy/pull/27423) : Add Fraction-free LU decomposition for DomainMatrix.

[sympy #27352 :](https://github.com/sympy/sympy/pull/27352) Add QR decomposition Method for DomainMatrix and DDM. 

Successfully Implemented both sparse and dense FFLU in DomainMatrix, ensuring efficient computations for various matrix types( SDM, DDM and DFM). 

Made use of python-flint for FLINT's FFLU function when possible and ensured that the outputs are exactly the same to the SymPy implementation which also satisfies the invariant formula. 

`P x A = L X D(inv) x U`

### Deliverable 1 (Implement Division based LU decomposition)
After implementing the fraction free version of the LU decomposition in sympy domainmatrix, my next deliverable is to implement a division based version because a lot of core sympy functions like Solve and Matrix.Solve  need the integration of LU based algorithms to achieve faster computation for different domains such as fields( QQ, RR) and Rings (ZZ). Also matrix inverse, RREF (Reduce Row Echelon Form) and nullspace needs to utilize LU for efficiency. 


Here is my proposed implementation of a division based LU (Dolittle) in sympy’s ddm.py
```python3
def lu(a):
   """
   Doolittle LU decomposition of a matrix with partial pivoting.


   This method performs LU decomposition using the division-based 
   Doolittle algorithm with partial pivoting, which is more 
   efficient for matrices over a field.


   Returns:
       L : Lower triangular matrix
       U : Upper triangular matrix
       P : Permutation matrix
       swaps : List of row swaps performed


   See Also
   ========


   fflu : Fraction-free LU decomposition


   References
   ==========
   .. [1]  Golub, G. H., & Van Loan, C. F. (2013). Matrix Computations
          (4th edition). Johns Hopkins University Press.
   .. [2]  Corless, R. M., & Jeffrey, D. J. (1997). Fraction-Free
           Matrix Factors: New Forms for LU and QR Factors.
           SIAM Journal on Matrix Analysis and Applications,
           18(3), 639–655. https://doi.org/10.1137/S0895479895290954
   """
   m, n = a.shape
   K = a.domain


   if not K.is_Field:
       raise DMDomainError("Division-based LU decomposition requires a field")


   U = a.copy()
   L = a.zeros((m, m), K)
   P = a.eye(m, K)
   swaps = []


   for i in range(min(m, n)):
       # Find pivot
       pivot_row = i
       pivot_val = abs(U[i][i])


       for k in range(i + 1, m):
           if abs(U[k][i]) > pivot_val:
               pivot_val = abs(U[k][i])
               pivot_row = k


       if pivot_val == K.zero:
           continue  # Skip if the column is entirely zero


       # Swap rows if necessary
       if pivot_row != i:
           U[i, :], U[pivot_row, :] = U[pivot_row, :], U[i, :]
           P[i, :], P[pivot_row, :] = P[pivot_row, :], P[i, :]
           swaps.append((i, pivot_row))
           # Swap L elements above current row
           L[i, :i], L[pivot_row, :i] = L[pivot_row, :i], L[i, :i]


       # Compute multipliers and eliminate
       for j in range(i + 1, m):
           L[j][i] = U[j][i] / U[i][i]
           for k in range(i, n):
               U[j][k] -= L[j][i] * U[i][k]


   # Fill diagonal of L with ones
   for i in range(min(m, n)):
       L[i][i] = K.one


   return L, U, P, swaps
```

The division based LU algorithm will also be implemented in SDM(Sparse Domain Matrix , DFM(Dense Flint Matrix) and Domainmatrix.py which is the high level interface function. To wrap up this implementation as a deliverable. I will also update the test_DomainMatrix_lu() which is located in    sympy/polys/matrices/tests/test_domainmatrix.py

### Deliverable 2 ( implement upper and lower triangular solvers for LU and FFLU) 

Here is my proposed implementation of the upper and lower triangular solvers for LU/FFLU 

```python3
def lu_lower_solve(a, b):
   """Solve Lx = b where L is lower triangular from LU decomposition.


   Parameters
   ==========
   b : DDM
       The right-hand side matrix


   Returns
   =======
   x : DDM
       Solution to the system Lx = b


   See Also
   ========
   lu_upper_solve
   fflu_lower_solve
   fflu_upper_solve
   """
   m, n = a.shape
   m2, o = b.shape
   a._check(a, 'lu_lower_solve', b, m, m2)
   if not a.domain.is_Field:
       raise DMDomainError("lu_lower_solve requires a field")


   x = b.copy()
   K = a.domain


   # Forward substitution
   for i in range(m):
       for j in range(i):
           for k in range(o):
               x[i][k] -= a[i][j] * x[j][k]


   return x

```

```python3
def lu_upper_solve(a, b):
   """Solve Ux = b where U is upper triangular from LU decomposition.


   Parameters
   ==========
   b : DDM
       The right-hand side matrix


   Returns
   =======
   x : DDM
       Solution to the system Ux = b


   See Also
   ========
   lu_lower_solve
   fflu_lower_solve
   fflu_upper_solve
   """
   m, n = a.shape
   m2, o = b.shape
   a._check(a, 'lu_upper_solve', b, m, m2)
   if not a.domain.is_Field:
       raise DMDomainError("lu_upper_solve requires a field")


   x = b.copy()
   K = a.domain


   # Back substitution
   for i in range(m-1, -1, -1):
       if a[i][i] == K.zero:
           raise DMDomainError("Matrix is singular")
       for j in range(i+1, n):
           for k in range(o):
               x[i][k] -= a[i][j] * x[j][k]
       for k in range(o):
           x[i][k] = K.quo(x[i][k], a[i][i])


   return x
```

```python3
def fflu_lower_solve(self, L, b):
   """
   Solve Lx = b where L is lower triangular from fraction-free LU.
   """
   m, n = L.shape
   m2, o = b.shape
   self._check(L, 'fflu_lower_solve', b, m, m2)


   x = b.copy()
   K = self.domain


   # Forward substitution with fraction-free operations
   for i in range(m):
       if L[i][i] == K.zero:
           raise DMDomainError("Matrix is singular")
       for k in range(o):
           # Subtract the contributions from previous rows
           for j in range(i):
               x[i][k] = x[i][k] - L[i][j] * x[j][k]
           # Divide by the diagonal element
           x[i][k] = K.exquo(x[i][k], L[i][i])


   return x
```

```python3
def fflu_upper_solve(self, U, b):
   """
   Solve Ux = b where U is upper triangular from fraction-free LU.
   """
   m, n = U.shape
   m2, o = b.shape
   self._check(U, 'fflu_upper_solve', b, m, m2)


   x = b.copy()
   K = self.domain


   # Back substitution with fraction-free operations
   for i in range(m - 1, -1, -1):
       if U[i][i] == K.zero:
           raise DMDomainError("Matrix is singular")
       for k in range(o):
           # Subtract the contributions from subsequent rows
           for j in range(i + 1, n):
               x[i][k] = x[i][k] - U[i][j] * x[j][k]
           # Divide by the diagonal element
           x[i][k] = K.exquo(x[i][k], U[i][i])


   return x
```

### Deliverable 3 (Implement numerically stable LU decomposition version for floats) 

To achieve numerical stability I will be leveraging the mpmath library in my implementation  of the stable LU decomposition version for floats. Here is how I plan to implement a numerical stable LU version for floats. 

```python3
def float_lu(a):
   """
   Numerically stable LU decomposition using mpmath
   for floating-point  arithmetic.


   Explanation
   ===========


   This method implements a numerically stable version of LU decomposition
   specifically designed for floating-point computations using mpmath's high
   precision capabilities. It uses partial pivoting and careful scaling to
   maintain numerical stability.


   Returns:
       L : Lower triangular matrix
       U : Upper triangular matrix
       P : Permutation matrix
       swaps : List of row swaps performed


   Notes
   =====


   This implementation:
   1. Uses mpmath's high precision arithmetic
   2. Implements partial pivoting for stability
   3. Handles ill-conditioned matrices better than standard LU
   4. Automatically scales matrix entries to avoid overflow/underflow


   See Also
   ========


   lu : Doolittle LU decomposition
   fflu : Fraction-free LU decomposition


   References
   ==========
   .. [1] Higham, N. J. (2002). Accuracy and Stability 
          of Numerical Algorithms (2nd ed.). Society for 
          Industrial and Applied Mathematics.
   .. [2] Demmel, J. W. (1997). Applied Numerical Linear Algebra.
          Society for Industrial and Applied Mathematics.
   """
   from mpmath import mp, mpf, matrix, norm


   m, n = a.shape
   K = a.domain


   # Convert DDM to mpmath matrix for high precision operations
   A_mp = matrix(m, n)
   for i in range(m):
       for j in range(n):
           A_mp[i, j] = mpf(str(a[i][j]))


   # Initialize matrices
   U_mp = A_mp.copy()
   L_mp = mp.matrix(m, m)
   P_mp = mp.eye(m)
   swaps = []


   # Get matrix scaling factor to avoid overflow/underflow
   scale = mp.mpf('1.0') / norm(A_mp, 'F')
   U_mp *= scale


   # Machine epsilon for current precision
   eps = mp.mpf('2.0')**(-mp.prec)


   for i in range(min(m, n)):
       # Find pivot using partial pivoting
       pivot_row = i
       pivot_val = abs(U_mp[i, i])


       for k in range(i + 1, m):
           if abs(U_mp[k, i]) > pivot_val:
               pivot_val = abs(U_mp[k, i])
               pivot_row = k


       # Check for numerical singularity
       if pivot_val < eps:
           continue


       # Perform row swap if necessary
       if pivot_row != i:
           for j in range(n):
               U_mp[i, j], U_mp[pivot_row, j] = U_mp[pivot_row, j], U_mp[i, j]
           for j in range(i):
               L_mp[i, j], L_mp[pivot_row, j] = L_mp[pivot_row, j], L_mp[i, j]
           P_mp[i, :], P_mp[pivot_row, :] = P_mp[pivot_row, :].copy(), P_mp[i, :].copy()
           swaps.append((i, pivot_row))


       # Compute multipliers and perform elimination
       for j in range(i + 1, m):
           L_mp[j, i] = U_mp[j, i] / U_mp[i, i]
           for k in range(i, n):
               U_mp[j, k] -= L_mp[j, i] * U_mp[i, k]


   # Set diagonal elements of L to 1
   for i in range(min(m, n)):
       L_mp[i, i] = mp.one


   # Convert back to DDM format
   L = a.zeros((m, m), K)
   U = a.zeros((m, n), K)
   P = a.zeros((m, m), K)


   for i in range(m):
       for j in range(m):
           if i >= j:
               L[i][j] = K(str(L_mp[i, j]))
           if j < n:
               U[i][j] = K(str(U_mp[i, j] / scale))
           P[i][j] = K(str(P_mp[i, j]))


   return L, U, P, swaps
```

### Deliverable 4 : The next task I plan to achieve is to integrate LU-based solving into core SymPy functions (RREF, Inverse and Nullspace)
For better performance and also  utilize LU for computing matrix inverse, RREF, and null space efficiently.
The LU and FFLU can be leveraged in a lot of matrix methods but for the scope of this proposal and the time constraints of GSOC. I will only be utilizing LU and FFLU in a few matrix methods. Sympy isn't just a community, project or symbolic maths library, it is a project where a developer can do meaningful and life work. My ultimate goal is to make the LU decomposition in sympy’s domainmatrix complete by adding the variants that are not yet implemented and to achieve that i will be extending my contributions and work post GSOC 2025. Here are the matrix methods I plan to compute LU with.

Computing RREF with LU in sympy/polys/matrices/ddm.py

```python3
def rref(a):
   """Reduced-row echelon form of a and list of
    pivots using LU decomposition.


   See Also
   ========


   sympy.polys.matrices.domainmatrix.DomainMatrix.rref
       Higher level interface to this function.
   """
   K = a.domain
   if K.is_RealField or K.is_ComplexField:
       # For floating-point fields, use float_lu and then convert to RREF
       L, U, P, swaps = a.float_lu()
       # Apply row operations to U to get RREF
       ref = U.copy()
       pivots = ddm_irref(ref, _partial_pivot=True)
       return ref, pivots
   elif K.is_Field:
       L, U, P, swaps = a.lu()
       ref = U.copy()
       pivots = ddm_irref(ref, _partial_pivot=False)
       return ref, pivots
   else:
       # For exact domains ,use fflu and ddm_irref_den
       P, L, D, U = a.fflu()
       ref = U.copy()
       denom, pivots = ddm_irref_den(ref, K)
       return ref, pivots

```
To compute Matrix inverse with LU, I implemented a ddm_fflu_solve helper in sympy/polys/matrices/dense.py to maintain codebase consistency. 

```python3
def ddm_fflu_solve(x, P, L, D, U, b):
 """Helper function for solving a system using 
   fraction-free LU decomposition.


  Solves the system PLDUx = b where P, L, D, U 
  come from fflu  decomposition.


  See Also
  ========
  ddm_ilu_solve
   fflu
   """
   m, n = L.shape
   o = b.cols
   K = L.domain


   # Apply permutation: c = Pb
   c = b.copy()
   for i, pi in enumerate(P):
       if i != pi:
           c[i], c[pi] = c[pi], c[i]


   # Forward substitution with L: Ly = c
   y = c.copy()
   for i in range(m):
       for j in range(i):
           for k in range(o):
               y[i][k] = K.exquo(L[i][i] * y[i][k] - L[i][j] * y[j][k], L[j][j])


   # Apply D⁻¹: z = D⁻¹y
   z = y.copy()
   for i in range(m):
       for k in range(o):
           z[i][k] = K.exquo(z[i][k], D[i][i])


   # Back substitution with U: Ux = z
   x[:] = z
   for i in range(m - 1, -1, -1):
       for j in range(i + 1, m):
           for k in range(o):
               x[i][k] = K.exquo(U[i][i] * x[i][k] - U[i][j] * x[j][k], U[j][j])


   return x
```

Then the ddm_fflu_solve helper in sympy/polys/matrices/dense.py will be called along with its counterparts in sympy/polys/matrices/ddm.py

```python3
from .dense import ( ddm_fflu_solve )

def inv(a):
   """Inverse of a matrix using appropriate LU decomposition.


   See Also
   ========


   sympy.polys.matrices.domainmatrix.DomainMatrix.inv
       Higher level interface to this function.
   """
   m, n = a.shape
   if m != n:
       raise DMNonSquareMatrixError("Matrix must be square")


   K = a.domain
   ainv = a.zeros((m, m), K)


   if K.is_Field:
       # For field domains, use the optimized ddm_iinv
       ddm_iinv(ainv, a, K)
   elif K.is_RealField or K.is_ComplexField:
       # For floating-point domains, use float_lu
       L, U, P, swaps = a.float_lu()
       I = a.eye(m, K)
       ddm_ilu_solve(ainv, L, U, swaps, I)
   else:
       # For exact non-field domains, use fflu
       P, L, D, U = a.fflu()
       I = a.eye(m, K)
       ddm_fflu_solve(ainv, P, L, D, U, I)


   return ainv
```

Computing nullspace with LU in sympy/polys/matrices/ddm.py
The nullspace implementation uses the rref implementation above to get the RREF. 

```python3
def nullspace(a):
   """Compute nullspace using LU decomposition based on domain.
   Returns
   =======
   basis : DDM
       Matrix whose rows form a basis for the nullspace
   nonpivots : list
       List of non-pivot columns
   """
   # Use rref to get the RREF form using appropriate LU
   rref, pivots = a.rref()
   return rref.nullspace_from_rref(pivots)
```

Integrate LU based solving in solve. 

```python3
def solve(a, b):
   """Solve Ax = b using appropriate LU decomposition."""
   K = a.domain
   if K.is_RealField or K.is_ComplexField:
       L, U, P, swaps = a.float_lu()
       x = a.zeros((a.shape[1], b.shape[1]), K)
       ddm_ilu_solve(x, L, U, swaps, b)
   elif K.is_Field:
       L, U, P, swaps = a.lu()
       x = a.zeros((a.shape[1], b.shape[1]), K)
       ddm_ilu_solve(x, L, U, swaps, b)
   else:
       P, L, D, U = a.fflu()
       x = a.zeros((a.shape[1], b.shape[1]), K)
       ddm_fflu_solve(x, P, L, D, U, b)
   return x
```

```python3
def fflu_solve(a, b):
   """Solve Ax = b using fraction-free LU decomposition."""
   P, L, D, U = a.fflu()
   x = a.zeros((a.shape[1], b.shape[1]), a.domain)
   ddm_fflu_solve(x, P, L, D, U, b)
   return x
```

To wrap up my implementations as Deliverables, i will be updating the test files of `test.nullspace.py`, `test.inverse.py` and `test.rref.py`

### Deliverable 5: Performance Benchmarking Report for Division-Based LU and Fraction-Free LU

Objective: Conduct a comprehensive performance benchmarking analysis to evaluate and compare the efficiency of division-based LU decomposition and fraction-free LU decomposition algorithms.
Tasks:
1. Benchmarking: Design and execute a series of benchmarks to measure execution time and resource usage for both algorithms under various conditions.

   Variables to Test:

     * Different matrix domains (e.g rational, integer)

     * Various matrix shapes (square, rectangular)

     * Different matrix densities (sparse, dense)

2. Data Collection: Collect and record performance metrics, including:
    Execution time

    * Memory usage

    * Accuracy of results

Expected Outcome: A detailed report summarizing the findings, including:
Comparative performance metrics for division-based LU and fraction-free LU across different test cases.
Analysis of when to use each algorithm based on matrix characteristics and performance results.
Recommendations for optimal algorithm selection based on specific scenarios.

# Project Timeline 

During the summer of code, I will be committing 40 hours/week on my project.

### Week 1 : June 2 - June 8. ( 40hrs/week )

Community Bonding Period, Project Roadmap and high priorities discussion

I have already laid the foundation of the entire project pre GSOC period by getting the fraction-free LU algorithm pull request [merged](https://github.com/sympy/sympy/pull/27423) so the discussion about leveraging it in different matrix methods will be a breeze and comprehensive. 


### Week 2 & 3 : June 9 -  june 22  ( 40hrs/week ) 

* Implementation of division based LU in low level interface functions (ddm.py, sdm.py, _dfm.py) and high level interface function (domainmatrix.py) 

* update the test_domainmatrix_lu in test-domainmatrix.py and submit a pull request for review. 

### Week 4 : June 23 - June 29 ( 40hrs/week ) 


* implementation of  upper and lower triangular solvers for LU and FFLU at low level  (ddm.py, sdm.py, _dfm.py) and high level (domainmatrix.py) 

* Write comprehensive test for both upper and lower triangular solvers of LU and FFLU and submit a pull request for review 

### Week 5 : June 30 - July 6 

Write and publish a blog post about my fraction-free LU decomposition and division based LU decomposition algorithms in sympy domainmatrix.

### Week 6 : July 7 - July 13 ( 40hrs/week ) 

Work on outstanding Pull Requests and issues. 

### July 14 - july 18  (40hrs/week ) Submit my work for Mid-term evaluation.

* Implementation of fraction-free LU decomposition algorithm for DomainMatrix

* Implementation of division based LU decomposition algorithm for DomainMatrix

* Implementation of upper and lower triangular solvers for DomainMatrix LU and FFLU.

### Week 7 & 8 : July 18 - july 27 (40hrs/week )

* Implement numerically stable LU decomposition version for floats in DomainMatrix.

* Write a comprehensive tests for DomainMatrix float-lu version 

* Submit float_lu pull request for review. 

### Week 9 & 10 :  July 28 to Aug 10 (40hrs/week )

* Integrate LU based solving in core sympy functions like matrix inverse, rref and nullspace. 

* Update test.rref.py, test_nullspace.py and test_inverse.py

* Submit a pull request for computing matrix inverse with LU in DomainMatrix

* Submit a pull request for computing rref with LU in DomainMatrix

* Submit a pull request for computing nullspace with LU in DomainMatrix.

### Week 11 & 12 : Aug 11 - August 25 (40hrs/week )

Conduct a comprehensive performance benchmarking analysis to evaluate and compare the efficiency of division-based LU decomposition and fraction-free LU decomposition algorithms in DomainMatrix.

### August 25 - September 1 - 18:00 UTC

Final week: GSoC contributors submit their final work product and their final mentor evaluation (standard coding period)

### Post-GSoC Plans

The LU decomposition serves as a foundational building block for numerous computational algorithms, including the QRD decomposition in SymPy’s DomainMatrix. Given its significance, this is a project that deserves dedicated time and effort. My ultimate goal is to ensure the LU implementation is robust and complete. If any pull requests or tasks remain unfinished during the summer of GSoC 2025, I am committed to extending my work beyond the program to see them through.
SymPy is a platform where developers can engage in meaningful and impactful work. With my passion for linear algebra, perseverance, and determination, I am confident in my ability to deliver on the goals I have set. It would bring me immense joy to see fellow SymPy developers and contributors benefit from the algorithms proposed in this project in the future.
I am deeply grateful for the mentorship of key SymPy members like Oscar Benjamin [@oscarbenjamin](https://github.com/oscarbenjamin) and S.Y. Lee [sylee957](https://github.com/sylee957), whose guidance has been invaluable to my contributions. I look forward to staying connected with the organization and continuing to contribute in meaningful ways. In fact, I aspire to give back by mentoring future GSoC participants, helping others grow just as I have.

### Related Work

Similar work on the Fraction free LU algorithm was done by Tomasz Pytel in the sympy codebase. His Fraction free LU implementation can be found here:  https://github.com/sympy/sympy/blob/master/sympy/matrices/decompositions.py#L1067C1-L1125C23 . 
Also similar work was also done by Oscar Benjamin in the python flint library. His Fraction free LU implementation can be found here : 
https://github.com/flintlib/python-flint/pull/261

The difference between my approach and Tomasz Pytel approach are: 

* Pivoting Logic : My approach uses rank based approach with permutation indices while the approach by Tomasz Pytel uses loop based approach with direct swaps. 

* Zero column Handling: My approach explicitly skips columns with all zeros while the approach by Tomasz Pytel does not handle zero columns explicitly. 

* Handling of edge cases : My implementation handles wide matrices,  2 x n matrices with zero pivots which require row swaps.

* Construction of P, L,D matrices. My implementation constructs P matrix using permutation indices while the approach by Tomasz Pytel above constructs P by swapping rows directly. 

* My approach also constructs L as a lower triangular matrix with pivots on the diagonal and multiplier below the diagonal.

* My approach aligns with oscar benjamin’s python flint approach and it gives exact results when computation is performed.

### Research paper on related work

W. Zhou & D.J. Jeffrey, "Fraction-free matrix factors: new forms for LU and QR factors".     Frontiers in Computer Science in China, Vol 2, no. 1, pp. 67-80, 2008.

### Why fraction-free and division based LU algorithms

The LU decomposition (or LU factorization) is a method used in linear algebra to decompose a matrix into the product of a lower triangular matrix (L) and an upper triangular matrix (U). This decomposition is useful for solving systems of linear equations, inverting matrices, and computing determinants. Two variants of LU decomposition are the fraction-free LU algorithm and the division-based LU algorithm

What excites me about this project is that I am making contributions to sympy at the most important time where the project only has traditional based LU method and it needs the fraction free and division based LU algorithm to make its LU implementation complete because a good implementation of LU is the foundation for many other things so it is worth spending quality time on during the summer in other to make this things in place for sympy’s domainmatrix. By implementing the fraction free and division based LU algorithms in sympy’s domainmatrix , and by making them the default matrix method for a lot of cases I will be making a lot of sympy linear equation solving code go through a single place which will bring faster computation in sympy. The ultimate goal of the project is to lay the foundation for many other algorithms that need exactness and numerical stability. The other reasons why i am excited about this project are as follows: 

1. Challenging and Rewarding: implementing a fraction free algorithm is challenging due to its computational complexity and the need to handle common factors efficiently. successfully overcoming these challenges is high rewarding as it demonstrates my grit, determination and my problem solving skills which will make my resume and work experience stronger.  
2. Relevance : LU decomposition is a fundamental tool in linear algebra and understanding its variants is essential for advanced studies in mathematics and Engineering. Also the project has practical relevance in fields like machine learning, scientific computing and cryptography( which i have strong interest in as a FOSS bitcoin developer)

As a python developer who loves Data structure and Algorithms. i chose to work on fraction free and division based LU algorithms because of my: 
1. Interest in Linear algebra : I am fascinated with the power of linear algebra and want to explore one of its most important algorithms in depth. 

2. Application-Oriented goals: I want to apply LU decomposition to solve real world problems such as optimizing cryptographic algorithms and improving numerical solvers in sympy. 

3. Skill Development: working on fraction free and division based LU algorithms will enhance my skills in algorithm design, numerical analysis and software development which are valuable in academia and software industry.

### Skills and Qualifications for the project

I have a B.Eng Qualification in Computer engineering, during my undergraduate my relevant coursework consists of: 

* MATHS 102 : Linear algebra

* MATHS 106 : Vectors and Dynamics

* MATHS 243 : Methods of Linear algebra I

* MATHS 244 : Methods of Linear Algebra II 

* MATHS 441:  Numerical Analysis

Outside Academia I have also taken the [Real world Maths (RWM: 102 ) Algebra course](https://learn.saylor.org/course/view.php?id=39) on saylor.org to increase my knowledge on algebra, linear equations and polynomials. I also took the Matrices course on [geeksbygeeks](https://www.geeksforgeeks.org/matrices/) to increase my knowledge on Matrices and LU decomposition. I am suited to work on the Fraction free and Division based LU algorithms project because I have the confluence of knowledge to bring the project to live. And this includes ( My Computer Engineering degree, my maths skills, my software development skills, my algorithms skills, my problem solving skills and my python programming experience.)


# References 

1. Nakos, G. C., Turner, P. R., & Williams, R. M. (1997). Fraction-free algorithms for linear and polynomial equations.
   ACM SIGSAM Bulletin, 31(3), 11-19. https://doi.org/10.1145/271130.271133

2. Middeke, J.; Jeffrey, D.J.; Koutschan, C. (2020), "Common Factors in Fraction-Free Matrix Decompositions", Mathematics
   in Computer Science, 15 (4): 589–608, arXiv:2005.12380, doi:10.1007/s11786-020-00495-9

3. https://en.wikipedia.org/wiki/Bareiss_algorithm 

4. W. Zhou & D.J. Jeffrey, "Fraction-free matrix factors: new forms for LU and QR factors". Frontiers in Computer 
   Science in China, Vol 2, no. 1, pp. 67-80, 2008.

5. Golub, G. H., & Van Loan, C. F. (2013). Matrix Computations (4th edition). Johns Hopkins University Press. 

6. Corless, R. M., & Jeffrey, D. J. (1997). Fraction-Free Matrix Factors: New Forms for LU and QR Factors. SIAM Journal
   on Matrix Analysis and Applications, 18(3), 639–655. https://doi.org/10.1137/S0895479895290954

7. Higham, N. J. (2002). Accuracy and Stability of Numerical Algorithms (2nd ed.). Society for Industrial 
   and Applied Mathematics.

8. Demmel, J. W. (1997). Applied Numerical Linear Algebra. Society for Industrial and Applied Mathematics.
