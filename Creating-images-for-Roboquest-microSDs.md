# Setup a machine for rpi-image-gen
## Hardware
* am arm64 host with an 64-bit Linux operating system
* high-performance file storage (USB 3.X SSD or fixed disk)
* high-performance microSD card reader/writer
## Software
* docker server
  * `curl -sSL https://get.docker.com | sh`
* rpi-image-gen docker image
```
install -d --owner roboquest /root/projects
install -d --owner roboquest /root/projects/src
cd /root/projects/src
git clone https://github.com/billmania/roboquest_addons.git
cd /root/projects/
curl -sSl -o ./Dockerfile.rpi-image-gen https://raw.githubusercontent.com/billmania/roboquest/refs/heads/main/ros2ws/Dockerfile.rpi-image-gen
docker build -t rpi-image-gen -f Dockerfile.rpi-image-gen .
```
* rpi-imager
# Creating Roboquest images
## The workflow
* Start the rpi-image-gen container
```
docker run \
    -it \
    --rm \
    --privileged \
    --network host \
    --ipc host \
    --name rpi-image-gen \
    -v rpi-image-gen:/opt/rpi-image-gen/work \
    rpi-image-gen
```
* Build the Roboquest microSD image
```
./rpi-image-gen build \
    -S ./rq-lidar-april \
    -c rq-lidar-april/config/rq-lidar-april.yaml
```
* Write the image to the microSD

This step is done outside of the rpi-image-gen container.
```
sudo rpi-imager --cli rq-lidar-april.img /dev/mmcblk1
```