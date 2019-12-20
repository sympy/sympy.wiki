The Column class implemented in [PR #17122](https://github.com/sympy/sympy/pull/17122) enables the continuum mechanics module of SymPy to deal with column buckling related calculations. 
The Column module is currently able to calculate:
- **The moment equation**
- **The deflection equation**
- **The slope equation**
- **The critical load** 

..for a column defined by a user.

### Below is an example usage of the Column Class:
```
# Column Class
>>> from sympy.physics.continuum_mechanics.column import Column
>>> from sympy import Symbol, symbols
>>> E, I, P = symbols('E, I, P', positive=True)

# defining an object of the Column class
>>> c = Column(3, E, I, 78000, top="pinned", bottom="pinned")

# checking the end-conditions
>>> c.end_conditions
{'bottom': 'pinned', 'top': 'pinned'}

# Specifying the boundary conditions of the column
>>> c.boundary_conditions
{'deflection': [(0, 0), (3, 0)], 'slope': [(0, 0)]}

# getting the moment equation
>>> c.moment()
78000*y(x)

# Calculating slope and deflection
>>> c.solve_slope_deflection()
>>> c.deflection()
C1*sin(20*sqrt(195)*x/(sqrt(E)*sqrt(I)))
>>> c.slope()
20*sqrt(195)*C1*cos(20*sqrt(195)*x/(sqrt(E)*sqrt(I)))/(sqrt(E)*sqrt(I))

# Calculating the critical load
>>> c.critical_load()
pi**2*E*I/9
```
# The Column class

The Column class is **non-mutable**, which means unlike the Beam class, a user cannot change the attributes of the class once they are defined along with the object definition. Therefore to change the attribute values one will have to define a new object.

## Reasons for creating a non-mutable class

- From a **backward-compatibility** perspective, it is always possible to adopt a different plan and add mutability later but not the other way around.
- Most things are immutable in SymPy which is useful for caching etc. Also, considering the Matrix module where allowing mutability has lead to many problems that are now impossible to fix without breaking backward compatibility.

# Working of the column class:

The **governing equation** for column buckling is:

![](https://lh3.googleusercontent.com/qfv6QbVnotFKUPebBoLgBNPjNz5uhN6g2-mbfBzDTR13Cb5z4BkAM7RHGerTtvqEzMzjQFL8r44iYeIVTm0OpYX6f0QWn2rCuz1qxKNVnvM6LHnTX9mfJ9pyBzPmBaFGZPrdiy-p)

**E, I:** Elastic modulus, Second moment of the column respectively

**y:** deflection

**M:** moment at a distance **x** from the bottom

If we **determine the moment** (or moment equation) of the column and place it in the above equation, we might be able to get the deflection by further **solving the differential equation** for y.

## Step-1: To determine the internal moment.

This is simply done by assuming deflection at any arbitrary cross-section at a distance **x** from the bottom to be **y** and then multiplying it by the load **P**. For eccentric load, another moment of magnitude **P*e** is added to the moment.

![](https://ishanaj.files.wordpress.com/2019/11/image-2.png)

### Simple load is given by: 

![](https://lh3.googleusercontent.com/mY4nhR2YWfTEITzlL8LFRGnPq2KXPcwbyAGajOWtTkMEBYtTKGya0n4r62RolTLImOGjXazs0RqAjOyAy3K94vrM4G_xZxRKV-GBdG2uULX9qap7xPsgI6ahIY4-tXbx1zYH2LNR)

### Eccentric load is given by: 

![](https://lh3.googleusercontent.com/vIfQDO151xRZO2hcDi9pSPeyafqlYmTUBnr_zszHjiZiv07cOA6xnuu__5EslONxpPtQFY5RaUGLXefgY0AtHip6Y6LgANv3XZ1uo790QctxO-Q5qTledCkiTuKzmpaMzJ5LBt-e)

## Step-2:
This moment can then be substituted in the governing equation and the resulting differential equation can be solved using SymPy’s **dsolve()** for the deflection y.

# Applying different end-conditions

The above steps considers a simple example of a column pinned at both of its ends. But the end-condition of the column can vary, which will cause the moment equation to vary.

Currently, four basic end-conditions are implemented:
- **Pinned-pinned**
- **Fixed-fixed**
- **Fixed-pinned**
- **One pinned-other free.**

Depending on the supports the moment due to applied load would change as:

- **Pinned-Pinned**:  no change in the moment

![](https://lh5.googleusercontent.com/1rNjrJP3SC6q80sWh9m5-EAj80_YLYSmCECNYMqGh0n24r7EAqP5D8b-joCrvjhV0pnoQeD5EWrcStUufFj8zgHGSIMkk-lrnRPfkxYIJP42RIzh6pCNxthuEP83wWDdhAAZ8I30)

![](https://lh4.googleusercontent.com/ki5Fbllhkj2xCcEJiRQxPyuTDlJnQGPfjcvk2GNjnJq5tNd83--zKWRKMck4v9TRx7SINESjNxcmdsXaXh6Le1-fBp8pQLY7pVTy-H_o895Ts_813cFmjlQDfbp34i3RJ3Qvb9RR)

- **Fixed-fixed**: reaction moment M is included

![](https://lh6.googleusercontent.com/76IEGW9i83Am9oy_YQC7xm2BVGnEw_BcgM_bQxUgnVdWY4hBpgIIbhE4bG0C8FLpNYpajyoi7F_z8g4uVLfEZOfjv3dQBQ9fvLnIFVZUJvsIaleRSUVA7B1vrQsBj5FY3Ln3H6sx)

![](https://lh3.googleusercontent.com/8jXG4tyFMgAzJOanpHqj-d_f37-OkFrntfuhulynED1JjhNT6h_UkHmcAtDyN3Rem95uYIoKuhHUkslItdgIictxZC8dS_6mA9xbW-YxcDgMtyJ-L46UExUNH8VR8octca5v7RWa)

- **Fixed-pinned**:

![](https://lh5.googleusercontent.com/zphyPG-BZaoTYFrhY1NVWVza7oBX85d-K3HIDXF02bpcG_3gMsA8zMD-T6UO1X7GX4ssJYeok9IFCILq18GZMDkztjLdA_IA_Otq-qSM30Us22gwqPjPwPnhubYPG3jwtwzq0yML)

Here M is the restraint moment at B (which is fixed). To counter this, another moment is considered by applying a horizontal force F at point A.

![](https://lh5.googleusercontent.com/2Wlvbp1qFbq2p9uf057TCNM7StusOl0J5VAFU-qMQ0BhKTDDdtvP_l-tPgSkC9vmmsAaJd3QR8sEddl_z4LsAqo5FBKEvQNVF6eEssYdex61ENPUb4qWf6nFV7OkZV1Hy5ftDCdJ)

- **One pinned- other free**:

![](https://lh6.googleusercontent.com/8vG470fp-wb2CzGMHfR5_chDnr4SqLGM0pAaRXXLSiDklpxXlcCoVOAh8q4dc97ZjWF3GM5-HvPGO1RzRhevUpDxl-cM6pHhztiTxJY-P7Ft04bfciVYK-FnzYJTZr4TvNqqX_wJ)

![](https://lh3.googleusercontent.com/eoHyQWUNWNOTFDsofRof215piNvdk9OqETpA4YQWRlp904vpTx69eKRxW12NdAHGxTBNRs63oyP87cMT36DE5judlZWoVeh_7zpP7Vxq5MZ_RkUieecAZGgxSm8Hj5RpKrZIk87g)

# Solving for slope and critical load

Once we get the deflection equation we can solve for the slope by differentiating the deflection equation with respect to **x**. This is done by SymPy’s **diff()** function.

```
self._slope = self._deflection.diff(x)
```

# Critical load

Critical load for single bow buckling condition can be easily determined by substituting the boundary conditions in the deflection equation and solving it for **P** i.e the load.

**Note:** Even if the user provides the applied load, during the entire calculation, we consider the load to be P. Whenever the **moment(), slope(), deflection(),** etc. methods are called the variable **P** is replaced with the user's value. This is done so that it is easier for us to calculate the critical load in the end.

```
defl_eqs = []
# taking last two bounndary conditions which are actually
# the initial boundary conditions.
for point, value in self._boundary_conditions['deflection'][-2:]:
    defl_eqs.append(self._deflection.subs(x, point) - value)
 
# C1, C2 already solved, solve for P
self._critical_load = solve(defl_eqs, P, dict=True)[0][P]
```

The case of the **pinned-pinned end condition** is a bit tricky. On solving the differential equation via **dsolve()**, the deflection comes out to be zero. This problem has been described in [this](https://ishanaj.wordpress.com/2019/07/08/gsoc19-week-6-completing-the-column-class/#more-56) blog. Its calculation is handled a bit differently in the [code](https://github.com/sympy/sympy/pull/17122/files#diff-00c8ee080a295764f42be4b0e448935dR225). Instead of directly solving it via **dsolve()**, it is solved in steps, and the trivial solutions are removed. This technique not only solves for the deflection of the column but simultaneously also calculates the critical load for it.

Although this may be considered as a hack to the problem. I think in future it would be better if **dsolve()** gets the ability to remove the trivial solutions. But this seems to be better as of now.

A problem that still persists is the calculation of critical load for pinned-fixed end condition. Currently, it has been made as an **XFAIL**, since to resolve that either **solve()** or **solveset()** has to return the solution in the required form. An [issue](https://github.com/sympy/sympy/issues/17162) has been raised on GitHub, regarding the same.

I hope that it gives a crisp idea about the functioning of SymPy’s Column module.