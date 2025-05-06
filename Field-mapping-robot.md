## Field mapping robot - overview and use 
![robot2](https://github.com/user-attachments/assets/f67acd82-8e76-4a78-a2d3-9b929b0553e3)

The field mapping robot is designed to deliver a sturdy three-axis linear stage with a working volume of 400 x 400 x 350 mm, measuring the magnetic field. It leverages the linear actuators for linear motion and aluminum profiles for mechanical support. The Raspberry Pi serves as the central component of the electrical subsystem, providing real-time control of the motor drivers. The RPi’s general-purpose input output library controls the inputs to the stepper motor by setting the direction and the number of steps to move. The Gauss meter measurement was read using a 16-channel ADC hat. 

## Magnetic field characterization using the field mapping robot - how to: step-by-step

1. Position the robot's hall sensor at the iso-center of the scanner

     cd fmr
python move_to_home.py x y z

2. Move the probe backwards by half the length of the x-axis of the target volume to be measured and set it as the home position.

3. Set the dimensions (X, Y, Z) and the resolution of the desired volume to be measured.

4. Start the measurements.  
   
  

## Resources
1. Check out the presentation on building the robot step-by-step in this [Building Guide](https://github.com/imr-framework/mapping_robot/blob/main/robot%20build.pptx)

1. Oiye, I.E., Poojar, P., Qian, E., Vaughan, J.T. and Geethanath, S., 2025. A standalone and cost-effective MR-compatible computer numerical control machine for simultaneous, multi-parameter mapping. Measurement Science and Technology, 36(4), p.045902. [Article](https://iopscience.iop.org/article/10.1088/1361-6501/adbb09/meta)