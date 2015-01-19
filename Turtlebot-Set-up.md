## Unboxing

The turtlebot comes fully assembled, including 

* an external power supply with a European plug for the PC (to run it without the robots battery)
* a power supply with English plug for the robot itself
* an Allen Key
* a very short assembly manual for the internal PC
* a Kobuki Quick Guide for the base

The top plate of the robot was mounted the wrong way around for the test robot. The turtle on the sticker should face in the same direction as the Kinect.

## Set-up

Documentation can be found [on the yujinrobot website](http://kobuki.yujinrobot.com/home-en/documentation/).

### Test if it is working
* Turn on the Kobuki base. On/Off switch next to the power in.
* Within in the first 3 seconds press and hold button B0 for 2 seconds.
* LED2 should start blinking red/yellow and Kobuki starts wandering around.
 * It will just go straight until it bumps into something, turn and go straight again.
* Catch it and turn it off to stop this first test.

### First start
* You need a digital or Mini-HDMI adapter to connect a Monitor
* A USB hub provides enough connections for keyboard and mouse
* The installed Ubuntu does not require a log in
* The keyboard layout is set to Spanish by default with the option to switch to English US. Remove both and set English UK as default.
* Get the MAC address of the turtlebot and enter it here: [[Turtlebot MAC Addresses|Turtlebot-MAC-Addresses]]
* update the system: `sudo apt-get update`, `sudo apt-get upgrade`
 * If the robot is not on any wifi yet, use the UOL-Legacy one for example.
* Update the installed packages:
 * Go to workspace: `cd ~/turtlebot/src`
 * Update all the packages inside. Go into each directory under `turtlebot/src` and do: `git pull`
 * Install dependencies: `cd ~/turtlebot; rosdep install --from-paths src/ -y -r -n`
 * Rebuild the workspace: `cd ~/turtlebot; catkin_make`
 * Source the environment: `. ~/turtlebot/devel/setup.bash`
* Edit the `.bashrc` file
 * Open it: `gedit ~/.bashrc`
 * Append these to lines to the end:
 ```
export TURTLEBOT_NAME=<the_name_you_have_chosen>
export TURTLEBOT_TYPE=kobuki
export ROS_HOSTNAME=`ip addr show dev wlan0 | grep "inet " | sed 's/.*inet \([0-9\.]*\).*/\1/'`                                                                                    
export ROS_IP=`ip addr show dev wlan0 | grep "inet " | sed 's/.*inet \([0-9\.]*\).*/\1/'`
```
 * Save and close the file and open a new terminal, close the old one
* Since there is no laptop we have to disable the laptop monitor in the standard bringup file:
 * Set the editor for ROS to gedit as vim is not installed: `EDITOR=gedit`
 * Open the launch file: `rosed turtlebot_bringup minimal.launch`
 * Comment lines 24 to 26

### General Info

Username: `turtlebot`
Password: `ros`

### Starting the software
* Run the bringup file: `roslaunch turtlebot_bringup minimal.launch`
* Run the dashboard: `roslaunch turtlebot_dashboard turtlebot_dashboard.launch`
* Run the cameras: `roslaunch turtlebot_bringup 3dsensor.launch` 