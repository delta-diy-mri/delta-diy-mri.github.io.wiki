# Design, simulation and building of RF coils

## Design and simulation


The transverse orientation of the B0 field in an H-shaped magnet design allows the use of a solenoid geometry for RF coil[2], that is between a factor of two and three more sensitive than a linear saddle or bird cage[3]. A single-channel transmit-receive solenoid coil was designed with an inner diameter of 3.4 cm, an outer diameter of 3.8 cm, and a length of 7.6 cm. It features a 2.5 mm pitch and is wound with Litz wire (AWG 16). The coil is segmented into four and connected by surface mount capacitors to reduce dielectric losses in the sample, and phase shifts along the length of the conductor. It is tuned to an operating frequency of 11.475 MHz and tuned to 50 ohms using two variable capacitors(Knowles voltronics,USA). To reduce the skin and proximity effect, we chose Litz wire, consisting of many thin insulated wire strands, each with a diameter smaller than the skin depth[1]. To position the sample at the iso-center, a sample holder with a cross grid was built, that slides the sample in and out of the rf coil.

RF shield was made from a thin layer of solid copper tape, designed to mitigate electro- magnetic interference (EMI) by minimizing the interaction between the RF coil and its external environment. Caution should be taken as the shield comes closer to the coil, the transmit field becomes increasingly localized between the shield and the RF coil, and the B1 + magnitude in the sample gets correspondingly lower; therefore, the closer the shield to the RF coil, the greater the reduction in transmit efficiency. When the RF coil is positioned in close proximity to the shield, it introduces a negative mutual inductance into the RF coil circuit and raises the resonance frequency. Consequently, it is essential to integrate the RF shield during the processes of coil tuning and impedance matching.


<img src="https://github.com/user-attachments/assets/e5017e05-9432-49bd-83d9-d6fe10c2e2e8" width="200">

<p>
<img src="https://github.com/user-attachments/assets/8c6b8004-0be7-4e82-8f99-770b06991a9e" height="200">
</p>
<img src="https://github.com/user-attachments/assets/6a844a19-9f5d-45b9-b687-0d824fbde030" height="200">
</p>






## Building the RF coil
1. Design the cylinder with grooves in SolidWorks, and 3D print. [File](assets/3cm_rf1.SLDPRT)

2. Wind the [copper wire](https://https://www.amazon.com/MAGNET-WIRE-16-AWG-Temperature/dp/B0978DQZ2R/ref=sr_1_3?crid=2UZ3V2L1PR1V0&dib=eyJ2IjoiMSJ9.6OkVPhmGGMdNURNSx1pFJXo7EJP0Yk9zG1PuEBJVuIVY4-I04FBUoPShCfd7rdNqEGCaHZ3TxCCjZt8zeHUsfKpn9_gHnjqsjlcznaP_UmwjxRk8ZMUM0rGNHrf8cll4SH3fCQodClpupsxHr7yqjh1_xWNKjFP_uCis-dgI6W1HRqH56g_d4JU_q9ERx0q0ccWA681bSXWqbYb0uY5aWFfclS4Kn7zvVPPBqUKIqew.cHH5WNPEqjVEM4Jvk7zCy65A7xJGecCtcdf7PMsLJls&dib_tag=se&keywords=16%2Bawg%2Bcopper%2Bmagnet%2Bwire&qid=1772576559&sprefix=16%2Bawg%2Bcopper%2Bmagnet%2Bwire%2Caps%2C134&sr=8-3&th=1) on the RF wire groove. 

3. Measure inductance with LCR meter, it should reflect an inductance of 9.94uH.


4. Determine the tuning and matching capacitance. [Article](https://onlinelibrary.wiley.com/doi/epdf/10.1002/cmr.b.20029)

The tuning and matching capacitances are 19.86pF and 21.37pF, respectively. 
Adjust the variable capacitors to the required capacitance using a lCR meter. 
   

5. Solder the capacitors.


## Characterizing the RF coil outside and inside the magnet

1. Load the coil with phantom, tune and match the desired frequency and impedance, checking the VNA output.
2. Position the RF coil at the isocenter, re-tune and match the Larmor frequency and impedance using the VNA( the RF shiled causes a sihift in tuning frequency).
3. The coil should reflect a reflection coefficient of -35dB at 11.4Mhz.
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
