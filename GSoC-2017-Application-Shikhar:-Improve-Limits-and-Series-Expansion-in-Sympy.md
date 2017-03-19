# Improve Limits and Series Expansion in Sympy

Note: This is just a rough outline of my proposal.

This is the work I wish to do in `Limits and Series Expansion` module.
I would be adding the intricacies soon.

**Series:**
1. Improvements in checking if the series is convergent :
	1. Checking convergence of more than 1 variable series.
	2. Selectively applying `Raabe's Test`, `Logarithmic Test` and other convergence tests.
	3. `Acceleration Methods for Slowly Convergent Sequences`
	like `E - algortithm`, `Levin's Transformations`.
	refer thesis : (http://www.cis.twcu.ac.jp/~osada/thesis_osada.pdf)
2.  Step Further in `rs_series` module (Addition of More Functions to this module).  
3.  Improving Performance of `Formal Power Series` and removing `XFAILS`. 
4.  Implementation: `Order` about a point that is not `0`.
5.  Improvements in Asymptotic Series.
6.  Improving Performance of `Limits of Sequences` and removing `XFAILS`. 
  
**Limits:** 
1. Implementation : `Limits` of `HyperGeometric Function`
2. Extension of Limits to Complex as in Maple 
3. Fixing Bugs in Limits

If you wish to suggest some changes in this outline please feel free to do so.
Message : https://groups.google.com/forum/#!topic/sympy/TIJpImOKm0A.