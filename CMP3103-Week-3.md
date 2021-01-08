**Make sure you keep all your code you develop in the workshops and also note down any commands you used (create a `README.md` file for your notes). Maybe, a good idea is to actually keep all this in your own https://github.com repository (even share within your group). You will need this again as you go along in this module.**

In the lecture, you have been introduced to ways to conduct image processing in Python using [OpenCV](http://www.opencv.org/). In this workshop, you shall learn how to 

1. retrieve images from ROS topics (both simulator and optionally from the real robot, read [[Turtlebots]] again to recall how to do this)
1. convert images into the OpenCV format
1. perform image processing operations on the image
1. (optionally) command the robot based on your image processing output

To get you off the ground quickly, all the source code shown in the lecture is available [online](https://github.com/LCAS/teaching/tree/lcas_melodic/cmp3103m-code-fragments/scripts). In particular, have a look at

* [`opencv_intro.py`](https://github.com/LCAS/teaching/blob/lcas_melodic/cmp3103m-code-fragments/scripts/opencv_intro.py) which shows you how to load an image in OpenCV without ROS and address it. Also look at the official [OpenCV Python tutorials](https://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_tutorials.html) to gain a better understanding
* [`opencv_bridge.py`](https://github.com/LCAS/teaching/blob/lcas_melodic/cmp3103m-code-fragments/scripts/opencv_bridge.py) showing you how to use [CvBridge](http://wiki.ros.org/cv_bridge/Tutorials/ConvertingBetweenROSImagesAndOpenCVImagesPython) to read image from a topic. 
* [`color_contours.py`](https://github.com/LCAS/teaching/blob/lcas_melodic/cmp3103m-code-fragments/scripts/color_contours.py) to get an idea about colour slicing as introduced in the lecture. Also read about [Changing Colour Spaces](https://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_imgproc/py_colorspaces/py_colorspaces.html#converting-colorspaces).

#### Tasks

*Make sure you call in a demonstrator to show your achievements to gain those marks* 

1. Develop Python code with the following abilities:
    1. Take the example code fragment [`opencv_bridge.py`](https://github.com/LCAS/teaching/blob/lcas_melodic/cmp3103m-code-fragments/scripts/opencv_bridge.py) from the lecture and modify it so you can read from the camera of your (simulated and real) turtlebots.
    1. read images from your (real and simulated) robot, display them using OpenCV methods, and try out colour slicing as presented in the lecture to segment a coloured object of your choice, both, in simulation or in reality. When trying this in simulation, put some nice coloured objects in front of the robot. Find suitable parameters to robustly segment that blob. You may take [`color_contours.py`](https://github.com/LCAS/teaching/blob/lcas_melodic/cmp3103m-code-fragments/scripts/color_contours.py) as a starting point for your implementation.
    1. Use the output from above to then publish `std_msgs/String` messages on a `Publisher` that contains information about the outcome of the operation (e.g. print the mean value of the pixel intensities of the resulting image). (Hint: You'll need to create a Publisher with type `std_msgs/String` for this: `p=rospy.Publisher('/result_topic', String)` and then publish to it.

    **Make sure to show your working code to demonstrators, having it working both in simulation and on the robot. Be prepared to discuss the differences you observe in simulation and reality. Running this on the robot this time requires you to use the [VPN setup](Turtlebots#connecting-via-vpn-from-pc). You cannot use Jupyter easily to display images in OpenCV.** 
    
    **To summarise the minimal requirements for this week to get your mini task marks:**
 
    1. Develop Python code that subscribes to the image stream from the robot (real and simulated)
    2. Publish the output of some image processing as a `std_msgs/String` on a topic named `/result_topic` 
    3. Demonstrate on robot and in simulation
    

1. (Optional) Research about Hough Transform and see how it can be used to detect lines with [OpenCV for Python](http://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_imgproc/py_houghlines/py_houghlines.html). Understand the concepts of Hough transform from your research and then also look at the circle detection code in [`hough_circle.py`](https://github.com/LCAS/teaching/blob/lcas_melodic/cmp3103m-code-fragments/scripts/hough_circle.py). Make it work with actual image data received via a topic from your (simulated/real) robot.
1. (Optional) Try out the "followbot" presented in the lecture. Take the code from https://github.com/marc-hanheide/ros_book_sample_code/tree/master/chapter12 described in chapter 12 of the "Programming Robots with ROS" book, available also on blackboard. *Note:* Make sure you allow the simulation to find the additional resources by first running ``export GAZEBO_RESOURCE_PATH=$GAZEBO_RESOURCE_PATH:`pwd` `` (when in the directory of chapter 12) in the terminal you then run `roslaunch chapter12  course.launch` in afterwards. 

Also, browse through this collection of useful resources beyond what has been presented in the lecture in B3: [[OpenCV and ROS]]
