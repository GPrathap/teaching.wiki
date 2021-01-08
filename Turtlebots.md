# CONTENT
   * [Your Robots](#your-robots)
      * [Handling your Turtlebot](#handling-your-turtlebot)
         * [Turtlebot start-up](#turtlebot-start-up)
         * [Turtlebot shutdown and storage away](#turtlebot-shutdown-and-storage-away)
   * [Using your Turtlebot](#using-your-turtlebot)
      * [Connecting to the robot from your Browser](#connecting-to-the-robot-from-your-browser)
         * [Starting the hardware drivers (TMule Control):](#starting-the-hardware-drivers-tmule-control)
      * [Programming the Robot](#programming-the-robot)
         * [Connecting via VPN from PC](#connecting-via-vpn-from-pc)
            * [Getting the VPN setup up and running](#getting-the-vpn-setup-up-and-running)
            * [Configuring the ROS system on your PC to talk to the robot](#configuring-the-ros-system-on-your-pc-to-talk-to-the-robot)
         * [Programming in Jupyter](#programming-in-jupyter)
            * [Using the terminal in Jupyter to issue ROS commands](#using-the-terminal-in-jupyter-to-issue-ros-commands)
            * [Running Python Code in Jupyter](#running-python-code-in-jupyter)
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
* Make sure the robot's RaspberryPi is powered and booting up, it should connect to the network. When it is connected you should see it listed in https://lcas.lincoln.ac.uk/hosttrack/.

### Turtlebot shutdown and storage away

__AFTER__ using the robot, make sure you to

1. unplug the RaspberryPi
1. turn off the robot.
1. collect the charger(s) and store it with the robot
1. tell a demonstrator to re-collect the robot and store it for you.

# Using your Turtlebot

When booting up the Rasberry Pis will connect to the `Robot` Wireless network, where each has been assigned a static IP address. Look up the robot's IP address (e.g. [in this table](https://docs.google.com/spreadsheets/d/e/2PACX-1vTfVDcI2Xwud7KN7wBpYEdFRzQcxuVWz6cW01zJrRe6InaBayX4VfgCsUzrAgGoyVPeJXlR7Hq5vmDy/pubhtml?gid=291043266&single=true) or this [website listing robots currently connected](https://lcas.lincoln.ac.uk/hosttrack/)). In the following, the IP is assumed to be `10.82.0.1` (your real IP will likely be different in the last segment, e.g. something like `10.82.0.90`).

**(This is only an example, you need to look up the IP of your own robot and replace any occurence of `10.82.0.1` with your own robot's IP!)**

## Connecting to the robot from your Browser

* open http://10.82.0.1/ in your browser (*again, `10.82.0.1` is only the example here, use your IP!*)
* You will see the service directly available directly through this interface:
  <img src="index-rpi.png" width="50%" align="middle"/>
  * [`TMule Control`](#starting-the-hardware-drivers-tmule-control): Takes you a control panel to launch different services on the robot, required to start the ROS system you are using on the robot by the click of a button
  * `Jupyter`: A full [Python Notebook programming environment](#programming-in-jupyter) in your browser to directly program on the robots themselves.
  * you can ignore `VNC`, `blockly`, and `update`, they are of no use in this module.
  * You can also [download the VPN configuration to connect to the robot from any PC](#connecting-via-vpn-from-pc)  and use it in a distributed system


### Starting the hardware drivers (`TMule Control`):

On the main page of your in your browser click on `TMule Control`:

  <img src="tmule.png" width="80%" align="middle">

1. first click on "All Windows -> Check" to check what is already running (they'll show up as green)
1. start *`roscore`* (and wait about 20(!) seconds for it to start)
1. start *`turtlebot`* drivers

If both `roscore` and `turtlebot` are green (you should here a short jingle from the robot when it connects), then your robot's ROS system with the robot drivers is ready to go!

## Programming the Robot

You have two options to program the robot. Either you [connect your desktop PC via a VPN connection](#connecting-via-vpn-from-pc), or you program directly in [Jupyter](#programming-in-jupyter). Using your desktop PC connected via VPN gives you more flexibility and also allows you to use `rviz` and other visualisation comfortably, while the Jupyter solution may work better if the WiFi quality is not good enough to stream data to your PC, and is easier to setup (you may try this one first!).

### Programming in Jupyter

Jupyter is an integrated environment for the development in so-called Interactive Python Notebooks. An example notebook you can see at https://github.com/LCAS/rpi_jupyter/blob/master/publisher.ipynb. And some are also available on the robot's themselves. Through Jupyter you can very easily try out Python code on the robot or through a local terminal. Everything is accessed through your browser (even on Windows) and the code runs on the robot.
You can reach the Jupyter server on the robot from the main web page of your robot in your browser (see above).

#### Using the terminal in Jupyter to issue ROS commands

<img src="jupyter-menu-terminal.png" align="left" width="15%">
Once you are in Jupyter you can open a new terminal in your browser, running locally on the robot. This is a full terminal, just like you have on your computer, so you can run commands like `rostopic`, `rosnode`, etc. Try it out once the robot drivers are fired up.

#### Running Python Code in Jupyter

<img src="jupyter-menu-python.png" align="left" width="15%">
As the default version of Python in ROS melodic is still "2", you can open a new interactive Python notebook ("Python 2"). In this "*ipynb*" you can then run any Python code (and even include documentation in between actual code fragments, hence Python notebook). 

One **important practicality**: ROS only allows a process to be initialised once. Interactive Python will, therefore, register itself once as a ROS client, and running things like `rospy.init_node` again in the same session are possibly doomed to fail. So, before you run code in Jupyter that reinitialises a connection to ROS, make sure to "Restart Kernel and clear all Outputs...", this starts a new Python process and your code runs on a clean slate.

Hack away!

### Connecting via VPN from PC

To run a program on your PC that interacts with the robot using ROS, read this section.

This uses ROS ability to communicate with a `roscore` on a different machine (remember, it is a distributed system, and all that is needed is for the different machines to talk to the _name service_ `roscore`). If you have already started `roscore` and `turtlebot` in the `TMule Control` then you have a ROS system already running on the robot. All needed now is to connect your own PC to that `roscore` and communicate with other ROS nodes through the wireless network. As mentioned, ROS requires a fully connected network (i.e. no firewall in between your PC and the robot). To ensure this, you will be using a [VPN](https://en.wikipedia.org/wiki/Virtual_private_network), that you need to configure and start first on your local PC. 

#### Getting the VPN setup up and running
1. On the main web page (something like http://10.82.0.1, remember to use your robot's IP!) of your robot there is a link labelled "*Download VPN client config*". Click on it and store the file `rpi.ovpn` on your computer (e.g. in the `Downloads/` folder).
2. Edit the file, e.g. by running `gedit ~/Downloads/rpi.ovpn`, find the line looking like this:

    ```
    remote 10.*.*.* 1194
    ```
    replace the existing IP address in that file with the one of your robot (something like `10.82.0.1`, see above). Then save and close the file
3. in one terminal tab run the actual VPN client: `sudo openvpn ~/Downloads/rpi.ovpn` (or whatever the path is to your edited config file). Keep this client running as long as you want to talk to your robot. The VPN has now assigned you another local IP address, and you can now reach the robot itself also via the IP address `192.168.2.1` (this is now the same for whatever robot you connected to). It is this address we will use to communicate via ROS.

#### Configuring the ROS system on your PC to talk to the robot
Now that the VPN is running (you must leave it running to talk to the robot!), you can connect now using ROS on your PC to access the resources and nodes on the robot via this network (distributed system). For this to work, a few environment variables need to be set so that ROS knows which robot to talk to. Remember, through the VPN, your robot has the address `192.168.2.1` (yes, this is the same for any robot!), so we need to tell ROS to use the `roscore` on the robot, not the local one.


1. In order to set the correct environment variables easily, download the [`ros-network.sh`](https://raw.githubusercontent.com/marc-hanheide/network-scripts/master/ros-network.sh) script. Here below is a one-liner to download this into the home directory. This is of course only needed if the file `ros-network.sh` isn't already there. If it is *not*, run this:
   ```
   wget https://raw.githubusercontent.com/marc-hanheide/network-scripts/master/ros-network.sh -P ~/
   ```
1. Now *in every terminal* (this configuration is per terminal window/tab!) you want ROS to talk to the actual robot rather than your local `roscore`, run 
   ```
   source ~/ros-network.sh 192.168.2.1
   ```
  __Important Reminder:__ This needs to be run in every terminal you want to start components that talk to your real robot.
1. `rostopic list` should now show you all the available topics on the real robot.
1. you can now run `roslaunch uol_turtlebot_simulator turtlebot-rviz.launch` and see the actual live data from the robot rather than the simulation. Have a go.
1. You can now also start VS code (command `code`) in a terminal you have configured with `ros-network`, and any Python code you run in it will actually talk to the robot.

