
# Your Robots

Any practical exercises and assessments in this module are based on the [TurtleBot2](http://www.turtlebot.com/), a [Kuboki mobile robot base](http://kobuki.yujinrobot.com/home-en) equipped with a Microsoft Kinect for 3D perception.


![turtlebot](turtlebot_2_lg.png)

<img src="turtlebot_2_lg.png" width="200"></img>

Rather than having a netbook as indicated in the figure, our robots feature a more powerful [INTEL NUC](http://www.intel.co.uk/content/www/uk/en/nuc/nuc-kit-d54250wykh.html) embedded PC with an i5 processor. 

The School of Computer Science has about 16 of such robots available for teaching.

In addition, we have set up a simulation environment for development of your software. All software is based on the [Robot Operating System (ROS)](http://www.ros.org/), a distributed, robot-focused, middleware and development environment used by thousands of robot developers world-wide.


## Handling your Turtlebot

* These robots are expensive devices, please handle with extra care!
 * No turtlebot should ever be put on a table
 * No drink or food around the robots
 * If the robot breaks, we will not be able to guarantee you access to a replacement for the rest of the term

### Turtlebot start-up
* You will be assigned a robot which you have to share with another student in the other workshop. You will therefore virtually have your own robot but please be aware that someone else is working on it as well. **So make regular backups of your code, or, better, put it on https://github.com or the likes!**
* The robot comes with one or two chargers (depending on the type of battery). Please always keep it plugged in when you are *not* using it. This is essential as fellow students wanting to use the robot after your depend on the robot being suitably charged when it's their turn.
* Switch the main power button to __ON__

    ![Main power button](power_button1.png)

* Make sure the robot's RaspberryPi is powered and booting up

### Turtlebot shutdown and storage away

__AFTER__ using the robot, make sure you to

1. unplug the RaspberryPi
1. turn off the robot.
1. collect the charger(s) and store it with the robot
1. tell a demonstrator to re-collect the robot and store it for you.

# Using your Turtlebot

When booting up the Rasberry Pis will connect to the `Robot` Wireless network, where each has been assigned a static IP address. Look up the robot's IP address (e.g. [here](https://docs.google.com/spreadsheets/d/e/2PACX-1vTfVDcI2Xwud7KN7wBpYEdFRzQcxuVWz6cW01zJrRe6InaBayX4VfgCsUzrAgGoyVPeJXlR7Hq5vmDy/pubhtml?gid=291043266&single=true)). In the following, the IP is assumed to be `10.82.0.1` 

**(This is only an example, you need to look up the IP of your own robot and replace any occurence of `10.82.0.1` with your own robot's IP!)**

## Connecting to the robot from your Browser

* open http://10.82.0.1/ in your browser (*again, `10.82.0.1` is only the example here, use your IP!*)
* You will see the service directly available directly through this interface
* 

* Find out the IP of your robot (from a demonstrator if you don't know yet)
* open a browser and go to the ip of your robot, e.g. `http://8.8.8.8` (of course with you robot's ID). You know see the main menu allowing you to access the different services:
  * `TMule Control`: Takes you a control panel to launch different services on the robot, required to start the ROS system you are using on the robot by the click of a button
  * `Jupyter`: A full Python programming environment in your browser to directly program on the robots themselves.
  * you can ignore `VNC` and `blockly` for now.
  * You can also download the VPN configuration to connect to the robot from any PC and use it in a distributed system

* To run a programme on your PC that executes commands on the robot, see [how to set-up your local environment](https://github.com/LCAS/teaching/wiki/Turtlebots#configuring-your-local-pc-environment-for-accessing-the-real-turtlebot). 

### Starting the hardware drivers (`TMule Control`):

1. first start *ROS core* (and wait about 5 seconds for it to start)
2. start *Turtlebot* drivers

## Working on your local PC
This uses ROS ability to communicate with a `roscore` on a different machine without needing an explicit ssh connection. All of this can therefore be done locally and you do not need to log in to the robot. But you have to set-up your working environment correctly as described blow.

### Configuring your local PC environment for accessing the real turtlebot

* In order to be able to talk to ROS components on your turtlebot, download the [`ros-network.sh`](https://gist.github.com/marc-hanheide/1ac6d9dfd6e89d4f6126) script
   ```
   wget https://gist.githubusercontent.com/marc-hanheide/1ac6d9dfd6e89d4f6126/raw/45028eb2a212c432e470b17a4c3998af6f13b09b/ros-network.sh -P ~/
   ```
  and run
  ```
  source ~/ros-network.sh <robot IP>
  ```

  with `<robot IP>` being the IP of your turtlebot. __Note:__ This needs to be run in every terminal you want to start components that talk to your real robot.
 * `rostopic list` should now show you all the available topics on the robot.
 * should you ever "bump" your robot, you need to release the emergency break with this command: `rosservice call /reset_bumper_stop`

