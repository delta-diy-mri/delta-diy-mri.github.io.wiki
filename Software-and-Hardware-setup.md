# Software - SG

## GitHub account 

## VS Code:
1. Install VS Code from [here](https://code.visualstudio.com/download)
2. Make sure you have git installed on VS Code - listed under "Source Code" (Ctrl + Shift + G)
3. Install the apps listed below. 
- [ ] Remote – SSH 
- [ ] Remote – SSH: Editing Configuration Files (installing Remote - SSH should have installed this, but check)
- [ ] Remote Explorer (installing Remote - SSH should have installed this, but check)
- [ ] Python 
- [ ] Pylance
- [ ] Git Graph 
- [ ] Code Spell Checker
- [ ] Pretty_imports
- [ ] GitHub copilot
- [ ] GitHub Actions 
- [ ] Link GitHub Issues

For more info, visit [VS Code apps from mri4all](https://github.com/mri4all/console/wiki/Setting-Up-the-Dev-Environment). 


## Virtual Machine using vagrant 

For further information, please also refer to my Wiki page on setting up the [vagrant virtual machine](https://github.com/imr-framework/vs-tabletop/wiki/Virtual-Machine-with-Vagrant) 

## Set up of Redpitaya as a spectrometer
Please check out my Wiki page on the mri4all console repo on this [topic](https://github.com/mri4all/console/wiki/Setting-up-the-Red-Pitaya-board)

## Some troubleshooting tips:
1. If the Redpitaya does not connect to the computer on a Ubuntu system, please change the IPv4 settings to "Share with other computers" as in the screenshot below

<div align="center">
  <img src="https://github.com/user-attachments/assets/c8595ed6-dc40-4823-8edf-0b4198f784aa" width="400">
</div>

2. Once the Redpitaya is connected and you don't see the acquisition or reconstruction services getting started, then:\
     a. Copy-paste the two service files  /opt/mri4all/console/installation/mri4all_acq.service  and /opt/mri4all/console/installation/mri4all_recon.service to /etc/systemd/system

     b. edit the /etc/sudoers file to include\
`
mri4all ALL=(root) NOPASSWD: /bin/systemctl --no-block start mri4all_acq, /bin/systemctl --no-block stop mri4all_acq, /bin/systemctl --no-block restart mri4all_acq, /bin/systemctl --no-block kill mri4all_acq, /bin/systemctl --no-block status mri4all_acq
mri4all ALL=(root) NOPASSWD: /bin/systemctl --no-block start mri4all_recon, /bin/systemctl --no-block stop mri4all_recon, /bin/systemctl --no-block restart mri4all_recon, /bin/systemctl --no-block kill mri4all_recon, /bin/systemctl --no-block status mri4all_recon
`
\
     c. To edit the sudoers file you need to have superuser previleges, and then you can use the command: \
` sudo visudo`

## Contribution guidelines

## Areas of potential contribution


# Hardware - IEO
* Opera youtube videos
* CAD software
* List of hardware tools, vendor and price
* Pictures of relevant items