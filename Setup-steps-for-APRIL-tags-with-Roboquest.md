# Connect a camera
The camera must be a CSI-connected ArduCam 5MP. Disconnect all other cameras
# Stop roboquest-updater.service
```
# ssh to the robot
sudo systemctl stop roboquest-updater.service
```
# Calibrate the camera
This step requires a calibration pattern and some additional software. It can be skipped and that will reduce the accuracy of the range and bearing calculations.
## Print the calibration chess board
## Manually start rq_camera_calibrate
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
```
# Print the APRIL tag(s)
Tags must be from the 36h11 family. At least tags 583, 584, 585, and 586 must be printed. Print the first two so they are 10.2 cm on a side. Print the second two so they are 15.2 cm on a side.
The tags can be retrieved from [APRIL tags](https://github.com/AprilRobotics/apriltag-imgs)
# Manually start rq_core
# Manually start rq_autonomy_demo