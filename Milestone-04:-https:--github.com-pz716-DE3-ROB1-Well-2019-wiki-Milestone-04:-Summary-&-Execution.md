# Summary
Uses DE NIRO robot to build a well structure with a single arm using image recognition.
**NOTE: This code only works on the real robot**

![](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/Milestone_04_diagram.png)

In the gazebo simulation the bricks were spawned in the same location for Baxter to pick up. In real life this required one of the team to manually place each brick in exactly the same position after the previous brick had been placed. Any slight human error could cause Baxter to crash into the brick (forcing us to disable the robot) or lead to misalignment between the brick and the gripper, which frequently led to bricks being placed incorrectly. We therefore implemented an image recognition algorithm that analysed pictures from Baxter's wrist cameras to calculate the position of each brick before it was picked up. This allowed the robot to align its position and orientation to the brick before reliably reaching down to lift it up, giving us much more freedom on where to place the brick. We plotted a real-time graphical representation of what the algorithm was doing and displayed it on the robot's screen. This was used to demonstrate how the image perception worked and as a useful debugging tool.

# Video
Click the image below to watch the milestone 4 video montage video on YouTube.
[![click here to watch the milestone 4 video montage](https://img.youtube.com/vi/lVGkvw3wb2Y/maxresdefault.jpg)](https://youtu.be/lVGkvw3wb2Y)

# Execution
Set up Baxter (use guide from section 1): 
[[Setting up Deniro| https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Setting-up-Deniro]]

Run the milestone_04 script: 

`cd ~/*milestone_4 code directory* `

`python milestone_4.py`

# TROUBLESHOOTING
### Camera Not Working on Physical Robot -------- Pilar
If the camera node is not publishing any images, it is likely that publishing has stopped due to bandwidth error. To fix this:
Shut down all the cameras:  
`code`  
Reopen the cameras you want (just the left arm in this case):  
`code`

### Camera Not Working on Simulator -------- Pilar
### Removing the Gripper from the Camera Image -------- Oli
### Failure to Run Image Recognition on Camera Image-------- Oli