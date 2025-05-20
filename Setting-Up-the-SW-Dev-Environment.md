Most of these items have been reproduced from the [original mri4all console](https://github.com/mri4all/console) repository for quick reference and structured for the workshop.

Contact sairamgeethanath@gmail.com for help or post [issues](https://github.com/delta-diy-mri/delta-diy-mri.github.io/issues) on this repository

**Make sure you have a stable internet connection. If you not use your phone's hotspot!**

## Step 1:  GitHub account 
If you do not have a GitHub account, please create one by visiting the [GitHub page](https://github.com/).

## Step 2: VS Code:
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


## Step 3: Virtual Machine using vagrant 

* If you are using a Macintosh with an M1 chip or later, jump to [Step 8](#step-8-macintosh-computers--m1-chipsets) 
* On Macintosh with Intel Chipset, @ 350 MBps it takes around 
* On windows 10 @ 140 MBps it takes around 33 minutes

a. Download and install vagrant from [here](https://developer.hashicorp.com/vagrant/install?ajs_aid=7864bc42-0569-460f-8440-cf18d3355d73&product_intent=vagrant) for your operating system.

b. Download and install VirtualBox for your operating system from [here] (https://www.virtualbox.org/wiki/Downloads). Choose Basic Mode during installation. Install from the 'VirtualBox Platform Packages.' You don't need to install the 'Extension Pack.' 

For further information, please also refer to my Wiki page on setting up the [vagrant virtual machine](https://github.com/imr-framework/vs-tabletop/wiki/Virtual-Machine-with-Vagrant) 

## Step 4: Download the console fork from the [workshop branch](https://github.com/sairamgeethanath/console/tree/workshop_2025)
In particular, we will be using the installation folder in subsequent steps.
Make sure it is the workshop_2025 branch, else we will not be able to run some aspects of the workshop code.

## Step 5: Install the VM  - abridged from the mri4all console page [here](https://github.com/mri4all/console/wiki/Setting-Up-the-Dev-Environment)
a. Create folder for MRI4ALL VM, e.g. C:\mri4all

b. From the downloaded code from Step 4, copy the installation folder to C:\mri4all (Note: Make sure that the browser does not add any extension to the file "Vagrantfile")

c. Open a command shell (either by pressing the windows key + r, and then typing 'cmd' in the box or clicking the Windows sign and then searching for 'command prompt') and go to the folder (e.g., cd C:\mri4all\installation)

d. Create the virtual machine by typing ```vagrant up```. This process will take several minutes (~ 5 minutes). You will see the output from the installation process in the command shell. When done, you will see "installation complete." Please do not click on any VM VirtualBox windows during the installation.

e. You can stop the virtual machine with "vagrant halt", restart it with "vagrant up", and get an SSH shell with "vagrant ssh". The VM can be deleted with "vagrant destroy".

f. If you want to share files/folders between the VM and host machine, please include this line in the vagrantfile under the installation folder:
``` 
config.vm.sync.folder ".", "/opt/sync_folder", type: "rsync", rsync__exclude: ".git/"
```
 A sample code snippet is provided below for reference
```
Vagrant.configure(2) do |config|
  config.vm.box = "bento/ubuntu-22.04" # 22.04 LTS
  config.vm.provision "shell", inline: $script
  config.vm.sync.folder ".", "/opt/sync_folder", type: "rsync", rsync__exclude: ".git/"
```

## Step 6: Running the code - reproduced from the console wiki for quick reference

a. When the VM is running, click on the bottom left icon in VS Code (“Open a Remote Window”) and select “Connect to Host”. Then click “Configure SSH Hosts…”. Add the following section to the configuration file (assuming the VM has been created in C:\mri4all) and save the configuration:
```
Host mri4all
  HostName 127.0.0.1
  User vagrant
  Port 2222
  UserKnownHostsFile /dev/null
  StrictHostKeyChecking no
  PasswordAuthentication no
  IdentityFile C:/mri4all/installation/.vagrant/machines/default/virtualbox/private_key
  IdentitiesOnly yes
  LogLevel FATAL  
```

d. Now, click on “Connect to Host” again and select mri4all from the list. During the first run, select “Linux” as Operating system. VS Code will now install the server application inside the VM. Afterwards, click on "Open Folder". The mri4all installation folder is at “/opt/mri4all/console”
e. Once connected, if you get a prompt to Install Python extensions from VS, please accept.

You should also see the code for the gradients, passive shimming, and Pypulseq loaded and ready to go!
For full details, please visit the mri4all console Wiki [here](https://github.com/mri4all/console/wiki/Setting-Up-the-Dev-Environment)

## Step 7: Starting MRI4ALL applications

To start and test the MRI4ALL services, open a terminal in VS Code. Activate the Python virtual environment with the following command:
```
source /opt/mri4all/env/bin/activate
```
Now you can start any of the Python programs in the folder /opt/mri4all/console (e.g., "python run_acq.py" for the acquisition service). Running the UI services requires the graphical frontend (X11). To start and open the X11 UI, go to the VirtualBox VM window that appeared when you started the VM. It should show a text based login screen. Login with the username "vagrant" (password "vagrant"). On the command shell type:
```
startx
```
This should now start the XFCE window manager. Open a terminal shell ("Terminal Emulator" in the top-left menu), activate the Python virtual environment, and start the UI service with:
```
source /opt/mri4all/env/bin/activate
cd /opt/mri4all/console
python run_ui.py
```
Forms for the UI (.ui files) can be created/modified with the "Qt Creator" which provides a graphical form editor. Qt Creator can be started with:
```
qtcreator
```

## Step 8: Macintosh computers >= M1 chipsets

 📢 Bad news first! The mri4all console cannot be run without changes to path in the code. So, that requires some work after the workshop.
The other two repositories can be installed like normal GitHub repos using the following steps. We successfully tested this on two laptops with M1/M2.

a. Passive shimming: In your VSCode select a folder you would like to install the repo, open a new terminal and type
```
git clone --branch workshop_2025 https://github.com/imr-framework/passive_shimming.git
```
Then using cmd + shift + P, select Python interpreter. 
**Please choose a Python version that is 3.10.x**
Then accept the requirements.txt from the cloned folder when VSCode prompts to install a virtual environment 


b.  Planar Gradient Coil Design: In your VSCode select a folder you would like to install the repo, open a new terminal and type
```
git clone --branch workshop_2025 https://github.com/imr-framework/planar_gradient_coil_design.git
```
Then, using cmd + shift + P, select Python interpreter. 
**Please choose a Python version that is 3.10.x**
Then accept the requirements.txt from the cloned folder when VSCode prompts to install a virtual environment 




## Set up of Redpitaya as a spectrometer
Please check out my Wiki page on the mri4all console repo on this [topic](https://github.com/mri4all/console/wiki/Setting-up-the-Red-Pitaya-board)
## Some common tips to run Python code
1. Activate the virtual environment using the commands
```
source <path_to_env>/bin/activate
python <path_to_source_code_file_to_run>
```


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

4. If you are using the Next Unit of Computing device for the host Linux system, then:
a. the bootscreen password is ```mri4all``` \
b. Given that the internet is shared, Ubuntu might not connect to internet on reboot. In these cases, please go to the network's settings - > IPv4 and uncheck ``` share with other computers``` to connect to internet. Once connected to internet, check the ```share with other computers ``` again to connect to the RedPitaya board.

## Contribution guidelines

## Areas of potential contribution

