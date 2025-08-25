This report summarises my contributions to the project **Implementing Wrapping Geometries in SymPy Mechanics** during the GSoC 2025 period. More information can be found at [my blog](https://rushabhmehta2005.github.io/).

## Project Synopsis

The goal of this project was to extend and verify the wrapping geometry support in `sympy.physics.mechanics`. Wrapping geometries are essential for modeling cable-like or musculotendon paths that wrap around obstacles which is a common requirement in biomechanics and mechanical systems modeling.

The proposal initially aimed to implement new wrapping primitives and provide example models. After discussions with my mentor Jason, the priorities shifted to (1) verifying and fixing existing geometries, (2) improving API design for symbolic correctness, and (3) implementing a new geometry with comprehensive documentation and examples.

## Contribution Overview

Contributions fall into three key areas: verification and correction, API design improvements, and new geometry implementation with educational tutorials.

### Verification of Existing Geometries

* Verified and corrected the behavior of `WrappingSphere` and `WrappingCylinder`.
* Developed end-to-end tutorials:

  * **Atwood’s machine** using `WrappingCylinder`.
  * **Muscle-wrapping** example using `WrappingSphere`.
* Attempted to integrate `WrappingSphere` into a biomechanical model, this PR was closed after review, but it prompted important API improvements.

### API & Design Enhancements

* Overhauled `point_on_surface`:

  * Removed it as an abstract method in `WrappingGeometryBase`.
  * Changed it to return an **unevaluated equality** rather than a strict boolean, this enhances symbolic flexibility and avoids premature evaluation in solving wrapping constraints.

### New Implementation: `WrappingCone`

* Created the `WrappingCone` geometry class.
* Added unit tests to verify tangent point computation and edge cases.
* Built a **Cable Car** example model and accompanying tutorial documentation showcasing the new geometry’s usage.

## Pull Requests

Here’s a curated list of the pull requests related to this project:

* **#28163** — *\[GSoC] Modify point\_on\_surface methods in wrapping geometries* — *Merged* (Jul 9, 2025)
* **#28135** — *\[GSoC] Add usage example for WrappingSphere to docs* — *Merged* (Jul 9, 2025)
* **#28123** — *\[GSoC] Integrate WrappingSphere into biomechanical model example in SymPy docs* — *Closed (Draft)* (Jun 8, 2025)
* **#28111** — *\[GSoC] Add usage example for WrappingCylinder to SymPy documentation* — *Merged* (Jun 8, 2025)
* **#28098** — *\[GSoC] Implement "WrappingCone" class to add conical wrapping geometry* — *Merged* (Aug 8, 2025)

## Conclusions

This project significantly enhanced the reliability, flexibility, and scope of wrapping geometries in SymPy Mechanics. Existing classes were verified and refined, a new geometry (`WrappingCone`) was implemented with tutorials, and symbolic design choices were improved—making the system more intuitive and robust. Models like the Atwood’s machine and muscle-wrapping provide solid documentation examples for new users and domain experts alike.

## Future Work

* Add a `tangent_points(angle)` convenience method to all wrapping geometry classes.
* Implement new geometries: `WrappingSpheroid` and `WrappingTorus`.
* Develop more example models and tutorials for these additions to aid adoption.

## Acknowledgements

I extend heartfelt thanks to **Hwayeon Kang** for her foundational work and examples, and especially to my mentors **Jason** and **Oscar** for their rigorous reviews and thoughtful guidance. Their feedback shaped the entire project. 
