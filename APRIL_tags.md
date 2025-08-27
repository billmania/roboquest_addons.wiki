# Using APRIL tags with Roboquest

## Selecting and calibrating a camera

The camera is controlled from the rq_core package. To verify a functional camera is present, some troubleshooting steps are:
1. sudo libcamera-hello --list-cameras # to find CSI cameras
    the ArduCam should appear as an "ov5647" camera
2. sudo lsusb # to find USB cameras
3. ros2 topic hz /rq_camera_node0/camera_info # to confirm the camera is working


### Supported cameras

### Calibration procedure

## Finding and configuring the connected camera

### Defining a persistent camera name

### Configuring it for use

## 
## Defining APRIL tags

### Creating APRIL tags

### Configuration

## Using APRIL tags for navigation

## Using APRIL tags for identification