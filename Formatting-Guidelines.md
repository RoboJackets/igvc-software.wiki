<p align="center">
<img src="https://image.ibb.co/iByLO0/icj-UQ1540173716.jpg" width="100%">
</p>

***

For consistency and ease of use, Documentation added to this repository should adhere to the [ROS StyleGuide](http://wiki.ros.org/StyleGuide). For example, proper formatting for nodes is as follows:

## 4.4 node_name
does...

### 4.4.1 Subscribed Topics
* foo/topic_name1 ([std_msgs/String](http://docs.ros.org/api/std_msgs/html/msg/String.html))
    * topic_desciption 1
### 4.4.2 Published Topics
* foo/topic_name ([std_msgs/String](http://docs.ros.org/api/std_msgs/html/msg/String.html))
    * topic description, including any important rate information
### 4.4.3 Services
* foo/service_name ([nav_msgs/GetMap](http://docs.ros.org/api/nav_msgs/html/srv/GetMap.html))
    * service description
### 4.4.4 Services Called
* foo/service_name ([nav_msgs/GetMap](http://docs.ros.org/api/nav_msgs/html/srv/GetMap.html))
    * service description
### 4.4.5 Parameters
* ~parameter_name (type, default: value)
    * parameter description
### 4.4.6 Parameters Set
* ~parameter_name (type, default: value)
    * parameter description
### 4.4.7 Required tf Transforms
* foo → bar
    * description of transform
### 4.4.8 Provided tf Transforms
* baz → mumble
    * description of transform