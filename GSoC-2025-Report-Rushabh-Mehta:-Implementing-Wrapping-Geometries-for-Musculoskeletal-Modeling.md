This report summarises my contributions to the project **Implementing Wrapping Geometries in SymPy Mechanics** during the GSoC 2025 period. More information can be found at [my blog](https://rushabhmehta2005.github.io/) and [my accepted proposal](https://drive.google.com/file/d/1p6kUBIbPrr-Orf9MfkN3qKFPEjx0QVBh/view?usp=sharing).

## Project Synopsis

The goal of this project was to extend and verify the wrapping geometry support in `sympy.physics.mechanics`. Wrapping geometries are essential for modeling cable-like or musculotendon paths that wrap around obstacles which is a common requirement in biomechanics and mechanical systems modeling.

The proposal initially aimed to implement new wrapping primitives (Cone, Spheroid, Torus) and provide example models, docs and tests for each of them. After discussions with my mentor Jason Moore, the priorities shifted to
- verifying and fixing existing wrapping geometry classes
- developing and documenting their usage through the means of example models
- implementing a new geometry with comprehensive documentation and examples.
 
## Contribution Overview

### Verification of Existing Geometries

* Verified and corrected the behavior of `WrappingSphere` and `WrappingCylinder`.
* Developed end-to-end usage examples:

  * **Atwood’s machine** using `WrappingCylinder`. Check it out [here](https://docs.sympy.org/dev/tutorials/physics/mechanics/atwoods_machine_example.html).
  * **Muscle-wrapping** example using `WrappingSphere`. Check it out [here](https://docs.sympy.org/dev/tutorials/physics/mechanics/muscle_model_example.html).
* Attempted to integrate `WrappingSphere` into the currently [existing biomechanical model](https://docs.sympy.org/dev/tutorials/physics/biomechanics/biomechanical-model-example.html) example, this PR was closed after review.

### Design Enhancements to the Wrapping Geometry Codebase

* Overhauled `point_on_surface`:
  * Removed calls to this method in `geodesic_length` of both `WrappingCylinder` and `WrappingSphere`.
  * Changed it to return an unevaluated equality rather than a strict boolean, this enhances symbolic flexibility and also ensures backwards compatibility.
  * Removed it as an abstract method in `WrappingGeometryBase`.
  

### New Wrapping Geometry Implementation: `WrappingCone`

* Created the `WrappingCone` geometry class.
* Added complete unit tests.
* Built a **Cable Car** example model for end-to-end testing.
* Built a **Elastic Conical Pendulum** usage example model in the documentation.

## Pull Requests

This list of PRs has every line of code written in the duration of this project:

* **[#28111](https://github.com/sympy/sympy/pull/28111)** — Add usage example for WrappingCylinder to SymPy documentation (Merged)
* **[#28123](https://github.com/sympy/sympy/pull/28123)** — Attempt to integrate WrappingSphere class into existing biomechanical model example (Closed)
* **[#28135](https://github.com/sympy/sympy/pull/28135)** — Add usage example for WrappingSphere to docs (Merged)
* **[#28163](https://github.com/sympy/sympy/pull/28163)** — Modify point\_on\_surface methods in wrapping geometries (Merged)
* **[#28098](https://github.com/sympy/sympy/pull/28098)** — Implement "WrappingCone" class to add conical wrapping geometry (Merged)
* **[#28317](https://github.com/sympy/sympy/pull/28317)** — Add usage example for WrappingCone to sympy documentation (Open, few tweaks left)

## Conclusions

This project significantly enhanced the reliability, flexibility, and scope of wrapping geometries in SymPy Mechanics. Existing classes were verified, a new geometry (`WrappingCone`) was implemented with tutorials. Models like the Atwood’s machine and muscle-wrapping provide solid documentation examples for new users.

## Future Work

* Add a `tangent_points(angle)` convenience method to all wrapping geometry classes so that the user has to avoid specifying tangent points by themselves.
* Implement new geometries: `WrappingSpheroid`, `WrappingTorus` and any other geometry deemed useful by the community.
* Develop more example models and tutorials for these additions to aid their usage and adoption.
* Finishing the Elastic Conical Pendulum example for `WrappingCone`.

## Acknowledgements

I extend heartfelt thanks to **Hwayeon Kang** for her foundational work and examples, and to my mentors **Jason Moore** and core maintainer **Oscar Benjamin** for their rigorous reviews. Their feedback shaped the entire project and my learnings. Overall I had a very fun summer and got to work on an important part of SymPy.
