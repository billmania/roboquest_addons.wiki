**rq_addons**

Functionality which is not part of the standard RoboQuest application software, but which can be added via a third docker image. This has more functionality than [Adding a ROS node to roboquest](https://github.com/billmania/roboquest_ui/wiki/Adding-a-ROS-node-to-Roboquest), by enabling more complex applications.

# Theory of Operation

The rq_addons functionality builds upon the existing "base" Roboquest software functionality. It depends on the functionality in the rq_core docker container. In some cases it can function in parallel with the rq_ui functionality, but in other cases it may conflict with some rq_ui functionality. In other words the rq_core container must be running for the rq_addons functionality to be usable. In some cases the rq_ui container must be stopped in order to use the rq_addons functionality.

To fully utilize the rq_addons capabilities, it's necessary to be familiar with each of the following:
  * docker images and containers
  * ROS nodes and topics
  * the Linux operating system and command line
  * the Python (or C++) programming language

# User guides

## Available functionality
  * [Building and using the rq_addons container](https://github.com/billmania/roboquest_addons/wiki/Using-the-rq_addons-container)
  * APRIL tags

    * [Setup for APRIL tags](https://github.com/billmania/roboquest_addons/wiki/Setup-steps-for-APRIL-tags-with-Roboquest)
    * [Using APRIL tags](https://github.com/billmania/roboquest_addons/wiki/APRIL_tags)
  * APRIL tags and LiDAR
    * [Multi-step Demonstration of APRIL tag and LiDAR functionality](https://github.com/billmania/roboquest_addons/wiki/APRIL_and_LiDAR)
    * [One command APRIL tag demonstration](https://github.com/billmania/roboquest_addons/wiki/One-command-APRIL-tag-demo)
    * [Calibrate cameras](https://github.com/billmania/roboquest_addons/wiki/Calibrate-CSI-camera-for-APRIL-tags)
    * [Adjust camera configuration](https://github.com/billmania/roboquest_addons/wiki/Adjust-camera-configuration)
  * Creating Roboquest microSD images
    * [Create images using rpi-image-gen](https://github.com/billmania/roboquest_addons/wiki/Creating-images-for-Roboquest-microSDs)

# Other wikis
* [Roboquest releasing and versioning](https://github.com/billmania/roboquest/wiki/roboquest-wiki)

    Intended for building and releasing the Roboquest software.

* [rq_core user guides and troubleshooting](https://github.com/billmania/roboquest_core/wiki/rq_core-wiki)

    The core functionality running on the Raspberry Pi. Troubleshooting procedures for the core functionality.

* [rq_ui user guides](https://github.com/billmania/roboquest_ui/wiki/rq_ui-wiki)

    User guides for the browser User Interface components.

* [rq_addons](https://github.com/billmania/roboquest_addons/wiki/rq_addons-wiki)

    How to add student-written components to the Roboquest software.

