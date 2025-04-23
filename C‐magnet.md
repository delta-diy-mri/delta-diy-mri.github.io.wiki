# Design, simulation, and construction

## Magnet - design and simulation!
![delta 1 simulation](https://github.com/user-attachments/assets/18896b05-38bb-48e5-9734-fd567c88ed0d)


A C-shaped permanent magnet was designed to generate 0.38T from two N52 permanent magnet discs, 8 inches in diameter and 2 inches in thickness, held 9.8 cm apart by AISI 1018 steel yoke, which also serves as a flux return path for the magnetic field. The design also constitutes two pole pieces mounted on the magnets to focus the magnetic field.

The design was done in SolidWorks, and the magnetic field was simulated in Opera Simulia
![b0 design and simulatio
![delta 1 design](https://github.com/user-attachments/assets/6704b023-1b7a-4ef8-ba06-03786fbbc333)
n](https://github.com/user-attachments/assets/54089f99-de33-461d-930f-776c21378b90)


1. Design half of the system

2. Save as a step file

3. Export the step file to Opera.

## Magnet - construction 

upload the assembly video


## Field mapping robot - overview and use 
![robot2](https://github.com/user-attachments/assets/f67acd82-8e76-4a78-a2d3-9b929b0553e3)

The field mapping robot is designed to deliver a sturdy three-axis linear stage with a working volume of 400 x 400 x 350 mm, measuring the magnetic field. It leverages the linear actuators for linear motion and aluminum profiles for mechanical support. The Raspberry Pi serves as the central component of the electrical subsystem, providing real-time control of the motor drivers. The RPi’s general-purpose input output library controls the inputs to the stepper motor by setting the direction and the number of steps to move. The Gauss meter measurement was read using a 16-channel ADC hat. 

## Magnetic field characterization using the field mapping robot - how to: step-by-step

Position the robot's hall sensor at the iso-center of the scanner

Move the probe backwards by half the length of the x-axis of the target volume to be measured and set it as the home position.

Set the dimensions (X, Y, Z) and the resolution of the desired volume to be measured.

Start the measurements.  

Resources:
1) [MRI Q & A](https://mriquestions.com/types-of-magnets.html)
2) [Our article on field mapping robot](https://iopscience.iop.org/article/10.1088/1361-6501/adbb09/meta)