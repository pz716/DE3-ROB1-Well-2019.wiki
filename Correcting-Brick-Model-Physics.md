The SDF of the brick model had to be modified to make the physics more accurate:
1) The friction of the brick was increased to prevent it slipping around on the table. The bricks in real life did not slip on the table so this change made the simulation more realistic.
2) The centre of mass was modified to be around the centre of the brick, assuming it to be homogeneous. The bricks mass had previously been modelled on one side of the brick causing it to fall over, which is unrealistic. 

The SDF of the model may be modified by:

`cd baxter_sim_examples/models/Brick.sdf` (CHECK THIS)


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
