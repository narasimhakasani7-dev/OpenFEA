Project 001 – Cantilever Beam

Analytical Solution and Theoretical Validation

1. Purpose

This document provides the theoretical analytical solution for the cantilever beam defined in Project 001.

The calculations establish a reference for validating Finite Element Analysis (FEA) results obtained using different simulation software and element formulations.

The beam is analysed using classical Euler-Bernoulli beam theory.

2. Problem Parameters

Parameter	Symbol	Value
Beam length	L	500 mm
Beam width	b	25 mm
Beam thickness	h	10 mm
Applied vertical load	P	100 N
Young’s modulus	E	200,000 MPa
Poisson’s ratio	ν	0.30

Assumptions:

* Homogeneous and isotropic material.
* Linear elastic material behaviour.
* Small deformation theory.
* Constant rectangular cross-section.
* Perfectly fixed boundary condition.
* Point load applied at the free end.
* Self-weight neglected.

3. Cross-sectional Properties

For a rectangular cross-section, the second moment of area is:

I = bh³ / 12

Substituting:

I = (25 × 10³) / 12

I = 2083.33 mm⁴

Cross-sectional area:

A = b × h

A = 25 × 10

A = 250 mm²

4. Maximum Bending Moment

For a cantilever beam subjected to a point load at its free end:

Mmax = P × L

Mmax = 100 × 500

Mmax = 50,000 N·mm

The maximum bending moment occurs at the fixed support.

5. Maximum Bending Stress

Using the flexure formula:

σmax = Mmax × c / I

Where:

c = h / 2 = 5 mm

Substituting:

σmax = (50,000 × 5) / 2083.33

σmax = 120 MPa

The maximum nominal bending stress occurs at the outermost fibres near the fixed end.

6. Maximum Tip Deflection

For a cantilever beam with a concentrated load at the free end:

δmax = PL³ / 3EI

Substituting:

δmax = (100 × 500³) / (3 × 200,000 × 2083.33)

δmax = 10.0 mm

The maximum vertical deflection occurs at the free end.

7. Maximum Slope

The maximum slope occurs at the free end:

θmax = PL² / 2EI

Substituting:

θmax = (100 × 500²) / (2 × 200,000 × 2083.33)

θmax = 0.03 radians

8. Analytical Reference Results

Parameter	Theoretical Result
Cross-sectional area	250 mm²
Second moment of area	2083.33 mm⁴
Maximum bending moment	50,000 N·mm
Maximum nominal bending stress	120 MPa
Maximum tip deflection	10.0 mm
Maximum slope	0.03 rad

9. FEA Validation Guidelines

Contributors should compare their numerical results against the analytical reference values.

Recommended comparison parameters:

1. Maximum vertical displacement at the free end.
2. Nominal bending stress away from local support effects.
3. Deformation shape.
4. Stress distribution along the beam.
5. Mesh convergence behaviour.

Percentage difference can be calculated as:

Percentage Difference = |FEA Result - Analytical Result| / |Analytical Result| × 100

10. Important Engineering Considerations

The analytical solution is based on Euler-Bernoulli beam theory.

FEA results may differ because of:

* Element formulation and interpolation order.
* Mesh density and aspect ratio.
* Three-dimensional stress effects.
* Boundary condition implementation.
* Local stress concentrations near the fixed support.
* Shear deformation and geometric effects.

Important: The theoretical 120 MPa is the nominal bending stress, not necessarily the maximum local von Mises stress reported by a three-dimensional solid-element model.

For meaningful validation, compare stresses at equivalent physical locations and use mesh convergence studies.

11. Conclusion

The analytical solution provides the baseline reference for OpenFEA Project 001.

The expected maximum nominal bending stress is 120 MPa, and the expected maximum tip deflection is 10 mm.

These values will be used to assess the accuracy and consistency of different numerical simulation approaches.

⸻

OpenFEA | Project 001

Simulate. Validate. Improve. Share.