## De Niro Problems
The main issue with Gazebo simulation is friction. De Niro's base (wheels) has very little friction with friction-less joints connecting them to the base chassis. This results in unwanted movements when the resultant force between De Niro's end-effector and other objects become too strong. Those small unwanted movements cumulate overtime causing failure in the 'pick up' process. Though the movements may be hardly noticable but they would still results in gripping failures from time to time, as shown below:

![](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/DE_NIRO%20-%20VMware%20Workstation%2011_03_2019%2021_01_37.png)

## De Niro Solutions
Though it is impossible to completely fix De Niro to the ground plane, there ways to improve the rigidity of De Niro's wheel joints. Open directory '~/grasping_ws/src/baxter_common/baxter_description/urdf/pedestal' and find the file named 'quickie.xacro' and find the following line:
```
<link name = "small_bottom_right_wheel">
  	 <visual>
  	 	 <origin rpy="0 0 0" xyz="0 0 0"/>
  	 	 <geometry>
        <mesh filename="package://baxter_description/meshes/quickie/Small_Bottom_Right.stl" scale="0.001 0.001 0.001"/>
      </geometry>
      <material name="darkgray">
        <color rgba=".2 .2 .2 1"/>
      </material>
    </visual>
   <collision>
      <origin rpy="1.57079632679 0 0" xyz="0 0 0"/>
      <geometry>
        <cylinder length="0.06" radius="0.075"/>
      </geometry>
    </collision>
    <surface>
        <friction>
          <ode>
            <mu>1000000000</mu>
            <mu2>1000000000</mu2>
            <fdir1>0 0 1</fdir1>
            <slip1>0.0</slip1>
            <slip2>0.0</slip2>
          </ode>
        </friction>
      </surface>
    <inertial>
      <origin rpy="0 0 0" xyz="0 0 0"/>
      <mass value="0.7" />
      <inertia  ixx="0.001895" ixy="0.0"  ixz="0.0"  iyy="0.0035"  iyz="0.0"  izz="0.001895" />
    </inertial>
      </link>
```
The difference between the snippet above and the original code is the added "friction" part, this increases the friction between the wheel and the floor to make it harder for De Niro to move.
However, the wheels can still rotate and the way to fix that is to find the following lines:
```
<joint name="small_bottom_right_wheel_joint" type="fixed">
    <origin rpy="0 0 0" xyz="0.045 0 -0.1"/>
    <parent link="bottom_right_holder"/>
    <child link="small_bottom_right_wheel"/>
    <dynamics damping="1.0" friction="10000000.0"/>
    <axis xyz="0 1 0"/>
  </joint>
   <joint name="small_bottom_left_wheel_joint" type="fixed">
    <origin rpy="0 0 0" xyz="0.045 0 -0.1"/>
    <parent link="bottom_left_holder"/>
    <child link="small_bottom_left_wheel"/>
    <dynamics damping="1.0" friction="10000000.0"/>
    <axis xyz="0 1 0"/>
  </joint>  
   <joint name="small_top_right_wheel_joint" type="fixed">
    <origin rpy="0 0 0" xyz="0.05 0 -0.1"/>
    <parent link="top_right_holder"/>
    <child link="small_top_right_wheel"/>
    <axis xyz="0 1 0"/>
  </joint> 
   <joint name="small_top_left_wheel_joint" type="fixed">
    <origin rpy="0 0 0" xyz="0.05 0 -0.1"/>
    <parent link="top_left_holder"/>
    <child link="small_top_left_wheel"/>
    <dynamics damping="1.0" friction="10000000.0"/>
    <axis xyz="0 1 0"/>
  </joint>    
```
All "type" in the original code would be "continuous" and by changing them to "fixed" stop the small wheels from rotating. However, the big wheels cannot be done this way as the joint's parent link is 'quickie' so by setting those joints to "fixed" would make every single joing in De Niro fixed...

## Brick Problems
For our simulation, we modified the block urdf to use as the brick. By doing so we could adjust the friction, mass and other parameters more freely than using the stl converted sdf model. The modified block.urdf is shown below:
```
<robot name="block">
  <link name="block">
    <inertial>
      <origin xyz="0.025 0.025 0.025" />
      <mass value="0.10" />
      <inertia  ixx="0.0017" ixy="0.0"  ixz="0.0"  iyy="0.0017"  iyz="0.0"  izz="0.0017" />
    </inertial>
    <visual>
      <origin xyz="0.025 0.025 0.025"/>
      <geometry>
        <box size="0.2 0.062 0.09" />
      </geometry>
    </visual>
    <collision>
      <origin xyz="0.025 0.025 0.025"/>
      <geometry>
        <box size="0.2 0.062 0.09" />
      </geometry>
    </collision>
  </link>
  <gazebo reference="block">
    <material>Gazebo/Red</material>
     <mu1>30</mu1>
     <mu2>30</mu2>
  </gazebo>
</robot>
```
