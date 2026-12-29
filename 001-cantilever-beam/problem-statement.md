Project 001 – Cantilever Beam

Linear Static Structural Analysis

1. Objective

The objective of this challenge is to analyse a cantilever beam subjected to a point load at its free end using the Finite Element Method (FEM).

Participants should independently perform the analysis, document their methodology and compare numerical results against classical beam theory.

2. Problem Definition

A rectangular cantilever beam is rigidly fixed at one end and subjected to a downward vertical force at the opposite end.

3. Geometry

Parameter	Value
Beam length	500 mm
Width	25 mm
Thickness	10 mm

4. Material Properties

Material: Structural Steel

Property	Value
Young’s Modulus	200,000 MPa
Poisson’s Ratio	0.30
Density	7850 kg/m³

Assume homogeneous, isotropic and linear elastic material behaviour.

5. Boundary Conditions

* One end of the beam: Fully fixed.
* Opposite end: 100 N downward vertical point load.
* Self-weight: Neglected.

6. Analysis Requirements

Perform a linear static structural analysis.

Participants should investigate:

1. Total deformation.
2. Maximum von Mises stress.
3. Maximum principal stress.
4. Mesh sensitivity.
5. Element type influence.
6. Comparison with analytical calculations.

7. Analytical Reference

Use Euler-Bernoulli beam theory as the initial reference.

Expected maximum bending stress: approximately 120 MPa.

Expected maximum tip deflection: approximately 10 mm.

These values assume ideal beam behaviour and should be compared with appropriately interpreted FEA results.

8. Contribution Guidelines

Every submission should include:

* Software and solver version.
* Geometry and element type.
* Mesh size and element count.
* Boundary conditions.
* Material properties.
* Solver settings.
* Stress and deformation results.
* Comparison against analytical calculations.

9. Discussion

Can different FEA software packages produce comparable results for the same engineering problem?

How does mesh refinement affect the accuracy of the solution?

What is the influence of element formulation on the predicted stress?

10. Goal

Establish a reproducible baseline engineering problem for the OpenFEA community.

Let’s simulate, validate and learn together!