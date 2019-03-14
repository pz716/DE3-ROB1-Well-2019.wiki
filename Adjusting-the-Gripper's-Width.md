To change the gripper width in Gazebo, simply replace the `left_end_effector.urdf.xacro` in `baxter_description/urdf` with the one in `Trouble_Shoot` folder.

```
l_finger="extended_narrow"
                                  l_finger_slot="4"
                                  l_finger_tip="paddle_tip"
                                  l_finger_grasp="inner"
                                  r_finger="extended_narrow"
                                  r_finger_slot="4"
                                  r_finger_tip="paddle_tip"
                                  r_finger_grasp="inner"/>
```
`finger_slot` affects how wide the gripper is (gripper width), higher the number, wider the grip.

`finger_tip` affects the type of tip fitted on the gripper. `paddle_tip` is used for this project as it provides large surface area for a firm grip.

**NOTE: Remember to change the parameters for both fingers**