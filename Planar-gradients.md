# Design, simulation and construction of planar gradients and associated shims

 
## Gradient coil design repo [here](https://github.com/imr-framework/planar_gradient_coil_design/tree/main)

The `amri_design_planar_gradient_coil.py` script is the core of this project, implementing the design and optimization of planar gradient coils for MRI. Below is a high-level explanation of the script:

### Key Steps in the Script

1. **Import Libraries**:
    - The script imports essential libraries such as `numpy`, `scipy`, `pymoo`, and `magpylib` for numerical computations, optimization, and magnetic field simulations.

2. **Define Target Gradient Field**:
    - The desired gradient field parameters (e.g., maximum gradient strength, direction, and linearity) are specified. These parameters guide the coil design process.

3. **Generate Sensors and Target Field**:
    - A grid of virtual sensors is created to evaluate the magnetic field. The target field is defined based on the desired gradient specifications.

4. **Initialize Coil Design**:
    - A `PlanarGradientCoil` object is instantiated with parameters such as coil radius, current, mesh resolution, and physical dimensions.

5. **Optimization Problem Setup**:
    - The optimization problem is formulated to minimize the difference between the generated and target magnetic fields. Constraints such as linearity and physical limitations are included.

6. **Optimization Execution**:
    - Two optimization methods are supported:
      - **Scipy Optimization**: Uses `L-BFGS-B` for gradient-based optimization.
      - **Pymoo Genetic Algorithm**: Employs a multi-objective genetic algorithm for more complex scenarios.

7. **Solution Selection**:
    - If multiple solutions are found, the best one is selected based on the optimization objectives.

8. **Visualization**:
    - The resulting coil patterns and magnetic fields are visualized using 3D scatter plots and contour plots.

9. **Save Results**:
    - The optimized stream function and coil patterns are saved for future use.

### Example Workflow

1. Define the target gradient field parameters.
2. Run the script to generate and optimize the coil design.
3. Visualize the results to verify the design.
4. Save the optimized coil configuration for manufacturing or further analysis.

This script provides a flexible and robust framework for designing planar gradient coils tailored to specific MRI applications.






## Passive shim design 


## STL files interfacing 


## 3D printing and integration with the scanner


## Characterizing the magnet 








