From `robot_localization`'s documentation for the `ekf_localization_node`:

> `ekf_localization_node` is an implementation of an extended Kalman filter. It uses an omnidirectional motion model to project the state forward in time, and corrects that projected estimate using perceived sensor data.

Further explanation of the node can be obtained through [their documentation](http://docs.ros.org/melodic/api/robot_localization/html/state_estimation_nodes.html#ekf-localization-node).

**Launch Information:** `ekf_localization_node` currently launched from `localization.launch`.

This entry will serve to document the parameters used by the igvc-software repository in our implementation of the `ekf_localization_node`.

### Subscribed Topics
* `/imu` [[sensor_msgs/Imu](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Imu.html)]
    * Provides information regarding the robot's linear acceleration, orientation, and angular velocity.
* `/odometry/gps` [[nav_msgs/odometry](http://docs.ros.org/melodic/api/nav_msgs/html/msg/Odometry.html)]
    * Contains coordinates in the robot's world frame. Publishing of `/odometry/gps` handles by `navsat_transform_node`.
* `/tf` [[tf2_msgs/TFMessage](http://docs.ros.org/jade/api/tf2_msgs/html/msg/TFMessage.html)]
    * Transform tree topic. Provides transforms to child_frame_id from header.frame_id.
* `/tf_static` [[tf2_msgs/TFMessage](http://docs.ros.org/jade/api/tf2_msgs/html/msg/TFMessage.html)]
    * Contains transform information relating the robot's static frames (assumed to never change and be valid for all timestamps). Topic msg contains geometry_msgs/TransformStamped[] array where each element expresses a transform from coordinate frame header.frame_id to the coordinate frame child_frame_id.

### Published Topics
* `/accel/filtered` [[geometry_msgs/AccelWithCovarianceStamped](http://docs.ros.org/melodic/api/geometry_msgs/html/msg/AccelWithCovariance.html)]
    * Topic containing the final occupancy grid as a [sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html) encoded within an igvc_msgs/map message.
    * igvc_msgs/map message definition can be found in igvc_msgs package.
* `/diagnostics`

* `/odometry/filtered`

* `/tf`

**Debug Mode Only:**
* `/map_debug` [[sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)]
    * Holds sensor_msgs/Image msg pertaining to the occupancy grid.
* `/map_debug_pcl` [[sensor_msgs/PointCloud2](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/PointCloud2.html)]
    * Holds pointcloud representation of occupancy grid.


### Parameters
* `topics` (string, "/scan/pointcloud /semantic_segmentation_cloud")
    * space-separated list of topics whose data will be incorporated into the occupancy grid.
* `occupancy_grid_length` (int, 50)
    * length of the occupancy grid in meters.
* `occupancy_grid_width` (int, 50)
    * width of the occupancy grid in meters.
* `occupancy_grid_resolution` (double, 0.2)
    * resolution of occupancy grid. Lower values mean more points will be considered for the same length and width of the occupancy grid.
* `start_X` (double, 25)
    * robot's starting x position in the occupancy grid.
* `start_Y` (double, 25)
    * robot's starting y position in the occupancy grid.
* `debug` (bool, true)    
    * whether to run the node in debug more.

### Required tf Transforms
* `/lidar` → `/base_footprint`
    * Transforms lidar readings from the `/lidar` coordinate frame to the `/base_footprint`; the representation of the robot's position on the floor. More information regarding base_footprint found in [REP-120](http://www.ros.org/reps/rep-0120.html#base-footprint).
