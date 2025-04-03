# About Me

## Basic Information

| **Heading**  |  **Details** |
|---|---|
| **Name**  | Udayagiri Saibabu  |
| **Email**  | saibabu.udayagiri@gmail.com  |
|  **University** |  [Amrita School Of Engineering, India](https://www.amrita.edu/about) |
| **Github profile**  | [saiudayagiri](https://github.com/saiudayagiri)  |
| **Time zone**  |  IST (UTC +5:30) |


## Personal Background  

I am a Physics graduate from Amrita School of Engineering, India. My journey into programming began in high school, where I was fascinated by how humans interact with computers to drive innovation. This curiosity led me to explore coding, and over the years, it has become an integral part of my learning and problem-solving approach.  

With three years of programming experience, primarily in Python, I have solved over 1,000 algorithmic challenges across various topics (750+ on LeetCode and 250+ on other platforms). My passion for computational problem-solving led me to complete a Data Structures and Algorithms (DSA) course, where I gained deeper insights into efficient data organization and optimization techniques.  

During my degree, I studied subjects such as Properties of Matter, Classical Mechanics, Solid State Physics, Computational Physics, and Simulation Physics. These courses deepened my understanding of the fundamental principles that govern real-world systems. I am particularly interested in the intersection of science and technology, where computational methods can be leveraged to solve complex, real-world problems.  





## Programming Details  
I started programming with Java in 11th grade, but for the past two years, I have primarily focused on Python due to its simplicity and vast range of applications. Over this period, I have solved more than 750 problems on LeetCode ([profile](https://leetcode.com/saiudayagiri/)), honing my problem-solving skills. Additionally, I am proficient in Git and experienced in debugging using `pdb`.  

## Contributions to SymPy  

[Perf: Enhanced the draw function in the beam module with Matplotlib for improved visualization (#27805)](https://github.com/sympy/sympy/pull/27805)

### Favorite Feature in SymPy  
One of my favorite features in SymPy is `simplify`. Its ability to transform complex expressions into their most elegant and understandable forms is truly inspiring. This motivates me to bring the same level of refinement and clarity to `Structure2d`.


# The Project :

## Overview and motivation

 I first came across the beam module while exploring the SymPy library, primarily focusing on its physics-related implementations and methodologies. During my exploration, I discovered an open, unmerged structure2d module, which immediately caught my attention. I found it particularly interesting because it extends the capabilities of the beam module, enabling a more comprehensive approach to solving structural mechanics problems.

As I began solving beam-related problems using these modules and delving into their documentation, my interest grew even further. The clarity of their implementation and the systematic approach to handling structural mechanics made them exciting tools to work with. However, while exploring the structure2d module, I noticed that some methods were either missing or not well-implemented. These gaps present an opportunity to refine and enhance the module to ensure better functionality and usability.

My proposal focuses on enhancing the structure2d component of the continuum_mechanics module, making it more robust and extending its capabilities to handle a wider variety of beam systems. Since I have studied solid mechanics as part of my coursework, I am well-versed in the theoretical concepts and have worked on numerous beam-related problems. My experience in solving structural mechanics problems, combined with my programming expertise, enables me to contribute meaningfully to the module’s development.

My primary motivation for this project stems from my deep interest in mechanics and its applications in computational tools. The structured approach taken in these modules has been particularly inspiring, and I am eager to refine and expand their functionality to make them even more efficient and comprehensive.



## Implementation plan

I plan to work systematically, focusing on different aspects of the project one at a time. To achieve this, I have divided my work into five stages, with each stage serving a specific purpose:

The **five stages** of development are:  

- **Stage 0: Strengthening the `Beam` Module**  
  - Add validation checks to prevent invalid inputs.  
  - Improve load handling for better accuracy.  
  - Ensure stability before integrating with `Structure2d`.  

- **Stage 1: Enhancing `Structure2d` Core**  
  - Refine the `apply_load` method for better usability.  
  - Automate reaction force identification.  
  - Implement key analysis methods for structural evaluation.  

- **Stage 2: Improving Visualization**  
  - Enhance graphing for better clarity and readability.  
  - Make load, bending moment, and shear force diagrams more intuitive.  
  - Ensure visual consistency across different analysis outputs.  

- **Stage 3: Comprehensive Documentation**  
  - Provide clear examples and step-by-step explanations.  
  - Include code references for easy implementation.  
  - Improve accessibility to help users understand and utilize the module efficiently.  

- **Stage 4: Rigorous Testing & Validation**  
  - Develop extensive test cases to ensure reliability.  
  - Validate results for robustness and accuracy.  
  - Optimize performance and eliminate errors.  
 


# Structure2D Module Enhancements Proposal

Each stage will be initiated with the creation of a Pull Request containing well-defined subtasks. Upon completing each stage, the code will be structured to allow seamless integration into the codebase once all tests pass. This incremental approach ensures steady improvements while maintaining stability in the module.

## Stage 0: Modifications to the Beam Module
The `Beam` module is the backbone of `Structure2d`’s analysis, unwrapping 2D structures into 1D beams. Current gaps in validation and load support cause issues in `Structure2d`. This stage strengthens `Beam` for reliable 2D use.

### 0.1 Validity Checks in `Beam`
`Beam` lacks checks, allowing invalid inputs to disrupt `Structure2d`.

#### Proposed Enhancements:
- *Load Position Validation:* Check `0 <= x <= beam.length`, raise `ValueError` for out-of-bounds.
- *Order Validity Check:* Limit orders to -1, 0, 1, 2, with error messages for invalid values.
- *Support Position Validation:* Ensure supports are at 0 or `length`, raise errors otherwise.

### 0.2 Enhanced Load Support in `Beam`
`Beam` supports ramp and parabolic loads mathematically but not explicitly.

#### Proposed Enhancements:
- *Ramp Load:* Define `order=1` as a linearly varying load.
- *Parabolic Load:* Define `order=2` as a quadratic load for pressure scenarios.

### 0.3 Equilibrium Pre-Check in `Beam`
`Beam` solves without stability checks, risking errors in `Structure2d`.

#### Proposed Enhancements:
- *Stability Check:* Warn if supports are insufficient (e.g., `UserWarning: "Unstable beam"`).
- *User Guidance:* Suggest adding supports for stability.

## Stage 1
### 1.1 Enhancing the `apply_load` Method
The current `apply_load` method in the `structure2d` module lacks support for fundamental load types such as ramp loads, triangular loads, and parabolic loads. These load types are crucial for real-world loading scenarios.

#### Proposed Enhancements:
- **Ramp Load:** A linearly varying distributed load with a constant slope.
- **Triangular Load:** A load that starts from zero and increases (or decreases) linearly to a peak value.
- **Parabolic Load:** A load that varies quadratically along the beam, often used to model aerodynamic or fluid pressure loads.

### 1.2 Validations and Error Handling in `apply_load` Method
The current implementation lacks validation checks, which may lead to incorrect load applications and unexpected errors.

#### Proposed Enhancements:
- **Beam Existence Check at Load Coordinates:**
  - Verify whether the specified load coordinates lie on the beam.
  - Return an explicit error message if the load is applied at an invalid location.
  
- **Order Validity Check:**
  - Ensure the specified load order is valid (-1 for point loads, 0 for UDL, 1 for linearly varying loads, etc.).
  - Return an informative error message for invalid orders.
  
- **Parameter Completeness Check:**
  - Ensure all required parameters for a given load type are provided.
  - Return messages specifying missing parameters.
  
- **Numerical and Physical Validity Check:**
  - Ensure inputs are numerically valid (e.g., no negative distances, realistic force values).

### 1.3 Automating Reaction Force Variables for Supports
Currently, users must manually specify reaction force variables, leading to potential errors.

#### Proposed Enhancement:
- **Automatic Identification of Reaction Forces:**
  - Assign reaction forces based on support type (e.g., pinned, roller, fixed).
  
- **Auto-Generation of Reaction Variables:**
  - Dynamically assign variables based on support location and type.
  
- **Error Handling & User Guidance:**
  - Provide descriptive error messages for unrecognized support types.
  - Suggest auto-generation when reaction forces are incomplete.

### 1.4 Implementing Methods for Critical Beam Parameters
To enhance beam analysis, the following methods will be added:
- `max_deflection()`: Determines the position and value of maximum deflection.
- `max_bmoment()`: Finds the location where the maximum bending moment occurs.
- `max_shearforce()`: Identifies the position where the maximum shear force is observed.
- `pure_bending()`: Determines points along the beam where pure bending occurs.

### 1.5 Additional Methods to Cover Missing Features
- `compute_centroid()`: Finds the geometric center.
- `compute_moment_of_inertia()`: Computes the second moment of area.
- `compute_slope_at(x)`: Computes slope at a given point.
- `deflection_curve()`: Returns the full equation of deflection.
- `validate_structure()`: Ensures all beams are connected properly.
- `validate_analysis()`: Checks if the system is statically determinate.

## Stage 2
### 2.1 Enhancements to Graphing & Visualization
#### Proposed Enhancements:
- **Adding Missing Units for Loads & Forces**
  - Ensure plots display proper units (e.g., kN, N, mm, m).
  
- **Differentiating Beams with Unique Colors**
  - Assign distinct colors and line styles for clarity.
  
- **Improving Joint Visibility**
  - Add markers for pinned, roller, and fixed joints.
  
- **Implementing Load Plotting Techniques**
  - Ramp Load: Diagonal arrows.
  - Triangular Load: Triangle-shaped force representation.
  - Parabolic Load: Curve-based distributed load.
  
- **Grid & Square Plots for Better Readability**
  - Use grids and square aspect ratios.
  
- **Displaying System Properties on Plot Corner**
  - Show support types, reaction forces, loads, and deflections.

### 2.2 Improving Bending Moment, Shear Force & Deflection Plots
- **Adding Units for All Plots:**
  - SFD → (N or kN), BMD → (N·m or kN·m), Deflection Curve → (mm or m).
- **Highlighting Key Values:**
  - BMD → Mark max bending moment.
  - SFD → Show max shear force & zero-crossing points.
  - Deflection Curve → Mark max deflection point.
- **Adjusting Default Beam Position:**
  - Prevent beam from appearing at the top border.

### 2.3 Enhancing Visual Appeal of Supports & Reactions
- **Improved Support Representation:**
  - Pinned Support → Small triangle.
  - Roller Support → Triangle with a circular roller.
  - Fixed Support → Vertical pole with fixed connection.
- **Better Styling for Reaction Forces:**
  - Use bold arrows with labels.
  - Differentiate horizontal & vertical reactions with colors.

### 2.4 Quality Checks & Proper Error Messages
- **Validating Load Application:**
  - Ensure load coordinates are valid.
  - Validate load order correctness.
- **Validating Reaction Forces:**
  - Auto-generate missing reactions.
  - Return errors for unrecognized support types.
- **Ensuring Physically Valid Inputs:**
  - Prevent negative distances and unrealistic forces.
- **Handling Unstable Systems:**
  - Return errors for unstable systems or unsolvable equations.


## Stage 3

### 3.1 Adding Well-Documented Examples

#### Basic Beam Creation Example
- **Initializing a beam using** `_init_beam()`.
- **Defining supports:**
  - **Pin Support** → `apply_support(x, y, type="pin")`
  - **Roller Support** → `apply_support(x, y, type="roller")`
  - **Fixed Support** → `apply_support(x, y, type="fixed")`

#### Applying Different Load Types
- **Point Load:** `apply_load(start_x, start_y, value, global_angle, order)`
- **Uniformly Distributed Load (UDL):** Applying load over the entire beam length.
- **Triangular Load:** Representing increasing or decreasing intensity.
- **Ramp Load:** Load starting with a peak value and decreasing to zero.
- **Parabolic Load:** Varying intensity in a quadratic pattern.

#### Solving for Reaction Forces
- **Auto-calculated reactions:** `solve_for_reaction_loads()`
- **Manually input & validate reactions.**

#### Plotting BMD & SFD
- **Shear Force Diagram (SFD):** `plot_shear_force()`
- **Bending Moment Diagram (BMD):** `plot_bending_moment()`
- **Interpretation of plots:**
  - Zero crossings in SFD indicate maximum/minimum BMD points.
  - Max deflection occurs where BMD crosses zero.

#### Deflection Calculation Example
- **Compute & visualize beam deflections using singularity functions.**

#### Handling Errors & Warnings
- **Common errors:**
  - Invalid input locations.
  - Unsupported beam types.
  - Missing constraints.
- **Debugging techniques:**
  - Use structured error messages.
  - Validate loads and supports before solving.

---

### 3.2 Documenting Methods in `structure2d.py`

#### Member Class
- `__init__(self, x1, y1, x2, y2, E, I, A, member_id)`: Initializes a beam element.
- `_compute_eq(self)`: Computes equilibrium equations.
- `_compute_length(self)`: Determines the length of the member.
- `_compute_angle(self)`: Finds the angle of inclination.
- `__repr__(self)`: Returns a string representation.

#### Node Class
- `__init__(self, x, y, node_type, node_id)`: Defines a node with coordinates & type.
- `__repr__(self)`: Returns a string representation.

#### Load Class
- `__init__(self, start_x, start_y, value, global_angle, order, end_x=None, end_y=None, load_id=None)`: Defines a load.
- `_compute_x_component(self)`: Finds the x-component of the load.
- `_compute_y_component(self)`: Finds the y-component of the load.
- `_compute_local_loc(self)`: Determines the local position of the load.
- `__repr__(self)`: Returns a string representation.

#### Structure2d Class
- `__init__(self)`: Initializes a 2D structural system.
- `_init_beam(self, length, elastic_modulus, second_moment, area, variable, base_char, ild_variable)`: Sets up a beam.
- `add_member(self, x1, y1, x2, y2, E, I, A)`: Adds a beam member.
- `_add_or_update_node(self, x, y, new_node_type, overwrite_type)`: Updates node information.
- `_find_applied_to(self, x, y, x_end, y_end)`: Finds where a load is applied.
- `apply_load(self, start_x, start_y, value, global_angle, order, end_x, end_y)`: Applies a load.
- `_unwrap_structure(self)`: Converts a complex structure into a simple form.
- `_find_unwrapped_position(self, x, y)`: Finds the transformed position.
- `apply_support(self, x, y, type)`: Defines supports.
- `solve_for_reaction_loads(self, *args)`: Computes support reactions.
- `shear_force(self, x, y)`: Calculates shear force.
- `plot_shear_force(self)`: Plots the shear force diagram.
- `bending_moment(self, x, y)`: Computes the bending moment.
- `plot_bending_moment(self)`: Plots the bending moment diagram.
- `summary(self, verbose, round_digits)`: Displays structure summary.
- `_print_reaction_loads(self, round_digits)`: Prints reaction loads.
- `_print_points_of_interest(self, round_digits)`: Shows critical points.
- `draw(self, forced_load_size, show_load_values, draw_support_icons)`: Generates a visualization.

Each method will include **detailed examples** for better understanding.


## **Stage 4: Comprehensive Testing and Validation**

### **4.1 Adding Test Cases for Every Method**

#### **Unit Tests for Load Application**
- **Point Load Tests:**
  - Apply single/multiple point loads at different locations.
  - Validate correctness of applied forces.
- **Uniformly Distributed Load (UDL) Tests:**
  - Check load distribution over different spans.
- **Triangular Load Tests:**
  - Ensure correct force distribution and resultant calculations.
- **Parabolic Load Tests:**
  - Verify varying intensity in quadratic patterns.

#### **Automated Tests for Beam Analysis**
- **Shear Force Calculation:**
  - Validate `shear_force(x, y)` results against manual calculations.
- **Bending Moment Calculation:**
  - Ensure `bending_moment(x, y)` returns correct values at key points.
- **Maximum Deflection Computation:**
  - Compare `max_deflection()` results with known solutions.

#### **Error Handling and Robustness Testing**
- **Invalid Load Input Handling:**
  - Ensure meaningful error messages for incorrect load values.
- **Unsupported Beam Configurations:**
  - Test handling of invalid beam properties.
- **Missing Constraint Detection:**
  - Validate that unsupported structures trigger warnings.

#### **Graphing and Visualization Validation**
- **Shear Force Diagram (SFD) Tests:**
  - Ensure correct SFD plotting for different loading conditions.
- **Bending Moment Diagram (BMD) Tests:**
  - Validate proper curve representation in BMD.
- **Load and Support Visualization:**
  - Check accurate graphical representation of loads and reactions.

#### **Performance and Execution Speed Testing**
- **Benchmarking Large Beam Structures:**
  - Measure execution time for solving large systems.
- **Memory Optimization Checks:**
  - Ensure no unnecessary memory consumption in calculations.

By implementing these structured test cases, the `structure2d` module will become **robust, reliable, and efficient**, enhancing its usability for complex structural computations.


# Proposed Timeline

The following timeline aligns with what has been mentioned in the implementation plan.

## **May 8th - June 1st: Community Bonding Period**

### **Goal: Community Bonding and Initial Improvements**
- Engage with the mentor and organization members.
- Start solving as many beam problems to identify bugs.
- Begin coding early if prior discussions with mentors are completed.

---

## **Week 1-4 (June 2nd - June 29th): Stage 0 & 1 - Enhancing Core Functionalities**

### **Week 1 : Strengthening the Beam Module**  
- Implement validity checks for load positions, support locations, and restricted load orders, preventing invalid inputs.  
- Add explicit support for ramp and parabolic loads, enhancing load application consistency and solver integration.  
- Introduce equilibrium pre-checks to detect unstable beam configurations and provide warnings for insufficient supports.  

### **Week 2 : Improving `apply_load` Method**
- Implement support for Ramp Load, Triangular Load, and Parabolic Load.
- Add order validity checks and parameter completeness validation.
- Ensure beam existence verification for applied loads.

### **Week 3 : Enhancing Validations & Automating Reactions**
- Implement error handling for invalid loads.
- Automate reaction force variable generation based on support types.
- Ensure numerical and physical validity checks.

### **Week 4 : Implementing Critical Beam Parameter Methods**
- Add methods for `max_deflection()`, `max_bmoment()`, `max_shearforce()`, and `pure_bending()`.
- Implement `compute_centroid()`, `compute_moment_of_inertia()`, `compute_slope_at(x)`, `deflection_curve()`, `validate_structure()`, and `validate_analysis()`.

---

## **Week 5-7 (June 30th - July 20th): Stage 2 - Visualization & Graphing Enhancements**

### **Week 5 : Enhancing Beam and Load Visuals**
- Add missing units for loads/forces on plots.
- Improve joint visibility and differentiate beam colors.
- Implement unique plotting techniques for ramp, triangular, and parabolic loads.

### **Week 6: Improving Bending Moment, Shear Force & Deflection Plots**
- Ensure units are displayed correctly (kN, N, mm, etc.).
- Highlight key values (max moments, zero crossings, deflections).
- Adjust default beam positioning for better clarity.

### **Week 7 : Enhancing Support & Reaction Visuals + Quality Checks**
- Implement realistic support symbols (triangle for pinned, roller, fixed).
- Improve reaction force styling with bold arrows and labels.
- Validate load application correctness with detailed error messages.
- Handle unstable system detection for proper debugging.

---

## **Mid Evaluation (July 14th - July 18th)**

- Review completed work.
- Identify missing elements and refine where needed.
- Document testing results and bug fixes.

---

## **Week 8-9 (July 21st - August 3rd): Stage 3 - Documentation & Examples**

### **Week 8 : Writing Well-Documented Examples**
- Add step-by-step examples for:
  - Applying loads.
  - Computing deflections.
  - Solving for reactions.
  - Plotting moment and shear force diagrams.
- Include edge case examples to handle incorrect inputs.

### **Week 9 : Reviewing & Refining Documentation**
- Improve readability & structure of function docstrings.
- Add inline code comments for better maintainability.
- Ensure examples match new features added in previous stages.

---

## **Week 10-11 (August 4th - August 17th): Stage 4 - Testing & Final Refinements**

### **Week 10 : Implementing Robust Test Cases**
- Write unit tests for:
  - `apply_load()` with all load types.
  - `solve_for_reaction_loads()` automation.
  - Critical beam parameters (deflection, moment, shear force).
- Ensure edge case handling in tests.

### **Week 11 : Final Review & Merging Code**
- Perform full module testing and fix any final bugs.
- Submit final Pull Request for integration.
- Document any remaining improvements for future updates.

---

## **Week 12 (August 18th - August 24th): Additional Enhancements**

### **Goal: Refinement and Edge Cases**
- Identify and implement any missed methodologies.
- Ensure robustness by testing additional edge cases.
- Optimize computational efficiency where necessary.

---

## **Week 13 ( August 25th - September 1st): Final Report and Wrap-up**

### **Goal: Project Completion and Documentation**
- Compile a detailed report covering:
  - Overview of the entire project.
  - Implemented methodologies and features.
  - Challenges faced and solutions applied.
  - Future scope and potential improvements.
- Ensure all PRs are merged and documentation is complete.

---

## **Summary Timeline Table**

| Week  | Dates                  | Focus Area                      | Key Deliverables                                         |
|-------|------------------------|--------------------------------|---------------------------------------------------------|
| -     | May 8 - June 1         | Community Bonding              | Engage, bug hunt, early coding                         |
| 1     | June 2 - June 8        | Stage 0: Beam Module           | Validity checks, load support, stability checks        |
| 2-4   | June 9 - June 29       | Stage 1: Core Functionalities  | Load enhancements, reaction automation, beam methods   |
| 5-7   | June 30 - July 20      | Stage 2: Visualization         | Load plots, moment/shear diagrams, support visuals     |
| Mid   | July 14 - July 18      | Midterm Evaluation             | Review, refine, progress                               |
| 8-9   | July 21 - August 3     | Stage 3: Documentation         | Code examples, improved documentation                  |
| 10-11 | August 4 - August 17   | Stage 4: Testing               | Unit testing, debugging, finalization                  |
| 12    | August 18 - August 24  | Additional Enhancements        | Edge cases, optimizations, refinements                 |
| -     | August 25 - September 1| Final Submission               | Comprehensive report, wrap-up                          |

## Any Plans/Commitment (During GSoC):-
* I would be having a trip with my family in mid of July (would end by 21st), so it can overlap with my seventh coding week After mid evaluation. But this won't affect my work as I would prepare code for that week beforehand. After that I would be able to devote 40 - 50 hours a week during the project, since I have no other big commitments other than GSoC.

* If I miss a particular alloted slot in some week, I will make sure to inform my mentor in advance, and would also surely make up for the time, by devoting extra time the following weeks.

## Commitments During GSoC
I’ll dedicate 40–50 hours/week. A mid-July trip (ending Jul 21) overlaps Week 7, but I’ll prepare ahead. Any missed time will be flagged early and offset later.

## Post GSoC
I’ll expand `continuum_mechanics` for broader beam topics in solid-structures courses.

## References :


* [Discussion with Mentors in mailing list](https://groups.google.com/g/sympy/c/RQHx5RXNrZI)


* [Beam Problems Using a calculator for practice and for Validation](https://skyciv.com/free-beam-calculator/)

* [SymPy Continuum Mechanics documentation](http://docs.sympy.org/latest/modules/physics/continuum_mechanics/index.html#continuum-mechanics)

* [Structure2d Module](https://github.com/sympy/sympy/pull/27130)

* [SHEAR FORCES AND BENDING MOMENTS](https://egyankosh.ac.in/bitstream/123456789/31827/1/Unit-4.pdf)

* [Elastic Beams in Three Dimensions](http://homes.civil.aau.dk/jc/FemteSemester/Beams3D.pdf)

