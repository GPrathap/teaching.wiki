If you want to install our module's system at home, you have basically two options: Either install as dual-boot natively on your computer or run it in either [VirtualBox](https://www.virtualbox.org/wiki/Downloads) or [VMware Workstation Player](https://www.vmware.com/uk/products/workstation-player/workstation-player-evaluation.html) (there are more success report for VMware, I think).

## Install Ubuntu 16.04 (official image)

In either case, you first install [Ubuntu 16.04 LTS amd64 (Desktop Image)](http://releases.ubuntu.com/16.04/). _No other versions are supported, it has to be the [64-bit PC (AMD64) desktop image](http://releases.ubuntu.com/16.04/ubuntu-16.04.6-desktop-amd64.iso) you install._ There is a good guide how to install [Windows 10 and Ubuntu 16.04 as dual boot](https://www.linuxtechi.com/how-to-dual-boot-windows-10-ubuntu-16-04/). And also [here to install from a USB stick](https://ubuntu.com/tutorials/tutorial-create-a-usb-stick-on-windows?_ga=2.259520330.13946039.1584633537-1960634102.1563537138#1-overview). If you install it in a virtual machine, make sure you give it around 6GB of RAM and give about 20GB hard disk space, and enable 3D acceleration.

__Disclaimer: Installing Ubuntu natively as dual-boot alongside Windows *can* go wrong (as always when you install a new OS). Make sure you know what you are doing and you have a backup plan to restore everything. Using a virtual machine is obviously safer (but potentially runs slower).__

Once you have Linux installed and you are logged in, open a terminal and simply do these few steps:

1. `sudo apt-get update && sudo apt-get dist-upgrade && sudo apt-get install curl` (curl is required for the next step)
2. `curl https://raw.githubusercontent.com/LCAS/rosdistro/master/lcas-rosdistro-setup.sh | bash -` (should install everything required)
3. `sudo apt-get install ros-kinetic-uol-cmp3103m ros-kinetic-desktop` 
4. reboot (shouldn't be needed, but just to be safe)

## Use prepared virtual appliance in VirtualBox or VMWare

As an alternative to install Ubuntu from scratch, you can also try downloading a virtual appliance we prepared for you: Download from http://lcas.lincoln.ac.uk/LCAS_Ubuntu.ova (it's huge, 8Gb, will take a while), and then choose "import appliance" in VirtualBox or VMWare. It should give you a readily available system *if* you virtualisation in VirtualBox or VMWare actually works. Username and password is the same as in the labs.

## Support

We have created a **public** support forum: [![Gitter](https://badges.gitter.im/LCAS/CMP3103M.svg)](https://gitter.im/LCAS/CMP3103M?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

This is public and you can see all posts there without even logging in. To post yourself you need to log in with GitHub, GitLab, or Twitter accounts. _WARNING: It is a public forum, so be careful what you post there. I'll have to take it down if inappropriate content is shared there._