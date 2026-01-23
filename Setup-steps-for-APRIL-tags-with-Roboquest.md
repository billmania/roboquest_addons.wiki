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
# Calibrate the camera
See the separate [calibration page](https://github.com/billmania/roboquest_addons/wiki/Calibrate-CSI-camera-for-APRIL-tags).