# Building and adding the rq_addons container

The rq_addons docker container provides the ability to add user nodes to the Roboquest platform, when those nodes require a mix of ROS and Python modules which are not already part of the base Roboquest application.

## Building the container

```
cd /root
mkdir -p /root/ros2ws/src ; cd /root/ros2ws
wget https://raw.githubusercontent.com/billmania/roboquest/refs/heads/main/ros2ws/Dockerfile.roboquest_addons -O Dockerfile.roboquest_addons
cd /root/ros2ws/src
git clone -b main https://github.com/billmania/roboquest_addons.git
cd /root/ros2ws
docker system prune -f
docker build -t rq_addons -f Dockerfile.roboquest_addons .
```