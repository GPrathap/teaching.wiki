# The Turtlebot Simulator - A Brief Tutorial

### Start-up
_For each of the following commands, open a new terminal _tab_ (press `Ctrl-Shift-T`) and then execute it._

* Empty world with keyboard teleop: 
  * Launch our simulator: `roslaunch uol_turtlebot_simulator simple.launch` or `roslaunch uol_turtlebot_simulator maze1.launch` (the second one launching an actual maze)

    _Note: There can be a few issues with the lab computers' NVIDIA drivers and the simulator. It may regularly fail initially. Just press `[Ctrl-C]` in the terminal and try again. Should it really not start, issue the command `killall -9 gzserver` to ensure a previously run simulator is properly terminated._

  * Keyboard teleop: `roslaunch uol_turtlebot_simulator keyop.launch`

### Control

```
Control Your Turtlebot!
---------------------------
Moving around:
   u    i    o
   j    k    l
   m    ,    .

q/z : increase/decrease max speeds by 10%
w/x : increase/decrease only linear speed by 10%
e/c : increase/decrease only angular speed by 10%
space key, k : force stop
anything else : stop smoothly

CTRL-C to quit
```

### Adding things to the simulation

In order to see something with our robot's sensors, we want to add some obstacles:

**Simple geometric objects**
* In the top left menu bar you can find a cube, sphere, and cylinder object.
* Click on one of them and then click in the simulation environment where you want to place it.

**More advanced objects**
* On the left hand side of the Simulator window, click on the `Insert` tab
* Expand the node that starts with `http://gazebosim.org/...`. This might take a few moments to download all the models form the database.
* Click on one of the object names and place it the simulator environment.

_Have a play with the environment and create some interesting arrangements._

### Visualising what the robot sees

* In a new terminal, run `RViz` with a pre-defined config file: `roslaunch uol_turtlebot_simulator turtlebot-rviz.launch`
* Explore all the visualisation widgets in RViz.
* Show the registered pointcloud:
  * Tick the box next to `Registered PointCloud`
  * Expand the `Registered PointCloud` node and select `/camera/depth/points` as the `Topic`
* Adding objects to see something:
 * If you haven't already done so, in Gazebo, select a cube, sphere, or cylinder and drop it with a mouse click in front of the robot
 * Go back to Rviz and observe what you can see

_Drive the robot through your environment using the teleop from above and see how it perceives the world in rviz._
 