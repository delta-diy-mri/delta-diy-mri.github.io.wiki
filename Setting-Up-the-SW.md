# Standard Operating Procedure: mri4all Console

## Disclaimer
These SOPs were validated on Ubuntu 20.04 LTS and 22.04.5 LTS.

## Table of Contents
1. [System Startup](#switching-on-the-system)
2. [Console Login & Environment Setup](#logging-in-on-the-console-screen)
3. [Running Console Software](#running-the-console-software)
4. [System Shutdown](#shutting-down)

## Acknowledgement
We acknowledge the [mri4all](https://github.com/mri4all) open-source community for developing accessible low-field MRI resources and the MRI-Uganda team for implementation support.

## Switching on the System
Power on the following hardware in sequence:
1. Console computer
2. Transmit amplifier
3. Receive amplifier
4. Gradient amplifier
5. Red Pitaya board
6. Gradient board

Allow 2-3 minutes for system stabilization before proceeding.

## Logging in on the Console Screen

### 1. Login as mri4all
Log into the console as user `mri4all`.
### 2. Open Terminal
Press **Ctrl+Alt+T** to open a terminal, or search for Terminal in applications.

![Terminal loaded](assets/loaded_terminal.png)

## Marcos server setup
### 1. Setup Marcos Server (First Terminal instance)
In a new terminal window (without the virtual environment), execute:
```bash
cd external/marcos_extras/
./marcos_setup.sh 169.254.173.250 rp-122
ssh root@169.254.173.250 "~/marcos_server"
```
Verify the marcos_server process is running:

![Marcos server running](assets/marcos_server_running.png)

### Debugging
Incase the marcos server is failing to load, try checking for the DHCP server connection if it is active
### Check state of the DHCP Server
```bash
sudo systemctl status isc-dhcp-server
```
If not active, activate it by starting the DHCP serve using the command:
```bash
sudo systemctl start isc-dhcp-server
```

Then repeat the process.


## Running the Console Software

### 1. Navigate to Console Directory (Second terminal)
```bash
cd /opt/mri4all/console
```

### 2. Activate Virtual Environment
```bash
source {ENV_NAME}/bin/activate
```
Replace `{ENV_NAME}` with your virtual environment directory name.

![Virtual environment activated](assets/ui_venv_demo.png)

### 3. Launch UI
From the terminal with the activated virtual environment, run:
```bash
python3 run_ui.py
```
**Note:** This command requires an activated virtual environment. If the prompt does not show the environment name, activate it first.

### 4. Select Subject
The mri4all UI will load. Unless instructed otherwise, select **phantom** as the default test subject.

![mri4all home screen](assets/phantomConsole.png)

### 5. Start Exam & Verify System Status
Click **Start Exam**, then navigate to **Control** → **System Status** to verify hardware connectivity.

![System status window](assets/systemStatus.png)

### 6. Run Hardware Diagnostics
From **Control**, select **Test** to execute a complete hardware validation scan. Verify all components report nominal status before proceeding.

![Hardware test results](assets/testScannerHardware.png)

### 7. Select Examination Type
Close the system status window. Choose your desired examination protocol from the available options.

![Examination selection](assets/chooseExamination.png)

### 8. Configure & Execute Exam
- Double-click the examination to open its configuration tab
- Modify acquisition parameters as needed
- Check the checkbox to execute the protocol

Examples for 1D-Spin-Echo:

![1D-Spin-Echo configuration](assets/useAppropriateValues.png)

![1D-Spin-Echo execution](assets/x.png)

### 9. Repeat & Save Results
Repeat steps 5-6 for additional examinations. Save graphical results to your desired output directory.

### 10. Close Examination
When complete, close the examination window.

![Close examination dialog](assets/closeExam.png)

### 11. Shutdown Console Software
Navigate to **Control** → **Shutdown** to gracefully stop the console software.

![Shutdown UI](assets/shutDownUI.png)  

## Shutting Down

### Console Software
1. From the mri4all UI, navigate to **Control** → **Shutdown**
2. Wait for the UI to close completely

### System Shutdown
1. Close all terminal windows
2. Power off hardware in reverse startup order:
   - Gradient board
   - Red Pitaya board
   - Gradient amplifier
   - Receive amplifier
   - Transmit amplifier
   - Console computer

Allow 30 seconds between powering off each component.