# The Various Phantom Experiments that we have

This is a phantom experiments documentation

## Phantoms present

### Key. 
![key](assets/Key.png). 

### 1. Phantom Zero
A CuSO₄ solution filled in a whole tube. This is a basic homogeneous phantom used for fundamental MRI testing and calibration.

![PhantomZero](assets/phantom_zero.png)

### 2. XZ-Phantom
A composite phantom with CuSO₄ solution filling one half of the tube and PVC filling the other half. This phantom is oriented to test imaging in different axes (XZ plane) and includes views at 180° rotation and Z-axis orientations (up and down), allowing for validation of gradient linearity and multi-directional imaging.

| XZ | XZ 180° | Z Up | Z Down |
|---|---|---|---|
| ![XZ Phantom](assets/xz_phantom.png) | ![XZ 180°](assets/xz180_phantom.png) | ![Z Up](assets/z_up_phantom.png) | ![Z Down](assets/z_down_phantom.png) |

### 3. Y Phantom
A phantom designed to image in the Y-axis direction, captured from both back and front perspectives. This completes the three-directional testing needed to validate all gradient coil orientations and imaging capabilities.

| Y Back | Y Front |
|---|---|
| ![Y Back](assets/y_back_phantom.png) | ![Y Front](assets/y_front_phantom.png) |

### 4. Lauterbur phantom 
A phantom that mimics the specific experimental setup Paul Lauterbur used to generate the first-ever 2D magnetic resonance image in 1973.  

![LeuterburPhantom](assets/LauterburPhantom.png). 

# The Phantom Experiment. 
These are a set of Experiments on various phantoms and coresponding sequences you can do on them.  

| Sequence | Phantoms | Acquisition Parameters |
|---|---|---|
|RF Spin Echo | 1. DI Water | TE = 5 |
| | | TR = 250 |
| |2. CuSO4 - 10, 20, 40 | TE = 5 |
| | | TR = 250 |
|1D Spin Echo | 1. X-Gradient | - |
| | 2. Z-Gradient | - |
| | 3. Y-Gradient | - |
|2D Spin Echo | 1. Lauterbur phantom | - |
