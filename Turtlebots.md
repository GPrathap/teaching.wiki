
# Your Robots

Any practical exercises and assessments in this module are based on the [TurtleBot2](http://www.turtlebot.com/), a [Kuboki mobile robot base](http://kobuki.yujinrobot.com/home-en) equipped with a Microsoft Kinect for 3D perception.


<img align="right" src="turtlebot_2_lg.png" width="20%"></img>
Rather than having a netbook as indicated in the figure, our robots feature a RaspBerry Pi B3+ to run ROS nodes and the drivers. 

In addition, we have set up a simulation environment for the development of your software. All software is based on the [Robot Operating System (ROS)](http://www.ros.org/), a distributed, robot-focused, middleware and development environment used by thousands of robot developers world-wide.


## Handling your Turtlebot

* These robots are expensive devices, please handle with extra care!
 * No turtlebot should ever be put on a table!
 * No drink or food around the robots
 * If the robot breaks, we will not be able to guarantee you access to a replacement for the rest of the term

### Turtlebot start-up
<img align="right" src="power_button1.png" width="20%"></img>
* You will be assigned a robot which you have to share with another student in the other workshop. You will therefore virtually have your own robot but please be aware that someone else is working on it as well. **So make regular backups of your code, or, better, put it on https://github.com or the likes!**
* The robot comes with one or two chargers (depending on the type of battery). Please always keep it plugged in when you are *not* using it. This is essential as fellow students wanting to use the robot after your depend on the robot being suitably charged when it's their turn.
* Switch the main power button to __ON__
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
* You will see the service directly available directly through this interface:
  <img src="index-rpi.png" width="50%" align="middle"/>
  * [`TMule Control`](#starting-the-hardware-drivers-tmule-control): Takes you a control panel to launch different services on the robot, required to start the ROS system you are using on the robot by the click of a button
  * `Jupyter`: A full [Python Notebook programming environment](#programming-in-jupyter) in your browser to directly program on the robots themselves.
  * you can ignore `VNC` and `blockly` for now.
  * You can also [download the VPN configuration to connect to the robot from any PC](#connecting-via-vpn-from-pc)  and use it in a distributed system


### Starting the hardware drivers (`TMule Control`):

On the main page of your in your browser click on `TMule Control`:

  <img src="tmule.png" width="80%" align="middle">

1. first click on "All Windows -> Check" to check what is already running
1. start *`roscore`* (and wait about 10 seconds for it to start)
1. start *`turtlebot`* drivers

If both `roscore` and `turtlebot` are green (you should here a short jingle from the robot when it connects), then your robot's ROS system with the robot drivers is ready to go!

## Programming the Robot

You have two options to program the robot. Either you [connect you desktop PC via a VPN connection](#connecting-via-vpn-from-pc), or you program directly in [Jupyter](#programming-in-jupyter). Using you desktop PC gives you more flexibility and also allows you to use `rviz` and other visualisation comfortable, while the Jupyter solution may work better if the WiFi quality is not good enough to stream data to your PC.

### Connecting via VPN from PC

To run a program on your PC that interacts with the robot, read this section.

This uses ROS ability to communicate with a `roscore` on a different machine (it is a distributed system). If you have already started `roscore` and `turtlebot` in the `TMule Control` then you have a ROS system already running on the robot. All needed now is to connect your PC to that `roscore` and communicate with other ROS nodes through the wireless network. As mentioned, ROS requires a fully connected network (i.e. no firewall in between your PC and the robot). To ensure this, you will be using a [VPN](https://en.wikipedia.org/wiki/Virtual_private_network), that you need to configure and start first on your local PC. 

#### Getting the VPN setup
1. On the main web page of your robot there is a link labelled "*Download VPN client config*". Click on it and store the file `rpi.ovpn` on your computer (e.g. on the `Downloads/` folder).
2. Edit the file, e.g. by running `gedit ~/Downloads/rpi.ovpn`, find the line looking like this:

    ```
    remote VPN_SERVER_ADDRESS 1194
    ```
    replace the existing IP address in that file with the one of your robot (something like `10.82.0.1`, see above). Then save and close the file
3. in one terminal tab run the actual VPN client: `sudo openvpn ~/Downloads/rpi.ovpn` (or whatever the path is to your config file). Keep this client running as long as you want to talk to your robot. The VPN has now assigned you another local IP address, and you can now reach the robot itself also via the IP address `192.168.2.1`. It is this address we will use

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

### Programming in Jupyter