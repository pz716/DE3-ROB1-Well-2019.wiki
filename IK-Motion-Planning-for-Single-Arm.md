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


# Motion Planning
Initially motion planning was done by first retracting from the current position (only z-movement), approaching the desired pose in a straight line, then servo-ing down (again, only z-movement) to the final position, as illustrated here:

![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/a2ee64885fd94b183f1dce2af67a27a2.png) 

# Bibliography
https://www.ohio.edu/mechanical-faculty/williams/html/pdf/BaxterKinematics.pdf
