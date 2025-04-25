# Design, simulation and building of RF coils

## Design and simulation

The RF is a single channel Tx/Rx  single layer solenoid, 3cm inner diameter, 3.5cm outer diameter, 7cm long, 2.5mm pitch, litzwire diameter is 1.29mm (AWG 16), nad segmented in the middle.

<img src="https://github.com/user-attachments/assets/e5017e05-9432-49bd-83d9-d6fe10c2e2e8" width="200">

<p>
<img src="https://github.com/user-attachments/assets/8c6b8004-0be7-4e82-8f99-770b06991a9e" height="200">
</p>






## Building the RF coil
1.Design the cylinder with grooves in solidworks, and 3D print.

2. Wind the wire on the RF wire groove.

3. Measure inductance with LCR meter


3. Determine the tuning and matching capacitance
   
   https://onlinelibrary.wiley.com/doi/epdf/10.1002/cmr.b.20029

4. Solder the capacitors.


## Characterizing the RF coil outside and inside the magnet

1. Load the coil, tune and match the desired frequency and impedance, checking the VNA output.
2. Position the RF coil at the isocenter, re-tune and match the Larmor frequency and impedance using the VNA( the RF shiled causes a sihift in tuning frequency).

# Phantoms 
## 3D printed
* Concepts - SG
* Design and printing - IEO

## Relaxometry phantoms
* Concepts - SG
* Phantom Design - 
The phantom set consisted of one tube filled with ultrapure water and four tubes containing CuSO₄ solutions at concentrations of 6, 20, 40, and 60 mM in ultrapure water. All tubes were filled to the brim to minimize the presence of air and subsequently degassed by sonicating for 10 minutes in a water bath sonicator. Falcon 50 mL conical centrifuge tubes (1.2-inch diameter) were used for all samples.

## Resources

1) [Radiofrequency Coils](https://mriquestions.com/rf-coil-functions.html)
2) [RF coils-Different topics](https://mriquestions.com/rf--coils.html)
3) [Tuning and MatchingRequirements of RF Coils](https://onlinelibrary.wiley.com/doi/epdf/10.1002/cmr.b.20029)
