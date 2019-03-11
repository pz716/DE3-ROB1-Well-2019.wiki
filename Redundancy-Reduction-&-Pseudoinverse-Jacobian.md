During the project, the pseudo-inverse inverse kinematics was used to calculate joint angles, which in itself is a method of redundancy reduction. It enabled the robot to move from one position to another in a 'reasonable' way, that is, it did not rotate extraneously to reach even a nearby position, but reached the position with minimal changes in joint angles.

This was performed by first calculating the Jacobian in Matlab. We used the DH parameters to calculate the overall transformation matrix from which the end effector pose was retrieved to calculate the generalised Jacobian.

The rest was done in python, using the iterative pseudo-inverse Jacobian method.


Limitations
The method had severe limitations. It was impossible to control the orientation of the end effector as the Franka Panda robot has a non-spherical wrist, or offset wrist. This means that the orientation and pose of the end effector cannot be decoupled, or in other words, independently controlled.