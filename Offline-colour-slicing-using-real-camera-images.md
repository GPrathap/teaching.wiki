In order to try you colour slicing algorithm without the robot, we created a recording of the camera of the robot. You can download the file by following the steps below.

This download is 2.4GB so it might take while.

## Downloading

Run this in a terminal:

```
wget https://lcas.lincoln.ac.uk/owncloud/index.php/s/EBP1CdidnkEd9xD/download -O ~/green_box.bag
```

## After download

This only has to be done once:

* Decompress the rosbag, this will take an additional 4.8GB:

```
rosbag decompress ~/green_box.bag
```

## Playing the rosbag

* Start a roscore: `roscore`
* Start the rosbag: `rosbag play -l ~/green_box.bag`
* Start spyder
* Start your programme

## Topics provided:

```
/camera/depth_registered/image_raw   3356 msgs    : sensor_msgs/Image     
/camera/rgb/camera_info              3370 msgs    : sensor_msgs/CameraInfo
/camera/rgb/image_color              3370 msgs    : sensor_msgs/Image     
/odom                                5618 msgs    : nav_msgs/Odometry     
/scan                                3356 msgs    : sensor_msgs/LaserScan 
```
