# Simple demonstration of APRIL tags

For a more comprehensive demonstration and explanation, see the [APRIL tags and LiDAR demonstration](https://github.com/billmania/roboquest_addons/wiki/APRIL_and_LiDAR)

To execute the one command demonstration of the use of APRIL tags:

```
ssh roboquest@<ROBOT_IP>
sudo /home/roboquest/april_demo.py --waypoints five
```

The --waypoints option accepts a comma-separated list of waypoints. The robot will try to follow that path, in order.