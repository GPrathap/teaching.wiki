
# Your Robots

Any practical exercises and assessments in this module are based on the [TurtleBot2](http://www.turtlebot.com/), a [Kuboki mobile robot base](http://kobuki.yujinrobot.com/home-en) equipped with a Microsoft Kinect for 3D perception.

![turtlebot](turtlebot_2_lg.png)

Rather than having a netbook as indicated in the figure, our robots feature a more powerful [INTEL NUC](http://www.intel.co.uk/content/www/uk/en/nuc/nuc-kit-d54250wykh.html) embedded PC with an i5 processor. 

The School of Computer Science has 16 of such robots available for teaching.

In addition, we have set up a simulation environment for development of your software. All software is based on the [Robot Operating System (ROS)](http://www.ros.org/), a distributed, robot-focused, middleware and development environment used by thousands of robot developers world-wide.

## Setting up your computer

The whole software infrastructure is based on a standard [ROS Indigo Installation](http://wiki.ros.org/indigo/Installation/Ubuntu) running on a 64-bit Installation of [Ubuntu 14.04LTS](http://www.ubuntu.com/download/desktop). 

All required software is available on the School's lab PCs when booted into Ubuntu 14.04. To install the required software packages on a fresh installation follow these simple steps (you need to open a "terminal" to enter the required commands, you may want to read [this tutorial](http://www.howtogeek.com/140679/beginner-geek-how-to-start-using-the-linux-terminal/) if you have never used a Linux terminal before):

1. Install Ubuntu 14.04 (if not already done) as detailed [here](http://www.ubuntu.com/download/desktop) (Make sure you choose 14.04 64bit)
1. Install ROS "Indigo" as described [here](http://wiki.ros.org/indigo/Installation/Ubuntu) (make sure you choose "ROS Indigo for Ubuntu 14.04"). Choose to install ros-indigo-desktop-full by entering `sudo apt-get install ros-indigo-desktop-full` in your terminal
1. Enable the LCAS package repositories:
  1. Add the LCAS public key to verify packages: 

     ```curl -s http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add -```
  1. Add the LCAS repository: 

     ```sudo apt-add-repository http://lcas.lincoln.ac.uk/repos/release```
  1. update your index: 

     ```sudo apt-get update```
1. Install the meta-package "uol_cmp3641m" that will install all required packages by issueing the following command: `sudo apt-get install ros-indigo-uol-cmp3641m`

## Configuring your local PC environment for accessing the real turtlebot

* In order to be able to talk to ROS components on your turtlebot, download the [`ros-network.sh`](https://gist.github.com/marc-hanheide/1ac6d9dfd6e89d4f6126) script, store it in your home directory, and run
  ```
  source ~/ros-network.sh <robot IP>
  ```

  with `<robot IP>` being the IP of your turtlebot. __Note:__ This needs to be run in every terminal you want to start components in that talk to your real robot.