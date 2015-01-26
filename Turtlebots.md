
# Your Robots

Any practical exercises and assessments in this module are based on the [TurtleBot2](http://www.turtlebot.com/), a [Kuboki mobile robot base](http://kobuki.yujinrobot.com/home-en) equipped with a Microsoft Kinect for 3D perception.

![turtlebot](turtlebot_2_lg.png)

Rather than having a netbook as indicated in the figure, our robots feature a more powerful [INTEL NUC](http://www.intel.co.uk/content/www/uk/en/nuc/nuc-kit-d54250wykh.html) embedded PC with an i5 processor. 

The School of Computer Science has 16 of such robots available for teaching.

In addition, we have set up a simulation environment for development of your software. All software is based on the [Robot Operating System (ROS)](http://www.ros.org/), a distributed, robot-focused, middleware and development environment used by thousands of robot developers world-wide.


## Handling your Turtlebot

* These robots are expensive device, please handle with extra care!
 * No turtlebot should ever be put on a table
 * No drink or food around the robots
 * If the robot breaks, we will not be able to guarantee you access to a replacement for the rest of the term
* Every robot has its fixed place in one of the cupboards. Please remember where your turtlebot lives and put it back where it belongs after the lecture.

![turtle shelves](turtle_shelve.jpg)


### Turtlebot start-up
* During the second workshop you will be assigned a robot which you have to share with another student in the other workshop. You will therefore virtually have your own robot but please be aware that someone else is working on it as well. **So make regular backups of your code!**
 * You will get a user account on that robot with a dedicated username and password. Please remeber these details as you will need them to log in to the robot.
* Switch the main power button to __ON__

![Main power button](power_button1.png)

* Switch the button powering the PC to __ON__

![PC power button](power_button2.png)

* Start the PC by pressing its button

![PC on/off button](power_button3.png)

### Turtlebot shutdown and storage away

__AFTER__ using the robot, make sure you
1. Turn off the robot, both at the main power switch _and_ the separate switch for the PC (see images above). It has to be fully switched off or it will drain the battery!
1. Collect the charger unit and store it on the the robot's build-in shelf
1. Put the robot back at the same place you took it from: same cupboard, same shelf, same position (either left or right). Ask a demonstrator if unsure where to put it.


## Using your Turtlebot

### Connecting to the robot
This should only be necessary to start it and to update your code via a version control system, e.g. [github](www.github.com)

* Log in via ssh: `ssh -XC username@robot-ip`. `username` is the username you have been assigned, `robot-ip` is the ip of your robot. this process will also ask for your password. If it is the first time you connect to the robot from a PC it will ask you if you want to accept the fingerprint. Please answer yes and proceed to entering your password.
* To run a programme on your PC that executes commands on the robot, see [how to set-up your local environment](https://github.com/LCAS/teaching/wiki/Turtlebots#configuring-your-local-pc-environment-for-accessing-the-real-turtlebot). _This should be the default if you are not working with images or pointclouds._

### Starting the hardware drivers
For every of these commands you need a new terminal and have to ssh into the robot first.

* Run the bringup file: `roslaunch turtlebot_bringup minimal.launch`
* Run the cameras: `roslaunch turtlebot_bringup 3dsensor.launch` 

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

  with `<robot IP>` being the IP of your turtlebot. __Note:__ This needs to be run in every terminal you want to start components in that talk to your real robot.
 * `rostopic list` should now show you all the available topics on the robot.

### Setting up your local ros environment
**I will assume these standard names for workspace and packages. Please amend the commands where necessary if your workspace or package is called differently.**

* Create a workspace if you don't have one yet:
  ```
  mkdir -p ~/catkin_ws/src; cd ~/catkin_ws/src; catkin_init_workspace .;
  ```
* Create a package _assuming dependencies suitable for the first workshop task_:
  ```
  catkin_create_pkg commanding_velocity rospy std_msgs geometry_msgs
  ```
* Create a scripts directory for your first python ROS node:
  ```
  mkdir ~/catkin_ws/src/commanding_velocity/scripts
  ```
* Build the workspace for the first time
  ```
  cd ~/catkin_ws
  catkin_make
  ```

You can see that catkin created a lot of the infrastructure ROS needs to function so you don't have to worry about that any further (for now). The only thing that you have to keep in mind is that **you have to source an environment file every time you open a new terminal**:
```
source ~/catkin_ws/devel/setup.bash
```

## Starting to code
If you are not working on the robot you do need a `roscore` running on your machine:
  ```
  roscore
  ```

Everything will be done in python and spyder. To ensure that spyder knows about ROS, please do not start it from the icon in the short cut panel but from a terminal:
```
source ~/catkin_ws/devel/setup.bash
spyder
```
* Create a new file `Ctrl + N` and save it `Ctrl + S` in `catkin_ws/src/commanding_velocity/scripts` as `command_velocity.py`
* Make the script executable: `chmod a+x ~/catkin_ws/src/commanding_velocity/scripts/command_velocity.py` _only has to be done once_

### Simple "Hello World!"
A simple hello world programme could look like this:
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

import rospy


# Creating a custom class
class CommandVelocity():
    """Driving my robot
    """

    # This function is called when a new instance of the class is created
    def __init__(self):
        rospy.loginfo("Hello World")  # Using the ROS logger to print something

# main function
if __name__ == '__main__':
    # This has to be called before any other call to rospy
    rospy.init_node("command_velocity")  # command_velocity is the default name of the node
    cv = CommandVelocity()  # Createing an instance of above class
    rospy.spin()  # Keeping ROS alive until it catches a Ctrl + C

```
If you put this into the just create `command_velocity.py` and save it you are able to run it with:
```
source ~/catkin_ws/devel/setup.bash
rosrun commanding_velocity command_velocity.py
```

### Sending commands to the robots wheels
Building on the simple hello world example:
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

import rospy
from geometry_msgs.msg import Twist # This is the message type the robot uses for velocities


class CommandVelocity():
    """Driving my robot
    """

    def __init__(self):
        rospy.loginfo("Starting node")
        self.pub = rospy.Publisher("...", Twist) # Creating a publisher
        
    # A function to send velocities until the node is killed
    def send_velocities(self):
        r = rospy.Rate(10) # Setting a rate (hz) at which to publish
        while not rospy.is_shutdown(): # Runnin until killed
            rospy.loginfo("Sending commands")
            twist_msg = Twist() # Creating a new message to send to the robot
            ...
            self.pub.publish(twist_msg) # Sending the message via our publisher
            r.sleep() # Calling sleep to ensure the rate we set above

if __name__ == '__main__':
    rospy.init_node("command_velocity")
    cv = CommandVelocity()
    cv.send_velocities() # Calling the function
    rospy.spin()
```

A `Twist` message has two parts that are important:
* `Twist.linear`: this has x,y,z components for which you can specify the speed in m/s. Please don't go beyond 0.6
* `Twist.angular`: this also has x,y,z components and determines how quick the robot should rotate around one of the axes in m/s. Please don't go beyond 1.
To determine which axis you want to move along and turn arounf, please have a look at the picture below:

![Turtlebot axes](turtlebot_axes.png)

_Red: x, green: y, blue: z_