![](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/dualarmlayout.png)

The function `calculate_brick_locations_dual()` found in the utils.py, returns two matrices (one for each arm) of cartesian locations and quaternions for each brick listed, in an optimised placement order. 

This builds upon the implantation for the single arm but, the placement order is different. As explained in the following diagram. 

Placement Order of Bricks:

![](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/BrickWellLayout.png)

This is a top view diagram showing the order of the bricks being placed for each layer. L and R represents the left and right arm respectively. 