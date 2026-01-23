# Building and running the rq_addons container

This procedure requires updater.py v18 and rq_core v24.1.

The rq_addons docker container provides the ability to add user nodes to the Roboquest platform, when those nodes require a mix of ROS and Python modules which are not already part of the base Roboquest application. This procedure uses the MLX90614_node.py as an example. 

## Building the container

This procedure builds the container directly on the Roboquest robot. To start the procedure, connect from your desktop to the robot.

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
```

Verify the Dockerfile.roboquest_addons has the MLX90614 components included and not marked as comments.

Next, retrieve the roboquest_addons repository and build the docker image.

```
cd /root/ros2ws/src
git clone -b main https://github.com/billmania/roboquest_addons.git
cd /root/ros2ws

docker build -t rq_addons -f Dockerfile.roboquest_addons .
```
The docker build step usually runs for about 13 minutes on the Raspberry Pi 4B (microSDs are really slow filesystems).

Find the ROS_DOMAIN_ID in the updater.log file.

```
grep --binary-files=text ROS_DOMAIN_ID /opt/updater/updater.log | tail -1
```

Start the Roboquest application. If the new ROS topic hasn't been configured in the browser UI, by adding a UI widget which uses it, do that now and save the configuration.

```
systemctl start roboquest-updater.service
docker container ls
# verify that both rq_core and rq_ui are running and their uptime continues to increase
```

Edit the file /root/ros2ws/src/roboquest_addons/scripts/dstart.sh

* correct the value assigned to ROS_DOMAIN_ID
* replace "-d" with "-it"

Start the rq_addons container manually

```
/root/ros2ws/src/roboquest_addons/scripts/dstart.sh rq_addons
source /usr/src/venv/bin/activate
source /opt/ros/humble/setup.bash
```

If there is an MLX90614 I2C temperature sensor hardware component connected to your robot, you can use the Roboquest browser UI to verify MLX90614 temperature data is available. See the [rq_core wiki pages](https://github.com/billmania/roboquest_core/wiki/rq_core-wiki) for details on connecting the sensor.

```
cd /usr/src/roboquest_addons/roboquest_addons
chmod +x MLX90614_node.py
./MLX90614_node.py
```



Terminate the MLX90614_node and the rq_addons container

```
Ctl-C
deactivate
Ctl-D
```