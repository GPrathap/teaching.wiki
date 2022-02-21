If you want to install our module's system at home, you have basically two options: Either install as dual-boot natively on your computer or run it in either [VirtualBox](https://www.virtualbox.org/wiki/Downloads) or [VMware Workstation Player](https://www.vmware.com/uk/products/workstation-player/workstation-player-evaluation.html) (there are more success report for VMware, I think). The easiest solution, however, is to use our official **Docker image**, see below.

## Install Ubuntu 18.04 (official image)

In either case, you first install [Ubuntu 18.04 LTS amd64 (Desktop Image)](http://releases.ubuntu.com/18.04/). _No other versions are supported, it has to be the [64-bit PC (AMD64) desktop image](http://releases.ubuntu.com/18.04/ubuntu-18.04.3-desktop-amd64.iso) you install._ There is a good guide how to install [Windows 10 and Ubuntu 18.04 as dual boot](https://www.linuxtechi.com/how-to-dual-boot-windows-10-ubuntu-16-04/). And also [here to install from a USB stick](https://ubuntu.com/tutorials/tutorial-create-a-usb-stick-on-windows?_ga=2.259520330.13946039.1584633537-1960634102.1563537138#1-overview). If you install it in a virtual machine, make sure you give it around 6GB of RAM and give about 20GB hard disk space, and enable 3D acceleration.

__Disclaimer: Installing Ubuntu natively as dual-boot alongside Windows *can* go wrong (as always when you install a new OS). Make sure you know what you are doing and you have a backup plan to restore everything. Using a virtual machine is obviously safer (but potentially runs slower).__

Once you have Linux installed and you are logged in, open a terminal and simply do these few steps:

1. `sudo apt-get update && sudo apt-get dist-upgrade && sudo apt-get install curl` (curl is required for the next step)
2. `curl https://raw.githubusercontent.com/LCAS/rosdistro/master/lcas-rosdistro-setup.sh | bash -` (should install everything required)
3. `sudo apt-get install ros-melodic-uol-cmp3103m ros-melodic-desktop` 
4. reboot (shouldn't be needed, but just to be safe)

### Configure your terminal
Now, in order to use ROS, the terminal needs to be configured with the right environment. The single command to do this is: `source /opt/ros/melodic/setup.bash`. To ensure this is automatically executed, the script above puts this automatically into the config file `.bashrc` in your home directory. If you did _*not*_ use the install script above, you may have to do that manually: `echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc`. Then every new terminal will be ready to use ROS fully.

## Use our L-CAS desktop Docker image

This provides you with a pre-confidured container, with all dependencies installed, with a Ubuntu desktop accessible in your browser:

<img width="50%" align="right" alt="image" src="https://user-images.githubusercontent.com/1153084/155011128-514f9854-2cb8-46e7-b4e4-fa2047d7f982.png"/>

1. Install Docker on your computer (Windows, OSX, Linux): https://docs.docker.com/get-docker/
    * Make sure to also install `docker-compose` (comes preinstalled for the Windows and OSX Docker Desktop versions)
1. start "Docker Desktop" (if not automatically started)
1. download our [`docker-compose.yaml`](https://github.com/LCAS/lcas-docker-images/raw/main/lcas.lincoln.ac.uk/lcas/novnc-desktop-standalone/bionic/docker-compose.yaml), save it somewhere in your computer
1. In a terminal ("shell") on your computer, run the following commands:
    1. Log in to our docker registry: `docker login -u lcas lcas.lincoln.ac.uk` (the _password_ is available from your module team on [MS Teams](https://teams.microsoft.com/l/channel/19%3a0qIPUiVgDt5YfD1QJtd7hZXeBE_T6y4m42SGjtByLMM1%40thread.tacv2/General?groupId=6d5e8a65-e3ac-4c20-b708-dc006b89ac0d&tenantId=952e47c4-05de-4282-83af-5f4b46b1628f)
    1. in the directory where your stored the above [`docker-compose.yaml`](https://github.com/LCAS/lcas-docker-images/raw/main/lcas.lincoln.ac.uk/lcas/novnc-desktop-standalone/bionic/docker-compose.yaml), run the following command: `docker-compose up`. When running this for the first time, the docker image will be downloaded (up to 5Gb), so it will take a while. Subsequently, this will be quick.
1. Point your browser to http://localhost:6080/vnc.html and click "_Connect_". If all goes well, you should have a shiny (but lean) Ubuntu desktop in front of you in your browser (see right)



# Support

Use your [module channel on MS Teams](https://teams.microsoft.com/l/channel/19%3a0qIPUiVgDt5YfD1QJtd7hZXeBE_T6y4m42SGjtByLMM1%40thread.tacv2/General?groupId=6d5e8a65-e3ac-4c20-b708-dc006b89ac0d&tenantId=952e47c4-05de-4282-83af-5f4b46b1628f) to get help with your installation, and also help others to set up theirs, please.
