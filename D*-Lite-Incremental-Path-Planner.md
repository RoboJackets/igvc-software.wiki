Computes the optimal path from the current robot position to the goal node using the D* Lite Incremental Path Planning Algorithm

**Sources:**
* [D* Lite](http://idm-lab.org/bib/abstracts/papers/aaai02b.pdf)
* [Optimal and Efficient Path Planning for Unknown and Dynamic Environments (D*)](https://pdfs.semanticscholar.org/77e9/b970024bc5da2b726491823f7d617a303811.pdf)
* [MIT Advanced Lecture 1: Incremental Path Planning](https://ocw.mit.edu/courses/aeronautics-and-astronautics/16-412j-cognitive-robotics-spring-2016/videos-for-advanced-lectures/advanced-lecture-1/)

computed path is published in the world-fixed `/odom` frame. More information on the `/odom` frame can be found in  [REP-105](http://www.ros.org/reps/rep-0105.html#odom).

**Launch Information:** d_lite_planner node currently launched from `d_lite_planner.launch` in `igvc_navigation`.

### Subscribed Topics
* `/map` [igvc_msgs/map]
    * Topic containing the final occupancy grid as a [sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html) encoded within an igvc_msgs/map message.
    * igvc_msgs/map message definition can be found in igvc_msgs package.
* `/waypoint` [[geometry_msgs/PointStamped](http://docs.ros.org/lunar/api/geometry_msgs/html/msg/PointStamped.html)]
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

### Parameters
* `goal_range` (double)
    * Distance at which a node is considered a valid goal.
* `c_space` (double)
    * Robot configuration space.
* `rate` (double)
    * Path calculation rate.
* `maximum_distance` (double)
    * Maximum euclidean distance to the goal node for which a path will be calculated.
* `publish_expanded` (bool)
    * Whether or not to Publish a [pointcloud](http://docs.ros.org/hydro/api/pcl/html/classpcl_1_1PointCloud.html) of search nodes on the /expanded topic.
* `follow_old_path` (bool)    
    * If, for some reason, the path planner decides no optimal path
        currently exists, use the previously generated path instead.

