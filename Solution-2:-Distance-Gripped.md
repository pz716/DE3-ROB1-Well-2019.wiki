## Distance Gripped Check
As a workaround from the force sensing issue, we instead checked the distance that the gripper had closed to see if Baxter had successfully picked up a brick. We know that the gripper can't close more than %60, so if self._gripper.position() is below the corresponding value a brick has not been picked.   
this has been implemented inside of the pick function. 

`if self._gripper.position() < 4.5 and gripcount < 2:`
                `self.gripper_open()`
                `rospy.sleep(3)`
                `self.gripper_close()`
`rospy.sleep(1) `