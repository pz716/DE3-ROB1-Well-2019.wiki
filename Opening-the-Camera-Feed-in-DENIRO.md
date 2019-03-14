## Camera Topic
First of all, we need to find that the camera topic for the left-hand camera that contains the image info or 'photo'.

As mentioned earlier, it is essential to know the camera and the image topic names in order to find the topic containing the 'photo'.

From the [previous step](https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Understanding-the-Camera-Settings-in-Baxter) we know that:

```python
cameraName = left_hand_camera
imageTopicName = image
robotNamespace = cameras
```
Therefore the camera feed topic that we want to access is: `/robotNamespace/cameraName/imageTopicName` which in our case is `cameras/left_hand_Camera/image`.

A more intuitive way of finding the right topic -or in case the prior did not work- is to open the terminal and print the list of topics with the command:

```
$ rostopic list
```

A list of all addressable topics will be printed and you will be able to find the exact name of the topic you are looking for.

![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/cameratopic_highlighted.jpg)
Figure 1. Image topic for the left-hand camera highlighted

## Viewing the Live Feed of an Image Topic
First, make sure that the camera chosen is open. To check the status of the cameras, type the following command in the terminal:

```
$ rosrun baxter_tools camera_control.py -l
```

This command shows you the list of available cameras. You should see something similar to:

```
left_hand_camera  -  (open)
right_hand_camera  -  (open)
```

Due to the bandwidth limits of the physical robot, only a maximum of 2 cameras can be open at a time. The cameras that are open by default are the right and left-hand cameras. As the left-hand camera is open, we can proceed to open the camera feed. (Note: If you are experiencing issues with the cameras' availability, please check the [camera troubleshooting](https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Milestone-04:-https:-Building-a-Well-with-Baxter-Using-Image-Perception) section.)

```
$ rosrun image_view image_view image:=/cameras/left_hand_camera/image
```
![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/livefeed2.png)
Figure 1. Left-hand camera feed in the Virtual Machine

Note: If you want to open the live feed of another camera, just replace the topic `cameras/left_hand_camera/image` with the topic name of another camera (e.g. `cameras/head_camera/image`) and make sure that the new [camera is open](https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Milestone-04:-https:-Building-a-Well-with-Baxter-Using-Image-Perception).