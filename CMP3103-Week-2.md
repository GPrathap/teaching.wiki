# Week 2: First steps with ROS Programming
  * [Preparation](#preparation)
     * [Your Real Robot (handling and programming)](#your-real-robot-handling-and-programming)
     * [On the simulated robot (gazebo)](#on-the-simulated-robot-gazebo)
  * [Mini Tasks of week 2:](#mini-tasks-of-week-2)
     * [Task 1: Make your robot move using the command line <em>(both, in simulation and real robot, see above)</em>:](#task-1-make-your-robot-move-using-the-command-line-both-in-simulation-and-real-robot-see-above)
     * [Task 2: Python programming](#task-2-python-programming)
  * [Summarised Assessment requirements for Minitask Week 2:](#summarised-assessment-requirements-for-minitask-week-2)
  * [Background that may help you](#background-that-may-help-you)


*Today, your team will also be starting with the real robot, in addition to the simulation. To work with the real robot, please follow the following steps. While you are waiting to get your robot, make sure to work in simulation as detailed below.*

## Preparation

*Remember, you are a group, so you may divide up the work and decide who is going to focus on the real robot and who on simulation first! Both attract marks for the mini task outlined below, solving them on the simulated robot first is often easier. So, you may designate a subteam to familiarise themselves with and work on the real robot and read the following in detail and then report back to the whole group, while the other group members already focus on the solution of the tasks in the simulation.*

Recordings of the relevant parts of the lecture are on Blackboard in the Panopto folders.

### Your Real Robot (handling and programming)

1. Get your turtlebot from the demonstrators!
1. Read [[Turtlebots]] and particularly familiarise yourself with the [handling of the robots](Turtlebots#handling-your-turtlebot) (anyone who is going to touch the real robot, please)!
1. In this workshop, we will be connecting to the Turtlebots from our own desktop machines via the wireless network. Your Turtlebots have an IP address assigned which you will be using to talk to them through ROS. So, find out the IP address of your robot after booting it up and try to [connect to it in your browser](Turtlebots#connecting-to-the-robot-from-your-browser).
1. Start the main drivers of the robot as described in [here](Turtlebots#starting-the-hardware-drivers-tmule-control).
1. You have two options to run code and commands on the robot, make sure you read about these [two options](Turtlebots#programming-the-robot). 

### On the simulated robot (gazebo)
* To work in simulation, start the simulator, see last week's tutorial at [[first-turtlebot-tutorial]]. 

## Mini Tasks of week 2:

### Task 1: Make your robot move using the command line *(both, in simulation and real robot, see above)*:
1. Run `rostopic list` and discuss with your team members what you see. Also try `rostopic echo /odom` and push the robot about if you're working on the real robot or make it move in simulation using the keyop from last week. What do you see? (This is more exciting on the real robot, you have already done it in simulation last week)
1. use `rostopic pub` to make the robot move! Try to develop the following command using the `Tab` key for auto-completion (do not directly copy this, as it will not work): 

      ```
      rostopic pub /mobile_base/commands/velocity geometry_msgs/Twist "
      linear:
        x: 0.0
        y: 0.0
        z: 0.0
      angular:
        x: 0.0
        y: 0.0
        z: 0.5" -r 1 
      ```
    (You can stop this command by hitting `[Ctrl]-C` on your keyboard!)
    * In simulation, you already know how to do this
    * On the real robot, you may choose between running it on the robot in a [Jupyter Terminal](Turtlebots#programming-in-jupyter) or via the [VPN setup](Turtlebots#connecting-via-vpn-from-pc). For this task, simply using the [terminal in Jupyter](Turtlebots#using-the-terminal-in-jupyter-to-issue-ros-commands) is by far the easiest.
1. Watch your turtlebot move (try simulation first). Explain (to your team and a demonstrator) what is happening. Try to make it go around in a circle (with about 0.5m radius) smoothly by modifying the above command.
1. *Optional, but very relevant:* run `roslaunch uol_turtlebot_simulator turtlebot-rviz.launch` again (you did last week?!) and in particular inspect the output of the real robot's sensors (for this to work you need to connect from your PC to the [real robot via VPN](Turtlebots#connecting-via-vpn-from-pc), you cannot run rviz in the browser (obviously)! Find out how to display different sensory information of the robots: Pointcloud, "laserscans" (discuss what this actually is, as there is no laser sensor on the robot!), and images. Show the demonstrator how your turtlebot sees the world.


### Task 2: Python programming

1. Read this tutorial on [how to create a publisher in python](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29). Remember that we want to publish a `geometry_msgs/Twist` to `/mobile_base/commands/velocity`! Make sure you look back at the [code that has been developed live in the lecture](https://github.com/LCAS/teaching/blob/13e519fd645970c61e54f5bc3d1ec524bb9cfd9a/cmp3103m-code-fragments/scripts/lecture_02.py) as a good example.
1. To create a workspace and package and start VS Code correctly, please have a look at [[First Turtlebot coding]]
1. Time to code our first Python program using ROS: The goal is (again) to have the turtlebot first go around in a circle of about 0.5m radius, this time from the Python program! 
  * In the simulation, you just run the simulation as before, and then your code in VS Code or from the command line.
  * On the real robot, you may choose between running it on the robot in [Jupyter](Turtlebots#programming-in-jupyter) (the easy way, try this first!) or via the [VPN setup](Turtlebots#connecting-via-vpn-from-pc)
1. **Optional:** When you have accomplished this, the next challenge for you is to make it go in the shape of a square of 1m length each side.

## Summarised Assessment requirements for Minitask Week 2:

__The following needs to be accomplished to get full marks for this workshop. Remember, you can also still show the outcome of week 1 workshops and get full marks. Last chance for getting full marks on last week's task is in this second week!__

* For full marks your group needs to show your accomplishment in both tasks in **simulation** *and* on the **robot**
* You need to show that you can **make your robot move** (in simulation *and* reality), both, via the `rostopic` **command-line tool**, and from your **Python code**. Don't worry too much if it really goes in a circle of the right radius, make sure it moves and you understand what's going on.

## Background that may help you

**What to send to the robot?***

A `Twist` message has two parts that are important:
* `Twist.linear`: this has x,y,z components for which you can specify the speed in m/s. Please don't go beyond 0.6
* `Twist.angular`: this also has x,y,z components and determines how quick the robot should rotate around one of the axes in radians/s. Please don't go beyond PI.
To determine which axis you want to move along and turn around, please have a look at the picture below:

    ![Turtlebot axes](turtlebot_axes.png)

_Red: x, green: y, blue: z_

