# Demonstration with APRIL tag and LiDAR functionality

This is a detailed description of each of the individual pieces of the demonstration. Following this procedure will give you a reasonable understanding of everything required and how the demonstration might be customized.

For a single command to run the demonstration, see [One command demo](https://github.com/billmania/roboquest_addons/wiki/One_command_APRIL_tag_demo)

## Software requirements
  * the rpi-image-gen rq-lidar-april image
  * rq_core_25.1rc3
  * rq_addons_4rc2
## Build and start rq_core
  * ssh to the robot as the user roboquest
  * create /opt/persist/tags/waypoints.txt
  * choose a unique two digit ROS_DOMAIN_ID
  * build rq_core_25.1rc3
```
sudo -i

cd /opt/projects/roboquest/ros2ws
wget https://github.com/billmania/roboquest/raw/refs/heads/main/ros2ws/Dockerfile.roboquest_core
cd /opt/projects/roboquest/ros2ws/src
git clone --branch 116-add-configuration-for-csi-arducam https://github.com/billmania/roboquest_core.git
git clone https://github.com/billmania/rq_msgs.git
cd /opt/projects/roboquest/ros2ws
docker build -t rq_core_25.1rc3 -f Dockerfile.roboquest_core .
```
  * start rq_core_25.1rc3
    * replace ## below with the ROS_DOMAIN_ID
```
export PERSIST_DIR="/usr/src/ros2ws/install/roboquest_core/share/roboquest_core/persist"

docker run -d --rm \
        --privileged \
        --network host \
        --ipc host \
        --env "ROS_DOMAIN_ID=99" \
        --device /dev/gpiomem:/dev/gpiomem \
        --device /dev/i2c-1:/dev/i2c-1 \
        --device /dev/i2c-6:/dev/i2c-6 \
        --device /dev/ttyAMA3:/dev/ttyAMA1 \
        -v /dev/shm:/dev/shm \
        -v /var/run/dbus:/var/run/dbus \
        -v /run/udev:/run/udev \
        -v /opt/persist:${PERSIST_DIR} \
        -v ros_logs:/root/.ros/log \
        --name rq_core_25.1rc3 \
        "rq_core_25.1rc3"
```
  * verify camera and waypoints
```
docker exec -it rq_core_25.1rc3 /bin/bash
source /opt/ros/humble/setup.bash
source install/setup.bash

ros2 topic list
ros2 topic hz /rq_camera_node0/image_raw

cat /usr/src/ros2ws/install/roboquest_core/share/roboquest_core/persist/tags/waypoints.txt
exit
```
## show camera frames

For this procedure to work, network connectivity must exist between the RQ Terminal and the robot. If these commands don't work, verify connectivity using the [Multiple host communication](https://github.com/billmania/roboquest_core/wiki/Multiple-host-communication) troubleshooting procedure.

  * as the roboquest user on the RQ-Terminal
```
source /opt/ros/humble/setup.bash ; ROS_DOMAIN_ID=72 ros2 run rqt_image_view rqt_image_view --ros-args --remap _image_transport:=compressed
```
  * and remotely
```
ssh -p 2468 -X roboquest@<RQ-Term IP> "source /opt/ros/humble/setup.bash ; ROS_DOMAIN_ID=72 ros2 run rqt_image_view rqt_image_view"
```

## Build and start rq_addons
### build rq_addons
```
sudo -i

cd /opt/projects/roboquest/ros2ws
wget https://github.com/billmania/roboquest/raw/refs/heads/main/ros2ws/Dockerfile.roboquest_addons
cd /opt/projects/roboquest/ros2ws/src
git clone https://github.com/billmania/roboquest_addons.git

cd /opt/projects/roboquest/ros2ws
docker build -t rq_addons_4rc2 -f Dockerfile.roboquest_addons .
```
### start rq_addons
```
export RPLIDAR_DEVICE="/dev/ttyUSB0"
export PERSIST_DIR="/usr/src/ros2ws/install/roboquest_addons/share/roboquest_addons/persist"

docker run -it --rm \
        --privileged \
        --network host \
        --ipc host \
        --env "ROS_DOMAIN_ID=99" \
        --device /dev/i2c-6:/dev/i2c-6 \
        --device ${RPLIDAR_DEVICE}:/dev/ttyUSB0 \
        -v /dev/shm:/dev/shm \
        -v /var/run/dbus:/var/run/dbus \
        -v /run/udev:/run/udev \
        -v /opt/persist:${PERSIST_DIR} \
        -v ros_logs:/root/.ros/log \
        --name rq_addons_4rc2 \
        "rq_addons_4rc2"
```
  * you're now in the rq_addons docker container

```
# default values
turn_speed = 0.6  # radians per second
move_speed = 0.2  # meters per second
move_period = 0.1  # 1/move_period = Hertz for commanding motion
max_search_time = 12.0  # max seconds to search for current tag
max_tag_distance_m = 5.0  # ignore tags reported more than this far away
max_tag_bearing_rad = 0.7854  # ignore tags more than this many radians off dead ahead
max_tag_lost_s = 0.5  # after a tag was found, if tag isn't seen for this many seconds, search again
obstacle_close_enough = 0.2  # robot no closer to anything than this many meters
ignore_ranges = 1  # sorted LiDAR points to ignore
mean_ranges = 3  # then average this many sorted LiDAR points
tag_trans_trim = 0.0  # add this many meters to range of tag
tag_trans_factor = 1.0  # multiply range of tag by this constant
tag_close_enough = 0.5  # at this distance to tag, it has been "touched"
avoidance_cycles = 15  # travel this many cycle forward to get away from obstacle
ahead_angle_deg = 10  # ahead obstacles are within this many degrees of dead ahead
side_angle_deg = 30  # side obstacles are up to this many degrees off of ahead
```
To modify the default parameter values, copy the file config/default_nav_params.yaml to the robot's /opt/persist/nav_params.yaml and then edit the content of /opt/persist/nav_params.yaml.

  * verify the camera
```
source /opt/ros/humble/setup.bash
source install/setup.bash

ros2 topic hz /rq_camera_node0/image_raw
```
  * verify waypoints
```
cat /usr/src/ros2ws/install/roboquest_addons/share/roboquest_addons/persist/tags/waypoints.txt
```
  * run the demo
```
src/roboquest_addons/scripts/autonomy_demo.sh
Ctl-C
exit
```
  

