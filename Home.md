# IGVC Software [![Build Status](https://circleci.com/gh/RoboJackets/igvc-software/tree/master.svg?&style=shield)](https://circleci.com/gh/RoboJackets/igvc-software/tree/master)


<p align="center">
<img src="https://preview.ibb.co/j6Sa1V/sim.png" width="100%">
</p>

---
Welcome to the RoboJackets IGVC software repo!

This wiki provides documentation for packages implemented in the igvc-software repository as well as instructions for building the code and running the robot in simulation. Check out [this link](http://www.igvc.org/index.htm) to get a better understanding of the Intelligent Ground Vehicle Competition's rules and requirements.

## Package Structure
The igvc-software repository is comprised of multiple packages, each responsible of handling different tasks. The current package structure is broken down as follows:

* igvc_description
    * *Contains the URDF and models that are spawned into Gazebo.*
* igvc_gazebo
    * *Main simulation package in the igvc-software repository. Handles the robot's interaction with the ROS world, including sensor feedback and motor commands.*
* igvc_msgs
    * *Defines custom message used throughout IGVC-software packages.*
* igvc_navigation

5. igvc_perception
    *
6. igvc_platform
7. igvc_rviz_plugins
8. igvc_utils

## Package Documentation

The files found in this directory document the functionality and implementation of all nodes in the [IGVC-software](https://github.com/RoboJackets/igvc-software) repository.

Current packages in the repository are:

1. igvc_description
    * *This package contains the URDF and the models that are spawned into Gazebo.*
2. igvc_gazebo
    *
3. igvc_msgs
    * *Defines custom message used throughout IGVC-software packages.*
4. igvc_navigation
5. igvc_perception
    *
6. igvc_platform
7. igvc_rviz_plugins
8. igvc_utils

