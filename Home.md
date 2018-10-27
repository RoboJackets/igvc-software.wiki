# IGVC Software Documentation


<p align="center">
<img src="https://image.ibb.co/iByLO0/icj-UQ1540173716.jpg" width="50%">
</p>

---

## Table of Contents
* [Package documentation](#package-documentation)
* [Formatting Guidelines](#documentation-formatting)
* [Running the simulation](#running-the-simulation)
* [Running IRL](#running-jessii-in-real-life)

---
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


---

## Documentation Formatting

For consistency and ease of use, Documentation added to this repository should adhere to the [ROS StyleGuide](http://wiki.ros.org/StyleGuide)

---
## Running the Simulation

You can get started with the IGVC code base right away by launching our simulator!

**Load up Jessii:**
The following command will load our platform into a simulated IGVC course:
```bash
roslaunch igvc_gazebo gazebo.launch
```
**Map the surrounding environment:**
Then, the following command will start our mapper
```bash
roslaunch igvc_navigation mapper.launch
```
To obtain a visualization of the robot's sensor readings, the occupancy grid, and its planned path, set the `plot_rviz` flag to `true`:
```bash
roslaunch igvc_navigation mapper.launch plot_rviz:=true
```

**Navigate the course:**
Next, run the following command to start our pathing node and navigate around the course autonomously
```bash
roslaunch igvc_navigation pather.launch
```

Alternatively, you can control the car manually with a USB gamepad with this command:
```bash
roslaunch igvc joystick_driver.launch
```
