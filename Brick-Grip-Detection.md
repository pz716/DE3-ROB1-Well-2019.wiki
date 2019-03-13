# Force Sensing

The idea here is to use the in-built force sensing capabilities of the gripper to detect if the gripper has successfully gripped a brick. The problem is that the method that returns the force that the gripper is exerting is always 0, and this is most likely because the gripper only exerts a force during the closing function, while the method to return the force is executed outside of the closing function, and therefore does not detect the force in time.

## Distance Gripped Check
As a workaround from the force sensing issue, we instead checked the distance that the gripper had closed to see if Baxter had successfully picked up a brick. We know that the gripper can't close more than 60%, so if self._gripper.position() is below the corresponding value a brick has not been picked.   
this has been implemented inside of the pick function. 

`if self._gripper.position() < 4.5 and gripcount < 2:`
                `self.gripper_open()`
                `rospy.sleep(3)`
                `self.gripper_close()`
`rospy.sleep(1) `

When a brick has failed to be picked, the gripper fully opens and there is a window of three seconds for a human operator to slide a brick into the open gripper. Baxter will check if a brick has been successfully been placed into its grasp two times before moving on with its motion plan.   