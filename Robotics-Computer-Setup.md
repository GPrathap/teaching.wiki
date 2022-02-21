# Setting up your computer

The whole software infrastructure is based on a standard [ROS melodic Installation](http://wiki.ros.org/melodic/Installation/Ubuntu) running on a 64-bit Installation of [Ubuntu 18.04LTS](http://www.ubuntu.com/download/desktop). 


All required software is available on the School's lab PCs when booted into Ubuntu 18.04. This installation however might need update. Open a terminal and run:

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install ros-melodic-uol-cmp3103m ros-melodic-desktop 
```

Should the above fail, it may be because your computer has some conflicting packages installed. Usually, this is resolved by running `sudo apt-get purge "*gazebo*"` first, before you re-do the last step above).

## Easy Installation on a new machine (e.g. at home)

check [[Home Installation]] (also for the easy to use Docker-based installation)

If you want to install a native Ubuntu for this module, check this (summary of what is in [[Home Installation]]):

You will need [Ubuntu 18.04 LTS amd64 (Desktop Image)](http://releases.ubuntu.com/18.04/). _No other version is currently supported, it has to be the [64-bit PC (AMD64) desktop image](http://releases.ubuntu.com/18.04/ubuntu-18.04.3-desktop-amd64.iso) you install._ There is a good guide how to install [Windows 10 and Ubuntu 18.04 as dual boot](https://www.linuxtechi.com/how-to-dual-boot-windows-10-ubuntu-16-04/). Once you have Linux installed and you are logged in, open a terminal and simply do these few steps:

1. `sudo apt-get update && sudo apt-get dist-upgrade && sudo apt-get install curl` (curl is required for the next step)
2. `curl https://raw.githubusercontent.com/LCAS/rosdistro/master/lcas-rosdistro-setup.sh | bash -` (should install everything required)
3. `sudo apt-get install ros-melodic-uol-cmp3103m ros-melodic-desktop` 
4. reboot (shouldn't be needed, but just to be safe)