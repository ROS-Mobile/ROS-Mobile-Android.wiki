In this section we list all currently available nodes and give short examples on how to use them. Each node can be added in the Details Tab of the app. A details section of a node consists at least of the visualization location, which specifies where the node is displayed in the Viz tab. In general, there is also an additional details section to customize each node. This details section is different for each node depending on the requirements.

## Table of Contents  
* [Joystick](#joystick)  
* [GPS](#gps) 
* [Occupancy Grid](#occGrid) 
* [Camera](#camera) 


<a name="joystick"/>

## Joystick
<img align="right" width="150" src="https://github.com/ROS-Mobile/ROS-Mobile-Android/blob/master/images/JoystickViz.jpg">
<img align="right" width="150" src="https://github.com/ROS-Mobile/ROS-Mobile-Android/blob/master/images/JoystickDetails.jpg">
The Joystick node is designed for teleoperational control of robotic systems. It will map the joystick position from the visualization tab to the topic specified in the details. The inherited message is thereby the _geometry_msgs/Twist_ . In the details section of the joystick, you can specify to which variables of the Twist message the joystick position should be mapped. Further, the mapping dimensions can be set. To change the location of the joystick for control, simply touch the joystick button in the Viz Tab and push it around to the desired location. When thee button is released, it will automatically go back to center.


<a name="gps"/>

## GPS
<img align="right" width="150" src="https://github.com/ROS-Mobile/ROS-Mobile-Android/blob/master/images/GPSViz.jpg">
<img align="right" width="150" src="https://github.com/ROS-Mobile/ROS-Mobile-Android/blob/master/images/GPSDetails.jpg">
The GPS node is designed for displaying the GPS position of the connected robot onto a map. Therefore, it subscribes to the topic specified in the details and receives a sensor_msgs/NavSatFix

 It will map the joystick position from the visualization tab to the topic specified in the details. The inherited message is thereby the _geometry_msgs/Twist_. In the details section of the joystick, you can specify to which variables of the Twist message the joystick position should be mapped. Further, the mapping dimensions can be set. To change the location of the joystick for control, simply touch the joystick button in the Viz Tab and push it around to the desired location. When thee button is released, it will automatically go back to center.


<a name="occGrid"/>

## Occupancy Grid
<img align="right" width="150" src="https://github.com/ROS-Mobile/ROS-Mobile-Android/blob/master/images/OccGridViz.jpg">
<img align="right" width="150" src="https://github.com/ROS-Mobile/ROS-Mobile-Android/blob/master/images/OccGridDetails.jpg">
An area of increasing importance in the last decade is the field of low-cost robotics. Robots such as lawn mowers or vacuum cleaners are used ubiquitously in households and work exclusively in closed environments, e.g. on a lawn or in an
apartment. We develop low cost sensors, mapping and path planning algorithms for such robots, which are tested in real garden scenarios using the ROS-Mobile application. Among other things, the joystick node and the SSH connection has been used intensively.



<a name="camera"/>

## Camera
<img align="right" width="150" src="https://github.com/ROS-Mobile/ROS-Mobile-Android/blob/master/images/CameraViz.jpg">
<img align="right" width="150" src="https://github.com/ROS-Mobile/ROS-Mobile-Android/blob/master/images/CameraDetails.jpg">
An area of increasing importance in the last decade is the field of low-cost robotics. Robots such as lawn mowers or vacuum cleaners are used ubiquitously in households and work exclusively in closed environments, e.g. on a lawn or in an
apartment. We develop low cost sensors, mapping and path planning algorithms for such robots, which are tested in real garden scenarios using the ROS-Mobile application. Among other things, the joystick node and the SSH connection has been used intensively.