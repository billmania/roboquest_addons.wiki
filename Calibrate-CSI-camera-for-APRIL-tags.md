# Camera calibration
This step requires a calibration pattern and some additional software. The rq_core image contains a default calibration file for the CSI Arducam camera but, since each camera is slightly different, the default calibration will result in reduced accuracy for range calculations.
## Setup GUI access
This procedure uses a ROS GUI application. Therefore, you'll need an X server to display the calibration application. The simplest method is to use the [Roboquest Troubleshooting Terminal](https://github.com/billmania/roboquest_core/wiki/Terminal-for-troubleshooting) for executing the calibration application. This document assumes you're using the Troubleshooting Terminal.

## Print the calibration chess board
This checkerboard configuration can be printed by a laser printer (not an inkjet) on an 11x17 sheet of white paper. Glue the printed sheet onto a flat piece of posterboard.
  * Use [https://calib.io/pages/camera-calibration-pattern-generator](calib.io) to generate a calibration checkerboard
    * Checkerboard type
    * 340mm wide
    * 283mm high
    * 8 rows and 10 columns
    * 33 mm checker width

## Setup to stream camera frames on the robot

1. ssh to the robot
2. stop the Roboquest application
```
sudo systemctl stop roboquest-updater.service
```
3. Confirm the presence of the camera
```
sudo libcamera-hello --list-cameras # camera 0 must be an ov5647
```
4. get the name of the camera
    1. save the output of this command and use it as <CAMERA_NAME> below
```
sudo libcamera-hello --list-cameras | grep '^0 : ov5647 ' | \
   sed \
        -e 's/^0 : ov5647 /ov5647 /' \
        -e 's/\[.*\]//' \
        -e 's/[()]//g' \
        -e 's/  / /g' \
        -e 's/[/@ ]/_/g' \
        -e 's/$/_1280x1024/'

# There's probably an issue with the resolution 1280x1024, because that's not supported
# on the ArduCam v2 CSI camera. The closest is 1296x972 at 43 FPS
```
5. start the rq_core container
```
export $(grep --text ROS_DOMAIN_ID /opt/updater/updater.log | tail -1 | sed -e 's/^.* ROS_DOMAIN_ID=/export ROS_DOMAIN_ID=/')
export PERSIST_DIR="/usr/src/ros2ws/install/roboquest_core/share/roboquest_core/persist"

docker run \
    -d \
    --rm \
    --privileged \
    --network host \
    --ipc host \
    --env "ROS_DOMAIN_ID=${ROS_DOMAIN_ID}" \
    --device /dev/gpiomem:/dev/gpiomem \
    --device /dev/i2c-1:/dev/i2c-1 \
    --device /dev/i2c-6:/dev/i2c-6 \
    --device /dev/ttyS0:/dev/ttyS0 \
    -v /dev/shm:/dev/shm \
    -v /var/run/dbus:/var/run/dbus \
    -v /run/udev:/run/udev \
    -v /opt/persist:${PERSIST_DIR} \
    -v ros_logs:/root/.ros/log \
    --name rq_core_25.1rc3 \
    "registry.q4excellence.com:5678/rq_core_25.1rc3"
```

## On the RQ Terminal

1. update the software packages (just the first time)
```
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
sudo apt update
sudo apt upgrade -y
```
2. install required packages (just the first time)
```
sudo apt install -y \
    ros-humble-camera-calibration
```
3. set environment variables
```
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=<YOUR ROBOT>
```
4. confirm frames are available
```
ros2 run rqt_image_view rqt_image_view
Ctl-C
```
5. Run the calibration tool
    1. The --size argument below gives the rows and columns on the checkerboard. Both values start counting from the upper left corner of the checkerboard, from the starting black square to the last black square. The --square argument is the length of the side of each square, in meters.
```
ros2 \
    run camera_calibration cameracalibrator \
    --no-service-check \
    -c <CAMERA_NAME> \
    -p chessboard \
    --size <ROWS>x<COLUMNS> \
    --square <SIZE_IN_M> \
    --ros-args \
        --remap image:=/rq_camera_node0/image_raw
```
With the checkerboard in view of the camera, you'll see output in the terminal similar to:
```
[WARN] [1763751136.671213420] [cameracalibrator]: No publishers available for topic /left. Using system default QoS for subscriber.
[WARN] [1763751136.673486460] [cameracalibrator]: No publishers available for topic /right. Using system default QoS for subscriber.
*** Added sample 1, p_x = 0.656, p_y = 0.398, p_size = 0.199, skew = 0.078
```
and the calibration window will show colored lines overlaid on the image.
6. move the checkerboard around
Move it around the camera's Field of View, slowly and through the corners and the center, until the CALIBRATE button is enabled. Click the button, and then the SAVE

7. move the calibration file to the robot
    1. Clicking SAVE created the file /tmp/calibrationdata.tar.gz on the RQ Terminal.

```
mv /tmp/calibrationdata.tar.gz ~/Downloads
cd ~/Downloads
tar xzvf calibrationdata.tar.gz ost.yaml
scp ost.yaml roboquest@<ROBOT IP>:~/
```
    2. ssh to the robot
```
sudo mv ost.yaml /opt/persist/calibration/<CAMERA_NAME>.yaml
```