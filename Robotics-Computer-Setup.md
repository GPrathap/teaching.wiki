# Setting up your computer

The whole software infrastructure is based on a standard [ROS Kinetic Installation](http://wiki.ros.org/kinetic/Installation/Ubuntu) running on a 64-bit Installation of [Ubuntu 16.04LTS](http://www.ubuntu.com/download/desktop). 


All required software is available on the School's lab PCs when booted into Ubuntu 16.04. This installation however might need update. Open a terminal and run:

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install ros-kinetic-uol-cmp3103m 
```

Should the above fail, it may be because your computer has some conflicting packages installed. Usually, this is resolved by running `sudo apt-get purge "*gazebo*"` first, before you re-do the last step above).

## Installation on a new machine (e.g. at home)

To install the required software packages on a fresh installation (e.g. at home) follow these [simple steps](https://github.com/LCAS/rosdistro/wiki#using-the-l-cas-repository-if-you-just-want-to-use-our-software) (you need to open a "terminal" to enter the required commands, you may want to read [this tutorial](http://www.howtogeek.com/140679/beginner-geek-how-to-start-using-the-linux-terminal/) if you have never used a Linux terminal before). **NOTE: You _MUST_ install [Ubuntu 16.04 LTS amd64](http://releases.ubuntu.com/16.04/) first. _No other version is supported_**.
The easiest is to use the automatic installer as follows:
1. `sudo apt-get update && sudo apt-get install curl` (curl is required for the next step)
2. `curl https://raw.githubusercontent.com/LCAS/rosdistro/master/lcas-rosdistro-setup.sh | bash -` (should install everything required)
3. `sudo apt-get install ros-kinetic-uol-cmp3103m` 