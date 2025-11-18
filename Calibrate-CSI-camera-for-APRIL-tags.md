# Camera calibration
This step requires a calibration pattern and some additional software. The rq_core image contains a default calibration file for the CSI Arducam camera, but it will result in reduced accuracy for range calculations.
## Print the calibration chess board
## Manually start rq_camera_calibrate
## Confirm the presence of the camera
1. sudo libcamera-hello --list-cameras
    1. camera 0 must be an ov5647
1. create the name of the camera
```
libcamera-hello --list-cameras | grep '^0 : ov5647 ' | \
   sed \
        -e 's/^0 : ov5647 /ov5647 /' \
        -e 's/\[.*\]//' \
        -e 's/[()]//g' \
        -e 's/  / /g' \
        -e 's/[/@ ]/_/g' \
        -e 's/$/_1280x1024/'
```
1. confirm the camera is functional by capturing a frame
```
v4l2-ctl \
  --device 0 \
  --set-fmt-video=width=1280,height=1014,pixelformat=MJPG \
  --stream-mmap \
  --stream-to=/tmp/image.jpg \
  --stream-count=1
```
1. stream frames from the camera
```
ros2 \
    run v4l2_camera v4l2_camera_node \
    --ros-args \
        -p image_size:="[1280, 1024]" \
        -p camera_frame_id:=camera_link_optical \
        -p video_device:=/dev/video0
```
