# Initialisation
https://github.com/pz716/DE3-ROB1-Building-a-well-with-DENIRO/blob/8e8ce94fea0ddeceb940552f8a43bbd730cc780c/documentation_edits/single_arm_perception.py#L70-L85 \
Pick and Place class initialisation. Set the limb and gripper that would execute the task, initiliase the Inverse Kinematics service that would be used and enable the robot. 

https://github.com/pz716/DE3-ROB1-Building-a-well-with-DENIRO/blob/8e8ce94fea0ddeceb940552f8a43bbd730cc780c/documentation_edits/single_arm_perception.py#L87-L94 \
Move the arm to a desirable starting position, input parameters are starting angles in a dictionary format.

https://github.com/pz716/DE3-ROB1-Building-a-well-with-DENIRO/blob/8e8ce94fea0ddeceb940552f8a43bbd730cc780c/documentation_edits/single_arm_perception.py#L96-L126 \
Inverse Kinematics function, used in the other functions to execute cartesian movements. Takes in cartesian coordinates x,y,z and a quaternion array x,y,z,w. Outputs a dictionary of limb joint angles. The Inverse Kinematics service initilised before is used here. 

https://github.com/pz716/DE3-ROB1-Building-a-well-with-DENIRO/blob/8e8ce94fea0ddeceb940552f8a43bbd730cc780c/documentation_edits/single_arm_perception.py#L128-L132 \
Safety feature. If no joint angles are found from Inverse Kinematics service, the arm remains its previous position.

https://github.com/pz716/DE3-ROB1-Building-a-well-with-DENIRO/blob/8e8ce94fea0ddeceb940552f8a43bbd730cc780c/documentation_edits/single_arm_perception.py#L134-L140 \
Gripper control. 

https://github.com/pz716/DE3-ROB1-Building-a-well-with-DENIRO/blob/8e8ce94fea0ddeceb940552f8a43bbd730cc780c/documentation_edits/single_arm_perception.py#L143-L153 \
Moves the gripper horizontally from its current position to an input position (cartesian with quaternion).