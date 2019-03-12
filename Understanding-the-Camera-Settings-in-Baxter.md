## DENIRO Visual Sensors
The DENIRO robot counts with a total of 3 in-built Baxter cameras (head, right-hand and left-hand cameras) and 3 additional sensors (2D LIDAR, Kinect and 360º camera).

For the image recognition algorithm, either the left or right-hand cameras can be used. In this project, we will use the **left-hand camera**.

![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/deniro_arrow_cropped.jpg)
Figure 1. Location of right-hand camera in robot DENIRO

## Camera Body Definition (URDF files)
The camera body definitions can be found in the robot's URDF (Universal Robot Description Format) files, where all the elements of the robot are defined. 

You can access the Baxter main URDF files by following the path:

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

In this script, the <gazebo> extension specifies an additional URDF property needed for simulation purposes in Gazebo. The link and joint descriptions for the left-hand camera are found in:

**Gazebo-Specific Properties** - Lines 136-173 in baxter_base.gazebo.xacro:
```xacro  
  <gazebo reference="left_hand_camera">
    <sensor name="left_hand_camera" type="camera">
      <update_rate>30.0</update_rate>
      <camera name="left_hand_camera">
        <pose>0.0 0.0 0.0 0.0 -1.570796327 1.570796327 </pose>
        <horizontal_fov>1.3962634</horizontal_fov>
        <image>
          <width>800</width>
          <height>800</height>
          <format>R8G8B8</format>
        </image>
        <clip>
          <near>0.02</near>
          <far>300</far>
        </clip>
        <noise>
          <type>gaussian</type>
          <mean>0.0</mean>
          <stddev>0.007</stddev>
        </noise>
      </camera>
      <plugin filename="libgazebo_ros_camera.so" name="camera_controller">
        <alwaysOn>true</alwaysOn>
        <updateRate>0.0</updateRate>
        <cameraName>left_hand_camera</cameraName>
        <imageTopicName>image</imageTopicName>
        <cameraInfoTopicName>camera_info</cameraInfoTopicName>
        <frameName>left_hand_camera</frameName>
        <hackBaseline>0.07</hackBaseline>
        <distortionK1>0.0</distortionK1>
        <distortionK2>0.0</distortionK2>
        <distortionK3>0.0</distortionK3>
        <distortionT1>0.0</distortionT1>
        <distortionT2>0.0</distortionT2>
        <robotNamespace>/cameras</robotNamespace>
      </plugin>
    </sensor>
  </gazebo>
```
It is important to emphasize the lines containing the camera name, image topic name and robot name space, as these will be required in the next steps.

```xacro
<cameraName>left_hand_camera</cameraName>
```

```xacro
<imageTopicName>image</imageTopicName>
```

```xacro
<robotNamespace>/cameras</robotNamespace>
```