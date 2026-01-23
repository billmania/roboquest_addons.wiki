# Connect a camera
The camera must be a CSI-connected ArduCam 5MP. Disconnect all other cameras.
```
# ssh to the robot as the roboquest user

sudo -i

# to list USB cameras (and make sure there aren't any connected)
lsusb -v 2>/dev/null | grep 'bFunctionClass.*Video'

# to confirm a CSI camera is present
ls -dl /proc/device-tree/soc/i2c0mux/*/ov5647*
v4l2-ctl --all -d /dev/video0 | grep -B 2 csi
# output should include "unicam"
```

If the ov5647 device tree overlay file isn't loaded, check /boot/config.txt:
```
camera_auto_detect=1
```

# Stop roboquest-updater.service
These steps are required each time after the robot is restarted. The Roboquest browser UI will be unavailable until the robot is restarted. 
```
# ssh to the robot
sudo systemctl stop roboquest-updater.service
```
# Calibrate the camera
See the separate [calibration page](https://github.com/billmania/roboquest_addons/wiki/Calibrate-CSI-camera-for-APRIL-tags).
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

# There's a possible issue here with resolution because probing the ov5647 ArduCam
# does not show it capable of 1280x1024. However, configuring it as YUYV 1280x1024
# doesn't report any error.
```

The output must look like:
**ov5647__base_soc_i2c0mux_i2c_1_ov5647_36_1280x1024**