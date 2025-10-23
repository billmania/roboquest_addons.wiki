# Connect a camera
The camera must be a CSI-connected ArduCam 5MP. Disconnect all other cameras
# Stop roboquest-updater.service
```
# ssh to the robot
sudo systemctl stop roboquest-updater.service
```
# Calibrate the camera
This step requires a calibration pattern and some additional software. It can be skipped and that will reduce the accuracy of the range and bearing calculations.
## Print the calibration chess board
## Manually start rq_camera_calibrate
# Find camera device name
This step verifies a CSI camera is connected. It also provides information which will be useful when troubleshooting.
```
sudo libcamera-hello --list-cameras | grep '^0 : ov5647 ' | \
   sed \
        -e 's/^0 : ov5647 /ov5647 /' \
        -e 's/\[.*\]//' \
        -e 's/[()]//g' \
        -e 's/  / /g' \
        -e 's/[/@ ]/_/g' \
        -e 's/$/_1280x1024/'
```
# Print the APRIL tag(s)
Tags must be from the 36h11 family. At least tags 583, 584, 585, and 586 must be printed. Print the first two so they are 10.2 cm on a side. Print the second two so they are 15.2 cm on a side.
The tags can be retrieved from [APRIL tags](https://github.com/AprilRobotics/apriltag-imgs)
# Define a path
The path to follow is defined by a sequential list of tag IDs.
1. ssh to the robot
2. sudo -i
3. mkdir /opt/persist/tags
4. cd tags
5. touch waypoints.txt
6. add the ordered list of waypoints to the file, one per line like:
```
six
five
three
six
```
# retrieve the docker images
1. ssh to the robot
2. docker pull registry.q4excellence.com:5678/rq_autonomy_demo_4rc1
3. docker pull registry.q4excellence.com:5678/rq_core_25.1rc2
4. retrieve the ROS_DOMAIN_ID from the updater log and set the environment variable
```
grep ROS_DOMAIN_ID /opt/updater/updater.log | tail -1
export ROS_DOMAIN_ID=XX # <== replace XX with your ID
```
5. start the containers
```
PERSIST_DIR="/usr/src/ros2ws/install/roboquest_core/share/roboquest_core/persist"

docker run -d --rm \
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
        --name rq_core_25.1rc2 \
        "registry.q4excellence.com:5678/rq_core_25.1rc2"

docker run -it --rm --privileged --network host --ipc host --env "ROS_DOMAIN_ID=${ROS_DOMAIN_ID}" -v /opt/persist/tags:/opt/persist/tags --name rq_autonomy_demo rq_autonomy_demo_4rc1
```