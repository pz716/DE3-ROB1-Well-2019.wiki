## Download "take_photo.py" from the following Github Repository:  

https://github.com/markwsilliman/turtlebot/

Place the "take_photo.py" file in your source code folder with your main python file that runs all the scripts. 

Open "take_photo.py"

## Connect to Baxter Cameras:  

To use the cameras on Baxter, you must change the camera topic in line 36. Change line 36 to the one shown below. Each camera has its own topic name, the camera image topic used below is for connecting to the left hand camera. 

Line 36:
`img_topic = "/camera/rgb/image_raw"`

Change to the following line:
`img_topic = "/cameras/left_hand_camera/image"`


To connect to right hand camera, change the camera image topic to the following line:

`img_topic = "/cameras/right_hand_camera/image"`



## Change Saved Image Name:  

Edit line 71 to name your image. Change the word 'photo' in 'photo.jpg' to the desired name. If you want to save PNGs, change the file type from '.jpg' to '.png'.
 
Line 71:
`img_title = rospy.get_param('~image_title', 'photo.jpg')`

## Run the File:  

In your main python file, add the following code:

`os.system('python take_photo.py')`

***Please note that if you rename the "take_photo.py" file, you must update this line in your main python file.

The image will be saved on the computer, you must find the directory where it is being saved. For example it could be in a directory similar to the following:
`/home/petar/catkin_ws/src/WELL/scripts/final/perception_test/photo.jpg`

To read and process that saved image, use the following code:
`image=cv2.imread('/home/petar/catkin_ws/src/WELL/scripts/final/perception_test/photo.jpg')`

***Please note that the directory specified in the code will be different for each computer. Once you have found where the image is being saved, replace `'/home/petar/catkin_ws/src/WELL/scripts/final/perception_test/photo.jpg'` with your directory. 