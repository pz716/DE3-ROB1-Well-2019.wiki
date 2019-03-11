# Camera Settings in Baxter
## Baxter Visual Sensors
The Baxter robot counts with a total of 3 in-built cameras (head, right-hand and left-hand cameras) and 3 additional sensors (2D LIDAR, Kinect and 360º camera).

For the image recognition algorithm, either the left or right-hand cameras can be used. In this project, we will use the **left-hand camera**.

## Camera Body Definition
The camera body definitions can be found in the robot's URDF (Universal Robot Description Format) files. You can access them by following the path home/grasping_ws/src/baxter_common/baxter_description/urdf or typing `baxter_base.urdf.xacro`.