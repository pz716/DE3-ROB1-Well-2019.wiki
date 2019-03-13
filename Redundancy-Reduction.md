# Redundancy Reduction

It is clear that the robot IK solver has built in redundancy reduction from observation - it moves between poses smoothly and predictably. This is because the Newton Raphson method, which we believe the robot actually uses for IK solving, employs the pseudo-inverse Jacobian in its calculation, which has the property that it minimises the joint angle changes if there are multiple solutions to get to a desired end effector pose.

# Bibliography
https://www.youtube.com/watch?v=VhUA0jf7tI8&t=7s
https://www.ohio.edu/mechanical-faculty/williams/html/pdf/BaxterKinematics.pdf