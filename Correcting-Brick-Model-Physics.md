The SDF of the brick model had to be modified to make the physics more accurate:
1) The friction of the brick was increased to prevent it slipping around on the table. The bricks in real life did not slip on the table so this change made the simulation more realistic.
2) The centre of mass was modified to be around the centre of the brick, assuming it to be homogeneous. The bricks mass had previously been modelled on one side of the brick causing it to fall over, which is unrealistic. 

The SDF of the model may be modified by:

`cd baxter_sim_examples/models/Brick.sdf` (CHECK THIS)