# Connect a camera
# Stop robquest-updater.service
# Calibrate the camera
## Print the calibration chess board
## Manually start rq_camera_calibrate
# Find camera device name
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