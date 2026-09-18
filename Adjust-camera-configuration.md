# Adjusting the robot's camera configuration

For robots equipped with an ArduCam CSI module, two aspects can be changed from the command line. The camera's resolution and frame rate can be changed. The changes are made using a command line utility as follows:
```
ssh roboquest@<ROBOT_IP>
sudo /home/roboquest/cam_tool.py --help
```

The --help option will show the options for changing the resolution and/or the frame rate. For the best results, the camera calibration file(s) should be created and installed before switching to a new resolution. If a calibration file doesn't exist on the robot for the chosen resolution, cam_tool.py will attempt to retrieve a calibration file from the repository. However, this will likely retrieve a default calibration file and subsequent APRIL tag results will be sub-optimal.