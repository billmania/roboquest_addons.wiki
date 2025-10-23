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
# Upgrade rq_core image
# Manually start rq_core
# Manually start rq_autonomy_demo