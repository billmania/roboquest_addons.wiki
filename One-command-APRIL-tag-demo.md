# Simple demonstration of APRIL tags

For a more comprehensive demonstration and explanation, see the [APRIL tags and LiDAR demonstration](https://github.com/billmania/roboquest_addons/wiki/APRIL_and_LiDAR)

On a new robot, the demonstration script must be installed. This step is only required once.

```
ssh roboquest@<ROBOT_IP>
wget https://github.com/billmania/roboquest_addons/raw/refs/heads/36-update-april_demopy-and-build_imagessh-for-rq_core-v26/scripts/april_demo.py
chmod 0755 april_demo.py
```

Once the previous step has been completed once, the next step will actually run the demonstration.

The very first time the april_demo.py script is run, all of the required software will be built on the robot. Depending on the quality of the robot's microSD and the throughput of its connection to the internet, this part will run for at least 30 minutes and possibly much longer.

```
ssh roboquest@<ROBOT_IP>
sudo /home/roboquest/april_demo.py --waypoints five
```

The --waypoints option accepts a comma-separated list of waypoints. The robot will try to follow that path, in order.

## Changing parameters

The default parameter values for the demo are in the roboquest_addons repository, in the file [config/default_nav_params.yaml](https://github.com/billmania/roboquest_addons/raw/refs/heads/main/config/default_nav_params.yaml). To modify any parameter, copy default_nav_params.yaml onto the robot's filesystem as /opt/persist/nav_params.yaml. Then, use your preferred text editor (vim or nano) to modify the contents of /opt/persist/nav_params.yaml.