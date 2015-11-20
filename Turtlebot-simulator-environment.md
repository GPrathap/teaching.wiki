# The simulated turtle

We created a simulator environment that remotely resembles Lab C and has two turtlebots in it. We also created a SLAM map which means that high level navigation works out of the box.

## Starting the simulator

To start the gazebo simulator using the Lab C environment, open a new terminal and run

```
roslaunch uol_turtlebot_simulator gazebo.launch
```

this should bring up the simulation environment. If you run gazebo for the first time after a fresh install it will download a few models from its online database and it might take a while until the GUI comes up. Please do not kill the process even though it will complain in red text that no namespace was found.

To add the robots to the simulation and start the navigation, open a new terminal and run

```
roslaunch uol_turtlebot_simulator robots.launch
```

which will add the robots in gazebo. All the published topics for each robot are the same and are prefixed with `/turtlebot_1` or `/turtlebot_2`.

### Moving the robot

To make one of the robots spin on the spot try using the command line tool `rostopic pub` publishing a [`geometry_msgs/Twist`](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html) to the topic `/turtlebot_1/cmd_vel`. Note, `linear.x` represents the forward speed of the robot in meters/second and `angular.z` represents the rotation in radians/second. try setting `angular.z = 0.5` and observe your robot spin. Positive values result in anti-clockwise, negative in clockwise rotation. 

## Starting the visualisation

You can use `rviz` and add all the topics and visualisations you like. See the [rviz user guide](http://wiki.ros.org/rviz/UserGuide) on how to use it. We also provide a launch file for rviz that loads a set-up showing all the relevant topics and visualisation. Just open a new terminal and run

```
roslaunch uol_turtlebot_simulator view_navigation.launch
```

### Making the robot move using rviz

In the top button bar you can find two buttons labelled `2D Nav Goal` where the left is for turtlebot 1 and the right for turtlebot 2. After clicking that button, move the mouse to a position on the shown map where you want the robot to move. Click and hold the left mouse button and you should see an arrow appearing. The arrow represents the orientation the robot should assume after arriving at that point. Just release the mouse button and the robot should start moving.