# Camera calibration
This step requires a calibration pattern and some additional software. The rq_core image contains a default calibration file for the CSI Arducam camera, but it will result in reduced accuracy for range calculations.
## Setup GUI access
This procedure uses a ROS GUI application. That means you'll need an X server to display the calibration application. The most straightforward method is to use the Roboquest Troubleshooting Terminal for executing the calibration application. This document describes that method.
## Print the calibration chess board
## Start rq_camera_calibrate procedure
1. ssh to the robot
1. set the environment variables
```
export $(grep --text ROS_DOMAIN_ID /opt/updater/updater.log | tail -1 | sed -e 's/^.* ROS_DOMAIN_ID=/export ROS_DOMAIN_ID=/')
export PERSIST_DIR="/usr/src/ros2ws/install/roboquest_core/share/roboquest_core/persist"   
```
1. setup the rq containers
```
sudo systemctl stop roboquest-updater.service

docker run \
    -it \
    --rm \
    --privileged \
    --env "ROS_DOMAIN_ID=${ROS_DOMAIN_ID}" \
    -v /dev/shm:/dev/shm \
    -v /var/run/dbus:/var/run/dbus \
    -v /opt/persist:${PERSIST_DIR} \
    --name rq_camera_calibration \
    rq_camera_calibration

source /opt/ros/humble/setup.bash
```
## Confirm the presence of the camera
1. sudo libcamera-hello --list-cameras
    1. camera 0 must be an ov5647
1. create the name of the camera
    1. save the output of this command and use it as CAMERA_NAME below
```
libcamera-hello --list-cameras | grep '^0 : ov5647 ' | \
   sed \
        -e 's/^0 : ov5647 /ov5647 /' \
        -e 's/\[.*\]//' \
        -e 's/[()]//g' \
        -e 's/  / /g' \
        -e 's/[/@ ]/_/g' \
        -e 's/$/_1280x1024/'
```
1. confirm the camera is functional by capturing a frame
```
v4l2-ctl \
  --device 0 \
  --set-fmt-video=width=1280,height=1014,pixelformat=MJPG \
  --stream-mmap \
  --stream-to=/tmp/image.jpg \
  --stream-count=1
```
1. stream frames from the camera
```
ros2 \
    run v4l2_camera v4l2_camera_node \
    --ros-args \
        -p image_size:="[1280, 1024]" \
        -p camera_frame_id:=camera_link_optical \
        -p video_device:=/dev/video0
```
1. confirm frames are available
```
ros2 run rqt_image_view rqt_image_view
```
## Run the calibration tool
1. cameracalibrator
    1. The --size argument below gives the rows and columns on the checkerboard. Both values start counting from the upper left corner of the checkerboard, from the starting black square to the last black square. The --square argument is the length of the side of each square, in meters.
```
ros2 \
    run camera_calibration cameracalibrator \
    --no-service-check \
    -c ov5647 \
    -p chessboard \
    --size 7x9 \
    --square 0.033 \
    --ros-args \
        --remap image:=/rq_camera_node0/image_raw
```