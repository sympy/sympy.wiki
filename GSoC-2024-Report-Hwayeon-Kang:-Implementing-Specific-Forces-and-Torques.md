This report summarises my contributions to the project **Implementing Specific Forces and Torques** during the GSoC 2024 period. More details and progress can be found in [https://eh111eh.github.io](https://eh111eh.github.io).

## Project Synopsis

The goal of this project was to implement the following three nonlinear force actuators into `sympy.physics.mechanics` and add their corresponding example models to the documentation:

- Duffing spring (actuator) - a Duffing oscillator with a pendulum (example model)
- Coulomb kinetic friction (actuator) - a sliding block on a rotating disc (example model)
- Hill's muscle model (actuator)

These developments enable users to automatically generate nonlinear forces and avoid complex manual calculations.
While documenting the examples, I also reorganised the documentation files and ensured their URL stability.

## Contribution Overview

Written in four main parts: three nonlinear forces and a documentation reorganisation. During GSoC, I primarily focused on two forces: the Duffing spring and Coulomb kinetic friction.

### Duffing spring

For $\beta>0$, a full Duffing second-order forced system

$$\\ddot{x} + \delta\dot{x} + \beta x + \alpha x^3 = \gamma \cos(\omega t)\$$

can be interpreted as a forced oscillator with a spring.
So, I added a new actuator class `DuffingSpring` to model the force exerted by a nonlinear spring, based on the Duffing equation: 

$$F = -\beta x - \alpha x^3$$

where $x$ is the displacement from the equilibrium position, $\beta$ is the linear spring constant, and $\alpha$ is the coefficient for the nonlinear cubic term.

- Closed PR [#26402](https://github.com/sympy/sympy/pull/26402), which was to add the `DuffingSpring` class. I accidentally edited the `facts.py` file and committed it, so to avoid disrupting the git history, I closed this PR and opened another.

- Merged PR [#26438](https://github.com/sympy/sympy/pull/26438) to add the `DuffingSpring` actuator class. I also added a unit test, `TestDuffingSpring`, to ensure the actuator's availability. I referred to [Scholarpedia - Duffing oscillator](http://www.scholarpedia.org/article/Duffing_oscillator), [Center for Fluid Mechanics @ Brown University - MATLAB Tutorial II: the Second Course in Differential Equations, Part 2.3: Duffing equations](https://www.cfm.brown.edu/people/dobrush/am34/Matlab/ch3/duffing.html), and [Center for Fluid Mechanics @ Brown University - MATHEMATICA Tutorial for the Second Course. Part 2.3: Duffing Oscillators](https://www.cfm.brown.edu/people/dobrush/am34/Mathematica/ch3/duffing.html).

- Raised issue [#26625](https://github.com/sympy/sympy/issues/26625) to discuss and further improve the numerical simulation of the Duffing system using the `DuffingSpring` class.

- Merged PR [#26641](https://github.com/sympy/sympy/pull/26641) to add an [example model](https://docs.sympy.org/dev/tutorials/physics/mechanics/duffing-example.html), a Duffing oscillator with a pendulum, to the documentation. I referred to [The dynamics of the pendulum suspended on the forced Duffing oscillator](https://arxiv.org/abs/1202.5937).

### Coulomb kinetic friction

The simple Coulomb model doesn't predict friction accurately enough, as many phenomena are ignored. Including Stribeck and viscous friction can address this issue and improve the model. With these advanced terms, the Coulomb friction model is written as 

$$F_f = (\mu_k f_n + (\mu_s - \mu_k) f_n e^{-(\frac{v}{v_s})^2}) \text{sign}(v) + \sigma  v$$

where $\mu_k$ is the coefficient of kinetic friction, $\mu_s$ is the coefficient of static friction, $f_n$ is the normal force, $v$ is the relative velocity, $v_s$ is the Stribeck friction coefficient, and $\sigma$ is the viscous friction constant.

Due to the complexity of handling the zero-velocity case, I focused on adding only kinetic friction.

- Merged PR [#26412](https://github.com/sympy/sympy/pull/26412) to add a new actuator class, `CoulombKineticFriction`. I also added a unit test, `TestCoulombKineticFriciton`, which validates the actuator's correctness by simulating a block sliding on a surface with the Coulomb kinetic friction force. I referred to [Learn Multibody Dynamics - Force, Moment, and Torque](https://moorepants.github.io/learn-multibody-dynamics/loads.html#friction), [Contact-impact events with friction in multibody dynamics: Back to basics](https://doi.org/10.1016/j.mechmachtheory.2023.105305), and [Friction modelling for robotic applications with planar motion](https://odr.chalmers.se/server/api/core/bitstreams/6316ee50-2ffc-4c29-97c1-c5e7a2737a5f/content).

- Raised issue [#26929](https://github.com/sympy/sympy/issues/26929) to discuss some unclear points in the friction example model, including the pathway and the position/velocity calculation of a block.

- Opened PR [#26936](https://github.com/sympy/sympy/pull/26936) to add an example model, a sliding block on a rotating disc, to the tutorial documentation.

### Hill's muscle model

Hill's muscle model, consisting of one contractile element and two nonlinear springs, is a great tool in musculoskeletal simulations.

The force equilibrium equation is written as

$$F = F_{SE} = (F_{CE}+F_{PE})*cos\alpha$$

where $F$ is the musculotendon force, $F_{CE}$, $F_{PE}$, $F_{SE}$ are the forces produced by the contractile, passive parallel, and passive serial element, respectively, and $\alpha$ is the pennation angle.

- Opened PR [#26443](https://github.com/sympy/sympy/pull/26443) to add a new actuator class `HillTypeMuscle`. I referred to [Hill’s Model for Muscle Physiology and Biomechanics](https://sanlab.psych.ucla.edu/wp-content/uploads/sites/38/2019/11/Morgenland_Venugopal_ECNS-with-Revised-Final.pdf), [Hill-Based Muscle Modeling](https://doi.org/10.1007/978-3-319-30808-1_203-2), [Wikipedia - Hill's muscle model](https://en.wikipedia.org/wiki/Hill%27s_muscle_model).

### Documentation Reorganisation

- Participated in the open issue [#25607](https://github.com/sympy/sympy/issues/25607) to move files in the API Reference to Explanation and Tutorials pages.

- Merged PR [#26727](https://github.com/sympy/sympy/pull/26727) to move files from the API Reference to their appropriate locations (Explanation, Tutorials) as discussed in issue [#25607](https://github.com/sympy/sympy/issues/25607).

- Merged PR [#26627](https://github.com/sympy/sympy/pull/26627) to create a new directory on the Tutorials page and move biomechanics files.

- Closed issue [#26917](https://github.com/sympy/sympy/issues/26917) to resolve the problem of non-working biomechanics docs URLs.

## Conclusions

About two-thirds of the initial objectives of the project have been completed. After GSoC, I’ll continue working on the documentation of the friction example model and the implementation of Hill’s muscle model actuator to fully address the project. Overall, I learned a lot during the project and found multibody dynamics to be very interesting.

## Future Work

- Complete the friction example model, a sliding block on a rotating disc, and merge PR [#26936](https://github.com/sympy/sympy/pull/26936).

- Complete Hill's muscle model actuator and merge PR [#26443](https://github.com/sympy/sympy/pull/26443).

- Add an example model of Hill's muscle model actuator to the documentation, starting with a single muscle.

## Acknowledgements

It was a great fortune to meet my mentors as I entered the world of open source. This project wouldn't have been possible without their support. With more enthusiasm and passion for both SymPy and physics that I've developed during GSoC, I will continue contributing to SymPy after GSoC.

I would like to thank [Jason K. Moore](https://github.com/moorepants) for helping me establish the initial concepts of the models to implement as actuators, asking questions that led me consider important points I might have missed, and consistently reviewing my PRs and issues. Many thanks to [Timo Stienstra](https://github.com/tjstienstra) for consistently reviewing my PRs and issues, helping me write more organised and clear code, and helping me set the concept of example models to add to the documentation.

Lastly, thanks to everyone in SymPy for helping me start contributing and reviewing my PRs and issues.