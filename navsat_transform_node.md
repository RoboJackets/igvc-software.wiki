From `robot_localization`'s documentation for the `navsat_transform_node`:

> `navsat_transform_node` takes as input a nav_msgs/Odometry message (usually the output of `ekf_localization_node` or `ukf_localization_node`), a sensor_msgs/Imu containing an accurate estimate of your robot’s heading, and a sensor_msgs/NavSatFix message containing GPS data. It produces an odometry message in coordinates that are consistent with your robot’s world frame. This value can be directly fused into your state estimate.

In the case of igvc-software, the 'world frame' is `/odom`.

Further explanation of the node can be obtained through [their documentation](http://docs.ros.org/melodic/api/robot_localization/html/navsat_transform_node.html#navsat-transform-node).

**Launch Information:** `ekf_localization_node` currently launched from `localization.launch`.

This entry will serve to document the parameters used by the igvc-software repository in our implementation of the `ekf_localization_node`.

### Subscribed Topics
* `/fix` [[sensor_msgs/NavSatFix](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/NavSatFix.html)]
    * Provides a GPS estimate of the robot's latitude, longitude, and altitude.
* `/odometry/filtered` [[nav_msgs/Odometry](http://docs.ros.org/melodic/api/nav_msgs/html/msg/Odometry.html)]
    * Contains a filtered estimate of the robots odometry. This includes estimates of the robot's position, orientation, linear velocity, and angular velocity.
* `/tf` [[tf2_msgs/TFMessage](http://docs.ros.org/jade/api/tf2_msgs/html/msg/TFMessage.html)]
    * Transform tree topic. Provides transforms to child_frame_id from header.frame_id.
* `/tf_static` [[tf2_msgs/TFMessage](http://docs.ros.org/jade/api/tf2_msgs/html/msg/TFMessage.html)]
    * Contains transform information relating the robot's static frames (assumed to never change and be valid for all timestamps). Topic msg contains geometry_msgs/TransformStamped[] array where each element expresses a transform from coordinate frame header.frame_id to the coordinate frame child_frame_id.

### Published Topics
* `/accel/filtered` [[geometry_msgs/AccelWithCovarianceStamped](http://docs.ros.org/melodic/api/geometry_msgs/html/msg/AccelWithCovariance.html)]
    * Contains filtered values for the robot's linear and angular acceleration.
* `/odometry/filtered` [[nav_msgs/Odometry](http://docs.ros.org/melodic/api/nav_msgs/html/msg/Odometry.html)]
    * Contains a filtered estimate of the robots odometry. This includes estimates of the robot's position, orientation, linear velocity, and angular velocity.
* `/diagnostics` [[diagnostic_msgs/DiagnosticArray](http://docs.ros.org/melodic/api/diagnostic_msgs/html/msg/DiagnosticArray.html)]
    * Provides diagnostics for debugging.


### Parameters

* `base_link_frame` (string, "base_footprint")
    * robot's body-fixed reference frame.
* `freqeuency` (float, 30)
    * desired hz for node.
* `two_d_mode` (boolean, true)
    * For when robot is operating in a planar environment and comfortable with ignoring the subtle variations in the ground (as reported by an IMU).
* `publish_acceleration` (boolean, true)
    * Whether or not to publish acceleration information.

**Wheel Odomety Parameters**
* `odom0` (string, /wheel_odometry/)
    * Source of odometry data.
* `odom0_differential` (boolean, false)
    * Whether to integrate pose variables differentially. That is, whether consecutive pose variables should be subtracted from their preceding value and converted to a velocity.
    * set to `false` as we are fusing gps data from `navsat_transform_node`.
* `odom0_config` ([bool], `[false,  false, false,
                               false, false, false,
                               false, false, false,
                               false, false, false,
                               false, false, false]`)
    * what variables of messages should be fused into the final state estimate. Order of fused messages defined in the [`robot_localization` docs](http://docs.ros.org/melodic/api/robot_localization/html/state_estimation_nodes.html#sensor).

**IMU Parameters**
* `imu0` (string, /imu/)
    * Source of imu data.
* `imu0_differential` (boolean, false)
    * Whether to integrate pose variables differentially. That is, whether consecutive pose variables should be subtracted from their preceding value and converted to a velocity.
    * set to `false` as we are fusing gps data from `navsat_transform_node`.
* `imu0_remove_gravitational_acceleration` (boolean, false)
    * this parameter determines whether or not acceleration due to gravity is removed from the acceleration measurement before fusing it.
* `imu0_config` ([bool], `[false, false, false,
                                 false, false, true,
                                 false, false, false,
                                 false,  false,  true,
                                 false,  false,  true]`)
    * what variables of messages should be fused into the final state estimate. Order of fused messages defined in the [`robot_localization` docs](http://docs.ros.org/melodic/api/robot_localization/html/state_estimation_nodes.html#sensor).


**GPS Parameters**
* `odom1` (string, "/odometry/gps")
    * source of gps data.
* `odom1_config` ([bool], `[true, true, false,
                               false, false, false,
                               false, false, false,
                               false, false, false,
                               false, false, false]`)
    * what variables of messages should be fused into the final state estimate. Order of fused messages defined in the [`robot_localization` docs](http://docs.ros.org/melodic/api/robot_localization/html/state_estimation_nodes.html#sensor).
* `odom1_differential` (boolean, false)
    * Whether to integrate pose variables differentially. That is, whether consecutive pose variables should be subtracted from their preceding value and converted to a velocity.