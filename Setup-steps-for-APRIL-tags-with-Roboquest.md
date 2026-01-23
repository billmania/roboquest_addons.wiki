# Connect a camera
The camera must be a CSI-connected ArduCam 5MP. Disconnect all other cameras.
```
# ssh to the robot as the roboquest user

sudo -i

# to list USB cameras (and make sure there aren't any connected)
lsusb -v 2>/dev/null | grep 'bFunctionClass.*Video'

# to confirm a CSI camera is present
ls -dl /proc/device-tree/soc/i2c0mux/*/ov5647*
v4l2-ctl --all -d /dev/video0 | grep -B 2 csi
# output should include "unicam"
```

If the ov5647 device tree overlay file isn't loaded, check /boot/config.txt:
```
camera_auto_detect=1
```

# Stop roboquest-updater.service
These steps are required each time after the robot is restarted. The Roboquest browser UI will be unavailable until the robot is restarted. 
```
# ssh to the robot
sudo systemctl stop roboquest-updater.service
```
# Calibrate the camera
See the separate [calibration page](https://github.com/billmania/roboquest_addons/wiki/Calibrate-CSI-camera-for-APRIL-tags).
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

# There's a possible issue here with resolution because probing the ov5647 ArduCam
# does not show it capable of 1280x1024. However, configuring it as YUYV 1280x1024
# doesn't report any error.
```

The output must look like:
**ov5647__base_soc_i2c0mux_i2c_1_ov5647_36_1280x1024**
# Print the APRIL tag(s)
Tags must be from the 36h11 family. Tags 583, 584, 585, and 586 are supported by this demonstration version of the software. The tags can be retrieved from [Roboquest APRIL tags](https://github.com/billmania/roboquest_addons/tree/11-calculate-the-accurate-range-and-bearing-of-a-detected-april-tag-and-turn-the-robot/tags). Use a laser printer and print each image at 100%. The first two must be 10.2 cm on a side and the second two must be 15.2 cm on a side.

# Define a path for the robot

**Place the robot on blocks, so the tracks can spin freely without moving the robot.**

The path to follow is defined by a sequential list of tag IDs.
1. ssh to the robot
2. sudo -i
3. mkdir /opt/persist/tags
4. cd /opt/persist/tags
5. touch waypoints.txt
6. add the ordered list of waypoints to the file, one per line like the following (where tag 586 is "six" and so on):
```
six
five
three
six
```
# retrieve the docker images
1. ssh to the robot
2. docker pull registry.q4excellence.com:5678/rq_autonomy_demo_4rc1
3. docker pull registry.q4excellence.com:5678/rq_core_25.1rc3
4. retrieve the ROS_DOMAIN_ID from the updater log and set the environment variable
```
grep --text ROS_DOMAIN_ID /opt/updater/updater.log | tail -1 | sed -e 's/^.* ROS_DOMAIN_ID=/export ROS_DOMAIN_ID=/'
```
5. execute the output of the previous step
6. start the containers
```
export PERSIST_DIR="/usr/src/ros2ws/install/roboquest_core/share/roboquest_core/persist"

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
        --name rq_core_25.1rc3 \
        "registry.q4excellence.com:5678/rq_core_25.1rc3"

docker container ls
# one container, named **rq_core_25.1rc3** should be running

docker run -it --rm --privileged \
    --network host \
    --ipc host \
    --env "ROS_DOMAIN_ID=${ROS_DOMAIN_ID}" \
    -v /opt/persist/tags:/opt/persist/tags \
    --name rq_autonomy_demo \
    registry.q4excellence.com:5678/rq_autonomy_demo_4rc1
```
6. check the log output in the terminal
It should look something like the following:
```
[navigator.py-2] [INFO] [1761249114.454030334] [navigator]: Setting motors ON
[navigator.py-2] [INFO] [1761249114.457003744] [navigator]: Navigator started
[component_container-1] [INFO] [1761249114.653320985] [apriltag_container]: Found class: rclcpp_components::NodeFactoryTemplate<AprilTagNode>
[component_container-1] [INFO] [1761249114.653461317] [apriltag_container]: Instantiate class: rclcpp_components::NodeFactoryTemplate<AprilTagNode>
[navigator.py-2] [DEBUG] [1761249114.704754652] [navigator]: set_motors service call succeeded
[INFO] [launch_ros.actions.load_composable_nodes]: Loaded node '/apriltag' in container '/apriltag_container'
[navigator.py-2] [DEBUG] [1761249114.998310311] [navigator]: Starting rotation to find a tag
[navigator.py-2] [WARN] [1761249128.078144435] [navigator]: Maximum rotation time reached. Failed to find tag six
[navigator.py-2] [DEBUG] [1761249128.080944348] [navigator]: Looking for five
[navigator.py-2] [DEBUG] [1761249128.153431624] [navigator]: Starting rotation to find a tag
[navigator.py-2] [DEBUG] [1761249134.796030649] [navigator]: Stopping rotation
[navigator.py-2] [DEBUG] [1761249134.802060968] [navigator]: Received tf at 1761249134 five x:-0.028, z:0.784
[navigator.py-2] [DEBUG] [1761249135.861386664] [navigator]: Received tf at 1761249135 five x:0.002, z:0.981
[navigator.py-2] [DEBUG] [1761249136.886236071] [navigator]: Received tf at 1761249136 five x:0.006, z:0.990
[navigator.py-2] [DEBUG] [1761249137.167085283] [navigator]: Starting rotation to find a tag
[navigator.py-2] [WARN] [1761249150.248825719] [navigator]: Maximum rotation time reached. Failed to find tag five
[navigator.py-2] [DEBUG] [1761249150.252298865] [navigator]: Looking for three
[navigator.py-2] [DEBUG] [1761249150.332875419] [navigator]: Starting rotation to find a tag
[navigator.py-2] [WARN] [1761249163.352457764] [navigator]: Maximum rotation time reached. Failed to find tag three
[navigator.py-2] [WARN] [1761249163.355606838] [navigator]: No more tags to find
[navigator.py-2] [WARN] [1761249163.358648748] [navigator]: Preparing to shutdown
[navigator.py-2] [INFO] [1761249163.361328328] [navigator]: Executing cleanup_cb
[navigator.py-2] [INFO] [1761249163.364102278] [navigator]: Setting motors OFF
```