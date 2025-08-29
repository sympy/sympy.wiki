## Project Details

**Contributor:** Jatin Bhardwaj

**Mentors:** Aaron Meurer, Oscar Benjamin

**Blog:** https://jatinbhardwaj-093.github.io/JB/blogs


## Project Overview

SymPy offered two primary methods for series evaluation: the global `series` method and the `rs_*` methods from the `polys/ring_series.py` module. The `ring_series` module was introduced because the global `series` method suffered from significant performance issues, due to its reliance on SymPy's general expression trees. Furthermore, many series expansions were computed using direct formulas rather than more efficient algorithms.

While the `rs_*` methods provided a much faster alternative by implementing efficient algorithms within specific coefficient domains, they had a major drawback. Internally, they relied on `Poly` objects, creating a mathematical inconsistency, as polynomials are finite structures, while series are conceptually infinite. Moreover, these methods existed as standalone functions, and their combined usage through the `rs_series` method, which accepted a mix of `Expr` and `Poly` types, resulted in an unintuitive and cumbersome user experience.

This project resolves these issues by introducing a **power series ring implementation** integrated directly into SymPy's domain system. A key objective was to achieve high performance by leveraging `python-flint` for core computations (`fmpz_series`, `fmpq_series`), providing a faster and more powerful alternative to native Python implementations.

## Project Work

The project's implementation can be broken down into several key achievements:

### 1. A Two-Layered Ring Architecture

The core of the project is a new two-layered architecture for series rings, which cleanly separates internal computation from the user-facing API.

* **Low-Level Rings:** These rings handle all core computations and algorithms. They are specialized for a particular ground domain (currently `ZZ` and `QQ`) and implementation backend. The Python and Flint implementations are separated into their respective files (`ringpython` and `ringflint`) for modularity.
    * `ringpython`: `PythonPowerSeriesRingZZ`, `PythonPowerSeriesRingQQ`
    * `ringflint`: `FlintPowerSeriesRingZZ`, `FlintPowerSeriesRingQQ`
* **High-Level Rings:** These are the top-level rings designed for user interaction. They serve as the underlying structure for the public-facing `Domain` and `Element` classes, providing a clean and consistent interface.

For the Python-based implementation, a series element is represented by a tuple `(coeffs_list, precision)`. The coefficient list follows SymPy's dense polynomial ordering `[a_n, a_{n-1}, ..., a_0]`. This design choice allows the new series module to leverage the highly optimized functions for arithmetic and manipulation already present in the `polys` module. To maintain mathematical correctness, the `precision` can be `None`, signifying that the series is exact (i.e., it is a polynomial and not a truncated series).

### 2. Optimization of Series Arithmetic

A significant part of the work involved optimizing polynomial operations specifically for capped-precision series. Since series operations only need to be correct up to a given precision, algorithms can terminate early, yielding substantial performance gains. New methods were added to `densearith` and `densetools` with the naming convention `dup_series_*` to implement these optimizations for critical operations such as multiplication, powering, composition, and reversion.

### 3. Expanded Functionality and Final API

The functionality of the new rings was extended by adding support for transcendental functions (e.g., `tan`, `sin`, `exp`) that have well-defined series expansions over the given ground domain.

The final phase wrapped all the low-level work into a proper, user-facing element type and domain, introducing two primary ring structures:

* **`PowerSeriesRingRing`**: A power series ring over a simple ring domain (e.g., `ZZ`).
* **`PowerSeriesRingField`**: A power series ring over a simple field domain (e.g., `QQ`).

Finally, the `power_series_ring` helper function was updated to automatically select the appropriate ring type based on the domain and provide the ring and its generator.

---

### Summary of Merged Pull Requests

* **[PR #28109](https://github.com/sympy/sympy/pull/28109):** Implemented the foundational low-level ring architecture for both Python and Flint backends.
* **[PR #28208](https://github.com/sympy/sympy/pull/28208):** Introduced optimized `dup_series_*` methods for efficient capped-precision arithmetic.
* **[PR #28273](https://github.com/sympy/sympy/pull/28273):** Added support for transcendental function expansions.
* **[PR #28325](https://github.com/sympy/sympy/pull/28325):** Introduced the high-level element types, domains, and the final user-facing `power_series_ring` API.

### Usage Example

```python
>>> from sympy import ZZ, QQ
>>> from sympy.polys.series import power_series_ring

# Create a ring over integers with default precision 6
>>> RZ, xz = power_series_ring("x", ZZ)

# Create a ring over rationals with precision 5
>>> RQ, x = power_series_ring("x", QQ, 5)

>>> RZ
Power Series Ring in x over ZZ of size 6
>>> type(xz)
sympy.polys.series.ring.PowerSeriesElement

# Perform operations like inversion and expansion.
>>> RQ.inverse(1 + x + x**2)
1 - x + x**3 - x**4 + O(x**5)

>>> RQ.tan(x)
x + 1/3*x**3 + O(x**5)
```

## Future Work 

While this project has successfully laid a new foundation for series in SymPy, it is just the beginning for this module. The roadmap ahead includes several key areas for improvement and expansion:

1. Finalize the PowerSeriesRing Domain Implementation: The current Domain class for the power series ring is experimental and incomplete. A critical next step is to finalize this implementation to  integrated with the rest of SymPy's domain ecosystem.

2. Extend Support for Additional Domains: The current framework is built upon integer (ZZ) and rational (QQ) coefficient domains. Future work should involve adding support for other important domains, like: RR, CC and more. This would  open the opportunity to implement series expansions for a much wider range of mathematical functions.

3. Improve High-Level Integration: it would be beneficial to integrate this new module into a higher-level series function for faster performance. A straight way to achieve this is to create another layer above the existing rings that would control conversions and the expansion of the ring itself, as needed for a particular series operation. However, it would be much better to add some more domain implementation first, so we have a clearer understanding of how to design this new, higher-level class.

## Conclusion
This Google Summer of Code project has been an invaluable learning experience, significantly boosting my technical skills and giving me firsthand experience with a large, collaborative codebase.

I am deeply grateful to my mentor, Oscar Benjamin (@oscarbenjamin), for his excellent guidance. His detailed code reviews and support in navigating complex problems were instrumental, and he patiently helped me work through every challenge.

It was a great opportunity to contribute to the supportive SymPy community. I look forward to staying involved and helping it grow in the future.