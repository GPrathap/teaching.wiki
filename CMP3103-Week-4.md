

Besides the following task, make sure you have caught up with all the previous tasks. 

**IMPORTANT:** You are expected to bring your source code from the previous workshop(s) to every workshop again. Also you are expected to take your own notes, e.g. about the commands you use, how things worked, etc, and have them available for every session. The workshops are successively building on top of each other. You need the knowledge from the previous workshops to engage in this one. It is strongly advised to store all your coding after every session. Best recommendation for this to use a source code repository, free to use from various providers, such as http://github.com or https://bitbucket.org/, for instance.

# Task for this week:

In the lecture the ["forward kinematics"](https://github.com/LCAS/teaching/blob/a6bef8f36f6eec70ebd99701671736b4bf5a542b/cmp3103m-code-fragments/kinematics_diffdrive.py#L7-L12) and the ["inverse kinematics"](https://github.com/LCAS/teaching/blob/a6bef8f36f6eec70ebd99701671736b4bf5a542b/cmp3103m-code-fragments/kinematics_diffdrive.py#L16-L21) for a robot with a differential drive (like the turtlebot) have been introduced. You already know that your turtlebot accepts a `geometry_msgs/Twist` message on the topic `/mobile_base/commands/velocity` to receive motion commands. This `Twist` message defines the linear velocity and the angular velocity, which the turtlebot driver converts into angular velocities ω using the "inverse kinematics".

However, assume you want to command your robot using wheel angular velocity yourself, so, you want to define the angular velocities ω for each wheel. Then, you need to use the forward kinematics to find the values for a suitable `Twist` message from given _ω_ values. Your task is to extend the [fragments from the lecture](https://github.com/LCAS/teaching/blob/lcas_melodic/cmp3103m-code-fragments/kinematics_diffdrive.py) to 

1. subscribe to a new topic called `/wheel_vel_left` of type `std_msgs/Float32` (allows to send single float values)
1. Take the input from the topic above and use it as the angular velocity (in `rad/s`) of the left wheel of your robot to then compute a `geometry_msgs/Twist` message to be published on `/cmd_vel`. Assume that the velocity of the right wheel should be is _ω=0.0_.
1. adjust the [`robot_radius`](https://github.com/LCAS/teaching/blob/a6bef8f36f6eec70ebd99701671736b4bf5a542b/cmp3103m-code-fragments/kinematics_diffdrive.py#L3) and [`wheel_radius`](https://github.com/LCAS/teaching/blob/a6bef8f36f6eec70ebd99701671736b4bf5a542b/cmp3103m-code-fragments/kinematics_diffdrive.py#L2) in our code to the correct values.
1. Which behaviour of your robot do you expect when you run `rostopic pub /wheel_vel_left std_msgs/Float32 "data: 1.0" -r 10` while your implemented node is running? Does your robot behave as expected?

**Make sure to show your work to a demonstrator! To be ticked off this week, you need to show**

1. **Python code working to send velocities on the `/wheel_left_vel` and have the robot only moving its left wheel using the forward kinematics model in reality and simulation**


## Optional TASK working towards assignment

Following on from last week's colour segmentation and the [example given in the lecture](https://github.com/LCAS/teaching/blob/a6bef8f36f6eec70ebd99701671736b4bf5a542b/cmp3103m-code-fragments/scripts/color_centres.py#L3-L58), now implement a simple _proportional_ controller:
1. As usual: `roslaunch uol_turtlebot_simulator simple.launch`. 
1. Write a little bit of Python code to drive towards *one* of the coloured squares (red or green). You may, in addition to your own solution from last week, take the line [follower robot implementation](https://github.com/marc-hanheide/ros_book_sample_code/blob/master/chapter12/src/follower_p.py) of a proportional line-following controller and the [example given in the lecture](https://github.com/LCAS/teaching/blob/a6bef8f36f6eec70ebd99701671736b4bf5a542b/cmp3103m-code-fragments/scripts/color_centres.py#L3-L58) as a guide here.
1. All you need to do is to control the robot's linear and angular velocity according to the position of the detected box. So, your robot's task is to chase after one specific colour. 
1. You are allowed to drive onto it, but you may already think about how to stop about 1m away from the square and not drive onto it if it is red...
1. You only have to get this to work in simulation, but you *may* also implement colour chasing behaviour on the real robot!


## Remarks
* This is the last of the mini tasks, so make sure you complete this in your group and you really fully understand what the code you produced as a group does. From now on, you will be working towards your individual assignment. Make sure you read the assessment brief again and ask anything unclear as soon as possible.
* You can still show your achievements for week B3 this week to get full marks (including on the real robot!). Likewise, you can show this week's work also next week to still get full marks. You have missed the opportunity to get full marks for the tasks of weeks B1 and B2 now, but you can still get 50% if you show it now.
* Make sure to work as a group, possibly having different members initially working on different sub-tasks and then bringing them back together!
