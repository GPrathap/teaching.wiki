If you want to install our module's system at home, you have basically two options: Either install as dual-boot natively on your computer or run it in either [VirtualBox](https://www.virtualbox.org/wiki/Downloads) or [VMware Workstation Player](https://www.vmware.com/uk/products/workstation-player/workstation-player-evaluation.html) (there are more success report for VMware, I think).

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

## Support

Use your [module helpdesk on MS Teams](https://teams.microsoft.com/l/channel/19%3ae6554b8b937142c2b70b2eddd6b650c2%40thread.tacv2/CMP3103M%2520Autonomous%2520Mobile%2520Robotics?groupId=3b0b1631-750d-454f-933f-a7e1afcc245b&tenantId=952e47c4-05de-4282-83af-5f4b46b1628f) to get help with your installation, and also help others to set up theirs, please.
