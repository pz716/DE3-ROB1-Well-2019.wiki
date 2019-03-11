## Solving Overshooting

Baxter would occasionally overshoot the pick up location of a brick before he went to pick it up. This would cause the end effector to take a curve instead of a straight line when lowering to pick up a brick, occasionally resulting in Baxter's gripper colliding with the top of a brick and driving it into the table. Although rare this mistake would force us to use the emergency stop, costing significant time to reset. 

The solution to this was to simply add a sleep function for one second between the end effector reaching its position above the brick and then dropping. 