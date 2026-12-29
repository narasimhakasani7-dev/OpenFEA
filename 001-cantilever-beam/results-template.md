OpenFEA – Project 001

FEA Results Submission Template

Thank you for contributing to OpenFEA!

Use this template to document your simulation results for the Cantilever Beam challenge.

The objective is to make simulation results reproducible, comparable and technically verifiable.

⸻

1. Contributor Information

* Contributor name:
* GitHub username:
* Country:
* Date of submission:

2. Simulation Software

* Software name:
* Software version:
* Solver type:
* Analysis type: Linear Static / Other

3. Material Properties

Property	Value
Material	Structural Steel
Young’s Modulus	200,000 MPa
Poisson’s Ratio	0.30
Density	7850 kg/m³

Mention any modifications to the material properties.

4. Geometry

Parameter	Value
Length	500 mm
Width	25 mm
Thickness	10 mm

Mention any geometry simplifications.

5. Boundary Conditions

* Fixed support location:
* Applied load: 100 N
* Load direction: Vertical downward
* Load application method:
* Additional constraints:

Include screenshots wherever possible.

6. Mesh Information

Parameter	Value
Element type	
Element order	Linear / Quadratic
Element count	
Node count	
Global element size	
Mesh quality metrics	

7. Simulation Results

Result	FEA Value	Unit
Maximum total deformation		mm
Tip vertical displacement		mm
Maximum von Mises stress		MPa
Nominal bending stress at comparison location		MPa
Maximum principal stress		MPa

Specify the location of each reported stress value.

8. Analytical Comparison

Parameter	Analytical Value	FEA Value	Difference (%)
Tip deflection	10.0 mm		
Nominal bending stress	120 MPa		

Explain any significant differences.

9. Mesh Convergence Study

Provide results for at least three mesh densities.

Mesh	Element Size	Element Count	Tip Deflection (mm)	Comparison Stress (MPa)
Coarse				
Medium				
Fine				

Discuss whether the solution approaches convergence.

10. Supporting Files

Attach the following wherever possible:

* Geometry or CAD file.
* Solver input or model file.
* Mesh screenshots.
* Boundary condition screenshots.
* Total deformation contour.
* Stress contour.
* Mesh convergence plots.

11. Engineering Observations

1. Did the simulation agree with analytical calculations?
2. Which element formulation was used?
3. How did mesh refinement affect the results?
4. Were any numerical difficulties encountered?
5. What would you improve in the model?

12. Conclusion

Summarize your findings and state whether the model successfully reproduces the analytical reference solution.

⸻

OpenFEA – Project 001

Simulate. Validate. Improve. Share.

Thank you for contributing to open engineering!