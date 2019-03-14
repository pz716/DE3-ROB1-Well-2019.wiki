It is clear that the robot IK solver has built in redundancy reduction from observation - it moves between poses smoothly and predictably. This is because the Newton Raphson method, which we believe the robot actually uses for IK solving, employs the pseudo-inverse Jacobian in its calculation, which has the property that it minimises the joint angle changes if there are multiple solutions to get to a desired end effector pose.

## Pseudoinverse Jacobian

In one trial to get the Franka Panda working, the pseudo-inverse inverse kinematics was used to calculate joint angles, which in itself is a method of redundancy reduction. It enabled the robot to move from one position to another in a 'reasonable' way, that is, it did not rotate extraneously to reach even a nearby position, but reached the position with minimal changes in joint angles.

This was performed by first calculating the Jacobian in Matlab. We used the DH parameters to calculate the overall transformation matrix from which the end effector pose was retrieved to calculate the generalised Jacobian.

The rest was done in python, using the iterative pseudo-inverse Jacobian method.
```
for i in range (count):    
#Solve for the configuration satisfying the desired end effector positions
  vel = ref_vel[i] #take the first reference velocity  
  pinvJ = np.linalg.pinv(J(qs[i])) #calculate the pseudo-inverse and sub-in values for J  
  qVSol = np.matmul(pinvJ, vel)*dt #inverse kinematics; multiply pseudo-inverse J by the velocity to give qVelocity  
  qSol = np.add(qVSol, qs[i]) #integrate the qVelocity to give the next q  
  qs[i+1] = qSol #store the value of q  
```
## Limitations
The method had severe limitations. It was impossible to control the orientation of the end effector using analytical methods as the Franka Panda robot has a non-spherical wrist. This means that the orientation and pose of the end effector cannot be decoupled, or in other words, independently controlled. This is suggested by Pieper's principle which states that if a 6 dof robot has 3 consecutive coordinate frames meeting at the same origin, then an analytical solution is guaranteed to exist for the coupled nonlinear inverse pose kinematics problem.

## Bibliography
https://www.youtube.com/watch?v=VhUA0jf7tI8&t=7s

https://www.ohio.edu/mechanical-faculty/williams/html/pdf/BaxterKinematics.pdf