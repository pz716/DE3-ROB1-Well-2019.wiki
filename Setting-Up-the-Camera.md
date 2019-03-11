# Understanding the Camera Settings in Baxter
## Baxter Visual Sensors
The Baxter robot counts with a total of 3 in-built cameras (head, right-hand and left-hand cameras) and 3 additional sensors (2D LIDAR, Kinect and 360º camera).

For the image recognition algorithm, either the left or right-hand cameras can be used. In this project, we will use the **left-hand camera**.

## Camera Body Definition (URDF files)
The camera body definitions can be found in the robot's URDF (Universal Robot Description Format) files. 

You can access them by following the path:

`home/grasping_ws/src/baxter_common/baxter_description/urdf/baxter_base/` 

or typing: 

`baxter_base.urdf.xacro`

This file contains all the links and joints definitions for the robot, excluding the QUICKIE pedestal structure bodies (e.g. wheels and holders). The link and joint descriptions for the left-hand camera are found in:

**Links** - Lines 967-982 in baxter_base.urdf.xacro:
```xacro  
  <link name="left_hand_camera">
    <visual>
      <origin rpy="0 0 0" xyz="0 0 0"/>
      <geometry>
        <cylinder length="0.01" radius="0.02"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 0.8"/>
      </material>
    </visual>
    <inertial>
      <origin rpy="0 0 0" xyz="0 0 0"/>
      <mass value="0.0001"/>
      <inertia ixx="1e-08" ixy="0" ixz="0" iyy="1e-08" iyz="0" izz="1e-08"/>
    </inertial>
  </link>
```

**Joints** - Lines 1107-1111 in baxter_base.urdf.xacro:
```xacro
  <joint name="left_hand_camera" type="fixed">
    <origin rpy="0 0 -1.57079633" xyz="0.03825 0.012 0.015355"/>
    <parent link="left_hand"/>
    <child link="left_hand_camera"/>
  </joint>
```

## Camera Settings Definition (Gazebo files)
You can access the Gazebo-specific sensor settings (e.g. camera texture format, image topic) by following the path:

`home/grasping_ws/src/baxter_common/baxter_description/urdf/baxter_base/` 

or typing: 

`baxter_base.gazebo.xacro`

In this script