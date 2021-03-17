# Introduction

Below is a roadmap for developing a robust and general first order ODE solver for SymPy. I will focus for now on explicit first order ODEs of the form $\frac{dy}{dx}=\omega(x,y)$. A first order ODE solver is important as it can function as a basis for other ODE solvers. Many ODEs can be reduced to the problem of solving a first order ODE, and even PDEs can be transformed into first order second order ODEs. It is therefore important that components of the solver can be reused by other solvers. Furthermore, one should keep in mind that it can be notoriously difficult to find compact (in terms of expression length), explicit analytic solutions of any ODE. Sometimes one is not even interested in such an expression but in, say, the integrating factor, first integral, invariant algebraic curves or symmetry generator of an ODE. A solver that returns any or all of these 'solutions' is more valuable than a solver that just returns a (sometimes very ugly) expression, or nothing at all. So what is a viable approach?

# Fundamental solvers for first order ODEs (1-ODEs)

Some ODE solver methods are more fundamental than others, in the sense that they can be considered specializations of a more general method. 
Some ODEs do not need any solving, as they can be integrated immediately, like separable ODEs of the form $\frac{dy}{dx}=\frac{f(x)}{g(y)}$. However, it can be difficult sometimes to see if an ODE is separable, for instance the ODE 

$$ \frac{dy}{dx} = e^{x^2+y^2}\cdot \cos(x+y) + \cos(x-y) $$

is separable. One could try to manipulate the expression until it has the form $f(x) \cdot g(y)$ but structured methods of finding out when an ODE is separable or not exist, see e.g. the paper of J.A. Cid [A simple method to find out if an ordinary differential equation is separable](http://angelcid.webs.uvigo.es/Archivos/Papers/IJMEST.pdf)

As for the separable ODE, also exact 1-ODEs and linear 1-ODEs can be solved almost directly by integration. Many well-known 1-ODEs have their own special solution methods, and a natural way to extend capabilities of the ODE solver is by simply adding more and more specialized solution methods for specific ODEs. But woudldn't it be better if there was one general method that can solve all first order ODEs, or at least very large classes of ODEs, so we do not need all these dedicated solvers? So which solution methods exist that can solve the largest class of 1-ODEs? 

# Symmetry methods

A very general method to tackle differential equations are symmetry methods. A symmetry is basically a coordinate transformation that leaves the equation unchanged (an invariant transformation). For a quick introduction, see [Peter E. Hydon, Symmetry Methods for Differential Equations](https://www.kent.ac.uk/smsas/personal/ph282/sym.htm), or [H. Stephani, Differential Equations](https://www.cambridge.org/core/books/differential-equations/9F1F7B70B46A5F56F90A58483E98F563). 
The high level idea is to find a Lie symmetry $[\xi,\eta]$ (after Sophus Lie, pronounced Lee), and with this Lie symmetry construct an integrating factor. The integrating factor transforms the ODE into an exact ODE, which we know how to solve. So when you find a symmetry of a first order ODE, you solve the ODE. How do we find symmetries? For first order ODEs, we have to find a solution $[\xi,\eta]$ of the linearized symmetry condition:

$$ \eta_x + (\eta_y-\xi_x)\omega - \xi_y\omega^2 = \xi\omega_x + \eta\omega_y$$

This is a linear PDE in the two variables $[\xi,\eta]$. Since most 1-ODEs have very simple symmetries, we could try a couple of symmetries to see if we can find one that works. The simplest symmetry is $[\xi,\eta]=[1,0]$. If we fill that into our symmetry generator, we get:

$$ 0 + (0 - 0)\cdot\omega - 0\cdot\omega^2 = \xi\omega_x + 0\cdot\omega_y $$
which leads to $\omega_x=0 $, or in other words $[\xi,\eta]=[1,0]$ the symmetry of the ODE $\frac{dy}{dx}=\omega(y)$. You can probably guess the ODE that has the symmetry $[0,1]$.

The most general expression for a symmetry that we can still manage to solve is $[F(x),P(x)y+Q(x)]$ and a solution method is given by [Kolokolnikov and Cheb-Terrab, First order ODEs, Symmetries and Linear Transformations](https://arxiv.org/abs/math-ph/0007023).

To demonstrate the power of this method, a large collection of ODEs from the book of [E. Kamke, Differentialgleichungen](https://link.springer.com/book/10.1007/978-3-663-05925-7) was tested and this solver alone could solve 75% of the first order ODEs, including linear, separable, and exact ODEs. A robust symmetry method is the most general and the single most important algorithm for solving 1-ODEs. The keyword here is of course _robust_, as intermediate expressions during the computation can grow and a successful solution depends much on the quality of SymPy to be able to simplify such expressions. 
Of course, it is unnecessary to call such a powerful method when most of the input equations are linear ODEs or separable. But instead of calling the ODE solver and going through a list of solution methods for ODEs, continuing to the next one when the current solver fails, one could go through a list of solution methods for _symmetries_ of the ODE. This has three advantages. Firstly, the symmetry method is independent on pattern matching, making the method very robust in the sense that no equations that could be solved with the method are missed (assuming that all other functionalities like expression simplifiers work satisfyingly). A second advantage is that much larger classes of ODEs can be solver using symmetries, making its range of applicability much larger. And finally, this method can do more than just try to find a solution to the ODE: the symmetry generator can also return the solvable ODE class for a given symmetry.  


# Riccati ODE

The Riccati ODE is given by 

$$y' = a_0 + a_1y(x) + a_2y(x)^2$$

This ODE actually has symmetries of the form given in the paper of Kolokolnikov, but to find them we must solve a Riccati ODE. So Riccati ODEs need a special treatment. Kolokolnikov mentions a treatment for a couple of subclasses of Riccati ODEs, but a very important class is the rational Riccati ODE that has rational solutions. Many other rational ODEs can be solved by solving a rational Riccati ODE, see [Grasegger, Vo, Winkler, Computation of all rational solutions of first order algebraic ODEs](https://www3.risc.jku.at/publications/download/risc_5269/RISCReport1601.pdf)
Also, second order Linear ODEs with Liouvillian solutions can be solved by solving a Riccati ODE. A discussion on how to solve rational Riccati ODEs can be found in [Yuan, A Note on the Riccati Differential Equation](https://www.sciencedirect.com/science/article/pii/S0022247X0200536X) and in [Rational and algebraic solutions of first-order algebraic ODEs](https://www3.risc.jku.at/publications/download/risc_5387/PhDThesisThieu.pdf). 

# Nonliouvillian solutions
A number of 1-ODEs have Nonliouvillian solutions, and their solution can be written in terms of e.g. Bessel functions or hypergeometric functions. We have seen previously that a symmetry method is basically the search for a transformation that makes the ODE exact. Sometimes it is easier to search for a transformation into another equation that has a known solution. We could for instance transform the 1-ODE into a linear second order ODE and see if it is actually a Bessel ODE in disguise. For this we would then need a solver for second order ODEs that can deal with Nonliouvillian solutions, like [Chan, Cheb-Terrab, Non-Liouvillian solution for second order linear ODEs](https://dl.acm.org/doi/10.1145/1005285.1005299).

# How to continue

Here are some first steps:

A number of methods to find Lie symmetries and solve 1-ODEs already exist in SymPy. However, they can all be brought into the same symmetry solver class, thus greatly reducing code duplication. A clean-up and validation for solver performance (does it find and solve the solvable ODEs?) and robustness (will it not crash or get stuck during computations?) of the symmetry methods should be performed.   

Next to that, a solver for Rational Riccati ODEs should be implemented. The implementation should be modular, with separate routines available to determine the genus of the ODE, the moving and fixed poles, and the poles at infinity. These functions can then also be used separately and called by other solvers that have a need for them.   

Finally, we need the ODEs from Kamke and Murphy as the standard ODEs for solver performance testing. 

With these first steps, one can then proceed to implement solvers for general rational first order ODEs and for second order linear ODEs. With Riccati's solver available, one could also start with a module to construct the Janet base of second order linear ODEs. 

  
{
 "cells": [
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "Grabbed from https://github.com/odewahn/ipynb-examples.\n",
    "\n",
    "The Markdown parser included in IPython is MathJax-aware.  This means that you can freely mix in mathematical expressions using the [MathJax subset of Tex and LaTeX](http://docs.mathjax.org/en/latest/tex.html#tex-support).  [Some examples from the MathJax site](http://www.mathjax.org/demos/tex-samples/) are reproduced below, as well as the Markdown+TeX source."
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# Motivating Examples\n",
    "\n",
    "---\n",
    "\n",
    "## The Lorenz Equations\n",
    "\n",
    "### Source\n",
    "\n",
    "```latex\n",
    "\\begin{aligned}\n",
    "\\dot{x} & = \\sigma(y-x) \\\\\n",
    "\\dot{y} & = \\rho x - y - xz \\\\\n",
    "\\dot{z} & = -\\beta z + xy\n",
    "\\end{aligned}\n",
    "```\n",
    "\n",
    "### Display\n",
    "\n",
    "\\begin{aligned}\n",
    "\\dot{x} & = \\sigma(y-x) \\\\\n",
    "\\dot{y} & = \\rho x - y - xz \\\\\n",
    "\\dot{z} & = -\\beta z + xy\n",
    "\\end{aligned}"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## The Cauchy-Schwarz Inequality\n",
    "\n",
    "### Source\n",
    "\n",
    "```latex\n",
    "\\begin{equation*}\n",
    "\\left( \\sum_{k=1}^n a_k b_k \\right)^2 \\leq \\left( \\sum_{k=1}^n a_k^2 \\right) \\left( \\sum_{k=1}^n b_k^2 \\right)\n",
    "\\end{equation*}\n",
    "```\n",
    "\n",
    "### Display\n",
    "\n",
    "\\begin{equation*}\n",
    "\\left( \\sum_{k=1}^n a_k b_k \\right)^2 \\leq \\left( \\sum_{k=1}^n a_k^2 \\right) \\left( \\sum_{k=1}^n b_k^2 \\right)\n",
    "\\end{equation*}"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## A Cross Product Formula\n",
    "\n",
    "### Source\n",
    "\n",
    "```latex\n",
    "\\begin{equation*}\n",
    "\\mathbf{V}_1 \\times \\mathbf{V}_2 =  \\begin{vmatrix}\n",
    "\\mathbf{i} & \\mathbf{j} & \\mathbf{k} \\\\\n",
    "\\frac{\\partial X}{\\partial u} &  \\frac{\\partial Y}{\\partial u} & 0 \\\\\n",
    "\\frac{\\partial X}{\\partial v} &  \\frac{\\partial Y}{\\partial v} & 0\n",
    "\\end{vmatrix}  \n",
    "\\end{equation*}\n",
    "```\n",
    "\n",
    "### Display\n",
    "\n",
    "\\begin{equation*}\n",
    "\\mathbf{V}_1 \\times \\mathbf{V}_2 =  \\begin{vmatrix}\n",
    "\\mathbf{i} & \\mathbf{j} & \\mathbf{k} \\\\\n",
    "\\frac{\\partial X}{\\partial u} &  \\frac{\\partial Y}{\\partial u} & 0 \\\\\n",
    "\\frac{\\partial X}{\\partial v} &  \\frac{\\partial Y}{\\partial v} & 0\n",
    "\\end{vmatrix}  \n",
    "\\end{equation*}"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## The probability of getting \\(k\\) heads when flipping \\(n\\) coins is\n",
    "\n",
    "### Source\n",
    "\n",
    "```latex\n",
    "\\begin{equation*}\n",
    "P(E)   = {n \\choose k} p^k (1-p)^{ n-k} \n",
    "\\end{equation*}\n",
    "```\n",
    "\n",
    "### Display\n",
    "\n",
    "\\begin{equation*}\n",
    "P(E)   = {n \\choose k} p^k (1-p)^{ n-k} \n",
    "\\end{equation*}"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## An Identity of Ramanujan\n",
    "\n",
    "### Source\n",
    "\n",
    "```latex\n",
    "\\begin{equation*}\n",
    "\\frac{1}{\\Bigl(\\sqrt{\\phi \\sqrt{5}}-\\phi\\Bigr) e^{\\frac25 \\pi}} =\n",
    "1+\\frac{e^{-2\\pi}} {1+\\frac{e^{-4\\pi}} {1+\\frac{e^{-6\\pi}}\n",
    "{1+\\frac{e^{-8\\pi}} {1+\\ldots} } } } \n",
    "\\end{equation*}\n",
    "```\n",
    "\n",
    "### Display\n",
    "\n",
    "\\begin{equation*}\n",
    "\\frac{1}{\\Bigl(\\sqrt{\\phi \\sqrt{5}}-\\phi\\Bigr) e^{\\frac25 \\pi}} =\n",
    "1+\\frac{e^{-2\\pi}} {1+\\frac{e^{-4\\pi}} {1+\\frac{e^{-6\\pi}}\n",
    "{1+\\frac{e^{-8\\pi}} {1+\\ldots} } } } \n",
    "\\end{equation*}"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## A Rogers-Ramanujan Identity\n",
    "\n",
    "### Source\n",
    "\n",
    "```latex\n",
    "\\begin{equation*}\n",
    "1 + \\frac{q^2}{(1-q)}+\\frac{q^6}{(1-q)(1-q^2)}+\\cdots =\n",
    "\\prod_{j=0}^{\\infty}\\frac{1}{(1-q^{5j+2})(1-q^{5j+3})},\n",
    "\\quad\\quad \\text{for $|q|<1$}. \n",
    "\\end{equation*}\n",
    "```\n",
    "\n",
    "### Display\n",
    "\n",
    "\\begin{equation*}\n",
    "1 + \\frac{q^2}{(1-q)}+\\frac{q^6}{(1-q)(1-q^2)}+\\cdots =\n",
    "\\prod_{j=0}^{\\infty}\\frac{1}{(1-q^{5j+2})(1-q^{5j+3})},\n",
    "\\quad\\quad \\text{for $|q|<1$}. \n",
    "\\end{equation*}"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## Maxwell's Equations\n",
    "\n",
    "### Source\n",
    "\n",
    "```latex\n",
    "\\begin{aligned}\n",
    "\\nabla \\times \\vec{\\mathbf{B}} -\\, \\frac1c\\, \\frac{\\partial\\vec{\\mathbf{E}}}{\\partial t} & = \\frac{4\\pi}{c}\\vec{\\mathbf{j}} \\\\   \\nabla \\cdot \\vec{\\mathbf{E}} & = 4 \\pi \\rho \\\\\n",
    "\\nabla \\times \\vec{\\mathbf{E}}\\, +\\, \\frac1c\\, \\frac{\\partial\\vec{\\mathbf{B}}}{\\partial t} & = \\vec{\\mathbf{0}} \\\\\n",
    "\\nabla \\cdot \\vec{\\mathbf{B}} & = 0 \n",
    "\\end{aligned}\n",
    "```\n",
    "\n",
    "### Display\n",
    "\n",
    "\\begin{aligned}\n",
    "\\nabla \\times \\vec{\\mathbf{B}} -\\, \\frac1c\\, \\frac{\\partial\\vec{\\mathbf{E}}}{\\partial t} & = \\frac{4\\pi}{c}\\vec{\\mathbf{j}} \\\\   \\nabla \\cdot \\vec{\\mathbf{E}} & = 4 \\pi \\rho \\\\\n",
    "\\nabla \\times \\vec{\\mathbf{E}}\\, +\\, \\frac1c\\, \\frac{\\partial\\vec{\\mathbf{B}}}{\\partial t} & = \\vec{\\mathbf{0}} \\\\\n",
    "\\nabla \\cdot \\vec{\\mathbf{B}} & = 0 \n",
    "\\end{aligned}"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# Equation Numbering and References\n",
    "\n",
    "---\n",
    "\n",
    "Equation numbering and referencing will be available in a future version of IPython."
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# Inline Typesetting (Mixing Markdown and TeX)\n",
    "\n",
    "---\n",
    "\n",
    "While display equations look good for a page of samples, the ability to mix math and *formatted* **text** in a paragraph is also important.\n",
    "\n",
    "## Source\n",
    "\n",
    "``` \n",
    "This expression $\\sqrt{3x-1}+(1+x)^2$ is an example of a TeX inline equation in a **[Markdown-formatted](http://daringfireball.net/projects/markdown/)** sentence.  \n",
    "```\n",
    "\n",
    "## Display\n",
    "\n",
    "This expression $\\sqrt{3x-1}+(1+x)^2$ is an example of a TeX inline equation in a **[Markdown-formatted](http://daringfireball.net/projects/markdown/)** sentence.  "
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.5.2"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 0
}
