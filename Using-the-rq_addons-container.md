# Building and adding the rq_addons container

This procedure requires updater.py v18 and rq_core v24.1.

The rq_addons docker container provides the ability to add user nodes to the Roboquest platform, when those nodes require a mix of ROS and Python modules which are not already part of the base Roboquest application.

## Building the container

This procedure assumes the container is built directly on the Roboquest robot. To start the procedure, connect from your desktop to the robot.

```
ssh roboquest@<IP address>
sudo -i
```

and then execute these steps in order

```
systemctl stop roboquest-updater.service
docker system prune -f

cd /root
mkdir -p /root/ros2ws/src ; cd /root/ros2ws
wget https://raw.githubusercontent.com/billmania/roboquest/refs/heads/main/ros2ws/Dockerfile.roboquest_addons -O Dockerfile.roboquest_addons
cd /root/ros2ws/src
git clone -b main https://github.com/billmania/roboquest_addons.git
cd /root/ros2ws

docker build -t rq_addons -f Dockerfile.roboquest_addons .
```