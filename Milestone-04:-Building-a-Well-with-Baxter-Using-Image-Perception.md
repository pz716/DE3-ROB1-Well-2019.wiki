# Index
* Summary
* Video
* Execution
* Troubleshooting

# Summary
Uses DE NIRO robot to build a well structure with a single arm using image recognition.
**NOTE: This code only works on the real robot due to the camera topic nature**

![](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/Milestone_04_diagram.png)

In the gazebo simulation the bricks were spawned in the same location for Baxter to pick up. In real life this required one of the team to manually place each brick in exactly the same position after the previous brick had been placed. Any slight human error could cause Baxter to crash into the brick (forcing us to disable the robot) or lead to misalignment between the brick and the gripper, which frequently led to bricks being placed incorrectly.

We therefore implemented an image recognition algorithm that analysed pictures from Baxter's wrist cameras to calculate the position of each brick before it was picked up. This allowed the robot to align its position and orientation to the brick before reliably reaching down to lift it up, giving us much more freedom on where to place the brick. We plotted a real-time graphical representation of what the algorithm was doing and displayed it on the robot's screen. This was used to demonstrate how the image perception worked and as a useful debugging tool.

# Video
Click the image below to watch the milestone 4 video montage video on YouTube.

[![click here to watch the milestone 4 video montage](https://img.youtube.com/vi/lVGkvw3wb2Y/maxresdefault.jpg)](https://youtu.be/lVGkvw3wb2Y)

# Execution
Set up Baxter (use guide from section 1): 
[[Setting up Deniro| https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Setting-up-Deniro]]

Run the milestone_04 script: 
```
cd ~/milestone_4 code directory
python milestone_4.py
```

# Troubleshooting
***
## Camera Not Working on Physical Robot
If the camera node is not publishing any images, it is likely that publishing has stopped due to bandwidth error. Due to the bandwidth limits of the physical robot, only a maximum of 2 cameras can be open at a time. The cameras that are open by default are the right and left-hand cameras. 

To fix this, first print the list of cameras available by running the following command in the terminal:

```
$ rosrun baxter_tools camera_control.py -l
```

You should see something similar to:

```
head_camera  -  (open)
right_hand_camera  -  (open)
```

Let's say we want to access the left_hand_camera. As we can only have 2 cameras open at a time, we will have to close one of the open cameras (e.g. head_camera):

```
$ rosrun baxter_tools camera_control.py -c head_camera
```

Reopen the camera you want (just the left arm in this case):  

```
$ rosrun baxter_tools camera_control.py -o left_hand_camera
```


**Note: If it keeps on failing, try the following:**
* Close ALL cameras and then open the desired one.
* Make sure that you have setup the environment via Baxter.sh: `$ cd ~/grasping_ws` then `$ ./baxter.sh`
* Check that the Ethernet cable is connected to both Baxter and the Laptop.
* Check that the camera image topic exists: `$ rostopic list`

***
## Camera Not Working on Simulator
If you try to open the camera feed without the physical robot, you might experience a **time-out error**. 

The camera image topic exists and the cameras are defined in the URDF files, but what does it not work? That is because the cameras are not connected (robot DENIRO is not connected to the laptop) and the terminal shows a time-out error after trying several times to connect to the physical cameras. 

Conclusion: Connect robot DENIRO to the laptop and [run the cameras](https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Opening-the-Camera-Feed-in-DENIRO) as usual.

***
## Removing the Gripper from the Camera Image
When taking an image with Baxter's arm cameras, the grippers area within the photo. These had to be removed from the photo so that the image recognition could work successfully. A simple solution was implemented by taking the photos with the grippers open as much as possible and then cropping the photo. Cropping on png file formats can be done with Python by treating the photo as a matrix and selecting the pixels in the new image that are desired. 

Our code crops the image with the default camera resolution and with the grippers on width setting '4' and whilst being fully open. If any of these conditions change, the cropping will need adjusting. 

![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/gripper%20out.PNG)

***
## Failure to Run Image Recognition on Camera Image

If the image recognition fails to run this is most likely due to an image with poor lighting that has large gradients. This takes a lot of computational power and can eventually time out, returning an error. 