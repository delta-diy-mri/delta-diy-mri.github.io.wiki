## Pypulseq - introduction 

If you are new to Pypulseq, don't worry. We will have some introductory slides in the workshop. You can get started with Pypulseq using ChatGPT, Google Colab, or download the package itself.
For how to use Pypulseq with [ChatGPT](https://chatgpt.com/), use the prompt below to test it out:

<code>Write a Gradient Recalled Echo Pulse Sequence using imrframework's Pypulseq library for a total duration of 3 minutes and an in-plane resolution of 1 millimeter<code>

For trying the Google Colab and IDE scripting modes, visit our [Pypulseq's GitHub site](https://github.com/imr-framework/pypulseq)

## New flocra interpreter 
We have updated the way Pypulseq talks to the spectrometer (RedPitaya) and that is the [code base](https://github.com/sairamgeethanath/console) we will use for the workshop. The particular file to look into, if you are interested is the <code>console/external/flocra_pulseq/interpreter_pp.py <code>

## mri4all console - branch  - link to Sairam's fork
Our overall software package is available at this [fork](https://github.com/sairamgeethanath/console) from the mri4all console repo. Don't worry if you are not able to download and install this package by yourself. A simple installation file has been prepared and we will work with you to get that on your laptop through a virtual machine.

## Pulse sequences for this workshop
In this workshop, we will limit our usage to four simple sequences listed below. These should help us obtain the preliminary data we need to acquire during this workshop.

### Adjust frequency (SNR)

### RF Spin echo

### 1D Spin echo

### 2D Spin echo

## Exercises

### 1. Pypulseq - Radio-Frequency Spin Echo
Use the Jupyter Notebook on Google Colab [here](https://colab.research.google.com/drive/1TyanQEKbabfAy3aZh5Mw8se2SlD00wxL) \
a. Convert 2D multi-slice to 1D SE \
b. Convert 1D SE to RF SE 

### 2. Passive shimming - Change DSV
a. 5 cm \
b. 3 cm

### 3. Planar Gradient Design - Change DSV
a. 3.1 cm \
b. 3.5 cm