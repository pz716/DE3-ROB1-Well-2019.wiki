## Camera Topic
First of all, we need to find that the camera topic for the left-hand camera that contains the image info or 'photo'.

As mentioned earlier, it is essential to know the camera and the image topic names in order to find the topic containing the 'photo'.

From the [previous step](https://github.com/pz716/DE3-ROB1-Well-2019/wiki/Understanding-the-Camera-Settings-in-Baxter) we know that:

```python
cameraName = left_hand_camera
imageTopicName = image
robotNamespace = cameras
```
Therefore the topic that will enable us to open the live feed of the left-hand camera is:

/robotNamespace/cameraName/imageTopicName

A more intuitive way of finding the right topic -or in case the prior did not work- is to open the terminal and print the list of topics with the command:

`$ rostopic list`

A list of all addressable topics will be printed and you will be able to find the exact name of the topic you are looking for.

![octocat](https://github.com/pz716/DE3-ROB1-Well-2019/blob/master/Wiki%20Images/cameratopic_highlighted.jpg)
Figure 1. Image topic for the left-hand camera highlighted

## Viewing the Live Feed of an Image Topic