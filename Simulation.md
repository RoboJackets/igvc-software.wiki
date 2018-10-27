<p align="center">
<img src="https://preview.ibb.co/mNLbrV/mapping.png" width="100%">
</p>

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
roslaunch igvc_navigation pather.launch simulation:=true
```

Alternatively, you can control the car manually with a USB gamepad with this command:
```bash
roslaunch igvc joystick_driver.launch
```
