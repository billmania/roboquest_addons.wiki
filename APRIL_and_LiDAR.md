# Demonstration with APRIL tag and LiDAR functionality
## Software requirements
  * registry.q4excellence.com:5678/rq_core_25.1rc3
  * registry.q4excellence.com:5678/rq_addons_4rc2
## Start rq_core
  * ssh to the robot as the user roboquest
  * become the super user
```
sudo -i
```
  * create /opt/persist/tags/waypoints.txt
  * sudo systemctl stop roboquest-updater.service
  * get ROS_DOMAIN_ID
```
grep --text ROS_DOMAIN_ID /opt/updater/updater.log | tail -1
```
  * start rq_core_25.1rc3
    * replace ## below with the ROS_DOMAIN_ID
```
export PERSIST_DIR="/usr/src/ros2ws/install/roboquest_core/share/roboquest_core/persist"

docker run -d --rm \
        --privileged \
        --network host \
        --ipc host \
        --env "ROS_DOMAIN_ID=44" \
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

## start rq_addons
```
export RPLIDAR_DEVICE="/dev/ttyUSB0"
export PERSIST_DIR="/usr/src/ros2ws/install/roboquest_addons/share/roboquest_addons/persist"

docker run -it --rm \
        --privileged \
        --network host \
        --ipc host \
        --env "ROS_DOMAIN_ID=72" \
        --device /dev/i2c-6:/dev/i2c-6 \
        --device ${RPLIDAR_DEVICE}:/dev/ttyUSB0 \
        -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
        -v /dev/shm:/dev/shm \
        -v /var/run/dbus:/var/run/dbus \
        -v /run/udev:/run/udev \
        -v /opt/persist:${PERSIST_DIR} \
        -v ros_logs:/root/.ros/log \
        --name rq_addons_4rc2 \
        "registry.q4excellence.com:5678/rq_addons_4rc2"
```
  * you're now in the rq_addons docker container
  * adjust parameters in src/roboquest_addons/scripts/autonomy_demo.sh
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
  

