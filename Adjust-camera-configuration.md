# Adjusting the robot's camera configuration

On a new robot, the script must be installed. This step is only required once on a robot.

```
ssh roboquest@<ROBOT_IP>
wget https://github.com/billmania/roboquest_core/raw/refs/heads/main/scripts/cam_tool.py
chmod 0755 cam_tool.py
cd /opt/persist
wget https://github.com/billmania/roboquest_core/raw/refs/heads/main/config/rq_camera0.yaml
chmod 0664 rq_camera0.yaml
```

For robots equipped with an ArduCam CSI module, two aspects can be changed from the command line. The camera's resolution and frame rate can be changed. The changes are made using a command line utility as follows:
```
ssh roboquest@<ROBOT_IP>
sudo /home/roboquest/cam_tool.py --help
```

The --help option will show the options for changing the resolution and/or the frame rate. For the best results, the camera calibration file(s) should be created and installed before switching to a new resolution. If a calibration file doesn't exist on the robot for the chosen resolution, cam_tool.py will attempt to retrieve a calibration file from the repository. However, this will likely retrieve a default calibration file and subsequent APRIL tag results will be sub-optimal.