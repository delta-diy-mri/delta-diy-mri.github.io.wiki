# Design, simulation and construction of planar gradients and associated shims

 
## Gradient coil design repo [here](https://github.com/imr-framework/planar_gradient_coil_design/tree/main)

The `amri_design_planar_gradient_coil.py` script is the core of this project, implementing the design and optimization of planar gradient coils for MRI. Below is a high-level explanation of the script:

### Key Steps in the Script

1. **Import Libraries**:
    - The script imports essential libraries such as `numpy`, `scipy`, `pymoo`, and `magpylib` for numerical computations, optimization, and magnetic field simulations.

2. **Define Target Gradient Field**:
    - The desired gradient field parameters (e.g., maximum gradient strength, direction, and linearity) are specified. These parameters guide the coil design process.

![Target_field](https://github.com/user-attachments/assets/55ce1e45-58d3-4dc5-b555-a5fc5ed6c592)

3. **Generate Sensors and Target Field**:
    - A grid of virtual sensors is created to evaluate the magnetic field. The target field is defined based on the desired gradient specifications.

4. **Initialize Coil Design**:
    - A `PlanarGradientCoil` object is instantiated with parameters such as coil radius, current, mesh resolution, and physical dimensions.

5. **Optimization Problem Setup**:
    - The optimization problem is formulated to minimize the difference between the generated and target magnetic fields. Constraints such as linearity and physical limitations are included. This is based on the design of the initial current density that can be estimated using a stream function approach.
![Stream_function_optimized](https://github.com/user-attachments/assets/89e3cc52-5e21-4886-90e6-02a673bb5bfe)


6. **Optimization Execution**:
    - Two optimization methods are supported:
      - **Scipy Optimization**: Uses `L-BFGS-B` for gradient-based optimization.
      - **Pymoo Genetic Algorithm**: Employs a multi-objective genetic algorithm for more complex scenarios. We are only using this method for now, to avoid challenges related to local minima.


7. **Solution Selection**:
    - If multiple solutions are found, the best one is selected based on the optimization objectives based on the solution that has the least cost of the objectives. Here is an example of the contour plots of the stream function that will deliver the gradient field required.
![Contour_diagram_coils](https://github.com/user-attachments/assets/3bdd8e8e-dc4b-4ad0-adac-b4265a6cdf4f)


8. **Visualization**:
    - The resulting coil patterns and magnetic fields are visualized using 3D scatter plots and contour plots.

   a. **X Gradient Coil**

![Coil_pattern_X_top_plate](https://github.com/user-attachments/assets/75afb981-604b-4612-ad04-d97ea07cec63)

   b.**Z Gradient Coil**

![Field_acheived](https://github.com/user-attachments/assets/1cf2aae1-bd0e-46c4-9294-cd5ecd32ff66)


9. **Save Results**:
    - The optimized stream function and coil patterns are saved for future use.

10. **Limitations**:
We have not included the z-gradient and the shielding for these planar gradients yet.


### Example Workflow

1. Define the target gradient field parameters.
2. Run the script to generate and optimize the coil design.
3. Visualize the results to verify the design.
4. Save the optimized coil configuration for manufacturing or further analysis.

This script provides a flexible and robust framework for designing planar gradient coils tailored to specific MRI applications.






## Passive shim design 


## STL files interfacing 


## 3D printing and integration with the scanner
![Picture2](https://github.com/user-attachments/assets/4e2e0fb5-d9aa-497b-9c53-58c179ad76c2)


![grad1](https://github.com/user-attachments/assets/875a99fb-36e0-486d-8cd3-14f6583c5336)


The CNC-fabricated gradients are inserted into the gradient holder slot that is screwed to the shim tray.


## Characterizing the magnet 





## Resources
1. [Planar gradient coils](https://mriquestions.com/open-scanner-gradients.html)
2. [Cylindrical Gradient coils](https://mriquestions.com/gradient-coils.html)
3. [Gradient (Z-direction)](https://mriquestions.com/how-do-z-gradients-work.html)
4. [Gradient (XY-direction)](https://mriquestions.com/x--and-y--gradients.html)
5. [Gradients-Different Topics](https://mriquestions.com/gradients.html)

