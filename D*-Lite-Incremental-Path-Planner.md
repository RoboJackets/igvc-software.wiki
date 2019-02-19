Computes the optimal path from the current robot position to the goal node using the D* Lite Incremental Path Planning Algorithm

**Sources:**
* [D* Lite](http://idm-lab.org/bib/abstracts/papers/aaai02b.pdf)
* [Optimal and Efficient Path Planning for Unknown and Dynamic Environments (D*)](https://pdfs.semanticscholar.org/77e9/b970024bc5da2b726491823f7d617a303811.pdf)
* [MIT Advanced Lecture 1: Incremental Path Planning](https://ocw.mit.edu/courses/aeronautics-and-astronautics/16-412j-cognitive-robotics-spring-2016/videos-for-advanced-lectures/advanced-lecture-1/)

computed path is published in the world-fixed `/odom` frame. More information on the `/odom` frame can be found in  [REP-105](http://www.ros.org/reps/rep-0105.html#odom).

**Launch Information:** d_lite_planner node currently launched from `d_lite_planner.launch` in `igvc_navigation`.

### Subscribed Topics
* `/odometry/filtered` [[nav_msgs/Odometry](http://docs.ros.org/melodic/api/nav_msgs/html/msg/Odometry.html)]
    * Provides information regarding robot's position and orientation (Pose), as well as the robot's linear and angular velocity (Twist).
* `/scan/pointcloud` [[sensor_msgs/PointCloud2](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/PointCloud.html)]
    * 1D Pointcloud data containing one entry [x,y,z] for each point in the pointcloud. Original frame is `/lidar`.
* `/semantic_segmentation_cloud` [[sensor_msgs/PointCloud2](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/PointCloud.html)]
    * Pointcloud containing the location of lines obtained via pinhole projection of a camera located on the robot's main mast.
* `/tf` [[tf2_msgs/TFMessage](http://docs.ros.org/jade/api/tf2_msgs/html/msg/TFMessage.html)]
    * Transform tree topic. Provides transforms to child_frame_id from header.frame_id.
* `/tf_static` [[tf2_msgs/TFMessage](http://docs.ros.org/jade/api/tf2_msgs/html/msg/TFMessage.html)]
    * Contains transform information relating the robot's static frames (assumed to never change and be valid for all timestamps). Topic msg contains geometry_msgs/TransformStamped[] array where each element expresses a transform from coordinate frame header.frame_id to the coordinate frame child_frame_id.

### Published Topics
* `/map` [igvc_msgs/map]
    * Topic containing the final occupancy grid as a [sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html) encoded within an igvc_msgs/map message.
    * igvc_msgs/map message definition can be found in igvc_msgs package.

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

