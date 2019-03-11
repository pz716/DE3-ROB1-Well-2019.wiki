## Solving Overshooting

Baxter would occasionally overshoot the pick up location of a brick. This would cause the end effector to take a curve instead of a straight line when lowering to pick up a brick, occasionally resulting in Baxter's gripper colliding with the top of a brick and driving it into the table. Although rare this mistake would force us to use the emergency stop, costing significant time to reset. 

[[https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/collision.png|octocat]]

The solution to this was to simply add a sleep function for one second between the end effector reaching its position above the brick and then dropping. 

    def move_to_start(self, start_angles=None):
        print("Moving the {0} arm to start pose...".format(self._limb_name))
        if not start_angles:
            start_angles = dict(zip(self._joint_names, [0]*7))
        self._guarded_move_to_joint_position(start_angles)
        self.gripper_open()
        rospy.sleep(1.0)
