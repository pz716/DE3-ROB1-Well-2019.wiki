# Inverse Kinematics
Inverse kinematics is the problem of converting a desired pose into joint angles for all joints. We used the built in service:  
`from baxter_core_msgs.srv import (`  
    `SolvePositionIK,`  
    `SolvePositionIKRequest,`  
`)`  
which conveniently takes the desired pose, which is pose the position and the orientation, and outputs the required joint angles.

How exactly the service performs this task could not be found for sure. However we researched the following:

The Baxter arm has a non-spherical wrist and shoulder and 3 kinematic offsets. Pieper's principle states that if a 6 dof robot has 3 consecutive coordinate frames meeting at the same origin, then an analytical solution is guaranteed to exist for the coupled nonlinear inverse pose kinematics problem. Since the Baxter arm does not satisfy this principle, any analytical solution that may exist would be extremely complicated, and probably do not even exist.

Therefore, we take an educated guess that numerical solutions must be used, with the most likely one used in the Baxter robot being the Newton Raphson numerical inverse kinematics. Evidence for this includes the inaccuracy of about 1%, and the fact that sometimes the IK solver converges to an alternative solution (arm twisting more than 360 degrees to reach a desired end effector position, and moves in unexpected ways).

# Redundancy Reduction 
It is clear that the robot IK solver has built in redundancy reduction from observation - it moves between poses smoothly and predictably. This is because the Newton Raphson method, which we believe the robot actually uses for IK solving, employs the pseudo-inverse Jacobian in its calculation, which has the property that it minimises the joint angle changes if there are multiple solutions to get to a desired end effector pose.

# Bibliography
https://www.ohio.edu/mechanical-faculty/williams/html/pdf/BaxterKinematics.pdf
